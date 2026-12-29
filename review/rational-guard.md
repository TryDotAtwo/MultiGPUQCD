# A spectral condition behind the RHMC reweighting tolerance

[Review index](README.md) · [Wilson sea corrections](wilson-reweighting.md) · [Numerical precision](precision-and-reductions.md) · [OpenQCD on GPUs](openqcd-and-tuning.md)

**Finding.** In a public openQCD 2.4.2 snapshot, one can justify a particular series-remainder estimate under an interval hypothesis and exact applications. Outside that interval the test can pass with a large error. An independent issue is the accuracy and cost of the shifted solves. A rational reweighting job exposes several decisions that are hidden by quoting one residual or one Dirac throughput.

## Count the solves in an actual input

The [sample ms1 input](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/main/ms1.in#L44-L70) has two noise sources for RWRAT and degree ten on $[0.02,6.05]$. The split of six and four poles calls multishift CG on the first group and deflated SAP+GCR on the second. The input residuals are $10^{-10}$ and $10^{-11}$ respectively. These are example settings. The [contract](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L36-L83) groups poles in descending mass order and the [MPI checks](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L389-L427) require agreement on degree coverage, split and solver choices.

Let $Q=\gamma_5\widehat D$, $R=R(Q^2)$ be the normalized rational function and $Z=(QR)^2-I$. [One application of Z](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L331-L372) invokes two applications of $QR$. In each there is [one multishift call](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L237-L255) for the first group and [two opposite-mass calls per pole](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L296-L321) for the second. The [series path](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L440-L479) applies $Z$ once or twice per source.

* For both sources combined the sample takes 4, 6 or 8 multishift calls and respectively 32, 48 or 64 deflated solver calls, assuming normal returns. Count the two calls of a pair separately. [Averages in solver status](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L156-L170) do not by themselves give these multiplicities.
* The [documented extra workspace](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L85-L98) beyond solver storage is $3+n_p$ double spinor fields for a multishift group and five for a SAP group. Sequential groups in this example require the larger of nine and five. Running them concurrently alters the peak, accumulation dependencies and collective ordering.
* [Grouping these poles](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/main/ms1.c#L907-L945) changes the application of one rational function. Splitting the light determinant into independently estimated factors changes the variance of a product. A performance planner should encode both operations separately.

## What makes the truncation estimate valid?

The stochastic exponent is $\eta^\dagger[(I+Z)^{-1/2}-I]\eta$. Let $m_k=\eta^\dagger Z^k\eta$. With exact Hermitian applications, the [first four coefficients](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/update/rwrat.c#L126-L132) give

$$P_2=-m_1/2+3m_2/8,\qquad P_4=P_2-5m_3/16+35m_4/128.$$

In particular $m_{2j}=\|Z^j\eta\|^2$. The routine attempts order two then, if needed, order four. Its remainder estimate at order $2j$ is $m_{2j}\delta$ using the leading word of the norm. The code compares this with $10^{-8}$ and signals failure if the second check fails. The [meaning of delta](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/ratfcts/ratfcts.c#L65-L85) is the scalar uniform relative error for the full rational function on the specified interval. It is not by definition the norm of $Z$.

Assume every $|\lambda(Q)|$ present in the source lies in that interval. Since $|1-|\lambda| R(\lambda^2)|\le\delta$, the corresponding spectrum of $Z$ lies in $[-\rho,\rho]$ for $\rho=2\delta+\delta^2$. For $\rho<1$, the magnitudes $a_k=\binom{2k}{k}/4^k$ of the binomial coefficients decrease, and $|m_{2j+s}|\le\rho^s m_{2j}$. Hence

$$
|\mathrm{tail}_{2j}|\le m_{2j}\frac{a_{2j+1}\rho}{1-\rho}.
$$

For both checks it suffices that $(5/16)\rho/(1-\rho)\le\delta$, or $16\delta^2+37\delta-6\le0$ for positive $\delta$. Thus in the small-error regime the code's choice has a mathematical justification **conditional on the spectral coverage** and ignoring finite precision. The polynomial inequality derives a sufficient range, not a new physics tolerance.

## A passing check outside the approximation range

The [positive pole parameters](https://github.com/carlalozu/openQCD-2.4.2/blob/a87175c156582ec5ec3e40d44cfc20c62a2b634c/modules/ratfcts/ratfcts.c#L25-L48) make $x R(x^2)$ continuous from zero, with value zero there. At $r_a$ it is at least $1-\delta$. If $0<\delta<4\times10^{-8}$ there is thus a positive $x<r_a$ at which $xR(x^2)=1/\sqrt 2$. On such a spectral component, $Z=-1/2$. For a unit input in it the order-two test gives $\delta/4<10^{-8}$. Yet the exponent is $\sqrt2-1$ and the approximation is $11/32$. The absolute error is about **0.07046**. The strict inequalities persist on a neighbourhood. This is a scalar spectral counterexample to an unconditional certificate, without claiming that the particular sample input, a CLS field or a measured Gaussian draw realized it.

A zero-extra-application necessary check is $m_2\le\rho^2\|\eta\|^2$ and, if available, $m_4\le\rho^2 m_2$. Violations beyond numerical error flag a problem with the premises. Passing cannot establish coverage. An arbitrarily small projection on an outlying mode can evade the tests. [Kuberski, §§3–4](https://arxiv.org/pdf/2306.02385#page=9) shows why a physical near-zero mode matters and how to take its contribution out before expanding the remainder. This procedure also requires treating the high endpoint and controlling projector error. The sign of the determinant is separate.

## Budget the error of a grouped application

A way to compare the two solver routes follows directly from their residuals. Let $A$ be the rational normalization, $r_i$ its partial-fraction residues and $\mu_i>0$ the shifts. Assume the full relevant spectrum has $l\le|\lambda(Q)|\le h$. Define

$$g_i=\max_{l\le x\le h}\frac{x}{x^2+\mu_i^2}.$$

Evaluate the function at $\mu_i$ clipped to $[l,h]$ by differentiating it. Even without this enclosure $g_i\le 1/(2\mu_i)$. For the multishift route, the contribution of a true residual $d_i=b-(Q^2+\mu_i^2)\widehat y_i$ to the error in $QR b$ is bounded by $|A r_i|g_i\|d_i\|$.

For the paired route, absorb the unitary $\gamma_5$ operations into the Hermitian convention. Let $d_+=b-(Q+i\mu_i)\widehat z$, $d_-=\widehat z-(Q-i\mu_i)\widehat y_i$. The normal residual is $d_++(Q+i\mu_i)d_-$. Since $\|Q(Q-i\mu_i)^{-1}\|\le1$, the corresponding bound is

$$|A r_i|\left(g_i\|d_+\|+\|d_-\|\right).$$

These are absolute Euclidean residuals in the stated system. A stopping norm on the full lattice or another preconditioned system needs its own conversion. Sum over shifts and include arithmetic errors separately. For two successive computed $QR$ applications, the error in $Zb$ is bounded by $(1+\delta)e_1+e_2$ on full spectral coverage, with $e_2$ the error relative to applying the exact function to the **computed** intermediate vector. Carry this into the moments. For a vector with approximation error $e$ in norm, its squared norm has error at most $2\|\widehat v\| e+e^2$. A branch taken using inaccurate moments may need a different error allocation.

This exposes a joint choice of pole grouping, solver, precision and memory. With fixed global resources, additive sequential costs per contiguous group and an already assigned error allowance per pole, an exact shortest path over ordered pole boundaries is possible. Each edge represents a feasible group and solver. Once groups share setup, compete for memory or overlap in time, include the relevant state or compare whole plans. A pole count alone cannot select the faster one. Existing residuals and spectra may settle feasibility. New timings are valuable only when feasible rankings can reverse and the likely gain on the remaining calls repays the full comparison.
