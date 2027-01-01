# Assignment along a Markov chain changes the value of mixing estimators

[Two marginal targets](design-joint-precision.md) · [Statistical assumptions](statistics-and-master-fields.md) · [Measurement corrections](corrected-measurements.md) · [Later loop campaigns](nucleon-loops.md)

The earlier 38% illustrative time reduction uses independent blocks and a historical charm comparison. Does a single correlated ensemble invalidate the calculation? The answer depends on **which fields receive which estimator**, even if the count of solves, the elapsed time and the two marginal statistics of the pure methods are fixed. The following analysis uses the lagged covariance framework of [Wolff](https://arxiv.org/pdf/hep-lat/0306017) and derives a scheduling consequence.

## What is being mixed?

Distinguish complete estimators A and B of the same scalar quantity from two pieces that must be summed. On a stationary chain of $N$ fields let

$$
Y_{i,k}=F(U_k)+e_{i,k},\quad
E(e_{i,k}\mid U_1,\ldots,U_N)=0,\quad
E e_{i,k}^2=S_i.
$$

Assume independent auxiliary noise between fields conditional on the chain, assignment independent of the fields and no feedback into their generation. Let $\gamma_\ell$ be the autocovariance of $F$, $v_i=\gamma_0+S_i$, and $H=2\sum_{\ell>0}\gamma_\ell$ with absolute summability. Both methods must have the same conditional target. Common ensemble expectations alone are insufficient. Use a separate analysis for each scalar or a fixed linearization of a smooth fit. No data-dependent stopping is assumed.

A fraction $p$ of fields receives A. Combine its group mean with coefficient $w$ and B's with $1-w$. Write $z_k=w/p$ on A and $(1-w)/(1-p)$ on B, for fixed group counts with $0<p<1$. The mean is $N^{-1}\sum z_kY_{i(k),k}$. For a given assignment,

$$
N\,\mathrm{Var}(\hat\mu)=
\frac{w^2v_A}{p}+\frac{(1-w)^2v_B}{1-p}
+2\sum_{\ell=1}^{N-1}\gamma_\ell
\frac1N\sum_{k=1}^{N-\ell} z_k z_{k+\ell}.
$$

This follows by expanding the double sum. It shows exactly where a scheduling assumption enters the inference. Relabeling completed jobs in wall-clock order has no effect. The relevant order is Markov time.

## Two long segments versus a random permutation

Define $L_p(a,b)=[p/a+(1-p)/b]^{-1}$ for positive arguments.

* **Two long contiguous segments.** At any fixed lag only a vanishing fraction of pairs straddle the cut. The limiting weight product is $w^2/p+(1-w)^2/(1-p)$. Absolute summability permits taking the limit in the series. Optimizing $w$ yields $L_p(v_A+H,v_B+H)$. A fixed number of long segments gives the same limit. This justifies the independent-block frontier asymptotically even on one stationary chain when the pure variances incorporate the full tail.
* **Uniform random permutation of fixed labels.** For distinct indices the expected weight product equals $(N^2-\sum_k z_k^2)/(N(N-1))$, which tends to one. The expected limiting variance coefficient optimized over fixed $w$ is $L_p(v_A,v_B)+H$. Conditional means of the estimate do not depend on assignment, so there is no extra variance of assignment means.
* **Alternation at equal counts.** With $\delta=2w-1$, the weight product tends to $1+(-1)^\ell\delta^2$. The alternating part samples the covariance at frequency $\pi$. The integrated autocorrelation time alone cannot price this assignment.

For two methods let $d=pb+(1-p)a$. Subtraction gives

$$
L_p(a,b)+H-L_p(a+H,b+H)
=-\frac{H p(1-p)(a-b)^2}{d(d+H)}.
$$

For a positive summed tail random interleaving has a lower variance coefficient than long segments whenever the zero-lag variances differ. Negative tails reverse it, subject to positive long-run variances. The effect vanishes for equal variances or pure plans. This is a comparison of two schedules and a restricted class of weights. It makes no optimality claim over arbitrary assignments or full covariance fits.

A useful limiting case holds the two pure long-run variances $A,B$ fixed. For $0\le H<\min(A,B)$ the random coefficient is

$$
L_p(A-H,B-H)+H.
$$

As $H$ approaches the smaller pure variance the coefficient approaches that smaller variance for every fixed interior fraction. The limits of an infinitesimal fraction and an arbitrarily dominant common tail need not commute. Therefore a pair of published pure error bars cannot determine the mixed frontier. The summed tail is a separate input, constrained further by the observable's covariance structure.

## Converting the result to time

If each assigned field costs $c_i$ including common charges, the mean resource cost is $\bar c=pc_A+(1-p)c_B$. The time share in the earlier frontier is $x=pc_A/\bar c$. For each marginal requirement $\epsilon_j$, use $\bar c$ times the applicable variance coefficient divided by $\epsilon_j^2$, then take the maximum over $j$. Channel-specific weights are allowed only when the analysis permits them. Include finite segment costs, lost batching and changes in setup reuse before using this as an elapsed-time model.

The [historical table](https://arxiv.org/pdf/1309.2256#page=12) supplies no channel-specific $\gamma_\ell$ for this counterfactual schedule. Its common measurement count also does not establish that the quoted errors contain every slow tail. The 38% illustration remains a conditional comparison for the stated two-plan class. It is neither a production forecast nor an upper bound against other estimators.

## How the premise can fail in real software

In the pinned GPT example [the two-point contraction driver](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/applications/stochastic_coordinate_sampling/general-2pt.py#L42-L85) pairs both lines at the same precision and applies signed weights to the completed contraction. [The averaging stage](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/applications/stochastic_coordinate_sampling/general-2pt-average.py#L16-L36) takes separate means of correction and sloppy records and **adds** them. Assigning the correction to one segment and the sloppy result to another and taking a convex combination would estimate the wrong quantity. The joint sampling rule must retain both components and their covariance. In addition, the position lists are derived from one channel key. A changed coverage pattern across channels requires a compatible reader and source measure.

[Alexandrou et al., Eq. 75 and Fig. 10](https://arxiv.org/pdf/2606.27072) give an empirical warning. The residual and improved multigrid contributions on B96 behave approximately as uncorrelated over much of the measured range, with exceptions at short times and for the conserved temporal vector current. The 11,200 versus 768 sources reflect this decomposition. The attained error reduction of about two is distinct from the residual-only prospect of about three. Their suggested all-to-all construction requires a spin-compatible coarse setup absent in that run. None of these facts establishes a Markov tail for the charm study.

The [charge](https://arxiv.org/pdf/2611.10816#page=2) and [helicity](https://arxiv.org/pdf/2612.46881#page=5) tables give another reason to avoid transplanting rates. D96 uses 49,152 light vectors without deflation, E112 uses 6,144 with 530 modes. The charm counts are 6,144 on **both**. The change concerns light-flavor memory feasibility and setup. It cannot rescale the charm comparison. [Different physical volumes behind identical site counts](nucleon-loops.md) also preclude equating D96 with B96.

## Consequence for the design decision

Retain Markov chain and replica identity, trajectory spacing, field assignment, stochastic couplings, observable-level corrections and planned analysis weights separately from execution order. Existing complete records can support a comparison by lagged covariance projected onto the actual fit. Distinct effects can then be distinguished. A change in zero-lag variance affects source allocation. A common slow tail affects the scheduling of unequal weights. A different conditional mean requires method-specific lagged cross-covariances. If assignment changes the chain itself, the fixed-chain calculation ceases to apply.

Do not infer a benefit from mixing simply because the pure rankings cross. Compare the best already available uniform plan with the attainable segment and interleaved plans over the remaining fields. If their ranking is invariant throughout the admissible tail range and switching costs, a more precise tail estimate has no value for that choice. With an unresolved reversal, look first for existing histories or independent replicas of the relevant channels. Marginal solver timing alone cannot resolve it.
