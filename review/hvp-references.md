# Which comparison is the lattice HVP in tension with?

[Review](README.md) · [Leading HVP](hvp-combination.md) · [Higher orders](hvp-nlo.md) · [Smeared spectra](smeared-ratio.md) · [Electromagnetic corrections](qed-cost.md)

The distinction between an integrated window, a contribution to running at a specified virtuality and a cross section at a timelike energy explains several apparently conflicting statements. Comparing to the muon magnetic moment experiment itself adds yet another layer of Standard Model contributions. All contributions to the anomaly on this page are in units of $10^{-10}$.

## Changing the two-pion experimental input

[CMD-3, the full measurement](https://arxiv.org/pdf/2302.08834) and [its implications, Fig. 3](https://arxiv.org/pdf/2309.12910#page=5) use an energy scan at VEPP-2000. The reported systematic uncertainty near the $\rho$ is 0.7%. The authors substituted their two-pion contribution over the measured interval, retaining other input outside it. Their resulting comparison with the then-current muon experiment was within 0.9 standard deviations assuming no error correlations in that replacement. The paper also reports a discrepancy with earlier spectra including CMD-2. Compatibility of the resulting total with the muon experiment does not adjudicate between the cross sections.

The November 2026 BABAR [short paper, Table I](https://arxiv.org/pdf/2611.04596#page=5) and [detailed analysis, §§XV–XVII](https://arxiv.org/pdf/2611.04621#page=49) concern the same measurement. The new initial-state radiation analysis separates pions and muons statistically using different angular distributions. The 2009 analysis relied on particle identification. The pion-to-muon ratio suppresses several common uncertainties. Where muon pairs dominate the sample at the ends of the interval, the 2009 measurement carries more weight.

| Interval in GeV | BABAR 2026 | BABAR 2009 | BABAR combination | CMD-3 in same range |
|---|---:|---:|---:|---:|
| 0.3–1.4 | 525.9(3.5)(3.8) | 513.3(2.2)(3.1) | 517.8(2.4)(3.3) | Outside the full CMD-3 interval |
| 0.32698–1.199168 | 520.7(3.3)(3.5) | — | 513.0(2.3)(3.3) | 520.3(0.52)(4.1) |

The [restricted-interval values and Fig. 69](https://arxiv.org/pdf/2611.04621#page=51) retain statistical and systematic errors separately. The default combination accounts for correlations and scales uncertainties in locally inconsistent bins. In the **third** interval 0.6–0.8832 GeV, chosen for common coverage, the new value lies between BABAR 2009 and CMD-3, differing by 1.4 and 0.9 standard deviations respectively. [The short account](https://arxiv.org/pdf/2611.04596#page=4) still finds differences of 4.2 and 3.0 standard deviations with KLOE and BESIII in that interval. The energy limits and whether the new result is combined are material parts of these comparisons.

[Dong et al., December 2026, §II](https://arxiv.org/pdf/2612.03725#page=2) reconstruct a Born spectrum and timelike vacuum polarization by iteration. Their two-pion reference below 1.2 GeV uses the CMD-3 scan and the 2009 BABAR result with its detailed 2012 spectrum. Other measurements shown in the comparison plot do not all enter this reference. The uncertainty omits an extra allowance for inter-experiment spread. Inclusion of BABAR 2026 together with its correlations was deferred. Thus even a spectrum published after the new measurement can use older inputs. These tables are inputs to dispersion integrals. The lattice comparisons with KNT19 and the [WP25 averages](hvp-combination.md) have their own dated inputs.

## The same vector current at different virtualities

[Conigli et al.](https://arxiv.org/pdf/2511.01623) use $2+1$ improved Wilson flavours on CLS ensembles at five spacings from 0.039 to 0.085 fm, a decomposition in windows, low-mode averaging and spectral information at long times. The [comparison of spacelike electromagnetic running, Fig. 10](https://arxiv.org/pdf/2511.01623#page=29), examines DHMZ, alphaQED19 and KNT18 determinations. The reported difference reaches seven standard deviations around $Q^2=1$ and about 4.5 at $9\,\mathrm{GeV}^2$. These significances pertain to the stated comparisons. They cannot be assigned to the muon anomaly or to a later cross-section combination.

[Their Appendix C](https://arxiv.org/pdf/2511.01623#page=50) changes the KNT18 spectrum by 6% in one region at a time. A change below 0.63 GeV or between 0.97 and 1.05 GeV barely moves the discrepancy. A change from 0.63 to 0.92 GeV removes most of it. The authors flag the remaining low-virtuality sensitivity to the isosymmetric pion mass. The tested shifts show which broad region has leverage under those assumptions. [Davier et al.](https://arxiv.org/pdf/2308.04221) found a related pattern with three constraints. Neither test proves a unique spectral correction.

## An independent decay channel with a shared conversion problem

[Allen et al., version 2, Table 4](https://arxiv.org/pdf/2605.12205v2#page=18) compare hadronic $\tau$ data, isospin corrections and a high-energy completion with **light connected** isosymmetric lattice results. They regard the small difference in scheme as acceptable at the quoted errors.

| Source | Short | Intermediate | Long | Light connected total |
|---|---:|---:|---:|---:|
| Inclusive $\tau$ based | 47.74(37) | 205.55(1.50) | 404.7(3.1) | 657.9(4.5) |
| WP25 comparison | 48.123(83) | 206.97(41) | 406.0(4.9) | 659.5(4.7) or 661.1(5.0) |
| $\tau$ for two pions, with other exclusive channels from KNT19 | 47.51(42) | 204.3(1.5) | 404.3(3.1) | 656.2(4.5) |
| $\tau$ for two and four pions, with other exclusive channels from KNT19 | 48.00(46) | 206.1(1.5) | 405.0(3.1) | 659.1(4.5) |

[Tables 5 and 6](https://arxiv.org/pdf/2605.12205v2#page=21) retain KNT19 tails above the decay range and a perturbative contribution with an allowance for duality violations. The variants share the same two-pion contribution in the decay region. Their differences should not be interpreted as the errors of independent estimates. A discrepancy in the $2\pi^-\pi^+\pi^0$ channel survives the channel-by-channel comparison even though it is obscured by uncertainties on the totals.

Yet at $Q^2=1\,\mathrm{GeV}^2$, [Table 3](https://arxiv.org/pdf/2605.12205v2#page=16) gives $6366(42)$ versus $6534(38)$ in units of $10^{-5}$ for a **subtracted polarization**, a pull of 3.0. The authors multiply the Mainz isovector value by two to match the charged-current normalization. The pulls against Mainz range from about two to three over the quoted virtualities. [They report better agreement](https://arxiv.org/pdf/2605.12205v2#page=23) with the smaller set of available BMW points. This concerns a different channel and weight from the five-flavour electromagnetic running above.

The decay conversion includes a form-factor model for isospin breaking. [Bruno et al., §§2–7](https://arxiv.org/pdf/2607.00564) separate radiative effects into infrared-safe classes, give initial-state expressions, outline a Euclidean final-state treatment and identify a continuation problem for nonfactorizable terms. This is a formal route toward an inclusive first-principles correction. It does not replace the model in the preceding numerical tables.

These comparisons use some of the same lattice information for several different observables. An independent external data channel, a new kernel and an independent gauge ensemble are distinct kinds of evidence.
