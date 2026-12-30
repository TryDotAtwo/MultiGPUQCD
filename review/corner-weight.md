# How much weight variation is inevitable in the corner proposal?

[Review](README.md) · [Sampling and code path](holonomy-corner.md) · [What an ESS fraction can miss](missing-modes.md)

Consider **independent open plaquettes** at one stationary draw in two-dimensional pure SU($N$) Wilson theory, at fixed finite $\beta$. First imagine the exact conditional corner sampler. The residual importance weight is $W=\rho(Z)$, the commutator density evaluated on a product of plaquettes. Two distributions of $Z$ must be distinguished. The density $\rho$ describes a commutator of independent Haar matrices. The **proposal** on which we evaluate it is a random walk on the group. We derive benchmarks for this particular factorization. A different proposal can change them.

## Distribution before weighting

With the boundary holonomies fixed along the initial axes, the remaining corner is the ordered product of all plaquettes, up to conventions on orientation and conjugation. See [the two-toron construction, Eqs. (1)–(2)](https://arxiv.org/pdf/1403.1770#page=2) and [the holonomy reconstruction, Sec. III C](https://arxiv.org/pdf/2610.09147#page=15). Inversion or fixed conjugation preserves the central Wilson law. Write $f$ for its normalized one-plaquette density against Haar $H$. For area $A$ in plaquettes the product has density $f^{*A}$.

The continuous function $f$ is strictly positive. Let $m=\min f$ and $M=\max f$. Then $m\le f^{*A}\le M$ for all positive integer $A$. Splitting $f=m+(1-m)g$, where $g$ is a probability density if $m<1$, gives

$$
 \|f^{*A}-1\|_\infty\le (1-m)^{A-1}\|f-1\|_\infty.
$$

The constant part kills mean-zero functions under convolution and convolution with $g$ is a contraction. At $m=1$ the walk is already Haar. In particular integrability tests under Haar apply at every fixed finite coupling and positive area. Finite moments tend to their Haar limits. This argument has no uniform convergence rate in the continuum limit as $\beta$ grows.

## A closed benchmark for SU(3)

[Mulase and Penkava, Prop. 3.1](https://arxiv.org/pdf/math/0212012#page=14), and the [character expansion and dimensions, Eqs. (3.22)–(3.25)](https://arxiv.org/pdf/2610.09147#page=13) imply by orthogonality

$$
 E_H\rho=1,\qquad E_H\rho^2=\sum_\lambda d_\lambda^{-2}.
$$

Indeed integrating a representation matrix of $XYX^\dagger Y^\dagger$ first over $X$ replaces $XYX^\dagger$ in that representation by $\chi_\lambda(Y)I/d_\lambda$. The expectation of the character is then $1/d_\lambda$. The coefficients are square summable in the cases below. This is a Witten zeta value, related to the [Bernoulli-series treatment of Baldoni, Boysal and Vergne](https://oa.tib.eu/renate/bitstreams/9b765e42-4d0b-47f5-a702-5aadf82acfef/download).

For SU(2), $d=1,2,\ldots$ gives the large-area population ESS fraction $6/\pi^2$ quoted in [the paper's conclusions](https://arxiv.org/pdf/2610.09147#page=20). For SU(3), $d=pq(p+q)/2$ with $p,q\ge1$. An elementary evaluation uses the absolutely convergent series on $[0,1]$

$$
 B(x)=\sum_{n\ne0}\frac{e^{2\pi i n x}}{n^2}=2\pi^2(x^2-x+1/6).
$$

The coefficients follow by integrating twice by parts. The constant term of $B^3$ groups triples with two indices of the same sign and one opposite, giving

$$
 6\sum_{p,q\ge1}\frac1{p^2q^2(p+q)^2}
 =\int_0^1 B(x)^3\,dx=\frac{2\pi^6}{945}.
$$

Thus $E_H\rho^2=4\pi^6/2835$ and the ideal limiting ESS fraction is **$2835/(4\pi^6)$, about 0.737**.

For a conditional proposal with full target support, $E[w\mid Z]=1$. Consequently

$$
 E[W^2]=E[\rho^2]+E[\rho^2\operatorname{Var}(w\mid Z)].
$$

The ideal fraction bounds the corresponding **population** fraction from above for a fixed plaquette proposal at the same area. A conditional ESS near one at typical $Z$ does not bound the second term near the singularity. A finite sample fraction of 0.747 at $32^2$ does not contradict the ideal infinite-area value. The plaquette-product law, empirical fluctuation and conditional sampler all differ from the ideal limiting calculation.

## Why the estimated ESS itself is noisy

Under Haar the radial volume near the identity of a compact group of dimension $d$ scales as $r^{d-1}dr$, for $r$ the norm of a small logarithm. Use [Eqs. (3.23), (3.31)](https://arxiv.org/pdf/2610.09147#page=14).

* SU(2) has $d=3$ and $\rho=(\pi-\theta)/(2\sin\theta)$ of order $r^{-1}$. Thus $P(\rho>x)$ is of order $x^{-3}$.
* SU(3) has $d=8$. Apart from a null set, take signed eigenangles $u,v,-u-v$ with $u,v>0$, reversing all signs if necessary. In the formula with angles in $[0,2\pi)$, two gaps approach $2\pi$ with deficits $2u+v$ and $u+2v$. Both are comparable to $r$ even when one positive angle is very small. The remaining factor stays bounded above and below. Hence $\rho$ is of order $r^{-2}$ and $P(\rho>x)$ of order $x^{-4}$.

The density stays bounded away from this neighborhood. Thus positive moments exist exactly below orders 3 and 4 respectively, also under the finite-area proposal above. In both cases the ideal weight has finite variance but **its square has infinite variance**. The usual independent-sample finite-variance error propagation for the denominator of a measured ESS fraction fails. This does not imply infinite variance of a bounded weighted loop. Under independent draws its self-normalized central limit coefficient is finite for the ideal weight. For a learned conditional sampler that conclusion needs the corresponding weighted second moment. Serial dependence requires additional covariance control.

This distinction matters in reductions across devices. Global sums of $W$, $W^2$ and $WO$ can be formed from shards with a common log-weight shift. Averaging shard ESS fractions or using their apparent stability to stop can discard precisely the rare terms dominating the denominator.
