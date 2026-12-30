# Two rational square roots and the intended joint measure

[Review](README.md) · [Grid derivative](grid-metric-force.md) · [Determinant corrections](determinant-corrections.md)

[Jung and Christ, Sec. 2](https://arxiv.org/pdf/2401.13226#page=3) introduce auxiliary variables to cancel the normalization of a field-dependent Gaussian for the momenta. This makes the relation between the two rational actions consequential **even before differentiating**. Here is the check for the [public development example](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L565-L606). It is separate from the question of which coefficients and solver tolerances were used in measurements.

## Three contracts

Work in orthonormal real components with common Gaussian scale absorbed into the coordinates. At fixed links let $g=g(L)$ and $m=m(L)$ be nonsingular real functions of the same positive semidefinite covariant Laplacian. In this notation $g$ is the inverse-mass square root and $m$ the mass square root.

1. [Refresh](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/hmc/integrators/Integrator.h#L532-L540) imports the links and [draws](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/Metric.h#L117-L136) $p=m\xi$ and the auxiliary momentum $q=g\zeta$ from independent standard Gaussians. The additional auxiliary coordinate is independent of the metric.
2. [Both square-root applications and their compositions](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L368-L393) give [the kinetic energy](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/Metric.h#L141-L184) proportional to $\|gp\|^2+\|mq\|^2$ in the negative-trace convention. Its conditional Gaussian has covariances $g^{-2}$ and $m^{-2}$. The refresh matches this conditional exactly if $|m_i g_i|=1$ for every eigencomponent.
3. Integrating the two momenta out of the energy density contributes $|\det(gm)|^{-1}$. This must be constant in the links or be canceled in the target. Reciprocal positive functions satisfy both tests. A link-independent scalar discrepancy can cancel from the marginal while still failing the conditional test. A correct force for the written energy supplies neither identity.

These statements concern the mathematical density. Using an inconsistent refresh in a Markov update does **not** imply its actual stationary error is exactly the uncanceled determinant.

## A precision issue, with its scale left open

The [two sets of coefficients](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L570-L599) are supplied independently. In the unscaled variable $x=-\Delta_{\rm adj}$, $g=1+500/(x+0.5)^2-500/(x+0.6)^2$ as a scalar function. Its expansion at infinity has no $1/x$ term. In the printed decimal expression for $m$, the two linear numerator coefficients sum to

$$
 -1.54707654538+1.54707654538396877086370295729\ne0.
$$

This is the $1/x$ coefficient because both denominators are monic quadratics. Thus the printed rational functions cannot be exact reciprocals on an interval. The comparison at infinity proves nonidentity only. The operator never needs a large-$x$ extrapolation. Each covariant translation is unitary, so the four-dimensional negative nearest-neighbor Laplacian lies in $[0,16]$ by summing $(I-T_\mu)^\dagger(I-T_\mu)$. The size on that interval, finite precision solves, physical volume, and actual spectral distribution determine practical relevance.

For an exact reciprocal construction retain a common numerator $P$ and denominator $Q$ for $g=P/Q$, derive $m=Q/P$ before factoring, and assess the rounded factors where they will be applied. To bound the error of two tabulations on any measured or rigorous interval with nonzero denominators, bound $|P_gP_m-Q_gQ_m|/|Q_gQ_m|$ directly. Cancellation near the smallest eigenvalues can make checking the two functions separately inefficient.

## What accuracy does the ensemble need?

Write $r_i=|g_i m_i|$ over all real metric components, including repeated directions. In exact arithmetic the conditional Kullback–Leibler divergence from the draw to the energy Gaussian is

$$
 D_{\rm KL}=\sum_i(r_i^2-1-\log r_i^2).
$$

Each of the two independent momenta contributes half the scalar expression. For $|r_i-1|\le\epsilon<1$ the divergence is bounded by the dimension times the larger endpoint value, since the summand decreases to zero at one and then increases. The absolute log normalization error is at most $-n\log(1-\epsilon)$ for $n$ components. Field-independent parts cancel in differences. Neither bound is a prediction of bias of an observable.

The [implementation selects mixed CG](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L29-L32) with [nested tolerances](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L342-L354). A finite-iteration, right-hand-side-dependent solve may not even be a fixed linear matrix. The spectral formulas describe the exact rational actions, providing a reference against which to separate coefficient error, solve error, and loss of reversibility. A small printed mismatch alone gives no practical reason to prioritize coefficient changes over [a derivative with the opposite sign on a valid input](grid-metric-force.md).
