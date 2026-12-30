# Unequal source sets in the determinant expansion

[Review](README.md) · [Mixed moments and coefficients](mixed-noise.md) · [Source identity](dense-columns.md) · [Solver counts](taylor-series.md)

**Extra first-derivative samples can enter every eligible coefficient without rerunning the deeper solves or pretending that every derivative used the same rows.** This is a finite-order construction. It also identifies which small arrays can be merged across source groups when the underlying stochastic fields are distributed.

## Why completions differ

[Allton et al., Sec. III](https://arxiv.org/pdf/hep-lat/0501030#page=9) found odd derivatives noisier and used 100 vectors per configuration near the transition, 50 elsewhere. [Steinbrecher, Fig. 2.1 and surrounding text](https://noah.nrw/ubbihs/download/pdf/5137636) compares uniform sampling to holding the first derivative at 1500 on 45 configurations, $N_t=8$, 144.95 MeV. The production choice of 2000 for the first trace and 500 for the others is reported to save about a factor of two against 1500 throughout. The plot concerns the normalized error of $A_4^u$ in a limited ensemble. It does not optimize every susceptibility, establish the absence of all bias or fix a portable source count.

[HotQCD](https://arxiv.org/pdf/1701.04325#page=7) also describes 2000 and 500. [Mitra, Hegde and Schmidt](https://arxiv.org/html/2205.08517) describe a similar split through order eight. Neither the counts nor equal row numbers across output files determine the intersections of the noise sets.

## General masks

Condition on a gauge field. Suppose independent rows $i$ contain unbiased estimates $Y_{ij}$ with means $d_j$ for types $j$ in a known set $S_i$. The types may mix flavors, insertion orders and observables. Within a row, any correlation is allowed. Masks must be fixed independently of the relevant random outcomes or the required conditional means and independence must be proved. In particular, discarding failed high-iteration solves can select the noise.

Define two polynomials truncated to the required exponent set and its downward closure:

$$
F(t)=\prod_i\left(1+\sum_{j\in S_i}t_jY_{ij}\right),\qquad
C(t)=\prod_i\left(1+\sum_{j\in S_i}t_j\right).
$$

For each $\gamma$ with $[t^\gamma]C>0$ the ratio $[t^\gamma]F/[t^\gamma]C$ is unbiased for $\prod_j d_j^{\gamma_j}$. Expansion chooses at most one type from each row. Every admissible assignment therefore has the same product expectation and the denominator counts those assignments exactly. The ratio is coefficient by coefficient, not a series division. A zero denominator means this estimator cannot supply that moment from these rows.

For nested sets, list the required slots with repetition in increasing order of available set size $n_1,\ldots,n_m$. Each new slot excludes the previous choices, all in its own set. There are $\prod_{i=1}^m(n_i-i+1)$ labeled injections if $n_i\ge i$ throughout. Divide by $\prod_j\gamma_j!$ to count assignments. For non-nested sets the sizes alone are insufficient. For example two sets of size two admit two cross-pairs when identical and four when disjoint.

## A small exact state for a common workload

Let $z$ be the density variable. The objective now is the coefficient sequence through $K$ of

$$
W(z)=\exp\left(\sum_{k=1}^K d_k z^k\right),
$$

where $d_k$ already includes its $1/k!$, flavor weights and the chosen chemical-potential convention. Suppose all $N$ independent rows have type 1 and a subset $H$ of size $h$ has every higher type as well. Form

$$
G(t,u,z)=\prod_{i=1}^{N}
\left(1+tY_{i1}z+tu\,{\bf1}_{i\in H}\sum_{k=2}^K Y_{ik}z^k\right)
\bmod z^{K+1}.
$$

Here $m$ counts factors and $q$ counts factors of order at least two. For each requested $r$ use

$$
\widehat W_r=
\sum_{m,q}
\frac{[t^m u^q z^r]G}{(h)_q(N-q)_{m-q}}.
$$

Use only structurally allowed indices. Every needed injection count must be positive. For a monomial with $m$ labeled slots the $q$ higher ones have $(h)_q$ choices, then $(N-q)_{m-q}$ choices remain. In the coefficient of $G$ equivalent assignments have already been divided by the factorials of identical types. After averaging, those inverse factorials are exactly the ones in the exponential. Thus the expected value is $[z^r]W$. This is the exponential of the **true conditional means**, order by order. Taking the exponential of their noisy sample means would include diagonal contractions.

At $r=2$ this gives $\bar Y_2+U(Y_1)/2$. At $r=3$ the mixed contribution is

$$
\frac{(\sum_{i=1}^N Y_{i1})(\sum_{j\in H}Y_{j2})
-\sum_{j\in H}Y_{j1}Y_{j2}}{h(N-1)}.
$$

With $N=2000,h=500$ there are 999,500 admissible ordered pairs. Restricting both to $H$ would retain 249,500. The larger count includes dependent pairs. It cannot be read as the ratio of independent sample sizes or a variance reduction factor.

## Communication and limits

For degree $r>0$ the pure first-order term has $(m,q)=(r,0)$. Otherwise $1\le q\le\min(m,r-m)$. This gives at most

$$
1+K+\sum_{r=2}^K\lfloor r^2/4\rfloor
$$

scalar coefficients including the constant, namely 29 through order six and 59 through order eight. The sum counts integer pairs in the stated range. With a common source set one can drop $u$ and retain $1+K(K+1)/2$ entries. This compression suffices for the specified $W$, not all separately reusable mixed cumulants.

First assemble each row's global traces. Across disjoint groups of complete rows, multiply truncated arrays and add $h,N$. A merge may use a tree or additive power sums of the row polynomials via the formal logarithm. A sample shared between two groups cannot be counted as two independent rows. Merging normalized group estimates by averaging would omit cross-group products. The count above bounds the state per charge direction, not the full traffic through a network or the memory of the solves. Cancellation, overflow in counts and reproducibility of the floating-point reduction must still be controlled.

Only after gauge averaging does the logarithm yield pressure differences with the appropriate volume factors. This construction removes same-row noise bias through a specified degree. It leaves finite-ensemble bias in ratios or logarithms, autocorrelation, root prescriptions, high-order truncation and the underlying phase problem to separate analyses. If a published analysis specifies ordered tuples or a different statistical weighting, this is a different estimator and needs its own variance comparison.
