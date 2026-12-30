# A strong Fourier result in a different symmetry class

[Review](README.md) · [Fourier gauge dynamics](fourier-hmc.md) · [Soft gauge results](soft-gauge.md) · [Error per unit time](statistics-and-master-fields.md)

The two-dimensional principal chiral model has SU($N$) site fields with global left and right symmetry. There is no independent gauge rotation at every site. This distinction changes the meaning of a slow Fourier mode and the cost of identifying it. The model is a useful case where reduced critical slowing down and actual transform overhead can be studied together.

## Two measurements of susceptibility

[The SU(2) study, Table 1 and Figs. 5–7](https://arxiv.org/pdf/2308.14628#page=5) uses $L=40$ through 700, $10^5$ trajectories per point per method and 5,000 discarded. At $L=700,\beta=1.4$ the correlation length is 91.3(7) lattice spacings. The reduction in the integrated autocorrelation time of the susceptibility is about **320** at the long end. The power-law exponents fitted in the figure are 1.777(37) for HMC and 0.210(10) for Fourier acceleration. The authors' cost advantage is about **25** using their Eq. (39). A separate mass scan at $L=160,\beta=1.1333$ puts $M=1/\xi$ about 10% above the lowest cost among the tested values. It does not determine the optimum across volumes or groups.

[Horsley, Morande and Pendleton, Sec. 3.1](https://arxiv.org/pdf/2503.20898#page=4) extend the comparison to $N=2,3,4,6$. For $N=3,4,6$ they report about tenfold improvement in integrated times up to $\xi\sim10$. The SU(3) exponent is 0.24(3). Their [Fig. 2](https://arxiv.org/pdf/2503.20898#page=5) has cost curves for $N=2,3,6$, points near 70% acceptance and $L\gtrsim8.5\xi$. A gain of order ten at moderate correlation length survives their computer-time metric, with a declining advantage as $N$ grows. They keep the [trajectory length fixed at one](https://arxiv.org/pdf/2503.20898#page=8). The SU(2) comparison also uses earlier points. It is not an independent repetition of the largest-volume run.

## Cost functions that need different translations

Writing $t$ for the simulation time, $p$ for acceptance, $n$ for recorded configurations and $\tau$ for the integrated time in the respective convention, the two reported scores are

$$
 C_1=t\sqrt{\tau}/p,\qquad C_2=(t/n)\tau.
$$

For a stationary record that includes repeated rejected states, long-run variance at fixed physical variance and record length is proportional to $\tau/n$. The cost to a fixed small statistical error is proportional to $C_2$ up to the convention for the factor of two. Acceptance already influences that $\tau$. If the statistic is based only on accepted moves, the missing holding times and their dependence on the state have to be accounted for first.

For equal record counts and consistent definitions, the ratio for $C_2$ is the ratio for $C_1$ multiplied by $(p_{\rm HMC}/p_{\rm FA})\sqrt{\tau_{\rm HMC}/\tau_{\rm FA}}$. This explains why the reported gains cannot be compared as two measurements of the same quantity. It does not recover the raw per-run time series or allow extrapolation to a new lattice or machine.

## Reusable implementation detail

[The SU(2) source kernel](https://github.com/JulianWack/SU2xSU2/blob/11f5f895b71e23b6ee52deb2435becbb761e605a/src/SU2xSU2/SU2xSU2.py#L186-L199) and [accelerated NumPy leapfrog](https://github.com/JulianWack/SU2xSU2/blob/11f5f895b71e23b6ee52deb2435becbb761e605a/src/SU2xSU2/SU2xSU2.py#L284-L325) illustrate the scalar inverse $[M^2+4\sum_\mu\sin^2(\pi k_\mu/L)]^{-1}$, also described in [the larger-$N$ formulation, Eqs. (9)–(13)](https://arxiv.org/pdf/2503.20898#page=3). The parameter here regulates the entire dispersion, unlike a gauge kinetic mass assigned only to harmonic null directions. The source demonstrates the small-group implementation. It does not identify the executable for all $N$ or show multi-node scaling.

The transferable finding is that the extra Fourier work can be repaid by substantially flatter autocorrelation growth in an interacting matrix model. A distributed gauge application additionally needs an admissible frame or covariant metric, a valid measure and a comparison that charges the network for actual transforms. The chiral-model exponents and cost factors do not supply those missing quantities.
