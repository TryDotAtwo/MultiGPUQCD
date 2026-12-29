# When a hierarchy of Cartesian blocks is provably sufficient

[Review index](README.md) · [An obstruction outside this regime](torus-hosts.md) · [How ranks map to GPUs](placement.md)

Multiplying a node shape by another Cartesian shape for the rack can force a bad compromise. Here is one class for which the **joint** choice reduces exactly to an assignment. It permits a general mapper to recognize an optimum by structure and to test a heuristic against one. The model controls cuts in a homogeneous hierarchy, with no guarantee on elapsed time. The proof also gives a bound for arbitrary periodic extents.

## Sources and distinctions

* [Diskin and Samotij, Theorem 1 and §§2, 3.1, 3.3](https://arxiv.org/pdf/2407.02058) use conditional entropy and the lower convex hull of edge expansion in the factors of a product. Their paper gives the sharp hypercube inequality, includes the torus and compares to [Bollobás and Leader](https://doi.org/10.1137/0403004). This is the source of the single-set argument below.
* [Manuel, Rajasingh and Quadras](https://faculty.kfupm.edu.sa/COE/sadiq/proceedings/ICICS2004/36icics_Paul8808410.pdf) treat the congestion sum for hypercubes embedded in complete binary trees. Here ranks occupy the **leaves** of a hierarchy. We allow a different nonnegative value for each logical direction at each level. This also differs from minimizing the maximum congestion over individual inter-switch paths.
* [Faraj et al.](https://arxiv.org/pdf/2001.07134), [SharedMap](https://arxiv.org/pdf/2504.01726) and [GPU process mapping](https://arxiv.org/pdf/2510.12196) consider more general task graphs and hierarchical costs. The [Gray-code path in Grid](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/communicator/SharedMemoryMPI.cc#L268-L403) is a concrete reminder that coordinate encoding is a placement choice. We do not attribute the following assignment or its optimality guarantee to that routine.

## A weighted bound before choosing rectangles

Let a set $S$ of $C$ ranks lie in a product of cycles of lengths $q_i$, with $b_i$ bytes per sign in direction $i$. A length-two axis carries two sends to the same rank. Ignore unpartitioned axes. For a uniformly selected rank $X$ of $S$ let $K_i$ be the size of its fibre inside $S$ obtained by fixing all other coordinates. A proper nonempty fibre has at least two sends exiting it, even if it is a singleton in a length-two cycle. Summing over ranks counts a fibre $K_i$ times. With logs in base two define

$$c_i(k)=\begin{cases}2b_i/k&1\le k<q_i,\\0&k=q_i.\end{cases}$$

The mean bytes sent outside $S$ per member are at least $\sum_i E[c_i(K_i)]$. Moreover $E[\log K_i]=H(X_i\mid X_{-i})$, and the sum of these entropies is at most $\log C$ by conditioning and the chain rule. Thus every $\lambda\ge0$ gives a computable certificate

$$\frac{\operatorname{out}(S)}{C}\ \ge\
\sum_i \min_{1\le k\le q_i}\big[c_i(k)+\lambda\log k\big]-\lambda\log C.$$

This is the supporting-line form of the product bound with direction weights. It includes full fibres at zero cost. If consecutive intervals of lengths $k_i$ with product $C$ minimize all terms at a common $\lambda$, their product attains the bound. Divisibility $k_i\mid q_i$ then gives a partition attaining it on **every** group. The minimizers change only at intersections of finitely many lines. Failure to find such a tiling proves no suboptimality. For example, incomplete rows can be essential in the [other family](torus-hosts.md).

## A joint result for nested groups

Suppose each process extent is 1, 2 or 4. The active graph, retaining the two messages for length two, is a weighted bit cube. Encode a four-cycle by $00,01,11,10$ around it. Each rank has exactly one neighbor across each of these two bits, carrying $b_i$ each. A two-cycle contributes one bit of weight $2b_i$. Take $D$ bits in total. Apply this to the **process grid**. No such restriction on the local physical lengths is necessary, beyond a balanced and uniform communication contract.

At level $\ell$ the hardware is partitioned into equal groups of $2^{s_\ell}$ leaves, nested from singleton $s_0=0$ to the full $s_L=D$. One rank occupies each leaf. All children of a group have equal size and the required memberships are assignable. Let $w_{j\ell}\ge0$ be the cost per rank when its edge across bit $j$ exits the group at that level. This can count bytes, or a linear charge with a specified nonnegative increment for traversing an extra tier. Define the objective as the sum over levels of **mean** such cost per rank. A second objective replaces each level mean by the maximum group cost divided by its group size.

**Rule.** Make $s_\ell-s_{\ell-1}$ slots for level $\ell$. Assign each bit to one slot, minimizing the sum of

$$d(j,t)=\sum_{\ell<t} w_{j\ell}$$

for bit $j$ first contained at level $t$. Keep all bits assigned later than $\ell$ fixed inside a group at level $\ell$ and vary the others freely. This is an ordinary minimum-cost bipartite assignment, with $D$ bits and $D$ slots. Its mapping minimizes both objectives over **all** rank permutations. Each resulting group is a Cartesian block of consecutive cyclic coordinates, since freeing either one of the two Gray bits gives an adjacent pair.

**Proof.** Choose a uniform rank $X$ and write $G_\ell$ for its group label. The probability $p_{j\ell}$ that the neighbor across bit $j$ is inside that group equals

$$H(X_j\mid X_{-j},G_\ell).$$

Indeed, fixing the other bits and the label leaves either one possibility or two equiprobable possibilities. The latter event is exactly internality. As the labels coarsen these numbers increase weakly from 0 to 1. The chain rule gives $\sum_j p_{j\ell}\le H(X\mid G_\ell)=s_\ell$. The mean objective equals $\sum_{j,\ell}w_{j\ell}(1-p_{j\ell})$.

Relax to arbitrary nondecreasing arrays with these bounds. Starting at the full level and working backwards, each column can be raised to sum $s_\ell$ without exceeding the already raised next column, whose sum is $s_{\ell+1}$. This preserves monotonicity and cannot increase cost. Differences $p_{jt}-p_{j,t-1}$ now have row sums one and column sums equal to the slot counts. Split each column into that many unit columns to form a doubly stochastic matrix. Its linear cost, with identical prices within each split column, is a convex combination of permutation costs by the Birkhoff–von Neumann theorem. Some assignment is at least as good. The construction realizes that assignment exactly and has identical group costs at each level. It also attains the mean lower bound on the second objective. This completes the proof.

## What changes the decision?

For proportional nonnegative level weights, contain the most expensive bits first. On a $4^4$ process grid with $b_x\ge b_y\ge b_z\ge b_t$, an eight-rank group spans $4\times2\times1\times1$, sending $b_y+2b_z+2b_t$ per rank across the group boundary. A 16-rank parent can absorb the second $y$ bit. Ties leave room for optimizing other resources.

For two logical four-cycles and hardware groups of two, then four, then sixteen, let each $x$ bit be worth $\Delta_1>0$ **more** than a $y$ bit at level one and each $y$ bit worth $\Delta_2>0$ more at level two. The exact choice is between containing $x$ first then $y$, or $y$ first then the second $y$. The first wins for $\Delta_1>\Delta_2$, with a tie at equality. Independently optimizing each tier demands incompatible groups. Such price changes need evidence from the workload or an explicit objective. Merely seeing two kinds of link does not establish a reversal.

A single optimized assignment may have the wrong winners for per-link contention, nonuniform sockets, simultaneous transfers, split communicators or coarse-grid exchanges. An axis longer than four is generally not a cube under Gray coding. In particular an eight-cycle has degree two while a three-bit cube has degree three. A diagonal, multi-hop or shifted-seam stencil changes the graph. Arbitrary placements must remain available where the proof no longer applies. The result supplies an exact baseline, a candidate and sometimes a lower bound on work. Excluding other plans for full execution time requires further information about resources and dependencies.
