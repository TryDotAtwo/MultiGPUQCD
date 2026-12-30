# Spectral uncertainty and the price of choosing an operator from noisy data

[Review](README.md) · [Kernel span](spectral-span.md) · [Two-time matrix theorem](two-time-matrix.md) · [Gauge statistics](statistics-and-master-fields.md)

An interval over admissible spectra and a confidence interval over repeated gauge samples answer different questions. A numerical projection onto a positive cone can also give a good central curve with no bound attached. Confusing these outcomes can make a computation look complete prematurely.

## What has actually been tested?

* [Lawrence, §§II–III](https://arxiv.org/pdf/2408.11766) poses the feasible range of a linear spectral target as a convex problem and constructs dual inequalities. The objective is the smeared functional rather than pointwise recovery of a spectral density. [Mutzel and Tilloy, Fig. 1](https://arxiv.org/pdf/2606.09791#page=4) show the direction of the approximation error. A finite set of allowed energy atoms restricts the primal and can give a range that is too narrow. Bounding the kernel on intervals with constant or affine envelopes can enclose the continuous problem from outside. The data-consistency threshold is a separate input, discussed after their Eq. 10.
* [Abbott et al., Fig. 3 and discussion](https://arxiv.org/pdf/2605.20509#page=13) consider a **toy** HVP-like kernel, 20 times, an explicit gap 0.05 in model units and either one or two operators. Bounds are comparable for larger input errors. The matrix becomes more informative at smaller errors. The normalization of noise across different matrix sizes matters. The discussion of reflection positivity in [§VIII](https://arxiv.org/pdf/2605.20509#page=16) limits how a continuum spectral assumption can be used on improved lattice actions.
* [Abbott et al., §§VII A–B and Appendix B.5](https://arxiv.org/pdf/2611.23982#page=17) use staggered data including a kaon example on 1,352 configurations at $a\simeq0.12$ fm with 32 source times. The signed convention has a positive contribution from the other tower at **odd** times. A shifted Hankel moment matrix is then positive. In the vector example, point and smeared operators form a $2\times2$ matrix at $a\simeq0.15$ fm, 9,362 configurations, 48 loose solves per configuration. [Figs. 3–4](https://arxiv.org/pdf/2611.23982#page=18) distinguish the objective nearly reaching its minimum after about 25 iterations from reaching a $10^{-20}$ duality gap in about 60 iterations. The 200 MeV Gaussian-smoothed curves obtained after projection and Lanczos are explicitly estimators. The paper does not present those curves as bounds.
* [Their Figs. 9–10](https://arxiv.org/pdf/2611.23982#page=22) instead test calibrated intervals in repeated **mock** experiments. Fig. 9 uses 1,000 experiments at fixed $N=10^4$ for 68% and 95% targets. Empty sets count as failures. The observed conically calibrated coverage there agrees statistically with its target. These are different inputs from the vector example.
* [Lehner, Eqs. 10 and 15–16, Fig. 3](https://arxiv.org/pdf/2611.24374#page=6) uses a relative $\Delta\chi^2=1$ interval from the best positive fit on a grid, a jackknife for its center and the larger of half-width and jackknife error as total uncertainty. In tests with 1,000 ensembles of 50 Gaussian samples, times 3–8, a sharply smeared step on a two-state truth covered only $0.60\pm0.015$ at relative noise $10^{-2}$. Some intervals outside the input window covered nearly all trials. The paper distinguishes covariance estimation effects from a nonvanishing ambiguity in exact data. These tests and the previous calibration do not share the same interval construction, target or statistical model.

A signed convention must be read from the operator. For example the fitted staggered phase in [Bazavov et al., Eq. 4](https://arxiv.org/pdf/2412.18491#page=3) gives positive addition at even times. Taking a parity subsequence can remove an oscillating sign at known good anchors. It cannot remove a backward exponential, guarantee amplitude positivity at finite spacing, or by itself determine the other parity.

## An exact robust result with two matrices

Can one still use a small operator subspace when the optimal direction is uncertain? Under the forward conditions of the [two-time theorem](two-time-matrix.md), **one additional fixed direction suffices for a sharp worst-case lower bound over a compact convex set of matrix pairs**, with a limiting qualification at singular boundaries. The set must describe the simultaneous information available. This result does not require a new independent data set just to define a direction.

Keep the theorem's nontrivial weights, fixed operator $q\ne0$, gap, time spacing and notation $g,p_s,f_s$. Write
$$
f_s(x)=a_s+b_s x+\frac{c_s}{p_s-x},\qquad c_s>0 .
$$
Use the unnormalized output $\sum_k w_k q^\dagger M_k q$. Let $M=(M_0,M_1)$ vary in a nonempty compact convex $\mathcal U$ with $0\preceq M_1\preceq M_0$. For any $0<s<1$ and operator vector $y$, define the **linear** function of the data
$$
L_{s,y}(M)=q^\dagger(a_s M_0+b_s M_1)q
+c_s\left(2\mathrm{Re}\, y^\dagger M_0 q-
y^\dagger(p_s M_0-M_1)y\right).
$$
Denote by $F(M)$ the exact lower endpoint for those data, allowing the compact transfer support $[0,1]$. Completing the square gives
$$
F(M)=\sup_{s,y}L_{s,y}(M).
$$
For nonsingular $M_0$ the best $y$ at fixed $s$ is $(p_s M_0-M_1)^{-1}M_0 q$. At a singular $M_0$ work on its range. Every feasible $M_k$ vanishes on the null space by positivity. If $q$ projects to zero the output is zero.

Then
$$
\boxed{\displaystyle
\min_{M\in\mathcal U} F(M)
=\sup_{s,y}\ \min_{M\in\mathcal U} L_{s,y}(M).}
$$
This equality is stronger than a lower estimate obtained by fixing one direction. Taking a supremum of linear functions by itself would **not** justify the exchange for a nonconvex family of certificates.

### Proof

First suppose $0\prec M_1\prec M_0$ throughout the compact set. At any minimizing $M^*$, the maximizing $s^*$ is unique by the weighted-mean equation in the two-time theorem. The vector $y^*$ is unique as well. In a neighborhood of $M^*$ all relevant $s$ lie in a fixed closed subinterval of $(0,1)$ by continuity of the extreme generalized eigenvalues. The maximizing $y$ is locally bounded by the displayed inverse. Consequently maximizers at nearby data converge to $(s^*,y^*)$.

For a direction $H=M-M^*$ the difference quotient of $F(M^*+\tau H)$ is bounded below by $L_{s^*,y^*}(H)$ and above by the same expression using the maximizer at the perturbed pair. Taking $\tau\downarrow0$ gives derivative $L_{s^*,y^*}(H)$. It is nonnegative since the segment remains feasible and $M^*$ minimizes $F$. Thus this **one** linear lower certificate achieves its minimum at $M^*$ and is tight there. The reverse inequality holds for every certificate separately.

For the closed boundary case mix each pair with $D=(I,I/2)$ by a fraction $\epsilon>0$. The minima $m_\epsilon$ on $(1-\epsilon)\mathcal U+\epsilon D$ converge to the original minimum $m$. The upper limit follows from convexity of $F$ at an original minimizer. Compactness and lower semicontinuity of $F$ as a supremum give the lower limit. For a certificate optimal on the interior mixture,
$$
\min_{\mathcal U}L_{s,y}=\frac{m_\epsilon-\epsilon L_{s,y}(D)}{1-\epsilon}
\ge\frac{m_\epsilon-\epsilon F(D)}{1-\epsilon}.
$$
Pass to the limit. A sequence of directions may be needed here. This argument does not prescribe adding a finite ridge to data.

## How simultaneous uncertainty enters a distributed plan

If $\mathcal U$ is **entirely** a feasible ellipsoid of real independent matrix entries $m=\hat m+Rz$, $\|z\|\le r$, each inner minimum is $l^\top\hat m-r\|R^\top l\|$ for the real coefficient vector $l$ of $L_{s,y}$. For an ellipsoid intersected with the moment cone this expression is still a conservative lower bound. Equality requires that the minimizing point be feasible or that the intersection be optimized explicitly. An empty intersection signals incompatible assumptions or a failed confidence event. The upper endpoint uses the linear chord from the two-time theorem.

For every pair inside the simultaneous region the inequalities hold for **all** choices of $s,y$. Maximization after seeing the data thus preserves the event that the true pair lies in the region. Assigning a separate pointwise error to a direction chosen from the same noise does not have this property. For instance, selecting the largest among $b$ independent unbiased unit normal offsets turns a fixed one-sided coverage $\Phi(z)$ at threshold $z$ into $\Phi(z)^b$ for that comparison. The joint region, covariance estimator, treatment of time autocorrelation, gap and spectral assumptions need their own justification.

The linear certificate only reads bilinears in $q,y$. If the full joint region has already been constructed and projected onto those bilinears, the robust result for a given target can be retained with that information. A fresh covariance for a reduced measurement, derived without the original constraints, can give a different region. Forming the original region, selecting combinations, and combining cross-terms across device owners may outweigh savings. A useful comparison is time to a stated interval width **and** coverage under the same physics assumptions. Reducing the interior-point duality gap when the uncertainty is set by a missing observable has little value.
