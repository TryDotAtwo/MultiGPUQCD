# Redstar and the sign of multi-GPU scaling

A fixed correlation calculation may run slower on four GPUs or more than four times faster. The relevant units here are a queue of contractions, the tensors retained across them and the time intervals being processed. An isolated matrix multiply omits all three.

## A matched change of GPU count

[Chen, Romero Alcalde, Winter and Edwards, SciDAC-5 kickoff, December 2022, slides on single- and multiple-GPU performance](https://indico.jlab.org/event/662/contributions/11218/attachments/8715/12564/redstar.pdf#page=23) describe building a graph contraction queue, grouping independent contractions and placing them on GPUs. Sharing one of the inputs breaks the assumption that independent operations have disjoint data. Their implementation includes contiguous spin blocks, per-GPU managers, batched complex GEMM, custom GEMV, dot and accumulation kernels and GPU permutations. Folding indices can turn a supposed matrix multiply into a matrix-vector operation.

The following uses the [tables on PDF pages 28–29](https://indico.jlab.org/event/662/contributions/11218/attachments/8715/12564/redstar.pdf#page=28), without extrapolating the times to a different mode count. The one-GPU times coincide with the MI100 column of the preceding one-timeslice table. The multi-GPU tables set batch size with GPU count. Treat device count and that batch policy as a combined change. The tables alone do not identify the network path for every copy.

|System|$N$|1 GPU s|2 GPU s|4 GPU s|$T_1/T_4$ derived|Reported evidence on traffic or evictions|
|---|---:|---:|---:|---:|---:|---|
|a0|256|11.94|13.75|15.78|0.76|No evictions, 145.19 GB moved at four|
|f0|256|21.14|27.21|29.01|0.73|No evictions, 236.20 GB at four|
|a1|128|107.56|189.28|207.14|0.52|No evictions, 1051.94 GB at four|
|Roper|64|1933.64|1073.32|429.06|4.51|Evictions 32,356 → 15,290 → 1,671|
|Deuterium|64|517.21|522.56|425.58|1.22|Evictions 17,767 → 235 → 667|
|Tritium|32|2970.04|1790.77|1323.79|2.24|Evictions 2,749 → 2,671 → 2,354|

**A falsifiable boundary.** In the slides' no-eviction, additive model call the ideally divisible compute component $C=F/q$ for FLOPs $F$ and sustained rate $q$. Let $D_p$ count additional bytes moved at effective bandwidth $B_p$. The model gives

$$T_p=T_1-C(1-1/p)+D_p/B_p.$$

Improvement requires $B_p>D_p/[C(1-1/p)]$. For a1 the table gives $5.26\,10^{13}$ FLOPs and 1699 GFLOP/s, hence $C\simeq30.96$ s. Four devices can save only about 23.2 s of that component. The reported traffic requires more than **45 GB/s** on this definition to break even. The table gives 8.56 GB/s. This effective bandwidth reproduces the timing and may itself be inferred from the model. It should not be counted as an independent measurement confirming the model. Overlap or a different assignment changes the boundary. At fixed effective bandwidth the same comparison requires cutting exposed bytes below about 199 GB.

For Roper, $T_4<T_1/4$. Even making all of $T_1$ perfectly divisible would miss this observation. At least one assumption of invariant unit costs, invariant work, a fixed serial component and purely additive communication must change. Reduced spilling with more aggregate memory is consistent with the eviction counts. Kernel efficiency and batch changes remain competing explanations. For deuterium two GPUs removed almost all evictions while making elapsed time slightly worse. At four GPUs the reported transfer volume increases from 8986 to 14552 GB relative to two, yet time decreases. Neither event count nor bytes alone is a sufficient performance statistic.

## Three different interventions in the same ecosystem

|Intervention and source|Evidence and comparison|Boundary|
|---|---|---|
|[Wang et al., MemHC, TACO 2022, §§4–6 and Tables 4–5](https://johnpzh.github.io/assets/papers/TACO-2022_MemHC_Qihan.pdf#page=22)|Explicit duplicate-aware residence, overwriting lazily released space and pre-protected LRU. On one P100 against their Unified Memory route, a1_rhopi 0.61 → 0.17 s, f0d2 16.19 → 2.67, f0d4 16.33 → 2.67. Ten loops, one interval of one configuration. Separate sweeps cover P100, V100, MI50 and MI100.|The headline up to 10.73× in rate has a broader test domain than the three real execution times. The eviction policy alone versus LRU has a much smaller reported average rate benefit of 1.21× in §6.4. This is memory management on a device.|
|[Wang et al., MICCO, IPDPS 2022, Tables II, IV, VI and Figs. 7–11](https://par.nsf.gov/servlets/purl/10357929#page=9)|Map tensor pairs according to existing copies. Allow bounded load imbalance for reuse. On eight 32 GB MI100s with a single EPYC host, speedup over Groute on the same GPU count is 1.49, 1.41 and 1.36 for the three meson functions above. Memory totals cover inputs and intermediate outputs summed across 16 slices.|The 2.25× maximum is synthetic. In the uniform example the paper reports 7877 → 13043 GFLOP/s at 1 → 8 GPUs. That is 1.66× throughput or about 21% of ideal linear growth. Winning against another scheduler at eight devices and scaling efficiently from one device are separate claims.|
|[Fast Algorithms for Scheduling Many-body Correlation Functions on Accelerators, §§II–IV and Tables II–IV](https://arxiv.org/pdf/2511.02257#page=8)|On a single 40 GB A100, EPYC 7763 and PCIe 4, change queue order within Redstar with MemHC. Sibling prioritizes locally related contractions. Tree accounts for shared dependencies and tensor sizes across whole trees. Peak is a simulated live-tensor sum after queue operations. Actual transfers and contraction times are also recorded.|Multi-GPU partitioning is listed as future work. This study cites MICCO [8] and MemHC [9]. [ConCorD, §1](https://arxiv.org/pdf/2611.36391#page=2) in turn cites the scheduling work [20]. The evidence spans distinct layers and platforms.|

MICCO's three imbalance limits correspond to two repeated tensors on the same device, repeated tensors on different devices or just one repeated, and two new tensors. Its offline regression takes tensor size, vector size, a distribution category and repetition rate. It uses a 300-sample set, a 20% test fraction and labels obtained by searching reuse settings for throughput. The authors select a random forest. Good $R^2$ on bound prediction does not measure the loss of elapsed time from a wrong assignment on a different interconnect. The method provides evidence that it can pay to leave devices unevenly loaded. Its training and coverage are consequential when moving to another workload.

## What the peak-memory objective misses

In [Tables II–IV and Figs. 6–7](https://arxiv.org/pdf/2511.02257#page=9), the two heuristics reduce the best peak relative to RS-GS on each of six cases. For tritium at $N=32$, Tree roughly halves modeled peak, reduces transfer and eviction counts, yet **increases** total movement from 0.53 to 0.74 TB. Sibling moves 1.34 TB. Tree is slightly slower than RS-GS on both tritium and deuteron. The opposite direction occurs for a0-111 at $N=1024$, 2.00 to 1.11 TB with Tree. For Roper at $N=64$, RS-GS, Sibling and Tree move 7.35, 4.91 and 5.47 TB respectively. Better peak need not minimize bytes. Tree schedule construction alone takes 17.0055 s for deuteron versus 0.0384 s for RS-GS. For Roper, 3.0959 s is small relative to the quoted 631.1 s Tree contraction. Reusing an order amortizes construction, while a change of $N$ modifies relative weights of $N^2,N^3,N^4$ tensors and can change its merit.

For a proposed multi-node extension, identify each produced tensor, its uses and sizes, permissible recomputation, live replicas, read-only sharing, permutation and partial reductions. A single producer feeding $k$ remote consumers on one device may require only one transfer if its lifetime can be extended. A cut-edge count can charge $k$ copies. A cut-net model counting distinct destinations still undercharges repeated eviction and reload. Conversely keeping that tensor live can evict a larger, costlier neighbor. Decide between independent complete work units, splitting the DAG and distributing a single contraction under the same memory and time constraints. The [2022 slides' final pages](https://indico.jlab.org/event/662/contributions/11218/attachments/8715/12564/redstar.pdf#page=30) already propose partitioning and identify the single-contraction capacity problem. A new claim needs a specific improvement over those ideas.

**Access limit.** The 2025 preprint points to a [Redstar repository](https://github.com/JeffersonLab/redstar). That path was unavailable through the repository API in this review. Implementation claims here are bounded by the authors' documents. The independently inspectable [ConCorD execution trace](contraction-planning.md) concerns different software.
