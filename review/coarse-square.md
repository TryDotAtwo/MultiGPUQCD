# Seventeen stored blocks, 33 sources and the cost of squaring after projection

[Review](README.md) · [Domain-wall variants](hisq-domain-wall.md) · [Two-hop probes](pv-phases.md) · [Hermitian recovery](hermitian-ball.md) · [Five-dimensional convention](pv-gap.md)

**All 33 source offsets can be active even on a free SU(3) field with one coarse component per block.** For a wider class of gauge backgrounds the error from multiplying separately projected first-order operators has an exact covariant Laplacian form. It can be large even when the coarse first-order stencil was constructed perfectly.

## Apparent conflict in the record

[Cohen et al., pp. 5–7](https://arxiv.org/pdf/1205.2933#page=5) aggregate the entire fifth dimension. Their experiments include quenched two-dimensional U(1) and a six-flavor technicolor lattice. The latter gives about a factor four in the iteration comparison, with a cost proxy based on fine applications. Their conclusion states 17 sites for the squared coarse stencil. The timing proxy explicitly omits the cost of a coarse application. In Fig. 3 and its surrounding text the reported fifth extent is 8 while the stated blocking has fifth extent 16. These details prevent identifying all implementation choices from the paper alone.

[Boyle, SciDAC-5, slide 9](https://www.orau.gov/support_files/2023SciDAC/meeting/HEP/SciDAC5-USQCD-Overview_Talk_Peter%20Boyle.pdf#page=9) gives 33 for the two-hop PV product and 81 for the four-hop normal Schur product. [The later review, pp. 15–16](https://arxiv.org/pdf/2401.16620#page=15) records 9, 33 and 81 point patterns. Grid's [geometry](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L137-L181) with [two hops](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L213-L223) gives $1+8+24$ when every physical coarse extent exceeds two. The PV product need not be Hermitian, so it is useful to settle the same-mass normal case separately.

For an adjoint-paired operator, **storage** can be one center plus 16 representatives per site. The reverse coefficient comes from another row by adjunction. **Input dependence** still includes both signs. [Seventeen complete probes](hermitian-ball.md) is yet a third count under a specified probing interface. No source located here confirms which, if any, of these conventions explains the early statement.

## A 33-source witness

Take four-dimensional rectangular aggregates of widths $h_i\ge2$, at least three aggregates per periodic axis, and $L_s\ge2$ fully contained in each aggregate. Use free links, the unpreconditioned Shamir operator $D_m=I+D_W-U_m$, where $U_m$ is the chiral fifth shift with boundary coefficient $-m$. This is the $b=1,c=0$ instance of the [specified domain-wall operator](pv-gap.md). Use the Wilson normalization with height $0<M_5<2$. Prolong one scalar per block to a fixed unit spin-color vector on one fifth slice, constant in the four physical coordinates of the block, normalized by the square root of its volume.

The diagonal slice of $D_m^\dagger D_m$ has no cross term between $I+D_W$ and $U_m$ because they land on different fifth slices. The shift norm contributes only on site. In fine momentum coordinates the other term is spin scalar, with $a=5-M_5$,

$$
\left(a-\sum_i\cos p_i\right)^2+\sum_i\sin^2p_i
=a^2+4-2a\sum_i\cos p_i+2\sum_{i<j}\cos p_i\cos p_j .
$$

Each signed axial hop has coefficient $-a$. Each signed two-axis displacement has coefficient $1/2$. There are no same-axis distance-two terms. Set $w_i=1/h_i$. For the two axes to cross prescribed block faces simultaneously the fraction of possible starting sites is $w_iw_j$. For just one to cross and the other to stay inside it is $w_i(1-w_j)$. Therefore the projected coefficients are

$$
C_{\pm e_i\pm e_j}=\tfrac12 w_iw_j,\qquad
C_{\pm e_i}=w_i\left[-a+\sum_{j\ne i}(1-w_j)\right]
=-w_i\left[2-M_5+\sum_{j\ne i}w_j\right].
$$

All are nonzero, and the center is positive. The two-hop support is also an upper bound since two fine hops cannot cross two successive distinct boundaries on one axis. This proves sharpness for the class. It does not require that an adaptive basis be this particular vector. The nonzero coefficients persist under sufficiently small perturbations.

## Which product does a compact construction recover?

For any isometric prolongation $P$ and factors $D_\mu,D_m$, set $Q=I-PP^\dagger$. Then

$$
P^\dagger D_\mu^\dagger D_mP
=(P^\dagger D_\mu P)^\dagger(P^\dagger D_m P)
 +(QD_\mu P)^\dagger(QD_mP).
$$

At equal masses the second term is positive semidefinite and vanishes exactly for an invariant range. At different masses orthogonality of the residual ranges is enough and positivity is lost. Compact operators are legitimate preconditioners when used as such. The identity distinguishes them from exact projection of the product.

### Exact correction with arbitrary coarse links

Now take a spatial block-constant isometry $P_0$ retaining **all** spin, color and fifth coordinates, before any further restriction. In a chosen gauge put identity links inside each block. Give all links crossing a specified face the same arbitrary coarse SU(3) transport. Allow independent coarse links on every block and axis, including noncommuting ones. Gauge-transform the field and prolongator together if desired. This is a restricted fine-field family, richer than a flat field.

Let $T_i$ be the unitary forward coarse transport, $T_{-i}=T_i^\dagger$, and $\Pi_{\pm i}$ the complementary Wilson spin projectors. In a destination block let $f_{\pm i}$ mark the corresponding face. Each has mean $w_i$. Relative to an internal hop the external one changes the input by $(T_{\pm i}-I)$. Subtracting its block mean, the unresolved Wilson output is the sum of terms

$$
-(f_{\pm i}-w_i)\,\Pi_{\pm i}(T_{\pm i}-I)v
$$

with the common volume normalization. The centered masks for different axes have zero cross average by Cartesian independence. Opposite masks on the same axis have orthogonal spin ranges. Each mask has variance $w_i(1-w_i)$, and the two signs give the same squared transport difference. Summing both spin projections therefore gives exactly

$$
\mathcal L=(Q_0D_WP_0)^\dagger(Q_0D_WP_0)
=\sum_i w_i(1-w_i)(2I-T_i-T_i^\dagger),\qquad Q_0=I-P_0P_0^\dagger .
$$

No commutation of different transports was used. For constant Möbius coefficients write $D_m=I-U_m+D_W F_m$, $F_m=bI+cU_m$. The fifth-direction maps commute with block averaging, so the correction for the mixed product is $F_\mu^\dagger\mathcal L F_m$. A further local isometry $Z$ can compress **the corrected product** by $Z^\dagger(\cdot)Z$. Multiplying the two factors after that second compression would introduce another residual term.

The norm of $\mathcal L$ is at most $4\sum_i w_i(1-w_i)$, attained by a checkerboard coarse wave for free links and even coarse extents. For $4^4$ blocks it is 3 in this normalization. A constant free wave sees zero error. Testing only that wave could completely miss the difference. General fine gauge fields and adaptive bases need their actual residual product. The simple Laplacian formula is not presumed for them.
