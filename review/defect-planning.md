# Spend an update on a longer path, a new start or another device?

[Review](README.md) · [Measured defect flows](defect-flow.md) · [Which cost?](defect-cost.md) · [Related source allocation](sea-noise.md) · [Value of a probe](decision-value.md)

## When the optimum ESS moves

[Bonanno et al., Eqs. (4.15)–(4.17)](https://arxiv.org/pdf/2510.25704#page=23) model the fractional weight ESS by $e(n)=\exp(-d/n)$ with a fitted positive $d$ proportional to the number of affected degrees of freedom. Ignoring the cost of preparing a start gives an optimum of $1/e_{\rm Euler}$. To retain a fixed overhead $B\ge0$ in equivalent switching steps, minimize
$$
(n+B)\exp(d/n).
$$
The derivative has the sign of $n^2-dn-dB$. Thus
$$
n_*=\frac{d+\sqrt{d^2+4dB}}{2},\qquad e(n_*)=\exp(-d/n_*).
$$
Only the two bracketing feasible lengths are needed when the cost really has this form. For $B>0$ the continuous optimum ESS is **higher** than $\exp(-1)$. An autocorrelation time or a cost per step depending on $n$, a change of architecture, and work correlated with the measured charge all invalidate this fixed formula. The observed ranking can actually reverse.

For example, take [Table 3 at $\beta=6.4$ and defect side three](https://arxiv.org/pdf/2510.25704#page=25). Both SNFs have 100 updates between starts. The 200-step and 600-step rows give $(n+100)/e$ of about 732 and 946. Including the listed $2\tau_{\rm int}$ changes these to about 2,195 and 1,343. The shorter path wins the first comparison, the longer wins the second on central numbers. These histories have finite statistics, and the observable-specific long-run variance can still change the result.

## Reuse the field without distorting the ensemble

Consider a frozen protocol with a stationary sequence of starts $X_l$ generated every $b$ ordinary updates. On each start launch $k(X_l)\ge1$ independent paths. Choose that integer using only the input and independent information available **before** generating these paths. Assume the new paths do not feed back into the sequence of starts. For endpoint weights $w_{lj}$ and observables $O_{lj}$, form
$$
\widehat\mu=
\frac{\sum_l k(X_l)^{-1}\sum_j w_{lj}O_{lj}}
{\sum_l k(X_l)^{-1}\sum_j w_{lj}} .
$$
Averaging **within the start** in both sums is essential when the count depends on the field. Simply pooling paths weights the input law by $k(X)$, and taking a separate self-normalized ratio per start introduces a different error. Stopping after a favorable weight on the same start also needs a different argument.

Write $Z=w(O-\mu)/\mathbb E w$. Let $A_b$ be the long-run variance of $\mathbb E[Z\mid X_l]$ on the sequence of starts, and $V(X)$ the conditional variance of one path's $Z$. Assume finite second moments and a central limit theorem. The long-run variance for the ratio per start is
$$
A_b+\mathbb E[V(X)/k(X)].
$$
Only the zero-lag term from the conditionally centered path fluctuations survives, because the paths use fresh independent randomness. Increasing $k$ cannot remove $A_b$. Changing $b$ can change $A_b$ even if every marginal weight distribution is identical.

### A solvable allocation when device-time is additive

Let $C_b$ be the mean fixed cost per start, $c(X)$ the incremental price of one path and $A_b,C_b,c>0$. With additive costs and many starts, minimize
$$
R=(C_b+\mathbb E[c k])(A_b+\mathbb E[V/k]).
$$
Cauchy–Schwarz, including the fixed contributions as a separate component, yields
$$
R\ge \left(\sqrt{C_b A_b}+\mathbb E\sqrt{cV}\right)^2 .
$$
The unconstrained positive continuous equality case is $k(X)=\sqrt{C_b V(X)/(A_b c(X))}$ wherever $V>0$. A zero conditional variance calls for the minimum allowed count. With integer counts and caps, simply rounding the unconstrained function pointwise can be suboptimal.

There is still a one-dimensional reduction. Use $2\sqrt{PQ}=\inf_{t>0}(tP+Q/t)$ for positive cost $P$ and variance $Q$. For fixed $t$, choose $k$ pointwise to minimize $t c k+V/(t k)$ within the feasible set. Going from $k$ to $k+1$ lowers it exactly when
$$
V>t^2 c\,k(k+1).
$$
The gain decreases with $k$. For finite recorded input classes and bounded counts the exact envelope has breakpoints $t=\sqrt{V/[c k(k+1)]}$. On each interval with fixed counts evaluate the minimum at $\sqrt{Q/P}$ clipped to its interval. This treats a resource cap as a constraint, with no arbitrary threshold for an ESS or a coefficient of variation. The result is conditional on the supplied cost and variance functions. Data learned from the evaluation paths themselves would violate the premise.

### What changes on several GPUs?

When a full field fits per worker, one group can evolve the input chain and others can run independent paths. In an ideal steady-state pipeline with start interval $T_b$, $g$ identical path workers and deterministic per-path time $T_p$, the interval per completed start is at least $\max(T_b,k T_p/g)$ for fixed $k$. Without overlap and with synchronized waves the corresponding time is $T_b+\lceil k/g\rceil T_p$ before transfers. Idle workers, memory for starts and outstanding copies, queue depth, field transfer, reductions and contention determine the actual interval. If workers jointly own a field, count groups rather than devices. These models can prefer different allocations from the additive device-time model.

For independent paired paths on existing starts, half the squared difference of their $Z$ values has conditional expectation $V(X)$. It reveals nothing by itself about $A_b$. Estimating the latter requires time-ordered information on the starts. With weak data, bracket the cost and variance differences and preserve the ordinary one-path option. A new path comparison earns its cost only through a change in the best admissible choice on the remaining work. With a supported posterior over joint scenarios, average the **full loss per scenario**, including unfavorable outcomes, instead of multiplying separate posterior means for cost and variance. This derivation suggests a decision rule and specifies its inputs. It does not establish that a multi-path implementation was used in the published runs.
