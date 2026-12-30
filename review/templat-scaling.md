# What TempLat actually scales and what crosses a node boundary

[Review](README.md) · [HILA communication](hila-communication.md) · [Nested partitions](nested-cuts.md) · [Real-time gauge theory](glasma-dynamics.md)

The [TempLat paper](https://arxiv.org/abs/2607.24908) gives a useful multi-GPU comparison outside standard fermion solvers. It separates field evolution and communication and reports a crossover against HILA. Which portions of the result transfer to a proposed real-time gauge calculation?

## Separate three workloads

| Evidence | Operation and conditions | Scope of the observation |
|---|---|---|
| [Florio and Sattler, Figs. 4–5](https://arxiv.org/pdf/2607.24908#page=8) | Classical three-dimensional SU(2) Yang–Mills, temporal gauge, periodic, double precision, one ghost layer, leapfrog. Ten warm-up steps, 100 timed steps. Noctua2 has four 40 GB A100s per node, NVLink inside and InfiniBand outside, one MPI rank per GPU. Strong sizes $576^3$ and $1152^3$, weak scaling to $1024^3$ at 32 GPUs. | Kick and drift cost per local site are approximately flat under weak scaling. The ghost exchange grows. Under strong scaling the smaller problem shows the inter-node transition and eventual underloading more clearly. |
| [TempLat versus HILA, Fig. 6](https://arxiv.org/pdf/2607.24908#page=10) | A single real scalar with quartic interaction, seven-point spatial operator, Gaussian initial conditions. Strong sizes $768^3$ and $1536^3$, weak scaling about $512^3$ per GPU. Device synchronization and MPI barriers separate phases. | TempLat begins with a timing advantage. HILA scales better far enough into strong scaling to cross it. The authors point to differences in MPI and decomposition. They leave the initial single-GPU offset unexplained. The crossover is for the scalar comparison. |
| [CosmoLattice 2.0, Fig. 1](https://arxiv.org/pdf/2607.24978#page=18) | The [mixed SU(2), U(1) and matter model](https://github.com/cosmolattice/cosmolattice/blob/61e84eac4a0d35e8ab02fc7ede613605c7575d2b/models/lphi4SU2U1.h#L24-L42) uses $384^3,768^3,1152^3$. The 100 steps include spectra every 50 and averages every 10. | Reported order-ten speedup with one A100 as counterpart to a full dual EPYC 7763 node with 128 cores. The simpler scalar comparison is about fivefold. Neither factor is a pure-gauge or QCD production speedup. |

[Table 1 of TempLat](https://arxiv.org/pdf/2607.24908#page=3) lists four real link components and three algebra components for SU(2). With all three directions of links and electric fields resident, that representation alone takes $3(4+3)8=168$ bytes per site, before halos, scratch and observables. For $1152^3$ this exceeds 250 GB, so a one-device baseline on a 40 GB A100 cannot simply be assumed. The weak-scaling table quotes about $3.3\times10^7$ sites per GPU. The first label in the text extraction of Fig. 5 reads $384^3$ at one GPU, which would be about $5.66\times10^7$. The $1024^3/32$ endpoint gives $33{,}554{,}432$. Treat the first normalization as unresolved without the plotted inputs. It is unsafe to infer precise parallel efficiency from those labels alone.


## What the public revision can reproduce directly

[The SU(2) example](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/examples/classical_su2.cpp#L73-L150) sets up noncommuting links, uses forward and backward plaquettes in the momentum step, updates links with the group exponential and reports energy drift. The gauge dynamics and a test quantity are visible. A sphaleron-rate measurement would additionally need the appropriate ensemble and dynamics, Gauss-law control, smoothing or a topology definition, time correlations and an uncertainty analysis.

The [benchmark source](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/benchmarks/su2_evolution.cpp#L7-L10) references a separate comparison program. [Grid extent and steps](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/benchmarks/su2_evolution.cpp#L86-L106) are build parameters. [The memory toolbox](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/include/TempLat/lattice/memory/memorytoolbox.h#L55-L66) and [domain split](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/include/TempLat/fft/fftmpidomainsplit.h#L53-L70) inherit a process topology from the FFT backend.

In the inspected driver the [kick](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/benchmarks/su2_evolution.cpp#L146-L149) and [drift](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/benchmarks/su2_evolution.cpp#L272-L286) have tags, with no distinct halo tag there. The call uses one outer repetition. [Automatic warm-up](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/include/TempLat/util/benchmark.h#L225-L242) requires at least ten outer repetitions. [The timer](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/include/TempLat/util/benchmark.h#L45-L58) includes the ending device fence and MPI barrier. [Aggregation](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/include/TempLat/util/benchmark.h#L128-L164) averages intervals across ranks by tag and [outputs seconds](https://github.com/cosmolattice/templat/blob/c79bb1e67b7fd654fe05e600542fa1e885afa2c8/include/TempLat/util/benchmark.h#L266-L273). The plot's separate halo time, per-local-site normalization and phase warm-up therefore require additional provenance. Source availability alone does not identify the plotted driver or establish an error in the paper.


## A count that separates two possible explanations

For the scalar stencil, split an $N^3$ periodic cube into $p_xp_yp_z=P$ rectangular owners with divisible dimensions. Counting **outgoing face values** once per direction, excluding local periodic copies and retaining both faces for a two-way split, the global count per step is
$$
S(p)=2N^2\sum_{i:p_i>1}p_i .
$$
For a balanced pencil this is approximately $4N^2\sqrt P$ and for a three-direction block $6N^2P^{1/3}$. At fixed local volume the former grows as $P^{1/6}$ per rank, the latter stays constant in the idealized balanced family. [The paper](https://arxiv.org/pdf/2607.24908#page=9) reports a timing trend closer to $P^{1/2}$ for the SU(2) halo. Shape, synchronization and routing are plausible contributors. Face counts alone cannot identify the cause. The plaquette stencil also has edge dependencies beyond the seven-point scalar model.

At $P=32$ with four GPUs per node, compare two possible placements for a divisible $N$.

| Rank grid | Contiguous ranks per node as a grid | Node grid | All outgoing rank faces divided by $2N^2$ | Off-node faces divided by $2N^2$ |
|---|---|---|---:|---:|
| $(8,4,1)$ | $(2,2,1)$ | $(4,2,1)$ | 12 | 6 |
| $(4,4,2)$ | $(2,2,1)$ | $(2,2,2)$ | 10 | 6 |

For each coarse node boundary, the rank faces partition that boundary exactly. The three-direction block saves a sixth of total rank payload with **equal aggregate off-node payload**. Even total face counts can tie at 8 ranks, since $(4,2,1)$ and $(2,2,2)$ both sum to six over active axes. Different peer counts, message sizes, injection contention and individual rank loads can still matter. This is a constructed pair of feasible placements, with no claim that the paper used these mappings.

For a workload alternating local evolution and spectra, compare retaining FFT ownership throughout with changing ownership between phases. If $k$ steps under block ownership would save $k(t_{\rm pencil}-t_{\rm block})$, changing is worthwhile for elapsed time only if this exceeds the extra redistribution, layout conversion, synchronization and any change in transform time under that plan. Check peak coexistence of buffers first. If field evolution and existing transform layouts can share a transpose, count only the incremental transfer. The comparison needs the actual measurement cadence and exposed times. A halo-only crossover does not settle it.
