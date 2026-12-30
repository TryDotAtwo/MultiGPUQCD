# What the 541.7 GFLOP/s coarse kernel computes

[Review](README.md) · [Grid performance records](grid-records.md) · [Halo payloads](halo-bytes.md) · [Dense bottom](dense-bottom.md) · [Two-hop support](pv-phases.md)

**Grid's legacy kernel on the recorded Frontier geometry performs six times as many row products as survive extraction.** The published developer numbers are internally consistent with that interpretation. The multiple-RHS implementation already stores and computes only owned matrix rows. This changes the baseline even at one right-hand side.

## Match the numbers to the source

The [developer record](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L14-L34) specifies $48^3\times96$, $L_s=24$, MPI $3\times6\times4\times4$ on Frontier, 288 ranks/GCDs, blocks $4\times4\times3\times4$, 60 vectors and 33 points for the first normal-operator path. It reports 541.7 GFLOP/s for the kernel, 1119.6 GB/s, and 1,188 microseconds of exchange in about 3.2 ms per multiply. This is a development record rather than a matched reproduction. For instance its smoother uses 20 steps and a high-mode estimate divided by 80. The [checked example](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_mdagm.cc#L84-L109) uses 12 and divides by 40.

Per rank the four-dimensional fine lattice is $16\times8\times12\times24$. The owned coarse grid has shape $4\times2\times4\times6$, volume 192. The fifth dimension has collapsed to one. The [cell depth](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L111-L119) is one even when two different axes can be crossed. The [padded grid](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/lattice/PaddedCell.h#L264-L284) adds two sites along each MPI-split axis. This gives $6\times4\times6\times8=1152$ sites.

This matters for **rows**, not just columns, in the [legacy operator](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L123-L136).

* [Matrix setup](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L671-L695) exchanges and pads the matrix at each offset, also constructing an adjoint when requested.
* [The counters](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L154-L176) take the volume from the padded input. For $p$ points and basis dimension $b$ they charge $8pb^2$ real operations per site and $16p(b^2+2b)$ bytes in complex double precision.
* [The actual kernels](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L209-L245) compute the products and the sum on every such row. Only [the unpadded interior](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/lattice/PaddedCell.h#L287-L302) survives. The [timing output](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L247-L256) uses that same padded work count.

| Per rank, one vector | Owned result | Legacy padded computation |
|---|---:|---:|
| Rows | 192 | 1,152 |
| Complex $60\times60$ matrix blocks | 6,336 | 38,016 |
| Matrix bytes at 16 bytes per complex entry | 364,953,600 | 2,189,721,600 |
| Nominal real operations | 182,476,800 | 1,094,860,800 |

Dividing the padded work by 541.7 GFLOP/s gives about 2.021 ms. Adding 1.188 ms gives 3.209 ms, consistent with the rounded record. The source byte model predicts $541.7\times 2(1+2/60)\simeq1119.5$ GB/s directly. These two rates are essentially the same evidence. The formula does not measure HBM transactions, including cache behavior, the partial sum pass, extraction or traffic outside the kernel.

Renormalized to retained rows the kernel gives **90.3 GFLOP/s**, and the 3.2 ms whole call gives **57.0 GFLOP/s** on that convention. The quoted bandwidth is about 70% of the [1600 GB/s ceiling](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L148-L154). Inferring 97% of a roofline from that same ceiling and byte formula would need another bandwidth baseline. Neither arithmetic renormalization nor deleting redundant products promises a sixfold wall-time gain. Even removing the kernel entirely leaves the recorded exchange and any other overhead if they remain serialized.

## Two independent sources of redundant work

For a general owned grid with shape $n_\mu$, distributed axes $D$ and one halo layer, the padded-to-owned ratio is

$$
R=\prod_{\mu\in D}(1+2/n_\mu).
$$

A radius-one two-hop stencil only needs ghost columns on faces and intersections of two faces. Expanding $R-1$ and retaining terms of degree one and two counts those columns per owned site when the neighbors are distinct. The remaining terms count excess columns in the full box.

On the recorded shape the 960 extra sites are 448 faces, 368 two-face intersections, 128 three-face intersections and 16 four-face intersections. Thus removing the last two kinds could drop 144 of 960 ghost positions. Removing all 960 *output rows* is a different optimization. The 816 required input positions remain. Counts describe logical slots and do not assume that face and diagonal neighbors cost the same or that a diagonal was sent directly.

## What is already implemented

[The multiple-RHS paper, Eq. 19 and discussion](https://arxiv.org/pdf/2409.03904#page=13) distinguishes padded input and owned result. The source of the [three-level driver](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm_multigrid.cc#L167-L186) uses a [scalar coarse layout](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/PVdagMMultiGrid.h#L137-L151). The [coefficient array](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L340-L366) is allocated on owned sites. [Input B includes ghosts and output C does not](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L454-L486). The [neighbor table](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L535-L560) maps the owned rows to their padded inputs. [The apply path](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1113-L1145) exchanges the input and bases its nominal operation count on the original volume. Owned-row multiplication is therefore prior implementation evidence, including for a single RHS in this path. A side-by-side timing would still need the same precision, solver, geometry and grid residency.

## Which plan does that path choose?

At $b=60$ the [grouped policy](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L112-L126) cites 530, 695 and 728 GB/s at batches 1,024, 9,216 and 33,792 for single-precision $60\times12\times60$ on MI250X. It sets the target to 9,216. The [folded alternative](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L164-L178) cites a change from 487 to 912 GB/s at one RHS and 625 to 823 at twelve on increasing the inner dimension from 60 to 1,980, then 304 at 4,860. [A second comment](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L229-L251) records a 7.6% gain at one and 7.6% loss at twelve including the gather at a production point. A component win and an overall loss can coexist. It remains unclear whether all conditions behind those two comments matched.

The [actual choice](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L211-L251) uses $K_{\rm fold}=\min(p,\max(1,\lfloor2048/b\rfloor))$ legs per inner dimension when the RHS count is at most four. Otherwise it groups $\min(p,\max(1,\lceil9216/V\rceil))$ legs in the batch, where $V$ is the local owned volume. The cited endpoints alone do not locate a crossover between four and five. The policy adapts to shape but leaves the device, precision and topology implicit. It does not compute the value of another timing over future applications.

There is also a memory consequence. The [allocation path](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L494-L532) creates grouped partials even when it will additionally allocate the folded gather buffer. On $V=192,p=33,b=60$, both counts are 33. Each of these buffers alone uses $192\times33\times60$ complex numbers per RHS. Only one of the [folded multiply](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1154-L1196) and [grouped multiply and sum](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1201-L1244) paths is needed for that call. Count actual simultaneous storage when choosing a plan. In the absence of a binding memory limit a buffer reduction alone gives no timing evidence.
