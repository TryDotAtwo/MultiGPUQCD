# Different analysis choices behind the HLT label

[Regularization and the posterior](spectral-regularization.md) · [Eigenspace truncation](spectral-truncation.md) · [Inclusive charm](inclusive-charm.md)

Both [rmsd](https://github.com/mrlhansen/rmsd/blob/f5328eaad353164f5423f4c2c33c526445c97c67/README.md#L1-L18) and [pyspec](https://github.com/laudid46/pyspec/blob/1a63daa60123b0b09ce8ddd8df501f557519a6eb/README.md#L42-L53) refer to [Hansen, Lupo and Tantalo](https://arxiv.org/pdf/1903.06476). The shared objective is an estimate of a **specified smear** of a spectral density from a finite noisy Euclidean correlator. The following comparison concerns the linked public entry points. It has no dependency on a claim that either package produced a particular lattice result.

## Data and selection

| Question | rmsd | pyspec |
|---|---|---|
| What is resampled or supplied? | [Whole rows of time data](https://github.com/mrlhansen/rmsd/blob/f5328eaad353164f5423f4c2c33c526445c97c67/realcorr.c#L80-L113) are bootstrapped. The regularization matrix uses diagonal sample variances scaled by $C(0)^2$, with no further division by the number of measurements in that construction. | [A mean and covariance](https://github.com/laudid46/pyspec/blob/1a63daa60123b0b09ce8ddd8df501f557519a6eb/src/pyspec/reconstruction.py#L63-L105) enter the reconstruction. A time block is selected and the covariance scaled using the supplied normalization. Off-diagonal entries can enter the solve. |
| What is solved? | [LU and substitutions](https://github.com/mrlhansen/rmsd/blob/f5328eaad353164f5423f4c2c33c526445c97c67/corefcts.c#L396-L439), with a normalization option. | [LU with reuse](https://github.com/laudid46/pyspec/blob/1a63daa60123b0b09ce8ddd8df501f557519a6eb/src/pyspec/reconstruction.py#L182-L224) for $(1-\lambda)A+\lambda\,\mathrm{Cov}$ and an additional small system for constraints. The unconstrained solution can be reused. |
| Who picks the regulator? | [The caller](https://github.com/mrlhansen/rmsd/blob/f5328eaad353164f5423f4c2c33c526445c97c67/realcorr.c#L382-L410), default 0.05. A [separate scan](https://github.com/mrlhansen/rmsd/blob/f5328eaad353164f5423f4c2c33c526445c97c67/realcorr.c#L277-L301) writes diagnostics in steps of 0.001 up to about 0.5. | [With tuning enabled](https://github.com/laudid46/pyspec/blob/1a63daa60123b0b09ce8ddd8df501f557519a6eb/src/pyspec/reconstruction.py#L350-L484), the code explores regulator and constraint options. It uses the slope of the reconstructed quantity against $\log_{10}(A/A_0)$ to identify a wide plateau, then [tests compatibility and resolves the selected case](https://github.com/laudid46/pyspec/blob/1a63daa60123b0b09ce8ddd8df501f557519a6eb/src/pyspec/reconstruction.py#L500-L639). Incompatibility can select the right edge. |
| What is the reported error? | [At each energy](https://github.com/mrlhansen/rmsd/blob/f5328eaad353164f5423f4c2c33c526445c97c67/realcorr.c#L194-L261) the dispersion of bootstrap solutions supplies the statistical part. A factor 0.6827 multiplies a mean absolute correction based on the relative kernel mismatch at the reference point. The components are combined in quadrature. | Propagated statistical error $\sqrt{g^T\mathrm{Cov}\,g}$ at selected coefficients. The returned error in this path has no separate term corresponding to the rmsd mismatch prescription. |
| Where does precision change? | MPFR for high-precision operations. Summary statistics use double precision. | The solve uses mpmath. Plateau diagnostics and shape-preserving cubic interpolation pass through floating-point arrays. |

## Why matching a scan parameter does not reproduce an uncertainty

A diagonal penalty for choosing coefficients can coexist with **correlated** bootstrap errors. Drawing an entire row preserves within-row correlations even when the regularizer discards off-diagonal entries. Conversely a full matrix in each solution need not imply a correlated comparison between two solutions.

For the same data $C$ and two fixed vectors $g_i,g_j$, define $y_i=g_i^TC$ and $\Sigma=\mathrm{Cov}(C)$. Then

$$
\mathrm{Var}(y_i-y_j)=(g_i-g_j)^T\Sigma(g_i-g_j)
=\sigma_i^2+\sigma_j^2-2g_i^T\Sigma g_j.
$$

The [pyspec comparison](https://github.com/laudid46/pyspec/blob/1a63daa60123b0b09ce8ddd8df501f557519a6eb/src/pyspec/reconstruction.py#L500-L639) scales a difference by $\sqrt{\sigma_i^2+\sigma_j^2}$. If the omitted cross term is positive, this makes a given difference easier to accept than division by the standard deviation of that difference. Negative correlation reverses the effect. The expression is a compatibility convention. Even the full fixed-vector variance would not describe all of the uncertainty from searching the same observations for a plateau.

The relative scale of the Gram and covariance terms, any constraints, the treatment of the time origin and the input covariance convention all affect comparisons at equal numeric $\lambda$. Neither the mismatch factor nor the selected width of a plateau by itself gives a coverage probability. The [mock comparisons in LSDensities](spectral-regularization.md) apply to the procedures tested there. The two paths above supply no matched measurement of campaign time, distributed execution of these scans, or participation of GPUs used to generate correlators.
