# 在 AgentCube 中运行 JiuwenSwarm 工具

[English](openjiuwen-swarm.md)

一位 JiuwenSwarm 用户让代码 agent 读取输入、运行工具并返回输出。这三个操作必须看到同一个工作区。另一位用户即使使用同名项目，也应看到各自独立的工作区。本设计保留 JiuwenSwarm 的工具接口，用 AgentCube 会话替换 JiuwenBox 背后的 Linux Bubblewrap（`bwrap`）执行器。一次 AgentCube 安装可以用 Pod、Kata 虚拟机或支持快照的运行时承载会话。Swarm 连接到其中一套安装，使用该安装声明支持的能力。

## 替换发生在哪一层

在 JiuwenSwarm 提交 `7104ef6` 中，Deep 和 Code 适配器共用 `create_sandbox_sysop_card`。它生成的操作卡携带提供方类型、隔离范围和启动参数。`jiuwenbox` 的文件系统、Shell 和代码提供方调用 Swarm 随附的 JiuwenBox HTTP 服务。`SandboxManager` 接受 `sandbox_runtime: bwrap`，将运行时记为 `process`，把操作分派给 `ProcessRuntime`，由它通过 Bubblewrap 启动沙箱守护进程。该管理器也可以将请求分派给独立的 Conch 或 Lite 适配器。[Swarm 操作卡构造函数](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenswarm/server/runtime/agent_adapter/sysop_builder.py#L965-L1123) · [锁定版本的提供方](https://github.com/openJiuwen-ai/agent-core/blob/15aacd524a42f900a2836484e63cbec7f7fb6d72/openjiuwen/extensions/sys_operation/sandbox/providers/jiuwenbox.py#L390-L556) · [运行时分派](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenbox/src/jiuwenbox/server/sandbox_manager.py#L130-L144) · [进程运行时](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenbox/src/jiuwenbox/server/runtime/process.py#L2671-L2794)

在随附的 JiuwenBox 里，给 `RuntimeAdapter` 的分派逻辑增加 `AgentCubeRuntime`。运维人员在 Swarm 选择拟新增的 `sandbox.type: jiuwenbox-agentcube`。操作卡构造函数选用现有的 `jiuwenbox` 提供方，将其创建选项设为 `api_sandbox_runtime=agentcube`。服务校验该值后选用新适配器。端点解析、`/sandbox enable`、状态查询、策略更新和清理也要支持这一配置。此时 JiuwenBox 服务充当网关，启动时检查 AgentCube 身份、模板和必需的能力，运行环境可以不安装 Bubblewrap 可执行文件。如果某个工具必须使用沙箱，而远程端点或操作卡缺失，Swarm 进程会返回配置错误。`/sandbox status` 展示实际生效的提供方、工作区策略和不可用的操作。[适配器契约](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenbox/src/jiuwenbox/server/runtime/base.py) · [端点配置](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenswarm/common/config.py#L5028-L5068) · [启用与停用处理](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenswarm/server/management/sandbox.py#L265-L382) · [Swarm 如何选择操作模式](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenswarm/server/runtime/agent_adapter/interface_deep.py#L9654-L9702)

```text
Swarm 工具 → 文件系统 / Shell / 代码提供方 → JiuwenBox HTTP → AgentCubeRuntime
    创建、查询、删除       → WorkloadManager → 会话与运行时生命周期
    执行命令、作业、文件   → Router → 会话代理 → 沙箱工具服务
```

现有 JiuwenBox 客户端可以发送预先配置的服务 Bearer 令牌。共享令牌只能标识调用服务。在多租户网关中，受信任的 Swarm 服务端认证调用方、确定其所属的运行实例（run），并为 JiuwenBox 签发或换取短期有效的签名委托凭据，其中包含租户、主体、agent、运行实例、允许的操作和到期时间。JiuwenBox 认证调用服务、验证委托，再为对应租户和工作区取得权限范围更小的 AgentCube 授权。受众、租户或运行实例不匹配时，网关拒绝请求。工具参数中的身份声明不能作为身份来源。单租户专用服务也可以使用运维人员绑定的主体，其权限仅限该租户。[现有提供方的认证实现](https://github.com/openJiuwen-ai/agent-core/blob/15aacd524a42f900a2836484e63cbec7f7fb6d72/openjiuwen/extensions/sys_operation/sandbox/providers/jiuwenbox.py#L304-L372)

对于这两类身份来源，网关都应先确认该运行实例获得授权，再查找会话。每次工具调用受该运行实例的权限、管理员批准的命名空间和模板、工作区授权及最长生存期约束。网关向 WorkloadManager 证明自身身份，访问 Router 时使用限定范围、带到期时间的会话凭据。宿主机路径、子网地址、服务提供方密钥和集群凭据均不得进入工具参数。用同一条 trace 关联 Swarm 运行实例、工具调用、JiuwenBox ID、AgentCube 会话和执行代际。日志记录操作、策略判定、耗时和结果类别。遥测默认不采集工具输入、文件内容、凭据或命令输出。[身份与可观测性](identity-and-observability_zh.md)

## 操作映射

| JiuwenBox 或 Swarm 操作 | AgentCube 契约及用户可见行为 |
| --- | --- |
| 创建、查询、列举 | 通过 CodeInterpreter 模板和 WorkloadManager 创建会话。只有工作区、凭据、路由和工具服务均可用时才返回 JiuwenBox ID 和 `ready` 状态。宿主机 PID 可以为空。拟新增的会话状态操作按所有者限定查询范围。列表结果按调用方的授权过滤。控制面暂时故障时返回不可用，并保留最近已知的生命周期状态。 |
| Shell 与代码 | 将提供方已有的参数向量连同超时、工作目录、环境变量和标准输入传给 Router。分别返回 `stdout`、`stderr` 和 `exit_code`，保留非零退出码和超时退出码 `124`。PicoD 已支持参数向量、超时、相对于工作区的工作目录及字符串环境变量。其 Python 数据面客户端中返回结构化结果的方法目前只发送参数向量和超时。SDK 需要为其余字段提供带类型的接口，执行协议需要支持标准输入和移除环境变量。确认请求指定的工作目录存在，以保持工具的原有语义。 |
| 后台作业、取消与流式传输 | 将调用方指定的作业 ID 与会话代际绑定。沙箱工具服务负责取消整个进程树、提供状态并限制输出量。用作业 ID 和输出游标重连。仅返回在客户机内有实际含义的进程标识。收到作业终态后才能确认取消成功。客户端断开后作业仍有可能运行。实现 JiuwenBox 的后台执行、列表、状态和终止响应，以及每个工具文档约定的流式格式。 |
| 文件 | 读、写、二进制上传与下载、追加、列举和搜索均受工作区授权约束。现有 SDK 支持上传、下载和基本目录列表。由客户机文件服务支持递归列举、过滤、有界搜索、重试只生效一次的追加和流式传输，保留提供方使用的模式、元数据和错误格式。在授权范围内规范化客户机路径，Shell 与文件操作都应遵守只读子目录限制。 |
| 停止、启动、重启与删除 | 现有 SDK 的 `stop()` 会删除会话。仅当 AgentCube 声明支持恢复且已验证哪些状态可以恢复时，JiuwenBox 才提供暂停与恢复。冷重启要求显式创建新代际并具备可恢复的工作区。遇到不支持的生命周期操作，先返回能力错误，不修改状态。删除具有幂等性，确认运行时清理完成后才算成功。删除失败时，网关保留待删除记录。 |

已有 Python SDK 支持创建、按会话 ID 重新连接和删除。即使控制面客户端的删除调用返回 false，高层 `stop()` 仍会丢弃句柄。网关应保存持久化的待删除记录，直至由所有者授权的删除成功，或已确认会话不存在。所引 WorkloadManager 路由支持创建、更新 TTL 和删除。本集成还要求支持持久化的幂等创建、会话状态查询和作业控制。[AgentCube SDK](https://github.com/volcano-sh/agentcube/blob/54e30e4a8ddf92b6a2da46077588fc9ff757bab5/sdk-python/agentcube/code_interpreter.py#L100-L212) · [删除结果处理](https://github.com/volcano-sh/agentcube/blob/54e30e4a8ddf92b6a2da46077588fc9ff757bab5/sdk-python/agentcube/clients/control_plane.py#L149-L171) · [控制面路由](https://github.com/volcano-sh/agentcube/blob/54e30e4a8ddf92b6a2da46077588fc9ff757bab5/pkg/workloadmanager/server.go#L128-L134) · [PicoD 命令执行](https://github.com/volcano-sh/agentcube/blob/54e30e4a8ddf92b6a2da46077588fc9ff757bab5/pkg/picod/execute.go#L37-L52) · [JiuwenBox 路由](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenbox/src/jiuwenbox/server/routes/sandbox.py#L78-L279)

## 工作区与策略兼容性

Swarm 现有的 `mount` 模式让工具能够访问选定的宿主机目录，也可以在可写目录内划出只读子目录。远程执行时，运维人员把批准的项目、技能、上传文件和团队产物根目录映射为客户机逻辑路径。只读输入来自不可变产物或只读挂载，写入落到租户范围内的工作区。需要实时看到宿主机文件变化的调用方使用共享卷。接受副本的调用方显式选择导入与导出模式，在工具结果中取得输出版本或摘要。导出有冲突时返回错误。要求实时挂载的请求不能通过提供副本来满足。创建会话前应拒绝不兼容的请求。仅有宿主机绝对路径不能获得访问权。[Swarm 挂载与命令排除语义](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/docs/en/SlashCommands.md#L758-L784) · [网络与存储](network-and-storage_zh.md)

每个 agent 默认获得私有的可写工作区。共享根目录须由其所有者显式授权。团队授权指定租户、工作区 ID、agent 或运行实例、允许访问的子树以及读写模式，随上级委托到期。例如，审阅 agent 可以读取 `/team/inputs` 并写入自己的临时目录，构建 agent 可以向 `/team/results` 发布结果。每个 agent 有独立的会话和挂载视图。如果把挂有可写卷的解释器复用于只有读权限的审阅 agent，后者就能经 Shell 获得构建 agent 的访问权限。由存储驱动通过挂接代际约束单写者。撤销或降低权限时，先让受影响的会话停止相关操作，阻断已打开的可写句柄，再确认新的挂载视图已经生效，最后才确认权限变更完成。删除会话会回收私有临时空间，保留型工作区的数据只解除挂接。

在复制模式下，网关校验调用方对选定输入根目录的读权限，把一个不可变版本导入私有暂存区，并记录基准版本。凡是路径解析后超出授权根目录的条目，无论来自链接还是归档文件，都予以拒绝。导出时再次检查调用方对目标根目录的当前授权，校验每条相对输出路径，再以目标版本仍等于预期值为条件提交清单。如果出现并发编辑，返回冲突，授权调用方仍可取回暂存的结果。重试已成功的导出会返回已记录的版本。写权限被撤销后，该 agent 不能发布暂存的副本。只有在导出提交成功且其他 agent 获得该版本的访问权后，它们才可见这些修改。

把每条生效的文件系统、进程、资源和网络约束映射到所选模板及会话策略。无法映射时，拒绝请求并指出字段名。Swarm 目前支持通过命令排除规则把匹配的命令交给宿主机执行，也支持出错时回退到宿主机。对于仅允许远程执行的工作区，启用或热更新配置时都应拒绝这些设置。工具如果要求远程隔离，遇到提供方错误就终止本次请求，这同样适用于 agent 重建和重连。运维人员可在迁移前审查配置中的不兼容项。继续沿用现有的 Linux agent 服务端平台限制，其他平台需单独取得兼容性证据。[Swarm 提供方封装](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenswarm/server/runtime/no_host_fallback_jiuwenbox.py#L78-L136)

## 归属、重试与恢复

- Swarm 提供方根据已认证的租户、agent 的隔离范围、工作区授权修订号和代际生成稳定的创建键。JiuwenBox 在持久化映射中保存此键、自身的沙箱 ID、远程安装标识、会话 ID、已观察到的状态和待处理操作。WorkloadManager 按租户和创建键对请求去重。同一创建键对应不同请求摘要时拒绝重试。同一 agent 范围内并发的文件、Shell 和代码调用共用一次创建。每个团队成员分别取得共享工作区的授权。
- JiuwenBox 目前启动时创建空的内存登记表，正常关闭时销毁已登记沙箱。远程会话映射应保存在临时描述文件目录之外。滚动重启时，另一个网关实例取得租约，按创建键或会话 ID 核对实际状态。每次查找都重新检查所有权、策略修订号和代际。网络重试在管理器的全局锁之外执行。因升级而关闭的实例交还租约。显式关闭会话时触发删除，租约到期时按既定清理策略决定是否删除。AgentCube 配置的最长生存期限制孤儿会话的保留时长。Swarm 的空闲超时遵循独立的活动策略，需检查执行中的操作和作业。未收到存活探测应答时，推迟空闲回收。[管理器启动与关闭](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7104ef605224b96277d41db18276476f565a8544/jiuwenbox/src/jiuwenbox/server/sandbox_manager.py#L216-L359)
- 现有提供方收到特指沙箱缺失的 404 时，可能重建沙箱并重试。使用 AgentCube 配置时，每次重放前先检查操作是否已经送达。给命令执行、文件追加和导出分配限定范围的操作 ID。重试返回已记录的结果或已有作业。无法确定结果时，返回“结果未知”及操作 ID。文件不存在按文件错误处理。会话丢失时返回“会话已丢失”，必须显式恢复工作区才可创建新代际。授权被拒会立即结束请求。容量不足时，可用同一创建键按有上限的退避策略重试。[提供方重试逻辑](https://github.com/openJiuwen-ai/agent-core/blob/15aacd524a42f900a2836484e63cbec7f7fb6d72/openjiuwen/extensions/sys_operation/sandbox/providers/jiuwenbox.py#L922-L999)

## 切换提供方与验收

每个使用中的 Swarm 绑定固定到原提供方，新配置仅对新绑定生效。迁移已有项目时，先停止提交工具操作，等待作业完成或确认取消成功，导出工作区或确认共享工作区可用，关闭旧绑定，再建立新绑定。回滚时，按同样的步骤从新提供方切回。AgentCube 的数据面形态在安装时选择。更换形态前须排空该安装的会话。能力受限的部署可逐项声明支持的能力供评估。要作为某个工作负载的 Bubblewrap 替代方案，该负载用到的每项操作与策略语义都必须通过以下契约检查。

| 场景 | 验收证据 |
| --- | --- |
| 同一运行实例调用三类工具 | 分别在 Bubblewrap 和每种 AgentCube 形态下，在子目录执行 Shell 命令，经文件提供方读取其二进制输出，再由代码使用该输出。比较字节内容、退出码、标准错误、超时和工作目录。用相同输入记录从创建到收到首个结果的延迟，以及会话就绪后再次调用的延迟。 |
| 两个 agent 与两个租户 | 同一 agent 范围内并发的首次调用只创建一个会话。在第二个租户创建同名项目，确认两个租户的 agent 都无法列举或读取对方的文件。在第一个租户内，把一个子树分别授权给读者和写者。经两个会话的 Shell 和文件 RPC 分别检查读写操作，包括在只读子目录下读取、写入、重命名和删除。写者仍打开文件时撤销其授权，确认在重新分配访问权前后续写入已被拒绝。凭据过期、访问授权外路径和试图访问未获准的出站目的地时，均有能关联到相应请求的拒绝记录。 |
| 并发复制与导出 | 给两个 agent 分别提供版本 1 的副本。提交第一个 agent 获准发布的输出，再验证第二个 agent 以版本 1 为预期值导出时会收到冲突。第一个 agent 重试导出得到相同版本。拒绝授权已撤销的导出，也拒绝解析到共享根目录外的输入条目。对比工作区摘要，确认另一个 agent 无法访问私有暂存区。 |
| 应答丢失与重启 | 分别在创建、追加、命令执行和删除之后中断应答。核对后应只有一个会话，只追加一次，能取回命令结果或得知结果未知，最后完成清理。在作业运行期间重启 JiuwenBox，确认没有重复执行，没有在 Swarm 宿主机执行，也没有提前触发空闲回收。 |
| 策略与切换 | 在缺少相应能力的配置下提交宿主机命令排除、挂载、后台作业控制及快照操作。核对错误是否指向具体字段。排空旧绑定，比较工作区摘要，再回滚，确认没有遗留的会话、路由或可写挂接。 |

以上是针对拟议契约的验收场景。通过阅读源码可以确认当前调用路径和 API 形式。运行时兼容性、隔离性和延迟则需要对应部署的 trace 和运行结果来验证。
