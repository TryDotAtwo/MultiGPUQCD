# What was varied in a gauge-fixed renormalization test?

[Review](README.md) · [Gauge algorithms and stopping quantities](gauge-fixing.md) · [Open Wilson lines](nonlocal-partons.md) · [Local currents](axial-charge.md)

In off-shell momentum subtraction the external quarks carry colour. Changing how a representative of the gauge orbit is selected, stopping short of a stationary point on that orbit and solving the Dirac equation inaccurately on a fixed representative are three different interventions. Published small effects for one of them coexist with sizeable effects for another.

## Copy selection with an explicitly multi-GPU stage

[Park et al., Lattice 2015, slides 18–24](https://indico2.riken.jp/event/1805/contributions/3971/attachments/2543/2862/sungwoo_park_lattice2015.pdf#page=18) report a Landau-gauge test on ten MILC asqtad $20^3\times64$ configurations at about 0.12 fm, $am_l/am_s=0.01/0.05$, with HYP smearing and tadpole improvement. Their RI-MOM study uses exceptional momentum transfer and lists five valence masses. The preliminary RI-SMOM analysis in the same talk has a separate, single-mass limitation.

For each initial configuration they make 100 random gauge transformations, apply Fourier-accelerated steepest descent on multiple GPUs and select the result with the **largest absolute change** of the functional relative to the initial fixed copy. They compare the field renormalization for this pair. This selection finds an extreme among the sampled functional differences. It need not maximize the difference in the quark observable or find the absolute extremum on the orbit.

They quote $Z_q^{\overline{\rm MS}}(3\,{\rm GeV})=1.0429$, statistical error 0.0058, systematic error 0.0243 and a copy effect of 0.00024(12). The copy effect is about 0.02% of the central value. The random transformations add search effort on each orbit, leaving ten independent input fields at most. The report identifies the parallel fixing algorithm but gives no allocation per copy, distributed inversion time or strong-scaling curve for this analysis. [Gao et al.](https://arxiv.org/pdf/2408.05910#page=3) instead compare the first and smallest-functional choices among eight Coulomb fixes. Their statistically unresolved differences concern spatial propagators and quasi-distribution matrix elements on a different ensemble.

## Convergence with the copy issue left open

[HPQCD, Figs. 1–2 and surrounding text](https://arxiv.org/pdf/1805.06225#page=7) use momentum sources on $2+1+1$ HISQ ensembles, with 20 separated gauge fields per set. Tightening the inversion tolerance gives no significant change in their test. Tightening the Landau gradient criterion from $10^{-7}$ to $10^{-10}$ on coarse set 4 moves the mean $Z_m^{\rm SMOM}$ by about 0.0004 at 2 GeV.

| Scale | Additional absolute uncertainty assigned on sets 1–11 |
|---|---|
| 2 GeV | 0.0004 |
| 3 GeV | 0.0001 |
| 4 GeV | 0.00002 |

They take these contributions as uncorrelated and assign none for this source to set 12 fixed at $10^{-14}$. The entries are their allowance for residual fixing effects, typically comparable to their statistical errors. They explicitly leave Gribov copies outside the test. The powers of ten refer to their gradient convention. Other studies monitor the increment of a normalized functional or a squared divergence.

## A changed interpretation of the long-distance data

[Zhang et al., 2021, conclusion 3](https://arxiv.org/pdf/2012.05448#page=9) interpreted an apparent residual linear divergence in terms of gluon exchange between a Wilson line and an external state, with action dependence for a Landau-gauge quark. [The later study, Fig. 9](https://arxiv.org/pdf/2405.14097#page=9), explicitly revisits that interpretation. With the functional increment target $\delta F=10^{-7}$ the renormalized quasi-PDF data at different lattice spacings disagree, increasingly so on finer lattices. At $10^{-12}$ they agree within errors including at long separations. A numerical residual could mimic the earlier signal.

The [empirical analysis](https://arxiv.org/pdf/2405.14097#page=13) gives a dependence roughly like $\exp(-c\sqrt{\delta F})$ with $c$ growing approximately quadratically in $z/a$. Fixing the physical line length while reducing $a$ increases its length in links. The changed interpretation concerns the ultraviolet divergence in the studied data. Long-distance differences between prescriptions can remain through infrared contributions. The fit does not calibrate HPQCD's gradient tolerance.

[The subsequent covariant-gauge study, Figs. 12–13 and Table IV](https://arxiv.org/pdf/2509.09367#page=11) extrapolates in fixing precision and studies ratios for scalar and tensor renormalization against three-loop predictions. The fitted intercepts after removing $a^2\mu^2$ dependence are consistent with unity within about two standard deviations for the tested $\xi\leq1$. For example the scalar entry at $\xi=0.191$ is 1.0044(24). The authors' roughly 0.3% precision statement cannot serve as a uniform bound on the offset of every central value. They describe the residual dependence as empirical and the gauge problem as ill-posed. They credit Chroma, QUDA and GWU through HIP. Those credits establish a software connection without isolating the cost of attaining a given accuracy.
