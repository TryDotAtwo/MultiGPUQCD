# What changes when one smeared spectrum is converted to another?

[Hadronic cross section](smeared-ratio.md) · [Spectral span](spectral-span.md) · [Certificates](spectral-certificates.md) · [Eigenspace and stability tests](spectral-truncation.md)

[Jay and Saccardi, §§II–IV and Table I](https://arxiv.org/pdf/2606.19503v2) consider two different inverse problems. One starts from a set of Euclidean times. The other starts from values of an already smeared spectral function. The exact transformations of the second problem depend on **which variable was scanned**. The [journal version](https://doi.org/10.1103/f4h2-pg8m) describes the distinction between exact maps, regulated ones and the propagation of bounds.

## Fixed width and a continuum of centers

For the normalized Cauchy and Gaussian kernels with half-width $\epsilon$ and standard deviation $\sigma$, respectively, the Fourier multipliers in the center coordinate are $e^{-\epsilon|k|}$ and $e^{-\sigma^2 k^2/2}$. Where a convolution representation on the full line is justified, a translation-invariant transformation requires the ratio of target to input multipliers.

| Input → target | Ratio | Consequence in this class of maps |
|---|---|---|
| Cauchy → Cauchy | $\exp[-(\epsilon'-\epsilon)|k|]$ | Direct broadening. Sharpening gives exponential growth. |
| Gaussian → Gaussian | $\exp[-(\sigma'^2-\sigma^2)k^2/2]$ | Variances add under convolution. Decreasing variance amplifies high frequencies without bound. |
| Cauchy → Gaussian | $\exp[\epsilon|k|-\sigma^2 k^2/2]$ | Exact signed map for positive widths. Its maximum is $\exp[\epsilon^2/(2\sigma^2)]$ at $|k|=\epsilon/\sigma^2$. Existence is compatible with very large amplification. |
| Gaussian → Cauchy | $\exp[\sigma^2 k^2/2-\epsilon|k|]$ | No such unregulated tempered convolution kernel. |

The last line does not contradict the **exact** Gaussian-to-Cauchy construction in [Eq. (37)](https://arxiv.org/pdf/2606.19503v2). That construction holds the center fixed and mixes a continuum of Gaussian variances with a positive Lévy distribution. One Gaussian width tabulated at many energies supplies different information. Neither exact statement promises that finitely many correlated energies or widths suffice. Support, ultraviolet convergence or subtractions, discretization of an integral and missing tails are separate issues.

## Which uncertainty was propagated?

For simultaneous input bands with midpoint $m$ and half-width $d$, a signed integrable map $T$ sends the midpoint to $\int Tm$ and the pointwise box to half-width $\int |T|d$. This allows independent choices of endpoints of the input bands. A common positive spectrum can exclude many such choices. With statistical data and fixed linear weights $w$ the propagated variance is instead $w^T\Sigma w$. Pointwise statistical intervals need not hold simultaneously, and the covariance is not recoverable from marginal error bars.

In [Figs. 3–8](https://arxiv.org/pdf/2606.19503v2) a positive model with artificial bands illustrates these distinctions. Enforcing a common positive measure gives tighter intervals in the Cauchy-to-Gaussian example. For Cauchy sharpening the propagated width and a bound on the mismatch with the desired kernel enter the final interval separately. The optimal width in this model depends on the assumed input uncertainties. A narrow interval for a regularized target alone is insufficient evidence of resolving the prescribed one.

## The numerical comparison at 12 and 40 times

[§IV D, Eqs. (125)–(129) and Fig. 9](https://arxiv.org/pdf/2606.19503v2) use another model. A 100-state sum with spacing 0.020 represents a resonance at 0.770 with width 0.075. The input is Gaussian with correlated noise. Its scale is reset so that the **last time** has 30% noise relative to the signal. For the model's diagonal relative uncertainty proportional to $\sigma_0 e^{\Delta m\,t}$ this means

$$
\frac{\sigma_0(N_2)}{\sigma_0(N_1)}=\exp[-\Delta m(N_2-N_1)].
$$

The sign and size of that change differ between the [v2 text, Eqs. (125)–(128)](https://arxiv.org/html/2606.19503v2#S4.SS4) and the [public figure code](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L21-L62). The [repository](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/README.md#L1-L8) identifies the preprint. The [paper's data statement](https://arxiv.org/pdf/2606.19503v2#page=21) cites a [Zenodo release](https://doi.org/10.5281/zenodo.24202176). The comparison here fixes the GitHub revision. It does not establish byte identity with the archive or the precise code that generated the printed figure.

| Source at $m=0.135$, $\Delta E=0.020$ | First energy | Relative noise exponent | Relative standard deviation at a shared time, 40-time case divided by 12-time case |
|---|---|---|---|
| v2 with $k=0$ in Eq. (127) | $m+\Delta E=0.155$ | $E_0/2-m=-0.0575$ | $e^{1.61}\simeq5.00$ |
| [Generator](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L21-L57) with the [scan arguments](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L273-L313) | $2m+\Delta E=0.290$ | $E_0-m=0.155$ | $e^{-4.34}\simeq0.0130$ |

This is a difference in both the synthetic spectrum and its covariance. The code makes the longer series **about 77 times more precise** in relative standard deviation on its shared times. The printed parameters would reverse the trend. The code generates a fresh vector at each dimension with the same seed. This is not a prefix extension of one fixed measurement. Neither setup isolates the gain of appending late points at fixed early-time covariance.

The text describes $\chi_0^2/N_t\simeq0.8$ using the known discrepancies from the exact input. The [implemented radius](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L59-L72) is exactly the Mahalanobis distance from that dimension's generated sample to its true mean, passed to the [problem constructor](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L97-L110). The true model is on the boundary by construction in exact arithmetic. Demonstrating its inclusion with this choice cannot calibrate a confidence procedure for data with unknown truth.

## The upper endpoint and the energy window

[Eq. (129)](https://arxiv.org/html/2606.19503v2#S4.E129) maximizes over positive spectra satisfying the ellipsoid. A majorant $\sum_t g_t\phi_t\ge\kappa$ gives the upper bound $g^TC+\chi_0\sqrt{g^T\Sigma g}$ by the support function of that ellipsoid. One **minimizes** this expression. [Eq. (130)](https://arxiv.org/html/2606.19503v2#S4.E130) prints a maximum with a minus sign and retains the majorant. In the one-time case $\kappa=\phi_1$, $C_1>\chi_0\sqrt{\Sigma_{11}}>0$, the feasible majorants have $g\ge1$. The printed objective grows without limit while the primal maximum is $C_1+\chi_0\sqrt{\Sigma_{11}}$. The [implemented objectives](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/modules/ilt.py#L701-L709) and [constraint directions](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/modules/ilt.py#L745-L755) pair the majorant with the minimum and plus sign, and the minorant with the maximum and minus sign.

The authors discuss the ultraviolet obstruction immediately after Eq. (130). With positive times only, a finite linear combination of exponentials cannot majorize an energy-space Cauchy tail everywhere. On the primal side, given a **strictly** feasible measure and no additional ultraviolet constraint, an atom of mass $e^{R/2}$ at energy $R$ alters every integer-time datum $t\ge1$ by at most $e^{-R/2}$ but contributes of order $e^{R/2}/R^2$ to the Cauchy target. Thus even a numerically small tail of the particular test spectrum cannot supply a uniform upper bound over this class.

The [default plotting range](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L273-L290) extends to twice the highest model energy. The [solver interval](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/modules/ilt.py#L249-L257) starts just above the specified threshold. All the model peaks fit into the default window. Agreement between the [full and truncated reference sums](https://github.com/MatteoSaccardi/transker/blob/71813489f6541244327842dd800cf7b99eee75b1/tests/ilt_sip_plot.py#L86-L94) for this model leaves the unbounded-support question open for any physical class restricted further by sum rules, subtractions or ultraviolet information.

These results compare mathematical information and systematic errors. They supply neither a measured configuration count to maintain that last-time precision nor a timing for a distributed correlator calculation.
