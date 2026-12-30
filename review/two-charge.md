# From two determinant tables to baryon and strangeness sectors

[Review](README.md) · [Center averaging](center-orbits.md) · [Alias bounds](replica-alias.md) · [Combining ensembles](orbit-bridges.md)

For the canonical study, the formulas for the angle tables here refer to [arXiv v1](https://arxiv.org/abs/2604.14117v1). See the [version comparison](replica-derivatives.md) before using the journal notation.

[Adam et al., Eqs. (32)–(37)](https://arxiv.org/html/2604.14117v1) tabulate two one-dimensional functions per field. Their reported thermodynamics projects baryon number at $\varphi_S=0$. That sums over strangeness sectors. It does not select net strangeness zero or tune a chemical potential to zero **mean** strangeness. The paper leaves the joint projection open.

[Bellwied et al., Eq. (9), Table I and Secs. III–IV](https://arxiv.org/pdf/2102.06625) provide a contrasting two-angle calculation. They simulate imaginary baryon and strangeness chemical potentials at 145, 150, 155 and 160 MeV with $N_t=8,10,12$ and $LT$ near 3. The reported 144 points include the origin. Nonzero points have individual RHMC streams, measuring every fifth configuration. They constrain Fourier coefficients of the **pressure** via fluctuation observables. The authors describe continuum estimates given remaining taste effects. The text next to Table I gives $j=0,\ldots,9$ alongside $9\times16=144$ and 143 nonzero pairs. Those inclusive bounds give ten values, so the exact grid should not be reconstructed from the endpoints alone. Pressure coefficients have a different meaning from the following Fourier coefficients of the normalized partition function.

## Exact identity on a uniform grid

Let $M$ be the count of both baryon and strange angles on a full period and $L=3M$. The reported half grid corresponds to $M=64$ with uniform spacing including the half-period endpoints. Put $A_t=D_q(2\pi t/L)/D_s(2\pi t/L)$ for the rooted light factors and $B_t=D_s(2\pi t/L)$ for the strange one. All table indices are circular. With $j,l$ from 0 to $M-1$, define

$$
U_{jl}=\sum_{h=0}^2 A_{j+hM}\,B_{j+hM-3l},\qquad D=U_{00}.
$$

The conditional estimator is $U_{jl}/D$ on every original draw. For the dominant-sector estimator sum $U_{jl}$ and $D$ separately on retained rows and take their ratio. The denominator is independent of the target angles in both cases.

Use the normalized negative-sign DFT and write $a_r,b_s$ for the length-$L$ transforms of $A,B$. The double transform of $U$ is

$$
\widehat U_{N,S}
=\frac{1}{M^2}\sum_{j,l=0}^{M-1} U_{jl}\,e^{-2\pi i(jN+lS)/M}
=3\sum_{\substack{0\le s<L\\s\equiv -S\pmod M}} a_{(3N-s)\bmod L}\,b_s .
$$

Indeed the center sum lifts $j$ to $t=j+hM$ on the complete length-$L$ grid. Each pair of Fourier modes carries the phase $e^{2\pi i(r+s)t/L}e^{-2\pi i s l/M}$. Summing over $t$ enforces $r+s\equiv 3N\bmod L$ and summing over $l$ enforces $s\equiv-S\bmod M$. The factor $L/M=3$ survives. The sign is fixed by the quark angle $\varphi_B/3-\varphi_S$. The three terms are required by the grid even for one selected pair of charges.

For the baryon-only case set $l=0$ before transforming. Then $\widehat U_N=3\,\widehat{AB}_{3N}$, which equals $\sum_{S\bmod M}\widehat U_{N,S}$. For a constant row, $D=3$ and only the normalized origin survives. The consistency identity is useful for charge conventions. The periodic bins still include any unresolved continuum Fourier aliases.

## Parallel consequence

Two length-$3M$ transforms and exactly three products per requested bin suffice for the two-charge numerator. This avoids assembling and transforming a full $M^2$ mesh **per configuration** when only selected coefficients are required. Independent rows can be distributed across nodes, with reductions over requested bins and any normalizers per statistical block. Another viable method accumulates the full angle grid locally over many rows and transforms only once after reduction, as in the order of operations chosen by Adam et al. A dense accumulation has regular outer-product structure and may suit matrix hardware. Its lower transform count and different memory traffic preclude ranking the two by transform count alone.

For example one may group the terms by $t\bmod3$, gather the associated $A_t$ and all $B_{t-3l}$ and use a batched matrix product over fields for selected pairs. One full complex output per channel is needed until the relevant charge-conjugate combination is formed. The symmetry $Z(\varphi_B,\varphi_S)=Z(-\varphi_B,-\varphi_S)$ is generally an ensemble symmetry. Reflecting $\varphi_B$ alone at fixed nonzero $\varphi_S$ or assuming each field has only cosines can change the result.

There are two accuracy constraints. When $D_q$ and $D_s$ have already underflowed their ratio cannot recover $A$ even if the light ratio is well scaled. Store logarithms or the separate light factor if that range is required. Also, the three complex products may nearly cancel, on top of cancellation in the transforms and between configurations. Preserve the absolute scale of each numerator, the stream structure and the covariance with the normalization.

This identity applies to a linear projection. For $\alpha\ne1$ in the [replica construction](replica-derivatives.md), powering must follow the ensemble average. Retaining only a few projected bins generally does not suffice to compute a nonlinear function of the full angle dependence.
