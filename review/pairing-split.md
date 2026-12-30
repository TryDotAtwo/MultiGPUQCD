# Small-mass splitting and the cost of mixing sectors

[Review](README.md) · [Operator](pairing-kernel.md) · [Leading sector](pairing-positive.md) · [Exact multiplicity](pairing-periphery.md) · [Enclosures](pairing-bounds.md)

[Figure 6 of Yokota et al.](https://arxiv.org/pdf/2302.11273v2#page=12) motivates a practical question. If the two leading levels approach each other as the quark mass decreases, does the iteration for the critical coupling necessarily slow down because of that pair?

**Result for the stated finite staggered kernel.** At fixed box and fixed real chemical potential with nonsingular propagators near $m=0$, write $\lambda_+(m)$ for the leading level in $b=0$ and $\lambda_-(m)$ for the continuation of its massless partner in $b=(1,1,1,1)$. Then

$$\lambda_+(m)-\lambda_-(m)=c\,m^2+O(m^4),\qquad c>0.$$

This derivation uses the [transfer and full-rank argument](pairing-periphery.md). It does not assume a continuum limit or import a measured gap from another volume.

## Why the linear term is absent

At zero mass the two modes belong to different invariant sectors, each simple there. The sector matrices depend real-analytically on $m$ by the free inverse formulas. The simple roots and suitably normalized eigenfields continue analytically near zero, by the implicit function theorem or solving the eigenvalue equations with one linear normalization. The roots stay real since each sector is closed under adjoint and analytic continuation of a simple real root is unique. Exchange is preserved for the same reason.

Let $\epsilon=S_{(1,1,1,1)}$. Since $R_{-m}=-\epsilon R_m\epsilon$, each weighted transfer matrix satisfies $K_{-m}=\epsilon K_m\epsilon$. Conjugation by $\epsilon$ preserves each sector. Both branches are therefore even. Positivity and uniqueness at nonzero mass imply a strictly positive splitting, but by themselves would still allow a fourth-order onset.

## Why the quadratic term is strictly positive

Take the analytic strictly positive right and left fields $H_m,D_m$ for $\lambda_+$ in $b=0$ from the multiplicity proof. At zero mass $H_0$ commutes with $\epsilon$. Continue the second eigenfield $Y_m$ with $Y_0=\epsilon H_0$. Set

$$Z_m=Y_m H_m^{-1},\qquad \omega_m=\lambda_-(m)/\lambda_+(m).$$

Products of fields here are pointwise. For each weighted matrix carrying $q$ to $p$ define

$$E_{p q}=K_{p q} Z_m(q)-\omega_m Z_m(p)K_{p q}.$$

Summation below includes vertex and alias labels. With the sum of trace pairings $\langle D,A\rangle=\sum_p\operatorname{tr}(D(p)A(p))$, direct expansion gives

$$\sum_{p,q,\nu,a}\operatorname{tr}
 [D_m(p) E_{p q} H_m(q) E_{p q}^\dagger]
 =\lambda_+(m)(1-|\omega_m|^2)\,
 \langle D_m,Z_m H_m Z_m^\dagger\rangle.$$

The first term uses the left eigenfield. The two cross terms use $\mathcal M(Z_m H_m)=\lambda_- Z_m H_m$ and its adjoint. The last term uses the right eigenfield. At zero mass every $E$ vanishes because all $K$ commute with $\epsilon$. Both weights in each square are strictly positive.

Suppose all first derivatives $E'_{p q}(0)$ vanished. At the special momentum $p_*$ of the [multiplicity proof](pairing-periphery.md), each nonzero self transfer would then satisfy

$$ K_m Z_m(p_*) K_m^{-1}=\omega_m Z_m(p_*)+O(m^2).$$

Taking two such relations shows that $Z_m(p_*)$ commutes through first order with their **left ratios** $K_m^{(1)}(K_m^{(2)})^{-1}$. For two aliases of the same spatial vertex these ratios are constant multiples of diagonal sign matrices, independent of $m$. They generate all single-bit signs. Thus the derivative $\partial_m Z_m(p_*)|_0$ must be diagonal.

But a spatial self transfer there is proportional to

$$ \gamma_j S_a (m I-i s\gamma_4)/(m^2+s^2),\qquad s=\sin(\bar p_{*4})\ne0.$$

Its value preserves parity. Its mass derivative is a nonzero matrix that flips parity. In the derivative of $E$ the commutator of that derivative with $Z_0=\epsilon$ is nonzero and flips parity. The commutator of the zero-mass transfer with a diagonal derivative of $Z$ preserves parity. These terms cannot cancel, and $\omega'_0=0$. This contradicts the premise.

At least one first derivative of $E$ is therefore nonzero. The sum of positive squares has a strictly positive quadratic coefficient. Since $\lambda_+(1-\omega^2)=(\lambda_+-\lambda_-)(1+\omega)$, the coefficient $c$ is the sum of the corresponding derivative squares with weights $D_0,H_0$, divided by $2\langle D_0,H_0\rangle$. This gives the claimed sign without fitting a curve.

## Consequence for computation

For an initial combination with nonzero projections onto both modes, the ratio of their contributions after $n$ powers contains $(\lambda_-/\lambda_+)^n$. Attenuating that factor to a fixed $0<\delta<1$ therefore takes asymptotically $\lambda_+(0)\log(1/\delta)/(c\,m^2)$ powers as $m$ tends to zero through nonzero values. This is a statement about **mode separation**. It is not a lower bound for estimating $\beta_c$ to a specified absolute error. The [positive interval](pairing-bounds.md) can close much sooner.

Restricting to $b=0$ removes that partner exactly. At fixed finite volume the remaining spectrum in that sector stays separated in modulus near zero mass by continuity and the strict peripheral result. There is no claim of a uniform gap as the volume grows. When both levels matter, running the two sectors independently avoids their mutual deflation. At larger mass a different level can become the second largest, so continuing this branch does not automatically rank the full spectrum.
