# Cutting fine applications without a global coarse solve

[Review](README.md) · [Reciprocal-weight theorem](hermitian-probes.md) · [Halo accounting](halo-bytes.md) · [Placement](placement.md) · [Coarse storage](dense-bottom.md)

The [41-wave recovery](hermitian-probes.md) replaces local independent decoding by a coupled problem on coarse **matrix** blocks. It would be misleading to value all of the avoided matvecs without charging this new exchange. There is also a continuum of choices between full and reduced probing. Compressing only axes that are local to a rank admits an exact decoder with one exchange of selected coefficients.

## Translation instead of a generic sparse solve

Use the earlier notation $D=(I+\tau J)C$, $0<\tau<1$. Here $J$ permutes sites and positive offset labels and takes an adjoint, and $T=J^2$ translates each label by a fixed vector. The following identities are real-linear, so the conjugation in $J$ causes no sign ambiguity.

$$
C=(I-\tau^2T)^{-1}(D-\tau JD),\qquad
JC=(I-\tau^2T)^{-1}(JD-\tau TD).
$$

The pair gives both orientations at each receiving row. An implementation can form them without dividing a small difference by $\tau$. On a cycle of period $l$ the inverse in both expressions is exactly

$$
(I-\tau^2T)^{-1}=\frac{\sum_{j=0}^{l-1}\tau^{2j}T^j}{1-\tau^{2l}}.
$$

For a displacement $v$ on a torus of lengths $N_\mu$ the period is the least common multiple of $N_\mu/\gcd(N_\mu,v_\mu)$. A scan or a binary composition of weighted shifts can replace $l$ serial hops. A long-distance shift can cross several links and cause congestion. A logarithmic number of stages is not a logarithmic bound on routed bytes.

Alternatively, starting from exact samples, $r$ terms of the Neumann series have an exact truncation error

$$
C^{[r]}=\sum_{j=0}^{r-1}(-\tau J)^j D,\qquad
\|C^{[r]}-C\|_F=\tau^r\|C\|_F,
$$

since the error is $-(-\tau J)^r C$. This is on the positive labels, aggregated over the grid. If the coefficient-error allocation is $\varepsilon\|C\|_F$ with $0<\varepsilon<1$, the least sufficient truncation length in exact arithmetic is $\lceil\log\varepsilon/\log\tau\rceil$. Add at most $(1-\tau^r)\|\Delta D\|_F/(1-\tau)$ for perturbations in the input, before decoding roundoff. A tolerance on a physical observable alone supplies no such allocation. For a power-of-two term count the series factors into a product of $I+(-\tau J)^{2^i}$. After the first factor these are scaled translations only.

## Choose a subset of axes

Assume rectangular blocks and a full product stencil. Partition the axes into two sets. Let $u$ label the uncompressed displacements on the first set, of total cardinality $g$. On the others use balanced labels $-M,\ldots,M$ as in the [theorem](hermitian-probes.md). Let $v_k$ be the corresponding displacement. First use the [complete tensor Fourier transform](seam-probes.md) on the $g$ choices. Apply the reciprocal weights only on the other axes. This costs $g(M+1)b$ input columns instead of $g(2M+1)b$. The transform on $u$ is unitary after normalization, so the same conditioning bound holds. For $1\le k\le M$ and $e=M+1-k$,

$$
(JC)_{u,k}(a)=C_{-u,e}(a+u-v_e)^\dagger,\qquad
(TC)_{u,k}(a)=C_{u,k}(a-v_k-v_e).
$$

This follows by taking the adjoint of the reverse edge to $(u,-v_e)$. **Every uncompressed displacement cancels in $J^2$.** The $k=0$ terms for every $u$ come directly from the transform.

For a four-dimensional radius-one box the choices are as follows.

| Number of compressed axes | Uncompressed size $g$ | Positive labels $M$ | Waves per basis vector |
|---:|---:|---:|---:|
| 0 | 81 | 0 | 81 |
| 1 | 27 | 1 | 54 |
| 2 | 9 | 4 | 45 |
| 3 | 3 | 13 | 42 |
| 4 | 1 | 40 | 41 |

When every compressed axis is local to the rank, all powers of $T$ are local. Exchange exactly the remote entries needed for $JD$ once. The equations above then recover $C$ and $JC$, the latter directly giving the missing negative coefficients with relabeled indices. There is no need to ship the recovered adjoint matrices back. The exchange may require corner destinations. One logical exchange can take several physical rounds. The case of no local axis can still use the distributed cycle algorithm, or the original row-local decoder.

## Direct payload versus the fine halos removed

Take the product geometry with all distributed axes left uncompressed, fixed Cartesian rank ownership, and at least three global blocks in every physical axis. Let $V_c=\prod_\mu n_\mu$ be the local coarse volume and $\mathcal D$ the distributed axes. Each direction has offsets $-1,0,1$. Let $s_c$ be bytes per complex coefficient in a message. Count sent payload, excluding routing, headers and any MPI staging. The exact payload for a direct implementation of the added $JD$ exchange is

$$
B_J=s_c b^2 M V_c\,g
\left[1-\prod_{\mu\in\mathcal D}\left(1-\frac{2}{3n_\mu}\right)\right].
$$

In a line of length $n_\mu$, $3n_\mu-2$ of the $3n_\mu$ row and displacement choices stay inside the rank. The choices multiply, and the displacement on a compressed axis permutes local sites. Each nonlocal entry goes to one destination because $J$ is a permutation. If two faces share a peer, their distinct coefficient labels still count.

For comparison let the fine block widths be $h_\mu$, $H=\prod_\mu h_\mu$, and let $L_s$ denote the fifth extent. A normal Schur application with four [spin-projected Wilson hops](halo-bytes.md), balanced parity on faces, no reused halo and six complex numbers per transmitted site sends $24s_f V_c H L_s\sum_{\mu\in\mathcal D}1/(n_\mu h_\mu)$ bytes per input vector. Here $s_f$ counts bytes per complex halo number. Both signs contribute, half of each face per hop. The [two-hop Schur complement and its adjoint](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/LinearOperator.h#L418-L436) give the four factors. Saving $gM b$ such inputs gives

$$
\frac{B_J}{B_{\rm fine,saved}}
\le \frac{s_c}{s_f}\frac{b\,\max_{\mu\in\mathcal D}h_\mu}{36 H L_s}
$$

when at least one axis communicates and $M>0$. Use $1-\prod(1-x_\mu)\le\sum x_\mu$. For four-wide blocks, $b=64$, $L_s=24$ and equal complex byte sizes the bound is $1/864$. This is a conditional payload comparison. It excludes per-site device traffic and does not transfer to a fused Schur path, exchanged full spinors, extra normalization metadata or a different transfer representation without changing the denominator.

## What could prevent the gain?

The [single-RHS fine path in Grid](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1013-L1049) keeps fine and coarse phases, matrix accumulators, batched fine outputs and a projector. It [calls the operator on each actual column](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1051-L1079), fills the tail with zeros for projection, accumulates, converts to BLAS layout and may repack. The [other overload](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L890-L963) batches the fine operator as well. A count of columns is not a count of launches. The new method can change which path is usable. The $b^2$ entries also couple different basis batches through the transpose. Tiling must include both halves of a matrix tile pair or account for keeping the intermediate values.

An out-of-place implementation of the two formulas needs the positive part of $D$, its received or locally permuted adjoint and room for outputs or a safe overwrite schedule. The final matrix remains full unless its consumption also exploits Hermiticity. [Grid's resident-memory report](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L412-L432) explicitly separates unevictable allocations from the field cache and communications. The nominal reduction in the number of Fourier modes cannot simply be credited as a reduction in peak allocation. Choose the subset of axes using full setup time, packing, attainable overlap, storage, routed transfers and the changed precision requirement. No measured preference between these variants is claimed.
