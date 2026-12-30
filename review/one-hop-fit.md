# The best shared one-hop inverse needs only plaquette means

[Review](README.md) · [The GMRES comparator](gmres-bound.md) · [Wilson message ranks](halo-rank.md)

[Pfahler et al., Eqs. (4), (7)–(13)](https://arxiv.org/pdf/2610.06612#page=4) fit linear, gauge-equivariant approximations of a Wilson propagator using spin mixing and transport layers. They also discuss direct regression on path coefficients and its unfavorable growth with depth. At **one** nearest-neighbor layer the exact normalized Frobenius objective admits a small sufficient statistic. The reduction here applies to an ensemble or a single field with the stated spatial sharing. It requires no random quark sources and no optimization trajectory. It is a derivation, without a performance or priority claim.

## Full spin matrices first

Use unitary links, unit-modulus boundary twists, no clover term, four dimensions, and periodic extents larger than four. This last hypothesis avoids aliases between displacements of paths of length at most two. Let $h$ range over the eight signed unit directions and write
$$
 P_{\pm\mu}=(I\pm\gamma_\mu)/2,\qquad
 K=\sum_h P_h H_h,\qquad D=cI-K,\quad c=m+4.
$$
The transport operators act on site and color, $H_h^\dagger=H_{-h}$, and commute with the shared spin matrices. Allow
$$
 M=W_0+\sum_h W_h H_h
$$
with **arbitrary complex** $4\times4$ spin matrices, common to sites and fields. This admits the one-layer Clifford architecture with independent channel matrices before and after a hop. Conversely a single transported four-spin channel per direction suffices to realize any such $W_h$ by taking one spin map to be the identity.

Use normalized spin trace $\tau_s=\operatorname{tr}_s/4$, $\|B\|_s^2=\tau_s(B^\dagger B)$. For each unordered pair of perpendicular signed axes, fix an order and define
$$
 z_{hk}=\mathbb E_U\,\frac{\operatorname{tr}_{x,c}[(H_h H_k)^\dagger H_k H_h]}{3V}.
$$
These are means of oriented plaquette traces with the indicated field weights. The two orders are conjugate. If the volume varies, take the normalized trace on **each field** before applying its intended weight.

Expanding $MD-I$ and grouping equal endpoints gives exactly

$$
\begin{aligned}
 \epsilon={}&\left\|cW_0-I-\sum_h W_hP_{-h}\right\|_s^2\\
 &+\sum_h\left(\|cW_h-W_0P_h\|_s^2+\|W_hP_h\|_s^2\right)\\
 &+\sum_{\{h,k\}:\,h\perp k}\Big(
 \|W_h P_k\|_s^2+\|W_k P_h\|_s^2\\
 &\hspace{35mm}+2\operatorname{Re}\big[z_{hk}\tau_s((W_hP_k)^\dagger W_kP_h)\big]\Big).
\end{aligned}
$$

Indeed the first term contains every backtrack. Distance one has a unique signed hop and a straight double hop has a unique path. At a bent displacement only the two orderings interfere. All different displacements are orthogonal in site trace. The cross term for the two orderings closes a plaquette. No factorization of expectations of distinct gauge loops is used.

Consequently one can accumulate the needed statistics in a plaquette measurement, combine them over devices and solve the same Hermitian least-squares problem with four right-hand sides. There are $9\times4=36$ complex coefficients per output row. A square-root representation of each bend uses the positive semidefinite two-path Gram with diagonal ones and off-diagonal $z_{hk},\bar z_{hk}$. This permits a direct least-squares solve without squaring a poorly conditioned matrix. Use the minimum-norm solution for exact dependence if a representative is needed. For tiny periodic directions or different stencils, the general rule is still to group by **actual** endpoints, including winding phases, and to take the corresponding path-pair Gram. The plaquette-only reduction then need not survive.

## Symmetry reduction and the published coefficients

If all the $z_{hk}$ equal the same real $\mathcal P$, the objective has signed-axis permutation symmetry. This is a condition on the measured moments. It need not hold on an anisotropic lattice or finite sample. Group averaging cannot increase this convex loss. In a Clifford basis, independent sign flips eliminate all nonscalar components of $W_0$. The flips transverse to a chosen hop leave only $I,\gamma_\mu$ on that hop. Permuting and reversing directions therefore gives an optimum of the form
$$
 M=a I+bK+dK^\dagger .
$$
Even without symmetry, if this form is chosen as a restriction, only the mean real plaquette $\mathcal P$ across the 24 unordered bends enters its loss. Its optimum need not be the unrestricted optimum.

In the basis $I,K,K^\dagger$ solve $G(a,b,d)^T=h$, where
$$
 G=\begin{pmatrix}
 c^2+4&-4c&-4c\\
 -4c&4c^2+16+6\mathcal P&6\mathcal P\\
 -4c&6\mathcal P&4c^2+28-6\mathcal P
 \end{pmatrix},\qquad h=(c,0,-4)^T .
$$
The minimum is $1-h^\dagger G^+h$. To check the entries, $P_hP_{-h}=0$ and $P_hP_kP_h=P_h/2$ on perpendicular axes. The straight part of $\|K^2\|^2$ gives 4, the separate bend norms give 12 and interference gives $6\mathcal P$. For $K^\dagger K$ the on-site term gives 16, the bends 12 and their interference $-6\mathcal P$. The mixed bend trace between $K^2$ and $K^\dagger K$ gives $6\mathcal P$. All these full norms use normalized trace.

For comparison with [the restricted formula in Eq. (16)](https://arxiv.org/pdf/2610.06612#page=8), write its coefficients as $a$, $u$ on $I$ inside the hop and $v$ on the signed gamma matrix, so $b=a(u+v)$ and $d=a(u-v)$. The factored parametrization presumes $a\ne0$ to recover arbitrary $b,d$. At a singular parametrization use the original linear variables or state the restriction. At $m=1$ the quoted central values are $a=0.193386,\ u=0.078651,\ v=0.08896$. The first row predicts $a=5/(29-40u)$, about 0.19339. Inverting the second row gives
$$
 \mathcal P=\frac{20-116(u+v)}{12u}\simeq0.590 .
$$
The third gives about 0.595. These are consistency diagnostics on rounded coefficients averaged over stochastic training runs. They are **not** observations of the training fields' plaquettes, and averaging nonlinear estimates need not preserve the normal equations. A fitted plaquette must not be reused as independent evidence that the fit predicts those coefficients.

## A lower-traffic member of the same family

Restricting $d=0$ yields the best degree-one scalar polynomial in $D$ for this score. With $s=c^2$ its minimum is
$$
 \epsilon_{\rm poly}=\frac{64+24\mathcal P}
 {4s^2+(16+6\mathcal P)s+64+24\mathcal P}.
$$
This follows by inverting the leading two-by-two block. The ordinary first-order hopping series $M=c^{-1}I+c^{-2}K$ instead gives $(16+6\mathcal P)/c^4$ for $c\ne0$. The difference measures the gain available **without changing the half-spin projector**.

On one hop the full fit uses $bP_h+dP_{-h}$. If both numbers are nonzero its spin rank is four, while a nonzero single projector has rank two. At the published central values $u-v$ is small but nonzero. For an isolated Wilson face with fixed links, general complex sources and one-way linear packing, that is 12 versus 6 complex components per crossing site. Sending just the usual half spinor drops a genuine term. The equal number of hop calls in [the paper's Sec. 4.1](https://arxiv.org/pdf/2610.06612#page=5) therefore does not prove equal communication volume. Fused paths, reused remote fields or a different source contract need a joint cut analysis.

The decision is between distinct admissible implementations at a specified error. One can evaluate the best projector-preserving polynomial and the full one-hop optimum from existing statistics before considering training. A lower average inverse residual does not by itself imply a smaller error on slow modes, fewer verified Krylov steps, or lower cost at fixed uncertainty for a physical observable.
