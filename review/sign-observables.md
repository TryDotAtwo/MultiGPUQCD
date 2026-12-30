# When a bounded sign accompanies a singular observable

[Review](README.md) · [Sign and phase ensembles](sign-ensembles.md) · [Exceptional correlators](noise-tail.md) · [Block statistics](reweight-counts.md)

Consider an integral with a real projected denominator $A=\operatorname{Re}w$ and a real numerator $B$ after pairing charge conjugates. Let $d\nu$ denote the common positive base measure, $Z=\int A\,d\nu\ne0$ and $m=\int B\,d\nu/Z$. This covers $B=AO$ for a real charge-even function as well as $B=\partial_\mu A$ on a differentiable branch for a density. In the second case one must justify differentiation of the integral, including possible branch boundary terms. The following argument starts from a valid numerator.

## Compare the estimator of interest

Sample independently with density $q/Q$ relative to $\nu$, where $Q=\int q\,d\nu$. Use the ratio of sample means of $B/q$ and $A/q$. Its linearized variance times sample count, subject to support and integrability, is

$$
V(q)=\frac{Q}{Z^2}\int\frac{(B-mA)^2}{q}\,d\nu .
$$

The denominator must itself be resolved. With a Markov chain the autocovariance sum of the corresponding influence variable replaces the single-draw variance. For independent draws Cauchy–Schwarz gives a lower bound $(\int|B-mA|d\nu)^2/Z^2$ attained formally at $q\propto|B-mA|$. This is an oracle calculation. It depends on the unknown result, can lose support for estimating the two integrals and ignores cost per sample.

For $B=AO$, put $C=A/|w|$, let $P$ sample $|w|$, and write $a=E_PC$, $b=E_P|C|$, $R=O-m$. Then

$$
a^2 V(|w|)=E_P[C^2R^2],\qquad
a^2 V(|A|)=bE_P[|C|R^2].
$$

The sign of their difference depends on which $|C|$ strata carry the residual. For instance let $C$ equal $1$ or $1/4$ with equal probability. Within only one of the two strata let $O$ be $\pm1$ equiprobably, zero elsewhere. The target is zero either way, and the sign-to-phase variance ratio is $5/8$ when the residual lives at $C=1$ and $5/2$ when it lives at $C=1/4$. Even a constant sign is compatible with both rankings.

## A codimension-one obstruction for a derivative

The [light-quark density in Eq. (8)](https://arxiv.org/pdf/2108.09213#page=4) is evaluated analytically from reduced eigenvalues using the sign times the derivative of $\log|\operatorname{Re}w|$. Away from zeros this is $B/|A|$ for $B=\partial_\mu A$, up to the specified choice of units. Suppose there is a regular patch where

* $A=0$ is a smooth hypersurface with transverse coordinate $x=A$,
* $\nu$ has a continuous, strictly positive density in these local coordinates,
* $|w|$ is nonzero and $B$ is continuous and nonzero on the patch.

On a compact subpatch satisfying these assumptions, the sign measure has local mass proportional to $|x|\,dx$ times tangential volume. The influence variable grows as $1/|x|$. Its first absolute moment is finite there, while its second moment contains $\int_0^\delta dx/x$. The local survival probability is of order $u^{-2}$ above magnitude $u$. For example a smoothly changing phase crossing $\pi/2$ with nonzero derivative can have precisely this behavior, although the complex determinant is nonzero.

Thus a bounded denominator weight and a well-resolved average sign do not alone establish an ordinary finite-variance error estimate for the derivative. This is a conditional mechanism. I have not established a patch with those properties and relevant sampled weight in a specific ensemble. A real observable with $B=AO$ and bounded $O$ has no such local problem. A finite difference of **logs** at fixed nonzero separation and a difference of determinants divided by the central $|A|$ have different singular sets. The [mass derivative, Eq. (6)](https://arxiv.org/pdf/2108.09213#page=4) is described as a symmetric numerical difference. The analytic argument for Eq. (8) is insufficient to identify that implementation or its tails.

## A family with an exact acceptance weight

A possible interpolation uses $q_\lambda=(1-\lambda)|A|+\lambda|w|$, $0<\lambda\le1$. Reweight both numerator and denominator by the same $q_\lambda$. For two degenerate light flavors, the two terms can be evaluated from the same complex determinant in the [acceptance calculation](sign-ensembles.md). No branch sign is needed for either absolute value. The signed measurement still needs it.

Since $q_\lambda\ge\lambda|w|$ and $Q_\lambda\le\int|w|d\nu$, one has $V(q_\lambda)\le V(|w|)/\lambda$. This removes the extra pole on the specified patch. It gives no rescue if the phase-ensemble variance itself diverges elsewhere. A proposal with positive support and the correct adjustment to the acceptance probability is essential.

If the original phase measurements include $C$ and $B/|w|$, it is possible to compare the independent-draw variances without new Markov chains. Put $H=|C|/b$, $r=B/|w|-mC$ and $\beta=\lambda/[\lambda+(1-\lambda)b]$. The normalized mixture relative to $P$ is $h_\beta=(1-\beta)H+\beta$. Consequently

$$
a^2 V(q_\lambda)=E_P[r^2/h_\beta],\qquad
\frac{d^2}{d\beta^2}E_P[r^2/h_\beta]=2E_P[r^2(1-H)^2/h_\beta^3]\ge0 .
$$

For a finite phase second moment this function is convex for $\beta>0$. If $E_P[r^2(H-1)]\le0$, the derivative at one is nonpositive, so sampling $P$ already minimizes the independent-draw variance in this family. If that derivative is positive and the zero endpoint diverges, there is an interior minimum. No universal mixing fraction follows. The estimate of the objective can be unstable near the endpoint, and fitting it on the observations used to report precision requires accounting for selection.

## Evidence boundary and decision

[Shi and Zhang](https://arxiv.org/abs/1511.04084) introduced a bridge link for auxiliary-field Monte Carlo. [An extra-slice study](https://arxiv.org/abs/2211.06419) demonstrates the use of a secondary Monte Carlo and unbiased inverse-weight estimation for double occupancy at half filling. [The exact bridge work](https://arxiv.org/pdf/2507.08937#page=11) includes retrospective treatment of heavy tails and confines its formulation to sign-problem-free models. These are useful precedents for changing the sampling distribution to protect an observable. They do not validate a specific mixture or a sign-changing QCD simulation.

For the application compare full cost times the long-run variance of the influence variable. Different $\lambda$ change acceptance rates and autocorrelations as well as independent-draw variance. Existing phase data can exclude a supposed variance advantage under stated equal-cost, equal-correlation assumptions. They cannot supply transition dynamics for the proposed ensemble. Resolve that uncertainty only when the resulting difference in total time to the requested accuracy could pay for the additional setup and sampling. Excluding a legitimate tail by clipping would change the target.
