# Can the complex QR stage be moved off one host?

[Review](README.md) · [The MAGMA path](magma-reduction.md) · [Contour solvers](contour-solves.md) · [Network placement](placement.md)

The relevant operation is the spectrum of a **general complex** upper Hessenberg matrix, often without eigenvectors. On the MAGMA paths examined here the reduction can use local GPUs and the Hessenberg QR stage calls host LAPACK. There are alternatives with quite different contracts.

## A distributed complex path exists

[New Complex Parallel Eigenvalue and Eigenvector Routines, Sec. 6](https://library.eecs.utk.edu/files/ut-cs-01-471.pdf#page=10) describes the complex multiple-bulge QR implementation and times complete Schur decompositions of random Hessenberg matrices. Table 3 on the IBM Power3 SMP, block size 100, gives 2,577 s on a $1\times1$ process grid, 764 s on $2\times2$ and 238 s on $4\times4$ at order 2,000. Sequential ZHSEQR took 2,568 s. Relative to parallel code on one rank the last point is about $10.8\times$ faster on 16 ranks. At order 500 it is only $39/8$ times faster. The discussion of the scaled runs highlights the cost of incompletely filling four-process nodes. These old CPU results establish an implemented method and a placement effect. They cannot estimate time on a new accelerator cluster.

In ScaLAPACK [PZLAHQR](https://github.com/Reference-ScaLAPACK/scalapack/blob/82f19e53a72272e0da9b1f815909dcf35dc2feed/SRC/pzlahqr.f#L88-L240) accepts double complex Hessenberg input and returns replicated eigenvalues. The interface allows omitting the complete Schur form, but the source explicitly cautions that only the case with accumulation of Schur vectors was tested. A credible baseline should account for the distributed $Z$ matrix and updates or independently establish the cheaper path. [Descriptor checks](https://github.com/Reference-ScaLAPACK/scalapack/blob/82f19e53a72272e0da9b1f815909dcf35dc2feed/SRC/pzlahqr.f#L323-L383) constrain the context, alignment and square blocking. The prose specifies a minimum block size of six while the check rejects sizes below five. Passing that check alone does not document support for five. [Complex BLACS sends and receives](https://github.com/Reference-ScaLAPACK/scalapack/blob/82f19e53a72272e0da9b1f815909dcf35dc2feed/SRC/pzlahqr.f#L1308-L1348) carry matrix portions across the process grid. This is a distributed CPU path in the inspected code.

Switching after a local Hessenberg reduction may require redistributing the active triangle into a two-dimensional process grid, constructing $Z$, and combining or returning outputs. It does not solve the original host capacity limit if the full matrix had to fit before that redistribution. For a capacity-driven change, matrix construction and Hessenberg reduction must fit as well.

## A real GPU path and adverse results

[StarNEig](https://arxiv.org/abs/2002.05024) supports real input with potentially complex eigenvalues in the described release. [Algorithm 1019, Secs. 5.10–5.11 and Table 9](https://arxiv.org/pdf/2007.03576#page=31) implements task-based multishift QR with aggressive early deflation. On a node with 28 CPU cores and zero, one or two V100s, the synthetic order-10,000 case takes 14, 17 and 16 s from Hessenberg to Schur. At order 40,000 the times are 437, 285 and 273 s. For av41092 the second GPU increases the reported time from 305 to 316 s. The paper reports a geometric mean two-GPU speedup of 1.3 over CPU only. These point observations have no implied significance for small differences.

The left and right trailing updates can run on GPUs. Bulge pushing stays on the CPU critical path. When CPU workers already hide the updates, offloading them cannot shorten that path. Multi-node scaling in the paper improves substantially to four nodes, with diminishing gains thereafter on the tested matrices. Spectrum-dependent deflation changes both the work and concurrency. Neither the real-input [StarNEig interface](https://nlafet.github.io/StarNEig/) nor a complex **Hermitian** [SLATE heev driver](https://icl.bitbucket.io/slate/group__heev.html) is directly the general complex operation needed here.

## Why a doubled real matrix is not automatically equivalent

For complex $A=X+iY$, the real block matrix

$$
\mathcal R(A)=\begin{pmatrix}X&-Y\\Y&X\end{pmatrix}
$$

is similar over the complex numbers to $\operatorname{diag}(A,\bar A)$. Its eigenvalues alone give the union of the original and conjugated spectra. The input spectrum need not be invariant under conjugation. Reciprocal conjugacy of reduced staggered eigenvalues is different. For instance $\{2i,i/2\}$ and $\{-2i,-i/2\}$ both obey reciprocal conjugacy and give the same doubled eigenvalues. Their normalized determinant moduli at $w=i$ differ. Simply taking the upper half-plane loses the assignment.

One exact-arithmetic workaround is to use $\mathcal R(A+i\gamma I)$ with a certified $\gamma>\max_j|\operatorname{Im}\lambda_j(A)|$, for example from a norm bound. All original shifted eigenvalues are then in the upper half-plane. Select them and subtract $i\gamma$. This is a feasibility argument, not a recommendation. Doubling order uses twice the storage of the original complex matrix at equal component precision before workspaces. The real block form needs a suitable reduction, and subtracting a large shift can destroy small eigenvalues. The matrix can already be severely nonnormal. Compare final determinant ratios and projected coefficients at the required accuracy. A real QR timing at order $n$ cannot be used for order $2n$.

A fair comparison starts at formation of the reduced problem and includes redistribution, implicit or explicit transformations, storage, convergence failures, and how many other configurations could have finished on those resources. A shorter single-matrix time can still decrease ensemble throughput.
