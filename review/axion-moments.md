# Imaginary spatial momentum, screening tails and the data needed from each field

[Review](README.md) · [Real-momentum rate](topological-momentum.md) · [Normalization check](axion-normalization.md) · [Two-moment bound](axion-bound.md) · [A third difference](axion-third.md)

[Meyer](https://arxiv.org/abs/1807.00781) proposed fixing the photon virtuality on the light cone and using a subtracted dispersion relation with **imaginary spatial momentum**. [Neubauer and Moore](https://arxiv.org/abs/2610.01925) transfer this idea to the topological charge density. The output consists of ordinary weighted integrals of a light-cone spectrum. It need not first pass through a reconstructed value at every real energy.

In the continuum, after averaging over spatial directions, the required Euclidean combination is
$$
H_n=\int_0^{1/T}d\tau\int d^3\mathbf r\ 
\cos(\omega_n\tau)\frac{\sinh(\omega_n r)}{\omega_n r}
\langle q(\mathbf r,\tau)q(0)\rangle_E,\qquad \omega_n=2\pi nT ,
$$
with the fraction interpreted as one at zero. [Eqs. (2.11)–(2.15)](https://arxiv.org/pdf/2610.01925#page=7) describe the required subtractions. Work with the differences in a common prescription. For the sign of the antihermitian density convention set
$$
A=H_1-H_0,\qquad B=(4H_1-3H_0-H_2)/3 .
$$
Their positive spectral weights are $w_1=(1+x^2/(2\pi)^2)^{-1}$ and $w_2=w_1/(1+x^2/(4\pi)^2)$ with $x=\omega/T$ under $d\mu=-\sigma(\omega,\omega)d\omega/(\pi\omega)$. The separate [normalization check](axion-normalization.md) matters before converting to a produced particle number.

## What was computed

* [Sec. 3](https://arxiv.org/pdf/2610.01925#page=10) uses the pure SU(3) Wilson action, $64^3\times16$, $\beta_{\rm lat}=6.868$, $T=1.5T_c$. After discarding 5,500 combined sweeps they sample 4,000 configurations spaced by 100 combined sweeps, each comprising four over-relaxation sweeps then a heat bath. An improved gluonic operator, gradient flow, and MILC on Lichtenberg are reported. About 60,000 CPU core-hours refers to the computations described there. This is not a GPU scaling measurement.
* [Eqs. (3.1)–(4.1)](https://arxiv.org/pdf/2610.01925#page=11) use an FFT to obtain correlations by displacement, then average equal-radius values and take the temporal transform. The shell multiplicity must reappear in the final integral. Infinite-lattice multiplicities become inappropriate at distances reaching half the box. The authors check the signal there. Finite-box images and anisotropies remain distinct from statistical errors.
* [Sec. 4.2](https://arxiv.org/pdf/2610.01925#page=14) counts 1,914 radii. Even three flow times already give more features per frequency than configurations. Centering 4,000 samples leaves covariance rank at most 3,999. They bin in radius using a preliminary fit and a ratio of estimated bin error to data error below 0.01. Replacing a bin average of the theory by its value at the average radius is the approximation tested. Fitting the same binned linear functional of the model avoids that approximation, though binning can still lose information.

* [Tables 1–2](https://arxiv.org/pdf/2610.01925#page=15) give the one-mass results $m_n/T=4.93(24),11.38(66),20.24(49)$ for $n=0,1,2$ from a shared-mass analysis over flow times with 1,000 bootstrap samples. The $n=2$ frequency uses only $t_f/a^2=0.42,0.47,0.59$ in that fit. For the lower two frequencies 0.73 and 0.94 are also used. One- and two-mass fits, a transition from data to the tail, and a [factor of five loss of signal-to-noise](https://arxiv.org/pdf/2610.01925#page=16) for the transition end are choices made in this study.
* [Eq. (5.1) and discussion](https://arxiv.org/pdf/2610.01925#page=19) give $A/T^4=0.0357(58)$ and $B/T^4=0.0152(91)$ from a constant flow-time extrapolation. One spacing cannot remove possible cutoff terms enhanced at small flow time. The authors' estimate using a roughly constant perturbative shape gives about 0.036 and 0.024, compatible within these errors. The central ratio differs from the constant-shape ratio $2/3$. It does not establish a rising spectrum. Even if $H_0,H_1,H_2$ were uncorrelated, $A$ and $B$ would share $\operatorname{Var}(H_0)+4\operatorname{Var}(H_1)/3$ in their covariance.
* The [real-momentum study](topological-momentum.md) used $1.24T_c$ and a different observable, with a finite range in $p/T$. A cross-check would require consistent conventions, temperature, theory, extrapolations, frequency weights, and control of contributions between and beyond sampled momenta. The last paper's pointwise curve cannot be integrated and compared directly with these two numbers as a validation.

## The large-distance cost is set by a gap

For a single fitted tail $G_n(r)=D e^{-m r}/r$, the contribution beyond $R$ in the continuum spatial integral at $\omega_n>0$ is exactly
$$
\frac{2\pi D}{\omega_n}
\left(\frac{e^{-(m-\omega_n)R}}{m-\omega_n}
-\frac{e^{-(m+\omega_n)R}}{m+\omega_n}\right)
$$
when $m>\omega_n$. At zero frequency it is $4\pi D e^{-mR}(R/m+1/m^2)$. A small effective gap $\Delta=m-\omega_n$ can cause large uncertainty even when $m$ itself is well measured. The leading exponential term has logarithmic derivative $-R-1/\Delta$ with respect to $m$. A nonzero isolated contribution with $\Delta\le0$ cannot simply be integrated to infinity in this model. These are continuum tail diagnostics. A finite periodic shell sum still requires its actual multiplicities and images. The reported substantial positive gaps on a pure-glue lattice do not guarantee similar gaps after adding lighter degrees of freedom.


## A different distributed route to the same input

For fixed flow time define $q_n(\mathbf x)=\sum_t e^{2\pi i nt/N_t}q(\mathbf x,t)$ and use the paper's full translation average $G(\mathbf r,d)$. Then before any radius binning, exactly on each real periodic array,
$$
\sum_d e^{2\pi i n d/N_t} G(\mathbf r,d)
=\frac{1}{N_s^3 N_t}\sum_{\mathbf x} q_n(\mathbf x+\mathbf r)q_n(\mathbf x)^* .
$$
Substitute $t'=t+d$ to factor the double sum. Thus an implementation can project the selected time modes first, then use three-dimensional spatial FFT autocorrelations. Pairing $\mathbf r$ and $-\mathbf r$ gives real shell sums. With $N_t=16$ and requested $n=0,1,2$, the projected field contains five real numbers per spatial site, compared with sixteen before projection. This is an input count. FFT workspace, transposes, rounding, flow buffers and other consumers determine the peak memory. A split time direction needs reductions of the complex projections before squaring, or an equivalent cross-term computation. Some owners may be idle after projection unless the spatial transforms, flow snapshots or configurations are redistributed.

This option removes unnecessary time frequencies for a fixed measurement. It is a poor substitute for the original density if $n=3$ or arbitrary time cuts will be needed later. Keeping output indexed by mode, flow time, shell and statistical group permits changing the fits without repeating the field evolution. [The photon analogue](photon-moments.md) shows how the same principle interacts with screening channels for a different operator.
