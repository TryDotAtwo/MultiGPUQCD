# When two observables share one measurement

[Corrected measurements](corrected-measurements.md) · [One-end covariance](one-end-covariance.md) · [Gauge correlations](statistics-and-master-fields.md) · [Multilevel measurements](multilevel-measurements.md)

A plan can lose on one observable, win on another, and be needed on only a fraction of the fields in the most efficient joint campaign. This challenges a fixed ordering in which the estimator is chosen only after solving and scheduling decisions. The comparison below concerns separate marginal statistical error requirements. A common fit or a simultaneous confidence region needs more information.

## Recover the units before interpreting the timing

[Alexandrou et al., §VI C and Table II](https://arxiv.org/pdf/1309.2256) compare disconnected contributions on the twisted-mass B55.32 ensemble. They use a common count of 18,628 measurements for comparison, with loop cost per configuration on a node with two Tesla M2070 GPUs. For a given flavor all insertions are computed together. The one-end results use sink separation $16a$. The time-diluted study fixes an insertion at $8a$. Restrict the following comparison to the two one-end variants for charm.

| Plan | Loop seconds per field | Included preprocessing and postprocessing | Scalar error in MeV | Axial error |
|---|---:|---:|---:|---:|
| A, one-end | 144 | 65 | 95 | 0.076 |
| B, one-end with truncated solver method | 692 | 409 | 61 | 0.0215 |

These errors refer to the matched sample in the paper. They are **not** one-field variances. The [implementation report](https://arxiv.org/pdf/1401.6750) describes host sources, transfers, device contractions and momentum transforms in that generation of the workflow. Removing the two overhead columns from the costs would change the decision without demonstrating that the work could be omitted. The 18,628 measurements cannot be interpreted as 18,628 independent fields.

For dependent fields, [the allocation along the chain](design-chain-allocation.md) determines whether the independent-block calculation applies. In particular, a random division of fields and two contiguous segments need different variances even at fixed counts.

## A change in campaign scope reverses the scalar decision

Assume future independent blocks reproduce the reference statistics and relative errors, all error targets are statistically attainable and the rest of the work adds the same incremental $h$ node-seconds per measured field. Use resource time with additive charges. Denote the two loop costs by $c_i$ and the errors by $s_i,a_i$. For a single scalar measurement the fixed-error ordering reverses when

$$
(h+144)95^2=(h+692)61^2,\qquad
h=\frac{692\cdot61^2-144\cdot95^2}{95^2-61^2}\simeq240\ \mathrm{s}.
$$

At zero incremental charge A wins. Above the crossover B wins for both marginal errors. The threshold uses the rounded error columns and is approximate. This is a derived sensitivity to scope, **not a reported generation cost**. Already generated fields incur no new generation charge. If producing a new independent block requires many transitions, its charge must be converted to the same units and cadence. A concurrently running chain can have a different critical path.

## Joint choice when the same method is used on every field

Let $r=\epsilon_S/\epsilon_A$ in MeV denote the allowed scalar error divided by the allowed axial error. Under the assumptions above, time to meet both targets is proportional to

$$
(h+c_i)\max\{s_i^2/r^2,a_i^2\}.
$$

The common factor contains the reference field count and $\epsilon_A^{-2}$. Adding two separate optimum costs would charge the common loop twice. At $h=0$ the active constraint changes at $95/0.076=1250$ MeV for A and $61/0.0215\simeq2837$ MeV for B. Between these values A is axial-limited and B is scalar-limited. Their single-plan crossover is

$$
r_*=\frac{61}{0.076}\sqrt{\frac{692}{144}}\simeq1760\ \mathrm{MeV}.
$$

Below this crossover A wins, above it B wins. At general $h$ replace the cost ratio by $(h+692)/(h+144)$ while the two marginal rankings disagree. A production specification of two tolerances is what sets $r$. There is no universal weight for the two physical quantities.

## A competing plan beats both isolated choices in the interior

Now allow independent blocks on different configurations, assigned in advance. Suppose both methods are unbiased for the same pair and the component means may be combined separately by inverse variance with fixed known variances. For plan $i$, define the marginal information rates, up to the same common factor,

$$
p_i=\frac{1}{(h+c_i)s_i^2},\qquad
q_i=\frac{1}{(h+c_i)a_i^2}.
$$

For a fraction $x$ of resource time on A, the information rates become $p(x)=xp_A+(1-x)p_B$ and similarly $q(x)$. The joint objective maximizes $\min\{r^2p(x),q(x)\}$. This uses independent blocks across methods. Correlation between the two outputs within a block does not enter either marginal variance for this particular combination rule.

Whenever A wins on the scalar and B on the axial, the two lines have opposite slopes. For $s_A/a_A<r<s_B/a_B$ their intersection is strictly interior,

$$
x_*=\frac{q_B-r^2p_B}{r^2(p_A-p_B)+q_B-q_A}.
$$

The smaller information rate then strictly exceeds the smaller rate at either endpoint. Thus the range where a mixed campaign can help is broader than a neighborhood of the single-plan crossover. At that crossover with $h=0$, scale the two winning constraints so the limiting rate of each pure plan is one. A then has rates about $(1.98,1)$ and B about $(1,2.60)$. The intersection uses about 62% of time on A, reaches about 1.61 times the pure-plan limiting rate and would take about 62% of its time. These are conditional calculations from rounded historical data. **No mixed campaign was measured here.**

This construction is a feasible comparator under the specified estimator class. A joint generalized least-squares fit can use cross-channel information. It could change the answer. On the same configurations the two estimates share gauge noise and cannot be combined as independent. Additional activation costs, batch quantization, differing biases and the absence of an independent variance estimate can erase the derived advantage. Near a boundary, reporting a range of allocations is preferable to treating the rounded table as precise design information.

## How many sources should one field carry?

For a scalar target with conditional mean fixed by the field and fresh independent source noise, write $G$ for the long-run variance of the field mean in measurement cadence, $S$ for mean conditional source variance, $F$ for fixed incremental cost per field and $d$ for cost per source. For many fields at unchanged cadence the asymptotic cost coefficient is

$$
(F+dm)(G+S/m)=FG+dS+dGm+FS/m.
$$

For positive $d,G$, the step from $m$ to $m+1$ helps exactly when $dGm(m+1)<FS$. This finite difference requires no arbitrary cutoff. When field count is fixed the objective changes. With $N$ such fields and asymptotic gauge contribution $G/N$, source replication alone cannot reach a squared target below that floor. For a finite correlated history use the exact finite-sample covariance in place of $G/N$.

Several superficially similar counts follow different laws.

* [Distinct-pair loops](one-end-covariance.md) yield $G+B/m+C/[m(m-1)]$ under their assumptions, with $m\ge2$. The pair term changes the stopping inequality. Sharing noise between masses can make a refinement worse.
* [Conditional gauge updates](multilevel-measurements.md) can yield $G+B/m+C/m^2$ when two conditionally independent regions are sampled. Shared boundaries and determinant corrections change what remains in $G$.
* [Corrected estimators](corrected-measurements.md) need the variance of a paired difference and any covariance with the cheap mean. [Translation averaging](statistics-and-master-fields.md) requires spatial correlations. Replacing all three by independent right-hand-side counts would change the conclusion.

## Decision for a library

Preserve the union of requested insertions, target errors, fit or ratio definition, field and noise identities, correction pairings and activation costs before choosing solver settings or assigning devices. Keep ordinary production with one validated estimator as a fallback. Admit a mixture only when it preserves the inference procedure. A common jackknife or a required uniform estimator can constrain that freedom.

The strongest immediate comparator is the better complete single plan at the actual joint targets, including existing variance reduction and setup reuse. The decisive missing evidence is whether the two marginal information rates still cross after charging the actual workflow and preserving correlations. Existing independent blocks with compatible residuals, source populations and common physical cuts would answer this more directly than another isolated solver timing. If both rates favor one plan within defensible ranges, the mixture above cannot help. If they cross, subtract switching and estimation costs from the maximum remaining reduction in time before considering any further measurement. A large spread in individual loop times alone gives no reason to sample.
