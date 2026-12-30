# What a third independent light-cone difference would resolve

[Review](README.md) · [Measurement path](axion-moments.md) · [Normalization](axion-normalization.md) · [Two-moment upper bound](axion-bound.md)

For exact positive light-cone spectral measures, the first two Matsubara differences can give a nontrivial upper limit and still leave zero as the infimum of total production. A third difference gives a sharp **positive lower bound** except for a zero-frequency degeneracy. This is a proposal derived from the spectral kernels. No third-difference measurement is assumed.

## Which combination of Euclidean data?

Write $H_j=H_E(2\pi jT)$, $x=\omega/T$, $a_j=2\pi j$, $w_m(x)=\prod_{j=1}^m(1+x^2/a_j^2)^{-1}$, and $d\mu=-\sigma(\omega,\omega)d\omega/(\pi\omega)$. The first two rows are [Eqs. (2.14)–(2.15)](https://arxiv.org/pdf/2610.01925#page=7). The third and subsequent rows follow by partial fractions.
$$
\begin{aligned}
A&=-H_0+H_1=\int w_1\,d\mu,\\
B&=-H_0+\tfrac43 H_1-\tfrac13 H_2=\int w_2\,d\mu,\\
C&=-H_0+\tfrac32 H_1-\tfrac35 H_2+\tfrac1{10}H_3=\int w_3\,d\mu.
\end{aligned}
$$
More generally $\int w_m\,d\mu=-\sum_{j=0}^m c_j H_j$, with $c_0=1$ and
$$
c_j=2(-1)^j\frac{(m!)^2}{(m-j)!(m+j)!},\qquad 1\le j\le m .
$$
Indeed $w_m=\sum c_j x^2/(x^2+a_j^2)$, with the $j=0$ term taken as the constant one. The coefficient at $j>0$ is $-\prod_{k\ne j,\,1\le k\le m} k^2/(k^2-j^2)$ by residues in $x^2$. Factoring $k^2-j^2$ gives the displayed coefficient. The residual polynomial is bounded at infinity and zero at zero. Thus the combination cancels the constant high-energy term and all inverse even powers through $x^{-2(m-1)}$. Use a common regulator and the same contact prescription throughout. Individually divergent integrals cannot be assigned unrelated finite parts.


## A sharp lower endpoint from two quantities free of the static term

Let $z=x^2$, $d\lambda=w_3\,d\mu$. Its mass is $C$ and its first two moments are
$$
U=\int z\,d\lambda=a_3^2(B-C),\qquad
V=\int z^2\,d\lambda=a_2^2 a_3^2(A-C)-(a_2^2+a_3^2)U .
$$
These follow by expanding $w_2/w_3$ and $w_1/w_3$. In particular both $U$ and $V$ cancel $H_0$. For instance $B-C=-H_1/6+4H_2/15-H_3/10$. A common additive shift in all the $H_j$ also cancels. This does not dispose of arbitrary frequency-dependent contact terms.

Feasible data obey $U^2\le CV$ by Cauchy–Schwarz. When $U>0$ put $m=V/U>0$ and
$$
g_3(x)=\frac{x^2}{(e^x-1)w_3(x)},\qquad
h(z)=\frac{g_3(\sqrt z)}{z}
=\frac{e^{-\sqrt z/2}}{\sqrt z}
\prod_{j=4}^\infty (1+z/a_j^2)^{-1}.
$$
The last identity follows from the [infinite product for $\sinh$](https://dlmf.nist.gov/4.36#E1). On $z>0$, $\log h$ is a sum of convex functions $-\sqrt z/2$, $-\log z/2$ and $-\log(1+z/a_j^2)$. The product converges to a positive value there and $h$ is strictly convex and decreasing.

The probability measure $z\,d\lambda/U$ has no atom at zero and has mean $m$. Jensen therefore gives
$$
I=\int g_3(\sqrt z)\,d\lambda\ \ge\ U h(V/U)
=\frac{U^2}{V}g_3\!\left(\sqrt{V/U}\right)>0 .
$$
A measure $\lambda$ with mass $U^2/V$ at $z=V/U$ and remaining mass $C-U^2/V$ at zero attains the bound. It gives the required $A,B,C$ after division by $w_3$. For $U=0$ a feasible measure is supported at zero, forcing $V=0$ and $I=0$. For positive $U$ the lower bound requires only $U,V$. Even if the static term cannot be measured reliably, the three nonstatic modes can in principle determine this lower endpoint.


## A check that can be applied before a new run

With only $A,B$ known and $0<B<A$, Jensen applied to $w_3/w_2$ under $w_2\,d\mu/B$ gives
$$
\frac{B^2}{B+(a_2^2/a_3^2)(A-B)}\le C<B .
$$
The lower value is obtained by a single frequency. The upper limit is approached by mass at zero and a vanishing fraction at arbitrarily high $x$ in the normalized $w_2$ measure. Thus even exact $A,B$ allow $U$ to approach zero. For $A=B$ the solution is concentrated at zero. The new measurement needs to resolve the **gap** $B-C$, not merely a nonzero value of $C$.

For errors it is often simpler to use the simultaneous linear lower bounds, valid at every chosen $s>0$,
$$
I\ge [h(s)-s h'(s)]U+h'(s)V.
$$
They follow from a tangent to $h$ integrated against $z\,d\lambda$. Taking the best tangent for exact data recovers the sharp result. With a joint ellipsoid on $H_1,H_2,H_3$, subtract the support radius in the corresponding direction as in [the thermal bounds](thermal-quadrature.md). If all admissible data include the possibility of an arbitrarily small $U$ with positive $V$, there need be no positive uniform lower bound. Even a formal positive lower bound may be too small to affect a physical decision. The third frequency has a rapidly growing spatial weight, while the [existing study](axion-moments.md) already has difficulty resolving the second. This is a test of potential value, not a recommendation to generate new configurations unconditionally.

A different source of information can suffice. If an independent ultraviolet argument bounds $\int_{x>R}x^2 w_2\,d\mu\le D$, then the first two differences imply
$$
I\ge \frac{g_2(R)}{R^2}\max\{0,a_2^2(A-B)-D\},
\qquad g_2(x)=\frac{x^2}{(e^x-1)w_2(x)} .
$$
Indeed $g_2(x)/x^2$ decreases by the same product argument. A perturbative central estimate without a controlled remainder is not such a bound. If this route settles the needed accuracy, there is no statistical reason to insist on resolving $H_3$ for the same purpose.
