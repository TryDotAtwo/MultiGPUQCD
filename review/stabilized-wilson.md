# Stabilized Wilson fermions from SMD stability to physics ensembles

[Review](README.md) · [Master fields](statistics-and-master-fields.md) · [Determinant signs](sign-projection.md) · [Clover accuracy](grid-clover-radius.md) · [Clover force](grid-clover-force.md)

## What the exponential buys

[Francis, Fritzsch, Lüscher and Rago, §§2–5](https://arxiv.org/pdf/1911.04533#page=3) replace the diagonal Wilson block $M I+C$ by $M\exp(C/M)$ in the bulk, with $M=4+m_0>0$ and the Hermitian traceless Pauli term $C$. This agrees through the linear term and changes the lattice theory at finite spacing. Improvement coefficients, masses and scale must be appropriate to that theory. Boundary counterterms require separate treatment.

For $\|C/M\|_2\le R$ its eigenvalues lie in $[M e^{-R},M e^R]$. Its determinant is $M^d$ for a block of dimension $d$. The even–odd diagonal determinant then drops out of the **gauge derivative**. The full Schur complement still couples sites. Neither the positivity of this diagonal part nor a good norm of its inverse ensures the sign of a single-flavour determinant or rapid global mixing.

The stabilization programme also uses short stochastic molecular dynamics (SMD) updates, accurate global sums and uniform-norm stopping in force computations. Treat these as distinct changes. In large volume a relative two-norm residual can hide a bad local solve. A uniform-norm test has different collective and reduction costs.

## A comparison with a conventional operator

[Tables 1, 2 and 4, §§6.3–6.5](https://arxiv.org/pdf/1911.04533#page=17) describe openQCD, periodic gauge fields with antiperiodic temporal quarks, SMD friction 0.3, update length 0.31, a nested fourth-order integrator, and a spike criterion $|\Delta H|>1$.

| Run | Block | $N_s^3\times N_t$ | $a$ fm | $m_\pi$ MeV | Outer steps | Acceptance | Spikes % | Plaquette $\tau_{\rm int}$ in MD time |
|---|---|---|---:|---:|---:|---:|---:|---:|
| A1 | Exponential | $32^3\times96$ | 0.094 | 408 | 2 | 0.975 | 0.19(10) | 7.6(1.6) |
| X1 | Linear | $32^3\times96$ | 0.095 | 408 | 3 | 0.996 | 0.22(5) | >30 |
| B1 | Exponential | $48^3\times96$ | 0.064 | 409 | 2 | 0.988 | 0 observed | 3.5(4) |

A1 and X1 each cover 10,000 post-thermalization updates, B1 covers 24,000. Comparable coarse spike rates required a finer integration step in X1. Ranking by acceptance alone would favour X1 despite its additional steps and longer plaquette correlation. The couplings and actions differ, even at matched approximate mass and spacing. The authors discuss large plaquette fluctuations at this coarse spacing and the weakening of the effect at finer spacing. There is no paired conventional B1 in this table. Zero observed spikes is a finite observation.

For equal numbers of effectively independent plaquette samples, the required simulation lengths scale with $\tau_{\rm int}$. Using the central A1 value and X1 lower entry, A1 could cost nearly four times as much per MD unit and still be competitive on that **proxy**. For equal error in an observable the variance multiplies the autocorrelation time as well. For a baryon mass or topology neither the relevant variance nor the relevant autocorrelation follows from the plaquette. The runs do not measure GPU speedup.

## Follow-up evidence and its limits

* [OpenLat's description of the workflow](https://openlat1.gitlab.io/) distinguishes openQCD 2.0 generation from measurement codes including Chroma. Its historical status diagram is dated June 2021. Later production claims need their own evidence.
* [Pederiva et al., Table 1 and Fig. 5](https://arxiv.org/pdf/2212.11048#page=3) report a spectroscopy benchmark at the flavour-symmetric point, $m_\pi\simeq m_K\simeq412$ MeV. Five ensembles span four spacings from 0.12 to 0.064 fm, with two spatial volumes at 0.094 fm, 500–1,200 configurations per ensemble and 100 stochastic sources per configuration. The paper warns of dependence between configurations. Its small cutoff effects and extrapolated proton and $\Omega$ masses refer to this mass trajectory.
* [Francis et al., §§2–4 and Fig. 2](https://arxiv.org/pdf/2312.11298#page=4) report a tuning policy using 100 times an estimate of the topological autocorrelation in MD units. The policy records their diagnostic choice. In the inspected subset, spectral flow on the 0.094 fm ensembles at about 412 and 300 MeV reveals no problematic signs. [The conventional Wilson observations](sign-projection.md) motivate looking for crossings. A subset without a crossing cannot certify the remaining determinants.
* [Their lighter tuning point](https://arxiv.org/pdf/2312.11298#page=6), $m_\pi L=4.6$, yielded roughly 131 MeV for the pion and 480 MeV for the kaon on 20 independent configurations. Keeping the trace of the mass matrix fixed left a kaon mismatch. [The 2024 update](https://conference.ippp.dur.ac.uk/event/1265/contributions/7638/) reports high statistics near 300 MeV at four spacings and describes results at 200 MeV and below as preliminary. These sources do not establish public release of a fully tuned physical-point ensemble.
* [The charm study, §§3–5 and Fig. 6](https://arxiv.org/pdf/2401.05885#page=6) compares tuning to $(2m_D+m_{D_s})/3$ and $m_{\eta_c}$ on symmetric-sea ensembles. Preliminary $\eta_c$ and $J/\psi$ extrapolations show small discretization effects, with finer spacing, higher statistics and light-line tuning still desirable. A physical valence reference does not retune the sea.
* [The pion moment analysis, Table I and §V](https://arxiv.org/pdf/2510.26738#page=5) uses 838, 700, 400 and 500 configurations at the four spacings with $m_\pi\simeq411$ MeV. Its limitation on a joint covariance fit illustrates a measurement bottleneck even where gauge generation succeeded.

**Implication.** The best-supported advantage here concerns diagonal invertibility and a particular stability comparison. A complete assessment would use the same continuum target and errors, include tuning and correlation time, and distinguish an implementation of the operator, its force and a distributed trajectory. No evidence in this set converts a reduction in force spikes to a universal speed factor.
