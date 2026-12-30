# When fewer gauge fields cost more, and when the same idea pays

[Review](README.md) · [Generating functional](learned-moments.md) · [Derivative controls in code](glueball-controls.md) · [Cost of selection](decision-value.md)

A normalizing flow can propose entire configurations, precondition a Markov update, or couple a measured field to a slightly deformed ensemble. The cost logic differs across these uses. [Abbott et al.](https://arxiv.org/abs/2603.02984) test the third. Local changes in parameter space can help a derivative even when importance sampling between well-separated full distributions would fail.

## Which derivative?

For $p_\lambda\propto\exp(-S+\lambda Q)$ and an observable $O$ independent of $\lambda$, the derivative of $\langle O\rangle_\lambda$ at zero is $\operatorname{Cov}(O,Q)$. Start at $U\sim p_0$ and set $V=f_\lambda(U)$. An invertible map with Haar Jacobian gives the unnormalized weight
$$
W_\lambda=e^{-S(V)+\lambda Q(V)+S(U)}|\det J_{f_\lambda}|,\qquad
\langle O\rangle_\lambda=\frac{\mathbb E[W_\lambda O(V)]}{\mathbb E W_\lambda}.
$$
This population equality is independent of training quality. A finite empirical ratio generally has a bias, and a finite difference has a step error. Assume $f_0$ is the identity and $v=\partial_\lambda f_\lambda|_0$. The derivative of the log weight is $L=Q+\operatorname{div}v-vS$, where $vS$ denotes the directional derivative and divergence is relative to Haar measure. The result becomes
$$
\operatorname{Cov}(O,Q)=\mathbb E[vO]+\operatorname{Cov}(O,L).
$$
A constant $L$ removes the reweighting fluctuation, but $vO$ can still fluctuate. [The paper, Eqs. (19)–(26)](https://arxiv.org/pdf/2603.02984#page=4) relates the quality of the weights to variance reduction using an additional independence approximation. An effective sample size for the weights is insufficient to certify the error of the resulting fitted mass or matrix element. Keeping the correction is essential. [The unweighted experiment](https://arxiv.org/pdf/2603.02984#page=9) had substantially less noise and increasing bias at long separation.


## Three results from the same paper

| Calculation | Reported statistical effect | What was needed for it |
|---|---|---|
| [Pure SU(3) glueball, Sec. IV A](https://arxiv.org/pdf/2603.02984#page=8) | At $16^3\times32$, a roughly fiftyfold variance gain on the correlator. The early effective mass from $C(2a)/C(a)$ is 1.695(23) versus 1.48(15) in lattice units, with excited states still present. | A spatial plaquette sum on one source time, repeated over temporal translations. Training on $4^3\times32$, about 10,000 optimizer steps or 3,000 A100 GPU-hours in their unoptimized implementation. Approximate volume independence was tested at fixed temporal extent and lag, through spatial size 16. |
| [Two-flavor Wilson QCD glueball, Sec. IV B](https://arxiv.org/pdf/2603.02984#page=10) | $\beta=5.6$, $\kappa=0.1577$, $m_\pi$ about 600 MeV. Fig. 3 uses 1,280 fields. Correlator gain about ten. For the early effective mass the variance factors are 14 and 20 with the two determinant estimators. | Initialize from the pure-gauge model. About 1,000 further training steps with an explicit determinant on $4^3\times32$, each step about ten times as expensive. At evaluation compare naive even-odd pseudofermions to a pseudofermion flow, one hit each. |
| [Pion gluon momentum fraction, Sec. V](https://arxiv.org/pdf/2603.02984#page=11) | Two-flavor twisted mass, improved gauge action, $a\simeq0.10$ fm, $m_\pi\simeq540$ MeV. Fig. 4 uses 8,576 fields. About tenfold variance reduction against the derivative baseline using small-parameter reweighting. | The energy-momentum insertion extends over time. A mass fit on each side of the deformation at 0 and 0.002 gives a finite difference. Three pseudofermion samples. Training on $4^4$ for about 6,000 updates or 4,000 A100 GPU-hours, applied on $16^3\times32$. |

[Sec. VI](https://arxiv.org/html/2603.02984v1#S6) changes the ranking. Pure-gauge generation and measurement were so cheap that applying one flow per temporal origin **missed break-even by about a factor of five** despite the variance gain. In the dynamical glueball example the more expensive generation brought it roughly to parity. The pion example uses one transformation per field and can initialize the deformed propagator solve from the original one. The authors estimate 30–50% extra inversion cost, gains around seven for measurement-dominated work and ten for generation-dominated work, about eight for the implementation studied. These are campaign estimates. They do not establish an eightfold acceleration of a multi-GPU solver. The view of training as marginal relies on their assumed reuse and relative ensemble cost.


## A decision depends on what has already been paid for

Let $N$ be the remaining baseline field count for an error target, $g$ the marginal cost of obtaining each additional usable field, $b,f$ the respective measurement costs and $F$ the extra fixed cost of the transformed method. Use the ratio $R$ of **long-run variances of the final estimator**, including autocorrelation and shared stochastic corrections. Under linear costs and inverse-count variance, the transformed method wins if
$$
F < N(g+b) - \lceil N/R\rceil(g+f).
$$
The exact contract may require whole measurement groups or a separate minimum number of fields for covariance estimation. An already available ensemble sets marginal generation cost to zero up to exhaustion. A sunk training run need not be paid twice. Conversely, if the baseline requires additional generation beyond an archive and the alternative fits, replace $Ng$ by the cost of only the excess fields on each side. Include all measurements still needed on each field. A variance ratio at one time cannot be substituted for a long-run ratio for a correlated fit. If $R$ is uncertain, the cost of inverse ratios and their unfavorable tail matters. Inserting a mean $R$ in the denominator can make the option look too good.

[The comparison of inversion directions](https://arxiv.org/html/2603.02984v1#S3) gives another lever. At the linearized level $\partial D^{-1}=-D^{-1}(\partial D)D^{-1}$. Sequential inversion through one of $n$ insertions uses $1+n$ propagator inversions in the example. Going through the sinks costs $1+n_{\rm sink}$ and permits further contractions without new inversions. Multiple right-hand sides, device memory, source groups, solver accuracy and the storage of reusable fields can reverse an ordering by count. This is the same scheduling issue as in [contraction planning](contraction-planning.md).

[The subsequent generating-functional method](learned-moments.md) changes the estimator itself. [A small Schwinger–Dyson basis](local-controls.md) changes the price per application. Both developments bear directly on the earlier negative pure-gauge result. Transferring the earlier cost factor to either one would be unjustified.
