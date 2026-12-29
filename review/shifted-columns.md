# One twist per field and one shared Hermitian operator

[Review index](README.md) · [Twisted-ratio measurements and code](twisted-ratios.md) · [The force sum](hasenbusch-force.md) · [Krylov solvers](krylov-and-eigenvectors.md)

Consider a ratio ladder on one gauge field. Which identities survive the clover factor, distinct noise, restarts and coarsening? The reduction below is a derivation for the pinned Chroma conventions. No priority or performance claim is intended.

## Expose the shift by a congruence

Let $\Gamma=\gamma_5$ on the odd sites, $A=A_o$ and $A_e$ the invertible Hermitian clover blocks commuting with $\Gamma$, and $D=A-K_{oe}A_e^{-1}K_{eo}$ the **asymmetric** untwisted Schur complement with $D^\dagger=\Gamma D\Gamma$. Include the factors of one half in $K$. Use the same gauge field, action and boundary conditions in all ratios with no built-in twist. The [symmetric operator](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/seoprec_clover_linop_w.cc#L145-L172) acts as $A^{-1}D$ and its adjoint reverses the order. The [symmetric wrapper](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/shifted_linop_w.h#L27-L86) adds $i\mu\Gamma A$ with its derivative. The [asymmetric wrapper](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/shifted_linop_w.h#L101-L129) adds $i\mu\Gamma$.

| Base | $W$ | $Q$ | $T_\mu$ |
|---|---|---|---|
| Symmetric | $A$ | $\Gamma A^{-1}D A^{-1}$ | $A^{-1}D+i\mu\Gamma A$ |
| Asymmetric | $I$ | $\Gamma D$ | $D+i\mu\Gamma$ |

For either row $Q=Q^\dagger$ and

$$
 T_\mu=\Gamma(Q+i\mu)W,\qquad
 T_\mu^\dagger T_\mu=W(Q^2+\mu^2 I)W.
$$

Self-adjointness follows by substituting the adjoint of $D$ and commuting $\Gamma$ through $A^{-1}$. Thus the original symmetric normal equations shift by $\mu^2 A^2$. Simply adding a scalar to the diagonal there generally changes the problem. Factoring $W$ on **both** sides yields identity shifts in transformed coordinates. This costs local inverse applications and can alter conditioning. In particular $\sigma_{\min}(T_\mu)\ge|\mu|\sigma_{\min}(W)$, with no volume-independent lower bound on $\sigma_{\min}(A)$ assumed here.

For an adjacent pair $\mu,\nu$ put $\psi=\Gamma\phi$, $\Delta=\nu^2-\mu^2$, $H_\mu=Q^2+\mu^2 I$ and solve $H_\mu x=\psi$. Assume the required inverses exist. Substituting into [the action](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L68-L103) and [the heat bath](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L205-L244) gives

$$
 X=(T_\mu^\dagger T_\mu)^{-1}T_\nu^\dagger\phi=W^{-1}(Q-i\nu)x,\qquad
 S=\|\phi\|^2+\Delta\,\psi^\dagger x ,
$$

$$
 \phi_{\rm new}=\Gamma(Q-i\nu)^{-1}(Q-i\mu)\Gamma\eta,\qquad
 dS=-2\Delta\,\operatorname{Re}[(Qx)^\dagger(dQ)x].
$$

The derivative is at fixed field $\phi$ and fixed twists. It includes both outer inverse derivatives in the symmetric $Q$, via $d(A^{-1})=-A^{-1}(dA)A^{-1}$, as well as $dD$. The common $W$ cancels from the ratio, while $Q$ still depends on the clover blocks. The [terminal action](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_multihasen_cancel_monomial_w.h#L62-L97) with field $\zeta$ instead uses $(W^{-1}\zeta)^\dagger H_{\mu_{\rm end}}^{-1}(W^{-1}\zeta)$. Its derivative includes the transformed source. Keep the [separate diagonal determinants](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/tests/hmc/hmc.seoprec_clover_multihasenbusch.ini.xml#L49-L79). Dropping those or transferring the ratio cancellation to the terminal field changes the measure.

These formulas allow two independent numerical checks by construction. For an approximate $\tilde x$ with residual $e=\psi-H_\mu\tilde x$ the **original** normal-equation residual of the reconstructed $\tilde X$ is $W(Q-i\nu)e$, in exact arithmetic. Also, for $\Delta\ge0$,

$$
 S-\left[\|\phi\|^2+\Delta(2\operatorname{Re}\psi^\dagger\tilde x-\tilde x^\dagger H_\mu\tilde x)\right]
 =\Delta\, e^\dagger H_\mu^{-1} e .
$$

The identity follows by completing the square. The gap is at most $\Delta\|e\|^2/\ell$ with a certified $0<\ell\le\lambda_{\min}(H_\mu)$. The choice $\ell=\mu^2$ is available only for nonzero twist. This bounds the displayed energy functional, not the force error or reversibility. Near a zero mode the distinction is substantial. In finite precision reconstruction and the operator itself need their own error allowance or the actual original residual.

## A block with a different shift in each column

Form $\Psi$ from the independently refreshed $\psi_i$ and $B=\mathrm{diag}(\mu_i^2)$. The target is the Sylvester equation

$$
 Q^2 X_b+X_b B=\Psi .
$$

Only one solution column per pair is required. Ordinary multi-shift CG from one starting vector assumes collinear starting residuals. Independent full-support noise almost surely violates this when the field dimension and number of sources exceed one. Coinciding twist values alone do not fix it.

For residual block $R$ the span of the columns of the first $k$ powers of the Sylvester map applied to $R$, starting with power zero, equals $\mathcal K_k(Q^2,R)$. Expand each power by the binomial theorem, then eliminate lower powers using the unit leading coefficient. For an orthonormal basis $V$ of this space, each projected correction solves

$$
 (V^\dagger Q^2 V+\mu_i^2 I)y_i=V^\dagger r_i .
$$

This construction applies to noncollinear initial guesses too, with the actual residual block. See [Soodhalter, §§2–3](https://arxiv.org/pdf/1412.0393#page=5) for shifted block recycling, rank and preconditioning restrictions. Rank loss requires preserving independent directions and reconstructing dependent columns. General right preconditioning or a varying MG cycle need not preserve shift invariance. Independent flexible solves batched at common kernels remain an alternative.

Even when using a fixed transfer $V$, coarsening before and after squaring differs by the positive semidefinite term

$$
 V^\dagger Q^2V-(V^\dagger QV)^2=[(I-VV^\dagger)QV]^\dagger[(I-VV^\dagger)QV].
$$

Equality needs invariance. And direct projection of the symmetric **first-order** wrapper yields an extra $i\mu V^\dagger\Gamma A V$. The historical [QUDA feature kernel](https://github.com/sunwayihep/quda/blob/461dd155e1840dc2a5093e2f2add154a7d6367dc/include/kernels/coarse_op_kernel.cuh#L1016-L1079) explicitly contracts the clover block between basis vectors with opposite chiral signs. These are different coarse operators even when all use the same vectors. An approximate coarse preconditioner is legitimate if the outer target and convergence checks are retained.

## Why published gains differ

* [Birk and Frommer, Lattice 2011, Table 1 and Figs. 2–3](https://arxiv.org/pdf/1205.0359#page=5) solve the **Cartesian product** of sources and shifts. At $16^4$, four random sources, seven shifts and $10^{-8}$ target, DSBlockCG takes 2,766 matrix-vector applications and 2,778.82 s against 4,883 and 3,630.53 s for shifted CG. These were single-core, explicit sparse-matrix tests on a Q9650. Increasing the number of shifts could leave application count almost fixed while cost rose. The $12^4$ discussion fixes ten shifts but describes the optimum as four shifts, so that wording should not set a default.
* [De Forcrand and Keegan, Algorithm 1, Fig. 12 and §V](https://arxiv.org/pdf/1808.01829#page=10) also need all poles for all fields. They use four-flavour unimproved staggered fermions on $8^4$, $\beta=5.12$, $am=0.002$. With integration retuned to about 90% acceptance they report around 6× CPU gain over HMC with four pseudofermions and a block solver versus around 3× with two fields and conventional multishift CG. This combines changes in force statistics, steps, solve convergence and data reuse. They find no clear decrease in autocorrelation. A projection to GPUs is discussed separately.
* [Alexandrou et al., Fig. 5](https://arxiv.org/pdf/1610.02370#page=19) instead report 2,000 trajectories on cA2.09.64 with a setup updated at the lightest Hasenbusch parameter and shared across masses. Different force solves can have stable iteration counts **within** each mass and different counts **between** masses. Their fine matrices and double-inversion strategy matter when transferring that evidence.

## What could justify a change

At identical links, compare independent or pseudo-block solves, projected block solves with only the required columns, and any legal reuse of a hierarchy. Retain the original solve as a fallback. For a lockstep batch of width $b$ with per-column iteration counts $k_i$ unchanged, at most $\sum_i k_i/(b\max_i k_i)$ of the scheduled column slots do useful iteration work without retirement. This accounting does not predict elapsed time or bound convergence of a coupled block method. Include changes to halo packing, reductions, Gram matrices, live basis storage, terminal solve, force conversion, acceptance and autocorrelation. When the shifts occur at different links, even this common-operator premise must be revisited.

If $N$ comparable calls remain, setup premium $C$ and savings $d$ per call in common units, reuse can pay only for $Nd>C$. Both can vary with gauge evolution. A probe has value only through changes in the chosen admissible plan relative to the best no-probe action, integrated over the remaining work and possible outcomes. The timing spread of one plan cannot establish that value. The CPU product tests and a Summit comparison of different actions supply no joint distribution for this one-column-per-shift workload.
