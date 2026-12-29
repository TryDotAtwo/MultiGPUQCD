# When is a spectral investment worth making for overlap fermions?

[Review index](README.md) · [Measured overlap pipelines](overlap-performance.md) · [Wilson multigrid](wilson-multigrid.md)

A propagator, a squared system in molecular dynamics, low modes for an estimator and an approximate space for an inner solve are four different deliverables. The algebra and the accounting both affect the ranking.

## What structure buys

For a Hermitian, nonsingular kernel $H$, $V=\gamma_5\,\mathrm{sign}(H)$ is unitary. Up to scaling, the massive overlap matrix is $\rho I+V$. Shifting by a scalar leaves the Krylov space unchanged for a common starting vector. Shifted unitary minimal residual (SUMR) exploits the unitary Arnoldi structure for a short recurrence. The assumptions need revisiting for inexact sign applications and for a general right preconditioner.

[Arnold et al., §6 and Fig. 5](https://arxiv.org/pdf/hep-lat/0311025) report a saving of order 50% in their propagator tests against CGNE or MINRES on a symmetrized equation. For the squared equation, two SUMR sweeps lost to direct CG on the squared operator. A measured advantage in solving $Dx=b$ need not survive the change to $D^\dagger D x=b$. Even with exact arithmetic, errors in an intermediate solve can be amplified in the second.

[Cundy et al., nested iterations, Appendix C](https://arxiv.org/pdf/hep-lat/0405003#page=26) separate a different issue. Projecting low Wilson modes speeds up shifted solves inside the sign approximation. Defining the sign approximation on a different interval also has implications for the force. Their MD treatment holds the lower approximation bound fixed and updates eigenvectors when the field changes.

### A decision recoverable from old data

Tables C.1–C.2 give one relGMRESR(CG) inversion at $\mu=0.1$, configuration 1 on each volume. Each pair below is **eigenvalue calculation / inversion** in seconds. Preserve the authors' row $n_p=1$ as printed, including its zero setup on one size.

| Volume | 1 | 10 | 20 | 30 | 40 | 50 | 60 |
|---|---:|---:|---:|---:|---:|---:|---:|
| $4^4$ | 18 / 131 | 14 / 30 | 22 / 24 | 31 / 19 | 60 / 17 | — | — |
| $8^4$ | 0 / 9144 | 111 / 1269 | 118 / 796 | 172 / 568 | 274 / 459 | 361 / 387 | 410 / 340 |

With one inversion per refresh, the fastest displayed **totals** are 44 s at 10 and 733 s at 40. Inversion alone would choose 40 and 60. At $8^4$, reducing Wilson applications from 63,566 to 45,732 by going from 40 to 60 still adds 17 s to the total.

**Derived reuse scenario.** Suppose $N$ solves share an unchanged setup and each costs the reported $t_i$. Then $C_i(N)=S_i+Nt_i$. The following lower envelopes are algebra on the displayed seconds, without a noise model or a claim that the paper measured the reuse scenario.

* On $4^4$, choose 10 for $N=1$, 30 for $2\leq N\leq14$ and 40 thereafter, for positive integer $N$. The 20-mode option never wins for known integer $N$. At $N=2$, the margin over it is just 1 s.
* On $8^4$, choose 40 for $N=1$ and 60 for $N\geq2$. The break point is $(410-274)/(459-340)=8/7$. The 50-mode alternative is above the lower envelope. At one inversion the 30-mode total is only 7 s above the minimum.
* For a changing field the relevant reuse length ends at a change that invalidates the setup. Substituting the total trajectory length would favor expensive projections for the wrong reason. If refreshed vectors are recycled approximately, their update time and the new iteration distribution enter explicitly.

### Why pruning by hindsight is unsafe

Consider the same two tables with one certain solve and a possible second, with probability $p$ conditional on information **before** setup. Assume the choice is committed for those solves and linear time is the loss. No value of $p$ is estimated here.

On $4^4$ the expected costs of 10, 20 and 30 modes are $44+30p$, $46+24p$ and $50+19p$. **The 20-mode option is strictly best for $1/3<p<4/5$**, despite never winning for either realized length. The thresholds come from the intersections of the measured cost lines. A selector keeping only winners from completed jobs would discard the optimal decision in this interval. An upgrade after seeing another RHS is a separate policy needing incremental setup measurements.

On $8^4$ choose 60 instead of 40 only for $p>1/7$, with a tie at equality. Perfect advance knowledge of the second solve could save at most

$$\min\{102p,\ 17(1-p)\}\ \mathrm{s}\ \leq 102/7\ \mathrm{s}.$$

Indeed, committing to 40 loses 102 s when a second solve arrives and committing to 60 loses 17 s otherwise. This is an upper bound for a probe resolving only reuse, within this fixed table and cost model. Charging more than that to learn reuse cannot pay. A probe that also performs productive work or resolves a different uncertainty has another cost model. These small old examples supply neither a modern mode count nor a prior for production.

## How accurate do the modes need to be?

[Cundy and Lee, §§6–7](https://arxiv.org/pdf/1501.01855#page=18) used dynamical overlap $8^3\times32$, $\mu=0.03$, $m_\pi$ near 460 MeV. They display a zero-charge configuration and report stronger deflation with an exact zero mode. Approximate eigCG modes were poor as eigenpairs yet sufficient for their spectral preconditioner after one or two right-hand sides. The Galerkin variant for SUMR needed better modes. eigSUMR slowed markedly at higher requested accuracy. Generating useful eigenvectors also limited how far they could relax inner sign evaluations. The article distinguishes a conservative proven sign bound and a less conservative practical estimate. A successful preconditioner alone cannot qualify the same vectors for a spectral observable.

## The Wilson alternative and a reversal on two GPUs

[Brannick et al., §§4–5, Tables 1–3 and Figs. 7–8](https://arxiv.org/pdf/1410.7170#page=16) studied an auxiliary Wilson operator with a separately chosen mass. If $D_W$ were normal its polar factor would preserve the eigenvectors and remove the eigenvalue magnitudes. This motivates a shifted Wilson inverse. Actual non-normality limits the argument. A variable, inexact DD-αAMG solve calls for a flexible outer method. Smearing changes both the suitability of the preconditioner and, if applied to the target links, the physical problem.

On Juropa with 1024 processes their defaults included double-precision outer reduction by $10^{-8}$, restart 100, single-precision two-level Wilson preconditioning to $10^{-1}$, and sign relaxation. Footnote 5 reports MG setup at most 2% of total time and omits its separate timing. They report factors from four to over ten, with stronger performance after smearing. The recursive experiments include different deflation dimensions. For one or two systems, their thick-restarted sign evaluation made the extra PARPACK setup unattractive.

[Cundy and Lee, Lattice 2015, §§2–3, Tables 2–5](https://arxiv.org/pdf/1510.06897#page=4) directly cite that method [12] and nested iteration [11]. They used a four-core Xeon and two GK110 Titans. Three over-improved stout steps, a GPU Chebyshev polynomial, concurrent CPU kernel-mode correction, fused Wilson and polynomial algebra, and a separate Wilson preconditioner with ten inexact deflation vectors and SAP form one implementation. Their test of Jacobi–Davidson stalled on a dense spectrum at larger volume. This limits the suggested route to high-accuracy eigenpairs in the earlier eigSUMR study.

| Overlap inversion on two GPUs, mixed precision, relative $10^{-13}$ | eigSUMR-based recursive solver, s | Wilson-preconditioned recursive solver, s |
|---|---:|---:|
| $8^3\times32$, $\mu=0.05$ | 7.09 | 12.93 |
| $8^3\times32$, $\mu=0.01$ | 9.29 | 29.14 |
| $20^3\times64$, $\mu=0.01$ | 4030 | 1086 |
| $20^3\times64$, $\mu=0.0033$ | 12396 | 2571 |

At the shared $\mu=0.01$ even the sign of the comparison changes. Volume, sea and operator details differ, so these rows cannot identify a universal switching volume. The large-volume light case is about $4.82\times$ faster with Wilson preconditioning. The separate sign-kernel times in their own code drop from 0.1448 to 0.1396 s with a second GPU on the small lattice and from 15.31 to 8.71 s on the larger one. The conclusion gives $20^3\times24$ for an approximately 40-minute inversion while Tables 2, 3, 5 and Fig. 2 use $20^3\times64$. Use the tabulated geometry for the tabulated numbers. Eigenvalue timings were explicitly withheld, and Wilson-mass tuning used a fixed-step residual proxy once per ensemble. The table cannot establish the total cost of a new ensemble with no prepared bases.

A fair comparison therefore retains the short-recurrence solver, direct squared solve, kernel projection, amortized overlap deflation and inexact auxiliary Wilson solve where legal. It prices the remaining RHS and estimators, measures residuals in the intended operator and keeps a distinct branch for a changing gauge field.
