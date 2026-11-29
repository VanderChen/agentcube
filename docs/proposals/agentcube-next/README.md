---
title: "AgentCube Next: Kubernetes Owns the Pool, AgentCube Owns the Sessions"
authors:
  - "@VanderChen"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-11-29
last-updated: 2026-11-29
status: draft
tracking-issue: "#430"
---

# AgentCube Next: Kubernetes Owns the Pool, AgentCube Owns the Sessions

## Summary

Today every AgentCube session is one Kubernetes Pod. Creating a session means
writing objects to the API server, waiting for a controller, for the scheduler
and for kubelet. This proposal adds a second way to run sessions on the same
cluster:

- An administrator reserves part of a node for sandboxes. One ordinary Pod per
  node, the **placeholder Pod**, holds that capacity in the scheduler's books.
- AgentCube starts microVM sandboxes inside the reserved capacity by calling a
  small service on the node directly. Creating or deleting a session writes
  nothing to the Kubernetes API.

Kubernetes keeps doing what it is good at: nodes, scheduling, and accounting of
the reserved capacity. AgentCube places and tracks the sessions.

The existing Pod-per-session path stays. It behaves as it does today, apart
from two intended changes listed under
[Identity and observability seams](#identity-and-observability-seams). The two
paths sit behind one backend interface in the Workload Manager, and **a
deployment enables exactly one of them**.

This is the umbrella proposal. It fixes the architecture, the component
boundaries, the interfaces between them and the delivery phases. Each component
gets its own detailed proposal before it is implemented; they are listed in
[Implementation Plan](#implementation-plan).

**What has and has not been verified.** Nothing in this proposal has been built
yet. The design comes from reading the AgentCube code, Kubernetes, containerd,
Kata Containers and two snapshot-capable runtimes. The only experiments run so
far are five runtime spikes on one machine (see [Test Plan](#test-plan)).
In particular, these are designed but not yet exercised: driving containerd
from the node adapter (the spikes drove containerd directly), keeping sandboxes
in a containerd namespace that kubelet ignores, using runc as a stand-in for Kata on the same code path,
in-place resize of a placeholder Pod, the no-op shim, and the per-pool cgroup.

## Motivation

Issue [#430](https://github.com/volcano-sh/agentcube/issues/430) describes four
limits of the current design:

1. **Session creation is slow.** It goes through object creation, reconcile,
   scheduling, kubelet sync, image pull and boot. Warm pools hide this only
   until a burst empties the pool, because refilling goes through the same path.
2. **The API server is not built for many short-lived objects.** Each session
   costs several writes over its life cycle.
3. **Idle sandboxes waste resources.** A Pod per idle session holds CPU and
   memory.
4. **Capacity planning is mixed up with session life cycle.** "How much is
   reserved for agents" and "how many sessions exist now" are the same number.

Two observations of our own point the same way. Counting the writes in the
agent-sandbox controller code, claiming a sandbox from a warm pool alone takes
at least four API writes. And a warm pool holds real requests for sandboxes
that nobody uses yet.

The direction proposed in that issue is to split the two concerns: Kubernetes
owns the pool, AgentCube owns the sessions. The issue is an open discussion.
Proposal
[#431](https://github.com/volcano-sh/agentcube/pull/431) designs one half of it,
the node-level resource pool, and treats the component that creates sandboxes
as a black box. What is missing is the whole picture: how a create request
reaches a node, who decides whether it fits, what the session record looks
like, how the existing path keeps working, and in which order this can be
delivered. This proposal provides that picture and narrows the pool design to
what the first phase needs.

### Goals

- Run sandboxes in capacity that Kubernetes has reserved, on nodes that also
  run ordinary Pods, with **no Kubernetes API write per session** on the create
  and delete path.
- Keep "how much is reserved" (pool objects, placeholder Pod) separate from
  "what is running" (session records).
- Keep the existing Pod path. An installation that does not change its
  configuration behaves as before, apart from the two intended changes
  mentioned in the summary.
- Support several backends through one backend interface in the Workload
  Manager and one runtime-neutral node management interface, with **one backend enabled per
  deployment**.
- Phase 1: the complete placeholder-Pod flow, including manual in-place resize
  of a pool, and a microVM created through containerd and Kata Containers by a
  request to the native AgentCube API.
- Leave room for identity and observability features: phase 1 fixes the data
  model, the API signatures and the call sites, so that adding the features
  later needs no rework.

### Non-Goals

- A new VMM, SDK or agent framework.
- Replacing the default scheduler.
- Node autoscaling, PodGroup and Queue admission, and support for schedulers
  other than kube-scheduler and Volcano.
- Snapshots, pause and resume, wake-on-traffic and template fast start in
  phase 1. Kata Containers offers only create and delete. These features need a
  snapshot-capable runtime, which is a different deployment (see
  [Deployment forms](#deployment-forms)).
- Running two backends in one deployment, or switching the backend while
  sessions exist.
- Multi-tenant hardening in phases 1 and 2. They target a controlled
  environment: one or a few trusted nodes.
- Automatic pool sizing and giving capacity back to ordinary workloads. Phase 1
  resizes a pool only when an administrator changes it.

## Proposal

### Overall Architecture

![AgentCube Next architecture: Router, Workload Manager and session store are the same for every backend; the pod backend goes through agent-sandbox to Pods; the pool backend calls a node adapter that starts microVMs inside capacity reserved by a placeholder Pod; one backend is enabled per deployment](images/architecture.svg)

Reading the figure from top to bottom:

- **Clients and access do not change.** The SDK creates and deletes sessions on
  the Workload Manager and invokes them through the Router.
- **The Workload Manager gets a backend interface.** Today's logic becomes the
  `pod` backend without a behavior change. The new `pool` backend contains a
  small **sandbox scheduler** that picks a pool and calls the node directly.
- **Kubernetes holds capacity, not sessions.** A new **pool controller** turns
  a pool class into one pool per selected node and creates one placeholder Pod
  for each pool.
- **On the node,** `placeholder-agent` hands the capacity that kubelet has
  admitted to the **node adapter**. The node adapter creates and deletes
  sandboxes inside that capacity and keeps the books for the pool.
- **Identity and observability** are cross-cutting. Phase 1 delivers only the
  **seams** for them: the fields, signatures and call sites that the later
  features will plug into.

### Concepts

| Term | Meaning |
|---|---|
| Backend | The implementation behind the Workload Manager that turns a session into a running sandbox. `pod`: one Pod per session through agent-sandbox, as today. `pool`: a sandbox inside a pool, created through the node adapter. |
| Pool class (`SandboxPoolClass`) | Cluster-scoped. Says which nodes get a pool and how much capacity each pool reserves. Written by the cluster administrator. |
| Pool (`SandboxPool`) | Cluster-scoped, one per node, created by the pool controller. Carries the desired capacity and reports what the node has applied and committed. |
| Placeholder Pod (carrier) | An ordinary Pod, one per pool, whose `requests` equal the pool size. It exists so that the scheduler and kubelet account for the reserved capacity. It runs no workload. API fields call it the carrier of the pool. |
| Placeholder runtime tier | Tier 0: the placeholder Pod is a normal `pause` Pod. Tier 1: a no-op containerd shim answers for it, so there is no container process, rootfs or container cgroup. Tier 1 is optional. |
| `placeholder-agent` | Runs on every pool node. Watches the placeholder Pod, tells the node adapter how much capacity it may use, and reports pool status. |
| Allocation gate | The rule that the node may use capacity only after kubelet reports it as allocated to the placeholder Pod. |
| Node adapter | Runs on every pool node. Serves the node management interface to the Workload Manager, drives the sandbox runtime, and keeps the pool ledger. |
| Ledger | The node adapter's record of what each sandbox is charged against the pool. Admission of a create request is a check against it. |
| Sandbox scheduler | A library inside the `pool` backend. Chooses the pool for a session from the pool states it watches. |
| Seam | Something phase 1 puts in place so that a later feature needs no rework: a field in a record, a parameter in a signature, a call site. |
| Session, sandbox | Unchanged from the [AgentCube design](../../design/agentcube-proposal.md): one session maps to one sandbox. |

### Deployment forms

A deployment picks one of three data-plane forms.

![How the three data-plane forms are deployed: form A, one Pod per sandbox; form B, placeholder Pod plus node adapter that starts microVMs through containerd and Kata; form C, placeholder Pod plus node adapter in front of a snapshot-capable node stack](images/dataplane-forms.svg)

| | Form A: Pod | Form B: placeholder Pod + Kata | Form C: placeholder Pod + snapshot-capable stack |
|---|---|---|---|
| Backend | `pod` (exists) | `pool` (phase 1) | `pool` (planned before phase 4) |
| Kubernetes objects per sandbox | `Sandbox` and Pod, plus `SandboxClaim` when warm | None | None |
| Create path | API server, agent-sandbox controller, scheduler, kubelet, container runtime | Sandbox scheduler, node adapter, containerd, Kata, VMM | Sandbox scheduler, node adapter, the stack's own API, VMM |
| Warm-up | `SandboxWarmPool` pre-creates Pods that hold real requests | None. The placeholder Pod reserves resources, not virtual machines | Restore from a template snapshot |
| Snapshot, pause and resume | No memory snapshot | No | Yes |
| Kubernetes-native tooling per sandbox (kubectl, quota, NetworkPolicy, PVC) | Applies | Does not apply | Does not apply |
| Node requirements | Any node; Kata only if a RuntimeClass asks for it | `/dev/kvm`, Kata, a VMM, `placeholder-agent`, node adapter | `/dev/kvm`, the full node stack, `placeholder-agent`, node adapter |
| Main cost | Per-sandbox objects and scheduling; warm-up holds real resources | Every create is a cold start; ledger, admission and network are ours to build | Heavy node stack; coexistence with a Kubernetes node is not verified |

Form B is the first `pool` deployment because it needs the least on the node,
its sandbox content is a plain OCI image, and it reaches the runtime through
containerd. Because the node adapter calls containerd and the runtime is only
a name in that call, the same code path is expected to run with runc on a
machine without KVM; the Kata spikes confirm this first. Candidates for form C
are kuasar-sandbox and CubeSandbox. The open-source Kuasar project
(`kuasar-io/kuasar`, a different project from kuasar-sandbox) sits in the same
position as Kata; it has not been evaluated.

### Core Design Decisions

Only five of these are settled: the first runtime, manual resize in phase 1,
one runtime per node, one backend per deployment, and that the components live
in the AgentCube repository. The rest are what this
proposal recommends, and the detailed proposals may revise them.

| Decision | Choice | Reason | Status |
|---|---|---|---|
| Who creates sandboxes on the pool path | The Workload Manager calls the node adapter over gRPC with mTLS | Keeps the Kubernetes API off the per-session path | Proposed |
| What reserves capacity | One ordinary Pod per node, created through the API server by the pool controller | The scheduler and kubelet account for it like any Pod; it can be resized in place; nothing has to be written to the node's manifest directory | Proposed |
| How a pool changes size | Kubernetes in-place Pod resize of the placeholder Pod (`/resize`), triggered manually in phase 1 | Running sandboxes are not touched, and the placeholder Pod is not recreated | Manual resize in phase 1: decided |
| Who keeps the pool books | The node adapter, for a runtime that has no node-level accounting (Kata). No overcommit in phase 1 | Admission is a synchronous, local check; a resize is a change of one number and one cgroup limit | Proposed |
| How the limit is enforced | A parent cgroup per pool whose limit equals the pool size; every sandbox lives under it | Without it the placeholder Pod's requests are bookkeeping only | Proposed; to be confirmed by experiment |
| How backends coexist | One backend interface, one backend per deployment, chosen by a deployment-level setting | No per-record dispatch, no mixed records in one store | Decided. That the setting defaults to `pod` is an assumption |
| First runtime | containerd with Kata Containers; the VMM is chosen by experiment | Smallest node footprint; OCI images work as they are; create and delete are all phase 1 needs | Decided |
| Runtimes per node | One sandbox runtime per node, and one per deployment | A decision, not a general finding. It was prompted by one measurement on a host without hardware virtualization, where Kata and CubeSandbox each booted only with its own host and guest kernel pair (one version each, cause not investigated) | Decided |
| Where session state lives | The existing session store (Redis or Valkey), with new fields | Sessions are not Kubernetes objects on the pool path | Proposed |
| Where the components live | In the AgentCube repository | They are maintained and released with AgentCube | Decided |
| How the components are packaged | Pool controller as its own Deployment, `placeholder-agent` as a DaemonSet, node adapter and shim as separate binaries | The Workload Manager has no leader election and should not gain node-level permissions | Proposed |
| Who may use phases 1 and 2 | A controlled environment: one or a few trusted nodes, not multi-tenant | Several hardening items come only in phase 3 | Proposed |

### Component Responsibility Matrix

| Component | Status | Responsibilities | Deployment |
|---|---|---|---|
| Router | Extended | Authentication, session routing, proxy to the sandbox endpoint. Gains the authorization call site and structured access logs | As today |
| Workload Manager | Extended | Session life cycle, templates, garbage collection. Gains the backend interface, the backend setting and the `pool` backend | As today |
| Sandbox scheduler | New | Picks a pool for a session; keeps a directory of pools and node adapter addresses | Library inside the Workload Manager |
| Session store | Extended | Session records with backend, pool, node and ownership fields; conditional writes; outbox | As today |
| Pool controller | New | Pool class to pools; creates and recreates the placeholder Pod; aggregates pool phase; finalizers | Deployment with leader election; meant for `pool` deployments only |
| Placeholder runtime (no-op shim) | New, optional | Answers the containerd Task API for the placeholder Pod without starting a process | containerd runtime handler plus a RuntimeClass |
| `placeholder-agent` | New | Allocation gate; applies capacity to the node adapter and reads it back; writes `/resize`; pool status and Lease | DaemonSet (proposed) |
| Node adapter | New | Node management interface; runtime driver; ledger and admission; pool cgroup; sandbox network namespace; intent log | Host service or privileged DaemonSet (open) |
| Sandbox runtime | Third party | Starts the microVM. Phase 1: containerd and Kata Containers | Installed on the node by the operator |

### Relationship to existing work

**#431.** This proposal builds on #431. It proposes to keep the API group, the two object
kinds, the pool phases, phase aggregation by the controller and the Lease-based
liveness check. It differs in the points below. They need to be settled with
the authors and reviewers of #431 before code is submitted.

| Topic | #431 | This proposal | Why |
|---|---|---|---|
| Carrier of the reservation | Static Pod written by the node agent | Ordinary Pod created by the pool controller | In-place resize is not available for static Pods; a normal Pod is bound by the configured scheduler and needs no manifest file on the node |
| Changing the pool size | The static Pod manifest is updated and the Pod is deleted and recreated; the agent daemon adjusts resources when the shim forwards `Create` | In-place resize through `/resize`; the node applies capacity before or after it, depending on direction | The Pod stays in the API throughout, so the scheduler's view has no gap |
| Role of the shim | Required: the resize is triggered through the shim's `Create` call and carried out by the agent daemon | Optional tier 1, a pure no-op. Tier 0 is a plain `pause` Pod | The flow can be delivered and verified without a custom shim |
| Kubernetes version | No dependency on in-place Pod resize, no hard version requirement | Kubernetes 1.35 or later (proposed) | Follows from using in-place resize |
| Spec and status fields | `selector`, `resourcePolicy`, `override`, status for `node-ctl` | Redefined; see the sketch under [Kubernetes objects](#kubernetes-objects) | The fields follow the new carrier, the capacity operations and the node adapter |
| Component that creates sandboxes | `node-ctl`, a black box | Node adapter with a defined, runtime-neutral interface; the runtime behind it is replaceable | The create path is part of this design |
| Node agent | Host systemd service | DaemonSet (proposed) | Installed and upgraded with the chart |
| Relation to the warm-pool path | Not in the text; in review the author described the two as successive generations | One backend per deployment | See [Backend selection and compatibility](#backend-selection-and-compatibility) |

**Prototype code.** A prototype of the placeholder-Pod half exists outside this
repository, written by colleagues of this proposal's author. Where its code
fits, it will be adapted into the AgentCube repository under AgentCube's
conventions; each detailed proposal lists what is taken and what is not.
AgentCube will not depend on it as a module.

**Other open pull requests** overlap with later phases and need to be
coordinated: E2B compatibility
([#520](https://github.com/volcano-sh/agentcube/pull/520),
[#275](https://github.com/volcano-sh/agentcube/pull/275)), metrics
([#353](https://github.com/volcano-sh/agentcube/pull/353)), the session query
API ([#331](https://github.com/volcano-sh/agentcube/pull/331)) and atomicity
fixes in the session store
([#511](https://github.com/volcano-sh/agentcube/pull/511),
[#495](https://github.com/volcano-sh/agentcube/pull/495)).

## User Stories

**Platform administrator.** I label a group of nodes and create one
`SandboxPoolClass` that reserves 16 CPUs and 64 GiB on each. I see one pool per
node become `Ready`, and the capacity left for ordinary Pods on the node drops
by exactly that amount. Later I change the class to 24 CPUs; pools grow in place where
the node has room and report why where it does not. No sandbox is interrupted.

**Agent developer.** I call the same AgentCube API as today. On a `pool`
deployment my session is a microVM and is ready without any Kubernetes object
being created for it. If the pool is full I get an immediate "no capacity"
error instead of a pending Pod.

**Existing user.** I upgrade AgentCube and change nothing. The backend is
`pod`, my `AgentRuntime` and `CodeInterpreter` objects and SDK calls behave as
before, and nothing I use depends on a pool component.

## Design Details

Interfaces, field names and object names in this section are working
definitions. The contracts sub-proposal turns them into reviewable API types
and protobuf files.

### Kubernetes objects

| Object | Scope and name | Created by | Notes |
|---|---|---|---|
| `SandboxPoolClass` | Cluster | Administrator | API group `sandboxpool.agentcube.volcano.sh/v1alpha1`, as in #431 (proposed) |
| `SandboxPool` | Cluster, one per node, deterministic name | Pool controller | |
| Placeholder Pod | Pool namespace, one per pool | Pool controller | No `hostNetwork`; the namespace needs no privileged Pod Security level; tenants cannot create Pods in it |
| Lease | Namespace and name are open (named after the pool or the node) | `placeholder-agent` renews | The pool controller judges agent liveness from it |
| PriorityClass | Cluster | Installation | Value not above 1e9, never preempts |
| RuntimeClass `placeholder` | Cluster | Installation | Tier 1 only |
| Event | On pool objects only | Pool controller, `placeholder-agent` | |
| `Sandbox`, `SandboxClaim`, `SandboxWarmPool` | Tenant namespace | `pod` backend | Unchanged; `pod` deployments only |

Sketch of the two new kinds. It is illustrative: it shows which information
lives where, and the field names are not final.

```yaml
# illustrative; names not final
apiVersion: sandboxpool.agentcube.volcano.sh/v1alpha1
kind: SandboxPoolClass
metadata:
  name: kata-default
spec:
  nodeSelector:              # immutable
    matchLabels:
      agentcube.volcano.sh/sandbox-pool: "true"
  capacity:                  # per node; may be changed, see "Manual resize"
    cpu: "16"
    memory: 64Gi
  schedulerName: ""          # empty: kube-scheduler
  priorityClassName: sandbox-pool   # placement of this field is open
  runtimeClassName: ""       # empty: tier 0 (pause); "placeholder": tier 1
  allowedNamespaces: ["team-a"]
---
apiVersion: sandboxpool.agentcube.volcano.sh/v1alpha1
kind: SandboxPool
metadata:
  name: placeholder-node-1
spec:
  classRef: {name: kata-default}
  nodeName: node-1
  drain: false
  capacity:
    desired: {cpu: "16", memory: 64Gi}
    operation: 3             # fences stale capacity operations
    reason: ClassUpdated
status:
  phase: Ready               # Pending | Ready | Degraded | Unready
  carrier: {namespace: "...", name: "...", podUID: "...", present: true}
  capacity:
    operation: 3             # last capacity operation seen, and its stage
    stage: Applied
    requested: {cpu: "16", memory: 64Gi}   # placeholder Pod requests
    allocated: {cpu: "16", memory: 64Gi}   # admitted by kubelet
    applied:   {cpu: "16", memory: 64Gi}   # in force in the node adapter
    committed: {cpu: "6", memory: 20Gi}    # charged to running sandboxes
  provider: {implementation: kata}             # from Describe of the node adapter
  nodeAgent: {connected: true, controlEndpoint: "..."}   # node adapter address
  conditions: []             # ResourceSynced, ResizeDeferred, ShrinkDeferred, InvariantViolated, ...
```

Status has two writers, the pool controller and `placeholder-agent`. Each uses
server-side apply with its own field manager and owns its own fields, as #431
describes.

### Interfaces

| Interface | Caller → callee | Transport | Phase 1 surface |
|---|---|---|---|
| Native API | Client → Router, Workload Manager | HTTPS | Unchanged paths, bodies and synchronous semantics |
| Backend interface | Workload Manager session logic → `pod` or `pool` backend | In process | Create, delete and garbage collection of a session's sandbox; pause and resume are reserved for later phases. Errors: no capacity, pool unavailable, outcome unknown. Whether "capability mismatch" is still needed with one runtime per deployment is open |
| Placement interface | `pool` backend → sandbox scheduler | In process | Choose a pool for one create request, and report the outcome back |
| Node management interface | Workload Manager → node adapter | gRPC with mTLS | `Describe`, `CreateSandbox`, `GetSandbox`, `ListSandboxes`, `DeleteSandbox`, `Watch`. The remaining methods (pause, resume, snapshot, update) are defined and return "unimplemented" unless the runtime declares the capability in `Describe` |
| Capacity interface | `placeholder-agent` → node adapter | Local Unix socket, protected by file permissions and peer credentials | `ApplyPool`, `GetPoolState`, `SetDrain`, `RemovePool`. Capacity operations carry an operation number, which makes retries idempotent and rejects stale ones; updates about the placeholder Pod use a separate sequence |
| Kubernetes API | Pool controller, `placeholder-agent`, `pod` backend; the `pool` backend only watches pools | Kubernetes | Pool objects, placeholder Pod, `/resize`, Lease, Events |

The node management interface is the only thing a runtime integration has to
implement. A runtime that cannot do something says so in `Describe`; the
Workload Manager does not guess.

### Key flows

**Pool bring-up.**

1. The pool controller sees a `SandboxPoolClass`, creates one `SandboxPool` per
   selected node, and one placeholder Pod per pool.
2. The scheduler binds the Pod; kubelet admits it. While the Pod is `Pending`
   the pool admits nothing.
3. **Allocation gate.** `placeholder-agent` waits until kubelet reports the
   resources as allocated to the Pod. Only then does it call `ApplyPool` on the
   node adapter, and it trusts the value it reads back, not the value it sent.
4. `placeholder-agent` writes the applied capacity and the node adapter address
   to the pool status. The controller sets the phase to `Ready`.

**Loss of the placeholder Pod.** The pool stops admitting at once and becomes
`Degraded`. Running sandboxes stay alive. The controller recreates the Pod on
the same node, and the pool admits again only after the allocation gate has
passed for the new Pod. If the Pod cannot be restored, phase 1 keeps the pool
closed and raises an alert; draining is manual.

**Session creation on a `pool` deployment.**

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Workload Manager (pool backend)
    participant S as Session store
    participant A as Node adapter
    participant R as containerd + Kata
    C->>W: create session (native API)
    W->>W: authorization check
    W->>S: create pending record
    W->>W: pick a pool
    W->>S: record the target (node, pool, sandbox ID)
    W->>A: CreateSandbox (gRPC + mTLS)
    A->>A: admit against the ledger, write intent
    A->>R: create and start microVM in the pool cgroup
    R-->>A: running
    A-->>W: ready, endpoint
    W->>S: mark session ready (backend, pool, node)
    W-->>C: session ID
```

- The pending record is created before placement, and the target is recorded
  **before** the node is called, so a crash of the Workload Manager cannot
  leave a microVM that no record points to.
- The node adapter writes its intent before it calls the runtime, for the same
  reason on its side.
- Admission charges the declared size plus a fixed per-sandbox overhead. If the
  sum would exceed the applied capacity, the create fails immediately with "no
  capacity". Existing sandboxes are not affected.
- Deletion removes the sandbox from containerd and releases its charge only
  after the host resources are confirmed free.
- No Kubernetes object is created, updated or deleted in this flow.

**Manual resize.** An administrator changes the capacity in the pool class. The
pool controller copies it to each pool with a new operation number. One rule
drives the order of the steps: while the placeholder Pod exists, the requests
the scheduler sees are never below the capacity applied on the node. This
sequence is designed and has not been exercised yet.

- **Grow:** `placeholder-agent` writes `/resize` on the placeholder Pod, waits
  for kubelet to allocate, then applies the larger capacity to the node adapter
  and reads it back. If the node has no room the resize is deferred, and rolled
  back after a timeout. Ordinary Pods are neither evicted nor preempted.
- **Shrink:** the order is reversed. The node adapter is asked first and
  refuses while the committed amount is above the target; the Pod's requests
  stay unchanged meanwhile. Only after the node has applied the smaller
  capacity is `/resize` written.
- A change that raises one resource and lowers another has no safe order and
  is refused; the administrator makes it in two steps.
- The pool controller has no `pods/resize` permission; only `placeholder-agent`
  does.

### Session store

The session record gains fields and stays backward compatible: `backend`
(missing means `pod`), pool and node, owner and tenant, a generation counter, a
revocation watermark, the trace context of the create request, and resource
size. The store gains three indexes for pool sessions (public sandbox ID,
namespace, pool), three conditional atomic operations (create a pending record
that fails if it exists, change state after comparing version and generation,
confirm deletion of the record with its index entries), and an **outbox**: a
queue inside the store for records that must not be lost, written in the same
atomic step as the state change (life cycle events now, metering later). Only
the Workload Manager writes the main record.

### Backend selection and compatibility

- The backend is a deployment-level setting. Proposed: a chart value passed to
  the Workload Manager, the Router and the controllers, with the values `pod`
  (default) and `pool`.
- A `pod` deployment passes the existing end-to-end tests unchanged and does
  not depend on any pool component.
- A `pool` deployment creates no agent-sandbox objects. Whether each kind of
  deployment installs only its own CRDs and controllers is open.
- Switching the backend with live sessions is not supported. Sessions are
  drained first. At startup the Workload Manager checks the store for records
  of another backend and refuses to start (proposed) or raises an alert.
- Rolling back to a version that does not know the `pool` backend counts as a
  switch: the old garbage collector would delete pool session records without
  destroying the microVMs.
- **Customer-facing APIs are meant to be the same on every backend. Phase 1
  does not get there, and says so:** on a `pool` deployment `AgentRuntime` is
  reported as unsupported (its template is a full PodSpec), there is no data
  path through the Router yet, and `CodeInterpreter` fields such as
  `warmPoolSize` and `authMode` get a documented per-backend meaning. A phase 1
  `pool` deployment is for verification, not for serving customers.

### Identity and observability seams

Phase 1 ships none of these features, but fixes the shape they need. The full
list has 52 checkable requirements ([seams.md](seams.md), in Chinese). The main
ones:

- **Identity.** Session records carry owner and tenant on every backend. Every
  client-facing operation is registered and passes one authorization decision
  point before the backend is called; an unregistered operation is rejected.
  The node management interface carries typed ownership fields. Each node component
  has its own credential; the shim has none. The pool path does not use the
  Router's signing key.
- **Observability.** Correlation keys are defined once under the `agentcube.`
  prefix. One create is one trace from the entry point to the node adapter.
  Each state change produces one life cycle event in the same atomic write.
  Metric labels never include an identifier that grows with the number of
  sessions.

Two behavior changes are intended in phase 1: unregistered operations are
rejected, and the Router's access log becomes structured. Authentication and
authorization rules are otherwise not tightened in phase 1.

### Requirements and bootstrap

- Proposed minimum versions: Kubernetes 1.35 (in-place resize is stable there)
  and containerd 2.0. Resize behaves differently in 1.35 and 1.37 when it
  cannot be satisfied, so both are tested.
- Pool nodes do not enable swap. The pool namespace has no LimitRange that
  injects default limits.
- Form B nodes need `/dev/kvm`, cgroup v2, a pinned Kata version and the chosen
  VMM.
- Phase 1 allows manual installation of the runtime, of the node adapter's
  server certificate and of the Workload Manager's client certificate. The node
  adapter accepts only the Workload Manager's identity, not any certificate
  from the same CA.
- The sandbox scheduler discovers node adapter addresses from pool status.
- The node adapter records each operation in a node-local intent log before it
  calls the runtime, and answers a retry from that log.
- Sandbox network in phase 1: the node adapter prepares a network namespace per
  sandbox, and the sandbox only has to be reachable from its node. What is
  plugged into the namespace (a CNI plugin or the kuasar-sandbox `connector`)
  is decided by experiment.

## Risks and Mitigations

| Risk | Mitigation |
|---|---|
| The placeholder Pod's requests are bookkeeping; the kernel does not limit sandboxes by them. If the ledger is wrong, node pressure evicts ordinary Pods | Per-pool parent cgroup with a limit equal to the pool size. Whether it holds under node pressure is **not verified in phase 1** and is stated as a known gap; a node-pressure experiment is planned for phase 3 |
| Charging too little. Kata's default VM memory is 2048 MiB and is not pre-allocated | Measure per-sandbox overhead before the node adapter is built; charge declared size plus fixed overhead; keep the charge until host resources are confirmed free |
| In-place resize is deferred or infeasible; newer Kubernetes versions may preempt for a deferred resize | The placeholder PriorityClass never preempts; a deferred grow times out and rolls back; a deferred shrink leaves the Pod untouched; an operator can cancel or retry a stuck operation |
| Kata has only create and delete; every create is a cold start | Accepted for phase 1. The node management interface stays runtime-neutral; evidence for a snapshot-capable runtime is gathered during phase 2 |
| One backend per deployment: no `pod` fallback inside a `pool` deployment | Phase 1 `pool` deployments are for verification only; API parity is tracked as an open item |
| Backend setting changed, or old version started, while sessions of the other backend exist | Startup check, a drain procedure with a verification step in the installation guide, and a mixed-version test. How "stop creating" is enforced during a drain is not defined yet, so this mitigation is incomplete |
| The Workload Manager crashes after the node accepted a create | Pending record written first; failure and restart cases are part of acceptance |
| The backend refactoring touches the files that change most upstream, and current unit tests patch internal functions by name | Rewrite those tests to assert behavior first, then extract the interface; do it early |
| The node components of all nodes share one identity; recovery after a node adapter restart is minimal | Accepted for the controlled environment of phases 1 and 2; hardening comes before opening to many nodes or tenants |
| KVM-capable test machines may be unavailable | The Kubernetes side runs on Kind without KVM, and the containerd path is expected to (with runc as a stand-in). Kata has been shown to start on a host without hardware virtualization by using PVM (one machine, one CPU model; see [Test Plan](#test-plan)) |
| Reviewers may prefer both backends in one deployment | The constraint is on deployment, not on the backend interface, which does not assume a single backend |

## Test Plan

**Done so far.** Five runtime spikes on one disposable cloud VM (AMD, no nested
virtualization), each run once. None of them went through Kubernetes. PVM is a
KVM vendor module that provides `/dev/kvm` without hardware virtualization.

| Spike | Result |
|---|---|
| PVM host (stock distribution kernel plus the PVM module package) | `/dev/kvm` present; Docker and Kind work |
| Kata 4.2.0 on that host with QEMU, Dragonball and Cloud Hypervisor, driven through containerd | Ten create, exec and delete rounds each, all passed; 6.5 to 8 s per create, untuned |
| CubeSandbox on the same host | Failed: its guest kernel resets at boot |
| CubeSandbox on its own PVM host kernel, through its own API | Passed; 79 to 99 ms per create from a template |
| Cross-check: guest kernels booted directly on both hosts | Only the matching pairs boot |

Records are under [experiments/](experiments/README.md) (in Chinese).

**Planned layers.**

| Layer | What it covers | Where |
|---|---|---|
| Static and unit | Generated code, lint, unit tests; controllers with controller-runtime's fake client | Developer machine, CI |
| Kubernetes side | CRDs and validation, pool controller, both placeholder tiers, allocation gate, capacity hand-off and resize against a fake runtime, regression of the backend refactoring | Kind |
| containerd path with a stand-in | Ledger, admission, pool cgroup, events, capacity change, `pool` backend end to end, with runc instead of a microVM (to be confirmed by the Kata spikes) | Kind |
| Kata microVM | Runtime spikes that need KVM; create, delete and resize on the real driver; end to end | A KVM-capable machine |

**Phase 1 exit criteria.**

1. A pool class yields one pool and one `Ready` placeholder Pod per selected
   node; requested resources on the node rise by exactly the Pod's requests.
2. Nothing is admitted while the placeholder Pod is `Pending`. Deleting the Pod
   closes the pool, keeps sandboxes alive, and the pool reopens after
   recreation and the allocation gate. Deleting all pools returns the capacity
   left for ordinary Pods to its earlier value.
3. Tier 1: the placeholder Pod is `Ready` with only a shim process on the node,
   survives a containerd restart, and resize works on it as on tier 0. Not on
   the critical path: if it fails, phase 1 exits on tier 0 and records why.
4. On a `pool` deployment a native create request yields a Kata microVM on the
   pool's node; the session is ready; a command is run in it from the node
   through containerd (phase 1 has no AgentCube data path to the sandbox);
   after deletion containerd has no such sandbox and the committed amount is
   zero. No per-session Kubernetes API write occurs.
5. A create that does not fit fails immediately with "no capacity".
6. A `pod` deployment passes the existing end-to-end tests unchanged; a `pool`
   deployment creates no agent-sandbox objects; a store with records of the
   other backend is detected at startup.
7. Every seam assigned to phase 1 has a check record; one create is one trace.
8. Manual grow and shrink behave as described in [Key flows](#key-flows), and
   running sandboxes survive.

A result obtained with runc as the stand-in proves the path only. It does not
count as evidence for criterion 4.

## Alternatives

- **Keep one Pod per sandbox and tune warm pools.** Does not remove the
  per-session API writes or the cost of refilling, and reserves real resources
  for unused sandboxes. It remains available as form A.
- **Static Pod as the carrier (#431).** Survives deletion of the mirror Pod
  without a controller, but cannot be resized in place, requires the node agent
  to manage manifest files, and bypasses the scheduler.
- **Resize through the shim by recreating the placeholder Pod (#431).** Works
  without a Kubernetes feature, at the price of a required custom shim and a
  window in which the Pod is absent from the API.
- **A snapshot-capable runtime first (kuasar-sandbox or CubeSandbox).** Gives
  fast start and pause and resume early. Not chosen for phase 1, based on
  reading their code at one version each without running it: in kuasar-sandbox
  a capacity change means restarting a node daemon and a create that does not
  fit is rejected asynchronously; in CubeSandbox no capacity check was found
  on the create path when only its node layer is used; sandbox images must be
  built into templates first; and the node stack is much heavier. It stays the
  plan for form C.
- **Use the runtime's own cluster control plane.** Not used: placement,
  routing and session state stay in AgentCube, and only the node layer of a
  runtime is driven. For CubeSandbox this means the functions it keeps in its
  cluster layer have to be provided separately.
- **Choose the backend per template, both backends in one deployment.** More
  flexible, but adds dispatch by record, mixed records in one store, and
  validation that branches by backend. Rejected in favor of a deployment-level
  setting.
- **One Kubernetes object per pool session.** Keeps kubectl visibility, and
  brings back the per-session API writes this proposal sets out to remove.

## Implementation Plan

### Phases

"Phase" is the order of delivery in this plan, not an AgentCube release number.

| Phase | Goal |
|---|---|
| 1 | Complete placeholder-Pod flow with manual in-place resize; microVM through containerd and Kata from the native API; identity and observability seams |
| 2 | Data plane for the pool path and the core of the E2B API (E2B is an open-source sandbox platform whose SDK many agent frameworks use): an unmodified E2B SDK creates a sandbox and runs a command; access tokens bound to a sandbox. Still a controlled environment |
| 3 | Hardening: inventory reconciliation and fencing, placement with several Workload Manager replicas, runtime conformance tests, observability completion, pool operations (PodDisruptionBudget, node drain, per-node identity for status writes, node-pressure experiment) |
| 4 | Automatic pool sizing and yielding to ordinary workloads; egress and credentials, audit, metering; pause and resume once a snapshot-capable runtime (form C) is supported, which is planned before this phase |
| 5 | Workload layer, session groups and fork, delegated authorization, persistent volumes, in-sandbox telemetry, GUI sandboxes |
| 6 | Preemption implemented as pause; combined use with Volcano's NodeShard |

Phases 1 and 2 target a controlled environment. The two hardening items in
phase 3 that restrict status writes by node identity and reconcile after a node
adapter restart come before opening to many nodes or tenants.

### Phase 1 work items

Each item gets its own proposal and review before code is written.

| # | Item | Depends on |
|---|---|---|
| 1 | Contracts: the two API types, capacity and node management protobufs, backend and placement interfaces, session record fields, backend setting, shared seam packages. No behavior change | — (runtime-dependent part after 5) |
| 2 | Pool controller and placeholder Pod (tier 0) | 1 |
| 3 | `placeholder-agent`: allocation gate, capacity hand-off, status and Lease; node adapter skeleton with a fake runtime | 1, 2 |
| 4 | Placeholder runtime tier 1 (no-op shim) | 2; its acceptance also needs 3 and 12 |
| 5 | Kata integration spikes: create path through containerd, VMM choice, containerd instance, cgroup placement, per-sandbox overhead, network | — |
| 6 | Node adapter sandbox life cycle: driver, ledger, admission, pool cgroup, intent log | 1, 3, 5 |
| 7 | Session store: new fields, indexes, conditional writes, outbox | 1 |
| 8 | Workload Manager backend interface; existing logic becomes the `pod` backend. No behavior change | 1 |
| 9 | Control-plane seams: operation registry, authorization call sites, trace propagation, life cycle events | 1, 7, 8 |
| 10 | `pool` backend and sandbox scheduler | 6, 7, 8, 9 |
| 11 | Integration and acceptance: chart, node installation guide, end-to-end cases for both deployments | all |
| 12 | In-place resize of the placeholder Pod | 3 |

Three lines of work can run in parallel after the first part of item 1: the
Kubernetes side (2, 3, 12, 4), the runtime side (5, 6) and the control plane
(7, 8, 9). They meet in item 10.

| Milestone | Meaning | Environment |
|---|---|---|
| A | Placeholder-Pod flow including resize, against a fake runtime | Kind |
| B | Sandboxes created directly through the node adapter: first runc as a stand-in, then Kata | Kind, then a KVM-capable machine |
| C | Phase 1 exit: microVM from the native API, all eight exit criteria | Both |

### Open questions

- Is "one deployment" one cluster or one chart installation?
- Where does a `pool` deployment declare its runtime, and how is a node with
  the wrong runtime detected?
- Which pool class does a create request land in once templates no longer
  select a backend: by allowed namespace, or a default class?
- Which containerd instance does the node adapter use: kubelet's, or a
  dedicated one?
- What goes into the sandbox network namespace in phase 1?
- When and how is API parity across backends delivered, in particular
  `AgentRuntime` on a `pool` deployment?
- Does evidence from a PVM host count for the phase 1 exit, or is a machine
  with hardware virtualization required?
- How should this be merged with #431: update it, or supersede it?

### Supporting material

The working documents behind this proposal are kept next to it. They are
currently written in Chinese.

| Document | Content |
|---|---|
| [development-plan.md](development-plan.md) | Detailed plan: phase contents, exit criteria, decisions taken and pending, risks |
| [gap-analysis.md](gap-analysis.md) | Gap analysis against the current code base and the candidate runtimes; why Kata first |
| [seams.md](seams.md) | The 52 identity and observability seams |
| [subtasks/](subtasks/) | Scope and acceptance of the twelve phase 1 work items |
| [slides.md](slides.md) | Comparison of the three data-plane forms, with sources |
| [experiments/](experiments/README.md) | Records of the runtime spikes |
