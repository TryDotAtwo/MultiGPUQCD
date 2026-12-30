# Photon moments and the price of resolving a screening tail

[Review](README.md) · [Corrected estimators](corrected-measurements.md) · [Axion comparison](axion-moments.md) · [Resolution](thermal-resolution.md)

[The fixed-virtuality dispersion relation](https://arxiv.org/pdf/1807.00781#page=3) motivates a different measurement strategy from reconstructing each point of the photon rate at real momentum. A comparison across studies is particularly informative because solver effort, statistical resolution and the physics question change together.

## Direct reconstruction and its controls

[The transverse-channel analysis, mock spectra and Figs. 8–13](https://arxiv.org/pdf/2205.02821#page=22) compares polynomial and piecewise polynomial fits and Backus–Gilbert reconstruction. A broad agreement away from the light cone can coexist with overestimation at the dip of the input NLO plus LPM spectrum. Reducing synthetic standard errors tenfold, a hundredfold covariance reduction, substantially improves the piecewise fit. On the strongly coupled supersymmetric mock spectrum the polynomial ansatz can still overestimate the rate with a momentum-dependent deviation reported up to about 25%. Backus–Gilbert recovery in the check is for a **filtered** spectrum. These mock tests distinguish limitations due to data precision from those due to the class of fitted shapes. Changes in one mock spectrum cannot price the gain on the real ensemble.

## Changing the measurement

For the isovector current of [the 2025 calculation, Eqs. (2)–(5)](https://arxiv.org/pdf/2505.10295#page=2), the lightlike spectral function gives
$$
-H_E(\omega_n)=\int_0^\infty \frac{d\omega}{\pi}
\frac{\sigma(\omega)}{\omega}\frac{\omega_n^2}{\omega^2+\omega_n^2},\qquad \omega_n=2\pi n T .
$$
The lattice integrand uses a nonstatic minus a static transverse screening correlator times a growing hyperbolic cosine. The static subtraction reduces lattice artifacts and vanishes in the continuum construction. Choices for the growing envelope include $\Omega_n=(k/a)\sin(a\omega_n/k)$ and an interpolation with the continuum frequency at shorter distances. These affect the continuum slope as well as the tail. Expanding at fixed $k$ gives $\Omega_n=\omega_n-a^2\omega_n^3/(6k^2)+O(a^4)$, which can substantially change an exponential when the distance or mode number is large.


[The earlier high-temperature study](https://arxiv.org/pdf/2309.09884#page=10) used two dynamical improved Wilson flavors and Wilson gauge action on X7, W7 and O7, with vacuum pion mass about 270 MeV. It describes openQCD-1.6 generation of W7 and a mass-preconditioned HMC implementation for O7 and most of X7. [Eq. (59)](https://arxiv.org/pdf/2309.09884#page=23) gives $-[H_E(\omega_2)-H_E(\omega_1)]/T^2=0.23(12)_{\rm stat}(4)_{\rm sys}$ for one subtraction. [Appendix C](https://arxiv.org/pdf/2309.09884#page=28) documents cases where a better determined tail still leaves a steep continuum slope.

[The later work](https://arxiv.org/pdf/2505.10295#page=2) uses the same ensemble labels at about 254 MeV with $a=0.033,0.039,0.049$ fm. It replaces exact point sources by stochastic momentum wall sources with a truncated solver, many lower-precision translations and hits, and an amortized deflation space. This improves the resolution per cost but fixes momenta at source construction. In a distributed implementation parallel source groups can replicate deflation setup and basis storage. Splitting across GPUs for one solve addresses a different constraint. Once the chosen momenta or the tail region change, the available source coverage, cross-correlations and reuse count have to be reevaluated.

[The reported results, Eqs. (15)–(18)](https://arxiv.org/pdf/2505.10295#page=4) include up to a factor 6.5 statistical improvement in the **integrand** near separation $1/T$. The second moment $-H_E(\omega_2)/T^2$ is 0.891 with and 0.846 without the fit prior, up to rounding. They quote 0.869 with errors 0.024 statistical, 0.054 continuum and 0.044 tail, total 0.074. The first moment is 0.676(7) and the difference 0.193(74). [Their weak-coupling comparison](https://arxiv.org/pdf/2505.10295#page=4) gives 0.25–0.30 for the difference at the couplings considered. The central value lies low but is compatible. Even eliminating the quoted statistical component of the second moment while holding the two systematic components fixed would leave about 0.070 in quadrature. More translations can still be valuable if they also change the ability to distinguish tails or control the continuum extrapolation.


### What can be read from the inversion count

[End Matter, Table I](https://arxiv.org/pdf/2505.10295#page=6) counts $N_{\rm trans}N_{\rm hits}N_{\rm con}N_p\,4\,3$ inversions. The factor three is the number of spatial decay directions. There is no color dilution here. With $N_{\rm trans}=N_s=4N_t$ the rounded data imply these products if the multiplicities are constant within a row.

| Ensemble | Lattice | Fields | Inversions at $n=1,2$ in millions | Inferred $N_{\rm hits} N_p$ at $n=1,2$ |
|---|---|---:|---:|---:|
| O7 | $64^3\times16$ | 1,400 | 21.5, 86.0 | 20, 80 |
| W7 | $80^3\times20$ | 1,600 | 15.4, 46.1 | 10, 30 |
| X7 | $96^3\times24$ | 1,500 | 17.3, 51.8 | 10, 30 |

For example $64\cdot 1400\cdot 12\cdot 80=86{,}016{,}000$. The table cannot separate hits from momenta, determine the mix of stopping criteria, or establish how much work is shared across columns. At $n=2$ X7 has only about 60% as many reported inversions as O7, but its volume per solve is $(24/16)^4$ times as large. Even a single visit per site per inversion gives a workload ratio of about 3.0 in the opposite direction. Actual timings further depend on conditioning, deflation, the correction sample, memory placement and communication. This is useful for weighting candidate changes across a campaign without pretending an inversion count is a timing.


## What fraction of the first moment must be hard?

Let $A=-H_E(\omega_1)/T^2$, $D=-[H_E(\omega_2)-H_E(\omega_1)]/T^2$ in the normalization above. Assume the continuum spectral measure contributing to $A$ is nonnegative and normalize it to a probability $\nu$. For $x=\omega/T$ the ratio of the difference kernel to the first kernel is exactly $3x^2/(x^2+16\pi^2)$. Hence $q=D/(3A)$ is the mean of $z=x^2/(x^2+16\pi^2)\in[0,1)$. For $b>0$, put $u=b^2/(b^2+16\pi^2)$. Then
$$
\max\{0,(q-u)/(1-u)\}\le \nu(x\ge b)
\le \min\{1,q/u\}.
$$
Indeed at probability $p$ above threshold the mean lies between $up$ and $u(1-p)+p$. Measures concentrating on either side of the threshold and at the extremes approach the limiting fractions. The unnormalized linear inequalities in $D,A$ avoid noisy ratio estimation.

For the reported central values, $q\simeq0.095$. At $b=4\pi$ the upper fraction is about 0.19. At $b=\pi$ the lower fraction is about 0.039. The latter would require establishing $D>3A/17$ jointly. The central margin is about 0.074, close to the quoted error of $D$ alone. These examples concern contributions to **the first weighted moment**. They are neither confidence limits nor fractions of emitted photons. An energy-resolved yield still requires the corresponding production weights.

At the crossover a [separate preliminary study](https://arxiv.org/pdf/2401.05951#page=7) uses physical light and strange masses, improved Wilson quarks on $96^3\times20$ at 154 MeV. For $H_E(\omega_1)/T^2$ it reports $-0.54(5)$ from a model tail and $-0.62(13)$ from averaging screening bounds at $x_{\rm cut}/a=22$. The bounds use effective masses and assumed two-pion ground energies. Flavor content, operator normalization and control of the continuum limit must be matched before interpreting a difference from the hotter two-flavor study.
