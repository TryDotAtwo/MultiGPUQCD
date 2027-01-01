# How many inversions does the observable require?

**Exploratory mathematical appendix.** These deductions use a specified information model. They are separate from the published benchmarks in the review.

[Library design](library.md) · [Full source recovery](symmetry-solves.md) · [Distillation](distillation.md) · [Two-sided trace chains](taylor-cuts.md)

A request for matrix elements can be much smaller than a request for columns. The difference can survive batching, change the preferred direction of an inversion, or disappear when a single output is added. Here are exact counts in a specified information model. They suggest candidates for MultiGPUQCD. They are **not bounds on every algorithm for an explicit sparse Dirac matrix**.

## Count the columns that have to be learned

Let $X:\mathbb C^n\to\mathbb C^m$ be a propagator or a projection of one. For example $X=C^\dagger D^{-1}B$ with known source and sink maps. Count one query for $Xv$ or $X^\dagger u$. These can use a solve with $D$ on $Bv$ or $D^\dagger$ on $Cu$ followed by projection. Count individual right hand sides in a block. Ask for all complex scalars

$$f_j=\operatorname{tr}(M_j^\dagger X)$$

with fixed $m\times n$ coefficients. Assume exact arithmetic, full freedom to form linear combinations of inputs, and a guarantee for every $X$ in a nonempty open set of complex matrices. No prior identity of $X$ is being used yet.

Let $V$ and $U$ be the forward and adjoint query spaces and $P,Q$ their orthogonal projectors respectively. The observed data determine

$$X_0=XP+QX(I-P),\qquad X-X_0=(I-Q)X(I-P).$$

The two terms in $X_0$ count the intersection once. All requests are determined **if and only if**

$$(I-Q)M_j(I-P)=0\quad\text{for every }j.$$

For necessity perturb $X$ by a small multiple of a nonzero missing coefficient block. No query changes and the corresponding output changes by a multiple of its squared Frobenius norm. This also proves the lower bound for adaptive exact queries. Fix a completed execution at an interior point. The perturbed input gives precisely the same answers along its path, forcing the same choices. Sufficiency follows by pairing the coefficients with $X_0$.

Define $\mathcal M(W)=\operatorname{span}_j M_j W$. For $W=V^\perp$ one needs exactly $U\supseteq\mathcal M(W)$. Consequently the optimal count is

$$k_*=\min_W\{n-\dim W+\dim\mathcal M(W)\}.$$

For unequal *constant* costs multiply the first term by the cost of a forward column and the second by that of an adjoint column. Under direction-dependent setup, block-size performance, memory pressure and communication these counts form inputs to a wider decision. They do not order wall times by themselves.

**Computable prior art.** In the square case the count is precisely the shrunk-subspace expression for noncommutative rank of the coefficient space. [Ivanyos, Qiao and Subrahmanyam, §1](https://arxiv.org/pdf/1512.03531#page=2) give this formulation and [their constructive theorem](https://arxiv.org/pdf/1512.03531#page=6) supplies witnesses under its field assumptions. Padding rectangular coefficients by zero rows leaves all image dimensions unchanged. Padding by zero columns adds free kernel dimensions and increases $n$ and the maximum deficiency equally. The optimization uses the span of the **requested coefficients**, not the noncommutative rank of the Dirac stencil.

There is a short independent lower certificate. For any matrices $T_j$ of size $d$,

$$\operatorname{rank}\left(\sum_j M_j\otimes T_j\right)\le d(\dim U+\dim V).$$

Indeed split each $M_j=M_jP+QM_j(I-P)$ and bound the first sum by its input dimension and the second by its output dimension. An explicit spanning construction and a matching rank witness finish the count. Start with a single matrix or a matching where possible. A full symbolic algorithm on lattice-sized dense matrices would defeat the purpose.

**Reuse.** If some forward and adjoint vectors are already known, restrict every coefficient to the missing rectangle first and solve the same problem there. Orthogonalizing the next query against known data loses nothing. A stored projection or a coarse guess is not a full column. If residuals are finite, propagate the error of the reused block too.

## What changes with Hermiticity?

If $D^\dagger=JDJ$ for a known Hermitian involution $J$, then $H=JD$ is Hermitian and $D^{-1}=H^{-1}J$. Transport the $J$ into the requests first. An adjoint relation that exchanges two different flavours needs both in the representation. Under nonunitary coordinates use the [right metric](distance-metric.md).

For an unknown Hermitian $X$, one queried subspace $U$ reveals its rows and columns. Write $R=I-Q$ for the complementary projector. Replace complex outputs by their Hermitian real and imaginary coefficients $A_j$. The optimal number is

$$n-\max\{\dim W\colon P_W A_j P_W=0\ \text{for every }j\}.$$

Indeed every Hermitian perturbation $R\Delta R$ is invisible and the nonzero missing block of a Hermitian coefficient is itself a witness. The domain may be any relatively open subset of Hermitian matrices, including the positive definite cone. The required simultaneous vanishing concerns the entire compression, not only its diagonal.

For one Hermitian coefficient with inertia $(p,q,z)$ the optimum is $\max(p,q)$. A subspace of dimension greater than $n-p$ intersects the positive eigenspace. The negative eigenspace gives the other bound. For attainment pair orthogonal eigenvectors of eigenvalues $\lambda>0$ and $-\mu<0$ into $v_+/\sqrt\lambda+v_-/\sqrt\mu$. The paired directions and the kernel give $z+\min(p,q)$ unobserved dimensions. With two Hermitian coefficients $A,B$, apply [Li and Sze, Theorem 2.2](https://arxiv.org/pdf/0706.1536#page=3) to $A+iB$. The minimum number of queries equals the maximum positive inertia of $\cos\theta\,A+\sin\theta\,B$ over the circle. A finite angular sample gives a lower bound unless certified complete. For a longer list any real combination still gives a lower bound, while an explicit common vanishing compression gives an upper bound. Testing the coefficients separately need not resolve the joint problem.

## Sparse requests on a real type of data

[Peardon et al., Eq. 13](https://arxiv.org/pdf/0905.2160#page=4) describe the perambulator, the inverse projected onto a Laplacian subspace on pairs of time slices. Suppose a caller needs **all entries** only on specified time pairs, the subspaces are orthogonal by time, and the Hermitian relation closes on them. Spin-independent projections commute with the usual $J=\gamma_5$. Give time $t$ weight $m_t$ equal to its full requested subspace dimension, typically four times its mode count. Form an undirected graph of requested pairs. A self-loop means a full same-time block is needed.

The exact column count in this model is the minimum weight of a vertex cover. For an edge $(s,t)$, every matrix unit $uv^\dagger$ for $u$ at $s$ and $v$ at $t$ must be recoverable. Vanishing of both Hermitian parts means $(Ru)(Rv)^\dagger=0$. If any direction at $s$ remains, *all* directions at $t$ must have been queried. Thus a whole endpoint is needed on every edge, including self-loops. Conversely those endpoints recover every requested block. Orthogonality adds their costs. Mixing columns across many time slices cannot beat this bound under the stated assumptions.

* All origins and one nonzero cyclic separation $\delta$ on $T$ equal-weight slices give $g=\gcd(T,\delta)$ disjoint cycles of length $L=T/g$. The count is $m g\lceil L/2\rceil$. Every second vertex covers an even cycle. An odd cycle needs one more than its floor half, since at most $\lfloor L/2\rfloor$ vertices can be left pairwise nonadjacent. The two-vertex case is one edge. The cyclic labels specify a request, with no assumption that a fixed gauge configuration is translation invariant.
* Every equal-time block forces all $mT$ directions. For a different problem, the [published dilution studies](loop-queries.md) compare stochastic estimates of disconnected scalar quantities.
* In a rectangular problem with distinct orthogonal source and sink labels, use a bipartite cover. Asking for the first row and first column of an $n\times n$ projected propagator requires only two queries for $n\ge2$, one forward and one adjoint. A rank-two coefficient on the two cross entries proves the lower bound. Either one-sided plan needs $n$. This is a separable task example, not a claim about a complete spectroscopy campaign.

## When the final contraction is polynomial

For fixed, nonadaptive queries and a family of polynomial outputs in real and imaginary entries, a perturbation direction is harmless for every input precisely when its directional derivative is the zero polynomial for every output. Necessity follows by differentiation. Sufficiency follows by integrating along that line. Equivalently all matrix coefficients of the gradient polynomials must annihilate the hidden block. For a complex rectangular block it suffices to test their complex span since the hidden space is closed under multiplication by $i$. For Hermitian inputs take gradients in the Hermitian space. This supplies a way to derive the needed coefficient family **from the consumers**, before deciding to store a propagator.

For example a positive sum of squared magnitudes of all entries on a block already forces that block for fixed queries. A missing direction supported there would give a strictly positive quadratic coefficient along the invisible perturbation. A signed contraction can have cancellations, so expanding every individual term into a demand for its factors may overconstrain it. Symbolic expansion can be expensive. Structured tensor factors or a sufficient superset of gradients preserve correctness at possible cost in solves. The adaptive linear lower bound above does not prove an adaptive polynomial lower bound.

The useful general fallback is to compute the full requested columns with the specified equation and convergence. Compare cost after projection, basis changes, checks, participating device count, live memory, and any other consumers of those columns. A proof for an arbitrary unknown block leaves room for further gains from an explicit sparse operator, a known action derivative, symmetries or a permitted estimator change.
