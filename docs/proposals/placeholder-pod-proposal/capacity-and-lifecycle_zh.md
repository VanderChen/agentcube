# 占位 Pod 的资源预留与真实沙箱的生命周期

[English](capacity-and-lifecycle.md)

运维人员在节点上预留 8 个 CPU 和 32 GiB 内存后，无论池中有零个还是四十个沙箱，在 Kubernetes 中看到的都应是一份预留。开发者删除其中一个沙箱时，只有在宿主资源回收后，对应会话才应消失。资源预留与会话删除各有其负责人、故障边界和完成时刻。

## 对 PR #524 设计问题的回应

| 提案或评审提出的问题 | AgentCube Next 的设计选择 |
|---|---|
| 工作负载如何选择 Pod 或 VM 发放路径？ | 部署时为整套系统选定一种数据面。WorkloadManager 将请求交给配置的后端。客户端使用同一套原生会话请求，模板在此部署支持的能力范围内描述工作负载。 |
| 占位 Pod 里运行什么？ | 一个用于预留资源的小型工作负载。在形态 B 和 C 中，真实沙箱各自在节点上独立的隔离环境中运行。池级 cgroup 的生命周期独立于占位 Pod 的 UID。一个池可以容纳多个沙箱实例。 |
| 每次创建沙箱都经过 Kubernetes API server 吗？ | 形态 A 使用 Kubernetes 沙箱对象。形态 B 和 C 的创建与删除由节点适配器和 WorkloadManager 执行。组件通过 Kubernetes watch 获取池信息，并异步上报汇总状态。VM 生命周期与准入都不需要按会话写 Kubernetes。池的存储类也必须通过预先供应或存储提供方的原生接口满足这一约束。 |
| 运维人员通过哪些 CR 查看容量？ | 管理员创建 `SandboxPoolClass`，控制器按其节点选择器，为每个入选节点创建一个集群级 `SandboxPool`。本提案建议每个逻辑占位 Pod 对应一个命名空间级的 `PlaceholderReservation` CR，供人查看。客户继续使用 AgentCube 模板。副本集和沙箱分组不属于这套容量 API。 |
| 谁为占位 Pod 提供容器运行时接口？ | 基本配置使用普通的 pause 容器。也可以通过 RuntimeClass 选择轻量 shim，由它应答预留工作负载的 Task API。两种配置都由节点上的 `placeholder-agent` 检查容量是否已分配。租户 VM 使用另外配置的沙箱运行时。 |

上述决定回应了公开评审中的四个问题：后端选择、占位 Pod 的职责、API server 上的会话流量、CRD 的范围。修订保留了 #524 中由 API 管理占位 Pod、由节点执行沙箱准入的设计。[PR #524 原稿（acaa217）](https://github.com/pierre-gong/agentcube/blob/acaa217a3aba112d341fe2ace7e31a87273d36f1/docs/proposals/placeholder-pod-proposal/README.md) · [评审讨论](https://github.com/volcano-sh/agentcube/pull/524) · [议题 #430 中的设计动机](https://github.com/volcano-sh/agentcube/issues/430)

## 占位 Pod 管理

| 组件 | 持久化状态与职责 |
|---|---|
| 池控制器 | 识别符合条件的节点并核对节点身份，拒绝节点范围重叠的池类，创建池、占位 Pod 和预留状态 CR。在 `SandboxPool.status` 中，它的字段管理器负责预期的 Pod UID、节点和 Lease 健康状态，以及池的汇总阶段。控制器根据这些观测发布预留状态。 |
| 调度器与 kubelet | 将普通 Pod 绑定到目标节点并报告实际分配量。设置必须满足的节点亲和性，由调度器执行准入。容器声明 CPU、内存请求，Pod 使用不抢占其他工作负载的优先级类。如果准入时意外注入了 limits 或 sidecar，原先的资源模型就不再有效。工作负载代理 sidecar 应部署在形态 A 的真实沙箱 Pod 中。 |
| `placeholder-agent` | 监听本节点的池与占位 Pod，检查 UID、绑定节点、删除状态、容器状态和分配量。定期续租 Lease。通过经过身份验证的本地 Unix socket 将观测结果和 `ApplyPool` 请求发送给适配器，再调用 `GetPoolState` 回读。其字段管理器负责 `SandboxPool.status` 中对占位 Pod 的确认、已分配与已应用资源、提供方信息和节点端点。 |
| 节点适配器 | 在每个池内串行处理准入、排空和容量操作。执行已应用的预算，对正在创建与已运行的沙箱都记账。启动时先关闭准入，依据持久化日志和运行时实例清单恢复账本。适配器无须持有 Kubernetes 凭据。 |

### 表达预留状态的 CR

Pod 提供调度与 kubelet 分配状态，池记录期望容量和节点回读值。比如，占位 Pod 重建后已进入 Running，但 Kubernetes 本次分配的内存低于适配器此前应用的容量。运维人员要同时看到这两个数，才能解释为什么新的 VM 无法启动。稳定的预留 CR 能在 Pod 更替前后向命名空间内的读者展示完整情况。其 API server 成本是每池增加一个对象，并由控制器更新一份状态。如果只有集群管理员需要查看，另一种选择是把同样的信息全部放在 `SandboxPool.status` 中。若按每个 Pod **UID** 创建 CR，则驱逐会中断记录的连续性，诊断恢复过程需要跨对象查询。本提案选择每个逻辑占位 Pod 对应一个长期存在的 CR。

```yaml
apiVersion: sandboxpool.agentcube.volcano.sh/v1alpha1
kind: PlaceholderReservation
metadata:
  name: placeholder-node-1
  namespace: agentcube-pools
spec:
  poolRef: {name: placeholder-node-1, uid: "a03db222-3ef9-4c12-9454-c7ee88416113"}
  nodeRef: {name: node-1, uid: "4b3a3d14-e6f6-45a4-8207-63832aa64c77"}
status:
  observedGeneration: 1
  podRef: {name: placeholder-node-1, uid: "f62eff4d-80f3-42e4-b2ce-aa76298d9512"}
  podGeneration: 3
  kubeletObservedGeneration: 3
  capacityOperation: 8
  requested: {cpu: "8", memory: 32Gi}
  allocated: {cpu: "8", memory: 32Gi}
  applied: {cpu: "4", memory: 16Gi}
  conditions:
    - {type: Allocated, status: "True", reason: KubeletAdmitted, observedGeneration: 1, lastTransitionTime: "2026-12-06T12:00:00Z"}
    - {type: ResourceSynced, status: "False", reason: AwaitingAdapterReadback, observedGeneration: 1, lastTransitionTime: "2026-12-06T12:00:02Z"}
```

上面是建议的字段及示例值。占位 Pod 和预留 CR 都由集群级的池通过控制器属主引用持有。CR 与池同名，删除 Pod 后 CR 仍然存在。池和节点引用不可变，并包含 UID，以区分同名重建的对象。池控制器和节点代理通过 server-side apply 写入 `SandboxPool.status`，各有独立的字段管理器。字段管理器用于发现更新冲突。写权限另由 API server 控制：每个节点使用独立认证的上报身份；RBAC 只授予该身份对其对应的具名池状态和 Lease 的 update/patch 权限。准入时，核对已认证节点与池的对应关系、当前 UID，并与旧对象比较，确认变更的字段归上报者负责。无法确认节点归属时拒绝写入。即使一个节点被攻破，其上报凭据也不能改动另一节点的健康状态或控制器负责的字段。已有读者可以继续监听池摘要。只有控制器可写命名空间级 CR 及其 `/status` 子资源。命名空间 RBAC 可向读者开放查看权限，无须赋予其写池权限。[Kubernetes 属主引用规则](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/) · [Kubernetes Lease](https://kubernetes.io/docs/concepts/architecture/leases/)

CR 的 `observedGeneration` 及各 condition 的同名字段对应 CR 自身的 spec。`podGeneration` 和 `kubeletObservedGeneration` 对应具有当前 UID 的 Pod。`capacityOperation` 表示适配器对该池 UID 最后确认的容量操作。三套计数各自独立。控制器按池、节点、Pod UID 和操作号关联观测结果。如果身份不一致，应将受影响的 condition 置为 `Unknown`，并省略无法归属的数值。占位 Pod 缺失记作 `Present=False`。Lease 到期后，节点侧观测即视为过期。适配器不凭该 CR 批准沙箱创建。删除 CR 或重启控制器后重建 CR，对运行时没有副作用。控制器只在实质状态变化时更新这份视图，其中不记录沙箱 ID、逐次创建计数或心跳。

### 分配、占位 Pod 丢失与恢复

1. **启用池。** 控制器记录预期的 Pod UID。节点代理要求占位 Pod 在目标节点处于 Running，属主与 UID 均匹配，且没有删除时间戳。按占位容器名读取 `spec.containers[].resources.requests` 及对应的 `status.containerStatuses[].allocatedResources`。只有 kubelet 已确认当前 Pod 的 generation、分配量足以覆盖目标池预算，并从适配器回读确认节点已执行该预算后，才开放准入。字段缺失或过期时保持关闭。对 CPU 和内存分别取三个值的最小值作为安全上限：当前有效的 Pod 请求量、kubelet 分配量、经验证的节点执行预算。[Kubernetes v1.35 的 Pod 与 ContainerStatus 类型](https://github.com/kubernetes/api/blob/v0.35.0/core/v1/types.go)
2. **占位 Pod 丢失。** 一旦发现删除、驱逐、UID 不匹配或分配量无效，关闭新准入，并将池标记为降级。适配器给每条“占位 Pod 在位”的观测设置较短的有效期。续期必须取得新的 Kubernetes 证据，包括在无法确认 watch 连续性时重新列举对象。API 网络分区期间，驱逐可能到有效期结束时才被发现。系统对外提供这一可配置上界；适配器按自己的时钟判定到期，调度器停止选择状态流已中断的池。保留已运行的 VM 及其已承诺预算。预留空缺期间，其他 Kubernetes 工作负载可能占用这部分容量；恢复时可能需要腾出容量或排空池。
3. **恢复。** 在原节点创建替代 Pod，已知最近一次应用容量时按该容量创建。匹配新的 Pod UID，核对适配器的持久化日志，并确认替代 Pod 的分配量覆盖实际执行预算和已有承诺量。如果节点容量不足，保持准入关闭并报告 `RecoveryBlocked`。新 Node 对象沿用旧节点名时，只有核清旧机器身份及其实例后，才能以新节点 UID 提供容量。
4. **移除池。** 持久化排空状态，拒绝新准入，已有会话继续完成或由有权限的调用者显式删除。确认已记账的沙箱数为零、节点上已应用的池已移除，再释放占位 Pod 并移除池 finalizer。从未应用容量的池可直接删除。如果 Kubernetes 垃圾回收提前删除占位 Pod，走占位 Pod 丢失流程。已应用容量的节点失联时，保持待核状态，直到该机器已被隔离且资源核对完成。

每个适配器持久化最大的容量操作号及其结果。使用完全相同的输入重试时返回原结果。同号异参或较新操作之后才试图提交的旧操作，均被拒绝。占位 Pod 的观测另有独立、持久化、单调递增的顺序号，并携带池与 Pod 的 UID。迟到的旧 UID 在位通知不能覆盖后来已受理的丢失事件，也不能延长就绪状态的有效期。适配器在提交时核对两套防止过期写入的条件，恢复后也执行同样检查。

## 真实沙箱管理

形态 A 将沙箱对象的协调交给 Kubernetes agent-sandbox 控制器。形态 B 的适配器通过 containerd 和 Kata 为每个沙箱启动一个 microVM。独立的 containerd namespace 将沙箱对象与 kubelet 管理的对象隔离。多个 VM 共享同一份预留，每个 VM 在独立于占位 Pod 而持续存在的池级 cgroup 下拥有自己的预算。形态 C 以同一套节点管理契约接入支持快照的提供方，适配器封装其准入、网络、存储和运行时实例清单。提供方只有在能报告并执行预热实例和恢复操作的资源记账时，才可声明这些能力。[Kubernetes agent-sandbox v1.0.12](https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.12/api/v1beta1/sandbox_types.go) · [Kata 4.4.0 架构](https://github.com/kata-containers/kata-containers/blob/4.4.0/docs/design/architecture/README.md)

| 边界 | 契约 |
|---|---|
| WorkloadManager → 会话存储 | 创建待处理记录，在调用节点前持久化目标池 UID、节点身份、公开沙箱 ID、generation 和本次尝试。状态转换使用比较并交换（CAS）。就绪或终态与对应的生命周期 outbox 事件原子提交。只有 WorkloadManager 写入客户可见的会话清单。 |
| WorkloadManager → 节点适配器 | 通过双向身份认证的 gRPC 提供 `Describe`、`CreateSandbox`、`GetSandbox`、`ListSandboxes`、`DeleteSandbox`、`Watch`。校验目标节点身份，验证发起调用的 WorkloadManager 具有权限。请求携带租户、归属、generation 和操作截止时间。通过 `Describe` 协商版本和能力。 |
| 节点适配器 → 提供方 | 在产生副作用前将操作意图和预算占用写入日志。将公开沙箱 ID 和 generation 映射到唯一的提供方实例。准备网络和存储，启动沙箱并建立其工作负载身份。确认所需资源已经挂接、数据通路已完成身份验证后，才返回就绪端点。 |

创建时，将请求的资源换算为宿主预算，包括 vCPU 取整、来宾内存、VMM 及 shim 开销。在池级临界区内检查占位 Pod 观测仍有效、池未排空，并在 CPU 与内存**两个维度**各自满足 `committed + newBudget <= safeCeiling`。在释放锁之前将资源占用记入日志。过期的调度线索可能导致节点在准入前明确拒绝创建；收到这种拒绝后可以尝试下个候选池。待创建、就绪、结果未知和正在清理的实例均占用预算。合并后的汇总值在请求路径之外发布。

幂等键由沙箱 ID 和 generation 组成。以相同意图重复创建时返回该实例的状态。请求发出后超时，应将该尝试固定在原节点上；即使 WorkloadManager 重启亦然。检查原实例并核对状态，再次放置前须取得终态的删除确认，确保原尝试不会再产生存活实例。节点不可达时保持结果未知。仅凭 RPC 超时便将原尝试视为失败并在别处重试，可能为同一会话启动第二个 VM。

删除时，先持久化墓碑记录，撤销该 generation 的路由，与在途创建协调取消，再停止来宾、卸下属于该会话的网络与存储，确认宿主进程、运行时元数据和 cgroup 均已回收。保留工作区的数据遵循其保留策略。最后释放预算并确认删除。在沙箱内执行的某条命令退出，与沙箱本身退出是两个不同事件。适配器重启后，先根据提供方实例清单恢复资源账本和墓碑，再开放准入。无法识别归属的资源留待核对，持续冻结相应容量。回退到 Pod 后端旧版本或切换后端前，需要先排空，再同时核对会话存储和实际资源。

### 沙箱一次激活期间的存储隔离

占位 Pod 预留 CPU 和内存。后端单独检查租户配额和所选存储类的可用容量，决定存储准入。同一租户的两个沙箱也分别获得私有可写层和临时存储。只有显式授权挂接同一个持久工作区，且访问模式相容时，两个沙箱才可共享该工作区。只读基础镜像可在获准的信任域内复用。基础数据来自检查点或预热实例时，也需要同样的授权。[存储类、挂载与恢复](network-and-storage_zh.md)

| 操作 | 归属、记账与完成条件 |
|---|---|
| 创建或认领 | 创建可写层、分配临时存储或挂接卷之前，持久化租户、沙箱 ID、激活 generation、操作 ID 及获准使用的卷身份。每份分配只预占一次对应的存储配额。将提供方返回的每个资源句柄关联到该操作意图。进入就绪状态前，核对私有分配、目标挂载点、实际执行的访问模式和要求的限制。不支持所需隔离能力时，在校验阶段拒绝。如果挂接仅完成了一部分，在查明结果前保持会话待处理。 |
| 暂停、恢复或派生 | 保留的检查点在整个保留期内占用其所有者的配额。恢复和派生时重新授权每个制品及外部卷，并为新的激活分配独立的可写状态。只有存储提供方已阻止原挂接代际继续写入，或已确认原工作负载停止且卷已卸下，单写者工作区才可迁移。恢复或派生出的实例不能从保存的进程状态或挂载表继承写权限。 |
| 删除、重试或恢复清理 | 停止退役 generation 的访问，卸载并解除该代自己的挂接，回收其私有空间。复用底层存储前，驱动必须保证新逻辑分配中读不到前一使用者的数据。超时按结果未知处理。禁止重新分配状态未明的挂接，保留待确认部分的配额占用，直到检查确认清理成功。重试及迟到回调只可释放原分配和原挂接代际的资源。会话的挂接占用结束后，显式保留的卷仍占用其所有者的配额。只有该会话的一次性分配与挂接均已进入终态，才确认删除会话。 |

池和运行时状态可展示汇总值及清理状况。会话清单保存私有分配的标识和恢复状态。节点或适配器重启后，要从操作意图记录和提供方观测重建该状态，才可复用受影响的写入权或底层存储分配。

## 验收场景

| 场景 | 实现需要给出的可观测证据 |
|---|---|
| 一次预留，运行多个沙箱 | 在真实 Kind 集群中展示调度器看到的占位 Pod 请求量、kubelet 分配量以及适配器回读值。在具备真实运行时的宿主机上创建多个 VM 会话，测量由会话导致的 Kubernetes 对象和写入数变化。演示原生创建、来宾内执行命令与删除。 |
| 驱逐、分区、替换 | 保留正在执行工作的来宾，观测到占位丢失或新鲜度时限到期后阻止新创建。预留 CR 的 UID 保持不变、Pod UID 改变，只有取得新的分配证据后才恢复准入。恢复期间重放过期的在位事件和旧操作。 |
| 争抢最后一份容量 | 并发发出两次创建，它们各自都能放入剩余容量，但预算之和超出容量。确认只持久化一笔占用，另一个请求在准入前得到明确拒绝。在节点已应用容量、状态尚未写回时重启代理，重复此验证。 |
| 在结果不确定时崩溃 | 创建 VM 后丢弃响应，重启 WorkloadManager，在旧创建仍阻塞时重试删除。确认每个 generation 仅有一个实例、资源占用只释放一次、迟到操作不会重新创建实例，且 outbox 仅有一条终态事件。 |
| 存储复用与恢复期间保持隔离 | 给两个沙箱配置相同的来宾挂载路径，写入可区分的私有数据。分别在同一租户和不同租户中验证。只有持有相应授权才能重新打开保留工作区。在挂接后丢弃响应，在支持时执行恢复或派生，并重试删除旧 generation。检查来宾可见内容、挂接写入代际和配额记录，确认各私有层保持隔离，替代写入者须等待原写入者已被隔离，旧清理不能卸下新挂接，且各项占用在其各自生命周期结束时仅释放一次。 |
| 查看与移除 | 在来宾运行期间重建预留 CR，确认准入与会话不受影响。使用节点的上报凭据尝试上报其他节点的池或修改由控制器负责的字段，确认被拒绝。排空并删除池，确认预算占用、运行时实例、临时挂接、占位 Pod 及预留状态 CR 均已清理。 |

上述场景是建议的验收标准。可在 Kind 上使用模拟运行时检验操作次序和故障处理。来宾启动、cgroup 归属、内存开销及回收过程需要在真实运行时宿主机上取证。
