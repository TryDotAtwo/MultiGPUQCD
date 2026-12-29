# What must cross a cut in a lattice operator?

[Review index](README.md) · [Actual buffer lengths](halo-bytes.md) · [Rank placement](placement.md) · [Delivery order](qphix-layout.md)

The number of elements packed per direction is one possible communication volume. A separate question is how much **independent input** has to cross a particular link if several destinations can cooperate. This matters when moving from MPI rank pairs to groups of GPUs with a shared network interface.

## Scope and prior work

Consider one application $y=A x$ at fixed coefficients, e.g. known links and phases. Fix the input and output ownership. Use arbitrary complex inputs, exact complex-linear messages with input-independent sizes and routes, and no information encoded in timing, addresses or prior messages from earlier applications. Inputs initially reside only on their owners. Charge a complex scalar once per directed edge traversed. Separate costs include coefficient distribution, any preprocessing, local arithmetic, storage, protocols and synchronization. This model gives a dimension count. It says nothing by itself about lossless bit coding, floating-point accuracy, runtime, or the entropy of physical input fields.

[Govindarajan, Chandrasekaran and Dewilde, Theorem 4.4 and Algorithm 2](https://arxiv.org/pdf/2402.13381) prove minimal generator sizes for tree quasi-separable (TQS) matrices in terms of Hankel block ranks and give the two-pass matrix-vector product. Their results apply to a partition tree even when the underlying matrix has couplings far beyond its edges. The following communication argument specializes that structure. A different question, the rate region for computing a function at the root from correlated random data, is studied by [Sefidgaran and Tchamkerten](https://arxiv.org/pdf/1312.3631). We assume no such source law.

For a set of owners $S$ define

$$H_S=A_{\bar S,S},\qquad r_S=\operatorname{rank} H_S.$$

Rows belong to outside outputs, columns to inside inputs. All statements below are directional.

* **Lower bound even with feedback.** Set the outside input to zero. Outside outputs factor through the entire transcript sent from inside to outside. Its dimension is at least $r_S$. Across a single cut, send coordinates of the input in the row space of $H_S$. This achieves the bound if processing within each side is unrestricted.
* **All tree edges together.** For an oriented edge let $S$ be the component behind it. Write $V_S$ for a matrix with orthonormal rows spanning the row space. At the sending vertex stack the identity on its own input and the incoming $V_C$ on each other incident component $C$ as a block diagonal $D$. Every row of $V_S$ restricted to $C$ is in the row space of $V_C$ because the outputs outside $S$ are outside $C$. Therefore $V_S=V_S D^\dagger D$. Transmit $(V_S D^\dagger)(D x_S)$. Similarly, each local output can be formed from the local input and the incoming messages. A pass to a root and one back out suffice. Both edge orientations achieve their own ranks. The transfer has orthonormal rows since $V_S D^\dagger D V_S^\dagger=I$, so a single exact transfer cannot enlarge the 2-norm of an error in its stacked input. This gives no bound on the relative error of a cancelling output or on basis construction, quantization, fan-out or arithmetic across the whole iteration.
* **Physical restriction.** Internal vertices must be able to perform the indicated maps. A switch that only forwards packets cannot implement an arbitrary generator. For cyclic networks each cut gives a necessary inequality. These inequalities alone do not furnish a schedule. For local stencil examples one can often select raw data and fixed spin bases instead of forming dense generators.

For a one-round direct scheme without relays, the corresponding bound for a particular sender and receiver is the rank of their own submatrix. Hold all other senders' inputs fixed. Summing these pairwise ranks is then valid. Summing overlapping cut bounds as if each consumed a distinct physical link need not be.

## Wilson and clover, one application

Take a rectangular source brick with split axes $J$ in four dimensions. On each such axis both the brick and the remainder of the periodic line have length at least two. Use the full lattice, nonzero hop weights, nonsingular color transport, four Euclidean spin components and Wilson parameter one. The exterior first-neighbor outputs each see at most one source in this brick. On-site terms, including clover, leave this cross block unchanged.

[Wilson projection](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_wilson.cuh#L18-L25) and [half-vector reception](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_wilson.cuh#L146-L158) contrast with [unprojected staggered data](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_staggered.cuh#L34-L48) and the [three-face improved caller](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_improved_staggered.hpp#L151-L162). The [HiRep GPU study, §2](https://arxiv.org/pdf/2405.19294) is another route into the choice of spin representation and communications.

Normalize each spin projector to $P_j=(I+\sigma_j\gamma_j)/2$, with sign $\sigma_j=\pm1$. Send coefficients in an orthonormal basis of its range. At a site touching $k$ outward faces the spin Gram matrix is

$$G=\sum_j P_j=\tfrac12(kI+\sum_j\sigma_j\gamma_j),\qquad
\operatorname{spec} G=\left\{\tfrac{k+\sqrt k}2,\tfrac{k-\sqrt k}2\right\}.$$

For $k>0$ each value has multiplicity two by anticommutation, Hermiticity and zero trace of the signed gamma sum. An invertible color factor on each output preserves the ranks, though it may change singular values. For $k=1$ two spin components suffice. For $k\ge2$ the map has full column rank. With two distinct axes the stacked normalized spin projections have condition number $1+\sqrt2$. It is sufficient to send the original spinor to a common destination at $k\ge2$, avoiding any inverse fit. A change of spin basis alone cannot lower rank. Restoring the actual normalization, sign, link placement, boundary phase and arithmetic order is still required.

Let $n_k$ count sites touching $k$ outward faces. Then

$$\sum_k n_k z^k=\prod_{i\in J}(\ell_i-2+2z)\prod_{i\notin J}\ell_i.$$

In **half-spinors**, a separate unicast per directed face sends $F=\sum k n_k$. A shared cut needs exactly $M=2(V-n_0)-n_1$, since the sites occupy disjoint exterior row sets. Save $n_3+2n_4$. The common two-face intersection saves nothing. On a fully split equal brick, $(F-M)/F=4(\ell-1)/\ell^3$. The fraction is 50% at extent two, 18.75% at four and 5.46875% at eight. These are geometric examples under the length conditions, irrespective of restrictions of a particular code. If there are at most two split axes, $F=M$ identically.

## Improved staggered with a straight three-link term

In the pinned QUDA source the [one-link read](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_staggered.cuh#L195-L221) and [long-link read](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_staggered.cuh#L229-L250) both multiply a full color vector. The [negative hop](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_staggered.cuh#L257-L278) accesses the larger halo for the improved case. Consider all such hops enabled, source lengths at least three and exterior lengths at least six in every split axis. Assume the long coefficient times its transport is invertible on each crossing, with no change in action, and no diagonal hops.

For each face fix transverse coordinates in the brick. At exterior distance three the far hop determines the boundary input. At distance two it determines the next input. At distance one subtract the known nearest contribution to recover the third input. There is no contribution from another axis of this brick to those outputs. Thus every input within three layers of **any** face is identifiable. Conversely sending just that union suffices. This proof also works if a nearest link is singular. If the Naik coefficient vanishes, use the actual shorter operator.

In **color vectors**, with $A_i=V/\ell_i$,

$$F=6\sum_{i\in J} A_i,\qquad M=V-\prod_{i\in J}\max(0,\ell_i-6)\prod_{j\notin J}\ell_j.$$

| Fully split brick | Wilson $F$ | Wilson $M$ | Naik $F$ | Naik $M$ |
|---|---:|---:|---:|---:|
| $4^4$ | 512 | 416 | 1,536 | 256 |
| $8^4$ | 4,096 | 3,872 | 12,288 | 4,080 |
| $16^4$ | 32,768 | 32,288 | 98,304 | 55,536 |
| $32^4$ | 262,144 | 261,152 | 786,432 | 591,600 |

For three colors at $8^4$ in FP32 these idealized outgoing payloads are 196,608 to 185,856 bytes for Wilson, 294,912 to 97,920 for Naik. A phase or nonzero overall scale cannot create a further rank saving. For either odd-hop stencil restrict the input to one parity and the output to the other on a bipartite lattice by counting sites of the appropriate parity in the proof. The totals halve on these even bricks with both signs present. The count for independent right-hand sides multiplies by their number. A general five-dimensional action or a fused Schur complement needs its own cross block.

## Where could the savings actually occur?

Partition the destination faces of a single source into mutually communicating groups. For a group let $d_i$ be the number (zero, one or two) of its selected signs on axis $i$. For Wilson replace the generating polynomial by $\prod_i(\ell_i-d_i+d_i z)$. For Naik replace the interior volume by $\prod_i\max(0,\ell_i-3d_i)$. This follows by restricting the preceding row sets to the group's targets. Add the resulting $M$ over groups if no forwarding across groups is permitted. These are tight counts for this source given cooperation within groups. When jointly combining contributions from many sources the relevant matrix includes all their columns together.

* A regular Cartesian distribution with a different remote node for each face of a rectangular node domain has no cross-face savings from these two schemes. This remains true with many devices on each destination node if each only needs one face. With one destination for both signs of a single split axis and length at least six, the two layers of width three are disjoint too.
* Suppose four positive neighbors share one remote node and four negative neighbors another, with all eight neighbors distinct. At $8^4$ each group needs 3,471 Naik vectors instead of 6,144, or 2,018 Wilson half-spinors instead of 2,048. Combining eight faces behind one common **computing** relay attains the table's single-cut value. These are conditional comparisons with the same ownership. Changing the placement to realize a grouping can enlarge other cuts or move previously local edges onto the network.
* If each destination needs its own copy, local fan-out, projections, memory reads and remote writes still cost time. Placing the relay on a slow path can make the entire step slower. Sending raw data also assumes the receiver has the right links and reproduces the boundary and precision conventions. A reduced transfer precision with per-face norms, or projection before rounding, can change the operator actually evaluated.

[Bienz, Gropp and Olson, §4.1](https://arxiv.org/pdf/1612.08060) explicitly remove duplicate data in node-level sparse exchanges and distribute work locally. [Lockhart et al., Figs. 4.3 and 5.1](https://arxiv.org/pdf/2209.06141) distinguish a model of duplicate removal from measured SuiteSparse communication on Lassen. Host staging with a split across processes often won. Standard exchange was competitive or best for low counts of nodes contacted or GPUs, and splitting via multiple device accessors underperformed their other split strategy. [Pearson et al., §IV](https://carlpearson.net/pdf/20200522_pearson_iwapt.pdf) show a 20% placement effect in a deliberately asymmetric Summit stencil case and much less room when exchanges have similar sizes. These are precedents for mechanisms and reversals, with different stencils, hardware and message distributions from the cut calculation.

For a bandwidth-limited common link of rate $B$ and $b$ bytes per counted vector, $\Delta=(F-M)b/B$ is the change of its ideal serialization term. For equal message startup, fixed routes and a pure bandwidth model, saving any of it requires exposure on the critical path. With exposed benefit $g$, extra local and scheduling time $c$, and setup $K$, the condition over $N$ uses is $N(g-c)>K$. If startup, contention, overlap or the routes change, recompute the entire path including the slowest recipient. Without a relevant time model the count supports ruling out a mechanism with zero savings and identifying possible large effects. It cannot rank actual machines. Neither minimal generators nor a performance win for the joint QCD scheme are established by the cited GPU benchmarks.
