# The rank of a delayed multi-shift CG update

[Review](README.md) · [Traffic and windows](shift-replay.md) · [CG residuals](cg-excursions.md) · [HISQ force inputs](hisq-fusion.md)

**How much information is in the history?** Suppose $m$ distinct positive shifts still need both their current solutions and directions. Defer $w$ steps, keep the shifted states at the beginning, and allow free use of the current seed residual, solution and direction. Once at least $2m+1$ steps have preceded the window, the exact number of extra vector summaries required in the model below is
$$
\boxed{\min(w-1,2m)}.
$$
At the very beginning up to two more vectors can be saved. If only the individual shifted solutions are wanted the rank changes again. This is an exact-arithmetic derivation for this review, without a claim of priority, numerical stability or measured performance.

## What is charged

Take $A=A^*\succ0$, one nonzero RHS $b$, zero initial solutions, ordinary CG on $A+\sigma I$ and seed $\sigma=0$. Number states after $i$ updates by $x_i,p_i,r_i$, with $p_0=r_0=b$. Take $k=s+w$, $w\ge1$, and $r_k\ne0$. Shifts are distinct, finite and positive unless the seed is explicitly included. Scalar coefficients are free. A vector summary is one linear combination of the residual fields with scalar coefficients common to all sites. At reconstruction use only linear combinations of retained fields, with no additional matrix applications, communication of missing fields, or site-dependent encoding. Count the rank increment for the requested outputs over the supplied fields. This is a restriction on **what is retained**, independent of array naming or scheduling.

The setting is relevant to [Jegerlehner's shifted recurrences](https://arxiv.org/pdf/hep-lat/9612014), [Qlattice's shifted coefficients](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2502-L2528) and [its residual copies](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2576-L2617). It also distinguishes that use of history from [compressed Krylov evaluation of a function](https://arxiv.org/pdf/2403.04390) and [regeneration in a second pass](https://arxiv.org/pdf/hep-lat/9811019). Qlattice writes the residual history before updating the seed state. The count with a **current** seed pair below is a possible information model, not a claim that this implementation uses those vectors for replay.

## Ranks on an interval of residuals

Use the orthonormal Lanczos coordinates $0,\ldots,k$ along $r_0,\ldots,r_k$, with phases chosen for positive off-diagonals. The compression $T=V^*AV$ is positive definite and irreducibly tridiagonal. The common Krylov spaces and Galerkin condition give
$$
(T+\sigma I)V^*x_k^\sigma=\|b\|e_0-c_\sigma e_k,\qquad
(T+\sigma I)V^*p_k^\sigma=d_\sigma e_k .
$$
Indeed the shifted residual is along $e_k$, and the new search is conjugate to the previous $k$ directions. The scalar $d_\sigma$ is nonzero. Earlier exact convergence of a shifted system would imply a smaller common Krylov dimension. These identities concern **projected** products, so no knowledge of a later Lanczos vector is required. Where the last diagonal of $T$ is not yet known, it may be completed to a positive Jacobi matrix since the column spaces used here are unaffected.

Here are ranks on the last $w$ rows, i.e. the new fields $r_{s+1},\ldots,r_k$, after ignoring all older components.

| Requested columns at $k$ | Rank |
|---|---|
| $m$ individual solutions | $\min(w-1,m)$ |
| $m$ individual directions | $\min(w,m)$ |
| $m$ solution and direction pairs | $\min(w,2m)$ |
| $m\ge1$ pairs plus $\ell$ other individual solutions at the same step | $\min(w,2m+\ell)$ |

A pair at one shift spans the two solutions of the interior homogeneous three-term equation. They are independent on **any** two adjacent rows. Otherwise a combination would vanish there, propagate to every row and contradict independence of the two endpoint loads. For $m$ pairs on any consecutive interval of $L\ge2$ rows, apply $T+\sigma_1 I$ keeping only the $L-2$ internal rows. Its kernel is exactly the first pair. The other pairs restrict to the inner interval multiplied by $\sigma_1-\sigma_j$. Induction gives $\min(L,2m)$, including the elementary one-row case. Extra single columns transform by the same factors.

For solutions alone the final coordinate is zero. The previous one is nonzero and backward recurrence gives polynomials of consecutive degrees $0,1,\ldots$ in $-\sigma$, up to nonzero column and row scales. Evaluation at distinct shifts gives the first rank by Vandermonde. For directions the forward recurrence instead starts at row 0. An interval may now sample consecutive degrees starting above zero. These polynomials are the leading principal characteristic polynomials of $T$, orthogonal for its positive spectral measure at $e_0$ by the tridiagonal recurrence. A square evaluation matrix of $a$ consecutive polynomials of degrees $j,\ldots,j+a-1$ at $a$ distinct negative arguments is nonsingular. Otherwise a nonzero linear combination would equal
$$
g(z)\prod_{\nu=1}^a(z+\sigma_\nu),\qquad \deg g< j .
$$
It must be orthogonal to $g$, impossible on the positive support (for $j=0$ use the degree directly). The measure has enough support points by irreducibility. This proves the direction rank. The same argument applies to the **backward** polynomials for solutions on any interval excluding the final zero, using the reversed leading $k$ by $k$ principal matrix. This proves the mixed row after removing the pairs. Solutions frozen at different earlier steps have different endpoints and require their own calculation.

## Including the fields actually available

Suppose the decoder has all $m$ shifted pairs at step $s$ and the seed triple $(x_k,p_k,r_k)$. Write $[z]_+=\max(0,z)$ and
$$
a=s+1,\quad b'=w-1,\quad d=[a-2m]_+,\quad f=[2-d]_+ .
$$
Then the number of additional fields for all shifted pairs at $k$ is exactly
$$
\boxed{R=\min\{2m,[b'-f]_+\}} .
$$
For $s+1\le 2m$ the two seed columns can cover up to two missing residuals beyond $r_k$. For $s+1=2m+1$ they cover one. For $s+1\ge 2m+2$ they cover none. The seed pair contains information about the **older** part too. Counting just its rank on the new rows as free would give a false saving.

**Proof.** Split the coordinates into $I=[0,s]$, $J=[s+1,k-1]$ and the last row. The old pairs span a space $E$ supported in $I$ of dimension $\min(a,2m)$, including the case $s=0$ when only the initial direction is nonzero. In the scalar CG recurrence each shifted direction update adds a multiple of the new seed residual and each solution update uses the old direction. Thus the restriction to $I$ of each requested final pair lies in $E$. Modulo $E$ and $r_k$ the requested space lies entirely in $J$, of rank $\min(b',2m)$. Denote this restricted space by $D$.

For either interval $B=I,J$, set $h(z)=\prod_{j=1}^m(z+\sigma_j)$. The interval pair space is exactly the kernel of the rows of $h(T)$ at distance at least $m$ from both ends, restricted to interval columns. Indeed the product annihilates each pair on these rows. Commute the matching factor first, and the remaining $m-1$ tridiagonal steps cannot bring an endpoint load that far. For $I$ the old pair equations are those of the leading principal matrix on $I$, with identical interior rows of the polynomial. The selected rows have full row rank since the polynomial of a positive definite matrix is positive definite here and the selected rows do not reach outside the interval. Nullity is $\min(|B|,2m)$, proving equality by the interval rank result.

On a current seed combination $v$ of $x_k,p_k$, the same inner rows return $h(0)v_i$. This follows by factoring $h(z)-h(0)$ by $z$ and using the seed endpoint loads. Any two distinct row evaluations of a seed combination are independent. Two zeros force the intervening entries to solve a homogeneous positive definite Dirichlet problem, hence vanish. The recurrence propagates the zeros to both ends. This also covers adjacent zeros.

It follows that the seed pair contributes $\min(2,d+b')$ dimensions modulo $E,r_k$. Membership in the latter span requires the $d$ inner zeros in $I$ and all $b'$ zeros in $J$. Modulo $E,r_k,D$ it contributes $\min(2,d+[b'-2m]_+)$, since now only the inner zeros in $J$ are required. Subtract dimensions:
$$
R=\min(b',2m)+\min(2,d+[b'-2m]_+)-\min(2,d+b').
$$
This simplifies to the displayed formula.

There is also a constructive interpretation. When $b'-f\le2m$, omit up to $f$ positions of $J$ and retain the other residuals. The seed combinations whose old part can be canceled by $E$ interpolate the omitted positions by the two-zeros argument. If this would take more than $2m$ fields, keep the $2m$ shifted increments by their own short recurrences instead. This latter strategy can lose the traffic benefit of postponement. The rank result does not grant costless encoding, a shared-memory allocation, a stable small solve, knowledge of the stopping step, or bitwise reproduction of a rounded recurrence.

## Practical scope

* For example, $m=3,w=6$ requires three extra fields at $s=0$ and five at $s\ge7$ under the stated availability. With only the current residual free and the old shifted pairs, it requires five throughout. If the computation ends and only the three solutions are needed, their rank on new rows is three even without using the seed pair.
* This obstruction occurs for real lattice operators. The [free even staggered spectrum](cg-excursions.md) supplies arbitrarily many distinct positive eigenvalues for positive mass. Taking a source with components on at least $k+1$ such modes gives the required Krylov dimension. The count applies to full fields. With common scalar combinations a local restriction retaining independence has the same obstruction. Local dependence, changed preconditioning, several RHS with shared subspaces or additional available fields can change it.
* No bound here excludes a shorter representation for one weighted sum, an action scalar, or an approximation with a certified error. Nor may a [force path consuming separate pole vectors](hisq-fusion.md) silently be timed as one such scalar. The algebraic rank, the [bytes saved by a window](shift-replay.md), endpoint residual acceptance and time to an observable are four separate comparisons.
