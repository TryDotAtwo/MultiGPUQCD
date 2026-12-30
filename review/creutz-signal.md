# A conserved Creutz ratio and a vanishing signal

[Review](README.md) · [Annealing controls](annealing-controls.md) · [Multilevel measurements](multilevel-measurements.md)

[Aarts et al., Eqs. (49)–(53)](https://arxiv.org/pdf/2611.03530#page=7) show that independent link heat flow damps the mean normalized trace of an edge-simple loop $\Gamma$ in representation $r$ by a perimeter factor,

$$
 \mu_\Gamma(\tau)=e^{-\tau C_2(r)P_\Gamma/2}\mu_\Gamma(0).
$$

Each distinct link appears once. Acting on it with the group Laplacian contributes its negative quadratic Casimir. Summing gives the exponent in the paper's convention. This argument does not extend unchanged to paths reusing a link or to the interacting Wilson gradient flow.

In the Creutz combination $-\log(\mu_{R,T}\mu_{R+1,T+1}/(\mu_{R+1,T}\mu_{R,T+1}))$ the perimeter terms cancel. Yet [Fig. 18 and Sec. VI F](https://arxiv.org/pdf/2611.03530#page=19) show loss of this cancellation in forward measurements and rebuilding of the signal during learned generation. At exactly Haar the four means are zero. The expression is then undefined, distinct from its limit at finite times.

## How much noise can shared fields cancel?

Consider the ordinary plug-in estimate from $n$ independent fields, with real normalized fundamental traces and positive means at finite time. At fixed $\tau$ let $\Sigma_\tau$ be the one-field covariance of the four measured traces or their translation averages. Define $g_i=\pm1/\mu_i(\tau)$ with signs from the combination above. The asymptotic variance coefficient of the joint central limit theorem is $g^\top\Sigma_\tau g$. This formulation keeps all covariances. It presumes the means can be resolved, since otherwise taking real logarithms of the sample averages can itself fail.

Take a fixed finite lattice, four nonwrapping rectangles with distinct link supports and simple edges. Include $M_i$ equally weighted translates per shape if desired, counting each support only once. Under product Haar, distinct supports have zero covariance. Integrating a link appearing in just one trace kills both the trace and its conjugate. A single loop product is Haar. By character orthogonality the variance of its real normalized trace is $v=1/(2N_c^2)$ for U(2) or SU(3), and $v=1/N_c^2$ for SU(2) whose trace is real. Thus $\Sigma_\tau$ tends to the diagonal with entries $v/M_i$ as the independent heat kernels approach Haar.

There is a unique largest perimeter $P_*$, for $(R+1,T+1)$. Hence

$$
 \lim_{\tau\to\infty} e^{-\tau C_2(r)P_*}g^\top\Sigma_\tau g
 =\frac{v}{M_*\mu_*(0)^2}.
$$

To see this, divide all four gradient components by $e^{\tau C_2(r)P_*/2}$. The smaller three vanish and all covariance entries are bounded. In the regime where linearization is accurate, the field count for a fixed small standard error grows exponentially in $\tau P_*$. Moving the four measurements onto the same GPUs cannot cancel the leading term. The statement uses the large-sample coefficient first, then large diffusion time. It does not assert a uniform central limit theorem or a lower bound for all estimators.

## When the forward measurement can be removed

If the original fields are retained and the question only concerns the exact forward means, the conditional mean given a starting field is the same perimeter factor times its original loop. Average those values, or compute the ratio directly from the starting means. No random forward paths or late-time noise need to be generated for that calculation. This follows from the heat semigroup, not merely an empirical fit to the decay. It does not test a discretized generator, assess an approximate reverse process or create independent samples of the starting ensemble. Those are different uses of the loops and can still require actual evolution.
