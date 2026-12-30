# Which forest projections can run without a new halo?

[Review](README.md) · [Gauge measure](forest-gauge.md) · [Harmonic equivalence](forest-modes.md) · [Communication rank](halo-rank.md)

The [forest proposal](forest-gauge.md) applies a linear map $A$ to a full velocity field and the transpose $A^T$ to a retained-link force. The free-field equivalence makes placement a meaningful choice. Here is an exact communication calculation for those two operations. The gauge force, momentum distribution, FFTs, acceptance reduction and observables have their own communication requirements.

## Two local traversals

Assume that sites have fixed owners, every tree lies in one rank, and each cross-rank link is stored without replication at one of its two endpoint ranks. Use the same link ownership for input and output at the boundary of these operations. Gradients use head minus tail. With the notation of [the mode proof](forest-modes.md),

$$
 A v=S^T(v-G_r\phi),\qquad \phi=B^{-1}F^T v,
 \qquad A^T f=S f-F B^{-T}G_r^T S f.
$$

For the forward operation set each root potential to zero. Accumulate signed edge values along root-to-vertex paths, then subtract the potential difference at each retained edge. For the transpose first compute the signed divergence of the injected force at nonroots. Accumulate subtree sums towards each root and place the signed negatives on forest edges. This is the adjoint of the forward traversal, including orientation. Roots carry no unknowns. Neither traversal requires a dense inverse.

## Exact off-rank dimension

Consider a bipartition of the ranks into $X,Y$. Let $B_{Y\to X}$ denote the **distinct nonroot vertices in $Y$** on edges of the cut owned in $X$. The part of $Av$ in $X$ depending on private inputs in $Y$ has rank

$$
 \dim(\mathfrak g)\,|B_{Y\to X}|.
$$

Indeed, the private forest-edge values in $Y$ generate arbitrary nonroot potentials because each reduced incidence matrix is invertible. Every relevant crossing row selects a single remote potential up to sign. Repeated incident links add no dimension and different vertices give independent columns. The transpose requires the same rank in the opposite direction. This is a lower bound for exact linear communication across the cut with the stated private inputs. For two ranks, sending each required potential once attains it. In reverse, sum the signed contributions at the sender before sending one value per remote nonroot. In a larger network the physical cost of duplicating or forwarding a value depends on its destinations.

## Zero additional communication

For fixed ownership it is necessary and sufficient that the **non-owning endpoint of every cross-rank link be a root**. No potential then has to cross the cut and no remote divergence is needed at a nonroot. Add a root in any local connected component without a forced one. A multi-source traversal within the component constructs a forest rooted at the prescribed vertices. In this model this uses the fewest roots for the given edge ownership, so it eliminates as many forest coordinates as possible without additional communication.

For the usual positive-direction links owned at their tails on a periodic Cartesian rank grid, forced roots are the union of the low faces along split axes. In a rectangular local volume of lengths $l_\mu$ with process counts $p_\mu$ their number is

$$
 \prod_\mu l_\mu-\prod_\mu\big(l_\mu-\mathbf 1_{p_\mu>1}\big).
$$

Include one root if the whole connected lattice resides on one rank. The formula counts corners once, works when a split direction has local extent one, and may force **every** vertex to be a root. That is the empty-forest fallback. Requiring both endpoints to be roots is sufficient but can waste coordinates.

If link ownership is selectable, every crossing edge must have at least one root endpoint. Conversely, given such a vertex cover, store each crossing edge at an endpoint opposite a root. Require at least one root in each local component as before. Thus minimizing the number of roots is a vertex-cover problem with local coverage constraints. This is a structural characterization. Reassigning a link can make the rest of the application more expensive, so minimizing this count alone is not an execution policy.

## Practical controls

* Store parent, orientation and a traversal order for the fixed forest. A direct level traversal takes linear local work and a dependency depth set by tree height. A parallel scan reduces depth at the cost of scheduling and intermediate storage. Deep paths can amplify rounding error and large non-Abelian holonomies can spoil the expansion at identity.
* For the scalar mass $K$ of the mode proof, one real-space draw per direction and generator can be made as $\sqrt\alpha\sum_\mu \nabla_\mu^T\xi_\mu+m_0 \mathbf 1\,\zeta/\sqrt V$ with independent unit white fields and a shared scalar Gaussian $\zeta$. Its covariance is $K$. Reproducible indexed noise can regenerate boundary values. A direct Hermitian spectral draw is another route. Neither choice eliminates the inverse metric in the drift.
* Compare the empty forest, a local forest and a larger communicating one with the same target action, numerical controls and observables. The local route avoids extra rank traffic for **these maps**. It still uses the lifted full-size momentum, local scans, the global scalar Poisson solve and the original interacting forces. If the guaranteed gain sought is only equalization of free frequencies, [all forests tie](forest-modes.md). Expenditure on more elaborate trees needs evidence of a benefit elsewhere.
