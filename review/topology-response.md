# The cost of a chiral response at fixed temperature

[Review index](README.md) · [Rare sectors](rare-sectors.md) · [Spectral cadence](spectral-cadence.md) · [Trace estimation](trace-estimation.md)

A mass derivative evaluated on existing configurations can replace a scan for a **local** question. Extrapolating to a different mass asks for more information. The optimal allocation across configurations also changes when the requested observable is a derivative of the susceptibility.

## The measured quantity

[Ding et al., Eq. 7 and Appendices A–C](https://arxiv.org/pdf/2611.09150) use $2+1$ HISQ, tree-level Symanzik gauge action, physical strange mass and $H=m_\ell/m_s=1/10$, corresponding to $m_\pi=220.61(6)$ MeV on their fixed-scale scan. They report simulations on GPU facilities and SIMULATeQCD adaptive Wilson flow with improved gluonic charge. They assign sectors by rounding at $\tau_f T^2=0.1$. The scan from 70.2 to 280.9 MeV is at about 0.117 fm. Their continuum extrapolation of the response is at **one** temperature near 211 MeV with matched masses, aspect ratio four and approximately fixed spatial size 3.74 fm. The plotted histories are before reweighting. The following workload counts use the source multiplicities as printed in Appendix A and Table I.

| Lattice at 210.8 MeV | Configurations | Sources per field | Scalar-trace sources | Sites per source relative to coarsest |
|---|---:|---:|---:|---:|
| $32^3\times8$ | 5,698 | 102 | 581,196 | 1 |
| $40^3\times10$ | 4,382 | 55 | 241,010 | $625/256$ |
| $48^3\times12$ | 6,209 | 55 | 341,495 | $81/16$ |

Together these are 1,163,701 source instances for the matched point. A site-times-source proxy for the finest lattice is almost three times the coarsest despite fewer sources. This excludes iterations, setup reuse, nonzero-mode selection, memory pressure, rank counts and the flow to $t/a^2=0.1N_\tau^2$. It cannot give GPU-hours.

Take $u=\log H$, $m=a\,m_\ell$ here denoting the light mass in lattice units, $Y=Q^2$ and fixed $U$, gauge coupling and strange mass. Let $s$ be the derivative with respect to $u$ of the **log unnormalized density** after eigenvalue reweighting. The two rooted light flavours give

$$
s=m\left(\frac12\mathrm{Tr}\,M_\ell^{-1}+\partial_m\log w\right),\qquad
C=\partial_u\log\chi=\frac{E_\rho[Ys]}{E_\rho Y}-E_\rho s.
$$

Here $\rho$ is the normalized reweighted law, $w$ the change from the simulated density. This assumes $Y$ has no explicit mass dependence at fixed field. If a measured trace is per site and colour, restore the factor $3N_4$ before the half in this formula. The paper corrects the determinant **and** the insertion. Correcting only the sampling weight does not take the derivative of that same susceptibility.

For a light massless eigenpair $\pm i\lambda$ the original contribution to $s$ is $m^2/(\lambda^2+m^2)$. If selected, the determinant correction adds $1-m^2/(\lambda^2+m^2)$. With the paper's $2|Q|$ selected pairs their combined contribution becomes exactly $2|Q|$. Eigenvalues suffice for this correction, but exact removal of the selected components from a stochastic trace can require eigenvectors or other projection data. One cannot infer those bytes or their reuse from a list of eigenvalues.

## Why charge-zero fields can deserve half the trace work

Condition on the saved fields and on known positive weights. Let $\rho_i=w_i/\sum w_i$, $\mu=\sum\rho_iY_i>0$, $\pi_i=\rho_iY_i/\mu$. The finite-sample estimator is linear in the scores,

$$
\widehat C=\sum_i a_i\widehat s_i,\qquad a_i=\pi_i-\rho_i.
$$

This is exact conditional algebra. The gauge-sampling error of a ratio remains. The absolute weights sum to twice the total variation distance between the two empirical laws. If $Y$ is zero or one, put $p=\mu$. The positive coefficients on $Y=1$ sum to $1-p$ and the negative coefficients on $Y=0$ to $-(1-p)$. Thus one cannot drop the second group even for rare nonzero sectors.

Suppose independent unbiased trace noise with single-source variance $\sigma_i^2$, constant marginal cost $c_i>0$ and divisible source counts $n_i$. At fixed variable cost $B$, minimizing $\sum a_i^2\sigma_i^2/n_i$ gives

$$
n_i=\frac{B\,|a_i|\sigma_i/\sqrt{c_i}}{\sum_j |a_j|\sigma_j\sqrt{c_j}},\qquad
\mathrm{Var}_{\rm noise}^{\min}=\frac{(\sum_j |a_j|\sigma_j\sqrt{c_j})^2}{B}.
$$

This follows by Cauchy–Schwarz. For equal costs and equal noise in the two-sector case, each group receives half the total. With equal field weights as well, the ratio of this noise variance to uniform allocation is $4p(1-p)$. A gain can be large when sectors are rare and negligible near $p=1/2$. Unequal reweighting makes $p$ alone insufficient. Exactly zero coefficients need no new score for this target alone. All-zero observed charge leaves the denominator undefined.

This is a conditional design bound. One needs the sector and reweighting information before allocating from it. Missing fields cannot be treated as known zero. Fixed setup costs, integer sources, multiple masses, covariance from shared noise and non-linear batch times can change the solution. With constant costs per integer source the next variance decrement on field $i$ is $a_i^2\sigma_i^2/[n_i(n_i+1)]$ for $n_i>0$. With unknown variance the predictive expectation should be updated using already available data, guarding against bias from stopping on the same noisy sample. An independent pilot or conditional correction can be necessary. Compare the residual **total** uncertainty including gauge histories and continuum fits. [Kotov et al., §3.2](https://arxiv.org/pdf/2502.15407) could thin their existing 24-source data and found gauge noise dominant there. That observation is not a source-count prescription for another estimator.

## A local slope and a physical-mass prediction

The paper's continuum estimates near 211 MeV at $H=0.1$ are $\chi=0.00833(54)\ {\rm fm}^{-4}$ and $C=1.81(10)$. Continuation to $H_{\rm phys}^{-1}=27.42(12)$ with constant $C$ gives $0.00134(15)\ {\rm fm}^{-4}$, compared by the authors with $0.00133(14)$ from [Borsányi et al.](https://arxiv.org/pdf/1606.07494) in matched mass conventions. That agreement is informative. The derivative at one point alone does not imply the assumed continuation.

Two independent issues are visible algebraically.

1. **Sector interpretation.** The quoted size and susceptibility give $\mu\simeq0.41$ at the matched volume. If all nonzero fields had unit magnitude, the explicit $2|Q|$ contribution to $C$ would be $2(1-\mu)\simeq1.18$. Allowing $|Q|=2$ with total probability $p_2$ and keeping $\mu$ fixed gives $P(|Q|=1)=\mu-4p_2$. The explicit contribution becomes

$$
2\left[1-\mu+(4/\mu+2)p_2\right].
$$

   Thus the same susceptibility permits a large variation in even this part of the slope. In the three-magnitude illustration $p_2$ near 0.026 would close the gap to 1.81 if the residual score difference vanished. This is an algebraic alternative, **not** a sector-frequency estimate. Check actual weighted counts and nonselected-mode scores. A near-quadratic mass dependence is also not unique evidence for a microscopic dilute instanton mechanism. Compare [Kanazawa and Yamamoto](https://arxiv.org/pdf/1410.3614) on the small-mass expansion under chiral restoration.
2. **Curvature.** For fixed sector and selection rules define $s'=\partial_u s$. Differentiating each normalized expectation gives

$$
C'=E_\pi s'-E_\rho s'+\mathrm{Var}_\pi s-\mathrm{Var}_\rho s,\qquad
d\pi=Y\,d\rho/E_\rho Y.
$$

   Selected pairs have zero derivative of their unit score. Unselected light pairs contribute $2m^2\lambda^2/(\lambda^2+m^2)^2$ to $s'$. Stochastic products in the variances require their own noise correction. Existing independent source splits can estimate products without the diagonal self-pairing bias. Across a log-mass interval of length $L$, a uniform bound $|C'|\le K$ would bound the log-susceptibility error of the constant-slope prediction by $KL^2/2$. Here $L=\log(2.742)$ is about one. A curvature measurement at one end does not furnish a uniform bound.

For comparison the paper's two-term ansatz $\chi=A_2 H^2+A_4 H^4$ would predict $\chi(rH)/\chi(H)=[(4-C)r^2+(C-2)r^4]/2$ when matched locally, versus $r^C$ for a constant slope. At the continuum central values and $r=1/2.742$ the two multipliers are about 0.144 and 0.161. The first would give about $0.00120\ {\rm fm}^{-4}$. This is a **sensitivity calculation** using a functional form the authors discuss on the fixed-spacing scan, not a second continuum measurement or an assigned systematic error. An additional matched mass or independent control of curvature would better distinguish these explanations than extra source vectors once gauge and fit uncertainties dominate.

Finally a continuum intercept is a different allocation problem. With a linear fit in $a^2$, fixed intercept weights $b_j$ must satisfy $\sum b_j=1$ and $\sum b_j a_j^2=0$. At positive spacings some weights are negative. For independent source noise multiply each configuration's coefficient above by its ensemble's $b_j$ before allocating. For a nonlinear mass transfer differentiate the fitted result as well, including joint fluctuations of $\chi$ and $C$. Using the raw count of solves to choose an ensemble can give the wrong priority.
