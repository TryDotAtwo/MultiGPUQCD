# Which links have to cross a process boundary?

**An opportunity specific to the dependency graph, derived here.** A Wilson plaquette staple needs some diagonal neighbors. Filling every direction on every edge oversupplies it. Even after removing all higher codimensions and tracking dirty checkerboards, a second saving is available from the joint support in displacement **and link direction**. This is a payload and message count for a given representation. It is neither a timing nor a claim of priority.

## What has actually scaled

[Sun, kwqft, preprint §§3.5–6](https://arxiv.org/pdf/2610.09766#page=5) implements pure SU(N) Yang–Mills, with N and dimension specified at compile time. Plaquette checks include comparison with exact two-dimensional results and literature at higher dimension. The application combines subgroup heatbath with overrelaxation. A sweep here has no fermionic force or Krylov solver.

* [Fig. 2](https://arxiv.org/pdf/2610.09766#page=10) times **one heatbath** per trajectory at SU(4), β=6 on **one A100**. Native CUDA time divided by Kokkos time varies from 0.815 at L=8 to 0.994 at L=72. Kernel organization also differs. This ratio alone cannot isolate an abstraction cost.
* [Table 5 and Fig. 3](https://arxiv.org/pdf/2610.09766#page=11) time a heatbath **plus one overrelaxation**. At 24³×64, β=6 on one LX2 CPU (8 ranks, 38 threads/rank), SVE-512 across sites takes 0.119 s versus 0.248 s scalar for SU(4). At 128³×256 and β=11.028 on 16→512 **CPU nodes**, 19.5→1.2 s is about 16.2× on 32× the resources. The rounded endpoints imply 312→614.4 node-s per trajectory. Intermediate superlinear doublings and the final efficiency drop occur in the same series. The authors discuss cache, HBM locality, boundary work and synchronization. There is no corresponding 512-node GPU result in this comparison.
* [Fig. 4 and §6.4](https://arxiv.org/pdf/2610.09766#page=12) average 50 heatbath plus overrelaxation pairs at 24³×64, β=6. The A100 leads for $N\leq5$. The reported crossover with **one** 304-core LX2 lies between 6 and 7. The RTX 5060 Laptop series ends at 10 because of the 8 GB capacity. For $N\geq4$ the HIP/DCU time is about 1.3–2.6 times the CUDA/A100 time. The [conference presentation, slide 28](https://indico.itp.ac.cn/event/437/contributions/2827/attachments/1654/2672/pdf#page=28) gives a coarser comparison of roughly 3×. Register pressure and occupancy are the author's interpretation of the change with $N$. These fixed-volume comparisons do not measure distributed DCU scaling or a fermion trajectory. See also [early DCU deployment reports](china-ports.md).

## From the current source to a count

Read the linked revision independently of the binary behind the paper. [The heatbath](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/include/monte.hpp#L469-L525) refreshes a shared halo, updates the boundary **first**, fences, starts an exchange of the newly changed direction and parity, then issues the interior update with ghosts disabled. [The site partition](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/src/gauge_halo.cpp#L135-L166) uses the union of both faces of every decomposed axis. For local extents $l_i$ and partitioned axes $S$, the fraction left for this interior is $\prod_{i\in S}(1-2/l_i)$ when all $l_i\ge2$. A single split extent of two removes this overlap window completely.

[Allocation](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/src/gauge_halo.cpp#L21-L92) covers every signed one- and two-axis offset along split axes. [Region indexing](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/include/neighbor_access.hpp#L41-L79) compresses the displaced dimensions, splitting by parity when the first free extent is even. [Adjacent stale blocks coalesce](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/src/gauge_halo.cpp#L189-L233) within an offset. [Posting](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/src/gauge_halo.cpp#L301-L373) addresses the Cartesian ranks at opposite offsets for send and receive, using MPI_BYTE after optional host staging. [Completion](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/src/gauge_halo.cpp#L381-L433) includes Waitall, any required copy back and a fence. Nonblocking calls allow overlap. They do not measure progress or the exposed time. Each chunk's byte count is cast to int, so representability is a separate precondition at very large local faces or N.

Assume an even four-dimensional local lattice with parity-split regions, one rank per domain, periodic boundaries as implemented, full link matrices, a valid halo at entry and exactly one dirty $(\mu,p)$ at a time. Count outgoing payload of **one complete sweep**, over directions and parities, without the cold refresh, reunitarization, other consumers or protocol headers. Define

$$
V=\prod_i l_i,\qquad F=\sum_{i\in S}V/l_i,\qquad
E=\sum_{i<j,\ i,j\in S}V/(l_i l_j).
$$

There are two face signs and four edge signs. Each region carries all four link directions over the sweep. Each parity accounts for half its sites. Hence $B_{\rm current}=8F+16E$ link matrices per rank. With $s=|S|$ the number of outgoing MPI calls is $8[2s+4\binom{s}{2}]$ when each dirty block is posted separately, even if several offsets map to one rank. Cold refresh can coalesce adjacent blocks and has a different call count.

## A sufficient smaller exchange

The [two terms in the staple](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/include/gauge_ops.hpp#L47-L81) for each $\nu\ne\mu$ read

$$
U_\nu(x) U_\mu(x+\nu) U_\nu^\dagger(x+\mu),
\qquad
U_\nu^\dagger(x-\nu) U_\mu(x-\nu) U_\nu(x-\nu+\mu).
$$

Interpret $+i$ as requiring a ghost on the receiver's upper side. [The resolver](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/include/neighbor_access.hpp#L251-L293) wraps unpartitioned axes locally. Take the union of all reads over update directions and sites, tracking the **link index** on each displacement.

| Receiver offset | Link directions sufficient at that offset | Why |
|---|---|---|
| $+i$ | all except $i$ | A positive shift is along the other direction. This remains true if the negative component of the two-step shift stays local. |
| $-i$ | all four | The backward term uses the link along $i$ and every transverse link at $x-i$. |
| $+i-j$ | only $j$ | Only the last factor of the backward term can cross both faces. |
| $+i+j$ or $-i-j$ | none | Neither occurs in either product. |

Exchange these subsets with **the same freshness schedule**, using the receiver's sign convention at both ends. For each dirty block, remove rows with no use of that direction. Every remaining read sees the same old or updated value it would have seen in the original sweep, by induction over the direction/parity steps. The interior never consults the ghost buffer. This argument preserves the original order of local operations, random draws and field updates. No approximation or reordering of the Markov kernel is needed.

Thus $B_{\rm subset}=7F+2E$, and retaining one call per needed half-region gives $2[7s+2\binom{s}{2}]$ sends. On a local $8^4$ split on every axis, $F=2048$ and $E=384$. The example gives **22,528→15,104 matrices** (33% fewer) and **256→80 sends**. Multiply by $2N^2$ real numbers for a full complex matrix. The interior fraction is only $(6/8)^4\simeq0.316$. With just one split direction the payload reduction falls to 1/8. For $D\ge3$ with parity-split faces and edges, the same union gives $D(2F+4E)\to(2D-1)F+2E$.

## Where this would and would not help

* The mask can be generated from shifted reads for each consumer. A shared halo needs validity per retained region and field component, or a safe full refresh before another consumer. In particular, the current [validity labels](https://github.com/sunwayihep/kwqft/blob/c69d4cc143dcb723017172940c4c85180c7d9fd4/include/gauge_halo.hpp#L10-L22) alone cannot certify newly requested omitted slots. Recompute the union for rectangles, clover loops, gauge fixing, smeared actions, field-strength observables, open boundaries or different update schedules.
* This comparison keeps direct sends. Forwarding through faces, sending intermediate products, fusion across operations and topology-aware aggregation can change latency, bytes, live buffers and ordering. The expression is a sufficient construction under the stated representation. It is not a universal lower bound on communication.
* Reducing traffic can have zero wall-time value if the relevant transfers are already hidden. The useful discriminator is the exposed pack, start, wait, copy and synchronization time in the trajectory at the target decomposition. Reuse any trace that already bounds it. Compare that bound over remaining sweeps against specialization, setup and any extra validity work before implementing. The [extended-halo analysis](halo-bytes.md) concerns a different mechanism, padding of messages in a staged exchange.
