# When more contractions cannot settle the spectrum

An accelerator campaign chooses which sources, sinks, separations and cross-correlations will be available. This can change which physical conclusions are possible even at fixed propagator accuracy. The Lanczos process here acts on **Euclidean transfer-matrix moments** made from correlators. [Dirac eigensolvers](krylov-and-eigenvectors.md) and the [Laplacian eigenmodes used for smearing](distillation.md) have different matrices, errors and hardware costs.

## Three distinct questions about noise

1. How dispersed is a correlator or its local effective mass at large time?
2. How dispersed is an energy statistic using **all** the moments up to that time?
3. How accurately can one identify a particular level or matrix element, including contamination and missing levels?

In [Wagman, Fig. 3 and accompanying text](https://arxiv.org/pdf/2406.20009), the bootstrap-median proton estimate at maximum iteration 47 is $aE=0.429(20)$, consistent with the high-statistics $0.4244(44)$. The quoted residual interval has endpoints $0.350(31)$ and $0.523(26)$. Earlier agreement than the tested fit prescription and bounded variance as more late points enter the estimator are useful results. The paper itself observes high correlations among large-order estimates and little sensitivity of these medians to the latest points.

[Ostmeyer, Sen & Urbach, Secs. 4–5](https://arxiv.org/pdf/2411.14981) see the dependence between successive estimates with a double bootstrap. They question the interpretation as a solution to signal degradation while finding a useful early energy estimate. [Chakraborty et al.](https://arxiv.org/pdf/2412.01900) treat spurious levels via density estimation and smoothing. They find improved reliability without substantial signal-to-noise improvement. An estimator could simply stop using late data and its variance would plateau. Thus the shape of this variance curve alone cannot establish additional information about levels at late times. Conversely that observation cannot disprove a reduction in bias at fixed statistics.

For a scalar moment sequence $C_t$, form $H_{ij}=C_{i+j}$ and $H'_{ij}=C_{i+j+1}$ for $0\le i,j<m$. A nonsingular change of left and right Krylov bases transforms this pencil to $(L H' R,L H R)$. Its generalized eigenvalues are unchanged. This explains the scalar Prony/Lanczos equivalence with aligned moments, nonsingular transformations and no divergent filtering or breakdown. Finite-precision stability, mode cuts, bootstrap assignment and regularization remain choices. In the matrix case, preserving each full operator block inside the moment pencil retains cross-operator information. Diagonalizing a correlator matrix first and then applying a scalar procedure to its principal correlators can give a different result. See [Hackett & Wagman, Appendix G, Fig. 35](https://arxiv.org/pdf/2412.04444) for a direct comparison on a $2\times2$ proton matrix even without filtering.

Further alternatives change the estimation problem. [Truncated Hankel correlators](https://arxiv.org/pdf/2510.15500) approximate a larger weighted data matrix by spectral truncation before Prony analysis. [Tsuji, Hashimoto & Kellermann](https://arxiv.org/pdf/2511.05058) extrapolate ground-state quantities after SVD truncation toward zero eigenvalue variance, with mock, $K$ and $D_s$ examples. The extrapolation law, rank choice and state identity require scrutiny in a new channel. An eigenstate of zero variance can be excited.

## A residual can be exact and still identify the wrong target

For a normalized trial vector $v$, Hermitian transfer matrix $T$ and Rayleigh value $\theta$, the spectral expansion gives

$$\lVert (T-\theta)v\rVert^2=\sum_j |c_j|^2(\lambda_j-\theta)^2\ \ge\ \min_j|\lambda_j-\theta|^2.$$

Thus **some** eigenvalue lies within the residual norm. For positive eigenvalues use the monotone decreasing map $-\log(\lambda)/a$ with endpoint order reversed, allowing an unbounded upper energy if the lower interval endpoint reaches zero. This elementary derivation assumes exact Hermitian data. Oblique constructions and uncertain measured moments need their own residual and statistical treatment.

Consider $T=\operatorname{diag}(\lambda_0,\lambda_1)$ with $1>\lambda_0>\lambda_1>0$ and $v=(\sqrt{\epsilon},\sqrt{1-\epsilon})$. Every moment is $C_t=(1-\epsilon)\lambda_1^t+\epsilon\lambda_0^t$. At zero overlap with the ground state, any number of moments yields only the second level with zero residual. For nonzero overlap, a one-step Rayleigh estimate has residual $\sqrt{\epsilon(1-\epsilon)}(\lambda_0-\lambda_1)$ and stays near the second level for small $\epsilon$. All moments through $t_{\max}$ deviate relatively from the single exponential $\lambda_1^t$ by at most

$$\epsilon\left[(\lambda_0/\lambda_1)^{t_{\max}}-1\right].$$

For fixed eigenvalues and finite time this can be made smaller than any positive error tolerance. Equivalently, for a fixed positive definite covariance the data-space Mahalanobis distance vanishes linearly with $\epsilon$. This is a conditioning example. Exact higher moments at nonzero overlap can distinguish the spectra in exact arithmetic. The example does not assert that any given ensemble realizes the small overlap.

## How large is the ambiguity in an actual campaign?

The disagreement about heavy-pion two-nucleon binding illustrates the stakes. Compare [Green's overview](https://arxiv.org/pdf/2502.15546), [the HAL QCD perspective](https://arxiv.org/pdf/2502.20671) and [Morningstar on finite-volume spectra and scattering](https://arxiv.org/pdf/2504.01950). Early asymmetric plateaux, variational energy extraction and an interaction derived from spatial wave functions control different systematics. A finite-volume energy below twice the nucleon mass alone is insufficient to diagnose an infinite-volume bound-state pole. Potential truncation, the map from levels to amplitudes and the analytic continuation require their own controls.

[Detmold et al., Table I and Fig. 2](https://arxiv.org/pdf/2601.22273) use about $2.12\times10^7$ sparsened propagators on 16,368 configurations at $m_\pi\sim800$ MeV. These are a selection of their large-order estimates in lattice units. Gap columns are **lower** gap-bound widths and both types of widths are reported at 68% confidence. They are different from standard errors.

| Channel and operator dimension | Energy | Statistical uncertainty | Gap width | Residual width |
|---|---:|---:|---:|---:|
| $N$, scalar | 1.20349 | 0.00018 | 0.00027 | 0.0078 |
| $NN$, $I=1$, scalar | 2.40311 | 0.00043 | 0.0029 | 0.013 |
| $NN$, $I=1$, 3 | 2.40252 | 0.00041 | 0.0021 | 0.017 |
| $NN$, $I=0$, 10 | 2.40094 | 0.00041 | 0.0025 | 0.026 |

For the two $I=1$ rows enlarging the basis is accompanied by a smaller gap width and a **larger** residual width. The assumed first omitted energy and the type of gap bound also change. Ratios of those columns cannot isolate the effect of hardware, basis size or extra statistics. The tighter constraints use an explicit spectral assumption involving the omitted levels. The authors can constrain scattering under those assumptions and still leave the existence of a bound state unresolved. The [long companion, especially Secs. XI–XII](https://arxiv.org/pdf/2601.22272) gives adversarial spectra and discusses how small gaps can arise. These are two reports from one investigation.

The [associated data record](https://zenodo.org/records/20433639) describes per-configuration HDF5 correlator matrices in both temporal directions and a separate 327-block release. The blocked filename indicates 16,350 entries, consistent with $327\times50$. Check the retained subset before equating the two sample definitions. The metadata establish the opportunity to compare analyses on common data. No reanalysis is inferred here.

## Consequence for GPU scheduling

* For an already measured two-point matrix, competing filters, bounds and level assignments may be evaluated without new Dirac solves. Retain cross-correlations and configuration labels needed for resampling. Averages over devices alone can destroy this option.
* With sequential sources for three-point functions the cost changes. [Block Lanczos, Sec. VII](https://arxiv.org/pdf/2412.04444) needs regularly spaced early sink times often absent from campaigns using a few later sinks. It also reports excited-state misidentifications when matching resamples. Compare the complete set of additional sequential inversions with [reusable perambulators](distillation-code.md) and contraction/storage costs before attributing a savings to the analysis.
* If competing physical interpretations already fit the available data, identify a discriminating operator, volume, time window or dynamical assumption. In the example above increasing the number of identical sources cannot recover a state at zero overlap. If the overlap is small but nonzero the choice depends on attainable **joint** precision and the cost of changing the basis. Neither an automatic preference for more sources nor an automatic preference for larger bases follows.
