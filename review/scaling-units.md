# What does “scales” mean in a lattice calculation?

[Review index](README.md) · Reading notes and worked comparisons

A site update, a converged propagator, a trajectory, an independent configuration and a correlator at a specified uncertainty have different denominators. The following examples show why this matters even within a single paper. All measurements below are those of the cited teams. The efficiency ratios are derived here from their published numbers.

## Three axes to keep separate

* **Partition one coupled object.** Fix the field, boundary conditions, stencil, sources, precision and numerical target. For a time $T_p$ on $p$ devices, strong efficiency relative to a feasible reference $p_0$ is $p_0 T_{p_0}/(p T_p)$. For fixed work one may substitute the inverse throughput ratio for the time ratio. A missing one-device run is common for reasons of capacity.
* **Grow the coupled object.** Keep local dimensions fixed. Weak efficiency is $T_{p_0}/T_p$ for the same operation per local volume. For aggregate rates it is $(R_p/p)/(R_{p_0}/p_0)$. Holding local volume alone leaves shape, split dimensions and network paths undetermined. Changing the physical volume, spacing or mass can change Krylov iterations and autocorrelations even when a stencil scales perfectly.
* **Schedule independent work.** Fix the whole list of requested measurements and distribute configurations, source times, noise vectors or independent streams over groups. Report makespan, occupied device-hours, simultaneous job count, group size and the slow tail including launches, shared files and failures. Computational independence of two sources on one configuration implies no statistical independence.

## HISQ Dslash reveals two distinct reversals

[Mazur et al., SIMULATeQCD, §§5.1–5.3, Tables 1–3](https://arxiv.org/pdf/2306.01098#page=13) report single-RHS FP32 scaling on Perlmutter (four A100s/node) and Frontier (four MI250X packages/node, **eight GCDs**). The unit of the Frontier tables is one graphics compute die. For a global $96^4$ the tables allow a common four-worker reference within each machine. For a local $32^4$ they allow both a single-worker and a full-node reference.

| Observation | Perlmutter | Frontier |
|---|---|---|
| Strong, 4 to 256 workers, aggregate TFLOP/s | 5.07 → 96.47 | 3.01 → 40.63 |
| Strong efficiency at 256 relative to 4 | 96.47/(64 × 5.07) ≈ 30% | 40.63/(64 × 3.01) ≈ 21% |
| Weak efficiency at 256 relative to 1 | 120.44/(256 × 1.36) ≈ 35% | 165.72/(256 × 0.93) ≈ 70% |
| Weak efficiency at 256 relative to a full node | 120.44/(64 × 4.54) ≈ 41% | 165.72/(32 × 5.58) ≈ 93% |

First reversal. A higher single-worker rate coexists with a lower aggregate weak-scaling rate at 256. The descriptions of good weak scaling need a reference point. Frontier looks close to ideal from one *node* onward, with an appreciable loss already inside it. This comparison changes the number of nodes, routing and injection capacity at equal worker counts. The tables alone cannot identify a causal hardware advantage. The Perlmutter strong rate almost doubles between 128 and 256 after much slower earlier growth. Extrapolating a smooth fitted law through this interval would be risky.

Second reversal. The many-RHS experiment is a separate single-device experiment. In the authors' traffic model for $n$ RHS and $b$ bytes per real word,

$$I(n)=\frac{1146n}{b(288+102n)}.$$

Gauge reuse improves the model monotonically, with a finite limit. Actual FP64 performance drops from 2.76 to 2.44 TFLOP/s between 10 and 12 RHS on the A100. On one MI250X GCD it reaches 1.14 at 3 and 1.10 at 12. The paper explores factorizations across an in-thread loop and a block dimension. Spill and cache reuse matter. Its proposed L2 explanation for the difference is a hypothesis. Logical bandwidth above peak HBM can be consistent with cache hits. The model excludes interconnect, reductions and solver convergence. None of these batch sizes is a portable cutoff.

## A project score can obscure the dominant gain

The [ECP challenge definition](https://www.exascaleproject.org/research-project/latticeqcd/) pairs configuration generation with measurements for each of HISQ, domain wall and clover. The [FY20 Q4 milestone report, §3.1.3, Eq. 1 and Tables 8–12](https://www.exascaleproject.org/wp-content/uploads/2022/02/ECP_AD_Milestone_Map-Applications-to-Target-Exascale-Architecture_v1.0_20210331_FINAL.pdf#page=32) weights wall time by machine fraction in an ensemble setting and can correct for changed problem complexity. Its Summit comparison uses baseline-scale problems without that correction. The arithmetic mean 22.42 includes clover generation 80.35 and measurements 5.65, while DWF gives 3.37 and 3.15. The team attributes much of the clover generation jump to deploying adaptive multigrid there.

A campaign with time fractions $w_i$ on the same baseline and genuine stage speed ratios $s_i$ would instead give $1/\sum_i w_i/s_i$ for sequential work with unchanged counts. Machine-fraction scores cannot simply be inserted for $s_i$. The later ECP project headline and this dated table concern different stages of the programme. Neither yields the wall-time speedup of an arbitrary ensemble, let alone its variance reduction.

## One MPI solve versus a whole list of measurements

[Clark et al., 2025, §§VI–VII and Figs. 1–5](https://arxiv.org/pdf/2510.26313#page=5) study nucleon scattering with Laplacian-Heaviside (LapH) sources. A subtask creates a source on one time slice but needs the full $64^3\times192$ space-time volume for propagation. Their campaign model has 192 source times and 1,000 configurations. The dedicated runs measured batches of work. Multiplying the two numbers does not certify completion of 192,000 subtasks.

* On El Capitan the fixed-subtask study spans 6–128 nodes with four GPU ranks per node, includes I/O and excludes scheduler overhead. The team selects eight nodes per group after a marked change in return on adding nodes.
* Up to 10,752 nodes participate by running groups concurrently. Fig. 1 times subtasks with I/O and without scheduler startup. Fig. 3 includes batch launch overhead under Flux. This is evidence for useful scaling of a production **work queue** well beyond the attractive range for a single coupled subtask.
* The batched-solver weak-scaling result in Fig. 2 is on Alps. The roughly 240-fold best node-hour comparison in Fig. 5 uses a previous CPU workflow and different job parameters. The detailed scaling ensemble has roughly twice the physical quark mass. A physical-mass $96^3\times192$ study is mentioned separately.

This is a direct counterexample to the assumption that the largest useful job must be a single partition. It depends on available independent tasks, memory per group and shared I/O. A long single Markov chain cannot be cut at arbitrary trajectory boundaries to obtain the same concurrency.

## What would decide the allocation?

For identical independent tasks, $P$ available workers and a feasible group size $g$, an idealized bound for $M$ tasks with deterministic group time $t_g$ and no interference is $\lceil M/\lfloor P/g\rfloor\rceil t_g$. In the large-backlog limit with exact divisibility the objective becomes minimizing $g t_g$. For one task the objective is minimizing $t_g$. If shared files, simultaneous collectives, variable convergence or setup reuse matter, replace the idealization with the measured distribution for concurrent groups and their actual dependency graph. Include the last partly occupied wave. Recompute the feasible set when the live field, basis, buffers or process layout changes.

The first quantity worth learning is which of these schedules is legal and whether there is a backlog. More detailed network timing can change a decision only among the remaining feasible schedules. In particular, a new halo kernel can improve the best single-job latency yet have little effect on the best campaign throughput.
