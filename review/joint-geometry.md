# Choosing the process grid and vector layout together

[Library design](library.md) · [Mapping evidence](mapping-evidence.md) · [Rank permutation](placement.md) · [Which values must move?](layout-owners.md)

**Result.** Choosing a rank shape first can destroy a feasible vectorization. Minimizing the number of boundary sites can also increase traffic even when each remote nearest-neighbor face has the same cost per site. For a broad rectangular model the two decisions and a hierarchy of intermediate groups can be solved jointly as an integral flow. Below are source-derived examples, a construction and the limits of the reduction. There is no timing prediction or priority claim.

## Failure before timing

QEX has a working [distributed shift path](https://github.com/jcosborn/qex/blob/730d1ed6fa46db56c59799c845cd68d509524cf1/src/layout/qshifts.nim#L53-L126). The [Nim implementation paper](https://arxiv.org/pdf/1612.02750#page=5) reports local CG on a Xeon Phi. The issue below concerns a particular later geometry constructor. It makes no inference about the measurements in that paper.

With no supplied grids and an empty inner exclusion list, [the rank partitioner](https://github.com/jcosborn/qex/blob/730d1ed6fa46db56c59799c845cd68d509524cf1/src/layout/layoutX.nim#L47-L68) uses the longest currently divisible extent, preferring a larger split on ties. The [two calls](https://github.com/jcosborn/qex/blob/730d1ed6fa46db56c59799c845cd68d509524cf1/src/layout/layoutX.nim#L81-L111) use different policies. Power-of-two vector subdivision [prefers axes with fewer existing inner splits](https://github.com/jcosborn/qex/blob/730d1ed6fa46db56c59799c845cd68d509524cf1/src/layout/layoutX.nim#L17-L42). A [repair and check](https://github.com/jcosborn/qex/blob/730d1ed6fa46db56c59799c845cd68d509524cf1/src/layout/layoutX.nim#L114-L130) requires each inner extent to be at most two and each split axis to retain even outer length.

For positive odd $a$, choose physical lengths $(12a,8a,8a,8a)$, two ranks and vector width 16 for the geometry call. The rank split gives $(6a,8a,8a,8a)$. Four inner factors of two must use four different axes. The first outer extent would be $3a$, odd, and no unused axis can accept the offending split. In contrast, a split of the second rank direction gives $(12a,4a,8a,8a)$, with legal outer lengths $(6a,2a,4a,4a)$ and inner lengths all two. Thus **a failed automatic construction is compatible with a valid geometry for the same input**. This example tests the constructor's requirements, independently of the efficiency of any generated instructions.

There is a short general diagnostic. Let $a_i$ denote the exponent of two in physical length $L_i$ and $e_i$ the required exponent in its rank-local length. Suppose $2^r$ ranks, $2^s$ vector lanes, one inner bit per selected axis, with the QEX outer parity condition. Assume no other restrictions. Start with $a_i\ge e_i$ for every axis. An inner bit on an eligible axis with $a_i\ge2$ reserves $d_i=\max(0,2-e_i)$ additional length bits. Let $D_s$ be the sum of the $s$ smallest such costs, infinite if there are too few axes. Joint feasibility is equivalent to

$$r+D_s\le\sum_i(a_i-e_i).$$

Any solution has to reserve at least this many bits. Conversely choose the cheapest eligible axes and allocate the rank bits arbitrarily within the capacities left. This is sufficient because a rank bit can be placed on any axis with spare capacity under the stated rules. Restricting certain rank directions or requiring a particular lane order changes this test.

## Boundary sites and remote faces have different optima

NISSA [factorizes either the rank count or local volume](https://github.com/sunpho84/nissa/blob/9f41c6cb38c6e16fc57700ef1c7305f385ad8ddc/src/base/init.cpp#L396-L413), checks [divisibility, parity and fixed directions](https://github.com/sunpho84/nissa/blob/9f41c6cb38c6e16fc57700ef1c7305f385ad8ddc/src/base/init.cpp#L445-L469) and [minimizes local volume minus bulk](https://github.com/sunpho84/nissa/blob/9f41c6cb38c6e16fc57700ef1c7305f385ad8ddc/src/base/init.cpp#L471-L504), breaking ties with a border statistic. For rank grid $R$ with local lengths $\ell_i=L_i/R_i$, [the bulk helper](https://github.com/sunpho84/nissa/blob/9f41c6cb38c6e16fc57700ef1c7305f385ad8ddc/src/base/init.cpp#L284-L298) and [its caller](https://github.com/sunpho84/nissa/blob/9f41c6cb38c6e16fc57700ef1c7305f385ad8ddc/src/base/init.cpp#L300-L306) give $\prod_i\max(0,\ell_i-2)$. It shrinks even an axis with only one rank.

Take $(12a,8a,8a,8a)$ with **even** positive $a$, four ranks, no fixed directions and unit halo depth. All compared local lengths are even. The normalized bulk is $\prod_i(1-2R_i/L_i)$. For a fixed multiset of splits, putting the larger factor on the longer axis maximizes this product by pair exchange. Comparing four on the first axis to two on each of the first two, the difference of their first two factors after multiplication is

$$-4/L_1+2/L_2<0.$$

Thus the two-axis grid wins the bulk criterion, including over permutations. A nearest-neighbor code sending each oriented remote face once, with equal bytes per face site, sends in units of local volume

$$2\sum_{i:R_i>1}R_i/L_i.$$

This gives $5/(6a)$ for the two-axis choice and $2/(3a)$ for the slab. The first sends **25% more**. At rank extent two the two faces have a common peer but still contain different layers. This comparison does not assume two independent network startups there. Bulk may be useful for predicting overlap. Actual latency, larger halos, different projection ranks, coalescing and link contention can all change the time order. See [Niethammer & Rabenseifner, EuroMPI 2019, §7 and Tables 1–3](https://fs.hlrs.de/projects/rabenseifner/publ/mpi-extensions-for-cartesian-communication-based-applications-ACM.pdf) for an experiment varying weighted decomposition and mapping.

## From lane factors to racks by one flow

The [MPI dimensions helper](https://www.mpi-forum.org/docs/mpi-1.1/mpi-11-html/node134.html) balances process counts, without knowing the physical lengths. The [Cartesian partitioning problem](https://hunoldscience.net/paper/cartmap_sahu_2020.pdf#page=4) can instead start with an existing process grid and ask which vertices to put on each node. Here the grid itself and its intermediate factorizations are unknown. We restrict the shapes, then use [separable convex network costs](https://faculty.engineering.asu.edu/sites/g/files/litvpz5506/files/2026-06/netbook_Full_Book_NEW.pdf#page=29).

Take a prime $p$. Tier $h$ divides each parent box into $p^{r_h}$ equal subboxes. At a final local tier the same factors can instead describe vector coordinates. Choose nonnegative integers $x_{hi}$ for the power assigned to axis $i$ at tier $h$. Put $K_{hi}=\sum_{g\le h}x_{gi}$. Impose

* $\sum_i x_{hi}=r_h$ at each tier,
* individual integer intervals on $x_{hi}$ and $K_{hi}$, including $K_{hi}\le \nu_p(L_i)$,
* a sum of discrete convex costs of individual $x_{hi}$ and $K_{hi}$, meaning successive differences do not decrease.

For example, with lengths even after rank subdivision, allowing one final vector bit on each axis while requiring an even outer length is simply $x_{\rm vec,i}\le1$ and $K_{\rm vec,i}\le\nu_2(L_i)-1$. At coarser tiers reserve enough divisibility for all coarsening steps that the given candidate requires. An axis minimum length also becomes an upper bound on its cumulative exponent.

**Construction.** Make one supply vertex with $r_h$ units for each tier. Connect it to a vertex $(h,i)$ for each axis by an edge carrying $x_{hi}$. Connect $(h,i)$ to $(h+1,i)$ by an edge carrying $K_{hi}$, ending each chain at a common sink. Put the specified intervals and costs on the corresponding edges.

Conservation is exactly the prefix recurrence. Integral feasible flows and choices therefore correspond in both directions. Remove lower bounds by fixing their flows and correcting vertex supplies. For each additional unit of capacity put a parallel unit edge priced at that marginal cost. An optimal solution can always take the cheapest prefix. With integer capacities and supplies, a finite feasible minimum has an integral representative. To see this directly, a fractional flow has a cycle in its undirected fractional support, since no vertex can have exactly one fractional incident edge. Perturb along that cycle in the cheaper of the two directions to the first integral edge. Costs cannot increase and a fractional edge disappears. Repeat. This proves exactness within these constraints. The expanded capacities are sums of **exponents**, so even a large power-of-two volume needs few unit edges per axis.

**When the objective really is convex.** For rectangular periodic cuts with distinct oriented face payloads, the directed send per physical site crossing tier-$h$ boundaries along axis $i$ has the form

$$F_{hi}(k)=w_{hi}\,\mathbf 1_{k>0}p^k/L_i.$$

Here $k=K_{hi}$ and $w_{hi}$ includes both face payloads and a nonnegative incremental price for that boundary. Count the $p^k$ cuts around each split ring and zero for a local ring. Marginals in units of $w_{hi}/L_i$ are $p,p(p-1),p^2(p-1),\ldots$, hence nondecreasing. For a nonperiodic line with no remote wrap use $p^k-1$ instead of $\mathbf 1_{k>0}p^k$. Only charge tiers actually traversed. With a fixed local stencil and sum of incremental byte prices the resulting allocation is exact. An interleaved vector layout can use the feasibility part without pretending its shuffles cost the same as these cuts.

If the objective is the **maximum** of separate monotone per-axis loads, test a proposed ceiling by tightening the relevant upper bounds. The optimum is among the finite attainable load values. Feasibility is monotone in the ceiling. Minimize total priced traffic among minimizers by solving the cost problem at the least feasible ceiling. Shared injection or a physical link carrying several axes requires the joint load instead.

## Limits and a decision with uncertain prices

Adding a positive latency on first activating an axis already spoils discrete convexity for $p=2$. So can treating two orientations to the same peer as one startup. Different primes factor the divisibility tests but **couple** in a face size. The exact alternative for any axis-separable cost on this finite rectangular family is to list each axis's admissible tuples of factors $b=(b_1,\ldots,b_H)$. Let $D_i(n)$ be the least price on the first $i$ axes that realizes the vector of tier fanouts $n$. Start with $D_0(\mathbf1)=0$ and infinity elsewhere. For per-axis cost $c_i$,

$$D_i(n)=\min_{b\mid n}\{D_{i-1}(n/b)+c_i(b)\},$$

with componentwise divisibility and admissible tuples only. Removing the last axis proves the recurrence. It works with mixed primes, conditional vector restrictions and measured per-axis startup terms, at the cost of a potentially large product of divisor counts. A tied predecessor is interchangeable for finding **one** minimum of this objective. Preserve tied states or their future distinctions if placement, later reuse or reconstruction still depends on them.

There is also a way to decide when improving price estimates cannot change a choice. Suppose a fixed feasible plan $x$ incurs $C_x(w)=a_x+\sum_j w_j q_j(x)$, with independent intervals $l_j\le w_j\le u_j$. Here $q$ contains priced traffic counts. Write $d_j=q_j(x)-q_j(y)$ and $z_+=\max(z,0)$. Its worst loss to a fully informed decision is

$$R_x=\max_y\left[a_x-a_y+\sum_j\bigl(l_j d_j+(u_j-l_j)(d_j)_+\bigr)\right].$$

Both maxima range over a product, so maximize over prices first for each rival. Each coordinate is attained at an endpoint. When setup and features separate by axis, the same divisor recurrence, with signs reversed, computes this bound **without testing all price corners**. Correlated prices inside the box give an upper bound. If $R_x=0$ the choice is robust for the stated cost family. If $N R_x$ cannot exceed the incremental cost of a probe for $N$ identical remaining uses, even perfect price information cannot pay. Include one-time setup only once, by putting it into $a_x$ for the full job and using total counts in that case. A positive bound supplies no probability of realizing it. [Use predictive evidence when available](decision-value.md).

These reductions make no optimality claim for [nonrectangular placements](torus-hosts.md), [shared bandwidth or overlap](placement.md), [replicated inputs](layout-owners.md), fused stencils, changing halo ranks or a different algorithm. For a general library the point is to recognize an exact subproblem, to keep its hypotheses with the solution and to retain other legal plans. A minimum of a traffic model is evidence for trying a configuration only to the extent that traffic controls the actual remaining job.
