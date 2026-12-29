# An explicit spectral enclosure for the Brillouin overlap kernel

[Review index](README.md) · [Brillouin coefficients and ranks](brillouin-rank.md) · [Link construction](qpb-exchange.md) · [Chebyshev windows](chebyshev-window.md) · [Local spectral information](sign-local-bound.md)

**Result of the analysis.** In lattice units take $D$ to be the massless four-dimensional Brillouin operator with the standard isotropic derivative, Brillouin Laplacian, $r=1$, no clover term and arithmetic shortest-path averages without projecting the resulting diagonal links. Take unitary one-link fields, periodic geometry with possible scalar unit boundary phases and Hermitian Euclidean spin matrices. For $X=\gamma_5(D-I)$ let $\delta$ bound the operator norm of $I-U(p)$ on **every** elementary plaquette of those one-link fields. Then

$$
\left(1-49\delta-\frac{145}{36}\delta^2\right)I
\ \preceq\ X^2\ \preceq\
\left(\frac43+49\delta\right)I .
$$

The lower bound is useful for a gap only when positive. This sufficient enclosure is deliberately conservative. It is independent of volume, gauge group dimension, GPU count and decomposition. No assumption is made that measured fields satisfy its positivity condition. The average plaquette, the plaquettes before smearing, and a spectral sample do not give the required bound on their own.

## Why this is a useful test

* [Hernández, Jansen and Lüscher, §2.3](https://arxiv.org/pdf/hep-lat/9808010#page=6), [Neuberger](https://arxiv.org/pdf/hep-lat/9911004) and [Adams](https://arxiv.org/pdf/hep-lat/9907005) bound Wilson kernels using local smoothness. The mechanism is control of commutators of covariant shifts.
* [Adams and Bietenholz, §2](https://arxiv.org/pdf/hep-lat/0307022) treat shortest-path hypercube fermions. [Adams, Tables 1–2 and Eq. 7](https://arxiv.org/pdf/hep-lat/0309148) compares free hypercubic coefficients numerically and discusses transferring near-unitarity to smooth fields. His optimized example has reported free condition ratio 1.072, compared with 49 for Wilson, with a different action from the Brillouin coefficients used here. Eq. 7 involves a signed spectral-projector contribution and an order estimate in the plaquette deviation. The argument below uses positive operators with explicit costs for ordering them.
* [Dürr, Gregoriou and Koutsou, Appendix B](https://arxiv.org/pdf/2606.27989#page=13) give an approximate free upper scale $(2-\rho)^2$ for Brillouin. It cannot serve as an upper enclosure at $\rho=1$. For example at $p=(\pi/2,\pi/2,0,0)$ the value is $1/4+8/9=41/36$. The same appendix describes a 64-point derivative. In the [ordered formula, Eqs. 3–9](https://arxiv.org/pdf/2302.11261) the fixed-axis derivative has $2\cdot3^3=54$ distinct displacements. [Ammer, §3.5](https://elekpub.bib.uni-wuppertal.de/ubwhs/download/pdf/7693371#page=30) specifies 54. The Laplacian uses 81 including the center. Count unique endpoints separately from shortest paths and arithmetic.

## 1. Free symbol and a finite positivity proof

For a scalar momentum component set $v_i=(1+\cos p_i)/2$, $b_i=(1+2v_i)/3$. From [Ammer and Dürr, Eqs. 23–24](https://arxiv.org/pdf/2302.11261#page=4), the symbol of $D-I$ is $1-2\prod v_i+i\sum_i\gamma_i\sin p_i\prod_{j\ne i} b_j$. The squared singular value is

$$
F(v)=(1-2\prod_i v_i)^2+4\sum_i v_i(1-v_i)\prod_{j\ne i} b_j^2 .
$$

Use the [degree-two Bernstein basis](https://homepages.cwi.nl/~monique/files/hypercube_approx_paper_ML5.pdf#page=6) $((1-v)^2,2v(1-v),v^2)$ in each variable. Its tensor products are nonnegative and sum to one. For a coefficient with $j$ middle indices and $k$ zero indices the value is

$$
1-4\,{\bf1}_{k=0}\,2^{-j}+4\,{\bf1}_{j=k=0}
+2j\,3^{1-j}\,9^{-k}.
$$

Indeed the coefficients of $v$, $v^2$, $4v(1-v)$ and $b^2$ are $(0,1/2,1)$, $(0,0,1)$, $(0,2,0)$ and $(1/9,1/3,1)$ respectively. For $k=0$ the five values are $1,1,4/3,7/6,3/4+8/27$. For $k>0$ the coefficient lies between one and $1+2/9$. This proves $1\le F\le4/3$ for continuous momenta, with no grid search or assumption about the location of the maximum.

## 2. Keep positivity without commuting the shifts

Let $T_i$ be a unitary covariant shift and write

$$V_i=(2I+T_i+T_i^\dagger)/4,\quad S_i=(T_i-T_i^\dagger)/(2\mathrm i),\quad B_i=(I+2V_i)/3.$$

All are Hermitian contractions and $S_i^2=4V_i(I-V_i)$. Write $\operatorname{Sym}$ for the uniform average over all orders of distinct axes. Define

$$L=\operatorname{Sym}\prod_i V_i,\qquad
C_i=\operatorname{Sym}\left(S_i\prod_{j\ne i} B_j\right),\qquad R=I-2L.$$

Then $D-I=R+i\sum_i\gamma_i C_i$. Expanding into individual directed shifts gives all shortest paths with equal multiplicity even when identity factors occur. This step would fail for a nonlinear projection of the average. Reversal of order is included in the average, so $L,C_i$ are Hermitian. In particular $X^2=(D-I)^\dagger(D-I)$.

For each axis suppress its index and introduce three operators $K_0=I-V,\ K_1=S/\sqrt2,\ K_2=V$. Their squares sum to $I$. For a scalar polynomial $f$ with Bernstein coefficients $f_k$ use the linear map
$$\Phi_f(M)=\sum_{k=0}^2 f_k K_k M K_k,\qquad E=\Phi_1.$$

Compose the maps for all four axes on $I$, in any order, extending by linearity from products of scalar polynomials. Each tensor basis term gives a positive operator, and they sum to $I$ since each $E$ is unital. Therefore the order average $G$ obtained from $F$ obeys $I\preceq G\preceq (4/3)I$ even for noncommuting shifts. The next steps compare $G$ with the actual $X^2$. Simply multiplying spectral projectors from different directions would not preserve this positivity.

## 3. Compare the spin-scalar terms

We give the estimates to make the constants reproducible. For different axes the four commutators of $T_i^{\pm1},T_j^{\pm1}$ have norm at most $\delta$, by multiplying the difference of the two paths by unitary transport to close a plaquette. Assign weights

$$w(V)=1/2,\qquad w(S)=1,\qquad w(B)=1/3.$$

They are the absolute coefficient sums of the nonconstant shift terms. Consequently swapping two different axes in a product of contractions costs at most $w_i w_j\delta$ in operator norm. Commuting a new shift through any such word costs at most $\delta$ times the sum of its weights.

The local maps obey the identities
$$
\begin{aligned}
 E(M)&=\tfrac12M+\tfrac14(TMT^\dagger+T^\dagger M T),\\
 \Phi_v(M)&=\tfrac12(VM+MV)+\tfrac12(E(M)-M),\\
 \Phi_{v^2}(M)&=VMV,\qquad \Phi_{4v(1-v)}(M)=SMS,\\
 \Phi_{b^2}(M)&=BMB+\tfrac13(E(M)-M).
\end{aligned}
$$
They follow by expansion. These maps are contractions on Hermitian inputs since they are positive and send $I$ to a contraction. The Jordan map $J_V(M)=(VM+MV)/2$ is a norm contraction by the triangle inequality. For a word of other axes of total weight $w$, $\|E(M)-M\|\le w\delta/2$. The same bound holds for convex combinations of such words.

Replace maps one at a time starting at the innermost position. At each replacement the inner argument now has the simpler word form, and all the unchanged outer maps are contractions.

* In the $-4\prod v_i$ term replace $\Phi_v$ by $J_V$. With $r$ factors inside, the norm cost per replacement is at most $r\delta/8$. The average of the nested Jordan products is exactly $L$, by permutation symmetry. Including the factor four gives $4(0+1+2+3)\delta/8=3\delta$.
* In each derivative square term replace $\Phi_{b^2}$ by $M\mapsto BMB$. Each such change costs at most $\delta/3$ times the sum of the **one-sided** inner weights, since the argument contains both sides of a sandwich. An unordered pair of $B$ axes contributes $1/3$ to this sum, giving one over the three pairs. The $S$ axis lies inside each of the three $B$ axes half the time under the uniform order average, adding $3/2$. Thus all four derivative terms together cost at most $4(1+3/2)\delta/3=10\delta/3$.

After these changes the matrix is
$$
G'=I-4L+4\,\mathbb E L_\pi^\dagger L_\pi+
               \sum_i\mathbb E C_{i,\pi}^\dagger C_{i,\pi},\qquad
\|G'-G\|\le(19/3)\delta ,
$$
where $\pi$ denotes the order of the factors before averaging. Reversing all orders leaves the average unchanged.

For an ordered product $P_\pi$ of these contractions, with mean $\bar P$, the difference $\mathbb E P_\pi^\dagger P_\pi-\bar P^\dagger\bar P$ is positive. It equals half the expectation of $(P_\pi-P_{\pi'})^\dagger(P_\pi-P_{\pi'})$ for independent uniform permutations. Sorting one order into the other requires swapping each discordant pair once. With $W=\sum_{k<l}w_k w_l$, the corresponding sum of discordant weights is bounded by $W$ with mean $W/2$. Its second moment is thus at most $W^2/2$. The operator variance is bounded by $W^2\delta^2/4$. These are combinatorial averages in the operator definition, with no random gauge model.

For $L$ use $W=6/4=3/2$. For each $C_i$ use $W=3/3+3/9=4/3$. It follows that
$$0\preceq G'-(R^2+\sum_i C_i^2)\preceq
\left[4(3/2)^2/4+4(4/3)^2/4\right]\delta^2 I
=\tfrac{145}{36}\delta^2 I.$$
Only the lower spectral bound pays for this variance.

## 4. Include the spin-dependent terms

Expanding the actual product gives
$$X^2=R^2+\sum_i C_i^2+i\sum_i\gamma_i[R,C_i]
+\sum_{i<j}\gamma_i\gamma_j[C_i,C_j].$$

Same-axis factors commute exactly. For two products of distinct-axis factors the commutator costs at most the sum of the pairwise swap bounds over **different** axes. This follows by commuting one factor through the other word and telescoping, and survives averaging.

* $L$ and each $C_i$ both have total weight two. The same-axis weight dot product is one. Therefore $\|[R,C_i]\|\le2(4-1)\delta=6\delta$.
* For $C_i,C_j$ with $i\ne j$ the dot product is $2/3+2/9=8/9$. This gives $\|[C_i,C_j]\|\le(28/9)\delta$.

The gamma factors are unitary. The total linear allowance is $(19/3+4\cdot6+6\cdot28/9)\delta=49\delta$. Together with the variance estimate and the positive enclosure of $G$ this proves the stated bound.

## Consequences and limits

For the free field, the locality exponent of [Adams, Eqs. 2–4](https://arxiv.org/pdf/hep-lat/0309148) for the inverse square root is at least
$$\frac18\log\frac{2+\sqrt3}{2-\sqrt3}\simeq0.329$$
using maximum taxi distance four, versus $\log(8/6)/2\simeq0.144$ from the Wilson free condition ratio 49 and length one. These are guaranteed decay rates from the respective enclosures. They do not measure actual localization lengths, convergence on rough fields or time per independent sample.

If a different mass shift or a bounded local improvement changes the shifted matrix by $E$ of norm at most $e$, apply the singular-value triangle bounds. For $l I\preceq X^2\preceq u I$, $l\ge0$, the modified squared singular values lie between $\max(0,\sqrt l-e)^2$ and $(\sqrt u+e)^2$. For a change of shift alone $e=|\rho-1|$. Do not transfer the proof directly to arbitrary boundary truncations, nonunitary elementary shifts, projected diagonal links, a different Laplacian or a normal operator with an extra preconditioner.

A nonpositive lower result leaves the actual gap undecided. A known upper bound can still rule out a bad [Chebyshev window](chebyshev-window.md). If a tighter bound would not change a feasible degree, deflation choice or a repeated cost, obtaining it has no decision value. If a diagnostic is needed, include data access and the reduction of the **maximum** plaquette deviation across devices. The inequality itself needs no empirical prior and gives no estimate of how often that diagnostic is worthwhile.
