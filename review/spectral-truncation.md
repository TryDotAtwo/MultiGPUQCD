# Which eigenmodes entered a smeared observable?

[Regularization](spectral-regularization.md) · [Spectral span](spectral-span.md) · [Inclusive bottom](inclusive-bottom.md)

## A finite sum and a statistical stopping rule

[Lupo and Tantalo, Eqs. (10)–(17)](https://arxiv.org/pdf/2605.14652v2) diagonalize the Gram matrix $A$ of the Euclidean kernels in the chosen norm. Write its orthonormal eigenvectors as $u_k$ in descending order of eigenvalue $a_k$, the overlaps with the target as $f$, and the correlator as $C$. For a nonsingular matrix the unregularized result is

$$
f^T A^{-1} C = \sum_k (u_k^T f)(u_k^T C)/a_k.
$$

A mode matters through both overlaps. A small eigenvalue alone indicates neither the size nor the statistical significance of its contribution. In [Eqs. (41)–(43)](https://arxiv.org/pdf/2605.14652v2#page=9) the accepted sum includes its last tested mode. All the last $n_{\rm stop}$ contributions must be individually compatible with zero, $|\text{term}_k|\le\Delta_k$. This is a **consecutive** test. There is no bound in this condition on a later contribution or on the signed sum of the tail.

### What the closure test can distinguish

[Figures 7–14](https://arxiv.org/pdf/2605.14652v2#page=10) concern over a thousand synthetic problems with vector-current lattice noise covariance, $N=64$, $\omega=0.77$ GeV and a Gaussian width of $0.27$ GeV. The synthetic spectra can change sign. The noise donor and the model for the signal play different roles.

| Treatment | Finding in those tests | Limitation |
|---|---|---|
| Eigenspace truncation at one compatible term | Can miss the exact smeared value by several reported standard deviations | A single small projection need not mark the end of the signal |
| Two such terms | About 95% within one reported statistical standard deviation | Conservative on this ensemble of problems |
| Three | Almost all compatible | The two-axis plots in Fig. 10 attribute much of the gain in compatibility to larger errors |
| Stability analysis across $\alpha=0,1,1.99$ | Nearly 87% within one statistical standard deviation and generally smaller quoted errors | Same mock inputs, different regularization and error distribution |

The authors propose averaging the two estimates, using two consecutive terms for the eigenspace estimate, and adding a systematic from their discrepancy modulated by an error function. The caption of Fig. 13 defines separate numerators for the two methods, even after adding this systematic. A pull histogram for either constituent does not give coverage of the **average** in Eq. (44). Its statistical variance involves their covariance. Bias common to both also drops out of their difference. [The inclusive bottom study, §V, footnote 7](https://arxiv.org/pdf/2607.01116) mentions this line of work as a further possibility. Its quoted rate does not test the new prescription.

## What the public source counts

At the inspected LSDensities revision, [the example arguments](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/examples/run_ea_wnoise.py#L32-L46) describe two consecutive compatible modes. The [stopping function](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_eigenspace.py#L263-L276) increments a counter on each success and never resets it on failure. It also uses strict inequality. For positive errors the following sequence isolates the counter difference without an equality case.

| One-based index | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Absolute contribution divided by its error | 0.5 | 2 | 0.5 | 0.5 |
| Successful tests so far | 1 | 1 | 2 | 3 |
| Length of current run | 1 | 0 | 1 | 2 |

With the parameter set to two, the source retains three terms and Eq. (42) requires four. If the counter never reaches its target the code warns and includes every term. This is a control-flow example. It does not identify which revision generated the paper's figures or imply a measured change in coverage.

There is a second, independent distinction. The [example construction](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/examples/run_ea_wnoise.py#L80-L99) uses inverse Cholesky whitening, norm channels $0,1.99,0.5$ and a default eigenvalue shift of $10^{-9}$. The [preparation](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_eigenspace.py#L181-L188) and [diagonalization](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_eigenspace.py#L60-L86) form $H=WAW^T$, with $W$ either inverse Cholesky or identity. The [sample projection](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_eigenspace.py#L190-L242) uses $Wf$, $WC$, and denominators $a_k(H)+\lambda$.

* In exact arithmetic, with invertible $W$, a complete basis and zero shift, $W^T(WAW^T)^{-1}W=A^{-1}$. A full-sum comparison cannot distinguish these basis choices.
* With a shift and every mode retained, the inverse in the original basis is $(A+\lambda W^{-1}W^{-T})^{-1}$. With only some modes retained, the ordering and overlaps also matter. Whitening can change the partial sum even at zero shift.
* The [statistical helper](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/utils/stat_utils.py#L9-L27) returns the sample standard deviation with denominator $n-1$ for the flag used here. The cumulative error comes from the accumulated samples, retaining correlations between modes at a **fixed** endpoint. The [driver](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_eigenspace.py#L278-L320) selects one endpoint per energy and norm channel from those samples. It does not reselect the endpoint separately within every replica or compute the joint average of Eq. (44). The [stored effective coefficients](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_eigenspace.py#L244-L261) describe the selected linear functional, conditional on that decision.

These observations concern analysis of a time series. They do not measure a speedup in producing it or establish general calibration of a stopping rule.
