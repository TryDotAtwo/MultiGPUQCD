# A Wilson loop need not pay for a complete periodic configuration

[Review](README.md) · [Conditional corner](holonomy-corner.md) · [Weight moments](corner-weight.md)

In two-dimensional pure SU($N$), the periodic Wilson law has a direct representation in independent open plaquettes times a commutator density. [Kiskis, Narayanan and Sigdel, Eqs. (19)–(27)](https://arxiv.org/pdf/1403.1770#page=6) integrate the two torons and then the plaquettes exterior to a Wilson loop. For a rectangular loop they go further and sum the remaining integrals using representation multiplicities. Thus an exactly solvable benchmark already exists. Here we extract a way to decide how much of a field to generate for a **partially integrated** observable and bound the residual weight noise.

## First remove the conditional sampler

Write $P_1,\ldots,P_A$ for ordered, independently drawn plaquettes in the toron representation, each with central inversion-symmetric probability density $f$ relative to normalized Haar. With $Z$ their ordered product, the periodic marginal is proportional to $\rho(Z)\prod f(P_j)$. A traced contractible rectangle in the plaquette frame of Eq. (23) is a character of its ordered interior product. Neither it nor the weight requires realizing a conditional pair of torons. An observable originally defined at another origin can use translation invariance for its **expectation**. Joint correlations and translation averages require respecting the entire common support.

The omission is a conditional expectation. If a learned corner proposal has weight $w$ with $E(w\mid P)=1$, conditioning $w\rho(Z)(O-\mu)$ on all plaquettes removes its conditional variance for any such $O$. A winding observable depending on the torons cannot simply drop them. The two perpendicular Polyakov loops in [the same paper](https://arxiv.org/pdf/1403.1770#page=3) illustrate the difference.

## Then integrate spare plaquettes

Let $k$ factors be absent from the chosen observable. They need not occupy adjacent positions. Let $B$ be the product of the retained factors in their original order, and define $a_\lambda=\int f(P)\chi_\lambda(P)\,dP/d_\lambda$. Centrality gives $\int f(P)D_\lambda(P)\,dP=a_\lambda I$ by Schur's lemma. Inversion symmetry makes $a_\lambda$ real. The weight conditional on the retained variables is

$$
 W_k(B)=\sum_\lambda a_\lambda^k\frac{\chi_\lambda(B)}{d_\lambda},
 \qquad E W_k=D_A=\sum_\lambda a_\lambda^A .
$$

An omitted factor simply contributes its scalar expectation between fixed matrices. Equivalently $W_k$ is a convolution of $\rho$ with the $k$-step walk. For $k=0$ the expansion is interpreted in $L^2$ and the density is evaluated almost everywhere. Each omission integrates an independent proposal factor. Substituting a neural approximation to $f$ without accounting for its error would invalidate the result.

With independent outer draws and finite second moments, replacing the full weight by $W_k$ cannot increase the central limit variance of the ratio estimator because

$$
 D_A^2\sigma^2_{\rm full}
 = D_A^2\sigma^2_k
 + E\!\left[(O-\mu)^2\operatorname{Var}(\rho(Z)\mid P_{\rm retained})\right].
$$

This is exact for real $O$. For complex observables use the covariance matrix of their components. With a Markov sequence the time correlations can change and need their own evaluation.

## One omission already regularizes all moments

Let $m=\min f>0$, $M=\max f<\infty$. Since $\rho$ is a probability density, $m\le W_k\le M$ for every $k\ge1$. Thus a single analytic integration changes the [infinite fourth moment](corner-weight.md) into a bounded weight, at any fixed finite Wilson coupling. This is a statement about the true integral. Monte Carlo evaluation of that integral with the original singular integrand can restore the same tail.

For at least one retained factor the distribution of $B$ is bounded between $m$ and $M$ against Haar. By minimizing the squared difference to a constant, then using character orthogonality, one obtains

$$
 m S_k\le \operatorname{Var}(W_k)\le M S_k,\qquad
 S_k=\sum_{\lambda\ne0}\frac{|a_\lambda|^{2k}}{d_\lambda^2}
 \le(1-m)^{2k} S_0 .
$$

The last inequality uses the zero Haar mean of each nontrivial character and $|\chi_\lambda|\le d_\lambda$. The corresponding population ESS fraction is $D_A^2/(D_A^2+\operatorname{Var}(W_k))$. With no retained factors the whole weight is the constant $D_A$.

### Can the weight be omitted at a specified tolerance?

Since $D_A\ge m$, Cauchy–Schwarz bounds the difference from an unweighted open-plaquette expectation by

$$
 |E_{\rm periodic} O-E_{\rm open}O|
 \le \frac{\operatorname{sd}_{\rm open}(O)\sqrt{M S_k}}{D_A}.
$$

Only a bound below an allocated systematic error can justify an approximation on this basis. In particular the rule does not simply use a large lattice as a proxy. At weak coupling the crude $m$ can be tiny. If the representation sum is evaluated numerically, keeping a set $\mathcal L$ gives a uniform absolute weight error at most $\sum_{\lambda\notin\mathcal L}|a_\lambda|^k$. For $k\ge1$ Cauchy–Schwarz bounds it by

$$
 \left(\sum_{\lambda\notin\mathcal L}d_\lambda^2|a_\lambda|^2\right)^{1/2}
 \left(\sum_{\lambda\notin\mathcal L}d_\lambda^{-2}\right)^{1/2}.
$$

The two totals are $\int f^2$ and $E_H\rho^2$ by Parseval. For a normalized Wilson law the first is the one-plaquette partition function at $2\beta$ divided by its square at $\beta$. If a uniform bound $\delta<D_A$ holds, the normalized observable error is at most $\delta\sup|O-\mu|/(D_A-\delta)$. Numerical quadrature and floating-point errors need their own allowance.

## Planning consequence

For an analytically available loop, use the exact expression directly. For a more complicated function of retained plaquettes, compare evaluating $W_k$ with transporting all plaquettes, reconstructing complete fields and measuring on those fields. Less generated state can be offset by the number of characters needed or by lost opportunities to share a field between observables. The construction does not extend to an arbitrary higher-dimensional gauge action merely by counting exterior plaquettes. Its key input is an actual independent-factor representation.
