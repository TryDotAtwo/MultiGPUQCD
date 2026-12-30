# What is another tuning measurement worth?

[Review](README.md) · [tmLQCD](tm-tuning.md) · [openQCD](openqcd-and-tuning.md) · [QUDA](quda-cache.md) · [Allocation groups](campaign-groups.md) · [Direct assembly](direct-gram.md)

**Runtime variance alone gives no lower bound on the value of another measurement.** A ceiling on that value can sometimes be proved without choosing any probabilities. The deciding variable is the change in the best feasible action over the work that remains.

## What the record establishes

| Evidence | Information available for a decision | A limitation of transferring it |
|---|---|---|
| [Clark et al., Eq. 3 and Tables I–V](https://arxiv.org/pdf/1108.1828#page=2) | Measured force costs and Poisson brackets feed an acceptance and trajectory model. On the smaller volume the three-level force-gradient to ordinary cost ratio is 1.18, on the larger 1.12. | These are measured CPU cases. Cost per accepted MD time excludes any change in autocorrelation of a target observable. |
| [Kostrzewa et al., Algorithm 1](https://inspirehep.net/files/d52571807fea616eba04f1a783a54b6d#page=4) | Sequential choices use time and convergence, with evidence that changing the distribution of work across levels can restore feasibility. | The [implementation](tm-tuning.md) does not price the remaining campaign at each decision. |
| [Native openQCD port, Appendix A](https://arxiv.org/pdf/2612.26406#page=25) and [public tuner path](openqcd-and-tuning.md) | Gaussian-process proposals, previous observations and a memory screen provide direct QCD precedent. | Expected improvement on a transformed objective, possibly with penalties, need not equal the gain in remaining time. A successful runtime record is not an accuracy certificate. |
| [Ryzhov, Powell and Frazier, Eqs. 10–14](https://optimallearning.princeton.edu/Papers/Ryzhov%20Powell%20Frazier%20-%20KG%20for%20oneline%20learning_OR_March2012.pdf#page=6) | Online knowledge gradient values the current reward and the future uses of information. | The one-step rule assumes no further learning after that sample. A stationary repeated reward may poorly describe changing gauge fields. |
| [Xie et al., ICML 2026](https://proceedings.mlr.press/v306/xie26c.html) | Stopping for cost-adjusted simple regret explicitly includes accumulated evaluation cost. | Those benchmarks do not determine a QCD prior, the number of reuses or numerical admissibility. |

## Two places where the choice matters

**Research.** Choose among a reference implementation, a new method and other viable directions using the total work they could change. First resolve low-cost ambiguities that could invalidate an entire comparison. For example, [the N10 timing patch](n10-score.md) determines whether slower saves can improve the score. A further device-speed estimate cannot resolve that sign. [The Shamir witness](coarse-square.md) determines which source offsets a general assembly must preserve. A faster benchmark on a constant input cannot settle that support. A decision to keep a candidate open is weaker than a recommendation to deploy it.

**Execution.** The choice set depends on the actual action, observable, lattice, boundary signs, remaining sources, permitted precision and, in evolution, the accepted state and update policy. Generate only mathematically valid implementations, while retaining all permitted alternatives that could be competitive. Derive constraints from the operator and current resources. Examples include spin rank, checkerboard compatibility, communication support, simultaneous workspace and per-rank free memory. Consider jointly the basis and transfer, solver and correction, storage and layout, kernel instruction path, register and block usage, partition, rank mapping and task grouping. A faster invalid solve cannot enter the production comparison. A recoverable failure can be part of a policy with an explicit fallback and charged cost.

Device generation alone does not specify a legal or effective plan. Preserve the relevant topology, software revision, precision, setup lineage, gauge change and operator conventions with reusable observations. A basis can be a useful starting point even where reusing a completed coarse matrix would be invalid. Revalidate only the changed condition. If an alternative is omitted, a ranking establishes a result only for what remained.

## Compare with acting now

Use one objective at a time, for example expected time to a specified error subject to memory, resource and numerical constraints. Do not turn unlike units into a sum by an uncalibrated weight. For state $s$, unknown conditions $\theta$ and currently feasible policies $a$, let $L_a(s,\theta)$ be future loss including their downstream consequences. Let $\mathcal D$ denote current evidence. The cost without a new directed measurement is

$$
V_0(s)=\min_a E[L_a(s,\theta)\mid\mathcal D].
$$

Policies here may already use ordinary progress information. A proposed additional experiment $e$ has outcomes $Y$ including slow, inconclusive and failed runs. It moves the calculation to $s_Y$ and incurs $C_e$. Its cost if learning stops after it is

$$
V_e=E\left[C_e+\min_a E[L_a(s_Y,\theta)\mid\mathcal D,Y]\ \middle|\ \mathcal D\right].
$$

Include selection, compilation, loading, transfers, collective waits, setup, validation, failures, recovery and resource occupation once on the appropriate path. A production solve used as a probe can retire a required source. Its state then has one fewer remaining source. Deducting its ordinary cost again would double-credit the same work. Similarly a cached build can change the available actions. A run that is already necessary for a valid solution is different from buying a separate timing.

With a supported prior and likelihood, update by conditioning on the full observation, including censoring and nonconvergence. Select an experiment only for positive net gain over acting now and when the outcome can change a subsequent decision. For a planned adaptive sequence replace the inner terminal value by the value of the best affordable continuation. A nonpositive gain for each single measurement can coexist with a useful sequence of complementary measurements. For pure information a perfect-information ceiling below the unavoidable cost of starting excludes **all** such continuations.

## A bound without a fitted prior

Consider a pure observation that leaves the subsequent workload and available terminal policies unchanged. Compare a baseline and an alternative by their **total** loss difference $X=L_0-L_1$. For instance,

$$
X=S_0-S_1+\sum_{j\ge1}I_j\,(t_{0j}-t_{1j}),
$$

where $S$ includes setup and switching, and $I_j$ records whether use $j$ materializes before invalidation. Use full policy losses if they complete different numbers of valid tasks. Correlation of setup survival with the gains matters. Multiplying separately estimated means can be wrong.

Put $m=E[X]$, $M=E[X\mid Y]$, $z_+=\max(z,0)$, conditioning throughout on present data. Before charging the experiment the one-step value of its information is

$$
G=E[M_+]-m_+=\tfrac12(E|M|-|m|).
$$

This follows by subtracting the better fixed decision from the better posterior decision. If the posterior mean cannot cross the decision boundary, $G=0$. Common timing fluctuations that cancel in $X$ cannot help, however large each marginal variance. Cauchy–Schwarz gives

$$
G\le\tfrac12\left(\sqrt{m^2+\operatorname{Var}(M)}-|m|\right)
\le\tfrac12\left(\sqrt{m^2+\operatorname{Var}(X)}-|m|\right).
$$

The first variance is the part resolved by the observation. Neither is the variance of one plan's time. A solver timing can also be informative about another plan through shared hardware or data, which has to enter the joint update.

Suppose only $-a\le X\le b$ is established with $a,b>0$. The chord bound $X_+\le b(X+a)/(a+b)$ and conditional Jensen give

$$
G\le E[X_+]-m_+\le \frac{b(m+a)}{a+b}-m_+\le\frac{ab}{a+b}.
$$

The last maximum occurs at $m=0$. It is sharp over all distributions on that interval, attained for a two-endpoint law of mean zero and perfect information. This extremal example is a proof of a ceiling, **not** a prior recommendation. A one-sided interval has zero information value for this comparison. If a pure observation must cost at least $ab/(a+b)$, it cannot pay even under the most favorable uncertainty and observation model within the bounds. Below the ceiling there is still no guarantee that a real observation is worth anything.

For $N$ fixed remaining uses and net savings per use in $[-u,v]$ with extra setup $S\ge0$, use $a=Nu+S$ and $b=Nv-S$. If $Nv\le S$, even the best case cannot pay for deployment. With uncertain reuse include the no-reuse outcome and use scenarios or defensible joint bounds. The 26–29 second contrast [reported for one tuning history](tm-tuning.md) is not a bound on $v$ on another field.

## Several candidates

A valid upper bound for two plans need not cover a third. For a finite admissible scenario set $\Theta$ and terminal plans $A$, form the nonnegative loss gaps $R_{a\theta}=L_a(\theta)-\min_j L_j(\theta)$. The largest possible value of perfect information over all scenario distributions is

$$
\max_{\pi\in\Delta_\Theta}\min_{a\in A}\sum_\theta \pi_\theta R_{a\theta}
=\min_{p\in\Delta_A}\max_{\theta\in\Theta}\sum_a p_a R_{a\theta}.
$$

The left expression subtracts the expected clairvoyant cost. Allowing a mixture in the inner minimization leaves the value unchanged by linearity. Interchange the finite mixed strategies by minimax, or equivalently by linear-program duality. See also [Bayes and minimax risk for finite parameter sets, §§2–3](https://sites.stat.washington.edu/jaw/COURSES/580s/581/LECTNOTES/ch5.pdf). The mixture on the right is a mathematical certificate. It does not require randomizing a trajectory, a numerical tie or a production choice.

For independent **interval constraints** $l_i\le L_i\le u_i$ with all combinations admitted, the right-hand inner maximum equals

$$
\max_j\left[\sum_{i\ne j}p_i u_i-(1-p_j)l_j\right].
$$

Indeed compare with each possible oracle choice $j$ and put every term at its adverse endpoint. A box enclosing correlated costs still yields an upper bound, potentially loose. A finite list of convenient benchmarks inside a larger unknown domain is not such an enclosure. A bound can disqualify an expensive experiment. A positive decision still needs favorable expected value after charging it.

In particular, the [44-fold payload ratio](direct-gram.md) alone supplies neither a prior for time nor an upper bound on the benefit of a new implementation. The crucial uncertainties are the share on the critical path, matrix accumulation cost, memory feasibility and how often this assembly survives in the actual remaining workflow.
