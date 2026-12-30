# How many noise sources are useful for the sea contribution?

[Review](README.md) · [QCD+QED cost](qed-cost.md) · [Estimator covariance](one-end-covariance.md) · [Sampling and autocorrelation](statistics-and-master-fields.md) · [Decision value](decision-value.md)

**A plateau of $n\,\mathrm{Var}$ and a plateau of $\mathrm{Var}$ imply different allocations of the next solve.** In the first case one can still have pure source noise. Even a perfectly known gauge variance is not by itself a stopping criterion. It matters how expensive it is to replace a configuration and what other measurements the sources support.

## Why the distinction matters here

[RC★, Fig. 6 and adjacent text](https://arxiv.org/pdf/2506.19770#page=31) plots the sea–sea contribution to the intermediate U-spin HVP window using 2000 configurations. The axis is labeled $N_\eta\,\mathrm{Var}_{\rm sea\text{-}sea}(\delta a_\mu^{U,w})$. The authors report saturation of the variance beyond roughly 100 sources, use 160 and conclude the remaining fluctuations are gauge dominated. [The journal version](https://doi.org/10.1007/JHEP10%282025%29158) and [Tavella's thesis, Fig. 7.12](https://inspirehep.net/files/9372b018f43acbe2be77cad960b67c32#page=194) carry the same plot. The latter identifies it as reproduced. These are not independent measurements.

Two claims must be separated. [The contribution breakdown](https://arxiv.org/pdf/2605.01085#page=8) identifies **which diagrams** dominate the total correction error. That is different from identifying **which randomness** dominates within those diagrams. Neither the label nor the reported change in slope of the scaled quantity establishes saturation of the unscaled variance. The authors could have used further diagnostics or meant the latter after dividing by $N_\eta$. The inference below is conditional on the labeled quantity, without a numerical fit to the plot.

## Other measurements put the source count in context

* [SESAM, 1996](https://arxiv.org/pdf/hep-lat/9608040#page=1) found ten $Z_2$ sources sufficient for their pion–nucleon sigma-term signal on about 150 independent two-flavor Wilson configurations at $16^3\times32$, $m_\pi/m_\rho\simeq0.76$. Their contrast with hundreds of sources used in quenched work does not hold the observable and sample fixed.
* [Giusti et al.](https://arxiv.org/pdf/1903.10447#page=18) and [Harris's review](https://arxiv.org/pdf/2605.00643#page=12) show the dependence on the bilinear, estimator and difference versus full trace. [Harris et al., Eq. 19 and Fig. 2](https://arxiv.org/pdf/2301.03995#page=5) then use independent trace factors and FFT convolution for the disconnected $W_1$ subdiagram. All distinct unbiased pairs can be accumulated with a linear number of FFTs. On C1, 50 domain-wall configurations, $24^3\times64$, $m_\pi=340$ MeV, they see approximately $1/n^2$ variance at small source counts, a reduction near four orders of magnitude with split-even estimation relative to the standard estimator and approximately constant unscaled variance by $n\sim100$. The connected $W_2$ has a different short/long distance split. [Fig. 3](https://arxiv.org/pdf/2301.03995#page=7) suggests a possible crossover at order a thousand inversions. One position source costs twelve inversions there.
* [Altherr et al., Figs. 1–4](https://arxiv.org/pdf/2502.03145#page=3) separate gauge, pseudofermion and photon noise with improved Wilson fermions and spatial charge conjugation. In a volume scan with 50 independent configurations per volume, $m_\pi\simeq415$ MeV, $a\simeq0.099$ fm, $L\simeq1.6$–3.2 fm, mass and tadpole errors level off by order ten sources and some terms involving clover insertions by order fifty. Others fail to level off in the range through 400 yet can be immaterial to the total. The dominant errors follow the predicted $\sqrt{V}$ volume behavior there. The [spacing scan and conclusions](https://arxiv.org/pdf/2502.03145#page=8) do **not** resolve the full predicted short-distance powers in $a$ over 0.05–0.10 fm. Correlations between the mass and electromagnetic terms can reduce the total error. Individual leading powers are insufficient to select a sampling plan for the sum.

## A diagnostic with explicit assumptions

Let $U$ be a configuration and $Z_i$ conditionally independent draws, each of which may include several **paired** random fields. All coefficients of the physical linear combination are held fixed. For nonlinear fits use an influence variable only where linearization is justified. Write $V(n)$ for the variance of one configuration's result. Independent averaging over a fixed number of configurations divides every term by that count.

For the average of unbiased samples $h(U,Z_i)$, total variance gives

$$
V(n)=G+B/n,\quad G=\operatorname{Var}_U E[h\mid U],\quad B=E_U\operatorname{Var}(h\mid U).
$$

The graph of $W(n)=nV(n)$ is a straight line of slope $G$. A flat $W$ corresponds to $G=0$. Dominant gauge noise makes $W$ grow approximately proportionally to $n$. An initial steep drop in $W$ needs additional structure or a different definition of the plotted quantity.

For the unbiased average over all unordered **distinct pairs** of a symmetric kernel, use the [Hoeffding decomposition](https://web.stanford.edu/class/stats300b/Slides/16-u-statistics.pdf#page=8) conditionally. Write $h_{ij}=\mu+f_i+f_j+r_{ij}$ with $\mu=E[h_{ij}\mid U]$, $f_i=E[h_{ij}\mid U,Z_i]-\mu$. The last term has zero mean conditional on either argument and $U$. Distinct pairs' residuals are orthogonal even when they share one draw. Each $f_i$ occurs $n-1$ times. Therefore

$$
V(n)=G+B/n+C/[n(n-1)],\quad
B=4E[f_i^2],\qquad C=2E[r_{ij}^2],
$$

with $G=\operatorname{Var}\mu$. In this model $W(n)=nG+B+C/(n-1)$. For $m>n\ge2$,

$$
\frac{W(m)-W(n)}{m-n}=G-\frac{C}{(m-1)(n-1)}.
$$

Even exact equality of two positive scaled ordinates permits any gauge fraction at $m$ from zero to $m/(m+n-1)$. Indeed equality fixes $C=G(m-1)(n-1)$ and $W(m)=(m+n-1)G+B$. Nonnegativity gives the bound and any split is attainable with independent centered unit-variance variables for $\mu$, a linear term and a product of two centered noises for $r_{ij}$. At 100 and 160 the upper endpoint is $160/259$. This is an illustration using equal ordinates, **not** a digitization of Fig. 6 or a bound under the full RC★ estimator. At equal ordinates the unscaled variance ratio is $100/160$ regardless of decomposition.

The study mixes exact contractions, paired samples and independent photon and trace estimators. A product of independent sample means can also give a $1/n^2$ term, while terms sharing photons can give a nonvanishing conditional variance at fixed photon count. Biased products, subset correlations, nonlinear renormalization or reuse across Markov time need their actual joint design. In particular, a flat **unscaled** curve at fixed photon count need not isolate pure gauge fluctuations.

If existing source records permit two independent, identically distributed conditional estimators $Y,Y'$ on the same configuration, then $E[(Y-Y')^2]/2$ isolates the mean conditional variance and $\operatorname{Cov}(Y,Y')$ gives the variance of their conditional mean. Split at the level of independent noise groups, keeping all pair exclusions and all covariances within an estimator. Shared fields stay in the conditioning set. Splitting 160 draws into two groups estimates the result at 80 per group. Extrapolation back to 160 requires the variance model. These identities identify useful records without presuming their availability.

## An economic stopping condition

For a stream of independent configurations, suppose the fixed incremental cost per configuration is $g$, including any generation and common setup still required, and a source costs $s$. With a divisible remaining budget, variance at fixed cost is proportional to $(g+ns)V(n)$. For the pair model, one more source per configuration improves the result exactly when

$$
sG < \frac{gB}{n(n+1)}
     +\frac{C[2g+s(n+1)]}{n(n^2-1)}.
$$

This follows by differencing the product. The right side decreases for nonnegative inputs, so the first failed strict comparison minimizes this objective over consecutive admissible counts (ties possible). With $C=0$ the same formula omits the last term and applies from $n=1$. A zero marginal gain at a fixed configuration count is a different question. Parallel batch boundaries, finite available ensembles, unequal per-configuration variance, autocorrelations and setup reuse can invalidate the monotonic rule. Then compare feasible integer plans with their actual total cost and variance of the **joint** estimator.

Under uncertainty and fixed budget compare posterior expected loss for whole plans, retaining dependence between throughput, source variance and setup. For example, with fixed $g,s$ and exactly this variance objective one can use posterior means of $G,B,C$ because the difference is linear in them. With uncertain costs one needs expectations of the products. A new measurement must be worth more than the work displaced on the remaining ensemble after accounting for all outcomes, including when it leaves the choice unchanged. [Bounds without a fitted prior](decision-value.md) can exclude a measurement. The publications above provide no transferable prior or universally optimal source count.
