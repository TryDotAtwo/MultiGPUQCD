# Regularization, posterior variance and the scan in LSDensities

[Spectral span](spectral-span.md) · [Inclusive charm](inclusive-charm.md) · [Inclusive bottom](inclusive-bottom.md) · [Hadronic cross section](smeared-ratio.md)

This comparison concerns analysis of Euclidean data once available. The [published code statement of Del Debbio et al.](https://link.springer.com/article/10.1140/epjc/s10052-025-13885-9) identifies LSDensities. The [source snapshot](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/README.md#L1-L14) also covers later methods. No publication run is identified here with that revision.

## Where estimates coincide

[Hansen, Lupo and Tantalo](https://arxiv.org/pdf/1903.06476) specify a target smearing and trade reconstruction accuracy against statistical error. Take real data $C$ with noise covariance $B$, Euclidean kernels $b_t(E)$, and target $G(E)$ on the chosen support. Let $S_{ij}=\langle b_i,b_j\rangle$, $f_i=\langle b_i,G\rangle$ and $A_0=\langle G,G\rangle$ with inner product weighted by $e^{\alpha E}$. In the unconstrained quadratic formulation the minimizer of

$$
\|G-b^T g\|^2+r g^T B g
$$

is $g=(S+rB)^{-1}f$ for $r>0$ and an invertible matrix. This fixes the effective coefficient $r$ of the covariance. A parameter named $\lambda$ can have additional normalization factors.

[Del Debbio et al., Eqs. (44)–(49)](https://link.springer.com/article/10.1140/epjc/s10052-025-13885-9#Equ44) put a Gaussian prior on the spectrum. With zero prior mean, covariance $e^{\alpha E}\delta(E-E')/r$ and independent Gaussian measurement noise, the smeared observable and data have joint covariance

$$
\begin{pmatrix}
 A_0/r & f^T/r\\
 f/r & S/r+B
\end{pmatrix}.
$$

Conditioning gives the same central value $g^TC$. Three different uncertainties occur.

* The noise variance of the linear estimate **at fixed coefficients** is $g^T B g$.
* The conditional posterior variance under this prior is $V=(A_0-f^Tg)/r$. Using the normal equation, $V=g^T B g+\|G-b^T g\|^2/r$. In particular $V\ge g^TB g$. This comparison requires the same $r$.
* Neither formula includes variability caused by choosing a different regulator on a different sample. A reconstruction bias for a fixed true spectrum additionally depends on its overlap with the residual kernel.

### A sign and a normalization that matter

The [journal text, Eqs. (47), (49)–(50)](https://link.springer.com/article/10.1140/epjc/s10052-025-13885-9#Equ49) and [preprint, p. 12](https://arxiv.org/pdf/2409.04413#page=12) display $G(b^Tg-G)$ in Eq. (50). Under the covariance in Eqs. (44)–(47) that integral with weight $e^{\alpha E}/r$ is **$-V$**. A scalar variance needs the opposite sign. Also the first term of Eq. (49) shows the exponential evaluated at the target energy $\omega$, whereas Eqs. (45) and (47) put it at integration energy $E$. Setting $\alpha=0$ removes that second ambiguity and leaves the sign check intact.

The [HLT path](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L193-L236) constructs $r=\lambda A_0/(B_{\rm norm}/\omega^2)$ and inverts $S+rB$. Its [coefficient vector](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/transform.py#L6-L25) and [contraction](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/transform.py#L69-L90) use the same $f$. For the full-normalization Gaussian see the [Gram matrix and integral](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/core.py#L7-L74), [factor in the dispatch](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/core.py#L228-L239) and [squared norm](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/core.py#L292-L317). The code reports a Bayesian standard error $\sqrt{|A_0-f^Tg|/(2r)}$. Its [negative log likelihood](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L252-L263) uses data covariance $S/r+B$. Reading the inputs as the real covariances above, the returned squared error is half the Schur complement when it is nonnegative. No extra half follows from that real joint covariance. The absolute value can also conceal a negative residual from numerical cancellation. This observation is specific to this code and normalization. The [other Gaussian-process wrapper](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/gaussian_process.py#L264-L280) uses a different prior diagonal and explicitly limits the kernel.

## The regulator is selected twice

[The published comparison, §§5–7](https://link.springer.com/article/10.1140/epjc/s10052-025-13885-9#Sec6) tests more than a thousand synthetic problems at $E/m_\pi=5.7$, $t_{\max}=32$, Gaussian widths $2m_\pi$ and $m_\pi$, with noise drawn using a measured vector-current covariance. In those tests the stability-plateau method gives a narrower distribution of raw central-value deviations than likelihood selection. It can simultaneously return more conservative intervals because it selects smaller regulators. The narrower target reduces the fraction within one reported standard deviation. This is consistent with the fixed-$r$ calculation above. It establishes no uniform ranking across targets or covariances.

In the public source the [plateau test](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L390-L475) compares error intervals across neighboring and flagged values, checks [secondary norm channels](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/stability_analysis.py#L153-L183) and imposes a relative kernel-distance cutoff. The likelihood minimum is updated **before** rejection by the plateau filters. It is the best visited primary-channel likelihood. The loop terminates using the plateau count or a lower limit on the parameter. There is no guarantee of having bracketed the likelihood minimum. The [reported systematic](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L533-L558) uses half the change on multiplying the selected $\lambda$ by a configurable factor, separately for both methods.

| Public entry point | Motion in the stored parameter | Consequence |
|---|---|---|
| [Shared parameter defaults](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/stability_analysis.py#L21-L70) with [HLT scan](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L298-L351) and [update](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L473-L505) | Start at 50. Divide by 0.5 at each step. | $50,100,200,\ldots$ move away from the lower limit. The scan cap counts consecutive acceptable comparisons, resetting on rejection. It is not a maximum iteration count. There is no lower-limit termination guarantee with those defaults. |
| [Shipped synthetic HLT example](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/examples/run_hlt_wnoise.py#L86-L108) | Start at $10^4$, divide by 2, floor $10^{-5}$. The compatibility factor is 0.3. | A decreasing scan. It does not exercise the preceding default direction. |
| [Gaussian-process scan](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/gaussian_process.py#L340-L392) and [step adjustment](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/gaussian_process.py#L509-L544) | Subtract the step, with resizing after a nonpositive proposal. | The same numeric step does not specify the same scan. |

In particular, passage through [the HLT result assignment](https://github.com/LupoA/lsdensities/blob/718985081db94c39a3f68b22e93bdb82b2281805/src/lsdensities/inverse_problem_solvers/hlt_stability.py#L494-L519) is possible on reaching the floor without the full required sequence. A result field alone is insufficient evidence of an established plateau. The alternative kernel and regulator choices here govern inferred observables. None of the quoted tests estimates GPU time saved by a runtime tuning policy.
