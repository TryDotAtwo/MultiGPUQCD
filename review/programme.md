# Research priorities for a general lattice library

[Findings and limits](synthesis.md) · [Evidence by implementation](software-map.md) · [Matched outcomes](measured-comparisons.md) · [Earlier exploratory notes](library.md)

The primary question is **how much work can be removed before allocating the remaining work to devices, while preserving the requested physical result?** Existing libraries already perform sophisticated local transformations. The opportunity suggested by the evidence is to connect decisions that currently have different owners. The following are research hypotheses. No performance of a new system is implied.

## Order of inquiry

The order reflects dependencies and evidence, without a numerical score. Algebraic equivalence determines the feasible set. Reuse determines the amount and shape of work. Distribution determines whether that work fits and how soon it finishes. Statistical redesign can dominate all three but needs authority to change the estimator and observable-level evidence. Changing the sampling transition has the greatest validation burden. These are competing explanations for high cost. The order changes with the information already available.

| Initial priority | Mechanism and strongest relevant comparison in the corpus | Principal risk and evidence that would change the priority |
|---|---|---|
| **1. Infer equivalent formulations across a complete physical operation** | Discover invariant subspaces, block eliminations, real forms, adjoints and shared contractions from the operator, field domain and boundary maps. Carry the reconstruction, measure and requested outputs through the transformation. [QIRAL](qiral.md) provides an algebraic precedent. The strongest production evidence for leverage comes from [G-parity](kaon-campaign.md) and [clover evolution](chroma-ecp.md), both with expert intervention. | An identity for a solve may require a missing determinant, force or observable correction. If the common rules recover only transformations already automatic in the applicable stack, or if reconstruction removes the end-to-end benefit, move priority to reuse. A newly feasible workload would count even without a speed ratio. |
| **2. Choose what to build once and what to recompute** | Jointly consider near-null spaces, deflation, block sources, shifted systems, LapH, perambulators, contractions and saved fields. The transferable quantity is the set of future consumers for which an object remains valid. Compare against [adaptive MG](wilson-multigrid.md), [hierarchical deflation](hdcg-phases.md), [production HVP](hvp-meson-fields.md) and [LapH](distillation-code.md), including existing refresh policies. | Gauge evolution changes subspaces, different masses can invalidate shifts, and resident bases can displace better batches. Promote this to first when the same field serves many compatible consumers. Demote when even optimistic remaining savings cannot repay setup, reload, lost concurrency and refresh. |
| **3. Decide between parallelism within an operation and across operations** | Derive communication from the chosen factorization and schedule independent sources, fields or groups against the dependency graph. Compare with [QUDA communication policies](quda-policy-state.md), [Grid](grid-face-contract.md), [Sierra task groups](campaign-groups.md) and [El Capitan LapH](scaling-units.md). | The largest job may require a minimum width for memory. Congestion can reverse an isolated task result. Promote when a cut, capacity constraint or dependent trajectory sets completion time. Defer when the existing grouping already attains the relevant capacity bound within uncertainty. |
| **4. Reduce uncertainty per completed measurement** | Use conditional variance and the covariance of the final observable to compare source placement, probing, low-mode subtraction, exact corrections and multilevel factorization. Strong comparators are [corrected measurements](corrected-measurements.md), [trace estimates](trace-estimation.md), [one-end covariance](one-end-covariance.md) and [multilevel QCD](multilevel-measurements.md). | A cheap biased estimator, noisy correction or shared source can defeat the nominal gain. Promote to first when paired data identify a removable dominant variance component. If gauge fluctuations dominate, more noise vectors cannot solve the problem. If a fit is unidentifiable, change the information available or retain the stated limitation. |
| **5. Change the sampling dynamics where decorrelation dominates** | Compare determinant factorizations, domain updates, replicas, transformed variables, learned proposals and alternative metrics against the strongest applicable [production HMC](hmc.md), [EOFA](summit-96i.md) or [replica](topology-and-replicas.md) baseline. | An improved acceptance or charge history may leave the target error unchanged. Require stationarity, support, reversible or otherwise justified transitions, correction costs and evidence on the relevant slow modes. Promote when existing chains establish slow-mode dominance and a candidate improves effective information after all auxiliary work. |

The rows interact. A changed solve can permit a different integrator. A stored basis can prevent concurrent groups. Improved individual measurements can make gauge noise dominant. Multiplying the best isolated gains across rows has no justification.

## A common test for the first three hypotheses

Consider two ways to obtain the same set of linear outputs $L D^{-1} B$. When $D$ is invertible,

$$
L D^{-1} B = [(D^\dagger)^{-1}L^\dagger]^\dagger B .
$$

This offers source-side or sink-side solves. Exact low-rank factorizations of $B$ and $L$ can further reduce the number of independent columns. The identity uses the actual inner product and adjoint, including boundaries. It needs no assumption about a particular fermion family. The savings can disappear if the user also needs the full solution fields, if reconstruction amplifies error, or if the opposite orientation loses a reusable preconditioner. For approximate solutions $\hat X$ the output defect is $LD^{-1}(B-D\hat X)$. A residual threshold alone does not bound every projected output equally.

This example separates three decisions. Existence of an adjoint route follows mathematically. Its reusable data depend on the future requests. Its completion time depends on the local batches, memory and communication. [Sequential and open-index contractions](open-color.md), [source frames](source-frames.md) and [sink reuse](sink-bank.md) show why a fixed source count is insufficient. The identity is familiar. The open issue is the reach of automatic selection over different physical requests, including cases where the appropriate choice is to keep the original formulation.

A second boundary case is a changing gauge field. A previous basis can remain useful as an initial guess without representing an exact invariant subspace of the new operator. Its reuse then requires a converged correction. A third is a Markov transition, where an algebraic equality of fixed-field observables alone says nothing about detailed balance. These cases prevent a successful fixed-field rule from being generalized without conditions.

## What a general result would have to establish

* **Validity.** Derive legal operations from the field and index spaces, symmetries, action, boundary maps, requested projections, precision and convergence requirements. Preserve stochastic couplings, corrections and distributional targets where relevant. An unverified shortcut cannot replace a valid general path.
* **Reach.** Follow the normal public request through candidate generation, pruning, ranking, cache lookup and actual execution. Include preparation, corrections and fallback. A machine name or familiar lattice label is insufficient to infer geometry, bandwidth or a preferred method. A hard exclusion needs an incompatibility or sound bound. A forecast can only defer work.
* **Resources.** Account for live fields, scratch, halos, communication staging, saved intermediates and concurrent contexts per device. Connect instruction choice, accumulation, register pressure, lane and block layouts to partitioning, links and shared network cuts. Record which devices carried useful work. Include conversion, restart and I/O when the choice changes them.
* **Outcome.** Use the strongest available baseline at the same physics, quality and scope. For fixed solves retain true residuals and requested output errors. For campaigns retain time and resources to the same statistical and systematic target. If latency, energy and resource cost disagree, retain the trade-off unless the objective orders it.

## What information is worth acquiring?

The review and a future adaptive implementation face related decisions. At review time an additional source matters when it can change feasibility, scope, attribution or ranking. The [common citation behind divergent kernel claims](tmd-vacuum.md) and the [difference between a score and a campaign](n10-score.md) change interpretation. More unpaired peak numbers cannot decide the comparisons above. In a running program the remaining requests, reusable state and constraints are observable to varying degrees. Neither setting warrants invented odds.

Let $s$ contain current information and reusable state, $a$ a feasible action and $\theta$ unknown conditions. Let $C$ be the full future cost in a specified objective. With a justified distribution the immediate Bayes risk is

$$
R(s)=\min_a E[C(a,\theta;s)\mid s].
$$

For an observation $q$ yielding $Y$ and updated state $s_Y$, compare this with

$$
E[c_q+R(s_Y)\mid s,q].
$$

Here $c_q$ includes only incremental work already incurred by the observation. The new state carries remaining useful work, reusable results, possible loss of caches, switching obligations and early completion. Include failures and uninformative outcomes. If a useful solve was completed during the trial, remove it from future demand. If an analysis or compilation was paid for, charge it once. Reevaluate after observing the outcome. Timing variance common to all alternatives can be large while the value of learning which one wins is zero. [Lattice search evidence](adaptation-evidence.md) · [cost-sensitive stopping](decision-value.md).

With weak evidence, a deterministic crossover can be more informative. For fixed compatible reuse $N$, additional setup $S$ and net per-use saving $d>0$, the alternative pays only for $Nd>S$. For changing fields replace $Nd$ by the sum of applicable savings through expiry and include refresh. If the largest defensible remaining gain falls short of incremental cost, stop. If the range straddles the boundary, report the dependence. An upper bound above cost is insufficient to recommend a trial. No thresholds or probability distribution transfer from one published machine by default.

## What remains unresolved

The corpus supplies strong component baselines and several measured reversals. It does not settle how often general inference can recover the choices of a specialist, how long their advantages persist on changing fields, or whether joint selection pays after its own cost. These are empirical questions. Sparse reporting of actual device participation, matched final errors and simultaneous traffic is a separate evidence gap. The research priority is conditional on those distinctions. There is no claim of novelty or demonstrated acceleration.
