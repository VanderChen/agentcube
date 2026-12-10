---
title: "openJiuwen 与 AgentCube 标准 E2B 对接 V2 架构设计"
authors:
  - "@VanderChen"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-12-09
last-updated: 2026-12-10
status: draft
---

# openJiuwen 与 AgentCube 标准 E2B 对接 V2 架构设计

> **作者**：`@VanderChen` · **日期**：2026-12-10 · **状态**：`draft`（设计终稿待审，批准后进入分期实施）

## 一、背景与要解决的问题

早期 PoC 验证了 `JiuwenSwarm -> agent-core -> AgentCube -> SIG agent-sandbox Pod` 端到端链路，但跨仓架构与代码检视暴露出 4 类根本性缺陷：

1. **边界失焦与架构错位**：在无状态的 `agentcube-router` 进程内硬塞 RWO PVC + `flock` 的 E2B+ 产物存储（破坏水平扩容且 Swarm Agent 并未真正接线使用），同时为 openJiuwen 未消费的 49999 有状态 Jupyter Kernel 维持了额外镜像、双令牌与明文环境变量。
2. **分层破窗与特判扩散**：`agent-core` 的 `core/gateway.py` 反向导入 `extensions/` 并硬编码 `if launcher_type == "e2b"` 平行旁路；`JiuwenSwarm` 在 13 个文件中散落了 78 处 `agentcube` 特判，且同步释放 + 手动 `_flush_agentcube_releases()` 存在漏释放路径。
3. **热路径性能与正确性硬伤**：AgentCube Router 每次数据面代理请求都全目录 `os.ReadDir` + `os.ReadFile` 扫盘、Kubelet `readinessProbe` 绕过 `codeInterpSync()`、`ReadTimeout: 30s` 截断长流式请求、WLM 靠倒拨 `lastActivity` 实现初始化超时、`GET /v2/sandboxes?metadata=...` 缺少一层 URL 解码；`agent-core` 每次工具调用都串行加锁 + 同步建表查 SQLite + 远端 `get_info` RTT，且存在密钥轮换后 404 永久卡死、取消回滚无 `asyncio.shield`、大脚本触发 `E2BIG` 等 Bug。
4. **企业版多副本不可用**：PoC 将会话绑定写入 Pod 本地 SQLite，在 JiuwenSwarm 企业版多副本弹性伸缩下，跨 Pod 请求会丢失绑定、并发双建并产生孤儿沙箱；本 Pod 回收适配器还可能误杀其他 Pod 正在使用的同一会话。

## 二、核心设计原则

本版 V2 设计严格遵守 4 项原则：

1. **AgentCube 零 openJiuwen 特化**：AgentCube 只通过兼容**标准 E2B 协议**服务 openJiuwen 及任意标准 E2B 客户端，绝不为 openJiuwen 增加私有扩展协议或特化分支。
2. **彻底舍弃 E2B+ 产物扩展**：移除 `/extensions/agentcube/v1`、Router 内 RWO PVC + `flock` 产物存储、Swarm 侧 `agentcube_extensions.py` 与双次能力发现。Router 回归纯无状态数据面与控制面代理。
3. **彻底移除 49999 有状态 Jupyter Kernel**：AgentCube E2B 仅支持单端口 `envd`（49983）与单令牌 `EnvdAccessToken`（经 Router `/init` 注入）。移除 `agentcube_server.py`、`TrafficAccessToken` 明文注入及 `agent-core` 对 `e2b-code-interpreter` 的依赖（改用纯 `e2b`）。
4. **优先解决企业版多副本会话绑定**：针对对接 AgentCube 引入的新绑定状态问题，优先基于 JiuwenSwarm 企业版既有 Redis 基础设施构建分布式绑定与防双建/防误杀机制，单机/个人版通过同一存储抽象保留本地 SQLite 默认实现，不强行改造个人版历史目录结构。

## 三、核心架构选型与权衡摘要

| 决策项 | 备选方案 | V2 采纳方案 | 核心理由 |
| --- | --- | --- | --- |
| **Router API Key 热加载** | A. K8s Secret Informer<br>B. Secret 挂载卷锁定 `..data` 单版本原子快照 + 30s 兜底 + 读错有界 fail-closed | **B（锁版本挂载卷内存快照）** | K8s `list/watch` 不支持 `resourceNames`，Informer 需授予整 namespace `secrets` 读权扩大风险面；B 零额外 RBAC、通过 `EvalSymlinks(..data)` 消除版本撕裂、区分合法空快照与读错（超宽限 fail-closed）；明确声明 kubelet 30–60s 同步窗口。 |
| **数据面撤权响应码与顺序** | A. 先查 `ownerEnabled` 返 404<br>B. 空 Token 门禁(401) → 会话存在(404) → Token 匹配(401) → `ownerEnabled`(403) | **B（空 Token 401 → 404 → 401 → 403）** | 既满足标准 E2B 过期会话返 404，又让被撤权的合法会话明确收到 `403`，避免客户端误删绑定。 |
| **WLM 初始化超时与 GC 互斥** | A. `StoreSandbox` 直接设 30s（会误杀慢拉镜像）<br>B. 新增 `session:init_expiry` ZSet<br>C. 三阶段 `session:expiry` + 单 Lua（同脚本写 `idle`）+ `ClaimSandboxForGC` 双向互斥与退避防饥饿 | **C（三阶段 + 单 Lua + 无饥饿 GC Claim）** | 消除倒拨 `lastActivity` hack、崩溃漏写 `idle` 窗口与 GC/翻转 TOCTOU 误删；认领时推进 score 至退避重试时间避免失败项饿死后续到期会话，不新增索引 ZSet。 |
| **agent-core 架构集成** | A. 在 `SandboxGateway` 外再包一层 `E2BGateway`<br>B. 复用 `SandboxEndpoint._runtime`，新增独立 `AbstractBindingStore`（不改既有 `AbstractSandboxStore`），建立 `SandboxLifecycleError` 透传 | **B（统一主路径 + 独立 BindingStore）** | 彻底消除 `core -> extensions` 反向依赖与硬编码，100% 保留 `InMemorySandboxStore` 与既有 `pre_deploy`/`adx`/`jiuwenbox` 契约，解决 Gateway 吞掉类型化异常问题。 |
| **企业版多副本会话绑定** | A. 本地 SQLite + 粘性路由<br>B. 纯服务端 E2B `metadata` 反查<br>C. 复用 `extensions/redis` 注入 `RedisBindingStore`（`noeviction`/持久化前置校验 + 全 5 态 `PERSIST` + 单 Key Lua CAS 全原语 Fencing + Redis `TIME` 与时钟跳变/启动隔离守卫 + 租约续期 + 失租原子裁决 + `BindingReaper` 后台补偿与 `READY` 权威清理） | **C（共享 Redis + 全原语 Fencing + 后台权威补偿）** | B 无法防并发双建；A 破坏水平扩容；C 兼顾跨 Pod 互斥、崩溃/取消自动补偿、单 Key 兼容 Redis Cluster 与零 AgentCube 特化；全 5 态 `PERSIST`（`PTTL == -1`）绝不靠 TTL 变 ABSENT；全入口覆盖 + `external_required` 物理杜绝回退 SQLite。 |
| **Swarm 多副本释放语义** | A. 保留 `cleanup()` 一律发远端 `DELETE`<br>B. 显式 `ReleaseScope` 拆分为 `LOCAL_DETACH`（`cleanup`/LRU/停机）与 `REMOTE_TERMINATE`（显式业务删除） | **B（`ReleaseScope` 拆分）** | 根治多副本下 Pod A `cleanup()` / 空闲淘汰 / 停机误杀 Pod B 活跃会话的隐患；配合 `SandboxReleaseCoordinator` 消灭手动 `_flush_agentcube_releases` 漏释放。 |

## 四、目标仓库与参考基线

| 目标仓库 | 干净基线分支 / Commit | 受影响组件 |
| --- | --- | --- |
| `agentcube` | `upstream/main` · `d0a54e32f85d1ebe75b3b402b8c108818c61ae82`（审阅起算 `8313968e3828edcc36bc1f88411bf4a378de00d4`） | `pkg/router/{server.go,handlers.go,e2b/}`、`pkg/workloadmanager/{e2b.go,handlers.go,workload_builder.go,server.go}`、`pkg/store/`、`pkg/common/types/sandbox.go`、`docker/Dockerfile.e2b-envd`、`manifests/charts/base/` |
| `agent-core` | `15aacd524a42f900a2836484e63cbec7f7fb6d72` | `openjiuwen/core/sys_operation/sandbox/{gateway/,launchers/base.py,sandbox_mixin.py,providers/}`、`openjiuwen/extensions/sys_operation/sandbox/providers/{e2b.py,adx.py,__init__.py}`、`pyproject.toml` |
| `jiuwenswarm` | `7104ef605224b96277d41db18276476f565a8544` | `jiuwenswarm/common/{sandbox_capabilities.py,agentcube_sandbox.py,config.py}`、`jiuwenswarm/extensions/redis/`、`jiuwenswarm/server/{handlers,management}/sandbox.py`、`jiuwenswarm/server/runtime/{agent_adapter/,mcp/}`、`jiuwenswarm/server/worker/`、`jiuwenswarm/agents/` |

## 五、提案文档索引

- **[详细架构与改造设计](DESIGN.md)**：三仓目标架构、缺陷闭环映射、AgentCube 标准 E2B 服务端与两层准入隔离/带外零突变收尾架构、agent-core 网关与 Provider 重构、企业版多副本绑定状态机、JiuwenSwarm 能力表收敛与分期交付计划。
- **[分层验证与真实 Kind 验收方案](VERIFICATION.md)**：静态/单元/契约/Kind 四层验收矩阵、K1–K7 真实 Pod 场景、既有 PoC 用例处置表与显式架构边界/剩余风险声明。
