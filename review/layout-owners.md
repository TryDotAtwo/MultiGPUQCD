# A common layout question from registers to nodes

[Library design](library.md) · [Matrix instructions](matrix-engines.md) · [Multiple sites and cut rank](halo-rank.md) · [Plan generation](plan-generation.md)

**Given a value, which execution groups already have it and which need it?** The same question occurs when moving a fragment to a matrix instruction, forming a halo, splitting the grid by source, changing multigrid communicators or returning a distributed correlator. In the pure-copy model below all nested receive-volume lower bounds can be attained together. Movement *time* still depends on the schedules, arithmetic and actual topology.

## Evidence at different scales

* [Linear Layouts, §§3–5](https://arxiv.org/pdf/2505.23819#page=4) maps bits of register, lane, warp and block identifiers to tensor coordinates over $\mathbb F_2$. The map may be many-to-one. Binary extents alone cannot describe every ragged boundary or ordinary integer carry. In Triton, [coalescing](https://github.com/triton-lang/triton/blob/7b35e54aea340b84b74a02c2cbf010e385bea89e/lib/Dialect/TritonGPU/Transforms/Coalesce.cpp#L77-L110) uses axis information. [Layout propagation](https://github.com/triton-lang/triton/blob/7b35e54aea340b84b74a02c2cbf010e385bea89e/lib/Dialect/TritonGPU/Transforms/RemoveLayoutConversions.cpp#L48-L62) starts at [selected operations](https://github.com/triton-lang/triton/blob/7b35e54aea340b84b74a02c2cbf010e385bea89e/lib/Dialect/TritonGPU/Transforms/RemoveLayoutConversions.cpp#L227-L239). [Lowering](https://github.com/triton-lang/triton/blob/7b35e54aea340b84b74a02c2cbf010e385bea89e/lib/Conversion/TritonGPUToLLVM/ConvertLayoutOpToLLVM.cpp#L44-L114) distinguishes register, shuffle and shared-memory conversions. [Figs. 7 and 9](https://arxiv.org/pdf/2505.23819#page=12) report up to 3.93-fold improvement for certain conversions on GH200, while application ratios span 0.96–1.40 on GH200, 0.97–1.37 on RTX 4090 and 1.00–1.03 on MI250. A conversion win does not predict the whole application.
* [CuTe layout algebra](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/cute/02_layout_algebra.html) uses hierarchical shapes and strides. [Composition](https://github.com/NVIDIA/cutlass/blob/c01754ffdfe8dfb16b5e26b73ffea8028f687a55/include/cute/layout.hpp#L1072-L1105) has divisibility conditions. The caller supplies an [instruction atom, thread arrangement and permutations](https://github.com/NVIDIA/cutlass/blob/c01754ffdfe8dfb16b5e26b73ffea8028f687a55/include/cute/atom/mma_atom.hpp#L531-L554). [Fragment construction](https://github.com/NVIDIA/cutlass/blob/c01754ffdfe8dfb16b5e26b73ffea8028f687a55/include/cute/atom/mma_atom.hpp#L291-L315) and [a matching copy layout](https://github.com/NVIDIA/cutlass/blob/c01754ffdfe8dfb16b5e26b73ffea8028f687a55/include/cute/atom/copy_atom.hpp#L424-L428) propagate this information, subject to [copy compatibility](https://github.com/NVIDIA/cutlass/blob/c01754ffdfe8dfb16b5e26b73ffea8028f687a55/include/cute/atom/copy_atom.hpp#L201-L206). This is powerful machinery for deriving an implementation given a choice. It leaves the choice among different arithmetic and storage routes open.
* [NCCL M2N, §§III–V](https://arxiv.org/pdf/2610.07516#page=3) infers transfer regions and separates network injection from local fan-out. The reported v0.2 scope includes at most one sharded mesh axis per layout and disjoint source and destination meshes. [The 256-GPU training example](https://arxiv.org/pdf/2610.07516#page=8) reduces weight synchronization from 5.78 to 2.77 s but step time from 19.68 to 17.18 s. Its asynchronous timings are informative about accounting. They are not QCD performance data.
* [SCCL](https://arxiv.org/pdf/2008.08708#page=3) distinguishes latency and bandwidth optimality within a collective model. [TACCL](https://arxiv.org/pdf/2111.04867#page=3) lets a communication sketch restrict synthesis. For an unfamiliar topology the sketch needs a justification, as does any decision to omit staging, other peers or another communication primitive.

## A hierarchy of owners

Take a tree of **nested execution groups**. For example, leaves are lanes, then subgroups, blocks, devices, nodes and a cluster. A group is a set of leaves. A physical network need not be a tree. This hierarchy describes containment, not routes on that network.

Each logical value $v$ has size $b_v$, a nonempty set of initial holders $S_v$ and a set of required holders $D_v$. Give different versions and independent components different identities. Copies within a leaf count once. Allow exact copying and forwarding of received values, adequate temporary storage and arbitrary logical transfers between leaves. No arithmetic reconstruction, encoding across values, dropping a required holder or reading another hidden copy is allowed. Count a delivery into group $g$ if its destination belongs to $g$ and its sender does not. Do not count intermediate network hops as additional copies in this model.

For every non-root group the minimum incoming bytes are

$$
L_g=\sum_v b_v\,\mathbf 1\{D_v\cap g\ne\varnothing,\ S_v\cap g=\varnothing\}.
$$

**Simultaneous attainment.** Each term requires an arrival. For one value start at the root with an available copy. In a group with a copy, each child with an initial copy serves its own descendants. For every child needing the value with no copy yet, send once from within the parent to any required leaf in the child. This delivery also seeds all empty groups along the receiving path. Recurse with that leaf available. A group with its own initial copy never requires an arrival from outside it, including when an ancestor had to serve other children. An empty group with demand is entered exactly once and an empty group without demand is never entered. Repeat independently over values. Thus all $L_g$ are achievable together under the model. In particular this also minimizes every nonnegative weighted sum of these logical arrivals.

Without forwarding, or if an instruction requires simultaneous broadcast from a specific lane, the lower bound can remain valid while this construction is illegal. If a compiler may recompute a value or send a lower-rank equivalent instead, change the problem first. See [linear cut rank](halo-rank.md) and [adjoint accumulation](action-compiler.md).

## Count a regular layout by small matrices

At one level let values be indexed by a finite abelian group $V$, groups of owners by $G$, and values have equal size. Suppose the **sets of groups** holding and needing $v$ are

$$
S(v)=A_s v+b_s+H_s,\qquad D(v)=A_d v+b_d+H_d
$$

with homomorphisms $A_s,A_d:V\to G$, offsets $b_s,b_d$ and subgroups $H_s,H_d$. This covers replication without choosing an arbitrary single holder for each value. Let $\pi$ project onto the quotient $G/(H_s+H_d)$, $D_0=\pi(A_d-A_s)$ and $c=\pi(b_d-b_s)$. The minimum number of value arrivals summed over groups at this level is

$$
|V|\,|H_d|-\mathbf 1_{-c\in\operatorname{im} D_0}\,|\ker D_0|\,|H_s\cap H_d|.
$$

Indeed the number to subtract counts the intersection of the two cosets for every value. It is empty unless $D_0 v=-c$, and otherwise a coset of $H_s\cap H_d$. A soluble equation has exactly $|\ker D_0|$ solutions. This gives the formula even for unequal replication factors. It can be applied separately to disjoint regular pieces of a field. For masks, ragged tiles, mixed-radix carries or arbitrary owner tables where the form does not hold, use exact set intersections on the valid coordinates. Never infer that padded lanes require physical communication.

For a surjective binary linear layout $L$ from positions to logical coordinates and group projection $P$, choose any right inverse $R$ of $L$. The holders of $v$ project to $PRv+P\ker L$. Replacing $R$ changes only the representative. For unique owners, zero offsets and $k=\operatorname{rank}(A_d-A_s)$, the fraction that must enter from outside its required group is $1-2^{-k}$. At a higher level, recompute after projection. [Linear Layouts, §5.4](https://arxiv.org/pdf/2505.23819#page=9) also uses a right inverse to generate conversions. Counting missing **values** is different from minimizing emitted instructions, register pressure or memory bank conflicts.

For instance, exchanging a local bit with a bit selecting a lane within the same subgroup moves half the valid values across lanes and none across subgroups on the full binary domain. Exchanging it with a device-selecting bit moves half across devices if there is a single holder. If both devices in each such pair already hold a copy, the device term vanishes. The local lane conversion need not vanish. This is why a single stride or a preference for coalescing is insufficient to choose a distributed representation.

## What this can decide for QCD

* Build the owner sets for the **actual** source, colour, spin, parity, fifth-coordinate, path and batch indices. Compute support on the physical boundary map before taking the union. For a full spinor and a projected half spinor use the proper algebraic relation instead of labelling them copies. An optional extra field for a matrix-instruction route can change capacity and conversion cost, as in [QUDA](matrix-engines.md).
* In a split-grid solve, independent groups might all need a gauge field while each needs only some source columns. Count each newly required gauge replica once until invalidation. Compare redistributing the full fields, generating the sources directly at their owners, and retaining a distributed source layout. Re-evaluate memory with the solver workspace and the final contraction alive.
* For groups with a justified incoming capacity ceiling $B_g$, $L_g/B_g$ lower-bounds time when all those bytes must use that resource during the priced interval. Use the maximum of simultaneous lower bounds. A sum over hierarchy levels can double-count the same packet. A measured rate is usually a forecast and may be below a valid capacity ceiling. Account separately for shared injection, routing, lifetimes, overlap, staging and synchronization. A fast plan can deliberately move more data along an uncongested path.

A planner can use these tests to reject a conversion that cannot beat a feasible incumbent, provided the lower bound applies to every implementation being rejected. It cannot reject the parent expression if another basis, a different partition, a partial sum or recomputation changes the required values. The proof is about payload in the stated model. The supporting measurements above leave end-to-end QCD savings open.
