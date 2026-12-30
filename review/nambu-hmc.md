# Nambu dynamics and the cost of an auxiliary observable

[Review](README.md) · [Trajectory length](trajectory-length.md) · [Gauge-loop halos](rectangle-support.md) · [Polyakov lines](polyakov.md)

[Lundstrum, Generalized HMC using Nambu mechanics, Eqs. (15)–(22)](https://arxiv.org/pdf/2409.18958#page=3) adds a second momentum $r$ and a second generator $G$. The target extended energy is $H=S(U)+(\|p\|^2+\|r\|^2)/2$. The auxiliary function directs the dynamics but does not appear as an extra Boltzmann weight. The paper uses a symmetric composition of separate $p,r,U,r,p$ updates. For its separable choice, the momentum substeps are translations at fixed other variables and the link step is a Haar translation. Momentum reversal flips $p$, with $G$ even in $p$. Neighboring momentum updates can share expensive forces at unchanged links. The paper also points out that a componentwise Nambu evolution generally lacks the adjoint equivariance of ordinary HMC. Invariance of the sampled measure and equivariance of each update are different properties.

## Two auxiliary functions, two tests

[Table I](https://arxiv.org/pdf/2409.18958#page=5) compares Wilson action per plaquette for pure SU(3) on periodic $8^4$ at $\beta=1,3,5.6,7,10$. Here $G$ is quadratic in auxiliary momenta and includes winding Polyakov lines, with $\gamma=\kappa=0.5$. Length is two and step counts differ. At $\beta=5.6$, for example, the two estimates are 0.475512(75) and 0.475446(72) on $10^5$ trajectories each. These are checks of one observable against HMC.

[Eq. (30) and Figs. 1–3](https://arxiv.org/pdf/2409.18958#page=6) instead use an auxiliary function **linear** in $r$, with $3\times3$ Wilson loops, $\gamma=1,\kappa=3$. They compare normalized autocorrelation curves on 5,000 trajectories per test at equal numbers of Wilson-force evaluations. Lengths and acceptance below are ordered as ordinary HMC, Nambu HMC.

| $\beta$ | Wilson forces per trajectory | Lengths | Acceptance | Reported effect on the $3\times3$ loop |
|---:|---:|---|---|---|
| 6.5 | 360 | 7.2, 5.4 | 0.868, 0.818 | Marginally slower |
| 5.6 | 360 | 9.0, 5.85 | 0.785, 0.787 | Slightly faster |
| 5.2 | 315 | 9.9, 6.75 | 0.779, 0.728 | Slower |

The plaquette decorrelates faster in all three reported comparisons. The larger loop can lose even when it enters the auxiliary Hamiltonian. The auxiliary parameters were exploratory and the pairs are not joint optima. Neither test measures cost for a target uncertainty in topology or hadron spectroscopy.

## Costs hidden by the comparison

An auxiliary momentum for every generator and link is an additional $dV(N_c^2-1)$ real numbers in a minimal representation. A $3\times3$ loop derivative requires paths reaching beyond a plaquette halo. For fixed links one can share forward and backward segments and combine shifted requests, but the memory for those segments competes with the solver workspace. A winding Polyakov force instead needs ordered products along full process lines. [Polyakov scans](polyakov.md) and [support of extended loops](rectangle-support.md) describe the different communication structures. The two tests thus do not even have the same auxiliary communication cost.

If $R$ denotes the reduction in integrated time **in matched force-count units**, equal variance requires the new cost per counted force to be below $R$ times the old cost for a gain. Faster decay at some plotted lags does not determine $R$. The paper's expectation that dynamical fermions could make the additional work relatively inexpensive is plausible when inversions dominate. It needs a dynamical measurement, especially if additional live fields force a larger allocation or a different solver. A [block momentum rotation](auxiliary-rotation.md) makes the dependence on color grouping, storage and reductions explicit for a related proposal.
