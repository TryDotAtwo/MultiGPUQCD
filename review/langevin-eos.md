# A hot equation of state from complex Langevin

[Review](README.md) · [Validity comparisons](complex-langevin.md) · [Pressure derivatives](langevin-response.md) · [Entropy contours](entropy-contours.md)

[Mandl, Sexty and Unterhuber, physical-point study](https://arxiv.org/pdf/2604.19649v2#page=2), the [follow-up on the trace anomaly](https://arxiv.org/pdf/2610.32385#page=2), the [energy and heat-capacity study](https://arxiv.org/pdf/2610.38466#page=2) and the [Lattice 2026 report](https://arxiv.org/pdf/2611.25943#page=3) share a line of work. Treating these as four independent replications would overstate the evidence.

## The physical and numerical path

The gauge action is tree-level improved Symanzik with $2+1+1$ staggered quark flavors at physical masses and four stout steps with $\rho=0.125$ on complexified fields. The study uses $N_s/N_t=2$ and $N_t=8,10,12,16$. The linear continuum fit in $1/N_t^2$ uses the last three. The [larger-volume comparisons](https://arxiv.org/pdf/2611.25943#page=4) at $N_t=8,10$ extend to aspect ratio four without a statistically significant shift in the checked quantities. There is no independent infinite-volume extrapolation for every point.

In the high-temperature regime the authors set $\mu_u=\mu_d=\mu_\ell=\mu_B/3$, $\mu_s=\mu_c=0$. The path derivative is exactly

$$\frac{d p}{d\mu_B}\bigg|_{T,\,{\rm path}}=\frac{n_u+n_d}{3}.$$

The physical baryon density at fixed other **charge** chemical potentials is $(n_u+n_d+n_s+n_c)/3$. The difference is $(n_s+n_c)/3$, which [Eqs. 6–9 and the accompanying text](https://arxiv.org/pdf/2604.19649v2#page=3) report compatible with zero numerically here. Setting a flavor potential to zero is not an identity enforcing an exactly vanishing density in an interacting theory. The difference in the pressure integral along this path can be bounded by integrating $(|n_s|+|n_c|)/3$. This would require the corresponding density information. Comparisons to matter under exact constraints must also account for the different path in parameter space.

## Costs behind a measurement

The partially improved update evaluates a drift at the original and a trial field. The stochastic inverse trace is identified as the main computational expense. The papers report 16 gauge-cooling steps per update. The [later report](https://arxiv.org/pdf/2611.25943#page=4) describes measurements spaced by 0.1 Langevin time, a minimum discarded interval of seven, usually two independent runs, about a thousand samples and a blocked jackknife. These are study-specific choices. Equilibration of baryon density need not bound the equilibration of every observable.

Two upper bounds differ. [The physical-point paper, p. 2](https://arxiv.org/pdf/2604.19649v2#page=2) specifies $\epsilon\le10^{-4}$ and mentions a zero-density HMC comparison. [The conference report, p. 3](https://arxiv.org/pdf/2611.25943#page=3) states $\Delta\tau\le0.001$. Both inequalities can hold for the very same steps. An upper bound identifies neither an actual mean step nor a tenfold change of implementation. Covering 0.1 time units under the tighter bound requires at least 1000 updates. The looser one implies only 100. These imply at least 16000 or 1600 cooling steps respectively for that interval if cooling is applied after each update. Adaptive decreases increase the count. These are conditional work lower bounds. A measurement interval does not specify how often full gauge fields are written. The [data](https://doi.org/10.5281/zenodo.19676680) and [analysis code](https://doi.org/10.5281/zenodo.19676547) are referenced by the authors. Their contents and the actual step histories were not verified here.

For a wall-time comparison record covered Langevin time, drift and cooling counts, solve iterations, discarded intervals and blocked error of the actual observable. For a continuous-time occupation average from irregular update endpoints, the quadrature uses elapsed increments. An unweighted update average generally changes the sampling measure.

## A cut has statistical meaning

[The physical-point study, Eq. 7](https://arxiv.org/pdf/2604.19649v2#page=2) describes restricting to fields with unitarity norm below 0.1. Spectral evidence in hot ensembles motivates the regime. The authors identify both solver cost and possible drift poles as barriers at lower temperatures. The [follow-up](https://arxiv.org/pdf/2610.32385#page=5) warns against identifying these singularities with topological zero modes of a massless unitary operator.

For a stationary positive sampling law on the extended state, suppose one retains individual samples satisfying an event $A$ with probability $q>0$. For a recorded quantity $Y$ with finite variance,

$$\mathbb E[Y\mid A]-\mathbb E Y=\frac{\operatorname{Cov}(Y,\mathbf1_A)}q,\qquad
|\mathbb E[Y\mid A]-\mathbb E Y|\le\sqrt{\operatorname{Var}(Y)\frac{1-q}{q}}.$$

This compares two estimates on the same process. It says nothing by itself about equality to the QCD target. If a run stops at first exit, the inclusion event depends on its path. The same algebra applies at a fixed time with a survival event, and the time dependence matters when pooling. A cut alone supplies neither $q$ nor the omitted covariance. Retain the definition of the norm since different cooling papers use different functions and normalizations.

## From density to pressure

The [analysis variants](https://arxiv.org/pdf/2611.25943#page=5) cross four thermalization cuts (7–10), cubic spline versus odd ninth-degree interpolation, all versus alternating subsets of chemical potentials, and four jackknife block counts (10, 12, 14, 16). The median of 96 analyses is reported with the largest statistical uncertainty plus half the central 68% spread. Reusing data this way measures sensitivity to named analysis choices. It is not 96 independent simulations, a posterior distribution over validity, or an uncertainty guarantee for an untested source of bias.

[The density plot and the saturation discussion](https://arxiv.org/pdf/2604.19649v2#page=3) are more informative than the largest chemical potential on the axis. The continuum fit deteriorates at high density. At the indicated onset, the light density is about 2% of saturation on $N_t=10$ and about 0.3% on $N_t=16$. These observations for this set of spacings do not establish a universal safe fraction. At smaller chemical potential the authors compare with a resummed Taylor study in their common domain. The perturbative comparison uses three flavors and has its own range.

The [pressure integral and parametrization, Eqs. 10–13](https://arxiv.org/pdf/2604.19649v2#page=4) add an external zero-density pressure with uncertainty. The stated fit range is $260\le T\le600$ MeV and $0\le\mu_B/T\le10$. [Derivative observables](langevin-response.md) need the correlated dependence in both coordinates. A bound on pressure values alone cannot be copied to their derivatives.
