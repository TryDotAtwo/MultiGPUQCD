# Which projections survive inside a hadron correlator?

The distinction between a trace and an operator matters for performance. Dropping part of a propagator because its trace vanishes can change a two-point function. Conversely, a factor acting on the fine lattice can sometimes be contracted once into smaller matrices without dropping any terms. Here is a dimensional and algebraic check useful when translating multilevel papers to software.

## Sources and scope of the check

* [Gruber, Harris and Krstić Marinković, Eqs. 29 and 32–36](https://arxiv.org/pdf/2412.06347#page=11) decompose the propagators in the vector channel, group all pairs by the finer of their levels and give a projected current with an open time index for the exact coarsest contribution.
* [Frommer et al., Eqs. 12–17 and 20–23](https://arxiv.org/html/2509.11424v1) separate oblique and orthogonal constructions. The full trace argument in Eq. 17 and the connected pseudoscalar contraction in Eq. 21 require different identities. Read literally, the expansion just before Eq. 22 ends in an extra $P_l$ after $P_l^\dagger$, making that term rectangular. The $K_l$ displayed there acts on level $l$, although Eq. 22 uses the next accumulated transfer for it. In addition, the definition preceding Eq. 12 counts **transfers**, while the later formulas use the index as a **level**.
* The [conference treatment, Eqs. 16–19](https://arxiv.org/html/2607.05157v1) explicitly calls $\hat P_l=P_1\cdots P_l$ and in the same passage uses it on a level-$l$ matrix, including $\hat P_L$ on the coarsest level. With $L$ levels there are $L-1$ interlevel transfers.

These are observations about the displayed algebra in the linked versions. Neither the numerical results nor which convention a program implements can be determined from these inconsistencies. The following derivation gives one consistent specification. It requires no spectral accuracy assumption on the test vectors.

## Lift to the original space before specifying the measurement

Write $A_l=D_l^{-1}$ on $n_l$ degrees of freedom, $P_l$ of shape $n_l\times n_{l+1}$, $P_l^\dagger P_l=I$. Set $F_1=I$, $F_{l+1}=F_lP_l$. Thus $F_l$ always has $n_l$ columns. The telescoping identity on the **full fine space** is

$$
 A_1=\sum_{l=1}^{L-1}F_l (A_l-P_l A_{l+1}P_l^\dagger)F_l^\dagger + F_L A_L F_L^\dagger .
$$

It follows by cancellation. Galerkin coarsening is useful for the quality of the approximation and the oblique projector interpretation. Cancellation itself only requires the *same* coarser contribution with both signs. A Petrov–Galerkin variant can replace each lifted adjoint with the corresponding accumulated restriction. The orthogonal projection argument below uses the isometry assumption.

Let $Q_l=P_lP_l^\dagger$. To split the bracket into two terms, take

$$
 J_l=(I-Q_l)A_l,\qquad K_l=Q_l A_l - P_l A_{l+1}P_l^\dagger .
$$

Both are square on level $l$. Lift **both** with $F_l$ and $F_l^\dagger$. Together with the last coarse term, this gives $2L-1$ operators $B_r$ summing to $A_1$. One may also factor the $K_l$ term as

$$
 F_l K_l F_l^\dagger
 =F_{l+1}(P_l^\dagger A_l-A_{l+1}P_l^\dagger) F_l^\dagger .
$$

The middle factor here is rectangular. Replacing it by $(P_l^\dagger A_lP_l-A_{l+1})$ and lifting both sides with $F_{l+1}$ loses $F_l Q_l A_l(I-Q_l) F_l^\dagger$. The missing operator has zero full trace by cyclicity. It need not vanish.

For a **single full trace**, idempotence gives $\mathrm{tr}((I-Q)A)=\mathrm{tr}((I-Q)A(I-Q))$. This can change the variance of a stochastic estimate even though it preserves the trace. Orthogonal projection contracts the Frobenius norm. The fourth-root noise variance uses only the off-diagonal part in the sampling basis, so the full norm alone does not settle the ranking.

### A two-dimensional diagnostic

Take real $b\ne0$, $P=(1,0)^T$, $\Gamma_5=\mathrm{diag}(1,-1)$ and
$$
 A=\begin{pmatrix}2&b\\-b&1\end{pmatrix}.
$$
It is invertible and $A^\dagger=\Gamma_5 A\Gamma_5$. Keeping only the two diagonal blocks $QAQ+(I-Q)A(I-Q)$ preserves the trace 3. But $\mathrm{tr}(A\Gamma_5 A\Gamma_5)=5+2b^2$ becomes 5. This tests a proposed algebraic shortcut, without modeling a full lattice ensemble. For a one-propagator observable with an insertion $M$, the analogous omitted term contributes $\mathrm{tr}((I-Q)M Q A)$, which is zero if $M$ commutes with $Q$. A time-slice selector cutting through an aggregate need not have that property.

## Mixed levels, time and contractions

Let $S_t$ select physical fine time $t$. For any of the square decompositions write $B_r=F_{l(r)}H_r F_{l(r)}^\dagger$ and $V_r(t)=S_t F_{l(r)}$. Then

$$
 B_r(t,u)= V_r(t) H_r V_r(u)^\dagger .
$$

This definition remains meaningful when several physical time slices share a coarse block. Selecting an identically numbered slice of a time-coarsened grid is generally wrong. With insertions $\Gamma_u,\Gamma_t$, define

$$
 C_{rs}(u)=V_r(u)^\dagger\Gamma_u V_s(u) .
$$

Contract cyclically, keeping the insertions between the correct factors, to get

$$
 \mathrm{tr}\big[B_r(t,u)\Gamma_u B_s(u,t)\Gamma_t\big]
 =\mathrm{tr}\big[H_r C_{rs}(u) H_s C_{sr}(t)\big].
$$

This uses the trace identity for rectangular products. The projected insertions are generally **rectangular and level-pair dependent**. A formula cancelling adjacent accumulated transfers for a full trace cannot in general cancel them across a current. The result extends the same-level projection in [Gruber et al., Eq. 36](https://arxiv.org/pdf/2412.06347#page=12) to mixed levels. Point-split or displaced currents require their paths and endpoints in the sandwich. Time averaging, source weights, boundary treatment and all Wick signs still belong to the original observable.

For the same-flavour pseudoscalar product of [Frommer et al., Eq. 4](https://arxiv.org/html/2509.11424v1), assume the full $\Gamma_5$-Hermiticity relation and that time selection respects this spin operation. Then the product trace before the time average is $\|A_1(t,u)\|_F^2$. Its exact expansion has one norm per component and $2\mathrm{Re}\,\mathrm{tr}[B_r(t,u)^\dagger B_s(t,u)]$ per unordered distinct pair. This uses the symmetry of the **full** propagator. The individual one-sided pieces $J_l,K_l$ need not be separately $\Gamma_5$-Hermitian. For a twisted doublet or different flavours use the actual flavour-changing adjoint relation if available. A same-flavour norm shortcut need not apply.

## Consequences for a distributed estimator

1. **Grouping.** For a bilinear contraction $f$ and components $B_r$ in an agreed order, set $W_r=\sum_{j\ge r}B_j$, $W_{m+1}=0$. The $m$ differences $f(W_r,W_r)-f(W_{r+1},W_{r+1})$ include every ordered pair exactly once. This is the finer-level grouping in [Gruber et al., Eq. 33](https://arxiv.org/pdf/2412.06347#page=11) when ordered by grid. In an ordinary telescoping decomposition $W_r$ is the lifted level inverse. Thus a whole-correlator correction can avoid materializing a quadratic list of terms. The same telescoping of **values** works for a nonlinear functional if each difference is evaluated with the intended expectation. It does not make products of biased stochastic propagators unbiased.
2. **Which orientation to estimate.** The last mixed trace can be cycled onto either participating space. A random source on one side and a random source on the other give the same trace in expectation, potentially different off-diagonal norms, collective counts and memory traffic. For an unbiased stochastic norm, use $E\|A z\|^2=\mathrm{tr}(A^\dagger A)$ with $E zz^\dagger=I$ and exact applications, or account for any inner stochastic approximation. The square of a noisy estimate of $A$ includes a noise term.
3. **Reuse.** The $C_{rs}(t)$ depend on the projected spaces and the inserted operator. They can be reused while those stay fixed. With block-supported bases and local currents only overlapping supports contribute. Irregular aggregates, spatial sums, boundary links and global low modes change ownership. Include the temporary storage for simultaneous fields, matrix packing, transfer and contraction, and the loss of work per device on coarse levels. A dense precomputed matrix for every pair may be worse than applying the factors on demand.
4. **Cost.** Grouped terms can share inversions and noise. For a group with deterministic signs or coefficients $w$, its variance is $w^\dagger\Sigma w$. A sum of individual variances is justified only with uncorrelated estimates. Splitting or combining groups changes both this covariance and available parallelism. An exact reduction from ordered to unordered terms halves neither the required solves nor wall time by itself.

This argument determines which alternatives preserve the observable. Choosing among legal ones requires measured costs and variances in the regime of interest. See also [whole-correlator corrections and memory](corrected-measurements.md).
