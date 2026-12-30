# Changing 33 probe phases without adding fine applications

[Review](README.md) · [The 81-point case](hdcg-phases.md) · [Dense bottom](dense-bottom.md) · [Coarse computation](hisq-domain-wall.md)

**For the two-hop geometry, changing the signs of selected existing probes on alternate coarse sites can reduce the spectral condition number from $9+6\sqrt3$ to 3.** This equality holds when all four extents are multiples of six. A related fourth-root choice gives a bound below 5 on extents divisible by four. These are analytical alternatives to a source-defined extraction rule. No solver timing, priority claim or unconditional improvement on other supports follows.

## Which operation?

Grid's [Pauli–Villars preconditioned multigrid](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/PVdagMMultiGrid.h#L236-L250) uses a two-hop geometry for $D_{\rm PV}^\dagger D$ and its next coarsening. The [first construction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/PVdagMMultiGrid.h#L332-L349) can use lower precision communication, while the [consistency calculation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/PVdagMMultiGrid.h#L462-L481) turns it off. The [example](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm_multigrid.cc#L164-L182) builds the dense bottom and calls the check, then proceeds without branching on its return. This is a different operator from the four-hop Hermitian Schur case. For extents greater than two the [enumeration](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L137-L181) with [two hops](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L213-L223) gives the set

$$
S=\{v\in\{-1,0,1\}^4:w(v)\le2\},\qquad w(v)=|\operatorname{supp}v|.
$$

The count is $1+8+24=33$. The [Grid frequency rule](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L668-L726) and [generation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L766-L799) use $q_\mu(u)=2\pi K_\mu u_\mu/L_\mu$ for $u\in S$. In particular the phase matrix is a **principal submatrix** of a tensor product. Inverting the full tensor factors and truncating is generally wrong.

## A parity degree of freedom

On even periodic axes one can multiply a block source by an alternating sign without changing the local basis stored for projection. Take common angular step $\theta$ with $\theta L_\mu\in2\pi\mathbb Z$. For a row indexed by $u$ use the phases

$$
z_u(b)=e^{i\theta u\cdot b}(-1)^{\tau w(u)\sum_\mu b_\mu},\qquad \tau\in\{0,1\}.
$$

As usual remove $z_u(b)$ at the output block. The probe matrix on displacements is

$$
F^{(\tau)}_{uv}=e^{i\theta u\cdot v}(-1)^{\tau w(u)w(v)}.
$$

Only the singleton versus singleton submatrix changes sign. The reason to try this representation is that all other parity sectors keep the same sampling cost and the nuisance correlation between zero, singleton and pair sums changes. The sign is local, requires no new neighbor, and commutes with the spin and color indices. Both phase construction and inversion must use the new rule. A change in just one of them would change the operator.

## Derivation and reproducible small matrices

Put $c=\cos\theta$, $s=\sin\theta$, $\epsilon=(-1)^\tau$. On each axis replace the two nonzero labels by their unit symmetric and antisymmetric combinations. This is an orthogonal basis change, so it preserves all singular values. Distinguish *odd under label reversal* from *odd support size*. Fixed sets of reversal-odd axes decouple.

* Two reversal-odd axes give six scalars $(2is)^2$.
* For each choice of one reversal-odd axis, factor out $2is$. The three remaining singleton contrasts and mean split into two contrasts with eigenvalue $2(c-1)$, and a constant sector (including the empty label on the remaining axes) with matrix

$$
\begin{pmatrix}\epsilon&\sqrt6\\\sqrt6&4+2c\end{pmatrix}.
$$

* With no reversal-odd axes there are 11 labels. Denote by $B$ the unsigned incidence matrix of four vertices and their six unordered pairs. Then $BB^T=2I+{\bf1}{\bf1}^T$. The two-dimensional pair kernel of $B$ has eigenvalue $4(1-c)^2$. For each of the three orthogonal singleton contrasts couple the unit contrast $u$ to $B^Tu/\sqrt2$. The resulting matrix is

$$
\begin{pmatrix}
2\epsilon(c-1)&4(c-1)\\
4(c-1)&4(c^2-1)
\end{pmatrix}.
$$

The three unit constant vectors on the empty, singleton and pair layers give

$$
C_\epsilon=
\begin{pmatrix}
1&2\sqrt2&2\sqrt6\\
2\sqrt2&\epsilon(6+2c)&4\sqrt3(1+c)\\
2\sqrt6&4\sqrt3(1+c)&4(1+4c+c^2)
\end{pmatrix}.
$$

For example, two pair labels intersect in 0, 1 or 2 sites of the axis index set, giving entries $4,4c,4c^2$, with counts $1,4,1$ per row. This also gives the pair block $4{\bf1}{\bf1}^T+4(c-1)B^TB+4(1-c)^2 I$. The dimensions sum to $6+4(2+2)+2+3\cdot2+3=33$. The blocks are real symmetric up to scalar phases. Absolute eigenvalues with the indicated factors give the singular values.

### Third roots

For $\theta=2\pi/3$ the unmodified constant block has eigenvalues $9,-3\pm2\sqrt3$. The other blocks have magnitudes between $2\sqrt3-3$ and 9. The smallest magnitude is $2\sqrt3-3$. After the sign change the characteristic polynomial of $C_-$ is

$$
x^3+7x^2-37x-243.
$$

Sign changes put the three roots in $(-8,-7)$, $(-6,-5)$ and $(5,6)$. The singleton contrast pairs have eigenvalues $\pm3\sqrt5$. The one-odd constant magnitudes are $\sqrt3\,|1\pm\sqrt{10}|$. The two-odd and pair-kernel magnitudes are 3 and 9. Hence

$$
\kappa_2(F^{(0)})=9+6\sqrt3,\qquad
\kappa_2(F^{(1)})=3.
$$

The absolute norm of the inverse improves by the same factor here. An ideal full tensor Fourier transform at third roots therefore says little about this restricted stencil.

### Fourth roots

Take $\theta=\pi/2$. On $4^4$ the unmodified choice coincides with the rounded Grid rule. At other multiples of four this is an additional candidate and may differ from that rule. The two characteristic polynomials of the constant blocks are

$$
x^3-11x^2-46x+8,\qquad x^3+x^2-106x-232
$$

in order of increasing $\tau$. The first has one root in $(0,0.17)$ and another above 14, giving condition number greater than 82. The second has roots in $(-10,-9)$, $(-3,-2.2)$ and $(10,11)$. For $\tau=1$ the other magnitudes lie between 4 and 10, by substitution in the blocks above. Thus $\kappa_2(F^{(1)})<5$. Only phases $1,-1,i,-i$ are needed, so integer coordinates modulo four suffice to form them exactly.

## A general construction and its limits

The sign is a special case of pairing a parity character of the coarse translation group with a parity character on probe labels. For even lengths, any symmetric binary matrix $H$ gives a factor $(-1)^{u^THv}$. More generally choose allowed integer frequencies on the **actual** torus. Do not use a nonperiodic character on an odd axis or assume symmetry for an arbitrary frequency assignment. If the matrix loses symmetry, [the inverse indexing](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L816-L832) has to follow the output displacement and input probe explicitly.

An operator-specific setup can expose these choices using the already known shifts. Collapse coincident labels first for a single boundary condition. Preserve separate path contributions when later boundary changes need them. Reject a singular map, use the actual small matrix for anisotropic or reduced supports, and keep the ordinary full-precision recovery available. The homogeneous-angle results do not rank those other cases. They also assume all 33 couplings are needed and the stencil actually contains the support.

Better conditioning matters if amplification in the coarse setup limits a cheaper precision, prevents reuse, or changes convergence. The spectrum bounds the solution of the small extraction problem under projection error. It cannot account for an omitted path or establish the error of a physical observable. A fair comparison includes setup, transfers, actual fine applications and remaining solves at equal true residual. For an existing calculation already accurate enough with no prospect of cheaper arithmetic, the smaller condition number alone supplies no time saving.
