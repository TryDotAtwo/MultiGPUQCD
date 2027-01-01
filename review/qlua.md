# What a Qlua calculation tells us about GPU use

[Software map](software-map.md) · [Contractions](contraction-code.md) · [Nonlocal parton distributions](nonlocal-partons.md) · [Bias correction](corrected-measurements.md)

## One language, several solver interfaces

The [MIT project description](https://web.mit.edu/qlua/index.html) places Qlua above QMP, QDP/C and QIO. Its list of inverters includes QOPQDP, Möbius domain wall (MDWF) and, in configured builds, QUDA. The [build3 installation guide](https://web.mit.edu/qlua/install.html) identifies the 2026.10e build system and explicitly distinguishes CPU and CUDA targets. A Lua script using lattice objects does not identify its accelerator backend. [FUEL/QHMC](software-map.md) is a separate Lua route.

The [lattice manual](https://web.mit.edu/qlua/manual/lattice.html) allows specification of a process grid, blocks of ranks and lexicographic or reversed rank order. Omission requests delegation to QDP. One public USQCD revision shows how specific that delegation can be.

* [Lattice construction](https://github.com/usqcd-software/qlua/blob/15d2469b123a9a3f93d0c7762ccaca19ac95ed90/sources/lattice.c#L291-L309) passes a Qlua layout to QDP and creates the all, even, odd and empty subsets. [Neighbor shifts](https://github.com/usqcd-software/qlua/blob/15d2469b123a9a3f93d0c7762ccaca19ac95ed90/sources/lattice.c#L414-L447) distinguish sending to a neighbor from reading from it. The signs of those two operations are opposite.
* [The layout callback](https://github.com/usqcd-software/qlua/blob/15d2469b123a9a3f93d0c7762ccaca19ac95ed90/sources/qlayout.c#L53-L162) uses allocated QMP dimensions for a non-switch topology. On the switch path it factors the node count, seeks a large divisible extent, uses the extent and prior divisions to settle ties and has an extra-factor path if none divides. It then forms wrapped neighbor ranks. This is a specific arithmetic rule. It neither profiles candidate routes nor determines the physical fermion phase across the seam.
* [Module registration](https://github.com/usqcd-software/qlua/blob/15d2469b123a9a3f93d0c7762ccaca19ac95ed90/sources/qlua.c#L967-L1018) includes compile-time gates for clover, MDWF and extensions. The sources at this commit and the later MIT distribution are separate evidence. Reading this callback does not establish the executable used in any publication below.

The [Level III solver manual](https://web.mit.edu/qlua/manual/solvers.html) distinguishes a single spinor from a propagator. For the documented solver closures a spinor returns solution, achieved residual, iterations, time and work. A propagator is solved by columns and returns tables of residuals and iterations by colour and spin alongside the result. The optional relaxed mode can return even after failure to converge. In the separate Wilson multigrid interface, QOPQDP accepts explicit per-level parameters, blocking, restart limits and two residual fields. Per-call overrides and a status query exist. Those settings belong to that interface. They cannot be inferred for a QUDA run from the word “multigrid”.

## Two papers share more than an ensemble

[Unpolarized proton PDF at NNLO, §II and Table I](https://arxiv.org/pdf/2212.12569) explicitly identifies GPU calculations in Qlua, QUDA multigrid for propagators and all-mode averaging with exact and sloppy stopping criteria $10^{-10}$ and $10^{-4}$. The sea was a physical-mass $N_f=2+1$ HotQCD HISQ ensemble at $a=0.076$ fm, $64^3\times64$. The valence operator was Wilson–clover after one HYP step. Separating sea and valence avoids classifying these as HISQ inversions.

[The transversity follow-up, §II and Table I](https://arxiv.org/pdf/2310.19047) specifies Qlua for propagators and final correlators and identifies the same inversion route and stopping criteria. Crucially, it says the transversity correlators were computed alongside the unpolarized ones, with added statistics at one large momentum and separation. Each table lists 350 configurations.

| Nucleon momentum integer $n_z$, smearing boost $k_z$, separation in lattice units | Unpolarized exact, sloppy | Transversity exact, sloppy |
|---|---:|---:|
| 0, 0, 6 | 1, 16 | 1, 16 |
| 4, 2, 8 | 4, 128 | 4, 128 |
| 6, 3, 10 | 5, 140 | 5, 140 |
| 6, 3, 12 | 5, 140 | 13, 416 |

These are the source/sample entries as printed. At the final kinematics, the difference is eight exact and 276 sloppy per tabulated entry. It is inappropriate to sum both tables as independent production campaigns, to infer a uniform multiplier for all momenta, or to equate these entries with independent gauge fields. The paired record establishes shared work and a targeted extension. It gives neither a GPU count per solve nor wall time for extracting either distribution.

A separate [two-nucleon calculation using Qlua and Tiramisu](contraction-code.md) concerns reorganization of contractions. Its arithmetic reduction addresses a different consumer of the propagators. Qlua use alone cannot transfer that reduction to the PDF calculation or identify which contractions ran on GPUs.
