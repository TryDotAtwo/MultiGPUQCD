# All source pairs from first derivatives and contact terms

[Review](README.md) · [Generating functional](learned-moments.md) · [Link example](adjacent-links.md) · [Dynamical determinant](determinant-pairs.md)

Consider the factorization used in [Abbott et al., Eqs. (11)–(12) and Appendix A](https://arxiv.org/pdf/2606.15986#page=3). The following identity gives an exact zero-step implementation for two sources. It also specifies a condition under which the expensive pair calculation reduces to a correlation of scalar sequences. It is a derivation, without timing or a claim that these were the kernels used in the numerical study.

## Composition order is a control variate

Let $p\propto e^{-S}$, with the group volume understood. Each map starts at the identity with first derivative $v_i$, also written as a directional derivative acting on functions. Define
$$
b_i=\operatorname{div}_p v_i=\operatorname{div}v_i-v_i S,\qquad d_i=O_i+b_i .
$$
For a single map the derivative of its unnormalized weighted pullback on a function $g$ is $d_i g+v_i g$. Compose $f_j\circ f_i$ and evaluate **both** sources on the final field. The exact mixed derivative of the weight at zero is
$$
H_{ij}=d_i d_j+v_i d_j+v_j O_i .
$$
Indeed the product of the two weighted pullbacks on 1 gives the first two terms upon differentiation. That product inserted $O_i$ on the intermediate field. Moving it to the final one adds $v_jO_i$. No second derivative in a single map parameter is required, including when the two source labels represent the same operator with distinct parameters.

Integration by parts gives $\mathbb E[v_i d_j]=-\mathbb E[b_i d_j]$ and $\mathbb E[v_j O_i]=-\mathbb E[b_j O_i]$. Thus $\mathbb E H_{ij}=\mathbb E O_iO_j$. In particular a centered product of the one-point estimates alone can miss a nonzero contact. Reversing the order changes the estimator by
$$
H_{ij}-H_{ji}=v_i b_j-v_j b_i=\operatorname{div}_p[v_i,v_j]
$$
where the bracket acts as $v_i v_j-v_j v_i$ on functions. This follows by commuting the Lie derivatives of the density. The difference has zero mean. The two orders can have different variance and cost. A fixed choice by geometry, an independently fitted linear combination or the average of both orders is valid. Picking the smaller result on each field has no such guarantee.

## A support test before allocating pair buffers

Write $A_i$ for the links where $v_i$ can be nonzero and $R(g)$ for the links read by $g$. Including the dependence of the score on the action, either of the following implementations is sufficient for the ordered pair.

* If $A_i\cap R(d_j)$ and $A_j\cap R(O_i)$ are both empty, use just $d_i d_j$.
* Otherwise retain the potentially nonzero terms. If the two fields and operators are block local with neither reading the other block, only $-v_i^a v_j^b D_i^aD_j^b S$ survives beyond the product, summing over components on distinct blocks. This is the [adjacent Wilson correction](adjacent-links.md). For overlapping fields one must also differentiate the field coefficients and their divergence.

For time translates, use the actual shifted sets modulo the lattice extent where periodic. The whole product part for a single real channel is a cyclic autocorrelation of $d_t$. Compute one scalar per time origin with spatial reductions, then correlate by direct sums or a one-dimensional transform. Add the remaining directional derivatives **only at the offsets with possible contact**. The connected result still subtracts the product of population means. The subtraction and error estimate should respect [the sampling unit](control-crossfit.md).

For $L$ periodic slices and $k$ potentially overlapping offsets this organizes the work into $L$ one-source evaluations, a scalar correlation, and at most $Lk$ ordered contact evaluations. It bounds their number, not the time per evaluation. A dense model may give $k=L$. A long Euclidean separation alone does not prove a zero contact. For example, with integrated dynamical quarks, an inverse Dirac operator couples distant links in the mixed derivative of the effective action. [Two determinant representations](determinant-pairs.md) retain that term while sharing inversions across pairs.
