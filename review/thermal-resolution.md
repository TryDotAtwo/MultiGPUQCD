# What more statistics can settle about a transport limit

[Review](README.md) · [Measurements](sphaleron-rate.md) · [Midpoint identities](thermal-kernel.md) · [Finite-lag bounds](thermal-quadrature.md)

The estimator $\Gamma=F(0)$ and a positive-width spectral average are different inverse problems. Consider exact positive-frequency integrals $C_j=\int K_j F$ at a finite set of distinct **absolute** offsets $d_j$ from the thermal midpoint, $0\le d_j<1/(2T)$,

$$
K_j(\omega)=\frac{\omega\cosh(d_j\omega)}{2\pi T\sinh(\omega/(2T))}.
$$

The kernels have finite limits at zero. We use the sign and normalization of the [full-QCD rate study](https://arxiv.org/pdf/2308.01287#page=2), in the regime where the Euclidean spectral relation holds. What can be established without assuming a parametric line shape?

## Smooth positivity and a known ultraviolet tail are still insufficient

Suppose a feasible $F$ is smooth, even near zero, nonnegative, and strictly positive on an open interval inside $(0,\Omega)$ where changes are allowed. Keep the entire tail $\omega\ge\Omega$ fixed. For **every** $H\ge0$ there is another smooth positive-or-zero spectrum with the same data, the same tail and $F(0)=H$.

* On the open interval the vector of kernels spans the full data space as $\omega$ varies. A dependence would give an analytic identity $\sum_j a_j\cosh(d_j\omega)=0$. Even derivatives at zero give the Vandermonde equations on the distinct $d_j^2$. Hence one can choose as many interior points as observations with invertible evaluation matrix.
* Replace the point evaluations by integrals against fixed smooth, nonnegative bumps of mass one in small disjoint neighborhoods of these points. The matrix remains invertible by continuity. On these supports the original spectrum has a positive lower bound.
* Near zero use a smooth even cutoff $\chi_\delta$ equal to one close to zero and zero outside $|\omega|<\delta$. Replace $F$ by $(1-\chi_\delta)F+\chi_\delta H$, with $0\le\chi_\delta\le1$. The perturbation of each datum is $O(\delta(\sup_{[0,\delta]} F+H))$. For each $H$ make it arbitrarily small by reducing $\delta$.
* Cancel the finite vector of perturbations exactly using the fixed inverse matrix and the interior bumps. Their coefficients tend to zero. Thus positivity, smoothness and the prescribed tail are preserved.

The argument works for any finite number of additional continuous linear integral constraints for which there is such a full-rank interior patch. It does not cover a singular constraint that fixes the limit, a finite-rank extremal measure, or an independently justified uniform regularity bound. It concerns a continuum limit with a density. Evaluating a finite-volume line spectrum at zero requires a separate prescription.

Consequently even vanishing statistical errors on these lags do not certify a pointwise rate. A small perturbation in the above construction also has arbitrarily small integral against any fixed finite set of bounded smearing kernels. Good agreement across those widths alone cannot resolve the limit.


## What a justified curvature bound would buy

To quantify one possible extra assumption, suppose the data outside $[0,\Omega]$ have been subtracted exactly. On this interval allow absolutely continuous $F'$ with $F'(0)=0$, $|F''|\le M$ almost everywhere, an unknown constant level, and no matching conditions at the right endpoint. Let the additive data error belong to $E=\{\Sigma^{1/2}z:\|z\|_2\le r\}$. These are deterministic assumptions for the next statement. Neither a value of $M$ nor a coverage level is inferred from the same few time lags.

Define column vectors
$$
b=\int_0^\Omega K(\omega)\,d\omega,\qquad
J(s)=\int_s^\Omega(\omega-s)K(\omega)\,d\omega .
$$

The data are $Y=b F(0)+\int_0^\Omega J(s)g(s)\,ds+e$ with $g=F''$ and $e\in E$. For a linear estimate $a^tY$ the normalization $a^t b=1$ is necessary for a finite uniform error. Its worst absolute error is exactly

$$
M\int_0^\Omega |a^tJ(s)|\,ds + r\sqrt{a^t\Sigma a}.
$$

The first term follows by integrating twice and interchanging integrals. Choosing $g$ of the sign of $a^tJ$ at maximal allowed magnitude attains it. The ellipsoid's supporting point gives the second term with matching sign. A sufficiently large constant level makes such examples nonnegative.

The infimum of this convex expression over $a^tb=1$ is the **global minimax absolute error**, even allowing nonlinear estimators for this class. To see this, write $S=\{\int Jg+e: |g|\le M,\ e\in E\}$. This set is convex, centrally symmetric and compact by weak-star compactness of the bounded ball in $L^\infty$ and integrability of $J$. Let $R=\max\{t\ge0:tb\in S\}$. Every normalized linear estimator has support value at least $R$. Separating $(R+\epsilon)b$ from $S$ for arbitrary $\epsilon>0$ gives a separating vector with positive dot product against $b$, which after normalization has support value below $R+\epsilon$.

Conversely choose $g,e$ realizing $Rb$. Models with levels $U-R$ and $U+R$, with opposite pairs $(g,e)$ and $(-g,-e)$, give exactly the same $Y=bU$. For $U\ge R+M\Omega^2/2$ both spectra are nonnegative. Every estimator incurs error at least $R$ on one of them. This proves the claim. If the value or derivatives must match an ultraviolet model, or an independent upper limit on the level applies, the linear expression remains a bound under restriction but the sharpness proof may fail.


## Relevance to measurement design

[The survey of smeared spectral functions](https://arxiv.org/pdf/2609.02239#page=2) distinguishes smearing that defines an observable from smearing as a regulator, and explicitly leaves out the thermal case. [The thermal photon and dilepton review](https://arxiv.org/pdf/2508.08770#page=5) discusses the prior information introduced by reconstruction methods. [The Lattice 2025 sphaleron plenary](https://arxiv.org/pdf/2603.01577) summarizes the rate program. The calculation here applies optimal recovery to its zero-frequency question. For the connection between deterministic recovery and **statistical** minimax estimation in Gaussian noise see [Donoho](https://web.stanford.edu/dept/statistics/cgi-bin/donoho/wp-content/uploads/2018/08/SEOR.pdf). The ellipsoid argument proves a worst-case statement conditional on a set. It does not supply a probability distribution for spectra or errors.

For example a globally valid curvature bound on the entire half-line would imply $|M_\sigma-F(0)|\le M\pi^2\sigma^2/4$ by the [target's second moment](thermal-kernel.md). A local bound cannot be extended through the perturbative tail by that formula. For a signed reconstructed kernel even normalization and a small signed second moment are insufficient, since cancellations can conceal a large error. The integrated absolute kernel in the expression above tests that issue directly.

For a proposed measurement program, first separate the error remaining at $r=0$ from the cost of reducing the statistical part. For finite lags and $M>0$, the former is positive in this model. Indeed $a^tJ=0$ identically implies $a^tK=0$ by differentiation and hence $a=0$. Thus the integral defines a norm in finite dimensions, bounded away from zero on $a^tb=1$. A requested global guarantee below that floor requires different information. Above the floor, compare actual changes of the joint error region per full measurement cost, including the correlations induced by using the same fields for many lags. Neither an additional GPU nor a faster solve changes the identifiability argument. If a physical bound on curvature is unavailable, report the width-dependent quantity and any model dependence of a zero-width inference.
