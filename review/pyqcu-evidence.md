# PyQCU and QUDA across four measurement records

[Implementation and tuning](pyqcu-code.md) · [Chinese accelerator platforms](chromaxx-dcu.md) · [Wilson multigrid](wilson-multigrid.md) · [Matched measurements](measured-comparisons.md)

A favourable multigrid comparison in one set of small tests, negative strong scaling in another and a reversal between raw and smeared fields in a third can all hold. They come from different accelerators, revisions, residual rules and definitions of elapsed time. The evidence here comes from the implementation authors. The released source, internal comparison reports and a conference talk share provenance.

## 1. A conference comparison on NVIDIA GPUs

[Zhang Xin's October 2026 contribution](https://indico.itp.ac.cn/event/437/contributions/2860/) identifies the project. The numerical record here is the [authors’ slide source](https://github.com/ZhangXin8069/PyQCU/blob/95c119c68430f40666ead2311d8991a979cffc34/docs/High-Performance%20Implementation%20of%20Multigrid%20Solver%20for%20Lattice%20QCD_presentation.tex#L657-L701) and [technical report](https://github.com/ZhangXin8069/PyQCU/blob/95c119c68430f40666ead2311d8991a979cffc34/docs/High-Performance%20Implementation%20of%20Multigrid%20Solver%20for%20Lattice%20QCD.tex#L549-L571) in an October revision. The binary presentation file at the conference was unavailable for comparison.

The report compares QUDA 1.1.0 with PyQCU on one Tesla V100 SXM2 32 GB or two PCIe P100 16 GB GPUs with a $2\times1\times1\times1$ rank grid. Both precisions include $8^3\times16$ and $16^4$. The larger requested shapes are $16\times32\times32\times48$ for complex64 and $16\times16\times32\times32$ for complex128. A pair uses common input and configuration checks, one cold invocation, two warmups and a median of five steady solves per side. The reported independent acceptance criterion is $\|b-Dx\|/\|b\|<5\times10^{-6}$, even for complex128. The [largest reported residuals](https://github.com/ZhangXin8069/PyQCU/blob/95c119c68430f40666ead2311d8991a979cffc34/docs/High-Performance%20Implementation%20of%20Multigrid%20Solver%20for%20Lattice%20QCD_presentation.tex#L711-L735) are about $7.40\times10^{-7}$ and $7.97\times10^{-7}$ for PyQCU and QUDA respectively.

The [trace-off group medians](https://github.com/ZhangXin8069/PyQCU/blob/95c119c68430f40666ead2311d8991a979cffc34/docs/High-Performance%20Implementation%20of%20Multigrid%20Solver%20for%20Lattice%20QCD.tex#L621-L644) below are ratios $t_{\rm QUDA}/t_{\rm PyQCU}$. Values above one favour PyQCU. Each entry aggregates just two or three matched cases.

| Device and precision | Two-level MG | Three-level MG | BiCGStab | Cases per entry |
|---|---:|---:|---:|---:|
| 1 V100, complex64 | 2.5717 | 4.7366 | 0.2818 | 3 |
| 1 V100, complex128 | 2.0269 | 3.2174 | 0.2580 | 3 |
| 2 P100, complex64 | 1.7773 | 1.7944 | 0.3416 | 2 |
| 2 P100, complex128 | 1.2502 | 1.1517 | 0.2284 | 3 |

The headline median 1.025 pools 66 pairs across tracing modes and solvers. The authors count 21 of 22 trace-off MG pairs in favour of PyQCU. The zero of 22 BiCGStab result pools both tracing modes. [Six requests for the larger complex64 P100 case](https://github.com/ZhangXin8069/PyQCU/blob/95c119c68430f40666ead2311d8991a979cffc34/docs/High-Performance%20Implementation%20of%20Multigrid%20Solver%20for%20Lattice%20QCD.tex#L678-L686) ran into memory or a 570 s setup limit. Smaller substitutions were excluded from the exact comparison. These omissions restrict the population the median describes. The two device rows cannot also serve as a scaling pair because the hardware changes.

## 2. Within-node strong scaling on Hygon DCUs

The [October DCU record](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/qcu_quda_solver_dcu_l24_20261029.md#L5-L30) fixes a $24^3\times64$ LIME-derived complex64 problem. It describes a four-card node, one MPI rank per accelerator, Pre-Wukong D160A1, gfx906, 64 compute units and about 16 GiB per device. Hardware inspection and the three timing jobs used different hosts of the same scheduler resource class.

The [corrected repeat table](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/qcu_quda_solver_dcu_l24_20261029.md#L94-L111) supersedes a single invocation in the same report. The report separates one warmup from five timed solves, each with the initial guess reset. The coarse cache is already built. Its [reported setup](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/qcu_quda_solver_dcu_l24_20261029.md#L52-L58) took about 206 seconds.

| Ranks | Grid | Median solve, s | MAD, s | Iterations | Native full relative residual |
|---:|---|---:|---:|---:|---:|
| 1 | 1×1×1×1 | 0.30169 | 0.00222 | 20 | 2.5824e−7 |
| 2 | 2×1×1×1 | 0.46191 | 0.00145 | 20 | 2.5827e−7 |
| 4 | 2×2×1×1 | 1.02467 | 0.00411 | 20 | 2.5812e−7 |

More cards increased elapsed solve time at unchanged outer iteration count in this series. The measurements do not separate local kernel slowdown, communication, synchronization or rank placement. The independent residual was explicitly skipped. The [QUDA comparison failed in the runtime stack](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/qcu_quda_solver_dcu_l24_20261029.md#L78-L90), while [the larger case](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/qcu_quda_solver_dcu_l32_20261029.md#L125-L139) lacked an accepted cache build. Neither failure yields a competitor timing. The [later provenance note](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/qcu_l24_solver_timing_20261111.md#L1188-L1197) says the underlying DCU logs are absent from the working tree.

## 3. A corrected multi-node comparison in December

The [December report, §6.10.1 v3](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1642-L1681) covers a separate AC9R environment using Z100SM DCUs. The report distinguishes it from [Kunshan with a different software stack](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1557-L1560). Earlier tables in the file include disabled QUDA tuning, a different iteration cap and an invalid QCU hierarchy construction. The authors describe an even/odd clover inverse alias in the null-vector builder. They rebuilt the library and repeated the affected QCU MG entries while retaining unaffected standalone and QUDA entries. The older columns are superseded for this comparison.

* The [input records](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L171-L187) give $m=-0.277$, $c_{\rm SW}\simeq1.16092$ and an antiperiodic temporal phase. The $24^3\times64$ and $32^3\times64$ matrices cross the raw field or one stout step at $\rho=0.125$ with point, wall and Laplacian eigenvector sources. The [fixed decomposition](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/logs/v202612170615.txt#L70-L72) is $1\times1\times1\times4$ on four ranks. The [corrected run record](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/logs/v202612172050.txt#L219-L225) gives one node with four DCUs for these sizes. For $48^3\times96$ only the raw point source was tested, with eight DCUs on four nodes on a [2×1×1×4 grid](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/refer/huzc/run_ac9r_aligned_l48.sh#L36-L41).
* The [solver targets](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1646-L1664) are $5\times10^{-7}$ and $5\times10^{-9}$ for complex64 and complex128, respectively, with up to 5,000 iterations. The strict comparison requires a successful converged report and a final independent residual at most **1.05 times** the nominal $10^{-6}$ or $10^{-8}$ threshold. The solver status alone is insufficient.
* [Both suites include standalone solvers](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1698-L1709). QCU tests an outer solver and smoother selection with 20 coarse vectors and $4^4$ blocking. QUDA's tuned two-level MG entry uses six vectors and $2^4$ blocking. QUDA runtime tuning was enabled. The algorithms and hierarchy parameters are different. This compares the available configurations, including per-case selection, with no claim that every configuration was explored on either side.

Selected [fastest accepted solve times](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1711-L1740) in seconds are shown without setup. The two columns report time directly. The original December ratio column has the **opposite orientation** to the October presentation.

| Lattice, field, source | Precision | PyQCU | QUDA | Interpretation |
|---|---|---:|---:|---|
| 24, raw, point | complex128 | 0.0811 | 0.0757 | Mixed BiCGStab on both sides |
| 24, stout, point | complex128 | 1.5085 | 1.7436 | QCU MG against QUDA mixed BiCGStab |
| 24, stout, Laplacian | complex64 | No accepted case | 4.2410 | A reported QCU MG time of 1.0183 s has residual 2.294e−6 |
| 24, stout, Laplacian | complex128 | 1.6938 | 1.9485 | QCU MG took 47 final iterations with residual 6.004e−9 |
| 32, stout, point | complex128 | 4.0460 | 4.2360 | QCU MG against QUDA mixed BiCGStab |
| 48, raw, point | complex64 | 0.4832 | 0.5291 | BiCGStab on both sides, eight DCUs |
| 48, raw, point | complex128 | 0.8416 | 0.7780 | Mixed BiCGStab on both sides, eight DCUs |

The [MG-labelled comparison](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1742-L1771) and [acceptance table](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/kunshan_pyquda_pyqucu_benchmark.md#L1804-L1818) need separate denominators. Among pairs where both MG entries pass, the authors count QCU faster in 4 of 11 complex64 and 6 of 13 complex128 cases. Across all tested arms the authors report five complex64 wins out of thirteen requested cases, with only eleven accepted on the QCU side. A missing result is a coverage failure. It has no timing ratio. Some QCU entries under the MG preset select a BiCGStab outer mode. The label does not fix a single executed iteration sequence.

For the $24^3\times64$ stout Laplacian complex128 example, the [separate QCU setup entry](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/logs/v202612172050.txt#L144-L153) is 34.111 s. That exceeds either reported solve by more than an order of magnitude. The solve-only winner does not establish the winner on one fresh source. The table also compares fields with different links. The reversal between raw and stout reflects a changed linear system. Smearing cannot be counted as a speedup on a fixed operator.

## 4. Many sources and different boundaries

The [project overview](https://github.com/zhangxin8069/PyQCU/blob/727740593fb8c3ff1229d2d1d9ca0a9e093e4711/docs/en/overview.md#L68-L86) reports a $32^3\times64$ four-DCU run with 48 sources, no preloaded MG cache, complex128 and mixed internal arithmetic. It reports 187.456 s for one QCU MG configuration, 166.915 s for another, 475.194 s for mixed BiCGStab and 697.550 s for tuned QUDA MG with one RHS per call. The 4.18 ratio divides the last inversion time by the fastest QCU solve time. The authors report independent residual checks and relative solution differences of order $5\times10^{-8}$ versus QUDA. This ratio concerns the listed solve stages, includes a particular choice of batching on the reference side and supplies no equal-batching comparison.

A fixed-volume rank sweep, a many-source throughput comparison and a matrix of distinct sources across machines provide complementary evidence. The eight-DCU result establishes a multi-node run. Comparing it to either smaller lattice changes the volume, decomposition and physics input together.