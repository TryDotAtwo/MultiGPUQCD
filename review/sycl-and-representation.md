# SYCL, order of work and the choice of reference

[Review index](README.md) · [Kokkos and OpenMP](portable-kernels.md) · [Bytes and halos](halo-bytes.md)

**Changing the question can change the winner on one card.** The best parallelization of an uncompressed stencil and the fastest admissible stencil representation are distinct optimization problems. Each also depends on which floating-point changes the calculation allows.

## How the evidence developed

* [Joó et al., P3HPC 2019, Figs. 4, 6–7, discussion](https://conferences.computer.org/sc19w/2019/pdfs/P3HPC2019-4EEo872AT37XFNn0hNAzRv/3ycTWimJcwlvnyc8hmj3Pp/6kiOQQ0fWlK2zxWsqfHPDQ.pdf) extend the [2017 Wilson comparison](portable-kernels.md) to SYCL. On V100 the POCL route yields 1114 GFLOP/s against 1070 for the basic Kokkos route. Both trail the virtual-node Kokkos variant, which **also changes the dispatch**. On KNL the reported SYCL result trails the explicit AVX-512 route by about eightfold. ComputeCPP with the NVIDIA OpenCL driver showed instability. On Intel HD Graphics with $32^4$ sites, 44 GFLOP/s becomes 41.4 while profiling. Even the measured read rate near 30 GB/s admits two explanations in their reuse model depending on allocation traffic for stores. This is an early result about these compiler, driver and layout combinations.
* [Dufek et al., P3HPC 2021](https://sc21.supercomputing.org/proceedings/workshops/workshop_pages/ws_p3hpc110.html) compare MILC-Dslash on A100, MI100 and Intel Gen9. The conference abstract establishes the platforms. The later paper below cites it as ref. 4 and gives a more detailed decomposition on **one A100**. Avoid pooling their results across hardware or treating the latter as a replication of every comparison.

## A controlled comparison and its limits

[Dufek et al., SC-W 2024, §§II–IV, Fig. 6 and Table I](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b106/555400b106.pdf) use the fat and long link terms of improved staggered Dslash, $32^4/2$ target sites in double precision and about 600.8 million useful FLOP. Their elapsed-time statistic averages ten runs of 100 kernel iterations after warmup. Table I instead profiles the **second launch** at 768 work-items per group, except 256 for 1LP.

| Work per target | Reduction | Profile duration, μs | Selected metric |
|---|---|---:|---|
| 1LP, one item | local to item | 1821.3 | 47.6% occupancy |
| 2LP, three items | separate output colors | 1078.6 | 72.7% occupancy |
| 3LP-1, twelve, i-major | group local storage and barrier | 912.9 | 73.7% occupancy, 12.9% SM throughput |
| 3LP-2 and 3LP-3, twelve, i-major | local and global atomics respectively | 996.4 and 988.6 | fewer or no reported extra shared-memory wavefronts |
| 4LP-2, 48, l-major | further split and reduction | 1353.5 | 72.3% occupancy, 34.2% SM throughput |

**Inference.** More SM activity, nearly unchanged occupancy, fewer shared conflicts or more work-items separately can all select a slower plan. In the last row time is about 48% higher than the 3LP-1 i-major time even as reported SM throughput more than doubles. A physical comparison should preserve the association of the contributing sites and the signs and adjoints. The changed summation order and atomics need a declared numerical policy. In-order queue gains for repeated kernels without overlap do not establish the best ordering for a pack/compute/receive graph.

The text reports 634 GFLOP/s for QUDA staggered_dslash_test without link compression and a maximum 10.2% improvement for their alternatives. This implies about **699 GFLOP/s**, using the rounded values. The same paragraph reports **728 and 825** for QUDA recon 12 and 9. This is a reversal in reported rates when the representation is free. It does not imply that all three storage conventions are legal for an arbitrary nonunitary fat link, or that the same accuracy, communication and setup costs survive in a solve. The paper's comparison with uncompressed QUDA answers a meaningful narrower question.

## Generate group constraints from the reduction

For 3LP there are three output colors and four direction contributions per color. For the paper's k-major order the same partial sum is distributed across items with other colors interleaved. The full 12-item tuple must fit without crossing a group boundary. For the i-major order each four-item reduction is contiguous. With the exact global-size convention of §III and $n$ target sites, admissible group sizes $b$ satisfy

$$
b\mid 12n,\qquad 12\mid b\ \text{(k-major)}\quad\text{or}\quad 4\mid b\ \text{(i-major)}.
$$

This is specific to the corresponding local reductions. The paper also restricts candidates to multiples of a 32-lane warp and at most 1024 items. Under **those search choices**, $n=2^{19}$ gives $12n=3\cdot2^{21}$. In k-major order the admissible sizes are precisely 96, 192, 384 and 768. Switching to i-major also permits powers of two from 32 through 1024. The extra warp constraint is a performance choice. The multiple of four or twelve follows from group-local dependence. With padding, tail paths or a different cross-group reduction, the constraints change. Padded lanes must still participate in any required barrier with neutral data. This is why a list of measured group sizes cannot serve as a general legality test.

## Is this what QUDA runs on Intel?

These MILC miniapp kernels are separate from QUDA's device implementation. [The ALCF account](https://www.alcf.anl.gov/news/porting-lattice-qcd-code-suite-exascale-architectures) describes the porting effort. [The USQCD computing report, portability section](https://www.usqcd.org/reviews/May2024Review/Science%20Docs/compf.pdf#page=16) discusses Grid and QUDA ports. The following distinctions resolve what those descriptions imply for a checkout.

* In QUDA revision 406f3e7, [top-level validation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/CMakeLists.txt#L72-L90) accepts SYCL and [the library](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/CMakeLists.txt#L714-L722) includes targets/sycl/target_sycl.cmake for that selection. The GitHub contents lookup of that file at this revision returned 404. This observation alone would miss the implementation.
* On feature/sycl, revision c13576f, [the target file](https://github.com/lattice/quda/blob/c13576f60a2dc50984380d1f2c8709cd915061e8/lib/targets/sycl/target_sycl.cmake#L4-L32) sets a build-time subgroup and maximum work-group size. [Initialization](https://github.com/lattice/quda/blob/c13576f60a2dc50984380d1f2c8709cd915061e8/lib/targets/sycl/device.cpp#L59-L82) selects the platform and indexed device, [rejects an unsupported subgroup size](https://github.com/lattice/quda/blob/c13576f60a2dc50984380d1f2c8709cd915061e8/lib/targets/sycl/device.cpp#L130-L135) and [configures in-order profiling queues](https://github.com/lattice/quda/blob/c13576f60a2dc50984380d1f2c8709cd915061e8/lib/targets/sycl/device.cpp#L188-L202). [Submission](https://github.com/lattice/quda/blob/c13576f60a2dc50984380d1f2c8709cd915061e8/include/targets/sycl/tunable_kernel.h#L90-L128) uses an nd_range, optional local storage and a required subgroup size. This is a concrete backend. The subgroup cannot simply be replaced by the warp width of an unrelated target.
* [The peer path](https://github.com/lattice/quda/blob/c13576f60a2dc50984380d1f2c8709cd915061e8/lib/targets/sycl/comm_target.cpp#L5-L27) returns false for peer access and leaves neighbor memory/event management empty. This rules out that QUDA peer mechanism at this revision. It does not test other MPI transports, nor does successful queue submission establish distributed speed or numerical agreement. Related [MILC exact-current](https://github.com/lattice/quda/blob/c58e314673eb390ccd3add7d8370f9da6d6d479b/lib/targets/sycl/target_sycl.cmake#L1-L19) and [sea-loop](https://github.com/lattice/quda/blob/c1714d71c38ef07faab288daa44bb0353adbda78/lib/targets/sycl/target_sycl.cmake#L1-L19) revisions also carry target files. Count these as code lineages, without inferring three independent production validations.

The decision-relevant comparison is among **legal** compressed and uncompressed layouts, group shapes and transport paths, using the remaining workload on the selected hardware. A setup-free kernel gain cannot justify changing the stored gauge representation unless conversion cost, error and reuse are known well enough to change that decision.
