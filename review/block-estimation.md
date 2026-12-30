# Separation histograms, tail fits and the variance that survives correction

[Review](README.md) · [SIMULATeQCD implementation](charge-blocks.md) · [Corrected estimators](corrected-measurements.md) · [Sphaleron analyses](sphaleron-rate.md)

**Two operations have different statistical consequences.** Reorganizing the sum over separations exactly can change its cost. Changing which numbers enter that sum can change the bias and variance. A faster convolution and a more precise ensemble estimator should be compared separately.

## Precedents and reported limitations

* [Liu, Liang and Yang, Eq. (6)](https://arxiv.org/pdf/1705.06358#page=3) form products of Fourier transforms of operators on individual configurations. Transforming back gives correlations by separation. They restrict a relative-coordinate sum using cluster decomposition. [The conclusions and appendix](https://arxiv.org/pdf/1705.06358#page=5) report error reductions of about three to four on disconnected examples at physical sizes of 4.5–5.5 fm. For nucleon strangeness the estimated systematic error is comparable to the remaining statistical error, with a total reduction around two to three. The connected cases lack the same vacuum contribution to the variance and benefit less.
* [Altenkort et al., Sec. III](https://arxiv.org/pdf/2112.02282#page=4) explicitly compare displacement histograms obtained with FFTs and the block method. For spatial volume $V_s$ and block side $b$, the quoted spatial pair costs scale as $V_s\log V_s$ and $V_s^2/b^6$ respectively. This omits common factors such as the number of time pairs. They regard both costs as small compared with updates and flow in their examples. This observation is important when extrapolating to machines where FFT transposes or replicated block fields could become expensive.
* [Eq. (14) and the fit prescription](https://arxiv.org/pdf/2112.02282#page=6) retain the data out to $s_0$, interpolate linearly in distance between data and a fitted correlator, then use only the fitted value from $s_{\rm cut}$ onwards, including multiplicities. They set $s_0$ using a signal-to-noise ratio above 10 and locate the far end where the fitted signal divided by the data error stays below 2. They fit from $s_0$ outwards. Power-law, bin-averaged free and exponential forms are compared. Very precise short distances can dominate a fit for the wrong range. [The authors' sensitivity study](https://arxiv.org/pdf/2112.02282#page=8) reports poor fits at small flow times when starting at ratio 50, and weak constraints from starting too late. These numbers belong to that study. Its bootstrap and fit variations inform that ensemble and do not set cutoffs for a different observable.
* [The topological application](https://arxiv.org/pdf/2112.02282#page=9) illustrates why a smaller statistical error can eliminate previously viable spectral models. The reported gain for the bulk channel cannot be transferred to the transport coefficient in another channel. The [charge implementation](charge-blocks.md) also illustrates a format issue. Shell sums already include multiplicity, whereas a shell **average** must be multiplied by it before summing.


## What exact correction can and cannot gain

For the translationally averaged zero-momentum observable $X(U)$ at all requested lags on field $U$, the [direct method](charge-blocks.md) only needs one spatial sum for every time. Once the density is available this is cheaper in arithmetic and payload than first producing all separation bins. This reverses the cost ordering assumed in some uses of approximate measurements.

Consider a per-field substitute $Z$ for $X$ and evaluate $X$ on a random subset with conditional inclusion probability $p(U,Z)>0$. Let $I$ be the inclusion indicator. For the unbiased correction
$$
Y=Z+\frac{I}{p}(X-Z)
$$
one has $\mathbb E[Y\mid U,Z]=X$ and
$$
\operatorname{Cov}(Y)=\operatorname{Cov}(X)+
\mathbb E[(1/p-1)(X-Z)(X-Z)^t].
$$
This identity is matrix-valued, so **no** fixed lag combination has smaller per-field variance. For a whole ensemble, even with dependent selection, if the conditional expectation given all fields is the direct sample average, total covariance gives the same ordering for the average. A lower cost per statistically independent field could still compensate. For a substitute that itself needs the far more detailed histogram, that cost advantage has to be demonstrated. The formula is for randomized correction, not a description of the fitted estimator in Eq. (14).

Another possible exact control is the difference between two translated versions of the same statistic. In a translation-invariant ensemble let $g$ be a translation and $Z(U)=B(U)-B(gU)$. Then $\mathbb E Z=0$, but also $\mathbb E[XZ]=0$ if $X(gU)=X(U)$, by change of variables. For a completely translation-averaged direct observable no linear combination of such differences with fixed coefficients reduces variance. This excludes a tempting use of different block origins. It does not exclude an independent identity correlated with $X$, a non-invariant initial estimator or new conditional samples in a multilevel calculation.

## Consequence for the full analysis

For a fixed eventual spectral combination $a^t C$, a tail replacement that changes the mean by $\delta$ and the covariance of the mean from $V$ to $V'$ improves mean-square error relative to the original unbiased target exactly when
$$
(a^t\delta)^2<a^t(V-V')a .
$$
This criterion concerns that linear target only. Additional spectral approximation bias would enter with its cross term. Positive and negative weights can amplify a correlated tail distortion even when every individual change seems small. If all that is known is $|\delta_i|\le d_i$, the sharp box bound is $\sum_i|a_i|d_i$. An ensemble-dependent fit, cut selection, reweighting, covariance regularization and continuum extrapolation must be propagated through the estimator, including any shared configurations. A fit comparison constrains plausible bias only to the extent that the alternatives span the relevant deviations.

When reanalysis is the likely remaining work, retaining separation and time indices with resampling groups can matter more than reducing the convolution time. For a fixed raw zero-mode sum, transferring the histogram adds communication without additional information about that sum. For nonzero momentum even a noiseless shell histogram may lose essential information, as the [momentum projection](topological-momentum.md) shows.
