# A periodic Poisson step across time slabs

[Review](README.md) · [The Fourier operation](temporal-fft.md) · [Gauge fixing](gauge-fixing.md) · [Continuity and communication](gauge-cut.md)

**For two time slabs, the unfiltered four-dimensional inverse Laplacian applied to a Coulomb divergence needs exactly $16(V_s-1)$ real coordinates in each direction.** Here $V_s$ is the spatial volume, both slabs have at least two slices, each owns complete spatial sections and the source consists of eight real color coordinates. This is an exact continuous communication bound for one linear substep, with the input and output in the same decomposition. It gives a way to keep the time dependence of the preconditioner. It does not establish a faster GPU gauge fixer.

## Already implemented in related settings

Fourier acceleration via an inner CG or multigrid solve has [a long history in gauge fixing](https://arxiv.org/pdf/hep-lat/9711047#page=3). A different way to avoid a full-dimensional distributed transform is to separate the directions that are local from one that is split.

* [A pipelined tridiagonal solver, §§5.2, 8 and 9](https://arxiv.org/pdf/2509.03933#page=14) illustrates the latter strategy for fluid flow. JURECA measurements use up to 16 nodes and 64 A100 SXM 40 GB GPUs with CUDA-aware MPI. The reported 16.2-fold strong-scaling speedup at 64 GPUs is for the [tridiagonal solver versus its predecessor](https://arxiv.org/pdf/2509.03933#page=32). The [flow calculation's weak-scaling efficiency](https://arxiv.org/pdf/2509.03933#page=27) changes from 63% to 81% at 64 GPUs in the comparison excluding improvements to the momentum equation. The [slab versus pencil analysis](https://arxiv.org/pdf/2509.03933#page=29) depends on the interconnect. The boundary transforms and right-hand sides differ from QCD.
* PaScaL_TDMA 2.0 has a [distributed periodic CUDA Fortran solver](https://github.com/MPMC-Lab/PaScaL_TDMA/blob/b5d15c72cb4386b6a0bf29eada7b396bef630024/src/pascal_tdma_cuda.f90#L279-L318). Its [plan](https://github.com/MPMC-Lab/PaScaL_TDMA/blob/b5d15c72cb4386b6a0bf29eada7b396bef630024/src/pascal_tdma_cuda.f90#L133-L190) keeps two rows per rank, giving length $2P$ over $P$ ranks. It imposes divisibility constraints for the thread mapping. For $N$ uniformly distributed batched real systems along the split axis, [the forward and return exchanges](https://github.com/MPMC-Lab/PaScaL_TDMA/blob/b5d15c72cb4386b6a0bf29eada7b396bef630024/src/pascal_tdma_cuda.f90#L536-L654) move four coefficient/right-hand-side arrays and return one solution array. With $2N/P$ doubles per destination per call this sends $80N(1-1/P)$ bytes off each rank and receives as much. The [2.1 changelog](https://github.com/MPMC-Lab/PaScaL_TDMA/blob/7d118e3a2253ed1332ae3bdd37801387560ae17b/CHANGELOG.md#L25-L56) describes register-resident work and two packed variable-count collectives but explicitly removes the cyclic entry. One cannot transfer that version's benefits to a periodic problem without restoring the boundary coupling.
* [Rank relations between complementary submatrices](https://math.mit.edu/~gs/papers/bands.pdf#page=1), [the discrete circle resolvent, Proposition 7](https://arxiv.org/pdf/2305.00202#page=12), and [parallel scans for recurrences, §1.4](https://www.cs.cmu.edu/afs/cs/academic/class/15750-s11/www/handouts/PrefixSumBlelloch.pdf#page=16) supply the mathematical ingredients. The following specializes them to the source, zero modes and cutoff used in gauge fixing.

## Eliminate the time transform

Use a real orthonormal spatial Fourier basis (cosine/sine pairs, one vector for each self-conjugate momentum). On one color coordinate and one spatial mode of eigenvalue $\lambda>0$, define $T=N_t$, periodic shift $S$, and

$$
A=(2+\lambda)I-S-S^\top,\quad
\gamma=2\,\operatorname{asinh}(\sqrt{\lambda}/2),\quad u=e^{-\gamma}.
$$

Since $u+u^{-1}=2+\lambda$, the kernel of $A^{-1}$ at displacement $d$ modulo $T$, $0\le d<T$, is

$$
G(d)=\frac{u^d+u^{T-d}}{D},\qquad
D=(1-u^T)(u^{-1}-u).
$$

Indeed each term solves the homogeneous recurrence away from zero. At zero, $(2+\lambda)G(0)-2G(1)=1$. The Fourier multiplier of $16A^{-1}$ is exactly the [uncut four-dimensional multiplier](temporal-fft.md). The spatially constant part of a Coulomb divergence is zero at **each** time by periodicity. It can be omitted in exact arithmetic.

For a contiguous source vector $b$ of length $q$, define

$$
l(b)=\sum_{j=0}^{q-1}u^j b_j,\qquad
r(b)=\sum_{j=0}^{q-1}u^{q-1-j}b_j.
$$

Let the receiver own times $0,\ldots,p-1$ and the complement own $p,\ldots,p+q-1$, $p+q=T$. At local index $i$ the complement contributes exactly

$$
D^{-1}\big(u^{p-i}l(b)+u^{i+1}r(b)\big).
$$

Two numbers suffice, with no transmission of coefficient arrays. Both contributions from the local part can be evaluated in linear work by left and right recurrences. For many ranks in time order, the rule for concatenating segments is

$$
l(ab)=l(a)+u^{|a|}l(b),\qquad
r(ab)=u^{|b|}r(a)+r(b).
$$

It is associative when lengths are carried along. Exclusive prefix and suffix scans give each rank the two pieces of its complement. Concatenate the suffix and prefix in that order for periodic wrap. This allows logarithmic parallel depth with a tree scan. The two-party payload below is a bound across a contiguous cut. It is not a count of all messages or their routes in a many-rank collective.

## Necessity and its domain

For $p,q\ge2$, $l,r$ are independent since $0<u<1$, and their two receiver profiles are independent for the same reason. The off-diagonal map therefore has rank two. Equivalently, in block inversion the coupling across the two ends has rank two and multiplication by the invertible principal and Schur inverses preserves it.

The direct sum over eight real color components and $V_s-1$ spatial modes has rank $16(V_s-1)$. Fix the receiver's input and restrict the opposite input to a subspace on which the map is injective, of exactly this dimension. Even with feedback, the sequence of real coordinates arriving at the receiver determines its full transcript. A continuous fixed-schedule protocol with fewer coordinates would continuously inject an open set into lower dimension, impossible by [the sphere argument](gauge-cut.md). Interchanging the sides gives the same requirement in reverse.

The input space is physically accessible locally. Near identity the derivative of the spatial divergence with respect to independent infinitesimal spatial gauge rotations on each slice is $-2i$ times its spatial Laplacian, invertible on the mean-zero complement in Hermitian coordinates. The inverse function theorem gives a neighborhood in the divergence subspace. This lower bound is for an interface taking that divergence. It assumes no extra remote information from earlier steps, field replication or correlations supplied as side information.

## Changes that affect the count

**Landau zero spatial mode.** If all four directions enter the divergence, only the total sum vanishes. The periodic time Laplacian on the spatially constant component has the mean-zero inverse kernel

$$
G_0(d)=\frac{T^2-1}{12T}-\frac{d(T-d)}{2T}.
$$

Summing gives zero, and the second difference gives the point source minus $1/T$. The receiver knows the sum of the opposite input from its own. Expanding the quadratic shows that its first and second time moments are sufficient. For slabs of at least three slices the two moments at fixed sum are independent and enter through independent constant and linear profiles. Thus the uncut count becomes $16V_s$ real coordinates per direction for Landau. With unrestricted nonzero total source one must also specify the treatment and ownership of the mean.

**Deleting a band.** Suppose $\lambda>0$ and the multiplier suppresses a conjugation-closed set of $h$ temporal frequencies on this spatial mode, as the [implemented cutoff](fix-cutoff.md) can do. Subtract their Fourier terms from $G$. This adds at most $h$ real coordinates to the two summaries, counting a conjugate pair as two. If both slabs have length at least $h+2$, the rank is **exactly $h+2$**. On the unwrapped cross block the kernel is a sum of nonzero multiples of $z^{j-i}$ for distinct bases $u,u^{-1}$ and the $h$ distinct unit roots. Both rectangular Vandermonde factors have full column rank on consecutive indices. The real kernel has the same rank over the complex numbers. Shorter slabs need the rank of the actual restricted block. For the Landau spatial zero mode the analogous correction adds at most one coordinate per discarded nonconstant real frequency. The polynomial moments alone do not implement the filter.

**Storage and numerical error.** For a two-rank split with $L$ slices each, even $V_s$ and four paired complex fields, a [Grid-style forward and inverse time transform](temporal-fft.md) would send $16LV_s$ real components per rank on that axis, or half as much if the two inner transposes are elided. This comparison uses the same hypothetical time-mixing symbol. Grid's own spatial Coulomb transform already avoids that time traffic. No spatial communication, packing, plan cost or final link transformation is included here.

Compute $1-u^T$ as $-\operatorname{expm1}(-T\gamma)$ and $u^{-1}-u$ as $\sqrt{\lambda(\lambda+4)}$. Keep powers decaying from each boundary. Long products can underflow and the constant component needs explicit projection. For small $\lambda$, the reciprocal norm $1/\lambda$ amplifies residual errors. A practical comparison must keep the same mode mask, divergence, update and observable, account for temporary fields and precision, and compare to tuned transforms and other direct or iterative Poisson solves. Reuse the spectral coefficients whenever geometry and boundary conditions permit. The result is an analytic candidate, with no claimed timing or priority.
