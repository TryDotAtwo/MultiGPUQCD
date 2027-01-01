# Inversion with a time lattice and inversion with a last time

[Kernel transformations](spectral-smearing.md) · [Positive measures](spectral-certificates.md) · [Multilevel measurements](multilevel-measurements.md)

## Why an infinite discrete series remains informative

[Bruno, Giusti and Saccardi](https://arxiv.org/pdf/2407.04141) and the [journal article](https://doi.org/10.1103/PhysRevD.111.094515) start from $C(t)=\int_0^\infty e^{-\omega t}\rho(\omega)d\omega$. Integrating a product of two Laplace kernels over positive times gives the Carleman kernel $1/(\omega+\omega')$. Mellin modes diagonalize it with multiplier $h(s)=\pi/\cosh(\pi s)$. The regularized resolution operator has multiplier $h(s)/(h(s)+\alpha)$. The exponential decay of $h$ explains how an exact representation and severe noise amplification can coexist. This explanation uses the transform's function space. A growing ultraviolet density or a distribution of stable levels calls for the corresponding regulated or smeared interpretation.

Sampling at $a,2a,\ldots$ replaces the integral by a geometric series with kernel

$$
H_a(\omega,\omega')=\frac{a}{e^{a(\omega+\omega')}-1}.
$$

The discrete solution uses the **infinite** Hilbert matrix. Sampling the continuum inverse weights directly on this grid is a different operation. [The Lattice 2024 proceedings, Fig. 2(b) and Eqs. (23)–(26)](https://arxiv.org/pdf/2501.16527) also compare a finite-basis calculation to the discrete formula. For the same Tikhonov regulator the finite coefficients approach the discrete ones as the number of times grows at fixed spacing, energy and regulator. The comparison does not take the regulator to zero at fixed noisy data or equate all covariance-weighted regularizers with Tikhonov regularization.

## Which systematics are bounded?

[Giusti, Saccardi and Toniolo, December 2026 revision](https://arxiv.org/pdf/2606.28167v2) and [JHEP 12 (2026) 093](https://link.springer.com/article/10.1007/JHEP12%282026%29093) develop a related formulation based on Mehler–Fock and Kontorovich–Lebedev transforms. Three distinctions matter.

1. **Temporal boundaries and missing samples.** Their §4 footnote 6 assumes negligible boundary effects in the interval used. The absence of samples after $t_{\max}$ and contamination of the available samples by propagation around a periodic time direction are separate effects.
2. **Lattice spacing.** In §5, $t=t_0+an$ with $t_0>0$ fixed in physical units avoids contact terms. For an improved correlator, Eqs. (5.11)–(5.13) cancel terms of first order in $a$ using inversion of the transform also on $\omega\partial_\omega\rho$. Under the stated transform and improvement assumptions the result differs at order $a^2$. This argument does not justify the same power law for arbitrary pointwise estimators, a fixed index for the first time as $a\to0$, or an unimproved input.
3. **Missing late times.** Section 6 separates error in approximating the available part of the transform from the residual outside the retained transform interval. The sum in Eq. (6.24) bounds the systematic error. It depends on the decay of the transformed smearing, control of short distances, and the large-time tail. In Eqs. (6.17)–(6.23) the move from an integral of an absolute density to a sum over absolute correlators uses a definite sign, with a gap controlling a remaining long-distance contribution. Taking the absolute value of an off-diagonal correlator does not ensure that hypothesis.

## What the model establishes

In [§7, Figs. 5–9](https://arxiv.org/pdf/2606.28167v2#page=25) the three energies are 0.5, 1 and 1.5 with coefficients 1, 0.5 and 1.25. At fixed $\omega_0 t_{\max}=51$ narrowing the Breit–Wigner smear resolves peaks but increases the bound. Fixing the ratio of width to central energy makes the error more uniform while changing the resolution across energies. Subtracting the **known** leading exponential and adding its smeared contribution back helps substantially. An estimated energy and amplitude would bring correlated errors into both steps.

The variable $s$ is conjugate to the time coordinate in the transform. The authors relate the region where the incomplete transform loses the required exponential behavior to the product $\omega_0t_{\max}$. A longer array at smaller $a$ can leave this product unchanged. A longer usable physical interval at fixed $a$ changes it. The [Lattice 2026 session](https://indico.global/event/16565/sessions/23988/) lists talks 138 and 149 on the approach. The December article still lists the practical implementation as in preparation in Ref. 19. The model figures do not quantify the statistical cost of extending that interval in QCD or measure speedup from multilevel simulation.
