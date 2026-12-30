# Charge-conjugating boundaries change the placement graph

[Review](README.md) · [openQxD measurements](openqcd-and-tuning.md) · [Topology](placement.md) · [Short periodic axes](grid-short-axis.md) · [QCD and QED costs](qed-cost.md)

A two-rank periodic direction usually has one peer for its two oriented faces. With three spatial $C^\star$ boundaries, in the openQxD representation that need not hold. This changes which face exchanges fit within a node even for the same local volume and process counts.

## From the field boundary to the peer table

[Gruber et al., §§4.1–4.3](https://arxiv.org/pdf/2502.02490#page=6) describe extending the lattice in $x$ and using shifted boundaries in the other charge-conjugating directions. A wrap across those faces translates by half the extended $x$ length. This is a specific representation of the boundary condition. It is not an extra physical volume available for independent statistics.

* In the [public openQxD development tree](https://github.com/ChristopherBignamini/openQxD-devel), [the interface](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/quda/quda_utils.c#L191-L231) rotates the dimension order and supplies a coordinate-to-rank table with the number of charge-conjugating axes in its first word. [The host map](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/quda/quda_geometry.c#L83-L116) reduces the other spatial coordinates modulo twice their rank extents before deciding whether to shift $x$. [The geometry checks](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/quda/quda_geometry.c#L304-L315) require even $P_x$ for any $C^\star$ direction and a split $y$ or $z$ if it carries such a shifted boundary. With all three, this path consequently needs at least $2\times2\times2$ spatial **processes in the QUDA grid**. This is a code restriction. It is not a minimum device count implied by the field theory.
* On the QUDA side, [initialization](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/openqcd_interface.cpp#L462-L495) passes the map and [the topology constructor](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/comm_common.cpp#L99-L110) reads the boundary count when the openQCD interface is built. [Displaced ranks](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/communicator_quda.h#L132-L157) accumulate $x$ translations before reducing the $x$ coordinate. [The peer table](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/communicator_quda.h#L472-L510) calls the function for positive and negative unit steps. The conclusions below use these unit steps.
* Reordering also has a boundary cost. [The gauge accessor](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/gauge_field_order.h#L2987-L3017) gets an even-origin link from the corresponding odd endpoint or a face buffer. [The host callback](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/quda/quda_utils.c#L55-L77) fills the missing gauge boundary. A single on-device layout conversion timing can miss this communication.

Let $e_j$ denote a positive rank step in QUDA order. On three charge-conjugating spatial axes the translations satisfy

$$
P_x e_x=0,\qquad P_y e_y=P_z e_z=(P_x/2)e_x,\qquad P_t e_t=0.
$$

The signs of half shifts are equivalent modulo $P_x$. At fixed $z,t$, a cycle of repeated positive $y$ steps has length $2P_y$. The first $P_y$ steps return to the initial $y$ but land in the other $x$ half. Two wraps, including one each in $y,z$, restore the original $x$ coordinate. In particular $P_y=2$ gives distinct positive and negative peers. A cache or packer that merges the two messages solely by axis extent would be wrong.

## Exact two-node cut on the smallest such spatial grid

Consider the process graph $P=(2,2,2,1)$, one process per device, four devices per node, no replication, and a uniform nearest-neighbour field payload. Let $w_j>0$ be the amount on one oriented face in direction $j$ per rank. Count each matching pair of opposite faces once, so doubling the cut gives aggregate bytes transmitted in both directions for a symmetric exchange.

Group the ranks into four pairs at fixed $y,z$ with opposite $x$ values. Each pair has two parallel $x$ edges. Along $y$ two adjacent pairs are connected by all four possible edges, since the two orientations reach different partners. The same holds for $z$. Label the four pairs around this square by $a_i$, the numbers of members on the first node. Each $a_i$ is 0, 1 or 2, and $\sum_i a_i=4$. Pair $i$ costs $2w_x$ if split. An adjacent pair of groups contributes

$$
[a_i(2-a_j)+(2-a_i)a_j]w_d
$$

in its direction $d$. The three possible occupancy multisets exhaust the balanced cuts.

* For $(2,2,0,0)$, adjacent full groups cut eight edges along one axis. Diagonally opposite full groups cut eight along each.
* For $(1,1,1,1)$ there are four cuts along each of $y,z$ plus the cost of splitting four $x$ pairs.
* For $(2,1,1,0)$ each of the two matchings of the square has at least four crossing edges. An edge joining occupancy 2 to 0 costs four and its opposite edge costs two. Otherwise each costs two. Two $x$ pairs also split.

Thus the exact minimum is **$8\min(w_y,w_z)$**, attained by keeping both $x$ halves together and cutting only the cheaper shifted axis. In the ordinary periodic cube the corresponding minimum is $8\min(w_x,w_y,w_z)$. Indeed four vertices of an ordinary cube span at most four internal simple edges by bipartiteness, leaving at least four crossing edges, each doubled. A coordinate bisection attains the bound.

If $w_x$ is smallest, treating the charge-conjugating grid as periodic can therefore predict a cut that cannot be achieved. This is a payload result, not a network-time bound. Allocations with multiple ranks per GPU, local packing asymmetry, different traffic on the two faces, extra coarse edges or bandwidth shared between peer groups require the actual weighted graph. A change of physical boundary conditions is not an optimization of this workload.
