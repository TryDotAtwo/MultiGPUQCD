# Chinese accelerator ports from test kernels to physics calculations

[Review index](README.md) · [Early HIP benchmarks](accelerator-ports.md) · [Overlap implementations](overlap-performance.md) · [Chroma++ and DCUs](chromaxx-dcu.md) · [Sunway](sunway.md)

The reports below use different units even when the people and software overlap. A working port can coexist with poor multi-node performance, incomplete boundary conditions or failures late in a run. The date and the branch matter.

## Three different milestones

* The [IHEP midterm account of June 2019](https://ihep.cas.cn/xwdt2022/gnxw/hotnews/2019/202105/t20210517_6016130.html) places lattice work on Tianhe-2 and a domestic exascale prototype at the order of a hundred thousand **cores**. It mentions a separate prototype on Sunway TaihuLight. It gives no accelerator count, per-iteration time or baseline for its qualitative assessment of parallel performance.
* The [ITP-CAS cluster talk, November 2019, ROCm slide](https://indico.ihep.ac.cn/event/10818/contributions/5324/attachments/2335/2661/ITP-HPC_Cluster.pdf#page=22) reports one-card peak sparse operations of 540 GFLOP/s for GWU-code and about 450 for QUDA with Chroma. GWU-code reached about 70% of a V100 CUDA version at node level, yet the multi-node tests exposed performance problems and the authors identified unfinished parallel I/O work. QUDA multigrid passed a functionality test. The [Bi et al. proceedings, Tables 1–2](https://arxiv.org/pdf/2001.05706#page=4) specify an MI60 FP32 Dslash at 540 and **480** GFLOP/s respectively. Only the latter source fixes the stencil and precision well enough for that comparison. The two reports are poor candidates for independent replications.
* [Yang and Sun, October 2022, QUDA rocm-devel and application slides](https://indico-tdli.sjtu.edu.cn/event/1198/contributions/5337/attachments/2279/3482/2022.10.10.pdf) trace the multigrid test back to November 2019. Their application table distinguishes propagator generation and gauge generation. In particular, a staggered multigrid propagator entry coexists with unfinished generation, and the domain-wall generation entry relies on CPS. A label covering an action does not establish support for every workflow.

## OpenChiral on four and eight cards

The [OpenChiral timing slide](https://indico-tdli.sjtu.edu.cn/event/1198/contributions/5337/attachments/2279/3482/2022.10.10.pdf#page=12) describes the eight-card comparison as cross-node. The hardware illustration shows four DCUs per host, each with 16 GB. The results slide does not record the actual rank grid, the communication path, the fermion mass, the stopping test or precisely which kernels lie inside the timer.

| Lattice | DCU count and time | CPU count and time | V100 count and time |
|---|---|---|---|
| $8^4$ | 1, 38.9 ms | 1, 1,042.2 ms | — |
| $24^3\times64$ | 4, 643.68 ms | 4, 81,038.8 ms | — |
| $24^3\times64$ | 8, 538.153 ms | 8, 34,667.1 ms | 8, 457.56 ms |

At face value, holding all other work fixed on the last two rows gives about **1.20×** speedup and **60%** efficiency relative to four DCUs. This is an inference from the tabulated times. The volume changes between the first two rows. The one-card CPU ratio therefore cannot supply a one-to-eight strong-scaling point.

The extracted slide text gives **82.9%** in the summary and **84.86%** in the table for the eight-card comparison. The inverse-time ratio at equal work is $457.56/538.153\simeq85.0\%$. The source available here does not resolve whether digit extraction, averaging or a different run accounts for the differences. The robust statement is that the displayed eight-DCU time exceeds the eight-V100 time. This is a separate experiment from the [roughly 88% weak-scaling efficiency at eight DCUs](chromaxx-dcu.md), which changes volume and uses a one-DCU reference.

## What actually ran and what went wrong

The [next slide](https://indico-tdli.sjtu.edu.cn/event/1198/contributions/5337/attachments/2279/3482/2022.10.10.pdf#page=13) associates OpenChiral with [Zhao et al., χQCD, abstract and acknowledgments](https://arxiv.org/pdf/2207.14132). That paper explicitly names OpenChiral alongside GWU-code and Chroma with QUDA under HIP. It also names Grid, GPT and Qlattice for domain-wall propagators and multiple computing facilities. This supports use in a real mixed-action study. It leaves the fraction of elapsed time attributable to each code unresolved.

The observable was the shift of the mixed valence–sea pion mass squared from the average of the two unmixed squared masses. Over the spacings studied, roughly 0.04–0.19 fm, the authors found behaviour compatible with fourth-power suppression on domain-wall and HISQ seas and potentially much larger effects on clover seas. [Lin et al., CLQCD](https://arxiv.org/pdf/2603.04230) later compare clover valence results on four spacings of $2+1+1$ HISQ and six of $2+1$ clover sea ensembles. Several masses and decay constants agree within uncertainties after extrapolation. That agreement concerns other observables in a combined limit. It does not set the mixed pion splitting to zero at the finite spacings used for comparison.

The [2022 status table](https://indico-tdli.sjtu.edu.cn/event/1198/contributions/5337/attachments/2279/3482/2022.10.10.pdf#page=14) supplies important negative evidence about that deployment.

| Path | Qualification at the time |
|---|---|
| QUDA on DCU | Incomplete HISQ antiperiodic-boundary and precision-switching support. HISQ multigrid reported slower than CG. Clover and twisted clover had broader multigrid support. The HIP QDP-JIT path needed for further HMC work was listed as untested. |
| GWU-code | Clover and overlap, with two-level deflation for overlap. The authors flag intermittent Dslash errors during long iterations without specifying their frequency or cause. |
| Native code in the fund project | About 80% of V100 performance on one DCU. Multi-card compatibility still under debugging. This entry and the OpenChiral table cannot safely be pooled without identifying the executable and workload. |
| CPS | Domain-wall generation with parameter dependence, no multigrid in this entry and about one quarter to one half of V100 performance depending on the driver. |
| SWLQCD and Qsunway | A clover implementation fixed at $16^4$ per core group without even–odd preconditioning. Much non-solver work remained on management cores. Later [Sunway implementations](sunway.md) have different restrictions. |

The negative HISQ comparison lacks enough detail to match the later [Perlmutter study](https://indico.global/event/14504/contributions/137815/attachments/64154/123963/hostetler.pdf#page=17) reporting about 17× for a light-mass solve against CG on 216 nodes. The latter fixes a different software generation, machine, light system and timer. Neither result establishes the relative cost of a complete staggered trajectory across platforms. See [coarsening, mass shifts and excluded setup](hisq-domain-wall.md).

## Later evidence is heterogeneous

[Liuming Liu's development slide](https://indico.ihep.ac.cn/event/21331/contributions/162514/attachments/81015/101768/%E6%A0%BC%E7%82%B9QCD%E7%A0%94%E7%A9%B6%E8%BF%9B%E5%B1%95-%E5%88%98%E6%9F%B3%E6%98%8E.pdf#page=10) mentions Sugon DCU, Huawei Ascend and Tianhe-3 work. A development entry alone supplies no timing. A [site guide for Chroma](https://cchelp.ihep.ac.cn/experiments/LQCD/) gives a concrete example of why counts need disambiguation. The allocation asks for eight tasks and two V100s, then launches two MPI processes with geometry $1\times1\times1\times2$. The sample shows neither actual utilization nor a measured rate. At the other end of the evidence scale, [kwqft](staple-support.md) reports a measured change in platform ordering with colour count for pure gauge updates. Its CPU-node series and its fixed-size accelerator comparison have different denominators from all the fermion results above.
