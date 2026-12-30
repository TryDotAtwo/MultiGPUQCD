# What must move after a population resamples?

[Review](README.md) · [A lattice sampler with shared ancestry](transport-population.md) · [Placement and network topology](placement.md)

A gauge configuration is a large particle state. In [ASTRA, Algorithm 1](https://arxiv.org/pdf/2611.41356#page=5) resampling creates multiple children of one configuration before independent moves separate them. There are two relevant communication contracts. One charges per child crossing an edge. The other permits importing a parent once and making copies at the receiver. Both can preserve the same mathematical sample. Optimizing one need not optimize the other.

## Prior implementation work

[Murray, Lee and Jacob, Secs. 2–3](https://arxiv.org/pdf/1301.4019) distinguish cumulative-sum, rejection and Metropolis resamplers. Their finite-length Metropolis variant trades bias against work. Section 2.3 gives a sufficient ancestry permutation for safe in-place propagation. [Varsi et al., Algorithms 2–5 and Sec. 4.3](https://www.mdpi.com/1999-4893/14/12/342) develop fully balanced distributed redistribution with logarithmic parallel depth under their model. Their MPI realization uses scans and staged send–receive operations, with experiments up to 256 CPU cores. These results address synchronization, ordering and load balance. They do not supply a GPU bandwidth measurement for moving lattice fields.

## Logical order is part of systematic resampling

Let weights $w_i$ sum to one, $N$ be the child count, $F_i=N\sum_{j\le i}w_j$, and take a single $U$ uniform in $[0,1)$. Give logical child $k$ to the parent containing $k+U$ in $[F_{i-1},F_i)$, for $k=0,\ldots,N-1$. One random offset drives the entire population. [Gerber, Chopin and Whiteley](https://arxiv.org/pdf/1707.01845#page=2) discuss how even convergence can depend on order. For example two parents marked H each have weight $3/8$ and two marked L each $1/8$, with $N=4$. In order HHLL exactly three H children survive. In order HLHL there are two or four with equal probability. Both estimates have the same mean and different variance.

Keep the reference parent order, interval convention, realized ancestors, weights and ancestry labels. Assign future random numbers by logical child and step. Preserve the next resampling order, even if the storage is permuted. Reproducing a specific floating-point run can also require its prefix arithmetic, tie behavior and reduction order. Using one independent offset per GPU or normalizing each subgroup separately is a different sampling law.

## A sharp cut bound if each child is a separate transfer

Suppose workers are leaves of a tree with nonnegative per-field edge prices $b_e$. Each worker has an integer output capacity and all capacities sum to $N$. On the subtree below edge $e$, let $C_e$ be its capacity, $W_e$ its **pre-draw** parent weight and $K_e$ the **realized** offspring of parents residing there. Count equal-sized children, permit any placement preserving logical identity, and exclude free replication, caches and coding. The minimum traffic charge for this draw is
$$
 \sum_e b_e |K_e-C_e|.
$$
Every edge must carry the net imbalance. At each node match as many excess children with free slots as possible before passing the remaining signed imbalance to its parent. This realizes the bound on **every edge at once**.

Before resampling, any law with unbiased offspring counts costs in expectation at least
$$
 \sum_e b_e |N W_e-C_e|
$$
by Jensen's inequality. If each subtree owns a contiguous interval in the prescribed systematic order, $K_e$ is either the floor or ceiling of $N W_e$. Since $C_e$ is an integer, $K_e-C_e$ never takes both positive and negative values. The expectation attains the bound simultaneously. This is a condition on the existing logical order and placement, not permission to sort parents by weight.


For a fixed arbitrary order, exact integration over the common offset is possible. Sort 0, 1 and the fractional parts of all $F_i$. In each intervening open interval the entire offspring vector is constant. Weight the optimum cost for that vector by the interval length and sum. This argument also works for the copy-aware cost below. It is a conditional calculation with the weights already known, not a forecast of weights on future steps.

## Moving parents once between two groups

Let group A have $d=\sum_{i\in A}k_i-C_A>0$ excess children, where $k_i$ is parent $i$'s realized offspring. Group B has $d$ free slots after placing its local children. Assume each parent initially exists only on its owner. No link between groups is free. A received parent may be copied at no further **cross-group** cost. There is no requirement that a parent with descendants keep any of them at home.

Sort the positive counts in A into descending order $k_{(1)},k_{(2)},\ldots$. The minimum number of distinct field deliveries is
$$
 r=\min\{m:\sum_{j=1}^m k_{(j)}\ge d\}.
$$
Any solution sends at least $d$ children out, including if it also sends some back. Fewer than $r$ parents cannot supply them. Conversely, export all children of the first $r-1$ parents and just enough of the last. Send each parent once, accompanied by the assigned child IDs. The selection changes physical destinations only. Copy locally before the next step changes a field.

If every surviving parent must keep one child on its original worker, the exportable counts instead are $(k_i-1)_+$, assuming one worker per group and enough local capacity to retain the survivors. With three slots on each side, counts $(3,2,1)$ in A and no children of B, three children must leave. One sender suffices under free placement. Two are necessary with retention. Storage reuse alone need not force retention. Here one can finish sending each emigrating state before overwriting it and use dead slots in B, then fill local vacancies. A protocol overlapping updates with communication must protect all readers or pay for a buffer.

## Beyond a pair

For direct owner-to-destination deliveries with no forwarding or shared cache, a placement is an integer table $x_{ij}\ge0$ with row sums $k_i$ and column sums $C_j$. The total price is

$$
 \sum_{ij} b_{\mathrm{owner}(i),j}\,\mathbf{1}\{x_{ij}>0\},
 \qquad b_{jj}=0.
$$

This fixed charge per used pair differs from the linear price per child. Even if all remote charges are equal, the lower bound of one delivery per emigrating parent can miss fragmentation at the receivers. A single parent providing four children to two empty destinations of capacity two each must travel to both. Forwarding changes the feasible routes again. A field already distributed over several GPUs requires a model of shard ownership and simultaneous residency.

Apply the cheap cut calculation before spending time on placement. Once ancestry is drawn, compare the current legal schedule with any feasible alternative at the same future random streams. The avoidable **exposed** time depends on the critical links, overlap, extra local copy work, metadata and temporary memory. Zero cut imbalance leaves no cross-cut traffic to improve in a balanced local realization. Large savings in bytes alone cannot establish a gain over independent populations delivering the required observable accuracy. This analysis gives traffic bounds and conditional scheduling choices. No speedup or claim of first use follows from it.
