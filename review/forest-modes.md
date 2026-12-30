# One free-field spectrum for every spanning forest

[Review](README.md) · [Exact gauge measure and proposal](forest-gauge.md) · [Distributed forest operations](forest-exchange.md) · [Directional refinement spectrum](plaquette-spectrum.md)

**Result.** Around identity links in periodic isotropic Wilson theory, every fixed spanning forest admits a positive velocity covariance for which all nonzero squared frequencies equal one. The covariance can be applied with a scalar periodic Poisson inverse and two tree operations. All choices, including the empty forest, induce identical linear dynamics of the curvature under a common lifted momentum. Consequently the harmonic spectrum alone cannot rank the forests.

This is a calculation in the quadratic model. [The non-Abelian cubic term](harmonic-cubic.md), nontrivial holonomies, fermion forces and topology are outside the theorem. The proof uses the full interacting action only in the [separate invariance argument](forest-gauge.md).

## Operators on the torus

Work with one real color component at a time. Let $G$ be the forward site gradient, $C$ the oriented link-to-plaquette curl and $H=\alpha C^T C$ the Hessian, with $\alpha>0$ fixed by the action and generator normalization. Write $P_0$ for the orthogonal projector onto the $d$ constant link fields. Choose

$$
 K=\alpha(C^T C+GG^T)+m_0^2 P_0,\qquad m_0>0.
$$

The freely specified positive zero-mode mass is a parameter, not an optimal value. On a Fourier mode set $z_\mu=e^{ik_\mu}-1$. The curl is $x\mapsto z\wedge x$, so $C^T C$ has symbol $\|z\|^2 I-zz^\dagger$ and $GG^T$ has symbol $zz^\dagger$. Hence $K$ is a direction-diagonal scalar Laplacian with a positive zero-mode completion. At nonzero $k$ its eigenvalue is $4\alpha\sum_\mu\sin^2(k_\mu/2)$. At zero it is $m_0^2$ in all directions.

Thus $K^{-1}H=P_T$ is the orthogonal projector onto the range of $C^T$, with zero at $k=0$. There are $(d-1)(V-1)$ transverse directions per generator. This uses the periodic cochain structure also discussed in [Singha et al., Appendix B](https://arxiv.org/pdf/2609.35722#page=19).

## Eliminate any acyclic set

Let $F$ and $S$ inject forest and retained link coordinates into the full link array. Their columns form disjoint subsets of the coordinate basis. Let $G_r$ be $G$ with columns at the $r$ roots omitted. Then $B=F^TG_r$ is square and invertible by integration along each rooted tree. For an empty forest omit the correction below. Define

$$
 P=I-G_r B^{-1}F^T,\qquad A=S^T P .
$$

$P$ removes all forest components by subtracting a gradient. It is generally oblique. One has $AS=I$, $SA=P$, $P^2=P$, $CP=C$, $HP=H$ and $P_T P=P_T$. The projected Hessian and velocity covariance are

$$
 H_F=S^T H S,\qquad D_F=A K^{-1} A^T .
$$

$D_F$ is positive definite because $AS=I$. Using $P^TH=H$ gives

$$
 D_F H_F=A K^{-1} P^T H S=A P_T S,\qquad
 (D_F H_F)^2=A P_T P P_T S=A P_T S .
$$

The last matrix is idempotent. Equivalently the symmetric similar matrix $D_F^{1/2}H_F D_F^{1/2}$ is an orthogonal projector. The rank is that of $H$ since $H=A^T H_F A$ and $H_F=S^T H S$. Its nullity is $d+r-1$, accounting for $d$ winding directions and $r-1$ residual gradient directions. All these counts multiply by the Lie algebra dimension. No null velocity is frozen by this construction.

## What the equality predicts

For linear position coordinates $q$ and lifted momentum $P_{\rm aux}$ use

$$
 \dot q=A K^{-1}P_{\rm aux},\qquad
 \dot P_{\rm aux}=-A^TH_F q .
$$

Then $\ddot q=-D_F H_F q$. For the linear curvature $b=CSq$, $CS A=C$ and $CP_T=C$, so $\ddot b=-b$. At a common initial curvature and common auxiliary momentum, $\dot b=C K^{-1}P_{\rm aux}$ is also independent of the forest. The statement extends to kicks and drifts separately in this quadratic model. The kick uses $A^T H_F q=\alpha C^T b$ and the curvature drift adds $h C K^{-1}P_{\rm aux}$. The initial Gaussian and kinetic energy use the same $K$ for all forests.

A stronger control follows on a trivial bundle of real linearized link fields. The **entire lifted path** of $b$ and $P_{\rm aux}$ and its quadratic energy change are identical under matched random inputs, regardless of forest. A difference in this control cannot be explained by a more favorable free transverse spectrum. It would point to a normalization, projection, boundary, or implementation difference.

The result does not say that simply deleting forest rows and columns preconditions anything. For the related edge-element curl–curl problem, [Igarashi](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/38717/igarashi01.pdf) documents deteriorated conditioning and CG convergence after tree gauging. The compensation here is the **congruence** $A K^{-1} A^T$. Omitting the transpose or taking the principal submatrix of the inverse is a different operation. The practical question is whether a forest improves the interacting dynamics enough to offset its extra transformations and any change in numerical sensitivity.
