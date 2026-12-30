# Exact sector transport with scalar reductions

[Review](README.md) · [Sector sampling evidence](sector-sampling.md) · [A wrapped-orbit alternative](flux-orbits.md) · [Variance and rare weights](flux-variance.md)

[Singha et al., Eqs. (5)–(6)](https://arxiv.org/pdf/2609.07781#page=3) identify the missing region when a uniform plaquette shift would cross a branch cut. Is there a bijection of the **whole** source and target sectors that still uses that cheap shift on smooth configurations? For periodic two-dimensional compact U(1) plaquettes the answer is yes, up to null boundaries. The construction below needs a pair of extrema for a selected sector. There is no wrapped-branch histogram and no training. The determinant is generally nontrivial.

This is a mathematical proposal for this model. No claim of priority or GPU timing is made. The corresponding Wilson weight has a [controlled second moment on a line of constant physics](flux-variance.md).

## Center each slice

With $V$ plaquettes take the open sectors
$$
D_q=\{y\in(-\pi,\pi)^V:\sum_j y_j=2\pi q\},\qquad |q|<V/2,\qquad q\in\mathbb Z.
$$
Ignore null facets for absolutely continuous measures. Set $c=2\pi q/V$, $H=\{x:\sum x_j=0\}$, $d=V-1$. Translation by $c\mathbf1$ identifies the target with a convex body in $H$. Both sectors inherit the same multiple of $d$-dimensional Euclidean measure from the constrained Haar measure.

Along a unit direction $u\in H$ let $R_0$ and $R_q$ be the radii of the source and the centered target. Both signs occur among the components. With $M=\max u_j$, $N=-\min u_j$,

$$
 R_0=\min(\pi/M,\pi/N),\qquad
 R_q=\min((\pi-c)/M,(\pi+c)/N).
$$

The ratio $g=R_q/R_0$ lies in $[1-a,1+a]$, $a=|c|/\pi<1$. Mapping every radius to $g$ times itself is already a bijection. It unnecessarily changes smooth fields. To retain the original translation there, use the following piecewise linear radial map.

## A symmetric inner region and an exact outer correction

Use the unit ball of the **sum of the two gauges** as a common interior. Its radius $b=(R_0^{-1}+R_q^{-1})^{-1}$ is below both radii, symmetric under exchange and homogeneous in the two lengths. Equivalently this is the point where the fractional distances used on the two rays sum to one. Other shared interiors are possible. This one gives a simple square for the slope and a uniform bound on the Jacobian.

For $x=r u\in D_0$, set
$$
 f_q(x)=c\mathbf1+s u,\qquad
 s=\begin{cases}
 r,&0\le r\le b,\\
 b+g^2(r-b),&b<r<R_0.
 \end{cases}
$$
Map zero to the target center. Indeed $(R_q-b)/(R_0-b)=g^2$. Each ray maps continuously and strictly increasingly onto its entire target ray. The inverse subtracts the center and interchanges the two radii. Polar volume on $H$ gives
$$
 J_q=(s/r)^{d-1}\partial_r s.
$$
The direction is unchanged, so angular derivatives make no additional factor. Ties and the interface are handled by continuity of the map and an almost-everywhere Jacobian. In the interior $J_q=1$. In the outer region $s/r$ is between 1 and $g$, hence $(1-a)^{d+1}\le J_q\le(1+a)^{d+1}$. For a fixed charge these bounds stay finite and away from zero along large volumes.

## No normalization of the direction is needed in code

For nonzero $x$ form
$$
 p=\max(\max_j x_j,-\min_j x_j)/\pi,\qquad
 h=\max\left(\frac{\max_j x_j}{\pi-c},\frac{-\min_j x_j}{\pi+c}\right).
$$
These are $r/R_0$ and $r/R_q$. Use the plain shift for $p+h\le1$, including zero. Otherwise set $g=p/h$ and
$$
 \lambda=1+(g^2-1)(1-1/(p+h)),\qquad
 f_q(x)=c\mathbf1+\lambda x,\qquad
 \log J_q=(d-1)\log\lambda+2\log g .
$$
The decisions depend on the same two extrema for **every** requested charge. No geometry is selected by a lattice-size threshold. For numerical work one needs accurate log increments near one, consistent extrema, charge and branch conventions, and a bound on summation error when the update is small.

Let $S(x)=\beta\sum_j(1-\cos x_j)$ and use exact zero-sector equilibrium. For a sector integral $Z_q$ and observable $O$,

$$
 W_q(x)=J_q(x)\exp[S(x)-S(f_q(x))],\quad
 \frac{Z_q}{Z_0}=\mathbb E_0 W_q,\quad
 \frac{Z_q\langle O\rangle_q}{Z_0}=\mathbb E_0[W_q O(f_q(x))].
$$

For a learned reference with known density the usual source correction must also be included. A single shift is not a prescription for sector probabilities. Ratios of estimates have finite-sample effects. If only some charges are used, the omitted contribution to the actual observable must be bounded. No such truncation is needed in the identity.

For all requested charges in the interior, reduce $C=\sum_j\cos x_j$, $T=\sum_j\sin x_j$ alongside the extrema. Then
$$
 \log W_q=-\beta[(1-\cos c) C+\sin c\,T].
$$
The common data suffice for both signs, including the paired average $\exp[-\beta(1-\cos c)C]\cosh(\beta\sin c\,T)$. The two summands are correlated. For any exterior case the new action must use $\lambda x$ and the true determinant above. One extra local pass and scalar reduction per affected charge suffice, with batching possible. This is a cost of the weights. General observables can require reconstructed fields or much more work. A useful stable evaluation uses $1-\cos c=2\sin^2(c/2)$ and $\sum(\sin x_j-x_j)$ for $T$ when the zero-sum constraint is enforced.

Compared with [enumerating wrapped orbits](flux-orbits.md), this covers any one sector without a distributed histogram. The orbit method covers every charge in linear work even on rough fields. Here an extensive list of exterior cases could require quadratic work. The best choice depends on which sector integrals are needed, the measured rate of exterior cases and the interconnect.

The map uses linear sector slices of an Abelian plaquette torus. Neither the determinant cost of a dynamical calculation nor four-dimensional non-Abelian Bianchi constraints are resolved by it.
