# Constant-entropy contours as an equation of state and as a critical-point diagnostic

[Review](README.md) · [Poles and mock data](density-poles.md) · [Canonical derivatives](replica-derivatives.md) · [Finite-data identifiability](finite-angle-information.md)

A representation can improve the accuracy of smooth bulk quantities at lower Taylor order and still have limited power to detect a singularity. The two uses of entropy contours expose different uncertainties and give different reasons to allocate computational resources.

## How the claim changed

* [The alternative temperature expansion](https://arxiv.org/abs/2102.06660) reorganized baryon density through an effective temperature, reporting continuum-extrapolated coefficients and thermodynamics to $\mu_B/T=3.5$. Curves of constant normalized baryon density and of constant **dimensionful entropy density** need not have the same curvature.
* [Shah et al.](https://arxiv.org/abs/2410.16206) expand the temperature of a constant-entropy contour in $\mu_B$ and seek coalescing extrema of the inverse relation. Using continuum lattice inputs at zero density and truncating at $\mu_B^2$ they report $(T,\mu_B)=(114.3\pm6.9,602.1\pm62.1)$ MeV. [Their conference account](https://arxiv.org/abs/2510.13001) concerns the same method. Agreement at moderate chemical potential leaves the large-density extrapolation open.
* [A model challenge](https://arxiv.org/abs/2504.04446) obtains an apparent critical point even in an HRG with mesons and baryons. [The subsequent model comparison](https://arxiv.org/abs/2601.08823) acknowledges false positives from nonparabolic low-temperature contours and reports successful recovery in selected holographic and functional descriptions with a transition. The constructed equation of state contains the inferred critical point by design. Recovery in positive controls and specificity on negative controls are separate requirements.
* [The continuum equation-of-state study, Eqs. (7)–(8), Figs. 3–5](https://arxiv.org/pdf/2502.10267) instead uses imaginary chemical potentials, $n_S=0$, $\mu_Q=0$, $LT=4$, $N_t=10,12,16$ for the finite-density input. The zero-density equation of state uses $2+1+1$ flavors and 4stout. They integrate a temperature derivative of the baryon density, solve for equal entropy, fit a rational form in dimensionful $\mu_B^2$ and examine the derivative with respect to the starting temperature. They combine 16 continuum analyses and 12 interpolations, then use a lower freeze-out curve to report a $2\sigma$ exclusion below 450 MeV. It is conditional on this inference chain. Replacing $n_S=0$ by $\mu_S=0$ changes the physical trajectory.
* [Lacey's comment](https://arxiv.org/abs/2603.29279) questions singular sensitivity, finite-volume smoothing and freeze-out assumptions. [A strangeness study](https://arxiv.org/abs/2510.26455) deliberately uses observables with weak sensitivity to criticality to trace the crossover. Continuum proxy contours to 400 MeV and a higher-order extension beyond 500 MeV on $16^3\times8$ agree well with an HRG description. A successful crossover tracer need not identify the endpoint.

## What the slope measures

Let $s(T_s,\mu_B)=s(T_0,0)$ along the stated strangeness prescription. At regular points implicit differentiation gives

$$
\left.\frac{\partial T_s}{\partial T_0}\right|_{\mu_B}
=\frac{s_T(T_0,0)}{s_T(T_s,\mu_B)} .
$$

There is physical sensitivity in this derivative. An entropy slope which grows very large can flatten the inverse curve. There is also a sign constraint. In a finite equilibrium Gibbs ensemble at real chemical potential with temperature-independent Hamiltonian and conserved charges, define $K=H-\mu_B B-\mu_S S$ and fix $\mu_Q=0$. Then $p_{TT}=\operatorname{Var}(K)/(VT^3)$, $p_{T\mu_S}=\operatorname{Cov}(K,S)/(VT^2)$ and $p_{\mu_S\mu_S}=\operatorname{Var}(S)/(VT)$. On the neutral path $p_{\mu_S}=0$, with positive strange variance,

$$
s_T\big|_{\mu_B,n_S=0}
=p_{TT}-\frac{p_{T\mu_S}^2}{p_{\mu_S\mu_S}}
=\frac{\operatorname{Var}(K)-\operatorname{Cov}(K,S)^2/\operatorname{Var}(S)}{VT^3}\ge0.
$$

This uses the covariance inequality. At fixed $\mu_S$ the subtraction is absent. These are equilibrium identities for the stated ensemble, not guarantees for an interpolant, an analytically continued metastable branch or a finite-spacing prescription lacking that representation. At first-order coexistence a stable equilibrium construction may have a jump in $s$ and a plateau of its generalized inverse. A back-bending segment requires additional interpretation. Neither the sign of a fitted slope nor finite-volume smoothing alone proves or excludes a thermodynamic singularity.

For example $s(T)=bT+(\Delta s/2)\tanh[(T-T_c)/w]$ with $b,\Delta s,w>0$ has finite positive derivative everywhere. Its inverse slope at the center tends to zero as $w\to0$ without ever becoming negative. Conversely a truncated contour can bend back even if the exact one does not, as in the HRG test. Volume dependence of the flattening and sensitivity to parametrization are therefore discriminating evidence.

## The practical saving and its shared boundary condition

[The 2026 head-to-head comparison, Secs. III–V and Appendix A](https://arxiv.org/pdf/2610.25494) uses high-statistics $16^3\times8$ data to order eight. In the baryon direction the implicit entropy and shifted-temperature methods agree at eighth order to about 550 MeV. The authors find the entropy method with fourth-order input already close to the higher orders to roughly 500 MeV. They compare with [canonical results](https://arxiv.org/abs/2604.14117) where available. In the strange-only and one mixed direction the two methods do not fully agree even at highest order. The comparison gives an empirical reason to consider a cheaper observable set, specific to this evidence.

Pressure reconstructed from $s$ requires

$$
p(T,\mu_B)=p(T_r,\mu_B)+\int_{T_r}^{T}s(t,\mu_B)\,dt.
$$

The paper fixes $T_r=105$ MeV and uses the same single-baryon $\cosh$ model at all orders there, constrained by $p(T_r,0)$ and $\chi_2(T_r)$. The authors explicitly note forced agreement at that boundary and cite checks at imaginary chemical potential. Agreement of successive orders cannot detect a shared boundary error.

To see the leverage of the first missing harmonic, set $x=\mu_B/T_r$ and add to the reference pressure divided by $T_r^4$

$$
b[(\cosh 2x-1)-4(\cosh x-1)]=2b(\cosh x-1)^2 .
$$

This keeps the zero-density value and second derivative, changes $\chi_4$ by $12b$, and is bounded in magnitude by $8|b|$ on the imaginary axis. On the real axis it grows as $|b|e^{2|x|}/2$. At fixed entropy input the dimensional pressure shift persists at every $T$ and the baryon density shifts by $4bT_r^3(\cosh x-1)\sinh x$. The entropy curves themselves are unchanged. This is a sensitivity direction, not an estimate of a correction. The [nearby HISQ calculation at 107.71 MeV](https://arxiv.org/abs/2612.03935) probes a second harmonic under different action, spacing and temperature. It cannot fix $b$ for the 4HEX study.

Before investing in additional high-order traces, separate the target uncertainty from the shared pressure anchor, the temperature interpolation and the order truncation. The [public zero-density tables](https://zenodo.org/records/17793649) include 48 jackknife replicas per table and support temperature covariance within an observable. They cannot alone reconstruct the joint finite-density contour fits. The [strangeness paper's data reference](https://doi.org/10.5281/zenodo.18606736) is a further lead, with file contents unverified here.
