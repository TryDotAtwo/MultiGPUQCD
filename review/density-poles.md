# When a pole at finite baryon density is informative

[Review](README.md) · [HISQ simulation and link convention](imaginary-hisq.md) · [Finite data and identifiability](finite-angle-information.md) · [Wilson precision artifacts](wilson-fugacity.md)

A zero of a finite-volume partition function, a pole of an approximant, and a limiting Lee–Yang edge are different objects. Two extrapolations often intervene before an endpoint is reported. At each temperature one continues from a measured domain to complex chemical potential. One then extrapolates the putative edge trajectory in temperature. Stability of the first step is insufficient for the second.

## What changed between the analyses?

| Source | Physical and numerical input | Inference and its boundary |
|---|---|---|
| [Başar, 2024](https://arxiv.org/abs/2312.06952) | Published Taylor data through order eight, Padé and conformal maps | Estimated $T_c$ near 100 MeV and $\mu_c$ near 580 MeV from an extrapolated trajectory. A new continuation of existing samples is not an independent lattice ensemble. |
| [Multi-point Padé, Eqs. (2), (5)–(6), Tables I–II](https://arxiv.org/pdf/2405.10196) | Physical $36^3\times6$ HISQ, $\mu_S=0$, five temperatures, ten angles per temperature, first two cumulants. Table I counts **per angle** range from 1,800 at 166.6 MeV to 24,000 at 120 MeV. | A [3,3] rational form for the first cumulant, 55 intervals per temperature, first-quadrant root nearest the interval center and about 200 bootstrap samples per interval. The AIC-weighted estimate $(T,\mu_B)=(105^{+8}_{-18},422^{+80}_{-35})$ MeV has statistical errors only. The $N_t=8$ Taylor comparison uses another method and is not a controlled continuum sequence. |
| [Adam et al., Secs. II–IV](https://arxiv.org/pdf/2507.13254) | Physical $16^3\times8$ 4HEX, $LT=2$, $\mu_S=0$, roughly two million fields per temperature at zero and about 100,000 at each of eight imaginary values. Reduced spectra supply derivatives through orders ten and four respectively. | An even, periodic variable $\cosh(\mu_B/T)-1$ and numerator/denominator degrees 1/2. Higher denominator degree destabilized the zeros and a constant numerator fit poorly. Low-temperature poles resembling a noisy hadron gas are set aside. The quoted 84% statement is that the endpoint lies below 103 MeV or is absent, **within the authors' analysis**. |
| [HISQ at 107.71 MeV, Figs. 1–5 and Appendices A–B](https://arxiv.org/pdf/2612.03935) | Physical $20^3\times10$, $a\simeq0.18$ fm, 24 angles from zero to $\pi$ in $\operatorname{Im}\mu_B/T$, through fourth order. Table I gives 430,084 configurations at zero, 228,267 at the last angle, 825 noise vectors for the first operator and 319 for higher ones. A $32^3\times10$ comparison covers a subset of angles with 2,000 and 500 vectors. | Fits derivatives of a rational **pressure** in the periodic variable. Pole patterns for [3,3], [4,4] and [5,5] resemble those from analytic hadron resonance gas (HRG) mock data at similar noise. This is a negative specificity result at this temperature, not an exclusion of a critical point at another temperature. |

The 4HEX study combines three observable choices, four scaling forms and six temperature intervals spanning subsets of 130–155 MeV. Its Eq. (15) is an equal-weight mixture of 72 fitted Gaussian distributions. These fits reuse data. They are neither independent experiments nor a calibrated prior over all possible theories. The real part of the inferred zeros is especially unstable. The fit assumes that the volume correction in Eq. (7) is small and cannot determine it from the one box. Mild cutoff effects at lower order do not bound those at orders eight and ten. The central value of one method and the upper quantile of another answer different questions.

The lower-temperature HISQ analysis follows the mock-data warning of the 4HEX study explicitly. In its Table II the second harmonic coefficient is $0.38(45)\times10^{-5}$ for all 24 points. At the same time the reported median reduced $\chi^2$ values for the lattice fits are around 4 in Tables II–III, compared with about 1 for the mocks. Similar pole locations do not imply an adequate description of every fluctuation by an ideal gas. The tabulated statistics are over bootstrap fits with covariance treatment as described by the authors. A conventional single-fit significance cannot be read off by treating the medians as a fresh independent sample. The continuation to around 800 MeV is conditional on a hadronic form.

## Check the observable before interpreting zeros

Write $z=\mu_B/T$ and $p/T^4=(VT^3)^{-1}\log Z(z)$. If $Z$ is holomorphic near an isolated zero of multiplicity $m$, with $Z=(z-z_0)^m H(z)$ and $H(z_0)\ne0$, then

$$
\chi_1^B=\frac{m}{VT^3(z-z_0)}+\text{regular},\qquad
\chi_2^B=-\frac{m}{VT^3(z-z_0)^2}+\text{regular}.
$$

This is an exact local relation under the stated hypothesis. Root prescriptions and branch points must be specified before applying it. A derivative of a meromorphic rational pressure has **zero residue** at each pole, since its Laurent series has no term generated by differentiating a constant. Therefore a finite-order pressure approximant can locate structure suggestive of a singularity without reproducing the simple-pole residue of the exact density. A rational fit to the density has another local structure. At a thermodynamic edge the isolated-zero assumption itself can fail.

A second distinction concerns pressure **zeros**. If only derivatives of $P(x)/Q(x)$ are fitted, adding a constant replaces $P$ by $P+cQ$ without changing any fitted derivative. For equal degrees this remains in the same family. Pressure zeros depend on fixing a reference or a constraint such as $\Delta p(0)=0$. The denominator poles after cancellation and zeros of the density are invariant under that shift. This is a requirement for interpreting numerator roots, not evidence that a particular fit left an unconstrained parameter.

The mock HRG is useful precisely because $p/T^4=A\cosh z$ is entire. Adding $B\cosh(2z)$ changes the susceptibilities at zero by $2^{2j}B$ in order $2j$. Thus $\chi_4-\chi_2=12B$ in the two-term model. Its variance includes $-2\operatorname{Cov}(\chi_4,\chi_2)$. Higher terms add $(k^4-k^2)c_k$ to the same contrast. Neither an apparently small individual error nor the absence of a resolved second harmonic excludes more general corrections.

## What can be reused?

The [4HEX arXiv record](https://arxiv.org/abs/2507.13254) lists original and splined simulated tables as ancillary files. Their existence does not by itself establish a joint resampling record. [Table II of the multi-point analysis](https://arxiv.org/pdf/2405.10196#page=5) summarizes fitted endpoint and scaling parameters. It does not supply every selected root and its covariance across overlapping intervals. The [complex-temperature analysis](https://arxiv.org/abs/2606.12622) offers a different consistency condition on the scaling map, mixing model investigation with continuation of lattice data at zero chemical potential. Its nearest complex-temperature singularity is not an additional real-density measurement.

The most useful reusable objects are the correlated cumulants per stream block, normalization conventions, angle and mass assignments, and the interval-dependent root selections or enough information to repeat them. Test whether the **same** selection applied to a physically relevant smooth alternative would yield the signal. More GPU time for one low-order coefficient can have little effect when the unresolved decision is the analytic form, temperature range or volume scaling.
