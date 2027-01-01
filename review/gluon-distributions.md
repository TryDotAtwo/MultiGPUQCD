# Gluon distributions and the price of a normalization

[Nonlocal quark operators](nonlocal-partons.md) · [Loop estimators](trace-estimation.md) · [Gauge flow](flow-observables.md) · [Ensemble statistics](statistics-and-master-fields.md)

A nonlocal gluonic insertion can be contracted separately from the nucleon two-point function on a given gauge field. This changes what adding a sink time costs. The final gluon distribution can still require **quark** measurements through singlet mixing and an independent determination of the momentum fraction for normalization. Three analyses expose the difference.

## What is behind a million measurements?

[Alexandrou et al., Tables I–II and Figs. 1–4](https://arxiv.org/pdf/2310.01389#page=6) use a $2+1+1$ twisted-mass clover ensemble, $32^3\times64$, $a=0.0938(2)(3)$ fm and $m_\pi=260$ MeV. For **each** of five proton momenta from 0 to 1.67 GeV they report 1,134 configurations, 200 source positions and six joint orientations of the momentum and Wilson line, giving 1,360,800 measurements. The data share gauge fields, positions and a zero-momentum reference. This count is neither an inversion count nor an independent sample size.

The authors report multigrid for the propagators. For the gluonic insertion they study 25 combinations of smoothing of the field-strength tensor and of the Wilson line, including zero smoothing. The distinct roles of the two fields matter when comparing with a calculation using gradient flow for both.

* **Source statistics.** Figure 1 tests the relative error of energies extracted from two-point functions at 0.83 and 1.67 GeV as the number of sources increases. It follows approximately inverse square-root scaling in the range tested. The evidence concerns those energies. The covariance across momenta, orientations and separations of a normalized distribution is a different quantity.
* **Time separations.** The authors can vary the sink time for the disconnected insertion without a new sequential inversion. At the chosen smoothing, $t_s=8a$ shows signs of excited states relative to $10a$ and $11a$ for the three lowest momenta. Higher momenta have larger errors. Agreement within those larger errors gives a weaker constraint.
* **Singlet component.** The [quark calculation](https://arxiv.org/pdf/2310.01389#page=7) extends an earlier momentum set, uses 200 low modes of the squared twisted-mass operator, 512 Hadamard vectors for hierarchical probing, a one-end estimator and full spin-colour dilution. The authors find the shift from accounting for mixing smaller than their statistical uncertainty. These solves belong to the quark contribution. Counting them for every gluonic source position would misstate the job.
* **Normalization.** The [reconstruction](https://arxiv.org/pdf/2310.01389#page=11) uses $\langle x\rangle_g=0.427(92)$ in the $\overline{\rm MS}$ scheme at 2 GeV from a [separate spin and momentum calculation](https://arxiv.org/pdf/2003.08486) at $m_\pi=139$ MeV and $a\simeq0.08$ fm. The paper explicitly states that this normalization was unavailable on the 260 MeV ensemble. The same-ensemble singlet calculation does not make every input a same-ensemble quantity.

## Which comparisons control the same effects?

[HadStruc, Khan et al.](https://arxiv.org/pdf/2107.08960) use distillation, gradient flow and a summed generalized eigenvalue analysis on a $32^3\times64$, $m_\pi=358$ MeV, $a=0.094$ fm ensemble. They neglect quark mixing. The [later comparison, conclusions](https://arxiv.org/pdf/2310.01389#page=15) explicitly switches off the mixing correction when comparing with those lattice data, then restores it for comparison with JAM. The two agreement statements concern different treatments of the operator.

[Fan, Good and Lin, Table I, Figs. 5–6](https://arxiv.org/pdf/2210.09985#page=2) use clover valence quarks on four $2+1+1$ MILC HISQ ensembles. They examine the physical-mass and continuum extrapolation of reduced pseudo-Ioffe-time data. They estimate the quark correction with CT18 quark distributions and drop the effect at their precision. This is a distinct test from measuring the singlet on the same fields.

| Ensemble | $a$ in fm, Table I | Geometry | Configurations | Two-point measurements | Maximum boost, GeV |
|---|---:|---|---:|---:|---:|
| a09m310 | 0.0888(8) | $32^3\times96$ | 1,009 | 387,456 | 3.05 |
| a12m220 | 0.1184(10) | $32^3\times64$ | 957 | 1,466,944 | 2.29 |
| a12m310 | 0.1207(11) | $24^3\times64$ | 1,013 | 324,160 | 2.14 |
| a15m310 | 0.1510(20) | $16^3\times48$ | 900 | 259,200 | 2.56 |

**Source discrepancy.** The [preprint abstract and setup](https://arxiv.org/pdf/2210.09985#page=1) and the [conference account, §2](https://arxiv.org/pdf/2307.06916#page=2) print approximately 0.9 fm for the finest spacing. The ensemble-specific Table I gives 0.0888(8) fm for a09m310. The table above follows that value. The conference account cites the paper for the calculation and adds no independent ensemble to this comparison.

All three studies address aspects of the gluon distribution. One tests the singlet term on the same ensemble, another has a distinct basis and smoothing scheme, and another varies lattice spacing and pion mass with phenomenological input for the mixing check. The counts describe different correlators. None of these counts alone settles time to a common physical uncertainty, let alone the strong scaling of a single solve.