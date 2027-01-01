# How the smearing width changes finite-volume effects

[Measured hadronic cross-section comparisons](smeared-ratio.md) · [Pion form factor](timelike-forms.md) · [Vector poles](vector-poles.md) · [Finite time coverage](spectral-transforms.md)

## Two derivations of the same leading contribution

[Bresciani, Bruno and Hansen, November 2026 revision](https://arxiv.org/pdf/2606.14349v2) study the vector spectral density in a periodic cubic spatial box. Their Eqs. (25) and (45) identify a leading function of $L$, the smearing kernel and the timelike pion form factor.

* From the Euclidean correlator one separates contributions to the finite-volume shift and rotates the dominant one to a representation decaying in time and oscillating in $L$. This permits the kernel to act on the correction. Analyticity matters. A stable first-sheet vector bound state at heavier pion mass can change the contour argument. The discussion after Eq. (22) explicitly retains a remainder whose relative size depends on interactions and smearing.
* From the two-pion spectrum one relates finite-volume current matrix elements to the timelike form factor and applies Poisson summation to the quantization condition. The leading term arises from the first nonzero dual mode and agrees with the previous expression. The higher modes contain higher powers of the scattering matrix. The matching of subleading terms is left unresolved.

Consequently the agreement is a check of a **leading representation** in the stated regime. It does not identify all finite-volume terms of a physical inclusive rate. Even the untruncated sum over spatial images in Eq. (25) contains terms beyond the controlled order. The integer image shells of that expression and the Poisson modes in the quantization-condition derivation have distinct roles.

## When the pion mass does not set the observed falloff

Write $m=m_\pi$. For a Cauchy smear centered at $\omega_*$ with half-width $\sigma$, Fig. 3 and the discussion after Eq. (25) locate the kernel poles in momentum at

$$
p=\pm\sqrt{(\omega_*\pm i\sigma)^2/4-m^2}.
$$

A pole with positive imaginary part below $im$ can give a more slowly decaying exponential than $e^{-mL}$. Its real part gives oscillations. The second-sheet resonance poles plotted in the same figure are outside the contour closed in the upper half-plane. They affect the form factor, but directly identifying the envelope with a resonance width would miss this distinction.

[Figures 5–6 and §IV](https://arxiv.org/pdf/2606.14349v2#page=10) use a Gounaris–Sakurai model and $\omega_*=3m$. Figure 6 sums shells through $|\mathbf n|\le6$.

| Width | Scale controlling the envelope in that example |
|---|---|
| $0.5m$ | About $0.33m$, with oscillations |
| $m$ | About $0.63m$, with oscillations |
| $2m$ | The kinematic singularity at $im$ is closer. The asymptotic scale returns to $m$. |

At this center the crossover in the model is near $1.7m$. It changes with the center. Two volumes can accidentally differ little near oscillatory cancellations. Nor is the suppression uniform as $\sigma\to0$ with the center above threshold. The kernel poles approach the integration axis.

## Why numbers from different panels cannot be substituted

The paper's Table I is for a **Euclidean correlator** at $m\tau=1.5$. In the Gounaris–Sakurai row at $mL=4$ the first shell is 0.0338 against 0.0611 for the tabulated total. At $mL=8$ the corresponding entries are 0.00109 and 0.00117. Both the scale and the fraction described by the first shell change. Those numbers are neither errors on the Cauchy smear in Fig. 6 nor universal corrections to a Gaussian measurement.

The [ETMC and χQCD analyses](smeared-ratio.md) actually compare finite-volume lattice data at specified Gaussian resolutions. Their changes of volume, discretization and flavour content are empirical constraints distinct from the above model. In particular, an exact identity relating a family of Cauchy smears to a Gaussian in [kernel space](spectral-smearing.md) would require the full family and suitable error propagation to transport volume information. A single Cauchy width and center do not supply that correction.

The article discusses long-distance neutral charm mixing as a possible application of the methodology. A weak transition with additional intermediate channels and its own finite-volume matrix elements has no numerical volume estimate supplied by the vector-channel calculation.
