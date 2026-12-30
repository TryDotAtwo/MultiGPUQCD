# How far can transport layers see, and how much of a propagator is out of reach?

[Review](README.md) · [Learned preconditioners](learned-preconditioners.md) · [The inverse-residual metric](gmres-bound.md) · [Multilevel pion measurements](multilevel-measurements.md)

[Pfahler et al., Eqs. (7)–(8)](https://arxiv.org/pdf/2602.23840#page=4) compare single hops with signed straight paths of power-of-two length through half an axis. There are two different questions. Can any path connect a source and destination? How much of the inverse is on pairs the model cannot connect? One can answer the first exactly before training and sometimes bound the second using existing physics measurements.

## A sharp count for the reported shapes

Assume each transport layer lets each feature stay put or follow **one** available path, with site-local mixing between layers. Count layers that can move input spinors. Gauge-dependent coefficients may use the whole gauge field but cannot provide a remote source spinor. Pooling, global residual operations, attention across positions or a coarse solve change the graph.

On a periodic axis of length $2^m$, the dyadic graph is a recursive circulant. See [Park and Chwa on its routing and diameter](https://doi.org/10.1016/S0304-3975(00)00176-6). Let $d_m(t)$ be the least number of signed powers of two summing to displacement $t$ modulo $2^m$. With $d_0=0$,
$$
 d_m(2u)=d_{m-1}(u),\qquad
 d_m(2u+1)=1+\min(d_{m-1}(u),d_{m-1}(u+1)).
$$
Two unit moves can be cancelled or merged. After retaining the single unit required by odd parity, divide all remaining moves by two. Conversely every smaller path lifts.

The diameter is exactly $\lceil m/2\rceil$. For $m\ge2$, one of the two quotients for an odd displacement is even. This gives the upper recurrence $D_m\le\max(D_{m-1},1+D_{m-2})$. For a matching witness choose a maximizing $v$ at level $m-2$ and use $4v+1$. At level $m-1$ the distances of $2v$ and $2v+1$ are respectively $D_{m-2}$ and at least $D_{m-2}$, since distances at neighboring residues differ by at most one. The base diameters are zero and one.

Axes add because a move changes only one coordinate. Unit paths instead give diameter $\sum_\mu\lfloor L_\mu/2\rfloor$.

| Shape | Single hops | Dyadic paths | Consequence |
|---|---:|---:|---|
| $8^3\times16$ | 20 | 8 | Eight dyadic transport layers permit all source–sink pairs. |
| $16^3\times32$ | 40 | 9 | Eight still miss some pairs. Twelve and sixteen allow full reach. |

The reported weakness of even the deeper models on some large fields therefore cannot be explained just by disconnected pairs. The count is a necessary support condition. It guarantees neither sufficient hidden width nor the right coefficients, conditioning or Krylov convergence. For general extents and allowed paths use distances on the actual quotient graph, with the actual boundary conditions. If path sets change by layer, propagate the set of reachable displacements in order.

## A physical measure of unreachable weight

For an invertible Dirac matrix let $S=D^{-1}$ and let $M$ be a **linear** approximation in the input spinor on a fixed gauge field. With support restricted to reachable pairs $\mathcal R$,
$$
 \|S-M\|_F^2\ \ge\ \sum_{(x,y)\notin\mathcal R}\operatorname{tr} S(x,y)S(x,y)^\dagger .
$$
This is sharp among unrestricted matrices with that sparsity, by copying $S$ on the allowed entries. An equivariant network need not attain it. For degenerate flavors with $\gamma_5$-Hermiticity, each summand is precisely the positive contraction in the connected local flavor-nonsinglet pseudoscalar correlator, with the overall Wick sign removed. Compare [Cè, Giusti and Schaefer, Eqs. (5.4)–(5.5)](https://arxiv.org/pdf/1601.04587#page=10). The inequality survives averaging with nonnegative gauge weights. No exponential mass fit is required.

Suppose only one-axis projections of this contraction were retained. Normalize the positive weights over pairs to sum to one. Use the same source set and normalization in all projections. Put $d_\mu=d_{m_\mu}(x_\mu-y_\mu)$ for the dyadic example, $D_{\max}=\sum_\mu\max d_\mu$ and $r$ the depth. The omitted fraction obeys, for $r<D_{\max}$,
$$
 \Pr\!\left(\sum_\mu d_\mu>r\right)
 \ge\max\left\{\max_\mu\Pr(d_\mu>r),\
 \frac{\sum_\mu\mathbb E d_\mu-r}{D_{\max}-r},\ 0\right\}.
$$
The first term uses containment and the second bounds the sum by $r$ inside and $D_{\max}$ outside. These probabilities describe normalized propagator power. They are not assumed independent axis distributions. If only the time projection exists, its own tail still works. If all axis marginals exist, a sharp lower bound given just those marginals follows from minimizing mass on $\sum d_\mu>r$ over nonnegative joint tables with those marginals. A feasible additive dual minorant of the indicator already gives a valid lower bound.

For an ensemble use the ratio of **sums** of weights to bound the fractional error in ensemble-averaged squared norm. Use unsmeared compatible sources and retain contact terms. A subtracted, smeared, fit-window-only, noisy sign-indefinite or differently normalized correlator does not automatically define the required marginals. Error bounds on empirical marginals must propagate into any exclusion of a candidate.

The score $\|MD-I\|_F$ differs from inverse error. A per-field bound follows by multiplying the squared tail by $\sigma_{\min}(D)^2$, since $MD-I=(M-S)D$. It can be weak near criticality. A communication-local smoother inside a global solve has no obligation to approximate all entries of $S$ by itself. The test is useful only if its metric and the role of the model match.

## What the graph omits

Half-circumference paths in opposite directions end at the same site, but their ordered gauge products can differ by a winding holonomy. With both paths required and products available at the receiver, the **input** can be shared. Dropping either transport is generally incorrect. Different lengths may skip neighboring ranks entirely. One can trade long endpoint messages and cached path products against staged nearest-neighbor exchanges. Measure the time and memory for the required set of directions, including the lifetime of any reused gauge products. A smaller number of transport layers alone prices none of these choices.
