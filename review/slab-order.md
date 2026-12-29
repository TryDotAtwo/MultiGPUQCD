# Which spinors can be reused in a slab sweep?

[Review index](README.md) · [Halo bytes](halo-bytes.md) · [Multi-hop support](power-halos.md) · [Pack specializations](quda-tile-pack.md)

A proposed change in [QUDA #1674](https://github.com/lattice/quda/pull/1674) reorders *sites in one interior application*. Compare [Smelyanskiy et al., SC11, §§3 and 5](https://web.eecs.umich.edu/~msmelyan/papers/sc11-qcd.pdf), who also blocked **across** two Wilson applications on CPUs. Their 4.5D implementation gives about 1.2× over 3.5D on average, yet reaches 53 rather than the modeled 76 Gflop/s. They discuss register spills, L1 and instruction-cache effects and redundant work. The distinction matters. Changing traversal alone can preserve the input set of the entire application while changing the distinct inputs of concurrently executed blocks.

## The permutation at 2a88eb9f

Take a local, even, periodic lattice and a fixed output parity. Let $m=L_xL_y/2$, $Z=L_z$, $T=L_t$. With $k\mid Z$ layers per slab write $z=ak+u$, $0\le u<k$. For position $\xi$ in an $xy$ checkerboard layer, the thread-index order visiting the physical compressed index is

$$
 \underbrace{[(aT+t)k+u]m+\xi}_{\text{thread index}}
 \quad\longmapsto\quad
 \underbrace{[(tZ+ak)+u]m+\xi}_{\text{field index}} .
$$

This is a bijection by mixed-radix decomposition. $k=Z$ represents the ordinary order, encoded as zero. [The stored sizes](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash_helper.cuh#L399-L411) and [the coordinate map](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash_helper.cuh#L135-L180) implement this interchange on the four-dimensional part, retaining the fifth slice when present. Exterior face decoding is separate. [The search](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L295-L360) tries proper divisors and requires $b_x\mid km$ for each block. This ensures the aligned contiguous $b_x$-site row of a block cannot straddle a slab boundary. [Wilson bulk or tensor prefetch](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/kernels/dslash_wilson.cuh#L85-L100) uses the block start, which the map also transforms. This argument is about contiguity. It does not validate a prefetch implementation. The proposal lists prefetch with slabs among untested cases.

## Exact footprint for a specified group of blocks

Assume the group covers every $xy$ position of the selected parity for a set $R$ of $(z,t)$ layers. Count distinct input spinor **sites per source**. A nearest-neighbour $x$ translation covers the opposite parity of every layer in $R$. The only additions are translated layers. For axial displacements in a symmetric set $D$ containing $\pm1$, the count is

$$
 m\left|R\cup\bigcup_{d\in D}[(R+d e_z)\cup(R+d e_t)]\right|.
$$

This includes [Wilson nearest neighbours](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/kernels/dslash_wilson.cuh#L140-L163) and [staggered one- and three-link hops](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/kernels/dslash_staggered.cuh#L216-L249) with [both signs](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/kernels/dslash_staggered.cuh#L276-L312), when active and local. For an $a\times b$ rectangle let $I_j$ be $j$ consecutive residues, and

$$
 u_D(L,j)=\left|\left(\bigcup_{d\in D}(I_j+d)\right)\setminus I_j\right|
 \quad\text{on }\mathbb Z_L .
$$

The count becomes $m[ab+b\,u_D(Z,a)+a\,u_D(T,b)]$. The two exterior strips are disjoint because a single axial hop leaves at most one interval. For nearest neighbours $u_D(L,j)=\min(2,L-j)$. For improved staggered use the actual translated sets. A one-layer interval with $\pm1,\pm3$ can add four different layers, even though the full width of the two three-layer strips is six.

At $24^4$, $m=288$. Compare the first $24m$ output sites in each traversal, a group of 216 rows of 32 sites. The example specifies the group and does not assume a particular GPU schedules it as one wave.

| Order | Rectangle in $(z,t)$ | Distinct nearest-neighbour inputs divided by $m$ | With one- and three-link hops divided by $m$ |
|---|---:|---:|---:|
| Ordinary | $24\times1$ | $24+48=72$ | $24+96=120$ |
| Four-layer slabs | $4\times6$ | $24+12+8=44$ | $24+36+24=84$ |

The same number of outputs can thus require about 39% or 30% fewer distinct spinor sites in this group. The formula extends by union to nonrectangular groups and shifted starting positions. It does not count cache lines, read multiplicity, link fields, projected components, stores, halo buffers or overlap with an earlier group. For partitioned directions replace residues crossing a rank boundary with the actual interior mask and face access. Counting a remote wrap as an L2 hit is invalid.

## A different locality statistic can reverse the ranking

An input spinor used by $+1$ and $-1$ terms in one direction is read at two output sites separated by **two** steps, on the same checkerboard. For even displacement $h$ with $0<h<\min(Z,T)$, $\xi$ agrees for the two sites. In units of $m$, absolute separations of their **thread indices** are

$$
 d_t=k\,|((t+h)\bmod T)-t|,\qquad
 d_z=|g((z+h)\bmod Z)-g(z)|,\quad g(z)=Tk\lfloor z/k\rfloor+z\bmod k .
$$

For a uniform starting coordinate and $h\le k$ the means are

$$
 \overline d_t=2hk(1-h/T),\qquad
 \overline d_z=\frac{2h}{Z}\,[TZ-(T-1)k-h].
$$

The signed differences sum to zero by permutation. The $h$ wrapping starts give all negative differences, with magnitudes $k(T-h)$ and $TZ-(T-1)k-h$ respectively. Doubling their total gives the stated means. At $Z=T=L$ the sum of these two means exceeds the ordinary order by $2h(h-1)(1-k/L)$ for $2\le h\le k<L$, even though the group footprint above shrinks.

The full distribution also matters. For $L=24,h=2$ the entries below are **counts among 24 starting coordinates**, written as distance followed by multiplicity.

| $k$ | $z$ pairs | $t$ pairs |
|---|---|---|
| 24 | $2\times22,\ 22\times2$ | $48\times22,\ 528\times2$ |
| 4 | $2\times12,\ 94\times10,\ 482\times2$ | $8\times22,\ 88\times2$ |

At distance at most $8m$, slabs place 34 of 48 pairs close against 22. At $48m$ the counts are 34 and 46. These cut points come from the distributions themselves. There is no stochastic dominance even in this restricted pair model.

## From counts to evidence

[CUDA's scheduling contract](https://docs.nvidia.com/cuda/archive/13.4.2/cuda-programming-guide/01-introduction/programming-model.html) permits different block orders. Neither the distances nor the group size above is an elapsed time. [Nugteren et al., §4](https://cnugteren.github.io/downloads/Nugteren2014b.pdf) model parallel execution, reuse and associativity. [Ernst et al., pp. 8–9](https://arxiv.org/pdf/2204.14242#page=8) use integer sets to estimate footprints for waves of resident blocks and overlap with preceding waves. These approaches explain why varying occupancy, tile width, storage format, link reconstruction and block shape jointly can change the preferred order. Capacity by itself cannot select it.

The PR reports a 3.9% mean improvement on GV100 and about seven times the interior tuning duration, with no gain at one source in those tests. There is no contradiction with either exact result. The first suggests a way to expose reuse, the second rules out a blanket ordering argument. Neither supplies a multi-GPU performance estimate.
