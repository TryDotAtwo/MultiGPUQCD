# What was measured on the QPACE machines?

[Review index](README.md) · [Early GPU results](history.md) · [QDP-JIT](qdp-jit.md) · [Fugaku](fugaku.md) · [Wilson multigrid](wilson-multigrid.md)

The name spans several architectures. It also appears in papers reporting results on a different machine. How much of a gain from local arithmetic survives the movement of fields, the outer iteration and the full application?

## Before a distributed solve

The French [PetaQCD project, CHEP 2009, Wilson–Dirac studies in B–D](https://www.labri.fr/perso/barthou/ps/PetaQCD_CHEP09_Procs.pdf) described a proposed machine and measured components.

* On a G80 GTX, the half-spinor variant did better for coarser thread assignments. With finer splitting the full-spinor version won. At $32^4$ with a measured 2.4 GB/s host link, transfers took 40% of elapsed time. Keeping intermediate spinors resident cut the exchange frequency by four and the transfer share to 11%. The best reported single-precision rate was about 6.2 GF/s. A change in time fraction alone does not identify a speedup.
* On Cell BE, the authors report 80 GF/s for a single-precision hopping routine using local store. The estimated 48 GB/s requirement exceeded the 25.6 GB/s main-memory interface. Their Wilson–Dirac figure with optimized DMA was 31.2 GF/s. The corresponding double-precision figures were 8.7 and 8.6. A sustained petaflop remained a project objective.

The original QPACE used PowerXCell 8i and a custom three-dimensional torus. [Baier et al., Fig. 6 and accompanying network measurements](https://arxiv.org/pdf/0911.2174) report about 3 μs for half a 128-byte local-store round trip but about 0.5 μs from transmit FIFO to receiving link DMA handoff. Throughput approached 0.9 GB/s with suitable messages and concurrency. Even the two latencies on this one link have different endpoints.

## QPACE 1, from local blocks to a physics sample

[Nobile, §§3–7, Figs. 1–2](https://arxiv.org/pdf/1109.4279) uses a Schwarz alternating procedure (SAP) with Dirichlet subproblems and local minimal-residual steps. Updating boundary residuals permits overlap with other block solves. The available local store changes once code and buffers for the rest of SAP are present.

| What ran | What the paper reports |
|---|---|
| Isolated block with IBM xlc | 50% floating-point efficiency for $8^2\times6^2$. The large executable mattered in local store. |
| Smaller blocks with GCC, $8^2\times4^2$, $8\times2\times6^2$, $8\times10\times2^2$ | Block efficiencies 36%, 34%, 30%. Complete SAP 25.9%, 23%, 19.3% respectively with four local iterations and ten cycles. The weak-scaling plot through 256 nodes times SAP. |
| BQCD HMC example, $32^3\times64$, $\kappa=0.13632$, $\beta=5.29$, 256 nodes | Of **solver time**, 75% was SAP, 13% the double-precision Wilson–Dirac operator and 12% spinor algebra. |
| Near-critical valence test, $16^3\times32$, $\kappa_\mathrm{val}=0.13768$ | Restart dimension sharply changes SAP-GCR convergence. Deflated restarting with ten retained vectors in dimension 32 is compared with GCR at 32, 70 and 100. The authors report cases where deflated FGMRES converged and GCR failed. Both were integrated in BQCD. An automatic retreat to CG was prospective. |

A second **75%** has a different denominator. [Nakamura et al., §§4, 6–7 and Fig. 4](https://arxiv.org/pdf/1103.1363) report about 75% of **application time** in solves on QPACE versus 95% on Blue Gene/P for demanding QCDSF runs near 170 MeV and 3.6 fm. Some BQCD code still ran on the control processor. Multiplying these two fractions would mix different workloads.

The same paper describes an alternative to porting selected kernels. A PPE-only trial exposed the instantiated QDP++ expressions, a generator supplied SPE functions and the application was rebuilt. In the Chroma spectrum section without specialized kernels, 617.9 s on the control processor became 142.4 s with acceleration on a QS22. The Xeon 5130 comparison was 83.5 s. Both the large improvement over that first port and the slower absolute result survive the comparison. See also the later [expression offload work](qdp-jit.md).

Two physics records locate the downstream work more precisely than machine acknowledgments alone.

* [Bali et al., nucleon isovector momentum fraction](https://arxiv.org/pdf/1207.1110) used the first 1,000 of about 3,500 configurations generated on QPACE at $N_f=2$, $48^3\times64$, $m_\pi=157(6)$ MeV, $m_\pi L=2.74(3)$. The paper discusses possible excited-state contamination. Its forecast of smaller errors used prospective statistics.
* [Braun et al., pion distribution amplitude, Table IV](https://arxiv.org/pdf/1503.03656) mark individual QPACE ensembles within a mixed campaign. An entry at the same $\beta=5.29,\ \kappa=0.13640$ has $64^3\times64$, 1,599 configurations and three measurements each. Equal bare parameters do not identify the volume, sample or contraction machine.

## QPACE 2 and 3, two distinct comparisons

[The QPACE 2 report, end of §3](https://arxiv.org/pdf/1502.04025) locates its large multi-node tests on **Stampede**. The full QPACE 2 was unavailable. [Heybrock et al., §VIII C, Figs. 6–7, Table III and footnote 8](https://arxiv.org/pdf/1412.2629) give the underlying Knights Corner (KNC) observations. The relative residual target was $10^{-10}$ with a double-precision outer solve. Three production inputs had different masses and tuned solver parameters.

| $64^3\times128$, three degenerate flavours at the SU(3) symmetric point | KNC count | Time per solve | Global sums |
|---|---:|---:|---:|
| Mixed Richardson with BiCGStab, shortest listed time | 256 | 2.90 s | 1,473 |
| Domain decomposition, uniform | 256 | 1.22 s | 27 |
| Domain decomposition, preliminary nonuniform time partition | 640 | 0.70 s | 27 |
| Domain decomposition, uniform | 1,024 | 0.65 s | 27 |

At equal 256 devices the time ratio is about 2.38. Comparing the two shortest times gives 4.46, the context of the approximate factor of five. These ratios are calculated from the table. The latter changes the device count. At 640 devices, four time lengths of 28 and one of 16 cover 128. The reported average core load rises from 53% to 85% relative to the uniform 1,024-device case, with slightly longer elapsed time. The $48^3\times64$ light two-flavour case used six deflation vectors and a different reference solver. Transplanting the large-volume numbers there changes the equation and baseline.

[DD-αAMG on QPACE 3, Tables 1–2 and Figs. 2–6](https://arxiv.org/pdf/1710.07041) actually compares QPACE 2 and 3.

* Half storage for selected structures increased single-core Schwarz rates from 7.4 to 9.0 GF/s on KNC, but reduced them from 9.7 to 7.6 on Knights Landing (KNL) with the tested Intel compilers. KNC supported load/store conversion. The replacement instruction sequence on KNL degraded this implementation. These tests concern storage and conversion inside the preconditioner.
* At $32^3\times96$ with fixed solver parameters and tuning of process count, mapping and fabric thresholds, KNL with DDR4 performed much like KNC despite roughly 100 versus 28 Gbit/s available per processor. KNL using flat MCDRAM reached about 2.1 times KNC. This comparison supplies no independent speedup for the interconnect change.
* Dips at six and twelve KNLs exposed the QDP++ site-to-rank mapping and a possible interaction with blocking on-node transfers. The separate halo benchmark held off-node volume per node fixed while changing the number of endpoints and on-node traffic.

## QPACE 4 and the scope of an architecture comparison

[Meyer et al., Grid on QPACE 4, §§4.2–4.3, Figs. 6–8](https://arxiv.org/pdf/2112.01852) used a system of 64 A64FX processors in two EDR partitions of at most 32 nodes each. The Wilson and domain-wall MPI plots go to 32 nodes. Strong cases were $128\times64^3$ and $64\times32^3$ with $L_s=16$ for the latter. Both showed a multi-node penalty even at large local volumes. The authors found less than 3% difference between one and four ranks per node and left the cause unresolved.

For the alternative real/imaginary layout, GridBench did **not** implement MPI. The reported up to 20% gain on QPACE 4 and 12% on Fugaku are single-node domain-wall results. [Fugaku's large-scale Wilson–clover solve](fugaku.md) used different software and a different network path. These papers document both successful scale-out and a scaling problem on the same processor family. They do not isolate the processor, the library or the network as the single cause.
