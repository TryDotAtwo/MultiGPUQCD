# Assembling the 33-point product from one-hop pieces

[Review](README.md) · [Why the product matters](coarse-square.md) · [Phase probes](pv-phases.md) · [Hermitian probes](hermitian-ball.md) · [Twists](twist-projection.md) · [Halo units](halo-bytes.md)

**A factor-aware implementation can assemble the exact unpreconditioned domain-wall Galerkin product without sending waves through the full product.** The schedule below uses one split forward pass over the basis plus wall work and an exchange of partial coarse matrices. It trades repeated stencil calls for segmented dense products. Counts describe an algorithm, without claiming a speedup or priority.

## What is already implemented?

* In Grid's [example product](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L129-L141), the physical matrix acts first and the regulator adjoint second. [The first coarse construction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/PVdagMMultiGrid.h#L332-L349) calls the projector with selectable communication precision. For the [single-RHS fine interface](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L995-L1029) the basis is block orthonormalized and imported, then [the nested loop](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1044-L1071) applies the product for every basis column and wave, batches projections and transforms the results. Full two-hop support gives $33r$ product applications for rank $r$. This is a fine-column count even when an interface batches calls.
* The [older design comments](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L313-L335) consider padding, eliminating repeated applications and treating intermediate stages separately for the **four-hop Schur** case. They point out the $\left((4+8)/4\right)^4=81$ volume multiplier for naive depth-four padding. [Boyle and Yamaguchi, Algorithm G](https://arxiv.org/pdf/2103.05034#page=12) explicitly exclude extra fine multiplies introduced by implicit application of that wide coarse operator from one of their comparisons.
* QUDA already assembles links using [basis ghosts](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/coarse_op.cuh#L1098-L1114), [UV and VUV operations](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/coarse_op.cuh#L1222-L1247) and, where permitted, [reversal](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/coarse_op.cuh#L1437-L1448). [Grid optimization work at Lattice 2018](https://pos.sissa.it/334/032/pdf#page=3) shows how ownership of a reduction changes block projection cost. [Cohen et al.](https://arxiv.org/pdf/1205.2933#page=5) coarsen a squared DWF operator. [Brower et al.](https://arxiv.org/pdf/2004.07732) build a coarse domain-wall operator from a coarsened kernel. These are important precedents for locality, factorization and operator choice. They do not by themselves establish performance of the following mixed five-dimensional assembly.

## Factor before summing

Take one local block basis $P_I$ with $r$ columns on aggregate $I$, supported there and spanning the fifth extent $L\ge2$. Each rectangular physical width $h_i$ is at least two. For fine output site $y$ including its fifth coordinate, write

$$
Y^\nu_{yI}=(D_\nu P_I)(y),\qquad
C_{IJ}=\sum_y (Y^\mu_{yI})^\dagger Y^m_{yJ}.
$$

Each tile has 12 spin-color rows. This is the row expansion of $P^\dagger D_\mu^\dagger D_m P$. The intermediate index runs over **every** fine row, including rows outside $I$ and $J$. No intermediate projector has been inserted.

1. At $y$ in aggregate $K$, put all local and internal-hop contributions into one central tile. Keep each hop crossing an aggregate face as a separate tile labelled by its source aggregate. Each directional hop is evaluated once per basis column and required mass input. Sending a single already-summed output loses the required labels.
2. Accumulate ordered tile products to $(I,J)$, grouping over fine sites with the same labels before writing a coarse matrix. For a normal product each unordered pair suffices, placing the adjoint at the reversed entry. A mixed product needs both orders wherever the two factors differ.
3. If winding phases may vary, keep the lifted displacement and relative winding of the two legs. Otherwise fold coincident endpoints after including their actual boundary factors. A shift $\sigma I$ of the fine product adds $\sigma P^\dagger P$, a coarse diagonal for block-local $P$ and $\sigma I$ for an isometry.

Any two source labels at the same output differ by zero, a face or two different faces. This produces the [full 33 offsets](coarse-square.md), including paths turning at aggregate edges. Small periodic grids may identify endpoints. The construction needs individual hop pieces, a stronger interface than the one used for [the 17-wave bound](hermitian-ball.md). There is no contradiction with that lower bound.

## Work in dense dot products

Let $p_i=2/h_i$, $q=\sum_i p_i$ and $u=\sum_{i<j}p_ip_j$. A uniform average over fine rows is just a counting device. A site touches one external neighbor on axis $i$ on a fraction $p_i$ of the sites. These masks factor over axes. With $k$ the number of tiles including the center,

$$
\langle k^2\rangle=1+3q+2u,\qquad
\langle k(k+1)/2\rangle=1+2q+u.
$$

A crossing Wilson term has spin rank two and color dimension three. Its tile can be stored as $V_d F_d$ with a fixed $12\times6$ spin-color isometry and a $6\times r$ tile, absorbing normalization into $F_d$. For different directions contract $F_d^\dagger(V_d^\dagger V_e)F_e$. For center against face project the center onto the same six rows first. Thus each noncentral pair needs six rows in its $r\times r$ product, plus linear-in-$r$ transforms. The central pair still needs twelve.

Count in units of $12r^2$ complex multiply-adds per fine row. Count a full matrix on self pairs even where triangular storage would save work. The unordered and ordered counts are respectively

$$
T=1+q+u/2,\qquad F=1+3q/2+u .
$$

For the [full Möbius action](pv-gap.md), [only the two wall coefficients](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L157-L174) change with mass. [The fifth shift](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5Dcache.h#L71-L80) acts before [the four-dimensional Wilson operator](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L303-L318), which preserves slice. With identical basis and other parameters, both tile sets agree off the two wall outputs. Assemble the Hermitian part using unordered pairs on the other slices and ordered pairs at the walls. Never symmetrize the full mixed product.

| Physical block | $T$ | $F$ | One mixed product at $L=24$, $T+(2/L)(F-T)$ | Wave projection alone |
|---|---:|---:|---:|---:|
| $4^4$ | 3.75 | 5.5 | 3.896 | 33 |
| $2^4$ | 8 | 13 | 8.417 | 33 |

The right column counts the same dense dot products for 33 projections. It omits phase inversion and the 66 fine actions per basis column. The other columns omit constructing and transforming the tiles, completion by adjunction, accumulation and reshaping. The table gives neither FLOP/s nor a time ratio. Particularly for small tiles, fewer operations can come with poorer GPU utilization.

### Multiple masses

With $E=\partial D_m/\partial m$ and fixed links, fifth coefficients and basis, $D_m=D_1+(m-1)E$ exactly. A fixed left PV needs only $C_{11}$ and $G=P^\dagger D_1^\dagger EP$ for any physical mass. For two real variable masses add $H=P^\dagger E^\dagger EP$,

$$
C_{\mu m}=C_{11}+(m-1)G+(\mu-1)G^\dagger+(\mu-1)(m-1)H.
$$

A schedule forming $C_{11}$ everywhere and $G$ at both walls costs at most $T+2F/L$ in the same units. Charge the separate stored coefficients. For Shamir $c=0$, the derivative is spatially local, so $G$ has at most nine offsets and $H$ is block diagonal. For general Möbius coefficients the derivative can hop. Basis rotations within each aggregate transform the stored coefficients on both sides. A changed subspace, gauge field or implicit mass dependence of other parameters invalidates this reuse. Good convergence at a new mass needs separate evidence.

## A distributed schedule with no rank-diagonal messages

Assume aggregate-aligned rectangular subdomains, local fifth direction, resident gauge data including any needed link ghosts, and full directed output rows stored at their owners. Count complex payload entries per oriented process face **per touching aggregate** with $A_i=\prod_{j\ne i}h_j$ fine sites per slice. No sharing between separate waves is credited to the reference.

* Send projected one-hop face spinors for $6rLA_i$ entries. A second mass needs at most two additional slices, $12rA_i$, and no extra off-rank spinor for a local Shamir derivative. Ordinary plus wall exchange can be packed together.
* For each row label $I$ across the face from $K$, accumulate the contributions from outputs in $K$ before returning them to the owner of $I$. The possible column labels are $I$, $K$ and the six signed transverse neighbors of $K$. The opposite face on the same axis cannot touch the same site for $h_i\ge2$. Send at most $8r^2$ entries for **one** assembled product. Even when the column lies on a third rank, the row owner is a face neighbor of the output owner. That third rank has already supplied its tile in the first stage.
* All remaining rows accumulate locally. Hermitian contributions used in both directions can be sent to their individual row owners in the second stage. This requires no extra remote read of a completed adjoint. Storing separate mass or winding coefficients can enlarge the return message.

A sufficient payload comparison at equal word size is

$$
6r(L+2)A_i+8r^2 < 66\cdot 6rLA_i .
$$

For $r=60,L=24,h_i=2$ on all axes the two sides are 103,680 and 4,561,920 complex numbers, a factor 44 in this model. A fused reference with reused halos, smaller communication words or a different operator changes that denominator. The two stages themselves are dependent. Network startups, concurrent directions, memory traffic and the distribution of work between ranks matter.

## When could this change the campaign?

[Grid's developer record](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L69-L72) gives 83% fine applications and 12% projection **within** a coarsening implementation. [A trace](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L156-L176) records 30.695 seconds for 1980 products. [A two-level study](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L36-L50) also reports roughly 4100 seconds to build 60 near-null vectors and 300 seconds for a solve. These scopes are different. Even removing 30.695 seconds would matter little beside a fresh setup of that size. Repeated rebuilding with [a retained subspace](grid-replay.md), many parameter values or a memory limit could change that decision.

A practical layout can group by orientation and row destination, use a segmented Gram accumulation and tile the basis dimensions to fit live memory. If a tile of columns is discarded before forming all its cross products, recomputation or a spill is required. Include that cost. The method is attractive only if it beats the best feasible direct, wave or compact alternative over the remaining applications with the required accuracy. Check the final Galerkin action at the precision the solver needs. [Grid's seeded action comparison](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/PVdagMMultiGrid.h#L462-L481) is useful evidence for that input but cannot bound all directions. For an opaque operator, a different Schur support or inadequate storage, keep the applicable general recovery path.
