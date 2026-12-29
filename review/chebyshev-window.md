# When a Chebyshev sign approximation misses the spectrum

[Review index](README.md) · [Overlap accuracy](overlap-accuracy.md) · [Reweighting with an assumed interval](rational-guard.md) · [Wilson normal operator](power-halos.md)

An interval used to design a polynomial need not be a proved spectral enclosure. The distinction matters on multiple GPUs because further Lanczos iterations cost halo exchanges and reductions and a wider interval can raise the polynomial degree on every subsequent solve. There is also a distinction between leaving the interval and divergent interpolation. This note derives both a failure case and a quantitative test.

## Which prescription?

[Dürr, Gregoriou and Koutsou, Appendix A, Eq. A5 and Appendix D](https://arxiv.org/pdf/2606.27989#page=13) use a Hermitian kernel $X$ and interpolate $y^{-1/2}$ for $Y=X^2$. They estimate the endpoints with Lanczos, stop when the relative change $2|\kappa_i-\kappa_{i-1}|/(\kappa_i+\kappa_{i-1})$ of the ratio of largest to smallest Ritz values is below $10^{-10}$, then halve the lower estimate and multiply the upper by $1.1$. Their tests informed this choice. [Van den Eshof et al., §§3–4](https://arxiv.org/pdf/hep-lat/0202025#page=7) distinguish interval-based polynomials from coefficients computed dynamically in a Lanczos space. The latter can require extra inner products and storage.

The [CWI analysis of extremal Ritz values](https://ir.cwi.nl/pub/4505/04505D.pdf#page=4) discusses how a starting vector can miss eigendirections. [Kuczyński and Woźniakowski](https://doi.org/10.1137/S0895479892230456) derive probabilistic bounds under a random start model. The following counterexample uses **nonzero** overlaps on both extreme eigenspaces. It tests deterministic sufficiency of the stated change rule, with no inference about frequency in physical ensembles or the actual starts in the study.

## A free-field example inside the Wilson family

Use periodic $4^4$, free links, $r=\rho=1$, no clover term and the normalization of their Eq. 2. In momentum space let $u_i=1-\cos p_i$. Then

$$Y=\left[\left(\sum_i u_i-1\right)^2+\sum_i\sin^2 p_i\right] I
=\left(1+2\sum_{i<j}u_i u_j\right) I.$$

Eigenvalues $1,3,9,25,49$ occur at zero momentum, two momenta $\pi/2$, two momenta $\pi$, three momenta $\pi$, and four momenta $\pi$ respectively, with unspecified components zero. The first and last are the actual endpoints. Take orthonormal representatives $e_\lambda$ and a start proportional to

$$v=e_3+e_{25}+\epsilon e_9+\epsilon^2(e_1+e_{49}),\qquad\epsilon>0.$$

As $\epsilon\to0$, the two-dimensional Krylov space tends to the span of $e_3,e_{25}$. The third direction can be extracted using $(Y-3I)(Y-25I)v/\epsilon$, which tends to $-96 e_9$. The second and third Ritz ratios both tend to $25/3$, with no breakdown for positive $\epsilon$ at these steps. The first ratio is one. Thus for sufficiently small positive $\epsilon$ the third step meets A5 while the widened interval tends to $[1.5,27.5]$, missing **both** extremes. Adding components of order $\epsilon^3$ on every other distinct eigenvalue makes no difference to these limits. Tightening the change threshold alone cannot prove containment.

## An exact boundary for this interpolation rule

Let $0<a<b$ denote the design interval for the **squared** operator. Write $z(y)=(2y-a-b)/(b-a)$. Let $p_{N-1}$ be the degree at most $N-1$ interpolant at the roots of $T_N(z)$ as in Eqs. D5–D7, D12–D17. This specification matters. The result below does not assume that a minimax fit, a truncated continuous series or a rational partial fraction uses the same error function.

Use [Frommer, Güttel and Schweitzer, Lemma 3.1](https://eprints.maths.manchester.ac.uk/2104/1/stieltjes.pdf#page=7). For the elementary kernel $1/(y+t)$ the error of interpolation is $T_N(z(y))/[(y+t)T_N(z(-t))]$, since subtracting it from the kernel cancels the pole and preserves all sampled values. Integrate with measure $dt/(\pi\sqrt t)$ to obtain the inverse square root. The denominator polynomial has fixed sign for $t\ge0$. Hence the absolute error in the sign at either eigenvalue $\pm\sqrt y$, for $y>0$, is exactly

$$E_N(y)=|1-\sqrt y\,p_{N-1}(y)|
=\frac{\sqrt y}{\pi}\int_0^\infty
\frac{|T_N(z(y))|}{T_N((a+b+2t)/(b-a))}
\frac{dt}{\sqrt t(y+t)}.$$

The measure outside the polynomial ratio has total mass one. For $x\ge1$ use $T_N(x)=\cosh(N\operatorname{arcosh}x)$.

* At every fixed $0<y\le a+b$, $|z(y)|\le(a+b)/(b-a)$. The ratio is bounded by one and tends to zero for every $t>0$. Dominated convergence gives $E_N(y)\to0$, including $y=a+b$. This is an asymptotic statement. At finite degree a missed small positive eigenvalue can still have unacceptable error.
* For $y>a+b$ choose $0<\tau<y-a-b$. Restricting the integral to $t\le\tau$ gives
  $$E_N(y)\ \ge\ \frac{2}{\pi}\arctan\sqrt{\tau/y}\ 
  \frac{T_N(z(y))}{T_N((a+b+2\tau)/(b-a))}.$$
  The numerator argument is strictly larger and both exceed one, so the lower bound grows exponentially. In the Wilson example the limiting sum of endpoints is 29, whereas $y=49$. This strict inequality survives for sufficiently small **positive** $\epsilon$. The missed lower endpoint $y=1$ lies in the convergent region.
* If a justified enclosure is $[L,U]$ with $0<L\le U<a+b$, set $R=\max(1,|z(L)|,|z(U)|)$. Then
  $$\sup_{L\le y\le U} E_N(y)\le T_N(R)/T_N((a+b)/(b-a)).$$
  Compare this quantity with the portion of the error budget left for sign interpolation. For an in-interval spectrum the numerator is one. With $R>1$ the exact interpolation can still converge, even though a floating-point recurrence outside the design interval can magnify local errors. The inequality is not a floating-point stability theorem.

## Which extra evidence could change a decision?

For standard Wilson links with unitary shifts, $0<\rho<2$ and no clover term, write $D_{-\rho}=(4-\rho)I-\sum_\mu(P^-_\mu T_\mu+P^+_\mu T_\mu^\dagger)$. Each summand in parentheses is unitary by complementary spin projectors. Thus $\lambda_{\max}(X^2)\le(8-\rho)^2$, attained at the free corner on even periodic lengths. This upper bound needs no new spectral probe. [Hernández, Jansen and Lüscher, §2.3 and Appendix C](https://arxiv.org/pdf/hep-lat/9808010#page=6) also show a conditional lower bound $1-30\delta$ at $\rho=1$ when **all** plaquette deviations in operator norm are at most $\delta$. An average plaquette does not provide that hypothesis. The useful lower bound must be positive and must apply to the actual action, phases and retained subspace.

A certified wider window can cost repeated extra operator calls. With a reliable admissible alternative, compare that repeated cost over the remaining right-hand sides with the complete cost of narrowing the window, projecting modes or switching representation. A stale or unverified estimate should not be upgraded to a bound because a recurrence stabilized. A statistical contract using randomized bounds needs an applicable starting distribution and an explicit allowed risk. None of these comparisons removes the need to account for shifted-solve error, actual residual and the requested observable.
