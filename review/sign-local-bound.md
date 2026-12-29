# Can a local bound settle the determinant sign?

[Review index](README.md) · [Why parity matters](sign-projection.md) · [Other low-rank corrections](determinant-corrections.md)

This is a conditional construction from known tools, with both a success case and an obstruction. It is a way of deciding **whether** to pursue a sign calculation with local work. No measured result for a production gauge field, implementation claim or priority claim is intended.

## Starting points in two literatures

* [Ogawa, Eqs. (1), (6)–(7)](https://arxiv.org/pdf/1104.2255) relates the real parts of Wilson eigenvalues to the Hermitian hopping term. The chiral Schur construction for a positive one-flavour pseudofermion action has a mass condition. See also [the earlier proceedings](https://arxiv.org/pdf/0911.5532). We ask only about the sign on a given field, allowing local failures of positivity.
* [Adams, §§1–2](https://arxiv.org/pdf/hep-lat/9907005) derives gaps of the Hermitian Wilson kernel under plaquette smoothness conditions, using the negative mass convention. These are useful when their hypotheses hold. A gap at just one mass does not specify the inertia there.
* [Colin de Verdière, Torki-Hamza and Truc, Lemma 2.3 and Theorem 2.1](https://arxiv.org/pdf/1011.6492) use scalar magnetic holonomy on a cycle and an edge covering to lower-bound a magnetic graph operator. The following finite-dimensional extension keeps the colour directions in each loop. It does not require a common colour eigenbasis across different loops.

## A block-diagonal lower bound from links

Work on the actual independent degrees of freedom. Suppose $D^\dagger=JDJ$, $J=\gamma_5$, and $G=(D+D^\dagger)/2$ has the quadratic form

$$u^\dagger G u=\sum_x u_x^\dagger V_x u_x+\sum_{e=xy} c_e\|u_x-U_{xy}u_y\|^2,\qquad c_e\ge0.$$

Edges here occur once, transport is unitary and spin independent, and $V_x=V_x^\dagger$ commutes with $J$. For ordinary unit-spacing Wilson with $r=1$, $c_e=1/2$ and $V_x=mI$ before local improvement. The covariant first derivative is anti-Hermitian. Include any Hermitian clover and boundary terms in their actual normalization. Do not assume this form for a Schur operator, nonunitary links, an arbitrary stencil, twisted mass or a field with constrained components. Verify the form or use a different bound.

Choose simple cycles $p$ with weights $b_p\ge0$ satisfying $\sum_{p\ni e} b_p\le c_e$ on every edge. Uncovered positive energy may be dropped. For each vertex of a cycle let $\Omega_{p,x}$ be its holonomy based at $x$. Define by unitary spectral calculus

$$f_\ell(e^{i\theta})=4\sin^2(\theta/(2\ell)),\quad -\pi\le\theta\le\pi,\qquad
L_x=V_x+\sum_{p\ni x} b_p\,f_{|p|}(\Omega_{p,x})\otimes I_{\rm spin}.$$

Then $G\succeq L=\bigoplus_x L_x$. To see this, transport the vectors on one loop to the same frame along a spanning path. Only the closing edge remains twisted. Diagonalize this one twist. Each colour component has cycle eigenvalues $2-2\cos((2\pi k+\theta)/\ell)$, bounded below by $f_\ell$. Transport back and sum the form inequalities with the edge weights. Orientation reversal leaves the bound unchanged. For a cheaper algebraic lower bound replace $f_\ell(\Omega)$ by $(2I-\Omega-\Omega^\dagger)/\ell^2$, using $|\sin(\ell a)|\le\ell|\sin a|$. Account for link reconstruction and rounding before using a strict inequality.

For periodic four-dimensional hypercubic geometry with distinct elementary plaquettes an edge has six plaquettes, a vertex 24. Thus $b_p=1/12$ is admissible for the Wilson normalization. On a torus of lengths divisible by three take $z=e^{2\pi i/3}$, $U_\nu(x)=z^{\sum_{\mu<\nu}x_\mu}I_3$. These are periodic SU(3) links and every positively oriented elementary holonomy is $zI_3$. With no clover, $L_x=(m+4-2\sqrt3)I$. For $m>-(4-2\sqrt3)$ the real parts of all eigenvalues are positive, which proves positive determinant even for some negative bare masses. This is an algebraic example, **not** a typical ensemble.

## If only a subset fails

Take a factor $F$ such that $M=L+FF^\dagger\succ0$ and $JF=FS$ for a diagonal signature $S$ with entries $\pm1$. For a site bound this is possible by lifting all nonpositive eigenvectors in a chiral basis. A lift strictly past zero is essential. Its size affects conditioning and the error bound below. A larger lift is not automatically better. Put $D_0=D+FF^\dagger$. Its Hermitian part dominates $M$, so $D_0$ is invertible with positive determinant and retains $J$-Hermiticity. With $r$ columns of $F$,

$$K=S-F^\dagger J D_0^{-1}F,\qquad
\operatorname{sign}\det D=(\det S)(-1)^{n_-(K)}$$

for nonsingular $D$. Indeed $K=S(I-F^\dagger D_0^{-1}F)$ and $JD_0^{-1}$ is Hermitian. Apply the determinant lemma. Only the $r$-dimensional inertia remains after the solves.

**Residuals can enter quadratically.** For any approximate block $X$, even a collection of local solutions padded by zeros, use the full residual $R=F-D_0X$ including the exterior halo. Form

$$K_X=S-F^\dagger JX-X^\dagger JR,\qquad T=R^\dagger M^{-1}R.$$

Then $K_X$ is Hermitian and $K_X-T\preceq K\preceq K_X+T$. In fact $K_X-K=R^\dagger JD_0^{-1}R$, by substitution and $D_0^\dagger J=JD_0$. The Hermitian part of $M^{-1/2}D_0M^{-1/2}$ dominates the identity, so its inverse has norm at most one. Since $M$ commutes with $J$, this bounds the absolute quadratic form by that of $T$. If both endpoint matrices are nonsingular with the same negative inertia, eigenvalue monotonicity proves the result. Equal **parity** at the two ends alone would be insufficient. Inexact factors, products and inertia computations require enclosures too. Compare [Rump, §5, Eq. (5.2)](https://www.tuhh.de/ti3/paper/rump/sparselss_II_final.pdf#page=15) for a related use of verified shifted inertias.

This test gives the same answer for every admissible lift and approximation that passes. If the test is unresolved, one may improve only relevant columns, enlarge subdomains, sharpen the lower bound or abandon this route. An unresolved test gives no sign. There is no general guarantee that local patches suffice.

## Cost and a reason to reject this route early

For compact supports, the sparsity graph of the two small matrices follows overlaps of the supports of $F,X,R$ when $M$ is site-local. Disjoint connected components can be processed independently. Across ranks, count the exchanged links and clover data, reductions to establish the bound, overlap of exterior residuals, redistribution and fill during inertia computation. Global solves may instead require $r$ distributed right-hand sides and dense $O(r^2)$ storage and $O(r^3)$ work. The number of bad directions and the component graph can already change the choice **before** such solves.

For free links and periodic boundaries every elementary holonomy is trivial. At negative mass the simple site bound requires lifting every component. This is partly a defect of that bound, but some obstruction survives even with the exact Hermitian part. Every positive lift of $G$ has rank at least the dimension of its nonpositive spectral space, by intersection with the kernel of $F^\dagger$. In the free periodic case the latter spectral space includes all momenta with $\sum_\mu(1-\cos p_\mu)\le -m$, with colour and spin multiplicity. At fixed $m<0$ this contains an open neighbourhood of zero and grows proportionally to volume as all extents grow. Yet the free determinant has positive sign away from zeros by Fourier pairing and spin degeneracy. This route can therefore be expensive even when the answer is easy.

The choice depends on actual mass, local structure, live memory, communication and remaining fields. Curvature alone need not win against negative mass and clover terms. The main missing evidence is the distribution of admissible ranks, overlap graphs and verified error widths on the same fields used for spectral flow or contour projection. Without that evidence there is no basis for a default, a crossover probability or an accelerator speedup.
