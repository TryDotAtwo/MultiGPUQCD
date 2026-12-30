# The sphaleron target as an exact midpoint observable and a bounded moment

[Review](README.md) · [Rate measurements](sphaleron-rate.md) · [Which kernels are identified?](spectral-span.md) · [Thermal quadrature](thermal-quadrature.md)

The target in [Bonanno et al., supplementary Eqs. (17)–(23)](https://arxiv.org/pdf/2308.01287#page=8) has special structure. At one width it is already in the span of Euclidean measurements. For every narrower width its mean can be bounded from neighboring time slices under a sign condition. The bounds below concern the **specified target**, distinct from the effective reconstruction kernel and from the zero-width rate.

## Conventions

Let $\beta=1/T$, $F(\omega)=2T\rho(\omega)/\omega$ and $C(\tau)=-G_E(\tau)$ in the quoted convention. We assume, away from contact, the representation

$$
C(\tau)=\int_0^\infty \frac{\omega\,\cosh((\tau-\beta/2)\omega)}{2\pi T\sinh(\omega/(2T))}F(\omega)\,d\omega .
$$

For bounds, assume $F(\omega)d\omega$ is a nonnegative measure with finite integrals at the sampled times. This is a physical spectral assumption. In particular, a correlator distorted by smoothing across time, a nonpositive lattice regularization or a noisy data vector need not satisfy it. The algebraic identity at the midpoint requires only the representation.

For $\sigma>0$ write

$$
D_\sigma(\omega)=\frac{4}{\pi^2\sigma^2}\frac{\omega}{\sinh(\omega/\sigma)},\qquad
M_\sigma=\int_0^\infty D_\sigma(\omega)F(\omega)\,d\omega .
$$

From $1/\sinh x=2\sum_{k\ge0}e^{-(2k+1)x}$, termwise integration gives $\int D_\sigma=1$ and $\int\omega^2D_\sigma\,d\omega=\pi^2\sigma^2/2$. The root mean square frequency is $\pi\sigma/\sqrt2$. At the quoted $\sigma/T=1.75$ this is about $3.89T$. This scale is a property of the target alone. The actual contribution of a frequency range also depends on $F$.

At $\sigma=2T$ the midpoint kernel is a constant times $D_{2T}$. Exactly,

$$
M_{2T}=\frac{2}{\pi T}C(\beta/2).
$$

Thus a common smeared reference on even thermal lattices requires one measured lag. No spectral model, inversion or extrapolation in spectral width enters this equality. It does not make $M_{2T}$ the pointwise rate.


## Neighboring times turn this into a moment problem

Take a spacing $a_\tau>0$ and time offsets $j a_\tau<\beta/2$. Write
$x=\omega/(2T)$, $c=2Ta_\tau$, $y=\cosh(cx)$ and $\lambda=2T/\sigma$. If $M_{2T}>0$, push the probability measure $D_{2T}F\,d\omega/M_{2T}$ forward to a measure $\nu$ on $[1,\infty)$ in $y$. The case $M_{2T}=0$ forces zero measure under positivity. With $T_j$ the first-kind Chebyshev polynomial,

$$
R_j=\frac{C(\beta/2-j a_\tau)}{C(\beta/2)}
=\int T_j(y)\,d\nu,\qquad
\frac{M_\sigma}{M_{2T}}=\int h_\lambda(y)\,d\nu ,
$$

$$
h_\lambda(y)=\lambda^2\frac{\sinh x}{\sinh(\lambda x)},\qquad
x=\frac{\operatorname{arcosh}y}{c},\qquad h_\lambda(1)=\lambda .
$$

The ratios above are identities for ensemble means. Taking ratios separately on each configuration and averaging in general gives the wrong measure.

## Why the sign of every interpolation error is known

For $\lambda\ge1$, $h_\lambda$ is completely monotone in $y$ on this interval. Here is a derivation for this application.

1. Put $u=x^2$. By the [infinite product for the hyperbolic sine](https://dlmf.nist.gov/4.36#E1), $h_\lambda/\lambda$ is the product for $k=1,2,\ldots$ of

$$
\frac{1+u/(\pi k)^2}{1+\lambda^2u/(\pi k)^2}
=\lambda^{-2}+\frac{1-\lambda^{-2}}{1+\lambda^2u/(\pi k)^2}.
$$

Each factor is the Laplace transform of a nonnegative random variable which is zero with mass $\lambda^{-2}$ and otherwise exponential with mean $\lambda^2/(\pi k)^2$. The sum of independent such variables is finite almost surely by summability of their means. Its transform is the product by bounded convergence. Consequently derivatives of order $r$ in $u>0$ have sign $(-1)^r$ in the weak sense.

2. Substitution $z=\tanh(s/2)$ gives

$$
u'(y)=\frac{2}{c^2}\frac{\operatorname{arcosh}y}{\sqrt{y^2-1}}
=\frac{2}{c^2}\int_0^\infty\frac{ds}{y+\cosh s}.
$$

Thus the derivative of $u$ of order $k\ge1$ has sign $(-1)^{k-1}$. Every term of the order-$r$ chain rule having $l$ factors of derivatives of $u$ has sign $(-1)^l(-1)^{r-l}=(-1)^r$. The functions are analytic at $y=1$ after removal of the apparent singularities, by the power series in $x^2$. This proves the sign claim, with strict signs for positive orders if $\lambda>1$.


## A sharp test using just two means

Convexity and monotonic decrease now give

$$
h_\lambda(R_1)\ \le\ \frac{M_\sigma}{M_{2T}}\ \le\ \lambda,\qquad 0<\sigma\le 2T .
$$

A unit mass at $R_1$ attains the lower bound. For the upper bound take masses at $1$ and $L>R_1$ with weight $(R_1-1)/(L-1)$ at $L$, then let $L$ increase without bound. When $R_1=1$ both bounds coincide. Sharpness refers to the class of positive measures with these two observations, allowing arbitrarily high frequencies. A fixed ultraviolet tail or more times can narrow the interval.

At $\sigma/T=1.75$ this gives in particular $M_\sigma\le(8/7)M_{2T}$. If several offsets are available, which **single** offset gives the highest lower bound with exact data? Jensen applied to $\cosh(b\operatorname{arcosh}y)$ for $b\ge1$ shows that $\operatorname{arcosh}R_j/j$ cannot decrease with $j$. Indeed the function $\cosh(b\operatorname{arcosh}y)$ is convex in $y$, since $\sinh(bt)/\sinh t$ increases with $t>0$ by monotonicity of $t\coth t$. The closest available offset therefore yields the strongest such bound at fixed midpoint. Small differences near the midpoint can be poorly resolved statistically, so this ordering does not select the narrowest confidence interval.

All contiguous lags can be used in [a pair of positive quadrature rules](thermal-quadrature.md). For an HLT extraction, first apply the test to the stated target at a common physical width, volume and regulator limit. A discrepancy could come from kernel mismatch, covariance, the failure of positivity at finite smoothing, or the use of different limits. An in-range estimate does not validate a pointwise rate. [Finite-resolution limits](thermal-resolution.md) explain why.
