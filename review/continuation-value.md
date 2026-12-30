# When can a slower plan be removed?

[Library design](library.md) · [Which plans are generated?](plan-generation.md) · [Information and stopping](decision-value.md)

**A rule for MultiGPUQCD.** Consider two ways to do the next piece of work. To replace one by the other, account for the *state left behind* and the *information available to the next decision*. A slower prefix can leave a useful hierarchy, produce a required correction, or distinguish two machine regimes. A faster prefix can make a later step impossible. Below are sufficient tests and a sharp finite information bound.

## Compare at a common decision point

Fix the job, all observations already made, the feasible action set, and the time or other loss still to be paid. Compare policies from that point forward. The following are different claims.

1. **Scientific replacement.** After any necessary conversion, the replacement supplies the required result, field versions, distribution, correlations and numerical guarantees. Where required it also preserves ordered updates, random-stream identities and replay. An unknown finite-volume correction cannot be handled by assigning a time penalty.
2. **Resource replacement.** It can place or reconstruct the same remaining inputs, release the right scratch buffers, meet deadlines and resource limits, and support each continuation being compared. Include the bridging path in the cost. If communication is outstanding, a timestamp and a field shape are generally insufficient to describe the state.
3. **Decision replacement.** Compare immediate costs and the best subsequent decisions with their own information. Do not allow either policy to see an unmeasured timing, future failure or realized count of compatible tasks before it becomes available.

For deterministic plans with the same completed work and state, a no-more-expensive prefix can replace the other when future outcomes and information are unaffected. If a conversion is needed, even equality of the stored mathematical fields leaves open the availability and price of the conversion. For concurrent plans compare elapsed critical paths and feasible overlap, not a sum of isolated calls. If continuation availability differs, a simulator must actually supply the missing actions without invalidating the contract.

## How much could a lost observation matter?

Use finite spaces to state the argument precisely. Condition throughout on current evidence. After restoring a common usable state, prefixes $A,B$ have expected costs $c_A,c_B$ and produce observations with laws $P_\theta,Q_\theta$ conditional on an unknown scenario $\theta$. Let $p_\theta$ be supported current probabilities when available. Include restoration, failed attempts and fallback in the costs and observations. The subsequent choices must be able to use the same set of admissible policies. Assume their future conditional losses depend on the scenario and the policy. Any further observations in a policy are handled inside its loss. This requires that the scenario and restored state suffice to describe that future conditional problem.

For allowed continuations $d$ let a **justified** bound on the range of their conditional expected losses in scenario $\theta$ be $H_\theta$. Subtracting a scenario-dependent common loss puts them in $[0,H_\theta]$. For every stochastic map $K$ from $A$'s observation to $B$'s observation alphabet, independent of the hidden scenario, the optimal total costs obey

$$
V_A-V_B\ \le\ c_A-c_B+
\sum_\theta p_\theta H_\theta\,\operatorname{TV}(P_\theta K,Q_\theta).
$$

Here $\operatorname{TV}(p,q)=\tfrac12\sum_y|p_y-q_y|$. To prove this, use $A$, simulate an observation with $K$ and follow $B$'s decision on that observation. The difference for any given bounded continuation loss is at most its range times the total variation. Optimizing after $A$ can only improve upon this simulation. This is a comparison of achievable risks. The actual program need never synthesize a timing. If randomization of the policy is disallowed, the inequality for expected costs still follows by taking the better admissible deterministic choice at each observation, provided the common feasible decisions are unchanged.

**Sharpness as a uniform comparison.** Minimize the last term over $K$. Call the result $\delta$. This is the finite weighted deficiency calculation. For arbitrary bounded later decision problems as above, $\delta$ is the largest possible excess Bayes risk of observing $A$ instead of $B$, before charging the prefix. To see the reverse inequality, take the possible later actions to be labels $y$ of $B$ and use losses $0\le f(\theta,y)\le H_\theta$. The TV formula gives

$$
\delta=\min_K\max_f\sum_{\theta,y}p_\theta[(P_\theta K)(y)-Q_\theta(y)] f(\theta,y).
$$

Both sets are compact convex polytopes and the expression is bilinear, so finite minimax interchanges the extrema. For the maximizing loss the inner minimum is the optimal risk under $A$ minus the risk of reporting the observed label under $B$. Optimizing the latter can only increase the difference. The upper bound already proved gives equality. The extremal loss supplies a bound, not a prescription for what a simulation should optimize.

This is the risk-comparison perspective of [Blackwell](https://digicoll.lib.berkeley.edu/record/112749/files/math_s2_article-08.pdf#page=5), [Le Cam](https://doi.org/10.1214/aoms/1177700372) and [van Rooyen, Theorem 2.31](https://openresearch-repository.anu.edu.au/server/api/core/bitstreams/c372f969-2e29-41fb-9731-75359a2ede87/content#page=40). The proof above fixes the TV convention and makes the range and remaining-work dependence explicit. If all $H_\theta$ are the same the weight scales ordinary prior-weighted deficiency. For a known specific continuation compare actual risks where possible. The uniform bound can be much larger.

## How to use it without estimating an entire probability law

* **Exact recovery.** If $P_\theta K=Q_\theta$ for every compatible scenario, $A$ loses no decision value. Example: the ordinary solve already exposes the true residual, rank maximum and required time, whereas a proposed repeat would only recompute the same deterministic statistic from that record. An independent noisy repeat is a different experiment. If $A$ also costs no more and restores the common state, $B$ can be removed for this decision.
* **Bounds only.** If one implementable information map has TV at most $d_\theta$ and the scenario-wise cost saving of $A$ is at least $H_\theta d_\theta$, the replacement is valid for any distribution on those scenarios. With no usable information about the observations the trivial TV bound is one. A lack of a bound on the remaining loss is a lack of a certificate. No fitted probability is implied.
* **Early end.** Where no compatible jobs remain, $H_\theta=0$ for their plan choice. For identical remaining propagators on the [published MG comparison](milc-hvp-scope.md), the two printed affine costs imply a difference $39{,}000-300n$ in the table's units if setup is still to come. If setup is sunk the $39{,}000$ does not belong to the same decision. If the old hierarchy would have to be rebuilt, price the actual transition. These are distinct decision points. The numbers are not bounds on a different ensemble.
* **Hard feasibility.** A low probability of cache poisoning, exceeding live memory, dropping a correction or violating a convergence requirement cannot be paid for in units of expected seconds. If failure is recoverable it must lead to an admissible state and its cost belongs in the policy. If the observation itself reveals remaining memory or a deadline, preserve feasibility for each realization before applying this bound. A small TV error for a timing cannot excuse a different physical law.
* **No double credit.** A required solve used as a probe both advances the job and supplies information. Charge it once and remove that task from the successor state. If a prior comparison already accounts for the value of choosing a new basis on later sources, no separate kernel experiment may claim that same gain on those sources. Re-evaluate against the new best policy after each result.

The [Tuneful amortization analysis](https://tfjmp.org/publications/2020-kdd.pdf#page=8) supplies an adjacent example of pricing extra trials over a workload lifetime. For QCD, the end of that lifetime can be a change of ensemble, basis, residency or topology. The [tmLQCD control flow](tm-tuning.md) shows why one timing need not cover the relevant continuation. A rank predicted from such a timing can change the order of consideration. Permanent exclusion needs the actual constraints or a valid bound over the claimed domain.
