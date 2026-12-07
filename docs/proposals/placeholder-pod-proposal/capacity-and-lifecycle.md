# Placeholder reservations and real sandbox lifecycle

[简体中文](capacity-and-lifecycle_zh.md)

An operator reserving 8 CPUs and 32 GiB on a node should see one reservation in Kubernetes whether the pool contains zero or forty sandboxes. A developer deleting one of those sandboxes should see the session disappear only after its host resources have been reclaimed. These operations have different owners, failure boundaries and clocks.

## Decisions relative to PR #524

| Question raised by the proposal or its review | Decision for AgentCube Next |
|---|---|
| How does a workload choose between Pod and VM provisioning? | The installation selects one data plane. WorkloadManager dispatches to its configured backend. Clients send the same native session request. A template describes a workload within the installation's supported capabilities. |
| What lives inside a placeholder Pod? | A small reservation workload. In forms B and C the actual sandboxes run in their own isolation domains on the node. A pool-level cgroup has a lifetime independent of the Pod UID. Many sandbox incarnations may consume one pool. |
| Does the API server see each sandbox create? | Form A uses Kubernetes sandbox objects. In B and C the node adapter and WorkloadManager perform create and delete. Kubernetes watches supply pool information and aggregate status is reported asynchronously. VM lifecycle and admission require zero per-session Kubernetes writes. A pool storage class must offer a pre-provisioned or provider-native path that also avoids per-session Kubernetes writes. |
| Which CRs explain capacity to an operator? | An administrator creates a `SandboxPoolClass`. The controller expands its node selector to one cluster-scoped `SandboxPool` per node. We propose a namespaced `PlaceholderReservation` CR for inspection of each logical carrier. The customer continues to use AgentCube templates. Replica sets and sandbox groups are outside this capacity API. |
| Who serves the container runtime interface for the carrier? | A baseline carrier uses an ordinary pause container. An optional RuntimeClass selects a lightweight carrier shim that serves the reservation workload's Task API. `placeholder-agent` checks the allocation gate in both cases. Tenant VMs use the separately configured sandbox runtime. |

These decisions address the four public review threads on backend selection, Pod ownership, API-server traffic and CRD scope. The revision retains the API-managed Pod and the node admission boundary introduced in #524. [PR #524 at acaa217](https://github.com/pierre-gong/agentcube/blob/acaa217a3aba112d341fe2ace7e31a87273d36f1/docs/proposals/placeholder-pod-proposal/README.md) · [Review discussion](https://github.com/volcano-sh/agentcube/pull/524) · [Original motivation in issue #430](https://github.com/volcano-sh/agentcube/issues/430)

## Placeholder Pod management

| Owner | Durable state and actions |
|---|---|
| Pool controller | Resolves eligible node identities, rejects overlapping classes, creates pool, carrier Pod and reservation CR. Its field manager owns the expected Pod UID, node and Lease health, and aggregate phase in `SandboxPool.status`. It publishes the reservation projection from these observations. |
| Scheduler and kubelet | Bind the ordinary Pod to the target node and report its allocation. Required node affinity allows scheduler admission. The container requests CPU and memory and uses a non-preempting priority class. Unexpected injected limits or sidecars invalidate its resource model. A workload proxy sidecar belongs on a form A sandbox Pod. |
| `placeholder-agent` | Watches its node's pool and Pod. Checks UID, binding, deletion state, container state and allocation. Renews a Lease. Sends observations and `ApplyPool` to the adapter over a local authenticated Unix socket, then calls `GetPoolState`. Its field manager owns the carrier acknowledgement, allocated and applied resource reports, provider and node endpoint in `SandboxPool.status`. |
| Node adapter | Serializes admission, drain and capacity operations per pool. Enforces the applied budget and charges pending as well as running sandboxes. Starts with admissions closed and recovers the ledger from its journal and runtime inventory. It requires no Kubernetes credentials. |

### A CR for the reservation

The Pod exposes scheduling and kubelet state. The pool owns the desired capacity and node readback. Consider a replacement Pod that is Running while Kubernetes has admitted less memory than the adapter previously applied. An operator needs both observations to explain why new VMs cannot start. A stable reservation CR gives a namespace-scoped reader that explanation across Pod replacement. One additional object and one controller projection per pool are the API-server cost. An installation requiring only cluster-admin access could keep the same projection entirely under `SandboxPool.status`. A CR per Pod **UID** would lose continuity on eviction and require cross-object queries to diagnose recovery. This proposal selects one CR per logical carrier.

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

The schema and values are illustrative. Both the Pod and CR have the cluster-scoped pool as controller owner. The CR name matches the pool and survives deletion of the Pod. Pool and node references are immutable and include UIDs to distinguish reuse of a name. The pool controller and node agent use server-side apply with separate field managers on `SandboxPool.status`. Field managers track update conflicts. To restrict writes, the API server authenticates a distinct reporter identity for each node. RBAC grants it update/patch on only its named pool status and Lease. Admission checks the authenticated node-to-pool assignment, current UIDs and the allowed reporter-owned fields against the previous object. Unknown assignments fail closed. A compromised node cannot update its neighbor's health or change the controller's fields through this credential. Existing readers can keep watching the pool summary. Only the controller writes the namespaced CR and its `/status` subresource. Namespace RBAC can grant readers inspection without giving them pool write privileges. [Kubernetes owner-reference rules](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/) · [Kubernetes Leases](https://kubernetes.io/docs/concepts/architecture/leases/)

The CR's `observedGeneration` and its condition generations refer to the CR's own spec. `podGeneration` and `kubeletObservedGeneration` refer to the current Pod UID. `capacityOperation` is the last acknowledged adapter operation for this pool UID. These counters are independent. The controller joins observations by pool, node, Pod UID and operation. When those identities disagree, it reports `Unknown` for the affected condition and omits unattributable quantities. An absent Pod has `Present=False`. Lease expiry marks node observations stale. The adapter never authorizes a create from this CR. Recreating it after deletion or controller restart has no runtime side effects. The controller writes material state changes to the projection. It excludes sandbox IDs, per-create counters and heartbeats.

### Allocation, loss and recovery

1. **Bring up a pool.** The controller records the expected Pod UID. The node agent requires a Running carrier on the expected node, with the expected owner and UID and no deletion timestamp. Read `spec.containers[].resources.requests` and the matching `status.containerStatuses[].allocatedResources` for the named carrier container. Require that kubelet has acknowledged this Pod generation, the allocation covers the intended pool budget and the adapter enforces the budget on readback. Missing or stale fields keep admission closed. A safe ceiling is the component-wise minimum of fresh Pod requests, kubelet allocation and the verified node-enforced budget. [Kubernetes v1.35 Pod and ContainerStatus types](https://github.com/kubernetes/api/blob/v0.35.0/core/v1/types.go)
2. **Lose a carrier.** On observing deletion, eviction, a UID mismatch or an invalid allocation, close admission and mark the pool degraded. The adapter also requires a short renewable validity deadline on a positive carrier observation. Renewal requires fresh Kubernetes evidence, including a relist when watch continuity is uncertain. An API partition can hide an eviction until this deadline. Expose the configured bound, expire it on the adapter's own clock and stop selecting a pool whose stream has broken. Preserve running VMs and charges. During the gap another Kubernetes workload can consume the reservation, so restoring it may require freeing capacity or draining the pool.
3. **Recover.** Create the replacement on the original node, using last applied capacity when known. Match the new Pod UID, reconcile the adapter journal and confirm the replacement allocation covers the actual enforced budget and existing commitments. If the node lacks room, keep admission closed with `RecoveryBlocked`. A new Node object with the old name requires reconciliation of the old machine's identity and instances before capacity is offered under the new UID.
4. **Remove a pool.** Persist drain, reject new admissions and allow existing sessions to finish or be explicitly deleted. Confirm zero charged sandboxes and removal of the node's applied pool, then release the Pod and remove the pool finalizer. A pool that never applied capacity can be deleted directly. If the carrier disappears early during garbage collection, follow the loss path. An unreachable node keeps previously applied capacity unresolved until the machine is fenced and its resources are reconciled.

Each adapter persists the highest capacity operation and its outcome. Repeated requests with identical input replay that outcome. A conflicting payload for the same operation or a late commit after a newer operation is rejected. A separate durable ordered carrier observation carries the pool and Pod UIDs. A delayed positive observation for a retired UID cannot undo a later loss or extend readiness. The adapter checks both fences at commit, including after recovery.

## Real sandbox management

Form A delegates sandbox object reconciliation to the Kubernetes agent-sandbox controller. In form B, the adapter uses containerd and Kata to start one microVM per sandbox. A dedicated containerd namespace separates sandbox objects from kubelet's inventory. Many VMs share one reservation and each has its own budget under the persistent pool cgroup. Form C uses the same node-management contract with a snapshot-capable provider. Its admission, network, storage and runtime inventory sit behind the adapter. The provider must report and enforce charges for prewarmed instances and restore operations before advertising these capabilities. [Kubernetes agent-sandbox v1.0.12](https://github.com/kubernetes-sigs/agent-sandbox/blob/v1.0.12/api/v1beta1/sandbox_types.go) · [Kata 4.4.0 architecture](https://github.com/kata-containers/kata-containers/blob/4.4.0/docs/design/architecture/README.md)

| Boundary | Contract |
|---|---|
| WorkloadManager → session store | Create a pending record, persist target pool UID, node identity, public sandbox ID, generation and attempt before calling the node. Use compare-and-swap on state transitions. Commit the ready or terminal state and its lifecycle outbox entry atomically. Only WorkloadManager writes the customer-visible inventory. |
| WorkloadManager → node adapter | `Describe`, `CreateSandbox`, `GetSandbox`, `ListSandboxes`, `DeleteSandbox`, `Watch` over mutually authenticated gRPC. Check the intended node identity and authorize the WorkloadManager peer. Carry tenant, owner, generation and deadline. Use `Describe` to negotiate version and capabilities. |
| Node adapter → provider | Journal intent and charge before side effects. Map the public sandbox ID and generation to a unique provider instance. Prepare network and storage, start the sandbox and establish its workload identity. Confirm the expected attachments and authenticated data path before returning a ready endpoint. |

For a create, convert the requested resources to a host budget, accounting for vCPU rounding, guest memory, VMM and shim overhead. The per-pool critical section checks carrier freshness, drain and `committed + newBudget <= safeCeiling` in **both** dimensions, then journals the charge before releasing the lock. A stale scheduler hint can produce a definitive pre-admission capacity rejection, permitting the next candidate. Charge pending, ready, outcome-unknown and cleaning instances. Publish coalesced aggregate figures outside the request path.

Idempotence is keyed by sandbox ID and generation. A duplicate create with the same intent returns its state. A timeout after dispatch pins the attempt to the original node, including across a WorkloadManager restart. Inspect and reconcile that instance. Before placing a replacement, obtain a terminal deletion acknowledgement fencing the original attempt. An unreachable node keeps the outcome unknown. Rejecting or retrying on another node merely because an RPC timed out could start a second VM for the same session.

On delete, persist a tombstone, revoke routing for that generation, coordinate cancellation with any in-flight create, stop the guest, detach the session's network and storage and confirm host processes, runtime metadata and cgroups have been reclaimed. Retained workspace data follows its retention policy. Release the charge and acknowledge deletion last. An exec-process exit is distinct from sandbox exit. After adapter restart, rebuild charges and tombstones against provider inventory before opening admission. Escalate unidentifiable resources for reconciliation and keep their capacity unavailable. A pod-backend rollback or backend change requires draining and checking both the session store and actual resources first.

### Storage isolation throughout a sandbox activation

The placeholder reserves CPU and memory. The backend admits storage separately against the tenant's quota and the selected storage class's available capacity. Two sandboxes belonging to the same tenant get different writable layers and scratch allocations. They share a durable workspace only through an explicit, authorized attachment with compatible access modes. A read-only image base can be reused within its authorized trust domain. The same authorization applies when a checkpoint or a warm instance supplies the base. [Storage classes, mounts and recovery](network-and-storage.md)

| Operation | Ownership, accounting and completion |
|---|---|
| Create or claim | Before creating a writable layer, allocating scratch or attaching a volume, durably record the tenant, sandbox ID, activation generation, operation ID and authorized volume identity. Reserve the applicable storage quota once per allocation. Record each returned provider handle against that intent. Before readiness, confirm the private allocations, expected mount target, enforced access mode and required limits. An unsupported isolation requirement fails validation. A partial attach keeps the session pending while its outcome is resolved. |
| Pause, restore or fork | Charge a retained checkpoint to its owner through its retention lifetime. Restore and fork authorize each artifact and external volume again. Allocate fresh private writable state for a new activation. A single-writer workspace can move only after the provider fences the old attachment epoch or confirms that the former workload stopped and detached. A resumed or forked instance cannot inherit write authority from a saved process or mount table. |
| Delete, retry or recover | Stop access for the retiring generation, unmount and detach its own handles, and reclaim its private bytes. Before reassigning a backing allocation, the driver must guarantee a fresh logical allocation free of readable data from the former owner. Treat a timeout as an unknown result. Keep the attachment fenced against reassignment and retain unresolved charges until inspection confirms cleanup. Retries and late callbacks can release only the original allocation and epoch. An explicitly retained volume remains charged to its owner after the session's attachment charge ends. Confirm a session deletion after all its disposable allocations and attachments have reached their terminal state. |

Pool and runtime status can expose aggregate quantities and cleanup conditions. The session inventory keeps the private allocation identities and their recovery state. Node or adapter restart must reconstruct that state from recorded intents and provider observations before an affected writer or backing allocation can be reused.

## Acceptance scenarios

| Scenario | Observable evidence required from an implementation |
|---|---|
| Reserve once, run many | On a real Kind cluster show scheduler-requested capacity for the carrier, kubelet allocation and adapter readback. Create multiple VM sessions on a qualified runtime host and measure the change in Kubernetes objects and writes attributable to sessions. Demonstrate native create, guest command and delete. |
| Evict, partition, replace | Retain an executing guest, block new creates after loss observation or freshness deadline, keep the reservation CR UID, change its Pod UID and resume only after fresh allocation. Replay a stale presence event and an old operation during recovery. |
| Compete for the last slot | Send two creates whose budgets each fit the remaining capacity but whose sum exceeds it. Observe one durable charge and a definitive pre-admission rejection. Repeat across agent restart after node apply but before status write. |
| Crash at ambiguous boundaries | Drop the reply after VM creation, restart WorkloadManager, retry delete while an old create is blocked. Confirm one instance per generation, one released charge, no late resurrection and one terminal outbox entry. |
| Isolate storage through reuse and recovery | Give two sandboxes the same guest mount paths and distinct private data, first within one tenant and then across two tenants. Reopen a retained workspace only under its grant. Lose the response after attach, restore or fork where supported, and retry deletion of the old generation. Inspect guest-visible bytes, writer epochs and quota records. Each private layer stays isolated, a replacement writer waits for fencing, old cleanup cannot detach a new writer, and each charge ends exactly once at the appropriate lifetime boundary. |
| Inspect and remove | Recreate the reservation CR while guests are running. Verify unchanged admissions and sessions. Attempt to report a different node's pool or a controller-owned field with a reporter credential and observe rejection. Drain and delete a pool, check that all charges, runtime instances, ephemeral attachments, carrier and projection are gone. |

These are proposed acceptance tests. A simulated runtime can exercise ordering and faults on Kind. A real runtime host is required for evidence about guest startup, cgroup membership, memory overhead and teardown.
