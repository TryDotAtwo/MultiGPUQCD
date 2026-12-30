# A Euclidean correlator, a thermal crossing and a real-time rate

[Review](README.md) · [Topology at high temperature](thermal-topology.md) · [Direct and blocked charge paths](charge-blocks.md) · [Spectral information](spectral-span.md)

Counting a change of winding in a Monte Carlo chain gives algorithmic mobility. The equilibrium susceptibility is $\langle Q^2\rangle/V_4$ at zero mean. The strong sphaleron rate concerns growth of the variance of a **real-time** change in Chern–Simons number per unit spatial volume and time, with the theory and scale limits specified. A more effective sampler of $Q$ helps neither identify a mapping from Monte Carlo time to physical time nor set the frequency resolution of a Euclidean measurement.

For the conventions of [Bonanno et al., Eqs. (4)–(9)](https://arxiv.org/pdf/2308.01287#page=2), at zero momentum and away from contact,

$$
G_E(\tau)=-\int_0^\infty\frac{d\omega}{\pi}\rho(\omega)
\frac{\cosh[\omega(\tau-1/(2T))]}{\sinh[\omega/(2T)]},\qquad
\Gamma=2T\lim_{\omega\to0}\frac{\rho(\omega)}{\omega}.
$$

The sign is part of the Euclidean pseudoscalar convention. With dimensionless lattice density, the paper's $G_E/T^5$ includes $N_t^5/N_s^3$ multiplying a product of spatially summed slice charges with the appropriate translation average. Do not subtract the contact term as if it were an arbitrary data offset, or use the susceptibility as another estimate of $\Gamma$.

For dynamical quarks the [axial Ward identity and time window](axial-window.md) qualify the interpretation of the strict limit. In a closed equilibrium system with even one exactly massless dynamical flavor and bounded axial variance per volume, long-time diffusion of the integrated density vanishes under the stated assumptions. Shorter-time transitions can remain appreciable. The physical-mass measurements below do not take that chiral limit. [Effective classical trajectories](classical-rate.md) require their own matching of time and dynamics.

## Why some apparently precise estimates disagree

* [Kotov's lattice gluodynamics report](https://pos.sissa.it/336/147/pdf) describes a gradient-flow and Backus–Gilbert route. [Bonanno et al., discussion of Eq. (30)](https://arxiv.org/pdf/2305.17120#page=11) quote the earlier result $\Gamma/T^4=0.12(3)$ at about $1.24T_c$. They find compatible extrapolated correlators, with differences at the stage of extracting a rate.
* [Altenkort et al., Table II and conclusions](https://arxiv.org/pdf/2012.08279#page=8) at $1.5T_c$ in pure gauge theory used five lattices, gradient flow, continuum and zero-flow limits and perturbatively inspired spectral fits. They required extra low-frequency structure. The reported lower estimates 0.024 or 0.030 for $\Gamma/T^4$ depend on the spectral families and order of the perturbative input. Peaks allowed larger rates.
* [The reanalysis using spatial blocks, Fig. 5 and Sec. IV](https://arxiv.org/pdf/2112.02282#page=9) used the **same** 10,000 configurations per geometry, $64^3\times16$ through $144^3\times36$. A discrepancy after extrapolation around $\tau T=0.27$–0.35 was traced mainly to two original points on $80^3\times20$. With the new uncertainties, all previously used spectral fits gave $\chi^2$ per degree of freedom above 10. This directly weakens an interpretation of the earlier model minima as robust lower bounds. The quoted three- to sevenfold improvement in signal-to-noise refers to the bulk energy-momentum tensor example. It is not a measured speedup on the sphaleron rate.

* [The modified Backus–Gilbert study](https://arxiv.org/pdf/2305.17120#page=3) at $1.24T_c$ in pure SU(3) holds $LT=3$. It uses $N_t=12,14,16,20$ with respectively 80,000, 10,000, 16,000 and 5,000 measurements, one per 20 cycles of one heat bath and four over-relaxation sweeps. Inverting the correlator after the continuum and smoothing extrapolations yields 0.079(25). Inverting first and extrapolating the rate gives **0.060(15)**, using a plateau at $n_{\rm cool}/N_t^2$ about 0.015–0.045. The central value and error include plateau variation. The authors caution against fitting through larger smoothing radii with distorted correlators.
* [Barroso Mancha and Moore, Secs. 3–4 and Table 2](https://arxiv.org/pdf/2210.05507#page=13) instead count crossings of a separatrix. Four-dimensional Wilson flow precedes an integral of the topological density on half the thermal circle. Three-dimensional flows bring the two boundary slices to vacuum, adding oriented contributions that make the combined $Q_S$ integer in the ideal limit. The Euclidean estimator involves $\langle Q_S^2\rangle/V_3$, a factor $2T$ and a correction for the effect of the four-dimensional flow. The paper describes openQCD generation and 4D Runge–Kutta evolution with measurements every 60 updates, followed by separate 3D Euler evolution with blocking. Table 2 gives **0.061(2)** at $1.3T_c$ from 5,520 configurations and 0.029(2) at $2T_c$. These are $N_t=10$ results with statistical errors. Their [limitations](https://arxiv.org/pdf/2210.05507#page=26) include unexpected volume dependence and a dynamical prefactor they cannot compute. Repeated barrier crossings can be correlated. Numerical proximity to 0.060 is a comparison at nearby temperatures with different assumptions.

## Physical quark masses

[The full QCD calculation, Tables I–II](https://arxiv.org/pdf/2308.01287#page=3) uses tree-level Symanzik gauge action, rooted stout staggered fermions with $m_s/m_l=28.15$ and $m_\pi\simeq135$ MeV. RHMC typically includes a multicanonical potential with subsequent reweighting. The two coarsest points at 230 MeV are flagged as exceptions. A change in probability of sampling a topological sector must also be reflected in the correlator and its covariance.

| $T$ (MeV) | Temporal extents | Reported $\Gamma/T^4$ |
|---:|---|---:|
| 230 | 8, 10, 12, 14, 16 | 0.310(80) |
| 300 | 8, 10, 12, 14 | 0.165(40) |
| 365 | 8, 10, 12, 14 | 0.115(30) |
| 430 | 10, 12, 14, 16 | 0.065(20) |
| 570 | 8, 10, 12 | 0.045(12) |

The rows use different lattice sets. For example at 430 MeV the reported spatial sides are 32, 36, 48 and 48. Assuming $N_s=4N_t$ everywhere gives wrong site and memory counts. The paper reports larger central values than the quenched calculations. Matching physical temperature and matching $T/T_c$ are different comparisons. Its weak-coupling-inspired fit and an alternative power fit both describe these data, so the mechanism cannot be selected on that fit alone.

## Three different resolutions

1. At fixed temperature the physical gauge smoothing radius scales as $a\sqrt{n_{\rm cool}}$. The paper keeps $n_{\rm cool}/N_t^2$ approximately fixed when extrapolating in $1/N_t^2$. The [supplement](https://arxiv.org/pdf/2308.01287#page=9) compares the three finest spacings to all available spacings, and interpolation in cooling steps to integer rounding. At small radii the rates are approximately flat within their errors. That observation does not make the smoothed short-distance correlation function physical at all separations.
2. [Hansen, Lupo and Tantalo](https://arxiv.org/abs/1903.06476) define a target spectral average before reconstructing it. The coefficients balance approximation of that kernel with the covariance of the estimated Euclidean correlator. [The QCD application, Eqs. (22)–(24)](https://arxiv.org/pdf/2308.01287#page=8) uses positive time points and a target width $\sigma/T=1.75$. Width variation, including an even-power extrapolation at 230 MeV, tests a source of uncertainty independent of cooling. The effective reconstructed kernel can differ from the target. [The midpoint test](thermal-kernel.md) gives checks on the target itself.
3. Finite spatial volume constrains both the sampled topology and the spectral measure. A smooth function at nonzero width can be studied at several volumes before a pointwise transport limit. A continuum fit at approximately fixed physical volume does not also take the thermodynamic limit.

## What could be repeated with public inputs?

[The quenched analysis](https://arxiv.org/pdf/2305.17120#page=5) describes about a thousand bootstrap samples. [The earlier gradient-flow study](https://arxiv.org/pdf/2012.08279#page=4) describes 10,000 bootstrap samples. The [full-QCD supplement](https://arxiv.org/pdf/2308.01287#page=8) uses the correlator covariance and displays example data, with a [subsequent conference account](https://arxiv.org/abs/2405.05857). I did not identify a public matched set of per-configuration time profiles, resamples or full covariance and inversion code for redoing these estimates with the published statistics.

There are public gauge-field records at 230 MeV for [$48^3\times12$](https://zenodo.org/records/7089068) and [$56^3\times14$](https://zenodo.org/records/7807009). The first lists a 38.8 GB batch and describes OpenStaPLE generation. Matching temperature and geometry do not establish the identities of measured fields, weights or cooling histories. These are inputs to a possible remeasurement, with very different cost from reusing a covariance and correlator. Neither extracting points from a plot nor treating all lags as independent reconstructs the original error analysis.
