# Reconstructing the proposed gain from defect flows

[Review](README.md) · [Physics and chronology](defect-flow.md) · [Implementation](defect-code.md) · [Weighted measurements](reweight-counts.md)

**The fine-lattice susceptibility is measured. The exact crossover and the power for the cost require more care.** In particular, the central numbers in the tables produce a steeper trend than the $a^{-3.6}$ guide in the text of the [October 2026 preprint, v1](https://arxiv.org/abs/2610.20747v1). This is a reconstruction of the published benchmark, independent of any assumption about GPU throughput.

## Use the caption's units

[Equation (16), Tables I–II](https://arxiv.org/pdf/2610.20747v1#page=6) and [Table III and Fig. 5](https://arxiv.org/pdf/2610.20747v1#page=7) specify the following proxies in units of a full $1\rm HB+4\rm OR$ update. Write $x=\sqrt{8t_0}/a$, $e$ for fractional weight ESS, $n$ for switching steps and $b$ for spacing between starts. Autocorrelation times are in **measurements**. The variance of the target $Q^2$ is left out on both sides.
$$
C_{\rm flow}=2\tau_{\rm int}(Q^2)(n+b)/e,\qquad C_{\rm periodic}=2\tau_{\rm int}(Q^2)b .
$$

| $\beta$ | $1/x$ | $n+b$ for SNF | $e$ | $\tau_{\rm int}$ for SNF | $C_{\rm flow}$ | $C_{\rm periodic}$ |
|---:|---:|---:|---:|---:|---:|---:|
| 6.4 | 0.1086 | 200 + 100 | 0.403(19) | 1.3(2) | 1,935 | 1,150 ± 60 |
| 6.5 | 0.0945 | 475 + 130 | 0.401(9) | 2.1(2) | 6,337 | — |
| 6.6 | 0.0828 | 975 + 200 | 0.363(13) | 1.9(2) | 12,300 | 8,480 ± 4,160 |
| 6.7 | 0.0726 | 1600 + 260 | 0.337(12) | 2.1(2) | 23,181 | — |
| 6.8 | 0.0638 | 1600 + 340 | 0.351(16) | 3.6(7) | 39,795 | — |

A dash means no row in their periodic table. Periodic spacing is 100 at 6.4 and 20 at 6.6. The periodic uncertainties simply rescale the listed errors. For the flow the table retains both input uncertainties without assuming their independence. For example at 6.6 the two central costs are $2(1.9)(1175)/0.363$ and $2(212)(20)$. The periodic $\tau_{\rm int}=212(104)$ is called a rough estimate by the authors. A periodic time above about 308 measurements would reverse the central ranking even keeping the SNF inputs fixed. The estimate is too uncertain for a decisive comparison there. At 6.4 the central proxy favors ordinary updates.

## An arithmetic discrepancy worth preserving

[The text adjacent to Fig. 5](https://arxiv.org/pdf/2610.20747v1#page=8) discusses a power near 3.6 for SNF and a crossover around 0.038 fm, cautioning about poorly resolved periodic tails. For the benchmark defined there, the ratio of the last and first tabulated central values is
$$
\frac{1940}{300}\frac{3.6}{1.3}\frac{0.403}{0.351}\simeq20.56 .
$$
The implied endpoint slope is $\log(20.56)/\log(0.1086/0.0638)\simeq5.68$. A power of 3.6 would give only about 6.8 for the ratio. This is not just a preference for endpoints. The slopes between consecutive central entries are about 8.5, 5.0, 4.8 and 4.2. Any positive-weight least-squares straight line in log coordinates with free intercept has slope
$$
\frac{\sum_{i<j} w_iw_j(u_i-u_j)(v_i-v_j)}
{\sum_{i<j} w_iw_j(u_i-u_j)^2},\qquad
u_i=\log x_i,\quad v_i=\log C_i .
$$
It is a weighted average of pair slopes, each itself between the extreme adjacent slopes. Thus the printed central numbers cannot yield 3.6 by that procedure. This does not identify the curve construction or measure a new universal exponent.

The reason the assumption matters can be seen without fitting. For constant positive $k_0,k_1$, the log slope of $k_0 x^3+k_1 x^2$ lies between 2 and 3. Actual integers track a defect side rounding from three to six, while the physical side is only approximately fixed. The measured $\tau_{\rm int}/e$ also changes. Holding $\tau_{\rm int}$ fixed alone would reduce the endpoint slope to about 3.77. That is a sensitivity calculation, not evidence that a particular factor was omitted. [The appendix](https://arxiv.org/pdf/2610.20747v1#page=13) supplies susceptibility measurements and the paper describes the trend, but I found no fit inputs separate from the tables specifying how to recover the quoted power. The data do not imply a constant effective exponent. Nor is a central-value discrepancy a statistical exclusion of a model for the underlying noisy quantities.

## A second cost estimate changes the ranking

There is a direct comparison at $\beta=6.40$ using the **same reported susceptibility** at $n_{\rm cool}=26.811$ in [Table A.II](https://arxiv.org/pdf/2610.20747v1#page=13). [The source for the standard sample, Table 1](https://arxiv.org/pdf/2510.08006#page=9) confirms 0.71 million measurements separated by 100 updates. Use the observed total update count times the squared reported standard error of $(8t_0)^2\chi$.

| Path | Reported value | Updates represented | Updates × squared error |
|---|---:|---:|---:|
| Periodic | 0.04095(28) | $710000\times100$ | 5.57 |
| SNF | 0.03698(177) | $4400\times300$ | 4.14 |

The ratio is about **0.74** here, against **1.68** for the Fig. 5 proxy. This reversal is a warning against treating the weight ESS as the actual variance penalty. Neither number proves a speedup. The second diagnostic predicts cost at a common *absolute* error only in the inverse-sample-size regime with comparable statistical error definitions. It mixes reported uncertainties at different statistics and can be distorted by scale-setting uncertainty, analysis conventions, noisy error estimates and finite-sample effects. It excludes training, equilibrium preparation, cooling, extra deterministic work and hardware differences. An identical measurement cost per endpoint would also weigh differently on paths measured every 100 and 300 updates.

### Can the normalization matter this much?

Yes. First compare the raw lattice observable at **exactly 30 cooling steps**, without a scale conversion or interpolation. Both studies use clover charge and Wilson cooling. [Table 12](https://arxiv.org/pdf/2510.08006#page=31) gives $10^6 a^4\chi=5.72(3)$ for ordinary updates, and [Table A.I](https://arxiv.org/pdf/2610.20747v1#page=13) gives $5.16(25)$ for SNF. The analogous cost ratio from those rounded errors is
$$
\frac{1.32}{71}\left(\frac{0.25}{0.03}\right)^2\simeq1.29.
$$
Even just allowing rounding of the displayed errors to the nearest 0.01 gives a range from about $0.91$ to $1.93$ at the displayed counts. This range is **not** a confidence interval. Thirty steps and the interpolated physical-radius point are different observables at nonzero lattice spacing.

There is a second sensitivity at the interpolated point itself. Let $Y_p,Y_f$ and $s_p,s_f$ be the two values and errors in physical units above. If both reported variances included a common relative scale uncertainty $q$ in quadrature, the part reducible by further gauge sampling would be $s_j^2-q^2Y_j^2$. With $r=1.32/71$ the updated cost ratio would cross one at
$$
q_*^2=\frac{s_p^2-rs_f^2}{Y_p^2-rY_f^2},\qquad q_*\simeq0.0035 .
$$
The listed relative uncertainty of $a/\sqrt{8t_0}=0.10862(11)$, propagated through the fourth power alone, gives $4(0.00011)/0.10862\simeq0.0041$. This is already of relevant size. It does **not** establish that such a component is in both error bars. Holding the smoothing radius fixed also changes the interpolated cooling count, and shared scale errors would be correlated. A reproducible efficiency comparison needs the gauge-only variance and the other uncertainty components separately.

## What to compare next

For a frozen protocol let $w=\exp(-W)$ and $\mu=\mathbb E[wO]/\mathbb E[w]$. With the usual stationary central-limit conditions the variance per sample relevant to the ratio is the long-run variance of
$$
Z=\frac{w(O-\mu)}{\mathbb E[w]} .
$$
The weight-only expression in [Eq. (2.20) of the previous study](https://arxiv.org/pdf/2510.25704#page=10) neglects dependence between work and observable. The autocorrelation of $Z$ can also differ from that of $Q^2$ alone. Paired histories of work and charge, the reduction of uncertainty from additional gauge samples, and actual time per completed path could distinguish the mechanisms. The printed summaries cannot. [The protocol decision](defect-planning.md) shows how input reuse and spacing can alter the choice even within the approximate model.
