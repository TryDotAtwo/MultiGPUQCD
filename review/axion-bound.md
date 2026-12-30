# A sharp total-production bound from two light-cone moments

[Review](README.md) · [Euclidean measurement](axion-moments.md) · [Rate convention](axion-normalization.md) · [Thermal quadrature](thermal-quadrature.md)

[The lattice study, Sec. 6](https://arxiv.org/pdf/2610.01925#page=19) raises the question of what the integrated constraints imply for the production rate. Here is a deterministic answer under the paper's massless light-cone kinematics, a nonnegative production spectrum and exact subtracted dispersion moments. It addresses the integrated number produced per volume and time at one temperature, leaving the momentum distribution and cosmological evolution unspecified.

## Turn the measurements into a mass and a mean

Use $x=\omega/T$, $a_j=2\pi j$ and the positive measure $d\mu=-\sigma(\omega,\omega)d\omega/(\pi\omega)$ of the [normalization note](axion-normalization.md). Define
$$
w_m(x)=\prod_{j=1}^m(1+x^2/a_j^2)^{-1},\qquad
A=\int w_1\,d\mu,\quad B=\int w_2\,d\mu .
$$
These are minus the two measured differences. For finite nonnegative integrals $0<B\le A$, except that both vanish for the zero measure. With $d\nu=w_2\,d\mu/B$ we know the second moment exactly,
$$
s=\mathbb E_\nu[x^2]=a_2^2(A/B-1).
$$
This follows directly by expanding $w_1/w_2$. No spectral curve or assumption about the number of poles enters.

In the normalization following from the differential rate in [Eqs. (2.3)–(2.4)](https://arxiv.org/pdf/2610.01925#page=5), the required integral is
$$
I=\frac{4\pi f_a^2}{T^2}\Gamma_{\rm tot}
=\int\frac{x^2}{e^x-1}\,d\mu
=B\,\mathbb E_\nu[g(x)],\qquad
g(x)=\frac{x^2(1+x^2/a_1^2)(1+x^2/a_2^2)}{e^x-1}.
$$
The statement about $I$ as a spectral integral is independent of how the production rate is named. The [conversion issue](axion-normalization.md) affects its prefactor when reporting a rate.


## The sharp interval

Let $x_*$ be the unique positive root of
$$
1=\frac{x_*}{2}+\sum_{j=3}^\infty\frac{2x_*^2}{a_j^2+x_*^2}.
$$
Then in the relaxed class of positive measures on the half-line with the two fixed moments,
$$
\inf I=0,\qquad
\sup I = B\,g\!\left(\min\{\sqrt s,x_*\}\right)
\ \le\ \frac{2}{e}B.
$$
The equality for the supremum matters when deciding whether an additional accurate measurement of $A$ can tighten a bound based on $B$ alone.

**Proof.** The [hyperbolic sine product](https://dlmf.nist.gov/4.36#E1) cancels both Matsubara factors in the numerator, leaving
$$
g(x)=x e^{-v(x)},\qquad v(x)=x/2+\sum_{j=3}^\infty\log(1+x^2/a_j^2).
$$
These series and their first two derivatives converge uniformly on compact intervals. Since $xv'(x)$ increases strictly from zero to infinity, the maximum is unique, at $0<x_*<2$. Also $g(x)\le xe^{-x/2}\le 2/e$.

As a function of $z=x^2$, $g(\sqrt z)$ is concave up to this maximum. Indeed its second derivative has the sign of $xg''-g'$, and
$$
g'-xg''=e^{-v}\big[1+xv'-(xv')^2+x^2v''\big]>0
$$
there, since $0\le xv'\le1$ and every logarithm has nonnegative second derivative in $x$ for $0\le x\le 2$. At the maximum the derivative in $z$ is zero. Continuing by the constant maximum therefore gives a concave majorant. Jensen proves the upper bound.


For $s\le x_*^2$ use one atom at $\sqrt s$. For $s>x_*^2$ use atoms at $x_*$ and $L>\sqrt s$, with mass $(s-x_*^2)/(L^2-x_*^2)$ at $L$, then let $L$ grow. The lower limit uses $0$ and $L$ with mass $s/L^2$ at $L$. Each probability measure converts back by $d\mu=B\,d\nu/w_2$. If zero-frequency atoms are excluded and $s>0$, one can take the low atom to zero from above and adjust the upper weight. These witnesses establish sharpness for the relaxed moments. They need not satisfy a known ultraviolet expansion or constraints on the rest of the two-variable spectral function.

## What the published central values imply, conditionally

With $A/T^4=0.0357$ and $B/T^4=0.0152$ from [Eq. (5.1)](https://arxiv.org/pdf/2610.01925#page=18), $s=(4\pi)^2(0.0357/0.0152-1)>4$. Thus the upper endpoint depends **only on $B$** at these central values. A convenient conservative expression is
$$
I/T^4\le (2/e)\,0.0152<0.0112,\qquad
f_a^2\Gamma_{\rm tot}/T^6<0.00090
$$
in the differential convention above. This is a plug-in illustration for the pure-glue study, not a confidence bound or a continuum prediction. In particular the quoted $B/T^4$ error is 0.0091. A simultaneous admissible region for $(A,B)$ should be intersected with positivity and the supremum taken over that region. An upper limit on $B$ alone suffices for the simpler $2/e$ inequality. A precise $A$ also gives its own one-moment bound by cancelling only the first factor, and can constrain $B$ through the joint uncertainty.

The lower endpoint remains zero for every feasible exact pair. The [next independent difference](axion-third.md) can change this qualitatively. This gives a criterion for what extra information would matter before investing in another set of gauge fields or higher-frequency measurements.
