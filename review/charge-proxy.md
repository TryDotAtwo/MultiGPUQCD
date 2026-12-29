# Can a flow measurement decide which fields need the overlap index?

[Review index](README.md) · [TWQCD streams](twqcd.md) · [Corrected measurements](corrected-measurements.md) · [Fifth-dimensional action](fifth-dimension.md)

**Result from the published counts.** On a specific hot sample, screening out fields of zero rounded clover charge at flow time $t/a^2=25$ would omit 56 of 78 nonzero unflowed overlap indices. Even the best fit of the squared index using an arbitrary function of that rounded charge's **magnitude** explains less than 11.4% of its empirical variance. This is a finite-sample calculation from the paper, without a new simulation. It concerns predicting the overlap observable on individual fields. The utility of flow for measuring a different, continuum-extrapolated observable is a separate question.

## Two kinds of agreement

[Chen, Chiu and Hsieh, 2019, Eqs. (4), (6) and Figs. 1–5](https://arxiv.org/pdf/1908.01676#page=7) compare 535 configurations at zero temperature, two flavours, $a\simeq0.06$ fm and $m_\pi\simeq260$ MeV. They identify ensemble A of [the original simulation, Table I](https://arxiv.org/pdf/1404.3648#page=6), which gives $24^3\times48$ and $N_s=16$. This resolves the $24^4\times48$ typography in the 2019 article. They projected 400 kernel modes, used 64 rational poles, and compared the index at zero flow with the asymptotically stable rounded clover charge. They quote $a^4\chi_t=7.03(91)\times10^{-7}$ and $6.03(61)\times10^{-7}$, respectively. Yet 167 fields differed. Recomputing the index **on the flowed fields** at 77 gave agreement on all 535. In this sample a plateau of the susceptibility preceded the time at which all individual sector labels had settled.

A [subsequent finite-temperature study, Phys. Rev. D 106, 074501, §§V–VI](https://doi.org/10.1103/PhysRevD.106.074501) cites that study and makes the difference operational. [Table V and Fig. 5](https://arxiv.org/pdf/2204.01556#page=21) use 374 fields from 1870 thermalized trajectories of one DGX-V100 stream, $64^3\times6$, $a\simeq0.0636$ fm, $T\simeq516$ MeV. This is a subset of the larger campaign. Let $I$ be the zero-flow overlap index, $C$ and $C'$ the rounded clover charges at 25 and 256. The following transcription adds counts of nonzero fields and uncentered sums of squares.

| Definition | $-2$ | $-1$ | $0$ | $+1$ | $+2$ | Nonzero | Sum of squares |
|---|---:|---:|---:|---:|---:|---:|---:|
| $I$ | 3 | 48 | 296 | 27 | 0 | 78 | 87 |
| $C$ | 0 | 40 | 295 | 37 | 2 | 79 | 85 |
| $C'$ | 0 | 7 | 356 | 11 | 0 | 18 | 18 |

Eqs. (28) and (30) quote $a\chi_t^{1/4}=0.0195(8)$ and $0.0195(5)$ for $I$ and $C$. The equality of the printed central values should not be imposed on the raw sums. Eq. (29) gives $0.0143(8)$ from a flow **plateau**, a separate statistic from the single endpoint $C'$. Precision of a marginal estimate is insufficient for choosing a proxy for expensive per-field work.

## How much could a selector or control variate recover?

[The text after Eq. (30)](https://arxiv.org/pdf/2204.01556#page=24) gives 22 fields nonzero under both definitions, 19 equal in magnitude and 11 equal with sign among the 79 nonzero clover fields. Thus the full binary cross-tabulation follows.

| | $I=0$ | $I\ne0$ |
|---|---:|---:|
| $C=0$ | 239 | 56 |
| $C\ne0$ | 57 | 22 |

The screened set would contain only $22/78$ of the nonzero target indices. To assess the squared observable, put $X=C^2$, $Y=I^2$. Three of the 22 pairs differ in magnitude. Write $a$ for the number with $(X,Y)=(1,4)$ and $z$ for the number with $(4,4)$. Then $3-a$ pairs are $(4,1)$ and $19-z$ are $(1,1)$. The column and row totals give $a+z\leq3$ and $3-a+z\leq2$. Nonnegativity leaves at most the following possibilities. The last three columns give $T_x=\sum_{i:X_i=x}Y_i$.

| $a$ | $z$ | $T_0$ | $T_1$ | $T_4$ |
|---:|---:|---:|---:|---:|
| 1 | 0 | 62 | 23 | 2 |
| 2 | 0 | 59 | 27 | 1 |
| 3 | 0 | 56 | 31 | 0 |
| 2 | 1 | 56 | 26 | 5 |

Consequently **56 to 62 out of 87** units of unweighted $I^2$ would be missed by evaluating $I$ only at $C\ne0$ and imputing zero elsewhere. Reweighting could change this fraction in either direction. The marginals do not determine the weights.

For an oracle linear control with known proxy mean, the empirical fraction removable by adjusting a scalar coefficient is the squared sample correlation. Here $\sum XY=31+15z$, $\sum X^2=109$, $\sum Y^2=123$, hence

$$R^2_{\rm lin}=\frac{(31+15z-85\cdot87/374)^2}
{(109-85^2/374)(123-87^2/374)} < 0.075.$$

Allow any function of $|C|$, equivalently of $X$. The best least-squares predictor is the empirical conditional mean in each group, of sizes $295,77,2$. This follows by completing the square within each group. Its explained fraction is bounded by

$$R^2_{\rm group}=\frac{T_0^2/295+T_1^2/77+T_4^2/2-87^2/374}{123-87^2/374}<0.114$$

by substitution of the four rows. Even the largest value uses a group of only two fields. This is an upper bound on retrospective explanatory power **for this input and loss**. It gives no out-of-sample guarantee, no bound for signed charge, unrounded densities, multiple flow times or spectral information, and no estimate of the variance of a correlated Markov-chain mean. A control for the mean needs an independently known or estimated proxy expectation. Fitting and evaluating on the same observations can introduce its own bias.

## Reweighting changes the measure. Which charge is measured?

The distinction matters for a strong negative result in the [published text, Eqs. (31)–(33) and §VI](https://scoap3-prod-backend.s3.cern.ch/media/files/73213/10.1103/PhysRevD.106.074501.pdf) and [preprint](https://arxiv.org/pdf/2204.01556#page=26). Denote the simulated finite-$N_s$ probability measure by $P_s$, the desired overlap measure by $P_o$, and an exact positive density ratio up to normalization by $W$. Assume $P_o$ is absolutely continuous with respect to $P_s$ and the expectations exist. Then for any **chosen** observable $F$,

$$E_o[F]=E_s[WF]/E_s[W].$$

The paper explicitly sets $Q_i=\mathrm{index}(D_{N_s}(0)[U_i])$ in Eq. (31). Write this quantity as $J$. With that definition one obtains the weighted mean of $J^2/V$. If the target is the index of the exact overlap operator on unflowed fields, use $I^2/V$. Their difference is

$$\frac{E_s[W(I^2-J^2)]}{V E_s[W]}.$$

Equality of indices is sufficient for the two observables to coincide. It is unnecessary for the **change-of-measure identity**. A finite-$N_s$ matrix without exact zero modes can give $J=0$ while a positive-mass determinant ratio remains nonzero and $I\ne0$. The measured sign function, zero-mode prescription and input links must all be specified. A full determinant ratio must also match the actual sea factors, including [any differing fifth-coordinate weights](fifth-dimension.md).

[The numerical test on pp. 29–30](https://arxiv.org/pdf/2204.01556#page=29) projected 40 low modes of $V_{N_s}$ for the 78 fields with nonzero overlap index. With $N_s=16$ and $\lambda_{\min}=0.05$ they reported no real $\pm1$ modes there and a zero result in their Eq. (31) procedure. They measured the finite-$N_s$ projection to be about 5–10 times more expensive than the overlap one in this procedure. Exact replacement of the sign on low modes would change the effective simulated operator. This observation does not forbid using those vectors to accelerate a solver that preserves its target.

Changing the approximation to $\lambda_{\min}=0.001$ restored the reported agreement of indices on those cases but left roughly 20% with weight below 0.1. At $N_s=32$, $\lambda_{\min}=10^{-5}$ the reported weights exceeded 0.8. These are recalculations on existing fields. They do not measure HMC cost, the full weight distribution of a newly simulated ensemble, or the variance of the desired reweighted ratio. A polar test up to 128 slices on $H_W$ was followed by a prediction for a Shamir/Möbius kernel which the authors explicitly did **not** test there. Different kernels and low-mode treatments require independent evidence.

The algebra neither recovers missing sectors in a finite sample nor cures a heavy-tailed determinant ratio. If $W$ is estimated stochastically, the measure, estimator bias and the covariance between numerator and denominator must be retained. Computing $W$ on smoothed links generally changes the measure being corrected.

## A valid partial-measurement design

If exact $I$ is affordable only on some **stored** fields, let $h_i$ be an available predictor of $Y_i$ and $A_i$ an inclusion indicator with known conditional probability $p_i>0$ wherever $Y_i-h_i$ might be nonzero. Conditional on the full finite population and predictors,

$$\widehat T=\sum_i\left[h_i+\frac{A_i}{p_i}(Y_i-h_i)\right]$$

has expectation $\sum_iY_i$ by linearity. For independent Bernoulli choices the design variance is $\sum_i(1/p_i-1)(Y_i-h_i)^2$. With known weights use the weighted target and predictor, or keep separate estimates for numerator and denominator if weights also require sampling. A ratio of unbiased estimates is generally biased at finite size.

Under a linear measurement budget, independent inclusion and predictive squared residuals $v_i=E[(Y_i-h_i)^2\mid\text{available information}]$ at positive incremental costs $c_i$, the continuous optimum is $p_i=\min(1,\sqrt{v_i/(\lambda c_i)})$ for positive $v_i$. This follows from differentiating $v_i/p_i+\lambda c_i p_i$. The resource constraint fixes $\lambda$. Empirical zeros from tiny strata cannot prove a residual identically zero. Shared eigensystem setup, GPU batching, a hard realized cap or correlated selection require a different design, such as fixed-size stratified sampling with its actual inclusion probabilities. No selection probabilities for another ensemble can be inferred from this table alone.
