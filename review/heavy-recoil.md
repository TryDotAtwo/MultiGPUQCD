# Heavy-meson form factors and what survives a change of action

[Review](README.md) · [Heavy-quark residuals](distance-metric.md) · [Initial-value evolution](heavy-evolution.md) · [Heavy-meson matrix elements in Hadrons](hadrons-flow.md)

A precision comparison of semileptonic decays needs the external state, current, kinematic coverage, normalization, and correlations through the continuum and heavy-mass fits. Three illustrative lattice determinations of $B\to D^*\ell\nu$ are compatible at the level of **integrated ratios** even though they solve different systems. The comparison with $B\to\pi$ and $B_s\to K$ is less uniform. These papers establish significant production workloads, but they do not give matched multi-GPU times at a common physics error.

## Three ways of reaching nonzero recoil

The recoil $w$ is the scalar product of the initial and final meson four-velocities. The representative continuum points below are outputs of fits. They need not be simulation momenta on every ensemble.

| Determination | Fields and accessible masses | Recoil, normalization and quoted $R(D^*)$ |
|---|---|---|
| [Fermilab Lattice/MILC, §§2–5](https://arxiv.org/pdf/2105.14019#page=4) | Fifteen $2+1$ asqtad ensembles, $a=0.045$–0.15 fm. Heavy Wilson-clover quarks in the Fermilab interpretation. | [Representative points](https://arxiv.org/pdf/2105.14019#page=25) 1.03, 1.10, 1.17. Flavor-diagonal temporal-vector normalization from the lattice with residual one-loop matching. A parameterization extends to the full kinematic range. $0.265(13)$. |
| [JLQCD, Tables I–II](https://arxiv.org/pdf/2306.05657#page=6) | $2+1$ Möbius domain-wall fermions, the same discretization for all flavors. $a^{-1}\simeq2.5,3.6,4.5$ GeV, pions down to roughly 230 MeV. Simulated heavy masses from charm through $1.25^5m_c$ on the finest grid, with $am_Q$ bounded at about 0.7. | [Representative points](https://arxiv.org/pdf/2306.05657#page=28) 1.025, 1.060, 1.100. [Ratios exploiting chiral symmetry](https://arxiv.org/pdf/2306.05657#page=17) cancel current normalization factors. $0.252(22)$. |
| [Harrison and Davies, HPQCD, §§II–III](https://arxiv.org/pdf/2304.03137) | $2+1+1$ HISQ sea and HISQ valence, about 0.044–0.09 fm, pions down to physical mass. Heavy-HISQ masses about $1.5m_c$–$4.1m_c$, the latter about $0.9m_b$. | Full $q^2$ range with a heavy-mass fit. [Nonperturbative current normalization](https://arxiv.org/pdf/2304.03137#page=7). $0.273(15)$ for the semitauonic to semimuonic ratio. |

For reuse of the numerical results, the [Fermilab/MILC erratum](https://doi.org/10.1140/epjc/s10052-022-11153-8) corrects four entries in Table 14 of the combined fits with experiment. It is a correction to one data lineage. For the JLQCD statistics, [the measurement description](https://arxiv.org/pdf/2306.05657#page=9) averages two source times at lighter masses and uses one otherwise. Momentum directions related by parity and cubic rotations are averaged. The authors then bin **configurations** and bootstrap, so source translations and momentum equivalents are not new independent fields.

There are other dependencies within the averages. For example, [HPQCD, §II C and Table VII](https://arxiv.org/pdf/2304.03137#page=7) use set 2's $Z_A,Z_V$ on set 5, with a further 1% uncertainty motivated by changes between other spacings. This is an analysis input particular to those currents and ensembles.

[Vaquero, Lattice 2025 proceedings, Fig. 4](https://arxiv.org/pdf/2604.06880#page=4) distinguishes three questions.

* Across these determinations the differences are reported below one standard deviation for $R(D^*)$ and well below two for the decay amplitude. The author reports good simultaneous quadratic BGL fits to the four lattice form factors. A fit to the three form factors in the Belle and BaBar comparison has a much lower $p$-value of order $10^{-2}$. The data selections differ.
* The older Fermilab/MILC **joint** lattice and experimental fit has $\chi^2/{\rm dof}=126/84$. This includes differences between experimental inputs and between theory and data.
* The HPQCD paper reports only about a one-standard-deviation difference with the Belle **shape**, but a $3.6\sigma$ tension with the then-current inclusive determination of $|V_{cb}|$ for its differential-data extraction. With the experimental total rate the comparison changes. These statements are not evidence that three lattice actions give mutually incompatible amplitudes. Conventions for the light lepton in a ratio also matter for precision comparisons.

## A stronger disagreement for pseudoscalar final states

[FLAG 2024, §8.3, Tables 38 and 40](https://arxiv.org/pdf/2411.04268#page=141) fits correlated $2+1$-flavor results. For $B\to\pi$ it combines [FNAL/MILC 15](https://arxiv.org/pdf/1503.07839), RBC/UKQCD 15 and [JLQCD 22](https://arxiv.org/pdf/2203.04938). It finds $\chi^2/{\rm dof}=43.6/12$, with tension especially in the strongly constrained slopes of $f_0$. The parameter uncertainties are scaled by 1.9. For [$B_s\to K$](https://arxiv.org/pdf/2411.04268#page=145) the preferred combined fit gives $\chi^2/{\rm dof}=3.82$, with parameter uncertainties scaled by 1.95. An enlarged covariance reflects dispersion. It does not identify its origin.

One hypothesis has a useful countercheck. The same vector matrix element can be represented by temporal and spatial combinations $f_\parallel,f_\perp$ or by $f_0,f_+$. Finite-order fits in these two bases can impose different assumptions about the poles in momentum transfer. The latter pair has definite angular-momentum and parity channels.

* [RBC/UKQCD 23, Figs. 12–13](https://arxiv.org/pdf/2303.11280#page=20) report agreement across groups for $f_+$ and two groups of results for $f_0$ toward lower $q^2$. They attribute much of their shift to fitting $f_0,f_+$ directly during the chiral and continuum extrapolation. Their update also includes a finer ensemble, excited states in correlation fits, changes of tuning and a new Bayesian treatment of the kinematic expansion. FLAG uses the supplied synthetic data for its own fit. It does not simply reuse the final full-range curve.
* [Vaquero, Fig. 6](https://arxiv.org/pdf/2604.06880#page=5) reports reanalysis of the 2015 $B\to\pi$ and [2019 $B_s\to K$](https://arxiv.org/pdf/1901.02561) Fermilab/MILC data. The difference between the two procedures there was well within one standard deviation. A basis sensitivity on the RBC/UKQCD data is compatible with little sensitivity on the other data. The proposed explanation does not account for the whole discrepancy.

## Which evidence is new

[Butti et al., §2](https://arxiv.org/pdf/2501.18969#page=2) and [Vaquero, §§4.1–4.3](https://arxiv.org/pdf/2604.06880#page=6) describe a newer Fermilab/MILC calculation with **seven** $2+1+1$ HISQ ensembles at four spacings from 0.15 to 0.06 fm, physical light quarks at each spacing, and Fermilab clover $b,c$ valence quarks. This differs from the earlier 15-ensemble study. Analysis across heavy-to-heavy and heavy-to-light decays aims to retain correlations. The proceedings label results preliminary and blinded.

The parallel all-HISQ study shares **three ensembles** with that program. [Jay's Lattice 2025 presentation](https://indico.global/event/14504/contributions/138029/attachments/64314/124261/wjay_lattice2025.pdf#page=22) and [Chauhan et al., §§2 and 7](https://arxiv.org/pdf/2603.23702#page=3) cover spacings down to 0.03 fm including a physical-light ensemble near 0.04 fm. The finest lattices reach the physical bottom mass directly. The latter report concerns **pseudoscalar** final states, with blinded three-point functions, preliminary heavy-to-heavy fits and ongoing $B\to\pi$ fits. Its direct bottom-mass coverage is not a new unblinded $D^*$ result. Common gauge fields offer a comparison with less sea variation, but also correlate statistical errors. The reports do not provide a matched comparison of solve costs for the two programs.
