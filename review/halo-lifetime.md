# When may a sender reuse a remote face?

[Review index](README.md) · [HILA](hila-communication.md) · [QUDA](execution-paths.md) · [Halo volume](halo-bytes.md)

A dependency distance can determine a memory requirement even with perfect communication and no floating-point error. The argument below is a derivation for a specified protocol. It is useful for reviewing or generating halo code. It makes no priority claim.

## Two different ordering requirements

For each physical receive region distinguish **publication**, all payload writes visible before the consumer reads, from **release**, the last read finished before any overlapping write of the next generation. These are different edges in a dependence graph. The NVSHMEM [signal operations](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html) specify delivery of the corresponding data for put-with-signal. The [memory model](https://docs.nvidia.com/nvshmem/api/latest/using.html) describes conflicting accesses, waits, fences and completion. Completing an outgoing put does not report the remote application's last read.

Even a strictly ordered network and an unbounded sequence counter do not store previous payloads. Waiting for counter $\ge t$ can succeed after version $t+1$ has replaced version $t$. Changing this to equality can leave the receiver waiting forever.

## Exact bound in a repeated directed exchange

Assume a fixed directed graph of remote communication, repeated rounds with no skipped messages, and an independent receive region for each edge. A rank $i$ issues its outgoing writes for round $t$ before completing its local receive phase $R_i(t)$. The latter includes the last reads from all incoming communication buffers, possibly just an unpack into private storage. All these reads wait for the matching published data. Rank $i$ may issue outgoing writes for round $t+1$ only after $R_i(t)$. Assume correct publication and no additional cross-rank dependencies, acknowledgements, throttling or global barriers. We ask for safety for **every** allowed interleaving, including arbitrary skew.

Let $W_{ij}(t)$ denote the overwrite at rank $j$ by rank $i$. With circular storage of $q_{ij}$ versions on this edge, the required ordering is

$$
R_j(t)\prec W_{ij}(t+q_{ij}).
$$

Here we model the receive phase as one event, allowing its last read to be this edge. The minimum depth in that model is

$$
q_{ij}=1+\operatorname{dist}_{G}(j,i),
$$

with infinite depth meaning that no fixed capacity suffices for unbounded rounds under those assumptions.

**Sufficiency.** Every return-path edge $u\to v$ propagates $R_u(s)\prec W_{uv}(s+1)\prec R_v(s+1)$. Traverse a shortest path from $j$ back to $i$, then add the local step to the next write. Local program order permits any greater depth.

**Necessity.** In the event graph every cross-rank propagation from one receive phase to another costs a round. Reaching a write from the last receive phase costs one further round. At smaller depth the required precedence is absent. In a finite prefix, order the ancestors of the overwrite first and delay the unconstrained receive phase. The old payload can be lost even with no overlapping hardware accesses. This is a schedule argument, independent of timing estimates.

| Communication actually repeated | Depth per directed edge in the model |
|---|---|
| Neighbour sends both ways every round | Two, since the reverse edge carries the previous receive completion |
| One-way ring of $P\ge2$ ranks | $P$, because the return path has length $P-1$ |
| Sender with no return path | No finite depth for an unbounded sequence |

For two ranks and one slot, both send version one. B pauses before unpacking. A unpacks B's data, updates its field and sends version two, overwriting B's unconsumed version one. B resumes with a counter of two. A concrete input is a uniform zero field, followed by a shift into a separate field and a sitewise increment back into the original field, then the same shift again. The first shift must give zero everywhere. Receiving one on the face falsifies it.

A reciprocal **machine link** does not imply a reciprocal **dependency**. A one-way directed shift is possible even on a torus. For variable schedules use the actual time-expanded graph and test the path from the last read to the next aliasing write. Include partial parity overlap, in-place output, communicators, skipped cached gathers, counter resets and stream ordering. Per-face release can improve on a whole-phase bound. If the value is consumed in a later kernel, move the release event accordingly. Acknowledged credits, a barrier after release, or disjoint regions with a proven return dependency change the graph. Depth and credits must also fit simultaneously with the live fields and workspace.

## What the code establishes

### HILA

The [October 2026 change](https://github.com/CFT-HY/HILA/commit/4987acb6b8e2b9c51e91d1e0d44ef29e9088f927) reports replacing 21 global barriers per gauge sweep by per-neighbour signals and about 5% improvement at 128 GH200. At revision 56e850c:

* [Receive storage and expected counts](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/field.h#L112-L121) are per field. The [receive pointer](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/field_comm.h#L101-L117) selects by direction, sometimes with a parity offset. Two successive ALL gathers in one direction on a live field reuse the same region. The [initial signal allocation](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/field_comm.h#L460-L471) contains a barrier. It is not repeated for each use.
* [stream_gather](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/field_comm.h#L475-L518) issues fused put-with-signal or put, quiet and signal. [Selection](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/backend_gpu/hila_gpu.cpp#L478-L525) uses an environment-derived queue-pair count and allows an override. Interpret this as a backend policy. The [vendor variable](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html) concerns RC queue pairs in IB proxy transports. It does not measure application-level buffer lifetime.
* [Generated overlap code](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/hilapp/src/codegen_gpu.cpp#L1513-L1565) completes outgoing operations, enqueues unpack and orders compute with events. Compare [the other generated path](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/hilapp/src/codegen_gpu.cpp#L373-L400). The [receive side](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/field_comm.h#L1111-L1142) waits on an incremented expectation with a greater-or-equal test, then [a GPU kernel reads the communication buffer](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/backend_gpu/field_storage_backend.h#L272-L310). Avoiding [recycling on field destruction](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/backend_gpu/field_storage_backend.h#L316-L337) protects a different lifetime.

In these paths I find local ordering and arrival signals, but no corresponding remote release acknowledgement before reusing the same field's slot. The two-rank schedule therefore exposes a **missing guarantee from these operations alone** for repeated fresh ALL gathers. Application-level synchronization between uses, additional generated dependencies, or a transport imposing stricter progress could preclude it in a particular execution. A decisive discriminator would be a documented ordering from the remote unpack to the next write, or a failing shifted-field example on the actual path. No failure frequency, affected ensemble or reproduced output is claimed. This is independent of the [historical inter-stream fixes](hila-communication.md).

### QUDA

[Two developer reports and a mixed-operation trace](quda-release.md) connect the directed-cycle bound to a three-GPU gauge exchange, distinguish a split-grid reset, and check the next writer in a proposed fix.

The [SHMEM Dslash policy](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_policy.hpp#L471-L512) issues packing and interior work, applies an exterior stage when separate, advances the signal counter and alternates the halo index. [Exterior blocks](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/dslash_helper.cuh#L682-L733) wait for the relevant faces, including dependencies at intersections. Repeated reciprocal Dslash on a serialized stream with two distinct slots and last use before the next launch has the return path above. The actual [tuning counter rules](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/dslash.h#L174-L186) and [distinct exchange-ghost counters](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_quda.cu#L25-L41) prevent generalizing this observation to every launch.

Publication is a separate audit. In one inter-node path compare [nonblocking puts](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/shmem_pack_helper.cuh#L61-L90) followed by [separate signal operations](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/shmem_pack_helper.cuh#L132-L165) with the [combined exchange-ghost operation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/shmem_pack_helper.cuh#L193-L217). The generic API for a standalone signal describes an update of the signal object. A portable payload-ordering argument for the separate pair needs the applicable transport guarantees. Compare the vendor's [blocking put, fence and signal example](https://github.com/NVIDIA/nvshmem/blob/213046a97553aec744ec41caa7b1eb77dfba806b/examples/ring-bcast.cu#L19-L30) and [integrated put-with-signal implementation](https://github.com/NVIDIA/nvshmem/blob/213046a97553aec744ec41caa7b1eb77dfba806b/src/include/non_abi/device/common/nvshmemi_common_device.cuh#L1892-L1931). This inspection neither demonstrates an ordering failure in QUDA nor certifies all supported transports.

### A transferable stencil and a molecular dynamics example

NVIDIA's Jacobi example [updates the other array and sends its faces](https://github.com/NVIDIA/multi-gpu-programming-models/blob/042097c63cd5e19e8b44ffd03ed8e162f4f30ab1/nvshmem/jacobi.cu#L205-L231), then optionally [signals both neighbours after completion](https://github.com/NVIDIA/multi-gpu-programming-models/blob/042097c63cd5e19e8b44ffd03ed8e162f4f30ab1/nvshmem/jacobi.cu#L130-L144), [waits, checks a norm at selected iterations and swaps arrays](https://github.com/NVIDIA/multi-gpu-programming-models/blob/042097c63cd5e19e8b44ffd03ed8e162f4f30ab1/nvshmem/jacobi.cu#L494-L550). The old halo read in step $t+1$ finishes before that step's outgoing **notification**, which the peer needs before starting step $t+2$. The notification point matters because writes can start inside the compute kernel. [Summit results, Fig. 4](https://developer.nvidia.com/blog/?p=18979) report up to 3.3× against MPI at 64 six-GPU nodes on a fixed $16\mathrm{K}\times16\mathrm{K}$ Jacobi problem. There is no corresponding claim for Wilson inversion or for this exact source revision.

The [GROMACS implementation report](https://developer.nvidia.com/blog/a-practical-guide-to-gpu-initiated-communication-for-molecular-dynamics-at-scale/) separates independent atoms from those forwarded in later pulses, reverses the dependencies for forces and combines local and system-scope notifications. It reports 1,649 versus 1,126 ns/day for 45,000 atoms on four GPUs and a 1–3% edge for MPI in some large compute-bound cases. The transferable idea is the dependence partition for [staged gauge exchanges](halo-bytes.md). Atom counts, rates and the schedule of its reverse accumulation do not transfer directly.
