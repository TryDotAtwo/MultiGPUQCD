# When a pointwise upper prescription fails but the HVP tail is bounded

[Review](README.md) · [Evidence on HVP tails](hvp-tail-record.md) · [BMW HVP](bmw-hvp.md)

**The quantity being bounded matters.** For the finite-time normalization in [Bazavov et al., supplemental Eq. 11](https://arxiv.org/pdf/2412.18491#page=12), even a true lower spectral threshold need not give a pointwise upper bound on the forward correlator. Under specific positive spectral assumptions the very same replacement gives the **sharp upper bound on the integrated tail** with full or long-distance time-momentum weights. The calculation below separates these two statements. It does not assign an error to any published ensemble.

## What is assumed

Use lattice units, even temporal extent $T$, anchor $t_c<T/2$, $D=T/2-t_c$ and $z=e^{-E}$. Suppose each forward contribution $a e^{-Et_c}$, $a\ge0$, contributes
$$
a\left[e^{-Et_c}+e^{-E(T-t_c)}+2e^{-ET/2}\right]
= a z^{t_c}(1+z^D)^2
$$
to the measured anchor $C_T(t_c)$. This is the shape in the denominator of Eq. 11. Its time dependence is also that of the $\cosh+1$ in [BMW Eq. 81](https://arxiv.org/pdf/2002.12347#page=30), with a possible energy-dependent normalization. Identifying the forward amplitude requires fixing that normalization. Here it is fixed by the displayed equation. Assume $E\ge E_*>0$ for all states. Finite positive sums or integrals are allowed.

This is a **model of the relation between finite and forward contributions**. A general thermal spectral sum, a freely fitted constant and a single pion thermal term need not obey it state by state. The two-tower fit in [Eq. 4](https://arxiv.org/pdf/2412.18491#page=3) has a separately fitted constant. The paper also discusses using the free two-pion energy as an approximation. None of the following proves that the free threshold or the model is exact.

## One time slice

Divide the desired forward correlator at $t_c+u$ by the measured anchor. The result is an average with nonnegative weights adding to one, of
$$
r_u(E)=\frac{e^{-Eu}}{(1+e^{-DE})^2}.
$$
Replacing every energy by $E_*$ is valid as an upper bound for all these spectra **exactly when**
$$
u\ge\frac{2D}{1+e^{DE_*}} .
$$
Indeed the logarithmic derivative is $-u+2D/(1+e^{DE})$, strictly decreasing. Below the stated lag the sharp maximizer for $u>0$ is $D^{-1}\log((2D-u)/u)$, which is larger than $E_*$. At $u=0$ the supremum is one as $E\to\infty$. A single state suffices to witness failure, or one may add arbitrarily little weight at the threshold if that level must be occupied. The corresponding lower prescription $C_T(t_c)e^{-E_{\rm fit}u}$ also need not bound a forward target from below. At $u=0$ it includes the very images the forward target omits.

## The integrated result

Let $D\ge2$ be an integer and $A(z)=\sum_{u\ge0}w_u z^u$. Assume $0\le w_0\le\cdots\le w_{2D}$, with arbitrary nonnegative weights after $2D$. Upper summation limits can be finite. Then
$$
\boxed{\displaystyle
\sum_{u\ge0} w_u C_\infty(t_c+u)
\ \le\ C_T(t_c)\frac{A(e^{-E_*})}{(1+e^{-DE_*})^2}.}
$$
The single level $E_*$ attains equality. The width $2D$ is the least last index that works uniformly for nondecreasing sequences on the retained interval and arbitrarily small positive thresholds. The theorem permits a final half-weight beyond that width. For an infinite sum assume convergence at $e^{-E_*}$.

**Proof.** It suffices to show $A(z)/(1+z^D)^2$ is nondecreasing for $0<z<1$. Its logarithmic derivative with respect to $\log z$ is the mean index under weights $w_u z^u$ minus $2Dz^D/(1+z^D)$. On $0,\ldots,2D$, tilting a geometric sequence by nondecreasing weights can only increase the mean since the index and the weights have nonnegative covariance. Adding later indices cannot reduce the mean. A vanishing initial block is immediate. Thus the hardest case is unit weights through $2D$ and zero after.

Put $x=-\log z$, $c=\cosh(Dx/2)$ and $S=\sum_{k=1}^{D-1}\cosh((D/2-k)x)$. Pairing powers gives
$$
\frac{1+z+\cdots+z^{2D}}{(1+z^D)^2}
=1+\frac{S}{2c}-\frac1{4c^2}.
$$
Each term in $S$ has logarithmic derivative in $x$ at most $(1-2/D)c'/c$, because $|D/2-k|\le D/2-1$ and $\tanh$ increases. Consequently the derivative of the right side is at most
$$
\frac{c'}{c}\left[-\frac{S}{D c}+\frac1{2c^2}\right]\le0
$$
since $2Sc\ge 2(D-1)\ge D$. This proves monotonicity. With uniform weights ending at $K<2D$, the logarithmic derivative in $\log z$ tends to $K/2-D<0$ as $z\uparrow1$. That proves minimality in the specified class. The restriction $D\ge2$ also matters. For $D=1$ and uniform weights through two, the derivative in $z$ at zero is negative.

The continuous analogue needs no integer restriction. With unit density from 0 to $2D$ the corresponding ratio is $\tanh(DE/2)/E$, decreasing in $E>0$. Tilting by a nondecreasing weight on that interval and adding nonnegative weight beyond it again increases the mean lag.

## Why this covers common time weights, conditionally

[Bernecker and Meyer, Eqs. 83–85](https://arxiv.org/pdf/1107.4388#page=8) write the **complete** weight multiplying the correlator, including the external $t^3$ in their convention, as a positive superposition of
$$
Q^2t^2-4\sin^2(Qt/2).
$$
Its derivative is $2Q(Qt-\sin(Qt))\ge0$ for $Q,t\ge0$. The [long-distance window in Eq. 3](https://arxiv.org/pdf/2412.18491#page=2) is nonnegative and increasing as well. The infinite-time reconstruction through $2N_t$ described [after Table I](https://arxiv.org/pdf/2412.18491#page=4) reaches beyond $t_c+2D=T-t_c$. A final trapezoid half-weight there is harmless. The relevant condition concerns the **first** $2D+1$ tail weights. The proof does not give a general guarantee for a narrow intermediate window, an early termination or a signed combination of windows.

Two extensions clarify the physical scope.

* A nonnegative additive contribution to the measured anchor with zero forward target can only loosen the upper bound. More generally the same upper bound holds if the measured anchor dominates the stipulated sum. A smaller thermal contribution need not suffice.
* For an oscillating tower with nonnegative magnitudes and the same normalization, choose an anchor parity where both towers enter positively. Each later signed term is bounded above by its unsigned magnitude. The same upper bound follows with a common threshold. At the other parity there is no finite universal upper bound from that anchor alone. Add equal amounts to two opposite towers at equal energy. They cancel at the anchor and reinforce at odd lags. Their contribution to any tail with a positive odd-lag weight can grow without limit. The example respects nonnegativity of the total correlator if the original ordinary tower dominates.

For a calculation that uses the same measured value on both sides of every proposed switch, the exact criterion for a specified weight sequence and threshold is simply whether $A(z)/(1+z^D)^2$ attains its maximum over $0\le z\le e^{-E_*}$ at the right endpoint. This includes incomplete windows and irregular quadrature. For finite weights it is a one-variable polynomial sign problem after clearing denominators. No extra Dirac solve is involved. The criterion is conditional on the spectral representation and applies to a mean at a fixed switch. It supplies neither a confidence level for a noisy estimate nor protection against a data-dependent choice of switch.
