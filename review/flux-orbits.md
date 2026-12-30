# An exact full-orbit correction from a zero-charge reference

[Review](README.md) · [The sector-mixture experiment and its approximations](sector-sampling.md) · [A different orbit in finite-density QCD](center-orbits.md)

[Singha et al., Eqs. (5)–(6)](https://arxiv.org/pdf/2609.07781#page=3) use a uniform plaquette shift away from the branch cut. [The instanton construction](https://arxiv.org/pdf/2112.05188#page=4) gives its link-space origin. Here is a different use of those shifts. Let angles wrap freely, measure the resulting charge, and compensate exactly for multiple zero-charge representatives. This is a derivation for periodic **2D compact U(1)** in plaquette variables, without a claim of priority, implementation or measured speed.

## Every orbit meets the reference sector

Write $t_j=\phi_j/(2\pi)\in[-1/2,1/2)$, with $\sum_{j=1}^V t_j\in\mathbb Z$. Use normalized Haar measure $\mu$ on this constrained torus. Let $T_k$ add $k/V$ to every component and wrap back to the principal interval. This is a Haar-preserving action of the cyclic group of order $V$. Set $Q_k=\sum_j (T_k t)_j$.

* Each component visits one point per half-open interval of width $1/V$, equally spaced. Its average lies in $[-1/(2V),1/(2V))$. Thus the average of the integer $Q_k$ lies in $[-1/2,1/2)$.
* Cyclically, $Q_{k+1}=Q_k+1-c_{k+1}$ where $c_{k+1}$ counts the components wrapping at that step. An upward move is at most one.
* With no zero, the average would require both negative and positive integers. A cyclic walk from the former to the latter cannot skip zero. Therefore $m(t)=\#\{k:Q_k=0\}\ge1$.

The multiplicity is constant on an orbit but varies between orbits. For $V=4$ and zero-sum coordinates strictly between $-1/4$ and $1/4$, all nonzero, $Q_1=1$, $Q_3=-1$, and $Q_2$ equals two minus the number of positive coordinates. Two positives give $m=2$ and three positives give $m=1$. Both cases occupy sets of positive measure. Counting every preimage equally without compensation can change the target even at infinite sample size.

## A single density evaluation, or none for a restricted equilibrium chain

Let $D=\{Q=0\}$ and let $r$ be a density on $D$ relative to $\mu$, positive almost everywhere there. For any integrable $F$,

$$
\mathbb E_{t\sim r}\,
\frac{\sum_{k=0}^{V-1}F(T_k t)}{m(t) r(t)}
=\int F(y)\,d\mu(y).
$$

Change variables $y=T_k t$ in each summand. The sum of the indicators of $T_{-k}y\in D$ is $m(y)$, proving the identity. Taking $F=e^{-S}O$ and $F=e^{-S}$ gives a consistent ratio estimator. An unknown **common** normalization of the reference cancels. Unnormalized integral estimates require that normalization. A proof of positive density or an equivalent coverage condition is essential.

A useful variant defines $H_F(t)=\sum_k F(T_k t)$ and $B_r(t)=\sum_{k:Q_k=0}r(T_k t)$. Conditional on the orbit under $r$, the representative has probabilities proportional to its density. Averaging the preceding estimator over this choice gives $H_F/B_r$. For independent draws this cannot increase the variance of any linear combination with finite second moment, including the centered influence of the ratio. It may require several density evaluations.

For an equilibrated reference with density proportional to $a(t)=e^{-S(t)}$ on $D$, form

$$
B_0=\sum_{k:Q_k=0}a(T_k t),\qquad
\langle O\rangle =
\frac{\mathbb E_D[H_{aO}/B_0]}{\mathbb E_D[H_a/B_0]} .
$$

Here $\mathbb E_D$ is the conditional target expectation. No learned density or sector partition function is needed. A chain stuck somewhere inside $D$ is insufficient. Its time correlations affect the ratio error, and improved one-draw variance alone need not reduce integrated variance. Orbits with tiny $B_0/H_a$ can dominate. This identity solves support, not overlap.

## Parallel cost and an alternative kernel

For the pure Wilson action, remove a common constant and compute $C=\sum_j e^{2\pi i t_j}$ once. All log weights are $\beta\,\mathrm{Re}(C e^{2\pi i k/V})$. Each coordinate wraps once in $V$ steps at index $\lceil V(1/2-t_j)\rceil$ between 1 and $V$. A histogram of those indices and an inclusive scan give every $Q_k$ from $Q_0$. Thus all charge moments and all sector sums cost $O(V)$ work, with $O(V)$ counters and no $V$-fold field expansion. Accumulate positive sums with a common log scale and handle a small reference denominator separately. A computed angle crossing the wrong bin can change an integer charge. An implementation needs a consistent half-open convention, sufficient precision near boundaries and checks of the constraint.

With whole configurations per worker this is local work followed by reductions of sample statistics. With a split volume the phasor needs a small reduction, but the histogram can cost a full $V$-counter reduction. Distributed bins instead route counts to owners, perform a prefix across partitions and reduce moment sums. Their relative cost depends on skew, topology and live buffers. Counting just the two real phasor sums misses the charge calculation.

For an unrestricted equilibrium chain, sampling a single $k$ with probability $a(T_k t)/H_a(t)$ gives an exact conditional heat bath on the orbit. This kernel preserves the target and cannot change the orbit. It must be composed with updates that explore other orbits. For measurements at equilibrium the conditional mean $H_{aO}/H_a$ is another option. Using this last mean alone on zero-sector draws would incorrectly weight orbits by $B_0$.

This proof uses the single global plaquette constraint. Link observables may need the two additional holonomies. Dynamical determinants do not reduce to a phasor, and arbitrary SU(3) plaquettes on a 4D lattice do not satisfy this cyclic argument. The transferable question is whether an explicit family of measure-preserving transformations covers the required states and whether preimage weights can be evaluated for less than the cost of resolving the rare observable directly.
