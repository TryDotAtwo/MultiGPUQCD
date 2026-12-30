# Four-node propagators on thousands of nodes

[Review](README.md) · [Scaling units](scaling-units.md) · [Parallel I/O](io-layout.md) · [A MILC campaign](milc-campaign.md) · [Contraction planning](contraction-planning.md) · [Topology costs](placement.md)

**The SC18 lattice-QCD application reached nearly 20 PFLOP/s on Sierra by running many four-node propagator tasks.** That result supports distributed throughput for a particular measurement program. The strong scaling of one propagator, the performance of a mix of useful measurements and completion time of an analysis are three different questions.

## A scheduler also chooses an experimental unit

[The METAQ paper, Fig. 1 and §I](https://arxiv.org/pdf/1702.06122#page=3) shows two example timelines on Titan. [The follow-up, Figs. 1–2](https://arxiv.org/pdf/1710.01986#page=2), specifies 256 nodes. Starting 32 similar eight-node tasks together left about 28% of node-time idle. Backfilling with a mixture of eight- and 32-node tasks left about 10%. The mix changed. The paper separately estimates roughly 25% and 5% idle across typical work, giving $0.95/0.75\simeq1.27$ for the ratio of active fractions. Using the two example plots gives $0.90/0.72=1.25$. Neither number is a paired comparison of identical work at fixed per-task efficiency.

[The original limitations, §VIII](https://arxiv.org/pdf/1702.06122#page=13) matter at scale. One service-side process group per live task could overload the service nodes. The author reports a Titan failure and subsequent use of smaller partitions. [The follow-up, §2](https://arxiv.org/pdf/1710.01986#page=4) also discusses trust in declarations, filesystem scanning, site policy on CPU/GPU sharing and the lack of automatic choice between task shapes. These are historical observations about those implementations and policies.

[The mpi_jm design, §3 and Fig. 3](https://arxiv.org/pdf/1710.01986#page=5) integrates task management with the application through a library. Its 32-node drawing is illustrative. [The SC18 implementation](https://arxiv.org/pdf/1810.01609#page=5) describes groups of managers, MPI dynamic process management, blocks of nearby nodes and resource descriptions down to GPUs and slots, with integration into QMP. Keeping tasks inside blocks limits fragmentation of the interconnect locality available to the next task. It can also strand nodes in separate blocks.

## What was measured on the GPU systems?

[SC18, Figs. 3–7](https://arxiv.org/pdf/1810.01609#page=7) and the [conference copy](https://tonoi.co.jp/legacy/sc18/includes/files/gb101s3-file1.pdf#page=7) describe the same work.

| Question | Measurement | Interpretation |
|---|---|---|
| One propagator | Fig. 3 compares QUDA CG on Titan, Ray and Sierra at $48^3\times64$. Bandwidth is inferred with an assumed 1.9 FLOP/byte. | This addresses useful group size. The bandwidth curve is not an independent measurement of HBM transactions. |
| More simultaneous tasks on Sierra | Fig. 5 uses $48^3\times64$, four nodes and 16 GPUs per task. SpectrumMPI used separate submissions, up to 400 for the best run. OpenMPI used up to seven independent 100-node mpi_jm groups. MVAPICH2 used one submission managed by one mpi_jm. | Changing both MPI and launch organization prevents isolating a scheduler effect. |
| More simultaneous tasks on Summit | Fig. 6 uses $64^3\times96$, four nodes and 24 GPUs per task, one METAQ instance and a jsrun per propagator. The authors report linear weak scaling. | Different volume and GPU count per solve. There is no matched run without METAQ in this figure. |
| Largest reported Sierra workload | The text gives 3,388 nodes, about five minutes to start, nearly 20 PFLOP/s and 15% of peak. Fig. 7 gives 13,500 GPUs. | Four times the stated node count is 13,552. The caption may be rounded or count a different subset. Exact participating device count remains unresolved from these two numbers. |

The [startup discussion](https://arxiv.org/pdf/1810.01609#page=5) also mentions bringing a 4,224-node job up in three to five minutes. This is separate from attributing the 20 PFLOP/s result to 4,224 active nodes. The authors report about 20% of peak at small scale and discuss MPI settings in interpreting the lower sustained fraction at large scale. Recovering 20% at scale was a projection.

Their [work accounting](https://arxiv.org/pdf/1810.01609#page=7) assigns 96.5% to propagators, 3% to contractions and 0.5% to I/O. The CPU contractions can overlap different GPU solves. Even completely hiding that 3% alone would give about $1/0.97=1.031$ relative to a serialized sum at the same rates. This bound does not carry over to all-to-all propagators or large contraction graphs. [The Lemon study](io-layout.md) has a multi-shift workload where writing many results changes the whole-application conclusion.

## What would change a grouping decision?

For identical independent accepted tasks, let $n$ be their remaining count, $g$ the nodes per task and $B_i$ the independently usable block sizes. If every task must stay within one block, capacity is

$$
K(g)=\sum_i\lfloor B_i/g\rfloor.
$$

With simultaneous starts, common duration $t(g)$ including local I/O and no cross-task interference, equal groups finish in

$$
T(g)=A(g)+\left\lceil n/K(g)\right\rceil t(g)
$$

for feasible $K>0$. Here $A$ is the nonoverlapped startup. This is exact in that model by the capacity lower bound and scheduling in waves. A modest reduction in single-solve latency can lose a whole extra wave. At large $n$, if all blocks divide evenly, the leading criterion becomes $g\,t(g)$ for fixed total nodes. A constraint on the latency of one task can change it again.

For arbitrary durations with unit work per completed comparable task, let $u$ be the active fraction after startup and $r$ the accepted throughput per active node-second. Over allocation duration $D$ the useful work is $N(D-A)ur$ for $N$ nodes, with rates defined on that interval. Using just the illustrative Titan fractions at equal startup and allocation, a ratio of active-node rates below $0.72/0.90=0.8$ reverses the apparent gain. This is a crossover, not an estimate of either rate. A different startup changes it by the ratio of available durations. Avoid counting the same drain loss in both the wave expression and $u$.

For an actual campaign, include task prerequisites, estimated completion before the time limit, failed work, filesystem and network contention, reuse of a compatible in-memory hierarchy, and the contribution to the target observable. A prompt source, a sequential propagator that unlocks dependent work and an extra correlated noise vector can have different values. A single ordered Markov chain cannot use this independence without a change in the statistical design. For uncertain runtimes compare the best feasible grouping now with the expected result of choosing after a probe, using only the remaining jobs and charging compilation, data movement, startup and any jobs lost during the probe. A large runtime spread alone provides no such comparison.
