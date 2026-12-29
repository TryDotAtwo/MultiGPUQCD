# Overlap on clusters, from a stencil to a charged hadron

[Review index](README.md) · [Staggered and domain-wall solvers](hisq-domain-wall.md) · [Krylov and eigenvectors](krylov-and-eigenvectors.md)

There are **two different spectral investments**. Isolating near-zero modes of the Hermitian kernel $H_W=\gamma_5 D_W$ makes the remaining sign function cheaper. Low modes of the overlap operator can then accelerate light propagators or enter estimators. A basis for the second task can be more expensive than the rest of a job. The spectrum and the useful lifetime of each basis depend on the physical operator.

## A multi-node implementation with an explicit memory trade

[Alexandru et al., SAAHPC 2011, §§IV–V](https://arxiv.org/pdf/1106.4964#page=5) used one M2070 per node and QDR InfiniBand. Their Dslash scaling efficiency at 32 GPUs was about 50% on $24^3\times64$ and 60% on $32^3\times64$. The application timings below are for the smaller lattice, with a stated budget of 3 GB per GPU and about 500 full vectors in aggregate.

| Stage | 32 GPUs, hours | Hybrid storage, hours | 256 Cray XT5 cores, hours |
|---|---:|---:|---:|
| 200 low kernel modes | 0.27 | 0.43 | 0.60 |
| 100 low overlap modes | 2.7 | 4.0 | 10.6 |
| Full propagator, $m_\pi\simeq200$ MeV, adaptive CG, $10^{-8}$ | 0.52 | — | 2.3 |
| Sum of displayed stages | 3.49 | — | 13.5 |

* The Arnoldi space for the first step took about $2.5\times200$ vectors. In the second step the 200 kernel vectors remained resident alongside 250 **half** vectors of a definite chirality. Counting both complete Arnoldi spaces concurrently would incorrectly exclude this schedule.
* A Chebyshev filter $T_{100}(H_W^2)$ needs 200 stencil applications per transfer of the input and return of the result. This amortized host transfers in the hybrid method. Orthogonalizing the expanding basis on the CPU still cost time. The hybrid route is evidence of a capacity option with a measured penalty.
* The paper counts five work vectors for Clenshaw versus $2n+3$ for ordinary multishift CG. Its actual 8/16/24/32 GPU comparison used 40 low modes to fit the smallest allocation, **double-pass** rational evaluation with 18 poles, and a polynomial tuned to the same stated $10^{-10}$ precision. The polynomial won. The caption of Fig. 10 discusses order at $10^{-9}$ while the axes and §V discuss time. The single-pass GPU comparison was left for future work. The 1.1 s application time on 32 GPUs is a separate result using all 200 modes.

At this operating point the second eigensolve alone occupies about 77% of the displayed GPU total. For one propagator, eliminating the last solve entirely could reduce that total by at most 15%. Reusing both bases changes this bound. The timings do not include a competitive undeflated solve at every reuse count.

## A forward citation that changes the unit of reuse

[Lujan et al., §§2 and 4, citing the multi-GPU method as [5]](https://arxiv.org/pdf/1111.6288#page=6) considered neutral-pion electric polarizability on 40 $2+1$ domain-wall configurations at $24^3\times64$, sea pseudoscalar mass near 330 MeV, three nHYP steps. Link phases depend on both the charge and the applied field. The two charges at each of $+E,-E$, plus zero field, required **five pairs of eigensystems per configuration**. Four source positions reused those bases. Seven masses reached approximately 240 MeV. Dirichlet boundaries in the field direction and time made the pion move, requiring a kinematic correction to the energy shift. The authors explicitly reported large statistical errors.

A cost expression for that design is $\sum_{U,f}(S_W(U,f)+S_{\rm ov}(U,f)+\sum_s T(U,f,s,\mathcal M))$ plus contractions and analysis, where $f$ labels a distinct field and charge combination. The multiplicity is 200 distinct setup pairs across the sample if computed once as described. Charging one per gauge configuration undercounts by five. Charging each mass and source a separate setup overcounts. The preceding machine timings cannot simply be substituted into this expression.

## Cross-action controls on V100s

[Zhang et al., Lattice 2021, Tables 1–3](https://arxiv.org/pdf/2201.09004#page=3) cite both Alexandru et al. [10] and the staggered KD paper [11]. Nodes had four V100s and 32 CPU cores. The table recomputes a comparison within each row in seconds. $N$ counts identical propagator jobs sharing one unmodified setup.

| Target | Volume, nodes | CPU | GPU reference | GPU MG | Consequence for reported times |
|---|---|---:|---:|---:|---|
| Clover, $-0.0398$, 12 columns | $48^3\times144$, 9 | BiCGStab 6992 | GCR $652N$ | $515+99N$ | MG wins for $N>515/553$. At one job 614 vs 652 s |
| HISQ, $0.0102$, 3 columns | $24^3\times64$, 1 | CG 523 | CG $17N$ | $334+26N$ | MG costs $334+9N$ extra |
| HISQ, $0.0074$, 3 columns | $32^3\times96$, 3 | CG 1086 | CG $23N$ | $311+42N$ | MG costs $311+19N$ extra |

Clover Table 2 specifies similar residuals around $10^{-6}$. The first-job lead is only 38 s with no uncertainty quoted. Setup-free speedup is $652/99\simeq6.59$. The twisted-clover entry $154+78N$ was also tuned to $m_\pi$ around 300 MeV. Changing discretization to get that timing changes the valence calculation.

The two HISQ outcomes cannot be repaired just by amortizing setup. The [later 4D study](https://arxiv.org/pdf/2212.12559#page=9) used revised operators, very light masses including $0.000569$, a different volume, process grid, stopping comparison and mass list. It gained at the light end and used multishift CG for heavier shifts. These results invalidate a universal ranking by action name. They do not isolate which single change reversed the result. See the [subsequent comparison with deflation](hisq-domain-wall.md).

### Kernel fusion and a shrinking advantage

[Zhang et al., Tables 4–5 and following text](https://arxiv.org/pdf/2201.09004#page=6) compare Chroma with QUDA against GWU. Times below are **Chroma / GWU** in seconds.

| Work | RBC11, $24^3\times64$, $a=0.1105$ fm, one node | RBC08, $32^3\times64$, $a=0.0828$ fm, four nodes |
|---|---:|---:|
| 50 Wilson operations | 0.025 / 0.088 | 0.087 / 0.148 |
| 200 $H_W$ eigenpairs, $10^{-15}$ | 180 / 225 | 281 / 317 |
| 200 projected overlap eigenpairs, $10^{-12}$ | 7384 / 16110 | 8893 / 14370 |
| Propagators, masses 0.03, 0.05, 0.10, $10^{-8}$ | 698 / 1150 | 903 / 1133 |

The 3.52-fold Wilson ratio on RBC11 becomes 1.25 for the kernel eigensolve. The authors cite fusion of $\gamma_5$ with $D_W$, tuning, similar vector costs and network effects. Different volumes, spacing and node counts preclude a strong-scaling inference from the two columns. If each of the last three rows were charged once, the RBC11 comparison would be 8262 vs 17485 s, a derived accounting example. The projected eigensolve accounts for 89% of the former. The $10^{-5}$ sign-approximation illustration in Fig. 2 does not specify the accuracy used in every timed solve.

Equation (7) also needs care. For a truncated Arnoldi factorization the last column generally has a remainder $AQ_k=Q_kH_k+f_k e_k^\dagger$ as in [Alexandru et al., Eq. (10)](https://arxiv.org/pdf/1106.4964#page=6). Dropping it requires invariance or projection. A Ritz pair of the small Hessenberg matrix has residual $f_k(e_k^\dagger y)$ in exact arithmetic for normalized Ritz coefficients $y$. A polynomial filter can collapse distinct eigenvalues, so recovery of eigenpairs should be judged in the intended operator. This observation concerns the displayed formulas, without inferring a bug in the timed code.

## What a reusable file has to mean

A separate, inspectable [PyQUDA GWU interface](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_plugins/pygwu/__init__.py#L187-L224) exposes distinct kernel and overlap basis loads, an overlap polynomial precision, a kernel eigensolver and a [multimass inversion with spin-basis conversion and contact-term option](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_plugins/pygwu/__init__.py#L226-L245). This is evidence of an integration path, without identifying the revision used for the paper.

The [full loader](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_plugins/pygwu/__init__.py#L121-L155) reads a little-endian complex single-precision site layout or a big-endian real double-precision component layout, transposes the latter and applies a signed spin-basis conversion. Both ultimately use complex double arrays in that code. The [chunked loader](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_plugins/pygwu/__init__.py#L158-L184) still allocates the result for all requested modes. Chunking can lower transient storage while leaving the final resident array. The eigenvalue parser splits out a residual field but returns eigenvalues only. This alone cannot certify a restored basis. A downstream check may exist in the backend.

The reusable object must identify links including smearing and background phases, geometry, boundaries, kernel parameters, sign convention, stored operator, spin and parity layout, eigenpair precision and the projection required by the consumer. A changed operator can admit transferred **starting vectors** after appropriate conversion. It requires new evidence for treating them as its exact spectral projector.
