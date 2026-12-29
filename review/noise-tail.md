# Can more weight samples rescue a singular correlator?

[Review index](README.md) · [What CLS measured](wilson-reweighting.md) · [Corrected measurements](corrected-measurements.md) · [Block statistics](reweight-counts.md)

A small error on a weight averaged over all fields can coexist with very poor precision in a weighted observable. Here is a conditional test of the mechanism. It gives an obstruction even to a predictor with perfect knowledge of the troublesome eigenvalue. It makes no claim that a particular CLS ensemble has a divergent variance.

## Competing responses to exceptional fields

* [Bali et al., App. G, especially Eqs. G.5–G.6](https://arxiv.org/pdf/2211.03744#page=116) use more random sources where precision would otherwise be poor. They explicitly discuss predicting the needed count from existing samples to avoid stopping on a favourable fluctuation. They also integrate a fitted model for the logarithm of the exponent variable and compare to direct averaging on C101. Approximate log-normality is an empirical model. The error on the numerical integral alone does not bound model bias.
* [Kuberski, §§2.1–2.3 and 4.1](https://arxiv.org/pdf/2306.02385#page=4) compares frequency splitting, extra noise and computing the most influential factors spectrally. Prior frequency splitting substantially reduced large relative errors at increased cost. On the fields examined, a few modes could remove severe fluctuations before adding noise. Eq. 2.8 gives the one-draw determinant variance. For independent averages the variance is divided by the number of draws.
* [Shi and Zhang](https://arxiv.org/abs/1511.04084) change the sampled measure using an extra imaginary-time link in auxiliary-field fermion Monte Carlo. [Yunus and Detmold, §§I–III](https://arxiv.org/pdf/2205.01001) analyze exceptional configurations in lattice field theory and demonstrate remedies in simpler models including Gross–Neveu. The transferable question concerns **integrability of the second moment under the simulated measure**. Their demonstrations do not by themselves answer it for improved Wilson correlators.

## A one-mode calculation for the second twisted-mass scheme

Let $u=|\lambda|>0$ and $\mu>0$ be fixed. On one Hermitian Schur eigenmode the exact factor is

$$w=\frac{u^2(u^2+2\mu^2)}{(u^2+\mu^2)^2}\sim\frac{2u^2}{\mu^2}.$$

For standard complex Gaussian noise, $X=|\eta_\lambda|^2$ is exponential of mean one. The direct estimate $Y=\exp[-(1/w-1)X]$ satisfies

$$E[Y|u]=w,\quad E[Y^2|u]=\frac{w}{2-w},\quad
\frac{\mathrm{Var}(Y|u)}{w^2}=\frac{(1-w)^2}{w(2-w)}.$$

These formulas follow by a scalar integral. At small $u$, typical contributions can be tiny although the **relative** variance grows like $\mu^2/(4u^2)$. An $O(w)$ fraction of draws with $X=O(w)$ contributes an order-one fraction of the expectation.

Suppose the centred observable times the other exact factors has magnitude comparable to $u^{-2}$ near a simple zero. For example, two inverse propagator factors allow this pole when the residues do not vanish or cancel. Assume the simulated marginal density there is comparable to $u^\beta$ with $\beta>-1$. Two-sided comparability means upper and strictly positive lower bounds by constants times the model, locally. This is a hypothesis about the simulated, regulated ensemble, with no assigned exponent. It can also be applied to a conditional second moment of the residue with corresponding bounds.

The exact weight makes this part of the ratio influence bounded. With $n(u)$ independent direct noise samples fixed conditional on the field, the **extra conditional variance** instead scales as $1/[n(u)u^2]$. Independent noise between fields contributes this term at lag zero even when the fields are correlated. At a fixed count it is integrable exactly for $\beta>1$. The mean still exists for $\beta>-1$. This separates three questions, existence of a mean, ordinary Monte Carlo error scaling, and effective mixing.

## Even an oracle may fail at finite mean work

For any positive allocation $n$ let $v(u)$ be the single-draw conditional variance contribution and $c(u)$ the marginal cost per draw. By Cauchy–Schwarz,

$$
E[nc]\ E[v/n]\ \ge\ (E\sqrt{cv})^2 .
$$

With bounded positive cost near zero, $E\sqrt{cv}$ contains $\int_0^\epsilon u^{\beta-1}du$. For $-1<\beta\le0$ **no choice of the number of direct samples alone** gives both finite expected work and finite extra variance. A constant lower bound on cost suffices for this negative result. For $\beta>0$ and bounded cost the local continuous optimum is proportional to $1/u$ and rounding up does not change integrability. This is a local statement, with no implication about other singularities.

More generally, take a centred pole $u^{-p}$ and cost comparable to $u^{-q}$. Then $v\asymp u^{2-2p}$. The exact-weight second moment requires $\beta>2p-5$, a fixed number of direct draws requires $\beta>2p-3$, and the allocation bound requires $\beta>p+q/2-2$. With at least one draw one must also have $\beta>q-1$ for finite work. When the latter two conditions hold, taking the ceiling of a positive multiple of $\sqrt{v/c}$ suffices locally for the extra variance and the work. No measurement has fixed $p,\beta,q$ for the applications above. Fermion antisymmetry, flavour contractions, source averaging, vanishing residues and level repulsion can all change the relevant powers.

## Which alternatives can change the power law?

**A fitted distribution.** Consider the infinite-statistics version of fitting a Gaussian to $\log s$ and integrating $e^{-s}$, as in [Bali et al., Eqs. G.2, G.5–G.6](https://arxiv.org/pdf/2211.03744#page=117). In the one-mode case $s=A X$, $A=1/w-1$. The fitted log mean is $\log A+E\log X$ and its variance is independent of $A$. The fitted $s$ thus has the law $A Z$ with $Z$ a fixed log-normal. Its inferred weight is smaller than every inverse power of $A$ as $A\to\infty$. Indeed for any $d>0$,

$$
E e^{-A Z}\le (d/e)^d A^{-d} E Z^{-d}
$$

and all the negative moments exist. The true weight is $1/(1+A)$. Even an exactly integrated, perfectly fitted pair of log moments can therefore give a relative estimate tending to zero in this limit. The finite-ensemble agreement reported for C101 can coexist with this obstruction to generalizing the fit. Near a suspected isolated pole, consult the small-$s$ tail or separate the offending mode.

**Independent factorization.** Suppose the same scalar contribution is split into $J$ positive factors $e^{-x_i}\le1$, $\sum x_i=L=-\log w$, with one independent Gaussian draw per factor. The log of one plus relative variance of the product is

$$\sum_i f(x_i),\qquad f(x)=x-\log(2-e^{-x}).$$

Since $f''(x)=2 e^{-x}/(2-e^{-x})^2>0$, equal log factors minimize this expression at fixed $J$. For fixed $J$, $J f(L/J)\sim L-J\log2$ at large $L$, more precisely their difference tends to zero. The original singular power survives. To keep the minimum bounded as $L\to\infty$ requires $J$ at least of order $L^2$, and that order suffices. A bounded minimum forces $L/J\to0$ since $f(x)/x$ is bounded below away from zero for $x$ away from zero. Then $f(x)=x^2+O(x^3)$ gives the result. In this idealized scalar problem $\log^2(1/u)$ is locally integrable against every density power above $-1$. Thus a change in factorization can succeed where independent repeats of a single unsplit estimator cannot.

This is an oracle envelope. A common ladder in twisted mass cannot generally equalize all eigenvalue contributions, and the costs of the shifted solves vary. A fixed ladder ending at zero still contains the singular final factor. Knowing the exact offending eigenvalue could make explicit spectral treatment cheaper already.

**Spectral removal.** Exact projection takes $w$ out of the stochastic piece. With an inexact basis, the cross blocks need treatment. For positive definite matrix $M$ and any orthogonal split write its blocks as $A,B,B^\dagger,C$. Then, for $Z=A^{-1/2}BC^{-1/2}$,

$$\det M=\det A\,\det C\,\det(I-Z^\dagger Z).$$

This is the Schur correction in [Kuberski, Eqs. 2.11–2.15](https://arxiv.org/pdf/2306.02385#page=5). Dropping it overestimates $\det M$ unless $B=0$, and reverses the bias for its reciprocal. If $\|Z\|_2\le r<1$, the missing log magnitude lies between $\|Z\|_F^2$ and $\|Z\|_F^2/(1-r^2)$ by integrating $1/(1-x)$ on each squared singular value. A small absolute off-block residual can be insufficient near singularity. A cheap solver deflation space cannot automatically replace eigenvectors in a determinant.

## Consequence for allocating devices

A large number of independent sources is often easy to parallelize. That says nothing about this tail. First use any retained mode, residual and joint weight–correlator data to distinguish source variance, local poles, correlations with rare signs and long gauge autocorrelations. Multiple noise estimates on a field can identify a conditional component. More streams address a different component. A rule based on a pilot needs a valid conditional estimator, for example fresh independent draws of the planned count or a separately justified inclusion rule. Stopping on an apparent reduction in sample error can bias the mean.

Where the scalar obstruction applies, prioritize changing the estimator or simulated measure, preserving the target and correction. Where it does not, compare admissible combinations including the costs of learning the spectrum and moving the vectors. Treat tail hypotheses as uncertain when the available history does not distinguish them. A single removed outlier or a reduction in kernel time cannot resolve that uncertainty.
