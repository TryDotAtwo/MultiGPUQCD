# Which frequency and time limit defines a strong sphaleron rate with quarks?

[Review](README.md) · [Euclidean rates](sphaleron-rate.md) · [Classical matching](classical-rate.md) · [Resolution](thermal-resolution.md)

A short-time transition intensity, a long-time diffusion coefficient with feedback, and relaxation of an initial axial imbalance need not be equal. There is a direct constraint on the second quantity, before attempting any numerical inversion.

## An integrated Ward identity

Assume equilibrium on a spatial torus of volume $V$ without external chiral sources or flux through the boundary. Use a common regulated and renormalized operator prescription, including contact terms, for the anomalous axial identity for each dynamical flavor $f$. Choose the sign of the topological density and the phase of the pseudoscalar so that
$$
\Delta Q_{5f}(t)=2[X(t)+Y_f(t)],\qquad
X(t)=\int_0^t ds\int_V d^3x\,q,\qquad
Y_f(t)=m_f\int_0^t ds\int_V d^3x\,P_f .
$$
Compare [Moore and Tassler, Eq. (2.2)](https://arxiv.org/pdf/1011.1167#page=4), with the corresponding sign convention. The same sign choice must be used in mixed products. Work with centered variables and the positive norm $\|Z\|_2^2=\langle Z^\dagger Z\rangle$. For Hermitian observables use the real, symmetrized inner product in the covariance. Suppose $\operatorname{Var}(Q_{5f})/V\le K_f$ uniformly over the volumes being considered. Then, by stationarity and the triangle inequality,
$$
\frac{\|X+Y_f\|_2}{\sqrt{Vt}}\le\sqrt{K_f/t},\qquad
\left|\frac{\|X\|_2}{\sqrt{Vt}}-\frac{\|Y_f\|_2}{\sqrt{Vt}}\right|
\le\sqrt{K_f/t}.
$$
This is a finite-window bound. In a continuum statement the regulated identity and finiteness assumptions must survive the specified limiting procedure. It does not follow by applying an ordinary derivative to a noisy time-ordered Euclidean correlator at its contact point.

* With **one exactly massless dynamical flavor**, $Y_f=0$. The strictly long-time quantity $\langle X^2\rangle/(Vt)$ then tends to zero under these hypotheses, even if some other flavors have mass. This does not apply to quenched fields with a massless valence probe.
* For massive flavors, if $\langle X^2\rangle/(Vt)$ has a finite limit $\Gamma_\infty$, the matrix of covariances of $(X,Y_1,\ldots,Y_{N_f})$ divided by $Vt$ has limit $\Gamma_\infty\, v v^t$ with $v=(1,-1,\ldots,-1)$. Indeed $Y_f=-X+E_f$ with $\|E_f\|_2/\sqrt{Vt}=O(t^{-1/2})$. All error terms vanish by Cauchy–Schwarz. This is a rank-at-most-one statement about the **leading growth**, including cross-flavor products, not a statement about the complete spectrum. Dropping disconnected contractions without establishing their cancellation can destroy it.
* A finite quark mass by itself gives no numerical upper limit proportional to $m_f^2$ uniform in that mass. One would also need a uniform bound on integrated pseudoscalar fluctuations. Explicit symmetry breaking in the lattice regulator, a background electromagnetic anomaly, an open boundary flux or a different topological operator must appear in the identity before using the test.


## Why a nonzero transition intensity is consistent with this result

If the zero-spatial-momentum symmetrized spectral density per volume is continuous at zero and the time correlations are integrable in the prescribed regularization, the triangular time average for $\langle X^2\rangle/(Vt)$ converges to that zero-frequency value. Integrating over a different time window need not give the same result. [Moore and Tassler, discussion of Eq. (2.9)](https://arxiv.org/pdf/1011.1167#page=5) explicitly cut the time integral after microscopic evolution but before axial relaxation. At weak coupling they contrast scales of order $1/(\alpha_s^2T)$ and $1/(\alpha_s^5T)$ and question their separation near 200 MeV. [The analysis with an anomalous current, Eqs. (3.9)–(3.11)](https://arxiv.org/pdf/1804.09942#page=10) likewise finds a vanishing strict limit for a finite relaxation pole and discusses an intermediate definition or the theory with the feedback turned off. [An application to chiral magnetic transport](https://arxiv.org/pdf/2012.13784#page=7) finds substantial differences between relaxation estimates from weak-coupling extrapolation and a strongly coupled supersymmetric model.

For illustration, in the massless case let the summed axial charge be stationary with covariance $V\chi_5 T\exp(-|t|/\tau_A)$, and $\Delta Q_5=2N_f X$. Then
$$
\frac{\langle X^2\rangle}{Vt}=
\frac{2\chi_5 T}{(2N_f)^2}\frac{1-e^{-t/\tau_A}}{t}.
$$
For times long enough for the model but short compared with $\tau_A$, this is approximately $2\chi_5 T/[(2N_f)^2\tau_A]$. It tends to zero at long times. The corresponding symmetrized power of the derivative divided by $(2N_f)^2 V$ is the short-window coefficient times $\omega^2/(\omega^2+\tau_A^{-2})$. A kernel averaging well beyond the narrow relaxation feature can return a sizable value. This illustrative stationary process is not a determination of $\tau_A$ in QCD.

## What comparisons survive

[The physical-mass lattice result](https://arxiv.org/pdf/2308.01287#page=3) involves nonzero quark masses and a finite spectral resolution. A vanishing result under an exactly massless hypothesis cannot refute those numbers. The [soft-axion analysis, Appendix A](https://arxiv.org/pdf/2601.08221#page=30) includes other chirality-changing processes and cosmological expansion in an effective stationary response. Its friction factor can stay finite when the Yukawa rate tends to zero at nonzero expansion rate. Such a system lacks the closed equilibrium assumptions above.

For a numerical comparison retain the fermion content, anomaly normalization, time or frequency window, boundary fluxes and the order of the mass, volume and frequency limits. The integrated identity can make a mixed-channel calculation more diagnostic than extending a single correlator to finer numerical precision. It does not make a Euclidean Monte Carlo time series a dynamical trajectory. A lightlike rate at $\omega=|\mathbf p|>0$ has a different kinematic limit again.
