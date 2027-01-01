# From finite-volume energies to the ρ and K* poles

[Cost of the correlators](pion-scattering.md) · [Operator projections](operator-bases.md) · [Spectral extraction](spectroscopy.md)

The eigenvalues of a finite box are real. A width arises through the energy dependence of scattering, inferred from how levels move with volume, total momentum and symmetry sector. In the elastic single-partial-wave reduction, each level constrains $\delta_1(E^*)+\phi(E^*,L,\mathbf P,\Lambda)=n\pi$, with $\phi$ a known finite-volume function. This reduction needs justification for the chosen irrep $\Lambda$. Coupled channels or mixed waves generally require a matrix quantization condition. A pole requires a further analytic continuation of the amplitude. In the convention of [Boyle et al., Eq. 59](https://arxiv.org/pdf/2406.19193#page=13), $\sqrt{s_{\rm pole}}=M-i\Gamma/2$ on the appropriate unphysical sheet.

## A distinction measurable within one analysis

[Wang et al., §§2 and 4, Eqs. 25–26, 29–30](https://arxiv.org/abs/2502.03700) use nine CLQCD $2+1$-flavour Wilson–clover ensembles with three spacings, $m_\pi\simeq135$–320 MeV, including three volume pairs. They use 100 spatial Laplacian modes on the 24 and 32 lattices and 200 on 48, with sources on all times. The physical-pion point is on one ensemble. The acknowledgments attribute a list of clusters to ensemble generation. They supply no scaling curve for the following fits.

| Physical-point result in MeV | Mass coordinate | Width coordinate |
|---|---:|---:|
| Breit–Wigner fit, evaluated at its real mass | 781.6(10.0) | 146.5(9.9) |
| Same parameters, second-sheet pole | 768.1(10.0) | $2\times70.5(4.9)$ |
| Hamiltonian effective field theory pole, scheme A | 787.0(15.0) | $2\times59.0(6.0)$ |
| Same framework, scheme B with the additional $\omega\pi$ channel | 777.0(15.0) | $2\times60.0(6.0)$ |
| Scheme B at the real-axis $90^\circ$ crossing, [Eq. 31](https://arxiv.org/pdf/2502.03700#page=10) | 782.0(13.5) | 155.0(12.0) |

The first two rows differ by 13.5 MeV in mass without any new gauge data. A real-axis $90^\circ$ phase crossing and the real part of a pole need not coincide for an energy-dependent width. The last two rows exhibit the same distinction within a second description of the data. Between frameworks, what is extrapolated also changes. The Hamiltonian treatment fits levels and extrapolates a bare mass with hadron loops. Its channel variation tests a model choice. These results are correlated and the differences are descriptive.

## Why the width varies across reports

* [Bali et al., Tables III–IV and discussion](https://arxiv.org/pdf/1512.08678#page=13) could not resolve a difference between their Breit–Wigner and continued results at available precision. Their two-flavour, near-physical, single-spacing study gives $m_\rho=716(21)(21)$ and $\Gamma_\rho=113(35)(3)$ MeV. The second errors are scale errors. They acknowledge missing systematics and an additional complication from tuning the valence strange mass in the $K^*$ case.
* [Werner et al., discussion of Eq. 35](https://arxiv.org/pdf/1907.01237#page=15) report $769(19)$ and $129(7)$ MeV from $2+1+1$ flavours. They explore spacing dependence, then omit an unresolved cutoff term in the preferred extrapolation. The lightest pion entering the fit is about 300 MeV. The width constrains the curvature of the mass fit, and the authors question both the fit quality and the Breit–Wigner assumption. The reported use of tmLQCD, Lemon, QUDA and R and the JUQUEEN and JURECA allocations do not identify a node count per inversion.
* [Fischer et al., Fig. 4 and Eq. 6](https://arxiv.org/pdf/2006.13805#page=5) instead include a near-physical point in a **two**-flavour three-mass inverse-amplitude fit. They find pole parameters $786(20)$ and $180(6)$ MeV and assign 2.5% for undetermined cutoff effects. The width has moved from below to above the experimental reference. Flavour content, mass coverage, fit and cutoff control all changed. This comparison cannot isolate the sign of a sea-strange effect.
* [Niehus et al., §§IV–V and Appendix D](https://arxiv.org/pdf/2009.04479#page=6) analyze CLS and HadSpec inputs. Two-loop inverse-amplitude fits improve $\chi^2$ while leaving statistically unsatisfactory descriptions. The downturn of the mass at high pion mass in one analysis does not recur for the other dataset. Extra flexibility may absorb discretization effects. For HadSpec the lower-order extrapolation was closer to the quoted physical reference.

## A physical-mass calculation with a resolved error budget

[Boyle et al., Fig. 1 and Eqs. 9–10](https://arxiv.org/pdf/2406.19194#page=3) find 13 $K\pi$ energies in six irreps and 21 $\pi\pi$ energies in ten on $48^3\times96$ domain-wall fields at $m_\pi=138.5(2)$ MeV, $m_K=498.9(4)$ MeV. They exclude $K\pi$ irreps mixing S and P waves in their single-wave treatment. At physical masses, $K\pi\pi$ and $4\pi$ can open in the energy range of interest. [The full paper, §V](https://arxiv.org/pdf/2406.19193#page=19) motivates treating their effect as small using decay fractions, phase space and avoidance of nearby level crossings. Coupled two- and multiparticle correlator matrices are outside the reported calculation.

| Pole quantity in MeV | Central | Statistical | Fit ranges and amplitude models | Other estimates | Scale |
|---|---:|---:|---:|---:|---:|
| $M_\rho$ | 796 | 5 | 15 | 48 | 2 |
| $\Gamma_\rho$ | 192 | 10 | 28 | 12 | 0 |
| $M_{K^*}$ | 893 | 2 | 8 | 54 | 2 |
| $\Gamma_{K^*}$ | 51 | 2 | 11 | 3 | 0 |

[Table III and Eqs. 78–81](https://arxiv.org/pdf/2406.19193#page=19) distinguish the data-driven spread from a combined 6% allowance including a 5% discretization estimate based on $(a\Lambda)^2$ with $\Lambda\simeq400$ MeV. The single spacing cannot measure this effect. The dominant component changes between masses and widths. Zeroes are as printed, at integer MeV precision.

## Which fit combinations actually enter the answer?

[Boyle et al., Eqs. 62–69 and Fig. 5](https://arxiv.org/pdf/2406.19193#page=14) estimate $10^{20}$–$10^{40}$ combinations of time windows. They approximate a joint information criterion by contributions from correlators and the phase-shift fit, retaining within-level time covariances and correlations among energies. They draw from the correlator weights and apply the remaining phase-shift weight. Uniform draws took order $10^5$ attempts for a first fit with reduced $\chi^2$ near one in their illustration, compared with $10^2$–$10^3$ using the informed proposal. Fig. 5 uses 50,000 samples per histogram before the final weighting. These diagnostics measure access to plausible fits. They do not measure the accuracy of the covariance approximation or the elapsed time to a pole uncertainty.

[Li et al., §3 and Appendices C–D](https://arxiv.org/pdf/2603.16266v3#page=7) compare two treatments for $K^*$. On C48P14 they fit 300 sampled combinations across 2,000 bootstrap samples and compare with one set of windows per bootstrap for 10,000 samples. The latter mixes statistical and window spread and supplies the main results across eight ensembles and three parameterizations. Agreement on C48P14 supports that specific comparison. Applying the full nested procedure everywhere was beyond the reported study.

**Version detail.** In [v3, Eq. 50 and Table 6](https://arxiv.org/pdf/2603.16266v3#page=17) the extrapolated pole is $882.10-i\,22.73$ MeV, also in the abstract. [Section 5 in the same version](https://arxiv.org/html/2603.16266v3#S5) instead gives $881.0-i\,22.36$ MeV with different errors. The shift is smaller than the first uncertainty. Using Eq. 50, the central pole width is 45.46 MeV. Its quoted uncertainties cover sampled window and parameterization choices subject to the authors' qualifications. Variations of the extrapolation ansatz, finite-volume corrections and isospin breaking are omitted. A ranking by the size of the second parenthesis would compare different uncertainty budgets.
