# Traffic that a reordering of directional refinement cannot save

[Review](README.md) · [Reported plaquette samplers](plaquette-levels.md) · [Rank of a halo](halo-rank.md) · [Machine placement](placement.md)

Consider the directional completion in [Singha et al., Eqs. (39), (43)](https://arxiv.org/pdf/2609.35722#page=25). This analysis concerns that explicit choice of free coordinates, independent of the learned conditional network. It does not assume the trained integer-elimination matrices have the same communication.

## What must be present at a level

Double direction $\mu$ with each old site $X$ retaining ownership of both children. All coarse links and plaquettes based at $X$ are locally available, as are the new independent inputs $F_i(X)$ in directions $i\ne\mu$. The owner produces all the fine plaquettes based at its child sites. Use a regular periodic Cartesian process grid. Split axes have separate positive neighbor ranks for distinct axes. Assume direct messages between input owners and consumers, with no forwarded partial results or previously replicated remote inputs.

The only nonlocal part of completion is the new transverse plaquette, for distinct $i,j\ne\mu$,

$$
 P'_{ij}(X)=
 F_i(X)\,T_i[F_j(X+\hat i)]\,P^c_{ij}(X)\,
 T_j[F_i(X+\hat j)]^\dagger F_j(X)^\dagger ,
$$

where $T_i$ uses a local coarse link. Each of the two shifted factors lives **one coarse step forward**. There is no diagonal source at $X+\hat i+\hat j$. A partition across the direction being doubled alone requires zero remote free elements for this stage.

## Exact direct payload

Let $n_i$ be the old local extents, $V=\prod n_i$, $A_i=V/n_i$ and $\mathcal S$ the split directions. At a high $i$ face import $F_j$ for all $j\ne i,\mu$. The incoming payload per rank in group elements is

$$
 B_\mu=(d-2)\sum_{i\in\mathcal S,\ i\ne\mu} A_i.
$$

This is achievable by packing a face, including at local extent one. It is a lower bound in **independent group coordinates** under the stated contract. Fix all other inputs. Each required remote factor can be recovered from the corresponding output by multiplying by known inverses and undoing transport. Distinct factors of this sender enter distinct outputs. Thus the sender's message must distinguish the entire tuple. This argument still applies at a two-face intersection because the other remote factor is on a different rank and held fixed. A differentiable exact encoding with differentiable local decoding needs at least $\dim G$ real coordinates per factor by rank. This does not impose a byte count on a numerical representation, lossy tolerance or discrete input alphabet.

For U(1) these are scalar angles. For SU(3) the dimension is eight, while a full uncompressed complex matrix stores eighteen reals. Branches, reconstruction cost and roundoff belong in a comparison of actual formats. A reverse accumulation for training applies the transpose of the local derivative. With locally available forward intermediates, the outgoing contributions back to each input face have the corresponding tangent dimension.

## Sum over a fixed chain of doublings

Hold the process grid, parent ownership and endpoints fixed and exchange each level's new inputs separately. Doubling $\mu$ leaves $A_\mu$ unchanged and doubles $A_i$ for every $i\ne\mu$. Therefore the level cost is the increment of a potential,

$$
 B_\mu=(d-2)\sum_{i\in\mathcal S}(A_i^{\rm after}-A_i^{\rm before}).
$$

For **every ordering** of the specified doublings,

$$
 \sum_{\rm levels} B_\mu=(d-2)\sum_{i\in\mathcal S}
 \left(A_i^{\rm final}-A_i^{\rm initial}\right).
$$

Even the cumulative payload to each peer is invariant. Fixed linear prices per face or per routed link preserve this result. With one message per participating face at each level and $d>2$, a split axis $i$ participates in exactly the number of doublings outside $i$. If all dimensions double once from equal local length $n$ with all axes split in four dimensions, the total per rank is $2\cdot4(8-1)n^3=56n^3$ elements. In two dimensions there is no such transverse face, consistently giving zero.

## What can still change the decision

A sum of volumes is insufficient to schedule a machine. For example, if every face communication overlaps perfectly with all others at each level but levels are sequential, the relevant term could be a sum of **maxima** of priced face costs. If there is one split axis only, its traffic is absent precisely at refinements of that axis. The time available for hiding the other levels may still change with order. Different orders can also change intermediate extents, kernel occupancy, the learned conditionals and the available memory for a batch.

For this contract there is no reason to search permutations just to minimize cumulative payload. Compare feasible grids, ranks active on coarse levels, live state, transport overlap and the costs of learning and evaluating the hierarchy. Changing ownership, redistributing between levels, regenerating remote inputs from reproducible data or needing only links as outputs changes the problem. In particular Eq. (43) alone can construct the fine links locally. A later action or learned conditioner can still require their halos. Any use of this calculation as a full-trajectory model would need to include those operations.
