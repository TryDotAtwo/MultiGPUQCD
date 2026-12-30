# Aurora domain walls from one node to 512

[Measured campaigns](README.md) · [Grid records](grid-records.md) · [Solver and operator scaling](domain-wall-scaling.md) · [Grid communication counters](grid-counters.md)

## A missing baseline changes the answer

[Boyle, SciDAC 2024, slides 15–16](https://www.orau.gov/support_files/2024scidac/breakout/hep/HEP-Peter-Boyle1.pdf#page=15) gives both total and per-node rates for the domain-wall fermion operator on Aurora at $32^3\times48$ four-dimensional sites per node. [The Daresbury presentation, slide 22](https://indico.global/event/15115/contributions/135644/attachments/62603/126190/BoyleDaresbury.pdf#page=22) shows the scaling curve. These presentations document the same performance topic. They are counted here as one series. Approximate readings of the per-node plot follow. Plot resolution limits the last digit.

| Nodes $n$ | TFLOP/s per node $r_n$ | Efficiency $r_n/r_1$ | Efficiency $r_n/r_2$ |
|---:|---:|---:|---:|
| 1 | 16.6 | 100% | — |
| 2 | 11.8 | 71% | 100% |
| 16 | 10.4 | 63% | 88% |
| 64 | 9.0 | 54% | 76% |
| 128 | 8.7 | 52% | 74% |
| 256 | 7.5 | 45% | 64% |
| 512 | 6.9 | 42% | 58% |

At 512 nodes this is roughly 3.5 PFLOP/s. For fixed local work, time relative to one node is $r_1/r_n$. The first transition costs about $0.41T_1$ extra. Going from two nodes to 512 adds about $1.00T_1$ more. A two-node baseline is appropriate for marginal scaling once the workload already requires the network. A one-node baseline includes moving to a multi-node execution. Quoting 58% alone hides that transition. A large aggregate rate can coexist with a factor of 2.4 in time per application relative to one node at equal local work. At fixed global volume shrinking faces and interiors would give a different experiment.

## What can be linked to transport

The SciDAC presentation reports 270 GB/s bidirectional inter-node GPU MPI and identifies host HBM placement, pipelined MPI and SYCL copies over XeLink within a node. It also reports full overlap. The scaling plot does not isolate the portion of that bandwidth available during a particular call. In a simple overlapped model with exposed work $P$, interior $I$ and transfer path $X$,

$$T=P+\max(I,X).$$

Even if every run has $X\le I$, changes to packing, boundary work, contention affecting $I$, synchronization and placement can change $T$. Conversely one measured $T$ is consistent with many pairs $(I,X)$, including some with exposed transfers. A plot of throughput alone can neither establish overlap nor disprove it. The [Grid source comparison](grid-counters.md) separates those ambiguities from a second issue, which bytes the implementation measures.

[ALCF distinguishes six physical GPUs from twelve tiles per node](https://docs.alcf.anl.gov/aurora/data-science/frameworks/ezpz/). The plotted series does not specify tile participation, the mapping of MPI ranks, fifth extent, arithmetic precision or a detailed flop convention. No per-tile number or time from an assumed flop count is assigned here. The 40 TFLOP/s FP64 result in the [SciDAC HEP summary, slide 6](https://www.orau.gov/support_files/2024scidac/breakout/hep/HEP-Breakout-Summary.pdf#page=6) concerns the coarse operator on **Frontier**. The Aurora points cannot establish that coarse-grid speed, an inversion at a specified true residual, or the cost of an independent gauge field.
