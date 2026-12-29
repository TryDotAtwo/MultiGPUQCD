# What batching powers can save on a lattice

[Review index](README.md) · [Cut ranks](halo-rank.md) · [Krylov stability](precision-and-reductions.md) · [Two-link smearing](two-link.md) · [Domain decomposition](domain-hmc.md)

[Demmel, Hoemmen, Mohiyuddin and Yelick, §§3–4](https://bebop.cs.berkeley.edu/pubs/mohiyuddin2008-ipdps-akx.pdf) distinguish latency from bandwidth in a matrix powers kernel. In their one-dimensional tridiagonal example, exchanging a wider layer once can replace repeated synchronizations. In a lattice spin operator, multiplying halo depth by the usual spinor size may miscount independent data in either direction. Here are exact-arithmetic checks for a pair of communicating domains. They use the linear model of the [companion note](halo-rank.md), with unchanged coefficients and identical partitions for inputs and outputs. They are derived comparisons, with no assumption that a cited implementation runs these schedules.

## Joint output versus final output

Partition sites into $S,T$. Write $L=A_{SS}$, $H=A_{TS}$ and $K_p=(A^p)_{TT}$, so $K_0=I$. For $p>0$,

$$(A^p)_{TS}=\sum_{j=0}^{p-1} K_{p-1-j}\,H L^j.$$

Classify paths by the first step that leaves $S$. The subsequent path may return any number of times, which is why replacing $K_p$ by $(A_{TT})^p$ in this expression is generally wrong. Stack the formulas for $p=1,\ldots,q$. The resulting map is a block triangular matrix with identity diagonal multiplying the observability matrix

$$\mathcal O_q=[H^\top,(HL)^\top,\ldots,(HL^{q-1})^\top]^\top.$$

Thus the **exact** one-direction message dimension for all $q$ outputs is $\operatorname{rank}\mathcal O_q\le q\operatorname{rank} H$. A nonsingular triangular change from powers to a full family of fixed polynomials of successive degrees preserves it. A sole final polynomial may cost less. A residual-dependent change of operator, inner stopping decision, global dot product or mixed-precision rounding step does not follow this identity for a fixed linear $A$.

An instructive upper construction factors $H=U V$ at full rank. The sender computes the $q$ terms $V L^j x_S$ with zero exterior values and can send the bundle once. The receiver needs the contribution $K_p x_T$ and the responses $K_{p-1-j} U$ to this boundary history. Both contributions generally require knowledge of the other side of the cut. An alternative evaluation evolves the part in $T$ coupled to a zero-initialized copy of the needed strip in $S$, adding $U V L^j x_S$ as forcing in $T$ at step $j+1$. This follows by subtracting $L^j x_S$ from the evolving field on $S$. The method can replicate coefficient storage and redundant work, but handles paths that leave and return. A factorization of the stack gives the minimal count when its rows are dependent. One message per direction may still require staging, scheduling and extra working space.

## Exact slab counts

Cut a periodic lattice into two slabs along one axis. Include all transverse coordinates of area $a$ in each layer. Suppose each slab has length at least $2 h q$, with $h$ the **actual** normal reach per application. The two interfaces then have disjoint support to the stated depth. Count one interface and one direction, using full fields and $N_c$ colors.

For any polynomial of degree $q$ with nonzero leading coefficient the farthest coupling crosses exactly $hq$ layers. Restrict the inputs to depths $s=0,\ldots,hq-1$ and choose corresponding outputs at exterior distances $hq-s$. Inputs deeper than $s$ cannot reach that row. At equality only paths with maximal normal displacement at every step contribute. The resulting triangular minor gives a lower bound matching the sequential communication upper bound in the following cases.

| Application | $h$ | Nonzero diagonal of the minor | Required complex scalars |
|---|---:|---|---:|
| Unpreconditioned Wilson $D$, with or without on-site clover | 1 | Same spin projector each step, product of invertible transports, restricted to the projector range | $2N_c a q$ |
| Straight-link staggered with nonvanishing invertible three-link block | 3 | Product of long transports and nonzero weights | $3N_c a q$ |
| Spatial two-link smearing step on an active slice, nonzero width, split spatial axis | 2 | Product of invertible two-link terms | $2N_c a q$ |
| Wilson normal operator $D^\dagger D$ under the condition below | 1 | Product of invertible whole-layer maps | $4N_c a q$ |

Consequently even the last result alone needs as many scalars across this cut as the whole history under these conditions. Packing $q$ full-spinor layers for Wilson $D$ would use twice the lower bound. A pure latency improvement remains possible. For a thin slab, a sparse source restricted to one invariant sublattice, or multiple split axes, re-evaluate the rank. A face argument cannot charge the same independent input several times on one common link.

## Why a normal operator needs one full layer

Use lattice units, $r=1$, standard unweighted Wilson links and a per-site matrix $C$ for any additional local term. Choose a cut normal to an axis with projectors $P_\pm$. Write $D_{ii}=B_i$ for the entire layer operator, $D_{i,i+1}=-P_-U_i$, $D_{i+1,i}=-P_+U_i^\dagger$. Here $U_i$ contains color transport, including possible unit phases, and commutes with spin. A common nonzero scalar normalization is immaterial.

The straight two-layer term of $D^\dagger D$ vanishes because $P_+P_-=0$. The neighboring-layer term is

$$-(B_i^\dagger P_- U_i +P_+ U_i B_{i+1}).$$

Order spin subspaces as $(-,+)$. The upper right block is zero. Up to sign the diagonal blocks are $(B_i)_{--}^\dagger U_i$ and $U_i(B_{i+1})_{++}$. Hence a sharp test for an invertible crossing is invertibility of these two projected layer matrices. For unitary gauge transport, real mass parameter $m_0$ and $C=0$, each is, before adjunction and multiplication by $U_i$,

$$(m_0+4)I-\tfrac12\sum_{\nu\perp i}(T_\nu+T_\nu^\dagger).$$

The tangential gamma terms drop out between equal projectors and $T_\nu$ is the unitary covariant shift. The lower bound on its Hermitian part is $(m_0+1)I$. Thus $m_0>-1$ suffices in this normalization. Adding projected on-site terms of norm strictly below this margin also suffices. This is not a mass prescription. At $m_0=-1$ with free links and periodic transverse directions a constant transverse mode makes the projected layer singular. The full-rank conclusion really needs a hypothesis. Other phases, field rescalings, a chemical potential, or a different preconditioner require their own block analysis.

This explains why removing the second layer does not automatically halve traffic. Two projected exchanges already spend one full layer of words. In the pinned QUDA [Wilson full-field product](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_wilson.cpp#L49-L68) and [clover full-field product](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_clover.cpp#L58-L76), the normal product uses a temporary, then the adjoint. [Forward](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_wilson.cuh#L139-L166) and [backward](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_wilson.cuh#L174-L201) hops reverse projector signs in the adjoint. A direct composite kernel might remove an intermediate write and a synchronization. It can also introduce new diagonal peers across several split axes, change link traffic, and produce different roundoff.

## Even-odd Schur products require a separate argument

Take an even periodic lattice, standard unweighted Wilson with $\alpha=m_0+4>3$, and write $D=\alpha I-K$. Up to nonzero scaling the even Schur operator is $S_e=(\alpha^2 I-K^2)_{ee}$. See the [parity-dependent two-stage call](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_wilson.cpp#L114-L137). One normal layer has $a/2$ even sites. For degree $q$ in $S_e$, the extreme $2q$ straight hops give the same projector minor on that half-layer, hence $2qN_c a$ scalars per interface, assuming slab widths at least $4q$.

For $S_e^\dagger S_e$ the direct four parity hops per application give the **upper** bound $4qN_c a$ per interface. A chain of four equal-direction hops has a zero middle projection. Counting four complete layers according to reach alone is unjustified. Here is a way to settle the dimension generically, taking widths at least $8q$ to separate the interfaces even before cancellations.

1. At the free field in momentum space put $w=\sum_\perp\cos p_j$, $s^2=\sum_\perp\sin^2 p_j$, $c=\cos p_n$ for normal momentum $p_n$. The hopping symbol is $(w+c)I$ plus an anti-Hermitian gamma combination of square $-(s^2+1-c^2)I$. Before restriction to even sites the normal product is scalar with symbol
   $$\alpha^4-2\alpha^2\big[(w+c)^2-s^2-1+c^2\big]+(w^2+2wc+s^2+1)^2.$$
2. The coefficient of a two-layer shift is $w^2-\alpha^2$. It is strictly negative, since $|w|\le3$, and preserves transverse parity. Its restriction to either transverse parity is invertible. No higher harmonics occur. The triangular minor for degree $q$ now has $2q$ full layers of $a/2$ sites each, attaining $4qN_c a$ even for only the final polynomial.
3. The witnessing determinant at the free field is nonzero. The determinant for the same rows and columns is real analytic in the gauge links (apply this to its squared modulus). On the connected product of SU groups it remains nonzero on an open dense set. Thus the count is exact **generically**. A particular configuration may have additional structure. There is no condition-number guarantee from this argument, and the full free-field symbol cannot be used at general gauge links.

The same witness transfers to analytic clover terms vanishing on free links, with ordinary site-local invertible preconditioning that reduces there to scalar rescaling, and with at most four projected crossing stages. For rational local inverses clear their nonzero denominators in the minor. Check the factorization first. The [clover asymmetric, symmetric and adjoint orderings](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_clover.cpp#L174-L221) distinguish which side of a hop receives a local inverse. A singular local block or a changed free normalization can invalidate this extension.

## A useful contrast with the exact propagator

As in [TQS, Proposition 4.8](https://arxiv.org/pdf/2402.13381), for invertible $A$ the directional rank of $(A^{-1})_{TS}$ equals that of $A_{TS}$ with identical site ownership. Indeed $A$ bijects vectors supported in $S$ that stay in $S$ with vectors in $S$ whose inverse images stay in $S$. This identifies the two kernels and proves equality even if the principal blocks are singular. The inverse may be dense and its generators expensive. This observation supplies no cheap preconditioner and no license to loosen the true physical residual.

In [QUDA CA-GCR](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_ca_gcr.cpp#L287-L310) the basis is built before the block coefficient update. [The power basis](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_ca_gcr.cpp#L32-L49) shares vector storage, and [spectral initialization](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_ca_gcr.cpp#L214-L234) can add work for a different basis. These choices address distinct costs from halo latency. A useful comparison includes setup and any spectral estimates, live fields, recurring halos, collective synchronization, extra operator work, attainable residuals and the iteration count. For the slab cases above, a proposal justified by sending fewer **independent complex scalars** than the table with unchanged inputs and exact linear communication is ruled out. Reducing startups, redundant reads, precision under a valid error contract or the number of required powers remains a separate possibility.
