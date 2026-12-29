# A five-dimensional solve for a four-dimensional observable

[Review index](README.md) · [Overlap error](overlap-accuracy.md) · [Multigrid](hisq-domain-wall.md) · [Trajectories](hmc.md)

There are three decisions here. One chooses a physical kernel and sign accuracy. Another chooses an algebraic representation. A third chooses a solver, decomposition and placement. Two different auxiliary matrices can encode exactly the same rational action, and two matrices of identical size can encode different physics.

## Equivalence, determinant and residual

[Edwards, Joó, Kennedy, Orginos and Wenger, Lattice 2005, §§1–3](https://pos.sissa.it/020/146/pdf#page=2) organize partial fractions, continued fractions and Cayley/domain-wall representations through Schur complements. See also [Kennedy's lectures, §4](https://arxiv.org/pdf/hep-lat/0607038). With an invertible auxiliary block, write

$$M=\begin{pmatrix} A&B\\C&D\end{pmatrix},\qquad S=D-CA^{-1}B.$$

Solving $M(u,x)^T=(0,b)^T$ gives $Sx=b$, and $\det M=\det A\det S$. For invertible auxiliary transformations $L,R$, the matrix with blocks $(LAR,LB,CR,D)$ keeps $S$ exactly. Thus reordering, rescaling and grouping auxiliary coordinates can change the preconditioner, SIMD layout and conditioning while preserving the effective equation. A changed kernel, approximation interval or degree requires a separate accuracy argument. For dynamical simulations account for $\det A$, all transformation determinants and regulators, including any gauge dependence. An equivalent valence solve alone gives no equality of sea measures.

For an inexact solve put $r_u=-Au-Bx$ and $r_x=b-Cu-Dx$. Elimination gives

$$b-Sx=r_x-CA^{-1}r_u,\qquad
\|b-Sx\|\leq\|r_x\|+\|CA^{-1}\|\|r_u\|.$$

A row scaling $L=\eta I$ can shrink the displayed auxiliary residual by any positive $\eta$ while growing the reconstruction factor by its reciprocal. With $r_x=0$ the full block residual can appear arbitrarily small at unchanged physical error. Use the physical residual, or a bound with the actual factors, for cross-representation comparisons. Reconstructing an approximate auxiliary initial guess from $x$ is also possible by solving $Au=-Bx$ to the required accuracy. This makes the block structure relevant to chronological storage as well as to the final solve.

## A controlled comparison with an imperfect cost measure

[Edwards et al., §§4.2–5, Figs. 2–6](https://pos.sissa.it/020/146/pdf#page=9) compare Wilson applications at a given residual mass. Their 15 two-flavour RBC configurations had $L_s=12$, sea $am_q=0.02$, $m_\pi$ near 500 MeV. The $H_W$ valence variant was matched at $am_q=0.0115$. They used CGNE at a stated target $10^{-7}$ with even-odd preconditioning. BiCGStab and MR failed to converge in their tests. The interval lower end for Zolotarev was set to one percent of an estimated upper end. This is an experimental choice specific to the study.

Continued fractions with Zolotarev and either $H_W$ or $H_T$ were among the best. Standard domain wall with $H_T$ fared worst by that metric. Rescaling the kernel in the tanh approximation lowered residual mass at similar Wilson count. They also considered a second defect moment to test cancellations. Their time-summed residual-mass prescription and a time-slice correlator are distinguished in §4.2. Neither the number of Wilson applications nor a common $L_s$ controls live vectors, reductions, block inverses, halo overlap, or the low spectrum on another ensemble.

There is an actual [continued-fraction operator with alternating coefficient signs in Chroma](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/eoprec_ovlap_contfrac5d_linop_array_w.cc#L26-L60). Its existence establishes an implementation. Requiring the exact approximation, conventions, even-odd treatment and solver used for a historical timing would need further provenance.

## Following a method from a preliminary result to production

1. [JLQCD, Lattice 2006, §§3–4 and Table 1](https://arxiv.org/pdf/hep-lat/0610026#page=6) saw relaxed 4D improve on ordinary CG and even-odd 5D improve again without low-mode projection. At $m=0.035$ the preliminary 512-node Blue Gene HMC comparison was 63 min for nested CG versus 22, 26 or 23 min for three 5D settings. Their acceptance entries ranged from 0.68 to 0.80 in the latter cases. This motivated a production change.
2. [JLQCD two-flavour study, Eqs. (16), (27)–(28), Tables 1–3, Figs. 9 and 19](https://arxiv.org/pdf/0803.3197#page=9) covers $16^3\times32$, $a$ about 0.12 fm, six masses at $Q=0$, trajectory length 0.5 and additional fixed sectors. For the solver comparison at $m=0.025$ they turned off low-mode preconditioning on both sides, compared the 4D residual against Wilson count and found another factor of about three from 5D over relaxed 4D. In production, 5D omitted low-mode preconditioning, used a cheaper determinant during MD and corrected the remaining ratio with a noisy test involving a strict 4D solve. Two CGNE calls were needed for the squared inverse there. MINRES did not materially lower cost.
3. [JLQCD's $2+1$ implementation, §§2–4](https://arxiv.org/pdf/0710.2730#page=3) incorporates low modes in the even-odd 5D solver using small dense algebra. The two-flavour article explicitly reports removal of its costly noisy step in the later implementation. The $2+1$ solver plot is labelled 512 Blue Gene/L nodes, $16^3\times48$. The reported trajectory took about 1–2 hours on **1024** nodes with length 1.0 and 80–90% acceptance. The change in sea, extent, length and algorithm rules out reading a scaling rate from those two studies.

### The production denominator

Selected $Q=0$ rows of the two-flavour Tables 1–2 give CPU minutes per trajectory on Blue Gene/L and $P_{\rm HMC}$. Error parentheses belong to the reported probability.

| $m$ | 4D min, $P_{\rm HMC}$ | 5D min, $P_{\rm HMC}$ | Raw time ratio | Ratio after dividing each time by its tabulated probability |
|---|---|---|---:|---:|
| 0.015 | 50, 0.875(7) | 26, 0.686(6) | 1.92 | 1.51 |
| 0.025 | 41, 0.900(3) | 22, 0.816(5) | 1.86 | 1.69 |
| 0.035 | 28, 0.739(7) | 19, 0.875(5) | 1.47 | 1.74 |
| 0.050 | 23, 0.781(5) | 15, 0.879(5) | 1.53 | 1.73 |

These last columns are derived from central values. Fig. 17 relates $P_{\rm HMC}$ to the Hamiltonian change, and Eq. (28) gives a distinct noisy correction. If a conditional acceptance $q$ for that step is still outstanding, multiply the last ratio by $q$. At 0.015 the lead would require $q>26(0.875)/[50(0.686)]\simeq0.663$. Do not charge a second rejection if working from a combined acceptance. Fig. 19 uses yet another comparison, model-correcting Wilson counts to $P_{\rm HMC}=0.8$ with assumed fourth-power step dependence. None of these columns includes a measured autocorrelation correction for a specific observable.

Table 3's 46 versus 12 min with and without reflection/refraction also changes the topology-suppressing determinant, gauge coupling, mass, solver parameters and sampled sectors. Its approximately fourfold ratio describes two simulation strategies, with different finite-volume implications.

## Resolving two implementation ambiguities

**Signed modes.** The displayed definition after [Eq. (2.3) in the proceedings](https://pos.sissa.it/042/101/pdf#page=3) and [preprint](https://arxiv.org/pdf/0710.2730#page=3) includes a sign in the purported complementary projector. On an orthonormal stored negative mode $v$ this gives $(I-\sum_j\mathrm{sign}(\lambda_j)v_jv_j^\dagger)v=2v$. It fails idempotence. [Matsufuru's July 2009 technical note, Eqs. (3.12)–(3.14)](https://research.kek.jp/people/matufuru/Research/Docs/Overlap/note_overlapsolver.pdf#page=8) separates the unsigned projector $P_H=I-\sum_jv_jv_j^\dagger$ and the signed exact low-mode contribution. Use that separation for the derivation. The publication discrepancy does not identify the code used for the runs.

**Rank and communication.** The same [note, Eqs. (3.30)–(3.35)](https://research.kek.jp/people/matufuru/Research/Docs/Overlap/note_overlapsolver.pdf#page=11) explains the $2(N_{\rm sbt}+1)$ **bound on the generated subspace** for a vector, its chiral partner and the even projections of the stored vectors and their partners. Full rank of the underlying block is compatible with this small subspace. There is one setup inversion and $2N_{\rm sbt}$ scalar products per application of the resulting correction. These products can be reduced together where independent. A distributed implementation must price their collective latency and vector reads as well as the fifth-direction work.

### Matched work and unmatched residuals

[The 2009 note, Table 1 and §4](https://research.kek.jp/people/matufuru/Research/Docs/Overlap/note_overlapsolver.pdf#page=11) states the 1024-node job class, one $16^3\times48$, $2+1$ configuration, sea masses 0.100 and 0.100, $Q=0$, eight subtracted modes and $\|r\|^2/\|b\|^2<10^{-20}$. The [2008 presentation, slide 9](https://www.jlab.org/conferences/lattice2008/talks/poster/hideo_matsufuru.pdf#page=9) also states 1024 nodes. Preserve these labels separately from the 512-node proceedings plot. Do not treat similar curves as independent replications.

| Valence mass | Degree | 5D seconds / thousand Wilson applications | 4D seconds / thousand Wilson applications |
|---|---:|---:|---:|
| 0.015 | 10 | 203.8 / 321 | 787.9 / 2281 |
| 0.015 | 20 | 330.1 / 642 | 1050.0 / 2377 |
| 0.100 | 10 | 41.0 / 65 | 161.2 / 467 |
| 0.400 | 20 | 28.7 / 56 | 55.4 / 125 |

Here each cell is a pair of reported quantities. At 0.015 and degree 10 the Wilson-count ratio is 7.11 while the elapsed-time ratio is 3.87. At degree 20 they become 3.70 and 3.18. The note warns that the squared norm of $b-D^\dagger D x$ for 5D was about an order larger. Equal stopping parameters did not demonstrate equal achieved physical residuals.

The note reports use of 4D multishift for partially quenched spectroscopy and the tested single-mass 5D route for HMC. At degree 10 a hypothetical list with $0.015,0.025,0.035,0.050,0.100$ costs $203.8+141.2+104.7+75.5+41.0=566.2$ s by serial addition of the 5D rows. **Even the single 4D light solve** is 787.9 s. Shared shifts alone cannot show a 4D win on this particular list if adding shifts costs nonnegative time on that baseline. This is a conditional bound, not the timing of the production list. Batching, changed residual requirements, more masses, other formulations and setup reuse can all change it.

[§5](https://research.kek.jp/people/matufuru/Research/Docs/Overlap/note_overlapsolver.pdf#page=13) describes reconstructing the 5D state from 4D history, reducing stored history by $2N_{\rm poly}+1$ in that representation. It also reports about 15% improvement for an adaptive-degree dynamical solve, almost none for the preconditioner, and no adoption in that simulation code. A Hermitian even-odd variant did not reduce cost. These last two reports summarize earlier work in the public note. They do not establish timings on an accelerator.
