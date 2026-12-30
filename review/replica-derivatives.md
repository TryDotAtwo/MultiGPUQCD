# Differentiating a replicated canonical calculation

[Review](README.md) · [Center estimator](center-orbits.md) · [Determinant convention](fugacity-phase.md)

**Version and notation.** Equation numbers and the checks on the printed stencils below refer to [arXiv v1, 15 April 2026](https://arxiv.org/abs/2604.14117v1). The [journal article, Sec. II, Eq. (8)](https://journals.aps.org/prd/pdf/10.1103/tptk-7718#page=3) already uses a different convention. There the integer total is $N_\alpha$, the mean per copy is $N=N_\alpha/\alpha$ and $F_\alpha$ includes the division by $\alpha$. To use the derivation below with the journal notation substitute $N_\alpha$ for the integer index and the article's $N$ for $x$. This establishes the step in mean charge. The later typeset equations, table and bibliography in [Phys. Rev. D 114, 074509](https://doi.org/10.1103/tptk-7718) have not been verified here. The observations about v1 do not establish the same issues in the journal version.

[The physical-mass canonical study](https://arxiv.org/html/2604.14117v1) avoids a Taylor extrapolation in real baryon chemical potential. It **does** use a limit in inverse replica number. Distinguishing an extensive free energy from a free energy per replica matters when translating its formulas into a program.

## Independent variables

Write $R(\varphi)=Z_{GC}(iT\varphi)/Z_{GC}(0)$ for the **ensemble** ratio, at $\mu_S=0$ in the baryon application. With $N$ an integer, define

$$
C_N(\alpha)=\int_0^{2\pi} R(\varphi)^\alpha e^{-iN\varphi}\frac{d\varphi}{2\pi},\qquad
f_\alpha(N)=-\frac{T}{\alpha}\log C_N(\alpha),\qquad x=nV=N/\alpha .
$$

Here $f_\alpha$ is the normalized $F_\alpha$ of Eq. (49). The full free energy in Eq. (8) before division is $\alpha f_\alpha$ up to a reference independent of $N$. For a real logarithm the coefficients in use must be positive. With integer $\alpha$ one convolves independent replicas. With fractional $\alpha$ the pointwise power of the positive angle function is well-defined, but the sign of its individual Fourier coefficients needs separate attention.

Equations (14), (15) and (24) fix the continuum-in-$x$ target. Suppose the single-saddle expansion holds with positive curvature and a smooth remainder uniform enough to difference twice near the chosen $x$. Then $f_\alpha(N)=F_{LT}(x)+T\log\alpha/(2\alpha)+b(x)/\alpha+\cdots$ relative to the reference, with $T,V$ held fixed. Changing $N$ by one changes $x$ by **$1/\alpha$**. It follows that

$$
\mu_B=\alpha[f_\alpha(N)-f_\alpha(N-1)]+O(\alpha^{-1})
=T\log\frac{C_{N-1}}{C_N}+O(\alpha^{-1}),
$$

$$
\chi_2^{-1}=VT^2\alpha^2
[f_\alpha(N+1)-2f_\alpha(N)+f_\alpha(N-1)]+O(\alpha^{-1})
=VT^3\alpha\log\frac{C_N^2}{C_{N+1}C_{N-1}}+O(\alpha^{-1}).
$$

These are fixed-$\alpha$ differences followed by a sequence of estimates at fixed density. The $T\log\alpha$ term is constant in those differences. A pointwise big-O estimate alone would not justify differencing and multiplying by $\alpha^2$.

As printed, [Eqs. (53) and (55)](https://arxiv.org/pdf/2604.14117v1#page=14) use $F_\alpha$ without these powers of $\alpha$. The middle argument in the latter is also $N-1$, which turns the purported second difference into $f_\alpha(N+1)-f_\alpha(N-1)$. Compare the centered stencil of Eq. (25). Even on a smooth quadratic $F_{LT}$ the printed first difference tends to zero and the printed curvature vanishes at $N=0$ for an even function. Interpreting the symbol in (53) as the **total** free energy would fix (53) but still requires a factor $\alpha$ and a centered stencil in (55).

The pressure has a different normalization. Define

$$
L_j=\partial_\alpha\log C_j\big|_j
=\frac{\int R^\alpha\log R\,e^{-ij\varphi}\,d\varphi}
{\int R^\alpha e^{-ij\varphi}\,d\varphi}.
$$

The relative pressure prescription in (54) uses $T L_N/V$. It differentiates the log coefficient **at fixed integer charge**, with volume scaling in the replica construction. It does not take the derivative along $N=\alpha nV$. Its zero is the zero-density grand canonical pressure, so a finite-$\alpha$ canonical result at $N=0$ need not vanish.

## A derivative using the same Fourier sums

The paper reports that (55) would often leave too few points and instead differentiates a fitted $\mu_B(n)$ numerically for Fig. 11. A direct derivative of the finite-$N$ inputs is possible. For $n>0$ keep the integer $N$ fixed, vary $\alpha=N/(nV)$, and let $m_N(n)=T\log(C_{N-1}(\alpha)/C_N(\alpha))$. Then exactly

$$
T^2\frac{d m_N}{dn}
=\frac{T^3\alpha}{n}(L_N-L_{N-1}).
$$

This uses the pressure numerator and denominator also at $N-1$. It avoids the $N+1$ coefficient and a step in density. It is the derivative of the **specified backward estimate**, different at finite $\alpha$ from the symmetric curvature above. It can be noisy because two ratios are subtracted. The $n=0$ endpoint requires its own limit or the zero-density susceptibility.

For a fixed linear intercept $\sum_N a_N m_N(n)$, apply the same weights to these derivatives. For a polynomial fit in $1/\alpha=nV/N$ at a given $n$, scaling the nonconstant columns of the design leaves the intercept unchanged if the design has full rank, the fit range and weighting are fixed, and there is no scale-dependent regularization. Density-dependent weights add $T^2\sum_N a_N'(n)m_N(n)$. Model changes and interpolation require propagation through the full estimator. The identity holds for the same finite angle quadrature upon replacing integrals by sums. It gives no quadrature or variance guarantee.

For distributed data, first combine angular sums over configurations with their normalization, preserving the stream or resampling units. Only then take powers and logarithms of the ensemble mean. Averaging powers of individual rows would correlate all replicas through one field. The two angular transforms of $R^\alpha$ and $R^\alpha\log R$ can be shared by the pressure and the derivative within each resample. There is no new reduced eigenproblem.

## Reading the evidence

[Figures 7–11 and Sec. V](https://arxiv.org/html/2604.14117v1) describe the loss of the signal with increasing $N$. The reported final ranges are $N=1,2,3$ below 165 MeV and $4,5,6$ from 165 MeV. At low temperature the authors lack freedom to vary the fit range. They compare three physical boxes at $N_t=8$, and interpolate each jackknife sample back to a fixed chemical potential. The Taylor comparison on the same fields is correlated. An infinite replica limit at fixed original box leaves its finite-volume effects and the lattice spacing intact.

The discrepancies above concern the printed equations. The direct use of Eq. (55) is explicitly bypassed in the reported analysis, and the formulas alone cannot identify the code for Fig. 7 or Fig. 10. The numerical values should not be silently rescaled. An implementation record distinguishing $-T\log C$ from $-T\log C/\alpha$ in the differences would resolve that question.
