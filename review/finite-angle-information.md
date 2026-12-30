# Can exact cumulants on a finite set of imaginary angles determine a transition?

[Review](README.md) · [Finite angle grids](replica-alias.md) · [Multi-angle HISQ](imaginary-hisq.md) · [Information in a finite moment set](moment-order.md)

High statistics and exact determinant algebra can still leave a continuation problem. [The 4HEX analysis](https://arxiv.org/abs/2507.13254) uses cumulants through order ten at zero and four at eight imaginary chemical potentials. [The 108 MeV HISQ study](https://arxiv.org/abs/2612.03935) has 24 imaginary angles and compares with analytic hadron-gas mock data. What do finitely many such measurements identify without a choice of functional form?

Here is a construction for **arbitrary finite angle locations**, unequal derivative orders and exact data. It preserves charge conjugation, baryon periodicity, nonnegative integer-charge weights, positive values on the imaginary axis, and an extensive upper limit on charge. It addresses the information supplied by these conditions. It does not produce two local QCD actions or prove anything about the existence of the QCD critical endpoint.

## Statement

Use $x=\mu_B/T$, $x=i\theta$ on the imaginary axis. Fix distinct measured angles $\theta_j$ including 0 and finite nonnegative integer derivative orders $d_j$. There are two sequences of normalized, finite, symmetric fugacity polynomials such that at **each** volume

* their partition ratios and the derivatives of both the ratios and their logarithms agree at every $i\theta_j$ through order $d_j$,
* both are strictly positive on the imaginary and real axes and have nonnegative canonical coefficients,
* one limiting scaled log partition function has a kink at any prescribed $x_*>0$, while the other is identically zero in an open interval containing $x_*$.

They can be multiplied by the same regular background so that the common limiting pressure on the low-density side is nontrivial. A kink at fixed temperature means a density jump in this example. This is not a construction of a particular universality class.

## A polynomial whose derivatives vanish on the data

Take any positive integer $K$ and set

$$
P_K(z)=\prod_j(1-2\cos(K\theta_j)z+z^2)^{d_j+1}
=\sum_{k=0}^{L} h_k z^k,\qquad L=2\sum_j(d_j+1).
$$

The coefficients are real and the leading one is 1. Each factor vanishes at $e^{\pm iK\theta_j}$. Thus $\sum_k h_k\cos(kK\theta)$, the real part of $P_K(e^{iK\theta})$, has zero derivatives through order $d_j$ at each $\theta_j$. Equivalently, analytically continue the symmetric half-sum of $P_K(e^{Kx})$ and $P_K(e^{-Kx})$. This handles coinciding images of angles without needing a common mesh.

Since 0 is included, $\sum_k h_k=0$. Split $h=h^+-h^-$ into positive and negative parts, both nonnegative. Their common sum $A_K$ is at least 1 and at most $4^{\sum_j(d_j+1)}$ by the coefficient one-norm of each factor. Define

$$
Q_\pm(x)=\frac{1}{A_K}\sum_{k=0}^{L} h_k^\pm\cosh(kKx),
\qquad R_\pm(x)=1-\epsilon+\epsilon Q_\pm(x),\quad 0<\epsilon<1/2.
$$

Each $Q$ is a normalized symmetric charge law, with charges $\pm kK$ sharing their mass for $k>0$. On the imaginary axis $|Q_\pm|\le1$, so $R_\pm(i\theta)\ge1-2\epsilon>0$. On the real axis $Q_\pm\ge1$. The two $R$ have the same derivatives on the data by construction. The log derivatives agree there by the chain rule. Nothing has been assumed about spacing, noise covariance or a rational fit.

## Extensive support and two different limits

Let the dimensionless volume $v$ grow, $K=\lfloor cv\rfloor$ for $c>0$, starting once $K\ge1$. Take $\epsilon=\eta e^{-av}$ with fixed $0<\eta<1/2$ and $a=cLx_*$. The maximum allowed charge grows at most as $cLv$. If an extensive cap is given, choose $cL$ within it. The positive part has a term at $LK$ with weight at least a volume-independent positive constant in $Q_+$. The negative part has no term above $(L-1)K$. Consequently for real $x$,

$$
\lim_{v\to\infty}\frac{\log R_+(x)}v
=\max(0,cL|x|-a),\qquad
\lim_{v\to\infty}\frac{\log R_-(x)}v=0
\quad\text{for } |x|<\frac{a}{c(L-1)} .
$$

The first equality follows by bounding the top hyperbolic cosine above and below by constants times its leading exponential and retaining the constant background. The second follows from $1\le R_-(x)\le1+\epsilon\exp((L-1)K|x|)$. Since $L\ge2$, the second interval extends strictly past $x_*$. The construction can be multiplied by a common normalized symmetric partition ratio positive on both axes. Charge supports then add and the pressure of the background adds to both limits.

## What additional work can change the conclusion?

No increase in precision or resampling of the same finite list distinguishes this pair. Even at a new imaginary angle, the absolute difference of any fixed order $m$ derivatives of the ratios is at most $2\epsilon(LK)^m$. Polynomial gains in order-fixed precision can lose to exponential suppression with volume. A null model producing a similar pattern of Padé poles is therefore informative about specificity even when the input cumulants are accurate.

The example deliberately allows volume-dependent, globally correlated charge sectors. Locality, a specified transfer matrix, bounds on analyticity in a common complex domain, a controlled scaling model or independent information on the large-charge tail may exclude it. It gives no numerical uncertainty interval for a particular lattice calculation. It also does not contradict uniqueness from exact values on an accumulating set in a connected analytic domain. It shows why a comparison of accelerator plans should state **which additional physical or analytic restriction** converts better cumulants into a better answer about a transition.
