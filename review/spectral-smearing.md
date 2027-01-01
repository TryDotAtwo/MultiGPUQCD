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

For $\Delta m>0$ the case with more time slices also has more precise data at every shared time. Figure 9(b) shows the gain from that combined change. It cannot isolate the gain of appending noisy late points at fixed early-time covariance. The example takes $\chi_0^2/N_t\simeq0.8$ using the known discrepancies from the exact input. The true correlator is unavailable for that choice in a production calculation. The paper also specifies a finite energy range for numerical enforcement and checks its effect for the plotted scales.

These results compare mathematical information and systematic errors. They supply neither a measured configuration count to maintain that last-time precision nor a timing for a distributed correlator calculation.
