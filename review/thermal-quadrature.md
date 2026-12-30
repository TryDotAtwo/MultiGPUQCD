# Sharp finite-lag brackets without a frequency grid

[Review](README.md) · [Target and sign proof](thermal-kernel.md) · [Noise in spectral bounds](spectral-noise.md) · [Pointwise limitations](thermal-resolution.md)

The thermal target $D_\sigma\propto\omega/\sinh(\omega/\sigma)$ for $0<\sigma\le 2T$ admits two small quadrature calculations when exact consecutive offsets from the thermal midpoint are available. They give the entire range up to endpoint attainment in the relaxed class of nonnegative spectral measures on the half-line. This section derives the specialization and the endpoint argument. These are mathematical statements, with no time-to-solution measurements attached.

## Inputs and construction

Use the [midpoint normalization](thermal-kernel.md). Let $\mu_k=\int y^k\,d\nu$ be known for $0\le k\le m$, $\mu_0=1$, $y\in[1,\infty)$. Conversion from $R_j=\int T_j\,d\nu$ is triangular. For example $\mu_1=R_1$ and $\mu_2=(1+R_2)/2$. Denote the exact moment functional on polynomials up to degree $m$ by $L$. Assume feasibility and initially that $L$ is strictly positive on every nonzero polynomial of degree at most $m$ that is nonnegative on the half-line. The integrand is $h=h_\lambda$, nonnegative, bounded by $\lambda$ and with $(-1)^k h^{(k)}\ge0$.

* $G_n$ uses the zeros of the monic degree-$n$ polynomial $p_n$ satisfying $L(y^k p_n)=0$ for $0\le k<n$. It needs degree $2n-1$.
* $A_{n+1}$ uses $1$ and the zeros of the monic degree-$n$ polynomial $q_n$ satisfying $L((y-1)y^k q_n)=0$ for $0\le k<n$. It needs degree $2n$. Set $q_0=1$ and $A_1(h)=h(1)$.

The linear systems for the lower coefficients have positive definite matrices of ordinary or shifted moments by the assumption on $L$. For either polynomial, if the number of sign changes in $(1,\infty)$ were less than $n$, multiplying by the factors for those sign changes would give a polynomial of fixed sign with zero integral in the corresponding weight. This contradicts strict positivity, so all roots are distinct and interior.

For either node set let $\ell_i$ be its Lagrange polynomials. Give node $i$ weight $L(\ell_i)$. Polynomial division by $p_n$ or $(y-1)q_n$ makes the quotient term integrate to zero by orthogonality, leaving a remainder evaluated exactly by interpolation. This proves exactness through the claimed degree. In particular $L(\ell_i)=L(\ell_i^2)>0$, and weights sum to one.


## The full interval for a truncated sequence

These are the Gauss and left Gauss–Radau rules. Compare the [standard quadrature remainders of Bai and Golub, Eqs. (5)–(6)](https://www.cs.ucdavis.edu/~bai/publications/baigolub02.pdf#page=4). On an unbounded interval, the highest moment required for an integrated remainder may be missing. Use a **pointwise** interpolation inequality instead.

The Hermite polynomial interpolating $h,h'$ at each Gauss node has degree at most $2n-1$. At every other $y$ its error $h(y)-P(y)$ is $p_n(y)^2h^{(2n)}(\xi)/(2n)!\ge0$ for some $\xi$ between the extreme points in the interpolation with $y$. For Radau match $h(1)$ and $h,h'$ at the other nodes. The error is $(y-1)q_n(y)^2h^{(2n+1)}(\xi)/(2n+1)!\le0$. These signs follow by applying Rolle's theorem repeatedly after subtracting a multiple of the displayed node polynomial to force a zero at $y$. Only the interpolating polynomial needs moment integration. Thus the sharp extremes of $M_\sigma/M_{2T}$ are

| Highest offset $m$ | Infimum | Supremum |
|---|---|---|
| $0$, $\lambda>1$ | $0$ | $\lambda$ |
| $2n-1$, $n\ge1$ | $G_n(h)$ | $A_n(h)$ |
| $2n$, $n\ge1$ | $G_n(h)$ | $A_{n+1}(h)$ |

When $\lambda=1$ the ratio is always one. In the first row for $\lambda>1$, the lower limit uses a mass escaping to high frequency. Each rule using all given moments realizes its endpoint as a positive atomic measure. A rule using one moment less obeys the pointwise inequality, but generally fails the last moment constraint.

### Why even the latter endpoint is sharp

For $m\ge1$ let the preceding rule matching degrees $0,\ldots,m-1$ be the finite part. Define the monic polynomial of degree $m$

$$
B(y)=
\begin{cases}
(y-1)q_{n-1}(y)^2,&m=2n-1,\\
p_n(y)^2,&m=2n .
\end{cases}
$$

It vanishes at all finite nodes and is nonnegative. Hence the missing moment is exactly $d_0=L(B)>0$. Put another atom at $\varepsilon^{-1}$ of weight $d\varepsilon^m$, allowing all finite weights and interior positions to move and keeping the endpoint $1$ fixed if present. In moment $j$ this atom contributes $d\varepsilon^{m-j}$. At $\varepsilon=0$ the resulting polynomial equations have the preceding rule and $d=d_0$ as solution.

There are $m$ finite variables. The Jacobian for degrees below $m$ is nonsingular. A polynomial of degree below $m$ annihilating its columns would have to vanish at each node and have zero derivative at each moving node, since the weights are positive. This gives $m$ zeros counted with multiplicity. The remaining variable $d$ has derivative one in the last equation and zero in the others at $\varepsilon=0$. The implicit function theorem now gives exact positive solutions for all sufficiently small positive $\varepsilon$. Interior nodes stay interior. Since $h$ is bounded, the extra atom's contribution to the target vanishes. This proves the endpoint assertion **without** counting a formal mass at infinity as a physical state.

If strict positivity fails for feasible exact data, a nonzero polynomial $B\ge0$ of allowed degree with $L(B)=0$ confines every solution to its finite zero set. The weights are then fixed by the Vandermonde equations. This argument assumes feasibility. For example $\mu_1=1$ with $\mu_2>1$ admits no solution even though the ordinary degree-two moment matrix and the degree-one shifted test are positive semidefinite.


## Measurements with uncertainty

A measured central vector can lie outside the moment cone. Direct root finding on it may be meaningless. Monomials can also be ill conditioned. Use the interpolation **inequalities** for any distinct chosen nodes in the valid domain. For $P_\pm=\sum_{j=0}^m a_{\pm,j} T_j$ with $P_-\le h\le P_+$ the unnormalized bounds are linear in the original correlator vector $C_j=C(\beta/2-ja_\tau)$. If the joint uncertainty set is $\widehat C+\Sigma^{1/2}z$, $\|z\|_2\le r$, then simultaneously

$$
\frac{2}{\pi T}\big(a_-^t\widehat C-r\sqrt{a_-^t\Sigma a_-}\big)
\le M_\sigma\le
\frac{2}{\pi T}\big(a_+^t\widehat C+r\sqrt{a_+^t\Sigma a_+}\big).
$$

This avoids a noisy ratio. The same event covers all valid polynomials, including those selected after looking at the data. Missing lags require zero coefficients there. Numerical implementations must enclose evaluation errors and preserve the inequality on the entire half-line. A sampled frequency grid by itself cannot certify that inequality. If only an estimated covariance is available, a confidence level requires a justified joint error model accounting for reweighting, autocorrelations, extrapolations, scale and covariance estimation.

[Lawrence](https://arxiv.org/pdf/2502.01880#page=3) treats the general positivity dual. [The causal bootstrap, Eqs. (6)–(9)](https://arxiv.org/pdf/2605.20509#page=3) includes the finite-temperature kernel, matrix-valued data and alternative polynomial or rational representations. [Lehner](https://arxiv.org/pdf/2611.24374) discusses the distance to the cone of positive data, thresholds relative to the best fit, jackknife errors and coverage tests. A profile interval defined relative to a minimum and a simultaneous region for all time means have different coverage questions. The quadrature argument here exploits a particular target and contiguous times. It does not claim priority for positivity bounds, quadrature or dual inference.

For a concrete low-order consequence take $m=2$ and $\mu_1>1$. The upper rule has nodes $1,z$ with $z=(\mu_2-\mu_1)/(\mu_1-1)$ and mass $(\mu_1-1)/(z-1)$ at $z$. The lower endpoint still equals $h(\mu_1)$. Thus a second neighbor can improve the **upper** endpoint alone, yet give a full consistency check on an extrapolation. Adding statistics at the new lag needs to be valued against the actual uncertainty on the endpoint relevant to the decision.

Fixing a spectral tail, spectral gap, sum rule or regularity changes the feasible class. In particular a thermodynamic continuum density need not have arbitrary narrow peaks with arbitrarily large ultraviolet weight. The inequalities persist if the restricted class obeys the original assumptions, but the sharpness construction need no longer apply.
