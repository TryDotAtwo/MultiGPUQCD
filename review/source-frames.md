# Choosing a source basis without changing its first required moment

[Library design](library.md) · [Symmetry and solve counts](symmetry-solves.md) · [Trace estimators](trace-estimation.md) · [Kaon measurements](kaon-campaign.md)

**Decision.** For a linear trace one can sometimes vary the source basis, keep every column compatible with a reduced real solve and change the variance without changing the inversion count. Below is a general construction and a variance formula. In a published two-choice construction it leads to a weighted graph. Even the preferred sign of an edge depends on the observable.

## What the application actually used

[Kelly, Lattice 2024, Eqs. 6–8](https://pos.sissa.it/466/343/pdf#page=6) gives a stochastic source for a G-parity all-to-all propagator. The source columns obey the X-conjugacy relation. The U1H pattern varies with spatial parity. The paper reports a smaller-lattice search, with statistical errors up to 10% larger or up to 40% smaller depending on the observable. The suggested role of the parity pattern is explicitly tentative. Those error ranges are neither a variance model for a new observable nor a comparison of all patterns at fixed cost.

## A choice available before any measurement

Let $J$ be an antiunitary involution acting on a site's internal space with a known unitary frame $H$ of fixed columns. Every other unitary fixed frame is $H O$ for a real orthogonal matrix $O$. Indeed, the inner products of two fixed vectors are real, so $H^\dagger H'$ is real and unitary. Conversely real combinations preserve fixedness. Existence follows by orthonormalizing the real fixed space. If there are other restrictions, such as separate dilution sectors, intersect this family with those restrictions.

Suppose two orthogonal complementary projectors $Q_+,Q_-$ are exchanged by $J$. Write $D(z)=zQ_++\bar zQ_-$ for $|z|=1$. This unitary commutes with $J$. For each site $x$ of one diluted time slice choose a fixed frame $H_x$ and independent uniform phases $z_x$. Stack

$$
\Theta_x=D(z_x) H_x.
$$

The columns remain fixed, $\Theta_x\Theta_x^\dagger=I$ pointwise and $E[\Theta_x\Theta_y^\dagger]=0$ for $x\ne y$. For a fixed block matrix $A$, the scalar $Z=\operatorname{tr}(\Theta^\dagger A\Theta)$ is unbiased for $\operatorname{tr}A$. This statement is conditional on the field and on choices made before these phases. It permits high-mode projection in $A$. A nonlinear product, a prescribed draw, or noise shared across estimators needs its own moment calculation.

## Exact conditional variance for a linear trace

For $a,b\in\{+1,-1\}$ define

$$
c_{xy}^{ab}=\operatorname{tr}(A_{yx}Q_a H_xH_y^\dagger Q_b).
$$

The contribution of the ordered pair $(x,y)$ is $\sum_{a,b}c_{xy}^{ab}z_x^a z_y^{-b}$. For each unordered pair, the reverse order contributes to the same phase with labels $(-b,-a)$. The remaining characters on the product of independent circles are orthogonal. Thus

$$
E|Z-\operatorname{tr}A|^2=
\sum_{x<y} w_{xy}(H_xH_y^\dagger),\qquad
w_{xy}=\sum_{a,b}|c_{xy}^{ab}+c_{yx}^{-b,-a}|^2 .
$$

The reverse term uses the adjoint relative frame. The square is taken **after** combining the contributions. For a real part replace $A$ by its Hermitian part. For a specified linear combination use its combined matrix before squaring, so that covariance is kept. The sum can be evaluated from pair blocks if known. Constructing all blocks of an inverse solely for this decision can cost more than the original calculation.

This differs from [distance colouring in probing](https://arxiv.org/pdf/2606.00394#page=2). A distance colouring can eliminate pairs by separating their supports into different probes. A square unitary frame on each site keeps the relative frame unitary. It can change which internal components of a pair contribute. A zero mean for that pair does not imply zero variance.

## The two published signatures

In the upper and lower flavour blocks let $J(p,q)=(X\bar q,-X\bar p)$ with real $X^\dagger=-X$, $X^2=-I$. Take $Q_\pm$ to select the blocks, $P_s=(I+s i X)/2$ and

$$
H_s=\begin{pmatrix}P_s&P_{-s}\\-X P_{-s}&-X P_s\end{pmatrix},\qquad s=\pm1.
$$

Since $P_+P_-=0$, $P_++P_-=I$ and $\bar P_s=P_{-s}$, these are unitary fixed frames. Direct multiplication gives

$$
H_s H_t^\dagger =
\begin{cases}
I & s=t,\\
T=\begin{pmatrix}0&X\\-X&0\end{pmatrix} & s\ne t .
\end{cases}
$$

Thus the variable part of the variance is $\sum_{x<y}[w_{xy}(T)-w_{xy}(I)]\,\mathbf1_{s_x\ne s_y}$. Parity is optimal within these two choices if it attains the better option on every nontrivial edge, a sufficient condition that may fail. In general this is a signed cut objective. With incompatible edge preferences the sum of edge minima is still a lower bound on achievable variance for the two choices.

Two examples isolate the issue. Take a Hermitian test operator supported on one pair, with both connecting blocks $I$. Opposite signs give zero pair variance and equal signs give a nonconstant phase sum. With both blocks $T$, equal signs give zero and opposite signs give the phase sum, since $T$ exchanges $Q_+$ and $Q_-$ and $T^2=I$. These are algebraic witnesses, with no assumption that a particular QCD inverse has these blocks. They show why distance alone cannot select the frame for every observable.

## When would this change execution?

For a fixed field and independent repetitions the mean-square stochastic error divides by the number of repetitions. For $n$ independent gauge fields each measured with $k$ independent probes of conditional variance $v(U)$, the variance of the mean is $(\operatorname{Var}_U(\operatorname{tr}A)+E_U v(U)/k)/n$. Thus a perfect removal of this stochastic term can have little effect on a gauge-dominated result. For a correlated chain use the covariance of the actual estimator, accounting for shared noise. A graph optimization has value only on the part of the remaining uncertainty it can change.

A planner can exploit already known pair support or existing independent observations. It must preserve dilution, permitted randomness, source rotations, any bias correction and the target covariance. If the frame is selected using the same noise later scored, the conditional expectation argument generally fails. Use a precommitted choice, independent data or a justified adaptive estimator. Include the price of the basis, memory transfers and changed convergence. A variance bound can exclude a new trial. It cannot establish a saving in time to a physical amplitude without the full measurement model.
