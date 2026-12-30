# Which cross-fitted connected correlators are unbiased?

[Review](README.md) · [The implemented derivatives](glueball-controls.md) · [Generating functional](learned-moments.md) · [Local controls](local-controls.md) · [Markov errors](statistics-and-master-fields.md)

Training on other fields and subtracting a product of ensemble means solve distinct problems. In the [Greyyy-HJC example](https://github.com/Greyyy-HJC/glueball/tree/199855ae2f9b02a1f8a05208f072e4a843164644) an important detail is that just **one** factor in the vacuum subtraction is learned.

## What the central value computes

[The regression](https://github.com/Greyyy-HJC/glueball/blob/199855ae2f9b02a1f8a05208f072e4a843164644/flow/glueball_flow.py#L325-L339) centers the training data and solves a regularized least-squares problem for one-point variance. [The first path](https://github.com/Greyyy-HJC/glueball/blob/199855ae2f9b02a1f8a05208f072e4a843164644/flow/glueball_flow.py#L363-L426) assigns groups by configuration, fits on other groups, and forms the joint estimate from the corrected source times the raw sink plus the sink's directional derivative. [The second path](https://github.com/Greyyy-HJC/glueball/blob/199855ae2f9b02a1f8a05208f072e4a843164644/flow/glueball_flow.py#L541-L596) also determines the reference mean and scale outside the evaluation fold. [The optional regression comparison](https://github.com/Greyyy-HJC/glueball/blob/199855ae2f9b02a1f8a05208f072e4a843164644/flow/glueball_flow.py#L751-L761) concerns the baseline operator and correlator.

Fix a separation and average over origins within each configuration $i$. Let $L_i,R_i$ be the two one-point averages and $J_i$ the origin average of the joint estimate, retaining the directional term. For $n>1$ equally weighted configurations, [the grouped jackknife](https://github.com/Greyyy-HJC/glueball/blob/199855ae2f9b02a1f8a05208f072e4a843164644/flow/glueball_flow.py#L342-L360) computes pseudovalues of $\bar J-\bar L\bar R$ from the stored arrays. Expanding their mean gives exactly
$$
\widehat C=\bar J-
\frac{\sum_{i\ne j}L_iR_j}{n(n-1)}.
$$
The diagonal is excluded by **configuration**, even when the two origins within a field are different. This is why the product is corrected at the right grouping level. One should not count the time origins as new independent gauge fields.

Assume independent configurations (including any auxiliary randomness), a fixed fold assignment and valid derivative identities for each fixed trained model. Then with $\mathcal D_{-i}$ all data except configuration $i$,
$$
\mathbb E[L_i\mid\mathcal D_{-i}]=\mu_L,\qquad
\mathbb E[J_i\mid\mathcal D_{-i}]=\mu_J .
$$
For $i\ne j$, the **raw** $R_j$ is measurable with respect to $\mathcal D_{-i}$. Thus $\mathbb E[L_iR_j]=\mu_L\mu_R$ even if $j$ helped train the coefficient used on $i$. The displayed central value is unbiased under those hypotheses. Hyperparameters chosen by inspecting the evaluation outcomes can invalidate the conditional step.

## What changes with two learned factors?

For independent signs $X_1,X_2$ taking $\pm1$ equally often in law, train the coefficient for each field on the other sign. Set $L_i=R_i=X_i X_{3-i}$. Both are centered conditionally on their own training data. Yet $L_1 R_2=L_2 R_1=1$. Excluding the same field is insufficient when the two estimators can learn from one another's evaluation data.

One exact alternative for independent data is to train both factors outside a shared held-out group, then use only distinct pairs **within** that group, averaging group estimates with fixed weights. Each group needs at least two independent units. Leaving out each evaluated pair also works and can be much more expensive. [The separate fit and measurement sets after Eq. (23) of arXiv:2404.10707](https://arxiv.org/pdf/2404.10707#page=5) illustrate the simpler fixed-fit alternative. Their use of half the sample for each task does not imply that split is optimal elsewhere.

For a single stationary chain even the **raw** off-diagonal subtraction can have bias. Its excess over $\mu_L\mu_R$ is
$$
\frac{1}{n(n-1)}\sum_{h=1}^{n-1}(n-h)
\left[\Gamma_{LR}(h)+\Gamma_{RL}(h)\right],
$$
where $\Gamma_{LR}(h)=\operatorname{Cov}(L_i,R_{i+h})$. Subtracting this product transmits the excess with opposite sign. This formula concerns stationary fixed observables. A trained estimator can introduce additional dependence across indices. Blocking by file or GPU only helps when it respects the statistical dependence.

## Error bars need a separate justification

The code omits configurations from stored outputs without refitting all models. Such errors can describe a stable fit to leading order, but the central-value identity alone cannot prove that. For example, let $J_i$ be $X_i$ times the product of all other independent signs and let both subtracted factors vanish. Then every $J_i$ has conditional mean zero given the other signs, but all stored $J_i$ coincide. The fixed-output jackknife returns zero error although the mean has variance one. This counterexample concerns a general guarantee and makes no quantitative claim about the implemented ridge fit.

[The analysis by Fernández and Martín-Mayor](https://arxiv.org/pdf/0904.3415#page=4) distinguishes symmetry and asymptotic bias arguments for estimated covariance coefficients. Its conditions and the actual autocorrelations matter. A practical choice between an independent fixed model, cross-fitting and fitting within resamples depends on the available independent streams, fit stability and final uncertainty. The source does not establish these properties of the input ensemble.
