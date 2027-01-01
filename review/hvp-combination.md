# What was combined in the leading HVP average?

[Review](README.md) · [BMW and hybrid tails](bmw-hvp.md) · [HISQ volume and cost](milc-hvp-scope.md) · [Correlator precision](hvp-tail-record.md) · [Corrected estimators](corrected-measurements.md) · [Smeared cross sections](smeared-ratio.md) · [Cross sections and decay data](hvp-references.md) · [96I measurements in GPT](gpt-96i.md) · [Higher orders](hvp-nlo.md)

All numerical contributions on this page are to the muon magnetic anomaly in units of $10^{-10}$. The [Theory Initiative summary](https://muon-gm2-theory.illinois.edu/white-paper-25/) prints $10^{-11}$. Its recommended **leading-order** lattice hadronic vacuum polarization (HVP) is therefore **713.2(6.1)**. The summary's **704.5(6.1)** includes higher orders evaluated by dispersion relations. The distinction matters when comparing a new lattice calculation.

## Where the spread comes from

A Euclidean time window weights the same vector two-point function as the total with smooth steps. [Blum et al.](https://arxiv.org/pdf/2410.20590#page=2) give the standard transition times 0.4 and 1.0 fm, with width parameter 0.15 fm. The weights for short (SD), intermediate (W) and long (LD) distances sum to unity. Separate analyses can still differ through tail treatment, corrections and fits. A light connected window is one part of the corresponding isosymmetric window.

The [2025 white paper (WP25), §3.4.4, Table 10](https://arxiv.org/html/2505.21476v1#S3.SS4.SSS4) compares the following **light connected LD** inputs in a common definition of isosymmetric QCD. Matching requires specifying the hadronic inputs used to set the scale and tune masses in the theory without isospin breaking. Merely naming the same scale observable leaves other inputs unspecified.

| Primary calculation | Treatment reported by the authors | WP25 convention | Other convention of that group |
|---|---|---:|---:|
| [RBC/UKQCD](https://arxiv.org/pdf/2410.20590) | Domain-wall ensembles, locally coherent low modes, exact distillation. The physical ensembles include $96^3\times192\times12$. | 411.4(4.3)(2.4) | 413.6(6.0)(2.9) with $M_\Omega$ |
| [Mainz/CLS](https://arxiv.org/pdf/2411.07969) | $2+1$ improved Wilson, low modes and explicit spectral information. The abstract's 423.2(4.2)(3.4) includes the other LD components. | 411.4(4.8)(6.0) | 420.8(4.1)(3.5) with $f_\pi$ |
| [Fermilab Lattice, HPQCD and MILC](https://arxiv.org/pdf/2412.18491) | Physical-mass HISQ ensembles and [a study of the two-pion tail](hvp-tail-record.md). | 401.3(2.3)(3.1) | 400.2(2.3)(3.7) with $M_\Omega$, 396.6(2.2)(3.3) with $f_\pi$ |

The absolute difference between the last two rows in the last column is 24.2 for their respective $f_\pi$ prescriptions. It falls to 10.1 in the common column. The residual spread is an actual feature of the comparison. It cannot by itself locate an error in one discretization or tail model.

WP25 treats the three statistical inputs as independent but correlates the finite-volume uncertainties 0.8, 1.7 and 1.4 in row order. It adds 3.1 in quadrature from half the difference between the two averages obtained by dropping Mainz and Fermilab separately. The paper also applies a scatter rescaling. Its Eq. 3.27 gives 406.0(4.9). The isovector piece is $9/10$ of this value. The added isoscalar contribution is 42.5(1.8)(1.5) from Mainz. Thus the published LD combination has several light connected inputs and **one source** for the strange and disconnected LD parts. The charm LD term is negligible at this precision.

There is an unresolved numerical detail in [the paragraph before Eq. 3.27](https://arxiv.org/html/2505.21476v1#S3.E27). It quotes both a scale factor $\sqrt{\chi^2/\mathrm{dof}}=1.6$ and $p=0.2$. For three observations of one mean and the same ordinary two-degree-of-freedom statistic, the first implies $\chi^2\simeq5.12$ and survival probability $\exp(-5.12/2)\simeq0.077$. That conditional calculation does not specify the authors' actual test or covariance prescription. The reported average is retained here. The two displayed diagnostics cannot both be recovered from that simple interpretation.

## Dependence between results

[Sections 3.6.1–3.6.5, Tables 14–18](https://arxiv.org/html/2505.21476v1#S3.SS6) expose where correlated inputs and the order of combination matter.

| WP25 route | Combined LO HVP | Dependence |
|---|---:|---|
| 1. Average by window, then sum and add isospin breaking | 713.2(6.1) | Preferred. The three isosymmetric averages 69.06(22), 236.16(42) and 407.9(5.0) are summed without cross-window correlations in Eq. 3.29. |
| 2A. Average full flavour contributions first | 712.1(6.0) | Partially different inputs, same isospin-breaking average |
| 2B. Combine flavour components of windows | 712.6(6.4) | Exactly the same lattice inputs as route 1, different grouping and uncertainty treatment |
| 3. Average isosymmetric totals, then add isospin breaking | 715.8(5.8) | Scatter correction on the symmetric average, followed by the common correction |
| 4. Average corrected totals | 715.3(8.6) | Scatter correction now affects the uncertainty including isospin breaking. A further long-distance uncertainty enters linearly. |

In route 1 the isosymmetric sum is 713.1(5.0). For isospin breaking, the authors account for omitted terms, convert schemes and include correlations arising from common corrections. For instance, the Mainz result changes from −4.1(4.4) to +5.2(4.4) after the LD conversion. The average +0.1(1.4) acquires an **additional linear** uncertainty 2.0 for assumptions on long-distance correlators, yielding +0.1(3.4). The small central correction does not imply a small uncertainty.

The five totals are sensitive to the combination rule and share inputs. Averaging the rows again as independent estimates would count evidence repeatedly. Their proximity supports stability to these particular regroupings. A common systematic could survive all five.

[WP25 Table 15](https://arxiv.org/html/2505.21476v1#S3.T15) shows an alternative replacing BMW-20 by the then-unpublished BMW/DMZ-24 inputs. Route 1 becomes 713.0(6.1). WP25 does not include the new and old BMW estimates side by side as independent entries. The [BMW/DMZ hybrid at large times](bmw-hvp.md) is also a distinct treatment of the tail.

## A later calculation on the same five ensembles in two schemes

[Alexandrou et al., ETMC, October 2026, Tables I and V](https://arxiv.org/pdf/2610.22224v2#page=57) use $2+1+1$ Wilson-clover twisted-mass quarks, spacings about 0.049–0.079 fm and spatial lengths up to about 7.7 fm. They retune the same simulations. The FLAG inputs use $f_\pi$ and mass ratios. [Appendix C](https://arxiv.org/pdf/2610.22224v2#page=72) describes the $w_0$ targets in WP25 and a modified finite-spacing prescription converging to that scheme. Each row below has its own continuum analysis. The last column is the separately determined total.

| Scheme | SD | W | LD | Isosymmetric total |
|---|---:|---:|---:|---:|
| FLAG | 68.76(23) | 236.40(57) | 414.5(6.6) | 720.0(6.9) |
| WP25 | 68.81(25) | 236.01(60) | 409.6(7.0) | 714.8(7.4) |

The LD central value changes by 4.9 of the total shift 5.2. This is a comparison within the same study. Subtracting the marginal errors in quadrature would require information about their covariance. The authors check closure of the windows against the direct determinations. Their [full 714.9(8.1)](https://arxiv.org/pdf/2610.22224v2#page=2) imports WP25's +0.1(3.4). The shared correction matters in comparing it to WP25's 713.2(6.1).

### What was actually computed

* [Table III](https://arxiv.org/pdf/2610.22224v2#page=14) and [Eqs. 47–52](https://arxiv.org/pdf/2610.22224v2#page=16) link the [low-mode performance study](https://arxiv.org/pdf/2606.27072) to the HVP measurement. B64 uses 400 exact modes, C80, D96 and E112 use 530. The reported reduction of the large-time stochastic uncertainty is about 3–4. The optimized control coefficient gave only about 2% additional reduction, so the production value was one.
* For B96 the cost of the larger exact space led to a multigrid control. There are 490 configurations with 768 full sources and 11,200 sources for the approximate infrared mean. The coarse projection changes the normalization and the fitted coefficient differs appreciably from one. The mean itself has sampling error. With that error included the large-time improvement is about a factor of two. The separate disconnected table for B96 lists 298 configurations with 200 volume sources. These are different counts of work.
* The [hardware and storage record](corrected-measurements.md) distinguishes 54 nodes reported for the multigrid measurement from a memory estimate for the exact method on B96. None of the above factors is a measured speedup of the integrated continuum result. [The HVP acknowledgments](https://arxiv.org/pdf/2610.22224v2#page=60) explicitly assign tmLQCD, LEMON, DD-αAMG, QPhiX and QUDA to **ensemble generation** and list access including LUMI and Leonardo Booster. They do not map each measurement in Table III to a particular device count.
* [The discussion of the tail](https://arxiv.org/pdf/2610.22224v2#page=59) states that explicit reconstruction from the lowest two-pion states was **not used** here. At nonzero spacing the twisted-mass spectrum includes complications from the neutral pion and disconnected terms. The presence of such a reconstruction in another collaboration's result is insufficient evidence for its use here.

The joint record identifies two separable sources of uncertainty at long distances. Measurement strategies control the correlator on an ensemble. Matching, finite-volume corrections, isospin breaking and the treatment of correlations enter again in the final combination. The papers give evidence for both stages with different denominators.
