---
title: "AgentCube Next sandbox architecture"
authors:
  - "@VanderChen"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-11-30
last-updated: 2026-12-07
status: draft
tracking-issue: https://github.com/volcano-sh/agentcube/issues/430
---

# AgentCube Next sandbox architecture

[简体中文](README_zh.md)

## Summary

An installation runs one of three sandbox forms: a Kubernetes Pod per sandbox, a Kata microVM on a pool node, or a sandbox managed by a snapshot-capable node runtime. A client creates a session, connects to an authorized endpoint, and accesses its workspace through the same AgentCube contract. The operator selects the form for the installation. A client can require a capability such as persistent workspace attachment or resume. The Workload Manager rejects a requirement the installation cannot meet.

On a pool node, Kubernetes reserves capacity through one ordinary **placeholder Pod**. The **node adapter** launches and accounts for real sandboxes independently of that Pod. Losing the reservation closes admission. Deleting a sandbox releases one session's resources. Neither operation implies the other. This distinction lets an operator run sandboxes alongside ordinary Kubernetes workloads without making the API server part of every pool session's lifecycle.

This draft revises Pierre Gong's placeholder-Pod proposal at its original path. It retains the controller-managed Pod, Workload Manager inventory, node management and Router/proxy split. It incorporates the deployment model and failure contracts from AgentCube Next. The design describes intended behavior. The current Pod backend and upstream runtime features provide evidence for individual choices. Conformance of the complete system is an acceptance criterion. [Original proposal and review](https://github.com/volcano-sh/agentcube/pull/524) · [AgentCube Next reference design](https://github.com/vanderchen/agentcube/blob/2a40b5ad57377f0522e5475b646ae0f6091e8f01/docs/proposals/agentcube-next/README.md)

| Design chapter | Question it answers |
|---|---|
| [Reservation and sandbox lifecycle](capacity-and-lifecycle.md) | Who owns a placeholder, what does its status prove, and who can admit or destroy a real sandbox? |
| [Network and storage](network-and-storage.md) | How do routing, storage isolation and workspace attachment work on each form? |
| [Identity and observability](identity-and-observability.md) | Who may act for a session, how are credentials confined, and how does an operator explain a failure? |
| [openJiuwen Swarm integration](openjiuwen-swarm.md) | How does a Swarm tool call reach AgentCube with the behavior the existing sandbox provider expects? |

## Motivation

Issue #430 describes the coupling between Kubernetes scheduling, warm-pool occupancy and the lifecycle of short-lived sandboxes. A real warm Pod is useful when an installation wants Kubernetes quota, scheduling, networking and storage for each sandbox. An installation with many short sessions can instead reserve capacity at node granularity and use the runtime to create individual sandboxes. In that configuration, a Pod listing answers an infrastructure question. The session inventory must still answer a developer's question about a particular sandbox, including after a node or a caller restarts. [AgentCube issue #430](https://github.com/volcano-sh/agentcube/issues/430)

### Goals

- Keep the Pod path usable with its existing AgentRuntime and CodeInterpreter clients. Give the three forms a shared session, routing and workspace contract, with explicit capability checks for template and runtime features.
- Make reservation health inspectable in Kubernetes. Keep live inventory, session credentials and per-sandbox events off the pool's Kubernetes write path. Admission must remain safe when a cached pool summary is stale.
- Bind ingress, egress policy, volumes and telemetry to the tenant and current sandbox generation. Reuse the same authorization decision and correlation keys on every form.
- Isolate each sandbox's writable storage from other sandboxes, including those in the same tenant. Share a workspace only through a scoped grant. Require the backend to enforce the requested access mode and retention rules before reporting readiness.
- Allow a Swarm deployment to select AgentCube in place of its Bubblewrap runtime while retaining the tool and workspace semantics on which callers rely.

### Non-goals

- A mixed-backend installation, transparent migration of live sessions between forms, or a different runtime for each request.
- A general PodSpec-to-VM translator, a new scheduler for ordinary Kubernetes workloads, a new VMM, CNI, CSI driver or distributed filesystem.
- Universal support for memory snapshots, shared writable volumes or every Kubernetes volume source. Profiles declare their requirements and runtimes report their capabilities.
- A fixed startup-latency promise, a compulsory OpenShell installation, or changes to the Swarm orchestration or tool protocol.

## User stories

| Actor and action | Observable outcome |
|---|---|
| A platform operator reserves part of a mixed-use node. Later, the placeholder Pod is replaced while sessions are running. | The scheduler accounts for one reservation. The operator can see which Pod UID kubelet admitted and which capacity the node acknowledges. New admissions close on loss of that evidence. Existing sessions keep their identities. The replacement passes its own gate. |
| An existing Pod-backend customer upgrades AgentCube and invokes a CodeInterpreter with its existing SDK, template, identity and volume settings. | The Pod installation continues to serve that request without pool components. A customer using a pool installation gets an explicit capability error for an unsupported required template field before resources are committed. |
| An agent developer writes a file, disconnects, and reconnects to a running sandbox. A second tenant guesses the session ID. | The first caller sees the same workspace on reconnect. The second cannot route traffic or attach the volume. A new session receives the previous data only through an authorized retained-volume attachment. |
| Two agents in the same tenant use identical project names. Their owner later grants the second agent read access to one retained workspace. | Each agent initially sees only its own writable layer and scratch. After the grant, the second sees the selected workspace read-only through both shell and file tools. Their other files remain private. |
| An SRE investigates a tool timeout after a node restarts. | One trace or request ID connects the Swarm call, authorization decision, proxy and runtime outcome. The SRE can distinguish loss of capacity, an unreachable sandbox, a policy denial and an unknown command outcome without inspecting command bodies or credentials. |
| A Swarm operator replaces the local Bubblewrap runtime for a workspace. | File, shell and code tools still use jiuwenbox. The selected AgentCube session owns the execution and file state. A disconnected client can recover supported operations. An ambiguous command result never triggers a second local execution. |

## Architecture

~~~mermaid
flowchart TB
    Client["SDK or Swarm via jiuwenbox"] --> Router["Router"]
    Client --> WM["Workload Manager"]
    Router --> WM
    WM <--> Store["Session inventory and outbox"]
    WM -->|Pod installation| AS["agent-sandbox"]
    AS --> Pod["Sandbox Pod"]
    WM -->|Pool installation| Adapter["Node adapter and local ledger"]
    Adapter -->|B| Kata["containerd and Kata"]
    Adapter -->|C| Stack["Snapshot-capable node stack"]
    Router --> Proxy["Sandbox proxy contract"]
    Proxy --> Pod
    Proxy --> Kata
    Proxy --> Stack
    Class["SandboxPoolClass"] --> PC["Pool controller"]
    PC --> Pool["SandboxPool"]
    PC --> Carrier["Placeholder Pod"]
    PC --> View["PlaceholderReservation"]
    Carrier -->|kubelet allocation| Agent["placeholder-agent"]
    Agent -->|fenced capacity handoff| Adapter
~~~

The alternatives in the diagram describe different installations. The Pod backend remains the proposed default. Each pool deployment configures one runtime family on its nodes. The Workload Manager owns durable session transitions in Redis or Valkey, including the selected target and generation. The Router authenticates invocations and resolves the endpoint from that record. A proxy may run in a Pod sidecar, on the node or inside a compatible runtime service. Whatever its placement, it accepts only a currently authorized binding. Node addresses, Pod IPs and local file paths stay internal.

| Contract | A · Pod per sandbox | B · Placeholder and Kata | C · Placeholder and snapshot-capable node stack |
|---|---|---|---|
| Lifecycle authority | Workload Manager drives agent-sandbox objects and observes the resulting Pod | Workload Manager calls the node adapter, which drives containerd/Kata | Same adapter contract with the runtime's create, inspect, delete and advertised snapshot operations |
| Reservation and admission | Kubernetes schedules a real Pod or supplies a warm one | Scheduler and kubelet admit the carrier. The adapter atomically charges sessions to that capacity | Same reservation gate. The adapter accounts for runtime reservations and reconciles against the stack's inventory |
| Network and storage | Pod network, optional proxy sidecar, Kubernetes-backed volumes | Private guest link to a node proxy, OCI root and adapter-managed workspace | Runtime endpoint and image/workspace handles translated by the adapter |
| Storage isolation | A sandbox Pod has private writable layers and scratch. The Pod backend resolves permitted PVCs in the tenant namespace | Each guest receives its own writable root and scratch. The node adapter attaches only the volumes covered by its grant | An authorized immutable snapshot base may be shared. Each restored or forked instance gets a private writable layer and fresh grants for external volumes |
| Restore | Reconnect to a live Pod. Reattach retained data where supported | Reconnect to a live VM. A new VM requires a fresh boot and authorized storage | Restore only under a compatible profile. Rebind network, credentials and storage to the new generation before routing |

The deployment records its selected backend alongside the inventory. A rolling upgrade reads legacy Pod records on Form A. A form change requires stopping admission, draining sessions and reconciling runtime inventory, routes and outstanding attachments before pointing the new installation at the store. A mismatched live record or unresolved cleanup blocks the switch.

Only Form A creates Kubernetes objects for each sandbox. B and C can reference storage prepared separately by an operator. A request that would require creating Kubernetes objects per pool sandbox must select another supported storage arrangement or fail validation. Reconnect retains a live generation. Restore or replacement obtains a new generation. The reservation's Pod UID has an independent lifetime.

### Changes to PR #524

| Topic in #524 | Decision in this revision |
|---|---|
| `SandboxPoolSet`, `SandboxPool`, `SandboxGroup` | `SandboxPoolClass` selects nodes and declares pool policy. `SandboxPool` represents the reservation on one node. A proposed namespaced `PlaceholderReservation` reports the current carrier's observed state. Session grouping belongs to the session layer. |
| The placeholder “hosts” VM instances, with a Task API in the placeholder agent | The Pod is the scheduler's reservation. A separate adapter owns the real runtime objects. An ordinary pause carrier is sufficient. An optional no-op shim can reduce carrier overhead without becoming a dependency of the sandbox lifecycle. |
| How a client chooses the Pod or VM track | Backend and runtime selection belong to deployment configuration. The Workload Manager owns the choice and capability checks. The Router and SDK use the resulting session binding. |
| VM node proxy and Redis inventory | Extend the proxy contract to all three forms. Retain one durable session record, and distinguish the node ledger, routing binding and Kubernetes observation in recovery. |
| E2B compatibility and fast readiness | E2B is a possible client surface. Swarm integrates through its own runtime adapter. Readiness has explicit network, storage and identity conditions. Performance must be measured for each form and workload. |

## Acceptance

The decisive test is to replay the **same client scenario** against each form advertising the required capabilities. Create a sandbox, execute a workspace write, reconnect, read the bytes, attempt access as another tenant, delete the session, and try the old route again. The owner sees the same file while the session is live, the second tenant is denied, and deletion fences the route before another session can reuse its network or storage resources.

To qualify storage isolation, run two same-tenant sessions and one session in another tenant. Write distinct markers, grant read-only access to one workspace, and attempt writes through both shell and file APIs. Verify private data is invisible outside its sandbox, sharing exposes only the granted data, and recycling scratch cannot reveal a previous occupant's marker. After loss of a single writer, a new writer waits for positive fencing evidence. [Storage contract and qualification cases](network-and-storage.md)

Pool-specific acceptance adds concurrent admission at the last available slot, carrier replacement during a live session, and recovery from a lost create or delete response. Count API writes by object and identity during a session burst. Reservation maintenance may write at node cadence. There must be zero per-session Kubernetes writes, including Events or status exported at one write per session. A Kind exercise can establish Kubernetes behavior. The same checks on real Kata and on the selected snapshot runtime are needed to establish VM accounting, isolation and recovery. The four chapters define the failure observations and capability-specific cases.

Two choices require evidence from a deployment. A Pod-side proxy can mediate privileged egress only with an independently enforced fence around workload traffic. A snapshot-capable stack can advertise restore only when it can replace captured identities and re-establish exclusive storage ownership. Both choices have explicit rejection behavior so that a failed capability check remains visible to the client.
