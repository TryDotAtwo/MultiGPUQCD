# Effective real-time dynamics and the meaning of a measured slope

[Review](README.md) · [Euclidean rates](sphaleron-rate.md) · [Axial relaxation](axial-window.md) · [Glasma](glasma-dynamics.md) · [Multi-GPU evolution](templat-scaling.md)

Computing trajectories of gauge links in real time avoids analytic continuation for the dynamics actually simulated. Identifying them with the infrared sector of quantum QCD requires a matching argument. A shared leapfrog implementation is insufficient to identify the theories.

## A controlled weak-coupling route and its loss of control

[Moore and Tassler, Sec. III](https://arxiv.org/pdf/1011.1167#page=9) use a color conductivity and fluctuation source in the overdamped effective theory of soft fields. In rescaled Langevin time $\tau_L$ the force is minus the Hamiltonian derivative and the white noise has strength $2T$. Their numerical construction refreshes an electric field from a Gaussian distribution of variance $T$ and integrates Hamilton's equations for short duration $t_H$. In that auxiliary construction they explicitly do not impose Gauss's law on the refresh.

Writing only a canonical coordinate, the update is
$$
\Delta A=t_H E-\tfrac12 t_H^2\,\partial_A H+O(t_H^3).
$$
The force drift and variance correspond at this order to $\Delta\tau_L=t_H^2/2$, not $t_H$. For fixed Langevin duration $D$ the segment count to leading order is $2D/t_H^2$. If the cost per segment is $c_{\rm refresh}+n_{\rm sub}c_{\rm step}$ plus measurement costs, a change of segment length affects the time denominator as well as discretization bias. Their [small-$t_H$ extrapolation](https://arxiv.org/pdf/1011.1167#page=10) uses even powers with at least two short lengths. Conductivity matching is still needed for the physical clock. An ordinary Euclidean HMC evolution has neither this matching nor this time interpretation.

[Tables I–II](https://arxiv.org/pdf/1011.1167#page=13) illustrate two evidence levels.

* The SU(2) and SU(3) spacing study at $L\ge18/(N_c g^2T)$ includes a zero-refresh-length extrapolation. The two coarsest spacings are dropped from the continuum fit. At coarse spacing the integral linking vacua could disagree with integer topology. They recover an SU(2) coefficient $10.0\pm0.3$ in their Eq. (1.3), versus the earlier $10.8\pm0.7$.
* The $N_c=2,3,5,8$ comparison uses $aN_cg^2T=0.8$ and $t_H=a$. The inferred continuum and short-segment correction for the group scaling assumes similar cutoff effects to those for two and three colors. It is not an independent continuum study of all four theories.

[Table III and Sec. VI](https://arxiv.org/pdf/1011.1167#page=15) distinguish direct classical Hamiltonian evolution at finite cutoff. The weak-coupling approximation deteriorates on the coarser lattices. For an estimate at $N_f=6$ and $\alpha_s\sim0.1$ the authors expect systematic corrections of order 50% or more. Couplings around $1/3$ require further extrapolation beyond the region with controlled topology. The small statistical errors in the table do not limit this uncertainty.


## Newer thermal and nonequilibrium comparisons

[The 2026 SU(2) and SU(3) study](https://arxiv.org/pdf/2604.07256#page=3) evolves a thermal soft sector on a three-dimensional spatial lattice, including hard modes through noise and a perturbative conductivity, with leapfrog step $0.01a$. It reports about 640 saved thermal configurations per temperature, monitors the Gauss constraint, and sets $aT=(30/\pi^2)^{1/3}$ by matching to Stefan–Boltzmann energy density. This fixes a scale under an effective-theory assumption. It does not vary $aT$ towards zero at fixed physical temperature. The separate highly occupied nonthermal runs remove the damping and random source, using Hamiltonian dynamics.

* [Figs. 3–7](https://arxiv.org/pdf/2604.07256#page=6) report little volume dependence beyond $Lg^2T$ around eight for the tested rates. In the SU(2) example at $g=1$ changing the interval between cooling measurements from $5\delta t$ to $10\delta t$ changes the rate at about the percent level. At larger coupling the dependence is appreciable, motivating cooling every step there. The latter refinement can increase the number of measurement passes tenfold even at identical evolution throughput. Neither interval is universal.
* [The discussion](https://arxiv.org/pdf/2604.07256#page=12) reports higher nonthermal rates at similar energy density and agreement with weak-coupling parametric estimates only at high temperatures. The treatment of hard quarks through conductivity relies on scale separation. The authors flag the failure of this reasoning sufficiently close to the crossover. Their [axion momentum integral](https://arxiv.org/pdf/2604.07256#page=10) is cut at the maximal lattice momentum. A tail beyond that domain needs separate evidence.
* [The earlier nonequilibrium SU(2) study, Eq. (44)](https://arxiv.org/pdf/1601.07342#page=16) uses the initial rise over $Q_s\delta t<10$, checks cooling depth and finds $\Gamma_{\rm neq}/\sigma_{\rm spatial}^2\simeq(2.2\pm0.4)\times10^{-3}$ in its scaling regime. The later oscillations of squared increments [matter for interpreting the time window](glasma-dynamics.md). Matching mean energy density alone imposes neither the same occupation distribution nor the same law of increments.

## When adding volume stops adding effective statistics

[Moore and Tassler, footnote 7](https://arxiv.org/pdf/1011.1167#page=12) caution that larger volumes give little statistical gain for their global measurement. A simple limiting model clarifies the restriction. Suppose $X$ is the signed number of independent unit jumps in a time window of length $t$, with the two signs independent Poisson variables of equal mean $\Gamma V t/2$. Then the second and fourth cumulants of $X$ both equal $\Gamma V t$. Consequently
$$
\mathbb E\frac{X^2}{Vt}=\Gamma,\qquad
\operatorname{Var}\!\left(\frac{X^2}{Vt}\right)=2\Gamma^2+\frac{\Gamma}{Vt}.
$$
Larger volume can help in a rare-jump regime but leaves a nonzero variance per independent window at large $Vt$, while field work grows with volume. Averaging $k$ independent windows divides the whole variance by $k$. Resolving individual jumps, measuring local correlations with controlled boundary terms or exploiting translational averages changes the estimator and can change this conclusion. Correlated recrossings, overlapping windows, finite-volume constraints and [axial feedback](axial-window.md) invalidate the independent-jump model. This is a diagnostic for choosing between spatial scaling and an ensemble of evolutions, not a fitted law for the cited data.
