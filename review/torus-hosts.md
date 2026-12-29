# When a rectangular process block cannot minimize the halo cut

[Review index](README.md) · [Placements and policy keys](placement.md) · [Payload conventions](halo-bytes.md)

**Question.** Can a mapper lose before it measures anything by generating only Cartesian blocks of processes per host? Yes, even with equal local work, equal host sizes, a periodic grid, ordinary nearest neighbors and two positive directional weights. We derive the exact best total and peak off-host sends for a family of such instances. The argument concerns a discrete traffic objective. It makes no claim to priority or measured runtime.

This question has a substantial history. [Donaldson, *Grid-Graph Partitioning*, Chs. 1–2 and 5](https://pages.cs.wisc.edu/~wwd/main.pdf) treats perimeter, incomplete rows or columns and the limits of stripe assignment, including earlier work by Yackel, Meyer and Christou. [Hunold et al., Secs. III–VI](https://arxiv.org/pdf/2005.09521) already distinguish aggregate and bottleneck costs and include an algorithm free of node factorization constraints. [Diskin & Samotij, Secs. 2–3](https://arxiv.org/pdf/2407.02058) give lower bounds for individual subsets of product graphs. The extra issue here is packing **all** the subsets on the same weighted torus. A best shape for one host can be impossible to repeat.

## The setting

Use $3m\times 4n$ periodic **rank** coordinates, $m\ge 1$, $n\ge 2$ integers. The other two axes of a four-dimensional process grid can be local. Assign $4m$ ranks to each of $3n$ identical hosts by any bijection. A rank sends $rb$ bytes to each of its two horizontal neighbors and $b$ to each vertical neighbor, $b>0$, $r\ge m$. A common example is equal-width projected Wilson faces with $r=\ell_y/\ell_x$ for local lattice lengths $\ell_i$. The physical field division per rank, the two projectors, the action and the boundary phases remain fixed. Only membership of a host changes.

Measure outgoing bytes per host in units of $2b$. For its set $S$, let $u$ count the horizontal runs of $S$ over all **partially** occupied cyclic rows. Let $v$ count vertical runs over partially occupied cyclic columns. A nonempty proper run sends out through its two ends. A full cycle has no ends. The cost is therefore $p(S)=ru+v$. Count sends from every host once. The two directions on a cut edge carry separate payloads.

Write

$$g=r+3m,\qquad h=\min(2r+2m,\ r+4m).$$

Then the minimum possible peak is $h$ and the minimum possible sum is $n(2g+h)$. One mapping attains both. For $r>2m$ this requires allowing disconnected host sets to attain the stated sum. The local physical domain of each GPU stays rectangular.

## Constructions

In every consecutive band of four rows use three fresh host labels. Each letter in the diagrams is a consecutive horizontal segment of $m$ ranks. Both patterns repeat across the row boundary only through the physical periodic edge. The vertical axis also wraps.

~~~text
 m <= r <= 2m       2m <= r
     AAA              AAA
     ACC              ABC
     BCC              BBB
     BBB              CCC
~~~

On the left A and B each own one full row and one adjacent segment. Each has $(u,v)=(1,3m)$. C is $2m\times 2$ with $(2,2m)$. On the right A and B still cost $g$. The row of C and its extra piece are separated in the vertical cycle, giving $(1,4m)$. Comparing the two costs of C explains the switch at $2m$. At equality both are optimal. The number of distinct host pairs and the schedule may differ even there.

## Proof against arbitrary assignments

Call a host **adjacent** if it has a full row and one contiguous piece of length $m$ in one neighboring row. This is the only kind we count in $a$, the number of adjacent hosts. It costs $g$. Every host has $u\ge 1$ by area. A host has at most one full row.

* With $u=1$ the area forces exactly one full row plus a segment of $m$. If separated, $v=4m$. This host costs $r+4m$.
* With $u\ge 2$ and no full row or column, $uv\ge4m$ by projection onto occupied rows and columns. At $r=m$ we have $mu+v\ge4m$. Increasing $r$ adds at least $2(r-m)$.
* With a full row but no full column, $v\ge 3m$. With a full column, at least $4n-1$ rows are partial, hence $u\ge7$. In both cases a host with $u\ge2$ also costs at least $2r+2m$.

There must be a non-adjacent host. If every host were adjacent, $3n$ whole rows would leave $n$ other rows. Each of these can take adjacent pieces from at most two full rows, insufficient for $3n$ pieces. This proves the peak bound. For the sum, individual lower bounds alone could still allow too many of the cheaper adjacent hosts.

**Endpoint $r=m$.** All hosts cost at least $4m$ by the preceding cases. The left pattern attains this simultaneously.

**Endpoint $r=2m$.** Adjacent hosts cost $5m$, all others at least $6m$. This gives $18mn-am$, sufficient if $a\le2n$. Suppose instead that $a>2n$. Let $f$ count all full rows, including those belonging to non-adjacent hosts. The $a$ adjacent segments lie in $4n-f$ other rows, at most two per row. At least

$$t\ge a-(4n-f)$$

rows contain two such segments, one from each side. Each such row still has $m$ places, all isolated vertically from their owners' other sites because both neighboring rows are full of the two adjacent labels. The $f-a$ remaining full-row owners can fill at most $m(f-a)$ of these places in total. Owners **without** a full row must therefore fill at least

$$H\ge m(t-f+a)\ge 2m(a-2n)$$

isolated places. If one such owner fills $s>0$ places, it needs at least three partial rows. In two rows it could take at most $m$ in one of them and strictly less than $3m$ in the other. Thus $u\ge3$ and $v\ge s$, as every isolated place is a distinct vertical run. Its cost at $2m$ is at least $6m+s$. Summing this excess yields at least $18mn-am+H\ge16mn$. This is the achieved sum.

For a fixed assignment the sum is affine in $r$. The left pattern attains both endpoint bounds, so it minimizes throughout the interval. Beyond $2m$ the slope is at least $3n$ since every host needs a partial row. The right pattern has exactly this slope and attains the bound at $2m$. Equality beyond that point forces $u=1$ for every host, and at least one must then be separated. This proves the claims.

## Excluding every rectangular partition

A cyclic rectangle of area $4m$ cannot have a full row since $3m$ does not divide $4m$. It needs at least two rows. At $r=m$ equality requires dimensions $2m\times 2$ by the projection bound, or else the full-column case, already too costly. A row of length $3m$ cannot be tiled by intervals of length $2m$. Thus even mixtures of rectangle shapes lose in peak and sum. For $r>m$, a rectangle has cost at least $2r+2m>g$, so its sum cannot win. For the peak, some rectangle must have height greater than two. For height $d>2$ and no full column its cost is $rd+4m/d>2r+2m$ by $r\ge m$. With full columns it costs $4nr>2r+2m$. Thus the peak also loses for every $r\ge m$.

For a concrete lattice use $m=n=2$, $r=2$. This is six hosts of eight GPUs on a $6\times8$ rank torus. With local $8\times16^3$, one balanced parity and projected single-precision spinors, $b=49152$ bytes. Both global dimensions $48,128$ and the other local lengths stay fixed. The exact best peak is $16b$ bytes per host. Uniform divisible rectangles of eight ranks are $2\times4$ or $1\times8$, with peaks $20b$ and $32b$. Mixing rectangles permits $4\times2$ but still needs a costlier rectangle. The minimum peak falls by 20% against the best rectangular peak. This percentage is for a host's outgoing payload. It is independent of any benchmark.

## Scope of transfer

The construction can be implemented as a coordinate-to-rank permutation using the [mapping callback in QUDA](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/comm_common.cpp#L99-L133). The rank-local field, global coordinate convention, source and RNG mapping and boundary treatment must follow the bijection. A library that relies on rectangular shared-memory blocks needs another mapping path. This note does not establish implementation of the construction in any library.

An isolated host set can add peers, affect intra-host routing, increase synchronized startup or change progress. A uniform node injection bound converts a peak of $h$ into a phase lower bound $2bh/R$ at capacity $R$. A ranking of lower bounds alone does not rank the phases. Longer stencils, coarse operators, replicated RHS groups, collective reductions, memory pressure, C-star seams with coordinate shifts and nonuniform domains require their own exchange graphs. Neither a traffic certificate nor a positive exchange measurement justifies dropping alternatives from a full solver or trajectory comparison.
