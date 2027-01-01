# Quark rapidity evolution from three types of hadronic measurement

[Parton machines](parton-machines.md) · [Quark data in a joint fit](tmd-joint.md) · [Coulomb-gauge study and code](tmd-coulomb.md) · [Gluon study](tmd-gluon.md)

[Lin, Wang and Zhao](https://arxiv.org/pdf/2610.24785) review transverse-momentum-dependent (TMD) distributions on the lattice. The Collins–Soper kernel describes evolution in rapidity. In [Tan et al., Eqs. (1)–(4)](https://arxiv.org/html/2511.22547v2#S2) the convention is

$$
K(b_\perp,\mu)=2\zeta\,\partial_\zeta\ln f^{\rm TMD}(x,b_\perp,\mu,\zeta).
$$

A boost ratio of suitably matched quasi wave functions at $P_1^z,P_2^z$ cancels boost-independent factors at leading power. The logarithm of the corrected ratio is divided by $\ln(P_1^z/P_2^z)$. A common multiplicative factor cancels. A boost-dependent error, including a different Fourier tail, can survive and be amplified for nearby boosts. The target is neither the full TMD distribution nor the rapidity-independent intrinsic soft function.

## What changed across routes?

| Route | Primary evidence | What it does and does not resolve |
|---|---|---|
| Quasi-beam functions | [Ebert, Stewart and Zhao](https://arxiv.org/pdf/1901.03685) found that simple definitions of the full quasi distribution fail a one-loop infrared test. Some ratios still match at that order. [Follow-up](https://arxiv.org/pdf/1910.08569) treats renormalization of staples and conversion. [Shanahan et al.](https://arxiv.org/pdf/2003.06063) computed a quenched kernel before a [dynamical study](https://arxiv.org/pdf/2107.11930). | Fig. 14 of the latter changes extraction on the **same** beam functions. Some answers differ by several standard deviations while quoting uncertainties as much as an order of magnitude smaller. Matching order, mixing, power terms and the use of a zero longitudinal separation all matter. The 538 MeV valence pion on one spacing limits physical inference. |
| Ratios of first moments | [Schlemmer et al.](https://arxiv.org/pdf/2103.16991) use a nucleon on CLS H101, $a=0.0854$ fm and $m_\pi=m_K=422$ MeV. [Shu et al.](https://arxiv.org/pdf/2302.06502) compare twist-two and twist-three functions for pions and protons there. | Removing the need for a full $x$ reconstruction leaves a weighted integral parameter $M$ modeled as independent of separation. The first study excludes several channels because of artifacts. The second finds agreement for four cases in an intermediate range, uses SV19 normalization at $3a$ and tests another input in Appendix C. Shared normalization can move the curves together. The test of shape is stronger than an independent determination of the absolute offset. |
| Vacuum-to-pion wave functions | [Li et al.](https://arxiv.org/pdf/2106.13027) address higher-twist contamination in an intrinsic soft-function calculation and also extract the kernel. [Avkhadiev et al.](https://arxiv.org/html/2402.06725v1) and [Tan et al.](https://arxiv.org/html/2511.22547v2) use several lattice spacings. | A vacuum-to-hadron matrix element can be obtained with a two-point measurement. The separate form factor in a soft-function calculation still involves more currents. The two continuum analyses differ in how they separate the transverse shape, finite boosts and cutoff dependence. |

## Which directions in parameter space were measured?

[The CLQCD input table](https://arxiv.org/html/2511.22547v2#S3.T1) gives five ensembles with $2+1$ stout-smeared clover fermions. The last column counts measurements as specified by the authors. It is not a count of statistically independent fields or GPU calls.

| Ensemble | $a$ (fm) | Volume | $m_\pi$ (MeV) | Boost range (GeV) | Configurations × measurements |
|---|---|---|---|---|---|
| C32P29 | 0.10530 | $32^3\times64$ | 292.4 | 1.47–2.21 | $984\times4$ |
| C32P23 | 0.10530 | $32^3\times64$ | 228.0 | 1.47–2.21 | $448\times10$ |
| C48P14 | 0.10530 | $48^3\times96$ | 135.5 | 0.98–1.47 | $204\times24$ |
| F32P30 | 0.07746 | $32^3\times96$ | 303.2 | 2.00–3.00 | $1153\times6$ |
| H48P32 | 0.05187 | $48^3\times144$ | 317.2 | 1.99–2.99 | $550\times8$ |

The only physical-mass ensemble has the coarsest spacing and the lowest available maximum boost. The two finer lattices have heavier pions. The article's summary first names five ensembles and later says four. Table 1, Fig. 15 and the discussion of the imaginary part use five. The table above describes the measured inputs. It does not assert that every point survived every fit.

* [Eqs. (11)–(22) and Figs. 6–14](https://arxiv.org/html/2511.22547v2#S3) use momentum wall sources on Coulomb-gauge-fixed fields **and** retain the gauge link of the operator. A Coulomb wall source does not by itself define the [staple-free operator](tmd-coulomb.md). HYP comparisons concern the renormalized matrix element. The staple-length saturation example at $6a$ belongs to C32P29.
* The analysis uses matching unexpanded in transverse separation. It fits boost-pair dependence with a difference of inverse squared momenta and then interpolates to common transverse distances. The continuum and mass fit at each distance is additive in $a^2$ and $m_\pi^2-m_{\pi,\rm phys}^2$. This avoids a single assumed global shape in $b_\perp$. It still imposes dependence on mass and spacing. The comparison with a joint fit in Fig. 17 cannot resolve a mixed $aP^z$ correction separately. No independent term for that ambiguity enters Eq. (26).
* [Section III.4](https://arxiv.org/html/2511.22547v2#S3.SS4) estimates the mass and spacing systematic from the **nearest** ensemble value to the extrapolated answer at each distance. This is a sensitivity prescription. It can be zero if one point happens to equal the fitted intercept even while other extrapolation forms remain possible. It is not a mathematical upper bound on model uncertainty. The same section varies the long-distance continuation window and compares finite and extrapolated momenta. These are different sources of error.
* [The computing statement](https://arxiv.org/html/2511.22547v2#S4) distinguishes machines producing the fields from Siyuan-1 and the Advanced Computing East China Sub-center used in the analysis, naming PyQUDA and QUDA through HIP. The paper provides no matched decomposition of generation, gauge fixing, inversion and analysis wall time across those systems.

## What the automated reanalysis validates

[Tan et al. on PhysMaster, Figs. 1–4 and Appendix](https://arxiv.org/pdf/2603.22471) start from the preceding study's two-point correlators and Wilson loops. C32P23, $b_\perp=4a$ and 2 GeV illustrate the analysis. They describe literature retrieval, Monte Carlo tree search over modeling choices, one- or two-state fits, normalization, correlated physical constraints on the tails, Fourier transformation and finite-boost extrapolation. Eqs. (7)–(8) use an explicit family in $x$ and $b_\perp$, constrained over $x\in[0.3,0.7]$ and by short-distance theory.

The conventional results are available when the task-specific knowledge base is formed. They are used again when checking results. Agreement is evidence of recovering a known analysis under those conditions. It cannot measure blind accuracy on an unfamiliar ensemble. Smooth continuation can reduce scatter and add model dependence at once. The authors' comparison of months of manual work with hours of automated analysis excludes generation of the raw data. Neither that statement nor the illustrative agreement establishes a like-for-like speedup of a lattice campaign or an expected-utility stopping rule for the search. [LQCDMaster](lqcdmaster.md) studies a separate task with distributed contraction code.
