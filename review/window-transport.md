# Changing the Gaussian constraint without generating a new ensemble

[Review](README.md) · [Constrained finite-density calculations](density-windows.md) · [Finite-data ambiguity](finite-angle-information.md)

**Question.** How much of a feature in a constrained effective potential is tied to the width of its window? The following identities give a one-way test using existing estimates. They do not turn a finite Taylor expansion into a controlled prediction at large baryon chemical potential.

## What the Gaussian constraint measures

Use $z=\mu_B/T$ and $v=(LT)^3$. Let $m_z$ be the pushforward of the unnormalized gauge measure by a fixed real order parameter $\phi$. It must be the same function of the field throughout the continuation. With stiffness $P>0$ define $t=1/P$ and the *normalized* Gaussian $G_t$ of variance $t$. Include its prefactor when comparing different widths. Write

$$
\rho_t(c,z)=\int G_t(c-\phi)\,dm_z(\phi),\qquad
Z(z)=\int_{\mathbb R}\rho_t(c,z)\,dc .
$$

The second equality holds for every $t$ by integration, even for an absolutely integrable complex measure. It is the basis of the [Gaussian density-of-states identity](https://arxiv.org/pdf/2101.03383#page=2). At $z=0$ with positive base weights one can generate the normalized law of $c$ by drawing $\phi$ and adding independent noise of variance $t$. This increases the variance by $t$ and leaves cumulants of order three and higher unchanged whenever they exist.

For the positive case differentiation of the Gaussian yields

$$
\partial_c\log\rho_t=\frac{\langle\phi\rangle_c-c}{t},\qquad
\partial_c^2\log\rho_t=\frac{\operatorname{Var}_c(\phi)-t}{t^2}.
$$

These are Gaussian posterior identities of the type discussed by [Efron](https://statistics.stanford.edu/technical-reports/tweedies-formula-and-selection-bias). The first identity is the force integrated in [Eq. (10) of the 4HEX study](https://arxiv.org/pdf/2611.37783#page=3). The second follows by differentiating the conditional mean, which gives $\operatorname{Var}_c(\phi)/t$. Zero curvature of $-\log\rho_t/v$ at a stationary point says that the conditional variance equals the imposed noise variance. It does not suffice to prove criticality. Positivity and this conditional interpretation need separate justification after continuation to real chemical potential.

For example let $\phi=\pm a$ with equal probability in a finite system. Up to an additive constant the negative log density is

$$
U_t(c)=\frac{c^2}{2t}-\log\cosh(ac/t).
$$

At $t=a^2$ the quadratic term at zero vanishes and the quartic coefficient is positive. For $t<a^2$ the origin is a maximum and two minima appear, since $a\tanh(ac/t)-c$ starts with positive slope and crosses zero once on the positive axis by strict concavity. For $t\ge a^2$ the sole minimum is at zero. No parameter of the underlying two-state measure changed.

There is also a volume issue. Suppose $\phi\in[l,u]$ and compare $c$ in a fixed bounded interval. On that set suppose $|\phi-c|\le B$. Relative to $Z(0)G_t(0)$ the positive constrained integral lies between $\exp[-PB^2/2]$ and one. Hence the **entire variation** of $-\log\rho_t(c,0)/v$ there is bounded by $PB^2/(2v)$. If $P=o(v)$ it vanishes uniformly. An intensive rate function inferred from the proxy at larger volumes must specify how the constraint scales. This bound does not prescribe the stiffness for a finite box, or rule out subextensive interface physics.

A useful precedent is [tethered Monte Carlo, Eq. (28)](https://arxiv.org/pdf/1107.2096#page=10). Its linear Gaussian bath gives the penalty $(M-\widehat M)^2/(2N)$ for extensive magnetization. In intensive variables the stiffness is $N$. The quadratic bath in Eq. (27) gives another kernel. In the [hexagonal Hubbard calculation, Eq. (20)](https://arxiv.org/pdf/2006.04607#page=4) Gaussian smoothing connects a periodic auxiliary density to the imaginary-potential partition function. That model-specific identification is separate from the following composition property.

## Transport to a softer constraint

For $s>0$ Gaussian variances add. Thus $\rho_{t+s}=G_s*\rho_t$ at each $z$. Differentiate before taking logarithms. Suppose the required derivatives exist under the integral, the constrained measure is even in $z$ at each center, and write $\chi_j(c)=v^{-1}\partial_z^j\log\rho_t(c,0)$. The four fields to convolve are $\rho_t(c,0)$ multiplied in turn by

$$
1,\qquad v\chi_2,\qquad v\chi_4+3v^2\chi_2^2,\qquad
v\chi_6+15v^2\chi_4\chi_2+15v^3\chi_2^3 .
$$

They are the raw derivatives of orders 0, 2, 4 and 6. Normalize the convolved derivatives by the convolved zeroth field, then invert these triangular relations. Equivalently, for a new center $b$ take expectations under the law of the previous center with density proportional to $G_s(b-c)\rho_t(c,0)$. The new log derivatives are

$$
\begin{aligned}
\widetilde\chi_2(b)&=E[\chi_2],\\
\widetilde\chi_4(b)&=E[\chi_4]+3v\,\operatorname{Var}(\chi_2),\\
\widetilde\chi_6(b)&=E[\chi_6]+15v\,\operatorname{Cov}(\chi_4,\chi_2)+15v^2\,\kappa_3(\chi_2).
\end{aligned}
$$

This is why convolving fitted susceptibilities separately can lose a leading volume contribution. A common normalization of $\rho_t(c,0)$ cancels. Unknown *relative* normalizations between windows do not. With nonzero odd constrained derivatives one must use the full product recurrence for derivatives of an exponential. The same integral applied over all original centers, without $G_s$, gives the unconstrained susceptibilities.

## When are existing data sufficient?

* Going from a tighter constraint to a looser one is smoothing. Inverting it would amplify Fourier noise by $\exp(sk^2/2)$ at wavenumber $k$. A finite grid of noisy values does not justify this inversion.
* For known $\phi\in[l,u]$ the fraction of a positive measure outside a measured range $[A,B]$ in $c$ is at most
$$
\max_{x\in\{l,u\}}\left[\Phi((A-x)/\sqrt t)+\Phi((x-B)/\sqrt t)\right],
$$
  where $\Phi$ is the standard normal CDF. The bracket is the conditional missing probability and increases away from the midpoint. A bounded observable changes by at most its range times the missing fraction when restricting and renormalizing. A small missing probability at zero density does not bound a large signed derivative, a narrow conditioning event, or a strongly reweighted tail. Those require bounds on the corresponding weighted integrals. Quadrature and interpolation within the sampled range are separate errors.
* Preserve the common gauge resamples, correlations between centers if exchanges were made, and stochastic-source corrections. Products of noisy estimators in the displayed raw derivatives need the same care as [trace products](mixed-noise.md). A collection of pointwise means and marginal error bars does not specify their uncertainty.
* Integration of each transported raw derivative over the full line must recover its original integral. A discrepancy at retained order points to normalization, numerical coverage or estimator handling. A discrepancy **beyond** retained order can arise even with perfect input. [The heat equation gives its first terms](window-flow.md).

This is a reuse criterion. Availability of all of these inputs for any one published calculation is a separate empirical question.
