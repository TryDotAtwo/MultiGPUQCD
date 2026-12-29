# A slab parabola and a correlator plateau can be the same measurement

[Review index](README.md) · [Thermal comparison](thermal-topology.md) · [Fixed sectors and autocorrelations](statistics-and-master-fields.md) · [Integer moments](theta-information.md)

The distinction between a geometrical identity and its physical normalization matters for choosing between larger volumes, more sources, additional topological sectors and longer chains. Here the algebra is derived for entire periodic slices. Several different methods go under the name “slab”.

## What has been tested

* [De Forcrand et al., Fig. 1 and the synthetic comparisons](https://arxiv.org/pdf/hep-lat/9810033) average over translations and see a difference between temporal and spatial cuts above the transition that washes out under cooling. Random point charges, dipoles and calorons give distinct results. Even the direction of the observed asymmetry is not reproduced by their randomly placed calorons.
* [Brower et al. (LSD), Figs. 5–6](https://arxiv.org/pdf/1403.2761) use an Ornstein–Uhlenbeck likelihood for time histories and compare with sample variances. On their truncated chains, subvolume estimates approach the full-data value sooner than global estimates. They see strong size dependence when the expected subvolume variance is around one and a smaller residual trend even on larger subvolumes. This is evidence about those streams, with no universal volume cutoff.
* [Bietenholz, de Forcrand and Gerber, §2 and conclusions](https://arxiv.org/pdf/1509.06433) explicitly assume approximately Gaussian charge fluctuations to extract $\chi$ from $x(1-x)$ at fixed charge, testing O(2) and O(3) models. [Dromard et al., Fig. 2](https://arxiv.org/pdf/1605.08637) report $a^4\chi=7.63(14)\,10^{-5}$ with an additive constant on $0.2\le x\le0.8$, versus $7.76(20)\,10^{-5}$ without fixing topology. [The related study, §3.3](https://arxiv.org/pdf/1610.00685) specifies two-flavour twisted mass QCD with a pion near 650 MeV, $16^3\times32$, 20,000 fields. Thin-slab deviations grow under smoothing. The interval is an empirical choice there.
* [JLQCD, Eqs. 4–5 and Fig. 2](https://arxiv.org/pdf/1712.05541) instead take a **linear** slope in the interior for $2+1$ Möbius domain-wall QCD. They subtract an ensemble mean density, average temporal origins, study reference times and see residual curvature at heavier masses. [The earlier density-correlator method, Eq. 2.5 and Fig. 3](https://arxiv.org/pdf/1411.1473) explicitly corrects a bias linked to global topology. [Finite-temperature SU(2), §4](https://arxiv.org/pdf/2403.10767) extrapolates subvolumes and varies fit ranges. Its fourth-cumulant comparison loses resolving power where the susceptibility appears stable.
* [Fodor et al., §§2–4, ref. 11](https://arxiv.org/pdf/2503.22243) use the fixed-sector parabola, with offset, for dynamical $2+1$ overlap thermodynamics at $N_t=8$. A spatial cut, aspect ratios 3, 4, 5, approximately 32–512 stochastic sources for the overlap density and flexibility in the volume extrapolation all enter. They report agreement after extrapolation with staggered susceptibility within larger errors, and a nontrivial size dependence. Sector recombination assumes Gaussian weights. They repeat it with a different susceptibility, which varies the width while keeping the assumed family.

## One discrete identity, valid even before the ensemble average

Take the real slice charges $u_i$ for $L$ periodic slices on one field. Use $Q=\sum_i u_i$, $z_i=u_i-Q/L$ and define

$$
C_r=\frac1L\sum_i z_i z_{i+r},\qquad
v_n=\frac1L\sum_i\left(\sum_{j=0}^{n-1}z_{i+j}\right)^2,\qquad x=n/L .
$$

Averaging over all origins gives $C_r=C_{L-r}$, $v_n=v_{L-n}$ and

$$
v_n=n C_0+2\sum_{r=1}^{n-1}(n-r)C_r,\qquad
v_{n+1}-2v_n+v_{n-1}=2C_n\quad(1\le n<L).
$$

The first equality counts ordered pairs in the slab. The second cancels all but the last lag. A shifted parabola $A x(1-x)+B$ therefore corresponds to $C_n=-A/L^2$ at every interior lag with both neighbours in the fit window. Conversely constant second difference gives a quadratic there, symmetric about the centre for a symmetric window with reflection symmetry. The offset need not describe either endpoint. A fit and a plateau from these same profiles have shared errors. Their agreement is not independent evidence for $A=\chi V_4$. A genuinely different correlator, smearing or set of modes can add information.

Subtracting $\bar Q/L$ for a common mean instead gives, **exactly per field**, $v_n+x^2(Q-\bar Q)^2$ because the centred slab has zero translation average. This accounts for how an ideal fixed-sector parabola can become a straight line after restoring ensemble fluctuations with variance $A$. Replacing a fluctuating total by its ensemble mean or rounding the total while leaving the density untouched changes the identity. With $Q_r$ in place of the true sum the extra term is $x^2(Q-Q_r)^2$.

For a physical interpretation, [Aoki, Fukaya, Hashimoto and Onogi, Eq. 39](https://arxiv.org/pdf/0707.0396) derive a long-distance density correlation at fixed $Q$ equal to $(Q^2/V_4-\chi-c_4/(2\chi V_4))/V_4$ up to their large-volume and decaying corrections. Integrating over two well-separated slices of volume $V_4/L$ and subtracting $Q^2/L^2$ gives a curvature amplitude $\chi V_4+c_4/(2\chi)$ at that order. This step needs the clustering, separation and expansion regime in that paper, including control of the integrated residual. The discrete identity needs none of them.

## An exact counterexample in the ideal gas

Consider independent Poisson counts $N_+,N_-$ with means $\mu/2$ and uniform independent point locations, unit charges and $\mu=\chi V_4$. Write $Q=N_+-N_-$, $N=N_++N_-$ and $p_k=P(Q=k)$. This joins existing results on [fixed-charge densities, §6](https://arxiv.org/pdf/hep-lat/0302005), [binomial subvolume placement, Eq. 3](https://arxiv.org/pdf/1703.02434) and the [Bessel sector law measured against quenched data, Eq. 3.3 and Fig. 3](https://arxiv.org/pdf/1911.10086). The latter comparison used 3,800 fields on $32^3\times6$ at $1.04T_c$. The model is a diagnostic. [The distinction between an ideal gas law and semiclassical rates](https://arxiv.org/pdf/2001.03383#page=11) is material.

At fixed counts the charge $q$ in fraction $x$ is the difference of two independent binomials, with mean $xQ$ and variance $Nx(1-x)$. Conditioning only on $Q=k$ thus gives a perfect parabola at **every** $\mu>0$,

$$
\mathbb E[(q-xk)^2\mid Q=k]=A_k x(1-x),\qquad
A_k=\mathbb E[N\mid Q=k]=\mu\,I'_{|k|}(\mu)/I_{|k|}(\mu),
$$

where $p_k=e^{-\mu} I_{|k|}(\mu)$. For example, differentiate the positive series $\sum_{r\ge0}(\mu/2)^{2r+|k|}/[r!(r+|k|)!]$ to bring down the total count. At small $\mu$ the sector-zero amplitude is $\mu^2/2+O(\mu^4)$, whereas $A_1=1+\mu^2/4+O(\mu^4)$. The desired amplitude is $\mu$. At large $\mu$ and fixed $k$ the leading result is $\mu-1/2+O(1/\mu)$, consistent with $c_4=-\chi$ in this gas. The small-volume error survives exact local traces, arbitrarily many translations, perfect sampling in one sector and zero fitting residual.

Even the entire second-moment curve in sector zero need not identify $\chi$. Replace unit charges by charges ±2 with total expected count $\lambda$. Then $A_0=4\lambda I_1(\lambda)/I_0(\lambda)$ while $\chi V_4=4\lambda$. For any sufficiently small unit-gas $\mu$, the continuous increasing function on the right gives an exact matching amplitude at $\lambda=\mu/2+O(\mu^3)$, with true variance about twice as large. Monotonicity follows by differentiating the conditional mean count with respect to log intensity, which gives its strictly positive conditional variance. This is a counterexample over point processes, not a proposed QCD sector law.

### A test that uses different information

For the unit gas, removing one positive or negative object in the Poisson sum gives $(A_k+k)p_k=\mu p_{k-1}$ and $(A_k-k)p_k=\mu p_{k+1}$. Thus for $k\ge0$,

$$
(A_k-k)(A_{k+1}+k+1)=\mu^2,\qquad
\frac{p_{k+1}}{p_k}=\sqrt{\frac{A_k-k}{A_{k+1}+k+1}} .
$$

Different adjacent-sector pairs must give the same product. Compare this prediction with independent sector ratios or with the next pair before trusting any inferred scale. It can be ill conditioned when subtracting nearly equal terms. A negative noisy estimate of $A_k-k$ is not a license to clip it and report a precise result. In particular $p_1/p_0\sim\mu/2$ versus the Gaussian prescription $\exp[-1/(2\mu)]$. Switching the width of a Gaussian alone cannot test that difference. This calculation establishes a failure mode, without attributing it to the ensembles of Fodor et al.

## Reusing a distributed measurement

The [SIMULATeQCD topology class](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/topology.cpp#L35-L57) has separate global and temporal-slice reductions. The [gradient-flow application](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/applications/main_gradientFlow.cpp#L549-L565) writes the slice vector with the flow time when requested. The [Hadrons flow-observable branch](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGauge/FlowObservables.hpp#L137-L147) shown here stores a total. A total alone cannot recover the profile. Respect [the discretization, cache and halo conditions](flow-observables.md). A temporal clover profile is not a spatial overlap-density measurement.

For the specified cut and estimator, reduce transverse partial sums into **one vector of length $L$ per field and flow time**. Prefix differences on a doubled cyclic vector give all origins in $O(L)$ per requested width. For many widths, one circular autocorrelation by a length-$L$ Fourier transform and a double sum of differences gives the whole curve in $O(L\log L)$ arithmetic. These routes use identical data with different numerical error and setup costs. There is no reason to repeat a four-dimensional inversion for each width. Keep streams and times separate for uncertainty analysis. If estimating nonlinear functions from noisy traces, use conditionally independent cross-products or an appropriate [unbiased product estimator](trace-estimation.md). Squaring a single noisy profile includes its noise covariance, which can itself have curvature.

The useful decision is whether missing information lies in the profile, in independent sampling within sectors or in relative sector weights. Additional GPUs doing translations of the same profile can only address the first cost. If existing profiles already resolve the curvature, the consequential comparison is across sectors, volumes, definitions or a method with mobile topology.
