# From a constrained reconstruction to the ordinary pressure series

[Review](README.md) · [Gaussian transport](window-transport.md) · [Finite-density application](density-windows.md) · [Taylor observables](taylor-series.md)

**Result.** Under the conditions below, progressively softening the constraint continuously connects two calculations at the same truncation order. The first exponentiates a conditional Taylor series and integrates over centers, as in the [4HEX study](https://arxiv.org/pdf/2611.37783). The other uses the ordinary Taylor polynomial of the log partition ratio. Their difference at the first missing order is calculable from retained coefficients. The true truncation error contains an additional, undetermined term.

These are derivations for Gaussian smoothing. They concern the reconstructed pressure, not the location or number of minima of a proxy potential.

## Definitions and conditions

Let $t=1/P$ be the noise variance and expand the log of the Gaussian convolution at $z=\mu_B/T=0$,

$$
L(c,z,t)=\log\rho_t(c,z),\qquad
L_K=\ell_0+\sum_{j=1}^K\ell_j z^{2j},\qquad
\ell_j=\frac{v\chi_{2j}(c,t)}{(2j)!}\quad (j>0).
$$

The coefficients include the factorials. Assume a positive zeroth measure, even constrained dependence on $z$ and sufficient local differentiability through all orders used. Define

$$
A_K(t,z)=\log\frac{\int e^{L_K(c,z,t)}dc}{Z(0)},\quad
F(z)=\log[Z(z)/Z(0)],\quad B_K(z)=[F(z)]_{\le 2K}.
$$

Divide by $v=(LT)^3$ to obtain the pressure difference in units of $T^4$. The integrals here extend over the real line. Assume differentiability under integration and vanishing boundary flux. Bounded $\phi$ and bounded densities of the required raw derivative measures relative to the zeroth measure are sufficient in a finite box. These assumptions are stronger than knowing finitely many noisy interpolation values.

## Exact relation through the first missing term

Fix $t$ and use $\langle\cdot\rangle_0$ for the center distribution $\rho_t(c,0)/Z(0)$. Integration of the raw derivatives gives

$$
[A_K]_{\le 2K}=B_K,\qquad
[z^{2K+2}](F-A_K)=\langle\ell_{K+1}\rangle_0 .
$$

Indeed, the new term in the exponential first enters linearly at degree $2K+2$. At this degree taking the log of the ratio of integrals leaves its average unchanged. This argument only uses derivatives at zero and does not require a convergent Taylor series at the desired real $z$.

For $K=3$ the **generated** eighth-order coefficient is

$$
[z^8]A_3=\operatorname{Cov}_0(\ell_1,\ell_3)
+\tfrac12\operatorname{Var}_0(\ell_2)
+\tfrac12\kappa_0(\ell_1,\ell_1,\ell_2)
+\tfrac1{24}\kappa_{4,0}(\ell_1).
$$

Expand the cumulant generating function of $z^2\ell_1+z^4\ell_2+z^6\ell_3$ to obtain the factors. The middle mixed cumulant is the expectation of the three centered factors. This formula exposes information available from correlations between the retained coefficients across windows. Add $\langle\ell_4\rangle_0$ to get the true coefficient. An existing independent eighth-order measurement on the same ensemble and chemical-potential path could resolve this difference without computing the eighth derivative at every center.

### Can the missing term already be read from a published ensemble?

For the [three constrained points](density-windows.md) the closest records leave concrete mismatches.

| Needed | Candidate for reuse | Remaining difference |
|---|---|---|
| $24^3\times12$, 80 MeV | [4HEX statistics, Table I](https://arxiv.org/pdf/2312.07528#page=7) | Same geometry, but temperatures begin at 130 MeV and the eighth-order entry there for this geometry is at 145 MeV. |
| $24^3\times10$, 96 MeV | [Same table](https://arxiv.org/pdf/2312.07528#page=7) and [the later analysis](https://arxiv.org/pdf/2510.26455#page=6) | The temporal extent 10 uses $20^3$ spatial sites at higher temperatures. An additional $24^3\times8$ is a different thermal lattice. |
| $20^3\times8$, 120 MeV | [Higher-order measurements, Table I](https://arxiv.org/pdf/2507.13254#page=12) and [the canonical comparison, Fig. 9](https://arxiv.org/pdf/2604.14117v1#page=16) | The former has $16^3\times8$ at 120 MeV. The latter includes $20^3\times8$ at 130 MeV and plots a reconstructed chemical potential. |

There is also a path condition. [The higher-order study](https://arxiv.org/pdf/2507.13254#page=2) discusses $\mu_S=0$. [The constrained prescription, Eq. (11)](https://arxiv.org/pdf/2611.37783#page=3) specifies a baryon derivative. The sentence about switching on only light-quark chemical potentials concerns the admissibility of a different constraint. It does not by itself fix the strange and charge path of the Polyakov-loop runs. I found no direct match establishing the missing coefficient on any of the three ensembles. An extrapolation across these differences would require independent assumptions.

## What controls the width dependence?

The density obeys the heat equation $\partial_t\rho=\partial_c^2\rho/2$. Therefore $\partial_t L=(\partial_c^2 L+(\partial_c L)^2)/2$. Truncating this last identity and differentiating $e^{L_K}$ gives

$$
\partial_t e^{L_K}
=\tfrac12\partial_c^2 e^{L_K}
-\tfrac12 e^{L_K}\!
\sum_{\substack{1\le i,j\le K\\i+j>K}}
(\partial_c\ell_i)(\partial_c\ell_j)\,z^{2(i+j)}.
$$

The first term integrates to zero under the boundary condition. With normalized expectation under $e^{L_K}$ denoted by $\langle\cdot\rangle_{K,z,t}$, set $g_j=z^{2j}\partial_c\ell_j$. Then

$$
\partial_t A_K=-\tfrac12\Big\langle\sum_{i+j>K}g_i g_j\Big\rangle_{K,z,t},\qquad 1\le i,j\le K.
$$

* For order two the sum is $g_1^2$. Increasing noise variance can only lower the estimate for real $z$. Equivalently the new slope is a conditional expectation and Jensen's inequality applies before integration.
* For order four the sum is $2g_1g_2+g_2^2$.
* For order six it is $2g_1g_3+g_2^2+2g_2g_3+g_3^2$. Its leading power is $z^8$. The mixed term $2\ell_1'\ell_3'$ can oppose the square of $\ell_2'$. Positivity of the zero-density measure alone supplies no fixed sign.

On a restricted interval $[a,b]$ the additional term in $\partial_t A_K$ is $[\partial_c e^{L_K}]_a^b/(2\int_a^b e^{L_K}dc)$ for a fixed denominator. Normalizing also at zero on that same interval subtracts the analogous zero-density term. Thus an apparent violation of the second-order monotonicity can expose uncovered tails or inconsistent processing.

Both signs actually occur. Take a two-point order parameter and at either point attach charges $0,\pm1$ with probabilities $1-p,p/2,p/2$. Let the two $p$ values differ slightly. At center $c$ the conditional ratio is $1-p(c)+p(c)\cosh z$ with $p(c)$ strictly between the two values and monotone by Gaussian conditioning. The first three log coefficients as functions of $p$ are

$$
p/2,\qquad (p-3p^2)/24,\qquad (p-15p^2+30p^3)/720.
$$

Near $p=1/6$ the derivative of the second vanishes while the first and third have opposite signs. For two distinct values sufficiently near $1/6$ the leading order-six reconstruction sum is negative wherever $p'(c)\ne0$, for small nonzero $z$. Near $p=0$ all three derivatives are positive. For order four the sign at small $z$ changes across $1/6$. These are finite positive charge distributions, without any QCD-specific claim.

## The endpoint and its limitation

Under the sufficient boundedness conditions above, $A_K(t,z)\to B_K(z)$ as $t\to\infty$ for each fixed real $z$. To see this, rescale $c=\sqrt t\,y$. Each raw derivative integral then has kernel $G_1(y-\phi/\sqrt t)$ and converges to the same $G_1(y)$ times the corresponding integrated derivative. Ratios to the zeroth integral tend to the global ratios. The assumed bounds on the raw densities bound the log coefficients by their finite polynomial relations. A common integrable Gaussian envelope exists for bounded $\phi$ and $t$ bounded away from zero. Dominated convergence now gives the claim.

If two widths give exact-input reconstructions separated by $d$ at the same $z$, at least one is wrong by at least $d/2$ for the common exact log partition ratio, by the triangle inequality. For estimated inputs the separation needs uncertainty from **paired** resampling. A physical instability of the underlying ensemble is not implied.

There is no converse. Take an independent charge distribution with constant $p=1/3$. Every window has the same ratio $(2+\cosh z)/3$. At order six the result $z^2/6-z^6/3240$ is perfectly stable under all changes in $t$ and eventually decreases without bound, while the exact log grows as $|z|-\log 6$. Width stability cannot certify convergence.

For analysis with noisy data, the algebraic cumulant expression and direct convolution avoid differentiating a noisy spline. The differential identity explains the effect and its sign. The choice of a reconstruction for physics still needs independent evidence about omitted terms, spatial size and lattice spacing.
