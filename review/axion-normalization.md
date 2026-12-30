# Checking the light-cone spectral convention before integrating the rate

[Review](README.md) · [Light-cone moments](axion-moments.md) · [Total production bound](axion-bound.md) · [Finite real momenta](topological-momentum.md)

This check concerns [arXiv:2610.01925v1](https://arxiv.org/abs/2610.01925v1), using the equation numbers of the PDF. The [HTML version of Sec. 2](https://arxiv.org/html/2610.01925v1#S2) gives the same factors with different numbering. I have not located an author clarification or a corrected version for these relations. The following arithmetic flags a conversion issue under specified conventions. It does not establish that an experimental prediction or the measured Euclidean differences were computed with a wrong factor.

## Retarded and spectral functions

Use [Eq. (1.4)](https://arxiv.org/pdf/2610.01925#page=4) for the full Fourier transform $\sigma$ of the thermal commutator and [Eq. (2.5)](https://arxiv.org/pdf/2610.01925#page=6) for $H_R$, with $+i\theta(t)$ multiplying it. For real frequency, subtraction of the advanced function, with $-i\theta(-t)$, gives $H_R-H_A=i\sigma$. With $H_A=H_R^*$ on the real axis this means
$$
\sigma(\omega,\omega)=2\,\operatorname{Im} H_R(\omega).
$$
Contact polynomials require the corresponding dispersion subtractions. The absorptive normalization above also follows the convention of [Meyer, Eqs. (12), (17)](https://arxiv.org/pdf/1807.00781#page=5). The sentence immediately after Eq. (2.5) of the axion paper instead places the factor two on the spectral density when expressing the imaginary part. Its displayed Eq. (2.6) agrees with the full commutator convention. Indeed pairing the two signs of frequency in a dispersion integral of $\operatorname{Im}H_R/\pi$ gives the integrand $\omega'\sigma(\omega',\omega')/[\pi(\omega'^2-\omega^2)]$. The same argument applies after taking a convergent difference.


## Radial production rate

Take $n_b(\omega)=1/(\exp(\omega/T)-1)$ and define $d\Gamma/d\omega$ to integrate to the total production per unit volume and time, with isotropy, one massless axion and $\omega=|\mathbf k|>0$. Then [Eqs. (2.3)–(2.4)](https://arxiv.org/pdf/2610.01925#page=5) imply
$$
\frac{d\Gamma}{d\omega}
=4\pi\omega^2\frac{d\Gamma}{d^3\mathbf k}
=-\frac{\omega\,\sigma(\omega,\omega)n_b(\omega)}{4\pi^2 f_a^2}.
$$
Consequently the spectral integrand on the left of the second equality in [Eq. (2.10)](https://arxiv.org/pdf/2610.01925#page=7) obeys
$$
\frac{\omega\sigma(\omega,\omega)}{\pi(\omega^2+\omega_n^2)}
=-\frac{4\pi f_a^2}{n_b(\omega)(\omega^2+\omega_n^2)}
\frac{d\Gamma}{d\omega}.
$$
That equality as printed uses $-2\pi f_a^2$. To make it compatible while keeping the above Bose factor, the symbol $d\Gamma/d\omega$ there would have to denote twice the radial density just derived. No such distinct radial definition was identified in the text. One cannot remove the issue by switching the sign of the Euclidean operator.

## A convention-safe quantity

For all the subtracted moments use $d\mu=-\sigma(\omega,\omega)d\omega/(\pi\omega)$, nonnegative for a nonnegative emitted number density in the differential convention. Writing $x=\omega/T$, the observable independent of the radial naming is
$$
I=\int \frac{x^2}{e^x-1}\,d\mu.
$$
It gives $4\pi f_a^2\Gamma_{\rm tot}/T^2$ from Eq. (2.4). Using the last equality of Eq. (2.10) literally with the same conventional radial definition would give $2\pi f_a^2\Gamma_{\rm tot}/T^2$ instead. Both cannot be the conversion for the same nonzero spectrum. The [two-moment inequality](axion-bound.md) and [extra-moment lower bound](axion-third.md) are stated directly for $I$. The negative Euclidean differences reported for the antihermitian convention, their ratio and their statistical quality do not depend on resolving this conversion.
