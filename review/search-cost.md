# What published autotuning results pay for

[Review](README.md) · [QUDA sweep](quda-sweep.md) · [SAP and deflation](openqcd-and-tuning.md) · [tmLQCD](tm-tuning.md)

These are adjacent studies. A search can locate a faster kernel, reduce uncertainty about the best choice or save elapsed time over a workload. There is published evidence for each, with different baselines. None of the experiments on this page measures a lattice-QCD trajectory.

## A better search score and a cheaper computation

[Willemsen, van Nieuwpoort and van Werkhoven, §§III–IV](https://arxiv.org/pdf/2111.14991#page=6) study Bayesian optimization in Kernel Tuner. The search uses a normalized discrete space and acquisition functions evaluated at untried configurations. The study compares multiple acquisitions against genetic, local, simulated-annealing and other methods.

* Constrained and runnable sets differ. On GTX Titan X, the GEMM Cartesian product shrinks from 82,944 to 17,956 configurations after restrictions. Table II reports zero invalid configurations within that set. For the convolution, 3,624 of the **9,400 remaining** are invalid. A rule reducing the product size and an observed launch failure have different meanings.
* In the baseline protocol the Bayesian search spends 20 evaluations on initialization and 200 more on optimization. The paper compares the best value so far against the known minimum at checkpoints from evaluation 40 to 220. That minimum is information used by the evaluator. It is unavailable to an ordinary first search.
* The reported 49.7% improvement of the advanced portfolio over the genetic algorithm concerns an aggregate **deviation score**. The figures for Titan X, RTX 2070 Super and A100 differ. The A100 evaluation also includes two further kernels. The result does not mean 49.7% shorter application runs, equal time spent compiling the probed variants or universal superiority of expected improvement alone.

There is a separate question of what a current call actually selects. The [Kernel Tuner documentation](https://kerneltuner.github.io/kernel_tuner/stable/optimization.html) describes several strategies. At the inspected revision, **if the Bayesian strategy is selected**,

1. [The interface](https://github.com/KernelTuner/kernel_tuner/blob/22228ee4fb76e2cc12ef165e6a041a4ce842a99a/kernel_tuner/interface.py#L799-L827) constructs the restricted space, charges startup against a supplied time limit and caps the evaluation budget by the space size. [The Bayesian entry point](https://github.com/KernelTuner/kernel_tuner/blob/22228ee4fb76e2cc12ef165e6a041a4ce842a99a/kernel_tuner/strategies/bayes_opt.py#L112-L166) has a strategy-level default of 100 evaluations and can drop constant coordinates.
2. [The constructor](https://github.com/KernelTuner/kernel_tuner/blob/22228ee4fb76e2cc12ef165e6a041a4ce842a99a/kernel_tuner/strategies/bayes_opt.py#L196-L217) defaults to a Matérn-3/2 covariance, an initial 20 samples and the multi-ultrafast portfolio. This differs from simply replaying the paper's 220-evaluation comparison.
3. [Visited entries and valid observations](https://github.com/KernelTuner/kernel_tuner/blob/22228ee4fb76e2cc12ef165e6a041a4ce842a99a/kernel_tuner/strategies/bayes_opt.py#L428-L456) are tracked separately. A visited invalid entry can leave the candidate pool without entering the fitted response list. [The budget checks](https://github.com/KernelTuner/kernel_tuner/blob/22228ee4fb76e2cc12ef165e6a041a4ce842a99a/kernel_tuner/util.py#L345-L381) concern counts and time. [The common cost path](https://github.com/KernelTuner/kernel_tuner/blob/22228ee4fb76e2cc12ef165e6a041a4ce842a99a/kernel_tuner/strategies/common.py#L132-L184) checks the budget around calls. Those limits alone give no estimate of the remaining application work.

## Stencil applications with separate dynamic and replay measurements

[Nava Garcia and Reguly, OPS, Algorithms 1–2 and Tables II–IV](https://arxiv.org/pdf/2611.00968) distinguish the default shape, selection **during** application execution, and later reuse. The default is $(32,4,1)$. The candidate family uses power-of-two extents with total thread count between 32 and the smaller of 1,024 and a backend limit, plus the default. Some of this is search policy. A thread limit alone does not imply power-of-two extents.

One candidate is used per actual kernel invocation. The previous timing is consumed on a later call, the shortest observed time wins, and exhaustion ends the sweep. Replay matches the kernel, backend/device, dimensionality and local range. Missing records fall back to the default. The authors report replay ahead in 923 of 995 application/input/GPU combinations, with median ratios by GPU of 1.02–1.18. The aggregate uses five repeats of each of two modes, default and replay. The MI250 results use one graphics compute die. These are hardware and input comparisons, not a multi-rank scaling curve.

| Table III example | Default | Dynamic | Replay | What the row demonstrates |
|---|---:|---:|---:|---|
| SENGA2, MI300A, $1024\times256\times64$ | 184.33 | 499.81 | 159.28 | The chosen configuration saves time on reuse and the search run costs much more. |
| SENGA2, A100, $512\times512\times64$ | 273.30 | 272.32 | 262.71 | Dynamic and default have similar medians. The input shape also changed relative to the previous row. |
| CL3D, H100, $400\times300\times225$ | 7.60 | 12.52 | 7.15 | A small absolute saving per replay relative to the one-run search premium. |
| LAPL2D, H100, $9000\times3000$ | 0.46 | 0.27 | 0.21 | The dynamic run is already ahead on this input. |

The entries are the authors' rounded wall-time medians. A conditional reconstruction illustrates the scale. For the first row, a useful dynamic run costs 315.48 extra relative to one default, then a replay saves 25.05. **Thirteen further identical replays** would cover the excess at those medians. This counts the first execution once. The paper does not observe a sequence of thirteen reuses of a stationary job or give a probability of obtaining it. Production iteration counts can differ from Table II. The calculation is an interpretation of those rows, not a stopping rule.

Two older studies explain why those distinctions recur.

* [Morel and Coti, §§3–4, Figs. 3–5](https://arxiv.org/pdf/2309.06414) compile variants on the first calls under ClangJIT, using real input, and compile the selected variant once more for caching. On a dual EPYC 7763 host, 100 multiplications at size 128 do not recoup compilation despite a favourable later slope. At 512 and 2,048 the relative burden falls. This is a CPU experiment.
* [Fekry et al., KDD 2020, §1.2 and Figs. 8–9](https://tfjmp.org/publications/2020-kdd.pdf) compare cumulative execution time in Spark. For PageRank, an already strong starting configuration and slow exploratory runs kept two methods from breaking even within 100 executions. For Bayes-DS3 with a suitable prior workload, the similarity-aware method paid back in fewer than five against a transferred static choice. Different comparisons start with different information.

## Stopping has several distinct mathematical meanings

| Result | Decision being evaluated | Boundary |
|---|---|---|
| [Makarova et al.](https://arxiv.org/pdf/2104.08166) | Stop hyperparameter optimization when remaining target suboptimality is small relative to statistical estimation error between validation and the quantity of interest. | A discrepancy between validation and test performance differs from a repeated-kernel timing variance. |
| [Wang et al.](https://arxiv.org/pdf/2605.22561) | Bound instantaneous regret for GP-UCB and obtain a high-probability accuracy target at termination. | The stated Bayesian analysis assumes a particular GP, regularity and observation noise. An accuracy guarantee need not minimize total measurement time. |
| [Xie et al., Pandora's Box, Theorem 1](https://arxiv.org/pdf/2406.20062#page=5) | For a finite collection of independent integrable rewards with deterministic costs, an index and stopping policy is Bayes-optimal for the cost-per-sample formulation. | A family of related kernels with shared unknown performance parameters need not have independent rewards. |
| [Xie et al., ICML 2026](https://proceedings.mlr.press/v306/xie26c.html), [Eq. 9, Lemma 3.1 and Theorem 3.2](https://arxiv.org/pdf/2507.12453#page=5) | Stop when expected improvement at every untested point is no greater than its evaluation cost in common units. Paired with either of the specified acquisition rules, expected simple regret plus cumulative cost is bounded by that of stopping after the initial observation. | The broader result allows correlation. Its benchmark is immediate stopping, a weaker claim than optimality among all adaptive policies. The theorem uses direct function observations, a model expectation and finite expected initial gap under its hypotheses. |
| [Vu et al., freeze–thaw optimization](https://arxiv.org/pdf/2610.42085) | A sequence of incremental evaluations can be valuable when the very next increment is insufficient. The paper gives a condition under which all successor states also warrant stopping. | In 35 LCBench tasks, short look-ahead plans achieved on average less than half their predicted gains. The sign of the realized advantage changed with cost. This is evidence on training curves. |

The ICML paper discusses unknown costs and a scale converting time to objective units. It also reports a practical stabilization and smoothing window of 20 with a separate sensitivity analysis. The proof does not derive that window for devices or solver calls. A model expectation, a resource cap and a certificate about numerical accuracy are different claims. In particular, there is no automatic conversion from uncertainty about a **single** kernel's time to the value of a measurement for the **remaining** computation. The [lattice-specific examples](openqcd-and-tuning.md) identify the objectives and the measured scope needed to interpret such comparisons.
