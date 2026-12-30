# Seventeen complete probes for the Hermitian two-hop stencil

[Review](README.md) · [Two-hop geometry](pv-phases.md) · [Reciprocal tagging](hermitian-probes.md) · [Cost of moving the decoder](probe-exchange.md)

**For the 33-point four-dimensional two-hop support with adjoint-paired coefficients, 17 complete waves suffice.** They attain the real-dimension lower bound for unrestricted Hermitian blocks and complete probes. A finite choice of weights gives condition number below 7 independently of lattice shape. This is a proposed extraction rule with a proof. Its full setup time has not been measured.

## Which Grid problem has this symmetry?

The [unpreconditioned example](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_mdagm.cc#L41-L72) uses 60 basis vectors, $L_s=24$, lattice $48^3\times96$, blocks $4\times4\times3\times4$ containing the fifth dimension, and [the normal operator](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_mdagm.cc#L84-L94) $D_m^\dagger D_m$. Each factor can change one four-dimensional coordinate by one fine site. Two hops can cross at most two different block faces and cannot move by two blocks on one axis. The lifted support is contained in

$$
S=\{\delta\in\{-1,0,1\}^4:\|\delta\|_1\le2\}.
$$

There are 33 offsets in the [geometrical enumeration](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L137-L181) with [this radius](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L213-L223). One application per offset and basis vector would cost 1,980 input columns, versus 1,020 here. The [separate small projection before orthogonalization](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_mdagm.cc#L120-L143) already uses 60 other fine applications. No credit for them is included. This example uses [a deprecated solver path](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_mdagm.cc#L174-L193). The [batched phase loop](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1044-L1071) elsewhere in Grid illustrates the operation being counted. Neither code location implements the proposed decoder.

An important exclusion is the [mixed product](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L129-L141) $D_1^\dagger D_m$ with a Pauli–Villars field on one side. Support alone does not give adjoint pairing. The [33-phase method](pv-phases.md) does not require it. A four-hop Schur normal operator generally needs a larger support.

## Design rule

For any candidate support, first require the *lifted* relation $C_{-\delta}(x)=C_\delta(x-\delta)^\dagger$, including wraps. Seek a cyclic character $w\cdot\delta\bmod n$ with zero reserved for the center, no other self-opposite occupied channel, and at most two offsets per other channel. Choose a real vector $h$ separating each colliding pair by its dot product. These are finite combinatorial tests and linear inequalities on the actual support. If they cannot be certified, retain ordinary independent extraction or use a larger enclosing box. The following certificate uses $n=17$, $w=(1,2,4,8)$, $h=(1,1,1,1)$.

Each directed crossing of block face $+\mu$ has temporary weight $\exp(t h_\mu+2\pi i j w_\mu/17)$, $j=0,\ldots,16$, $t>0$. The reverse weight is its reciprocal. On a product, tag every path in its own direction, including the dagger factor as in [the adjoint rule](hermitian-probes.md). Remove the temporary weights after setup. Do not replace the reciprocal by the complex conjugate.

Take the discrete Fourier transform of the 17 observations with normalization $1/17$. The zero channel is the center. Write a direction by its signed character value, for example $4-1$ means $e_3-e_1$. Two entries in each row have the same residue. The other eight nonzero residues are their negatives.

| Residue $r$ | $\delta$ | $\eta$ | $(h\cdot\delta,h\cdot\eta)$ |
|---:|---|---|---|
| 1 | $1$ | $2-1$ | $(1,0)$ |
| 2 | $2$ | $4-2$ | $(1,0)$ |
| 3 | $1+2$ | $4-1$ | $(2,0)$ |
| 4 | $4$ | $8-4$ | $(1,0)$ |
| 5 | $4+1$ | $-4-8$ | $(2,-2)$ |
| 6 | $4+2$ | $8-2$ | $(2,0)$ |
| 7 | $8-1$ | $-2-8$ | $(0,-2)$ |
| 8 | $8$ | $-8-1$ | $(1,-2)$ |

## Two equations per residue pair

Use $X=C_\delta$, $Z=C_\eta$, $A=e^{t h\cdot\delta}$, $B=e^{t h\cdot\eta}$, ordered so $A>B$. From the Fourier channels form $U(x)=Y_r(x)$ and $V(x)=Y_{-r}(x+\delta)^\dagger$. Then

$$
U=A X+B Z,\qquad V=A^{-1}X+B^{-1}TZ,\qquad
(TZ)(x)=Z(x+\delta-\eta).
$$

Thus

$$
[I-(B/A)^2T^{-1}]Z=B\,T^{-1}(V-A^{-2}U),\qquad X=(U-BZ)/A.
$$

The inverse exists on each periodic translation cycle by the [finite geometric sum](probe-exchange.md). Use adjoints for the two reverse offsets. This works even with coincident periodic neighbors if the generator tags the lifted crossings separately. Decoding can require communication across ranks.

## Conditioning, including the largest and smallest modes

Give the coefficient arrays the sum of squared Frobenius norms over all lifted offsets, and the observations the average of those squared norms over waves, summing over sites in both cases. Parseval applies. The paired input has twice the squared norm of $(X,Z)$, so gains from the following two-by-two matrices must be divided by $\sqrt2$. The center gain is one.

On a translation eigenmode $|\xi|=1$ the matrix has rows $(A,B)$ and $(1/A,\xi/B)$. The squared Frobenius norm is constant and the absolute determinant is smallest at $\xi=1$. The constant mode attains that value. It suffices to compare the real matrices at $\xi=1$.

Write $c=\cosh(2t)>1$ and $f(c)=c+1-\sqrt{c^2+3}$. For $(1,0)$ the smaller squared singular value is $f(c)$. For $(2,0)$ and $(0,-2)$ replace $c$ by $2c^2-1$. The function $f$ is increasing, positive and less than one. For $(2,-2)$ the singular values are $2c$ and $2\sinh(2t)$. For $(1,-2)$ their product is $2\sinh(3t)$.

For completeness, $2c$ bounds all the larger singular values. For $(1,0)$ use $c+1+\sqrt{c^2+3}\le4c^2$. For $(2,0)$ and $(1,-2)$ the matrix $4c^2 I-G$, with $G$ the column Gram matrix, has nonnegative diagonals and respective determinants $4(c^2-1)$ and $8c^2-6c-2$. Swapping rows and columns covers $(0,-2)$. The smaller singular value for $(1,-2)$ is therefore at least $\sinh(3t)/c\ge 2\sinh t$. This and $2\sinh(2t)$ both exceed $\sqrt{f(c)}$ since $f(c)\le c-1$.

The center lies between the two extreme gains. Consequently the exact condition number on this coefficient space is

$$
\kappa=\frac{2c}{\sqrt{c+1-\sqrt{c^2+3}}}.
$$

Its minimum **within this one-parameter family** is at the unique $c>1$ solving $4c^3-5c^2+12c-24=0$. Differentiation gives $(c+2)\sqrt{c^2+3}=c^2+6$ and the cubic is strictly increasing. A simple algebraic choice $e^t=\sqrt3$ gives $c=5/3$ and $\kappa<7$. This controls inversion of the observations. It does not bound cancellation or rounding inside their fine generation.

## Information and performance bounds have different scopes

A general lifted Hermitian stencil has $33b^2$ real parameters per site. Each complete wave returns at most $2b^2$ real numbers per site. Fewer than 17 such linear queries leave a null direction even on a sufficiently small open perturbation of a positive diagonal. With unitary character weights the spatially constant subfamily returns just one Hermitian matrix per wave and requires 33 waves. With freely mixed individual columns the dimension bound is only $\lceil33b/2\rceil$. Access to the fine factors or restrictions on the attainable coarse blocks can change the problem again.

Count the alternative only if directed tagging, projection, local inversions, inter-rank shifts, memory pressure and the accuracy of the final coarse correction together justify it. The 960 avoided columns at $b=60$ are an application count under a specified observation model. They give no speedup guarantee for generating a basis, solving a propagator or producing an observable.
