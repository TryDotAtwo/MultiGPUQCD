# Brillouin versus Wilson from a stencil to a fitted mass

[Review index](README.md) · [QPB transports](qpb-exchange.md) · [Boundary ranks](brillouin-rank.md) · [Spectral bounds](brillouin-spectrum.md) · [Overlap solvers](overlap-solvers.md)

The larger stencil can lose badly per application, recover part of that loss in an inversion and win a particular comparison of approximate overlap actions. The three statements refer to different calculations. The multi-node results below use CPUs. None supplies a portable GPU speed ratio.

## What changed between implementations?

[Dürr and Koutsou, 2011, §§V and VII D–E](https://juser.fz-juelich.de/record/18056/files/PhysRevD.83.114512.pdf?subformat=pdfa) sum shortest paths after smearing and project the resulting connections back to $SU(3)$. For offsets with two, three and four distinct nonzero components there are 2, 6 and 24 shortest orders. A single 81-point stencil therefore says little about link preparation. Their study of 16 configurations at $\beta=6.20$ compares extremal and low eigenvalues of the squared shifted kernel, including restriction after removing nine low modes. Much of the reduction of the condition ratio comes from the **upper** end. One near-crossing occurs near $\rho=1.7$ for Wilson and 1.1 for Brillouin. The localization plots on $48^4$ in Fig. 21 are free-field data. Neither a shared deflation subspace nor a guaranteed interacting gap follows.

In [Dürr, Appendix E and Table 13](https://arxiv.org/pdf/2112.14640#page=48), 36 of 40 stored positive-orientation representatives can be nonunitary. A reconstruction from two rows based on unitarity, a force derivative through a projection and the [bound for arithmetic averages](brillouin-spectrum.md) cannot all be transferred blindly across these definitions. [QPB](qpb-exchange.md) supplies separate evidence for an MPI implementation. The [2016 talk, slides 19–24](https://conference.ippp.dur.ac.uk/event/470/contributions/2593/attachments/2191/2419/durr_lat16_talk.pdf#page=20) distinguishes the MPI/OpenMP path from the OpenMP-only Fortran code used to explain the local loop.

## Denominators in the four-core example

From slides 22–24, $24^3\times48$, seven stout steps, $am=0.1$. Times in seconds. The slide labels the multiplies sp/dp and the unpreconditioned BiCGstab inversions mp/dp. Retain those precision qualifications and the restart sums.

| Clover | Approx. $aM_\pi$ for both | Multiply W / B | B over W | Iterations W / B | Invert W / B | B over W |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 0.65 | 0.033 / 0.611 | 18.5 | 45+28+35 / 57 | 18.6 / 88.7 | 4.8 |
| 1 | 0.45 | 0.059 / 0.636 | 10.8 | 74+53+57 / 112 | 40.9 / 179.7 | 4.4 |

Iteration counts alone cannot account for the first reduction. Even $18.5(57/108)\simeq9.8$. A solver includes vector operations, reductions and precision changes. The rows also change the pion mass, so they do not isolate the marginal cost of clover improvement at fixed physics.

[Dürr and Koutsou, Appendix C](https://arxiv.org/pdf/1701.00726#page=34) count 30,168 and 1,368 flops per site respectively for Brillouin and Wilson including the local term. Slide 23 counts 81 rather than 80 accumulations in the final Brillouin sum, giving 30,192. The [later Appendix E](https://arxiv.org/pdf/2112.14640#page=47) explains the distinct 1,344 and 1,320 Wilson conventions. Compare time for matching work before throughput.

For three colours, $v$ simultaneous vectors, no cache reuse except sharing gauge matrices across the vectors, and all fields single precision, the counted traffic per vector per site in **real words** is

$$
 W(v)=240+144/v,\qquad B(v)=1968+1440/v .
$$

The latter is $24(81+1)$ for spinors plus $18\cdot80/v$ for links. At $v=1$ the ratio is $3408/384=8.875$. At $v=12$ it is $2088/252\simeq8.286$, despite the repeated 8.9 on slide 24. The printed 1940 in the multi-vector example of §C.3 must be 1944 to reproduce its total. The older all-double model doubles the byte count. With the links kept single and the spinors double in Appendix E only the non-link term doubles in units of four bytes. These are reference counts, distinct from live memory, measured HBM traffic and [bytes crossing ranks](halo-bytes.md).

## More threads and more sources

* [Dürr, Table 1 and Fig. 5](https://arxiv.org/pdf/1709.01828) uses $32^3\times64$, 12 right-hand sides, first touch, static scheduling and a 64-core KNL. The selected fields fit its 16 GB MCDRAM. Going from 64 to 256 threads takes the reported rate from 301.4 to 356.7 Gflop/s in single and 199.8 to 270.7 in double precision.
* [Dürr, Tables 16–17](https://arxiv.org/pdf/2112.14640#page=24) uses $34^3\times68$, 12 vectors, no clover. With the vector index first in NvNcNs order on a 68-core KNL, 136 to 272 threads changes **seconds per batch** from 1.1326 to 1.0912 in single but 2.0275 to 2.6740 in double. For NvNsNc the respective pairs are 1.1265 to 1.1102 and 2.0228 to 2.5207. The prose on loss after two threads per core fits the double endpoint better. There are no uncertainties to resolve the small single-precision differences. On the dual 24-core Skylake node, NvNcNs at 96 threads takes 0.7262 and 1.3666 seconds.

These observations discourage importing an occupancy rule across geometries or precisions. They also do not determine a device layout. Sharing links by increasing $v$ consumes more spinor and solver storage, changes the fastest varying index available for vectorization, and can compete with splitting independent systems between devices.

## A matched pion is still only part of the comparison

[Dürr and Koutsou, §7, Table 4 and Fig. 16](https://arxiv.org/pdf/1701.00726#page=23) use a QCDSF two-flavour sea near 280 MeV, $40^3\times64$, $\beta=5.29$, $a\simeq0.0728$ fm, three APE steps with weight 0.72, $\rho=1$, an inner Kenney–Laub (KL) sign approximation and outer BiCGstab. For $f_{1,1}$ two valence pions quoted at 520 MeV give

| Clover | $am$ | $aM_\pi$ | Outer iterations | Seconds per RHS | JUROPA nodes | Node-seconds |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 0.010 | 0.192(1) | 2314.3 | 592.9 | 320 | 189,728 |
| 1 | 0.020 | 0.191(2) | 6996.2 | 3858.8 | 200 | 771,760 |

The ratios are about 3.02 in iterations, 6.51 in latency and 4.07 in allocated node-time. The workloads change with the kernels and the allocations, so this cannot give strong scaling. Even within the 160-node clover rows, going from $am=0.03$ to 0.04 lowers the iteration count from 3828 to 2524 but raises elapsed time from 1570.6 to 1656.6 seconds. The table cannot distinguish load variation from a change of inner work. The pion-based extrapolation with clover and $f_{1,1}$ looks compatible with zero shift at about two standard deviations while the PCAC intercept is clearly nonzero. At $f_{4,4}$ the PCAC intercept is compatible with zero at their precision for both kernels.

## Cascades and a change of experiment

[§8 and Table 5](https://arxiv.org/pdf/1701.00726#page=25) explicitly build on [Cundy et al.](https://arxiv.org/pdf/hep-lat/0405003) and [Brannick et al.](https://arxiv.org/pdf/1410.7170) for the Wilson case. Use the kernel as an approximate outer inverse for $f_{1,1}$, then use this level for $f_{4,4}=f_{1,1}\circ f_{1,1}$. The text also constructs an $f_{13,13}$ step. Table 5 measures one and two levels, keeping the same bare mass even in the preconditioners. The test changes to pure gauge at $\beta=6.0$, seven smearings, $am=0.03$, $\rho=1$, no clover, one four-core node, relative residual at most $10^{-9}$.

| Volume | Target | Outer iterations before → after | Published seconds before → after | Time factor |
|---|---|---:|---:|---:|
| $12^3\times24$ | $f_{1,1}$ | 204 → 19 | 864 → 181 | 4.77 |
| $12^3\times24$ | $f_{4,4}$ | 212 → 4 | 3031 → 426 | 7.12 |
| $24^3\times48$ | $f_{1,1}$ | 264 → 25 | 27490 → 5040 | 5.45 |
| $24^3\times48$ | $f_{4,4}$ | 292 → 9 | 132975 → 19835 | 6.70 |

These factors already include the work added per outer iteration. Fig. 17 shows the worst residual for 12 simultaneous sources against wall time, whereas the table caption gives time per RHS. Keep the within-table ratios without inventing another batch conversion. The inner multi-shift problem is distinct from outer preconditioning. A displayed partial-fraction identity does not establish the evaluation path of a particular timing. The HMC discussion in §9 is a prospect, separate from these inversions.

## The moving accuracy target in 2025–26

The [conference report, §4 and Fig. 8](https://arxiv.org/pdf/2512.20223#page=7) and [2026 study, §§III–V and Fig. 14](https://arxiv.org/pdf/2606.27989#page=11) use quenched $24^3\times48$, $\beta=6.20$, one APE step at 0.72, $c_{\rm SW}=0$ and $\rho=1$. Treat these as related evidence. The later work specifies JURECA-DC nodes with two 64-core EPYC 7742 CPUs, single nodes for forward studies and eight nodes for the physical calculations. The bar labels report the cost in core-hours per spinor and configuration and the achieved absolute critical bare mass. Values of the latter below are in units of $10^{-4}$.

| Combination | 2025 cost | 2025 achieved | 2026 cost | 2026 achieved |
|---|---:|---:|---:|---:|
| KL Brillouin | 332.43 | 1.2(4) | 308.40 | 3.7(6) |
| Chebyshev Brillouin | 350.28 | 0.51(14) | 315.36 | 1.6(9) |
| KL Wilson | 368.31 | 0.85(31) | 336.83 | 3.6(8) |
| Chebyshev Wilson | 412.09 | 0.53(41) | 383.83 | 0.5(1.2) |

* The earlier target is approximately one in these units. In spite of the strict inequality in the surrounding text the first central value is **above** one. The later comparison uses four. A lower absolute cost between publications cannot be interpreted as code acceleration. At four the KL uncertainty intervals also cross the threshold. Point estimates of a fitted intercept do not certify a strict upper limit.
* The 2026 headline reduction relative to Chebyshev Wilson is $1-308.40/383.83\simeq19.7\%$. Holding the Brillouin kernel fixed yields only $1-308.40/315.36\simeq2.2\%$ relative to its Chebyshev variant. Holding KL fixed yields about 8.4% relative to Wilson. These are descriptive ratios at selected orders and different achieved errors. The data do not resolve a 2.2% universal effect. The authors discard early oscillatory Chebyshev points and retain $N\ge210$ on Wilson and $N\ge45$ on Brillouin. Reusing these data-dependent cutoffs on other spectra requires justification.
* [Figs. 4–9](https://arxiv.org/pdf/2606.27989#page=7) separate the fitted critical mass (horizontal intercept) from the residual PCAC mass (vertical intercept). The PCAC examples use 12 sources on 25 configurations and jackknife errors. Different sets of configurations are used at different masses. At $am=0.02$ pion plateaux approach about 600 MeV for $n\ge3$. The **cost proxy** used for comparing the critical mass is a calculation at a mass giving roughly 300 MeV. It does not sum the multi-mass fit, the full sampling cost or a continuum analysis. Fig. 12 instead fixes $am=0.05$.
* [Eq. 11 and Figs. 1–3, 11](https://arxiv.org/pdf/2606.27989#page=4) use a squared relative norm of the sign-squared defect on random vectors. Twelve fields were selected to cover squared-kernel condition ratios roughly $10^2$ to $10^7$. The detailed cost plots use two examples, with ten vectors per point in the defect comparison. Wilson can gain at high order, and ordering fields by condition ratio changes with the kernel. This selection cannot estimate a population win probability. In Fig. 11, Chebyshev costs exclude Lanczos setup of 0.71/0.47 core-hours for Wilson/Brillouin on one field and 0.70/0.60 on the other. Charge it at its actual reuse frequency. A sign-squared test alone cannot distinguish the sign from its negative.

## What would decide a distributed comparison?

Freeze the target observable, physical masses, continuum and volume requirements, admissible discretizations and error criterion first. Within the remaining choices compare setup for the actual links, spectral work, full inner and outer solve cost, correction measurements, restart memory and the number of sources sharing each. For fixed links with setup difference $\Delta S$ and measured saving $s$ per accepted source including communication, an extra setup pays on $m$ remaining sources only if $ms>\Delta S$. If source batching changes the time, use the sum over the actual schedule. On a new decomposition a more expensive stencil can stress corners and edges while fewer iterations save reductions. [The boundary rank](brillouin-rank.md), [actual shell traffic](qpb-exchange.md) and [the stopping vector](qpb-residual.md) bear on different parts of that question. No comparison above identifies a cheaper multi-GPU ensemble at fixed continuum physics.
