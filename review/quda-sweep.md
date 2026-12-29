# What an occupancy and tile sweep actually selects

[Review index](README.md) · [Site order](slab-order.md) · [Packing a partial tile](quda-tile-pack.md) · [Cache provenance](quda-cache.md) · [Gaussian-process search in openQCD](openqcd-and-tuning.md)

## A historical control for the choice of parallelism

[Kaczmarek et al., §§2–4](https://pos.sissa.it/214/044/pdf#page=4) compared register blocking, two-dimensional thread blocks exploiting texture-cache reuse, and combinations for single-precision HISQ on Kepler. They tuned by accelerator, lattice and number of sources, kept linear algebra separate per source in different streams and could retire converged columns. They also studied Xeon Phi with cross-site vectorization. With four right-hand sides the authors report about twice the performance of one. The test used **one** accelerator. Best rates at four sources required volumes above $32^3\times8$ in that study. The number of sources in a solve, per block and per thread are distinct variables with different costs.

[QUDA PR 1674](https://github.com/lattice/quda/pull/1674) proposes a further combination at 2a88eb9f. Its reported figures are author measurements on specific configurations, with the patch open at inspection. In particular, the partitioned tests in the description run on one physical GPU.

| Change | Conditions reported | What changes |
|---|---|---|
| Sources per thread | GV100, $24^4$, staggered/asqtad, double through half, 1–16 sources | Tuned up to four within 0.1% of best fixed choice on average, fixed one about 5% below, up to 50% gain in a half-precision reconstruction-9 case |
| Coupled occupancy and shared-memory capacity | B300, $24^4$, 1/8/16 sources | Dslash tuning duration 0.36×, mean performance about +0.2%, first CG including tuning 5–29% faster and unchanged steady state |
| Interior traversal | GV100 | Mean +3.9%, up to +11%, no gain at one source, around 7× the interior tuning duration |

## Candidate generation before any timing

* [The build](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/CMakeLists.txt#L216-L234) defaults the staggered maximum tile to one and can override it per precision. [The search](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L363-L428) either keeps the maximum or scans from one through the smaller of the compiled maximum and the halo's fifth extent. For ordinary one-spin batches this extent counts sources. A tile of $b$ results in $\lceil r/b\rceil$ source groups. [The tail](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/kernels/dslash_staggered.cuh#L376-L410) uses a smaller compiled body. Compiling for a larger maximum may itself change resource use. A runtime sweep cannot recover a body omitted from the binary.
* [Bit 64 of the communication mode](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L390-L440) suppresses tile tuning and keeps the source and parity dimensions local to the block for the combined NVSHMEM kernel. It also changes the [minimum and stride](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L224-L225) of the site dimension from 16 to 8. [Extra packing and exterior blocks](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L229-L260) have separate limits. [Slab candidates](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L275-L346) must meet divisibility constraints. Thus the tested space depends on the exchange policy. [A separate build issue](quda-tile-pack.md) limits transfer of these results to NVSHMEM.
* [The descriptor](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L65-L89) distinguishes fixed and tunable tile maxima, slab opt-in and prefetch. [Tile and slab switches](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L105-L136) are off by default. [An untuned launch](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L446-L468) uses the compiled maximum and ordinary site order. The tile loop is inside the slab loop in [the increment expression](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/dslash.h#L417-L420).
* [The 2-D reduction tuner](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/tunable_reduction.h#L20-L47) opts out of the shared-memory sweep. [The HIP capacity description](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/targets/hip/device.cpp#L184-L194) uses one capacity, no reserved bytes and unit granularity. Performance of the new CUDA sweep cannot be transferred to that branch by name.

## Which part of the occupancy reduction can be justified?

Use the model in [advanceSharedBytes](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L741-L795). Let $M$ denote the maximum number of active blocks returned by the [warm-up query](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/targets/cuda/tunable_kernel.h#L51-L60) at the kernel's base dynamic allocation and [maximum requested carve-out](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/targets/cuda/quda_api.cpp#L639-L654). At candidate capacity $C$, dynamic allocation $d$, static usage $s$, reserve $r$ and granularity $g$, the modeled allocation and block count for nonzero shared usage are

$$
 a(d)=g\lceil(d+s+r)/g\rceil,\qquad n_C(d)=\min(M,\lfloor C/a(d)\rfloor).
$$

For zero static plus dynamic usage the code returns $M$. For a target $n<M$ and a fixed capacity the largest rounded allocation fitting $n$ blocks is $a_*=g\lfloor C/(ng)\rfloor$. If the base allocation fits, test $d_*=\min(d_{\max},a_*-s-r)$. Whenever a legal allocation achieves exactly $n$, this largest allowed choice also achieves $n$. Monotonicity prevents more resident blocks and the construction prevents fewer. This proves the inner **feasibility** test in this model, assuming the reported dynamic limit and allocation rules hold. It does not prove equal speed at all allocations with the same block count.

There are several remaining performance assumptions.

1. [The capacity table](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/targets/cuda/device.cpp#L496-L540) derives sizes from driver-related occupancy routines and falls back when unknown. It discards all but the largest capacity for L2 below 16 MiB. The PR cites a 1–4% loss with larger L1 on GV100 and keeping A30 on the other path. That threshold is an empirical exclusion, not a consequence of the allocation equation. The footprint varies with the stencil, block, packing and fields.
2. [The step ratio of 0.75 and floor of 128 resident threads](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/tune_quda.h#L229-L253) shorten the traversal. Feasible levels in between can be missed. The additional throttling loop tests threads, which are not interchangeable with active warps for partial blocks. For example, four blocks of 16 threads occupy four nonempty 32-lane warps but contribute 64 threads to the floor. This concerns the descending sweep, not the initial launch.
3. [The launch](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/targets/cuda/quda_api.cpp#L152-L185) uses a function attribute on older runtime/driver paths and a launch attribute on the newer path when compiled with suitable headers. The [CUDA programming guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html) describes capacity rounding and the preference semantics of the function attribute. The [best practices guide, §11.1](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#occupancy) discusses nonmonotone returns from occupancy. Requested capacity, predicted residency, measured residency, traffic and time remain distinct.

## How timings become a policy

In the absence of overrides, [the defaults](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/include/tune_quda.h#L283-L310) are two timed applications per first-pass candidate, ten survivors, and a second pass of at least three timed applications with an intended time floor of 1 ms. [Pass one](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L1093-L1159) includes an extra untimed application per candidate. [The bounded queue](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L905-L924) uses observed time. [Pass two](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L1154-L1205) uses the same repetition count for the survivors, derived from the fastest first-pass observation, warms each and takes the fastest successful average. With $K$ attempted candidates, $J$ survivors, no aborts and positive measured best time $t_1$ in seconds, the application count at this level is

$$
 3K + J[1+\max(3,\lceil 10^{-3}/t_1\rceil)] .
$$

Nested setup, compilation, actual work of a policy application and communication can dominate that count. [The selected rank and tuning mode](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L1060-L1081) determine participation. Policy and combined-kernel tuning [broadcast the shortlist](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L1154-L1159), and [the cache can also be broadcast](https://github.com/lattice/quda/blob/2a88eb9f521525c0d5bf304be9d09d26a0c50384/lib/tune.cpp#L1222-L1235). A short candidate time at the selected rank does not separately establish a minimum of the slowest rank's whole solve time.

## Price of a search

If interior tuning normally costs $C$ and the extended sweep costs $7C$, the additional expense is $6C$ when both plans start cold. If a throughput improvement $g$ persists on the relevant calls and their baseline exposed time totals $T$, the most direct comparison is

$$
 T\,g/(1+g)>6C .
$$

With $g=0.039$ as a **scenario**, this needs $T/C>159.8$ approximately. A warm incumbent can make the incremental price larger. Overlap can make exposed savings smaller. An average of improvements across geometries cannot be substituted for the actual weighted savings of a campaign. A cheaper cold start with unchanged steady state, as on the B300 example, has a different payoff even for short runs.

For uncertain performance, use expected *remaining* loss $L(a,\theta)$ of each valid plan, conditional on the workload, and predictive observation $Y$ of a proposed probe. For a probe leaving the work and feasible set otherwise unchanged, gross decision value is

$$
 \min_a E[L(a,\theta)]-E_Y\min_a E[L(a,\theta)\mid Y].
$$

Charge the incremental cost of the probe, including failures, synchronization, setup and compilation. If useful work is done or state is changed, compare complete conditional continuations with the best plan available without probing, counting that work once. Large common-mode timing fluctuations can leave every relative decision unchanged. Even perfect information has value bounded by the expected loss of the incumbent relative to the statewise best plan. When only bounds are defensible, a bound on the **entire remaining possible saving** below the price rules out probing. An upper bound above the price alone does not recommend it. None of the measured percentages supplies a prior for an unmeasured distributed job.
