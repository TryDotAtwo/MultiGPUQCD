# Is the Wilson projector optimal at half-spin traffic?

[Review](README.md) · [One-hop objective and notation](one-hop-fit.md) · [Linear message rank](halo-rank.md) · [GPU packing](halo-bytes.md)

For the normalized inverse-residual loss studied by [Pfahler et al.](https://arxiv.org/pdf/2610.06612#page=4), a general learned hop can use both spin projectors. If the network interface permits only one half spinor per crossing, could some **other** pair of spin directions beat the usual Wilson projector? Under a checkable condition, optimizing all the rank-two spaces gives exactly the best scalar polynomial of degree one. No symmetry of the candidate is imposed. This is a statement about approximation quality for an explicit communication contract.

## Domain and result

Use $D=cI-K$ and $M=W_0+\sum_h W_h H_h$ as in [the one-hop derivation](one-hop-fit.md), extents above four, and assume the oriented plaquette means are a common real $\mathcal P$. The $W_h$ are shared unrestricted complex spin matrices with $\operatorname{rank}W_h\le2$ on **each** signed hop, and $W_0$ is unrestricted. This is the per-hop rank constraint for one-way linear color-covariant packing with one remote source, no reusable communicated inputs and full spin-color output. Dense local maps before and after the transport are allowed. A joint message serving several destinations is a different constraint.

Let $s=c^2>0$ and define
$$
 \Delta=4s^2+(16+6\mathcal P)s+64+24\mathcal P,\quad
 a=\frac{c(4s+16+6\mathcal P)}{\Delta},\qquad b=\frac{4s}{\Delta}.
$$
If
$$
 s-8\ \ge\ \left|\frac{16+6\mathcal P}{s}+\frac32\mathcal P\right|,
$$
the global minimizer includes $M_*=aI+bK$ and the loss is $(64+24\mathcal P)/\Delta$. Strict inequality implies uniqueness in this class. For instance the inequality holds at the paper's $m=1$ for every allowed common plaquette mean. It follows there from $s=25$, $|\mathcal P|\le1$, and $17>22/25+3/2$. Failure of the inequality gives no verdict.

## Proof without averaging low-rank candidates

Averaging symmetry-related rank-two matrices can raise their rank. Use symmetry only for the **gradient at the polynomial**, then bound the cost of any competing factorization.

Write the loss as $F(M)=\mathbb E\|(MD-I)\|^2$ in normalized Frobenius norm and its differential as $2\operatorname{Re}\sum_i\langle G_i,\delta W_i\rangle_s$, including the center. Here $\langle A,B\rangle_s=\operatorname{tr}(A^\dagger B)/4$. By the signed-axis invariance of the quadratic and the symmetry of $M_*$, the gradient at $M_*$ has a scalar center and the same two scalar projector coefficients for every hop. The normal equations for $a,b$ make the center and forward-projector coefficient zero. The derivative along $K^\dagger$ from the three-by-three system gives
$$
 G_h=gP_{-h},\qquad
 4g=-4ca+6\mathcal P b+4,\qquad
 g/b=(16+6\mathcal P)/s+3\mathcal P/2.
$$
The factor four is $\sum_h\|P_{-h}\|_s^2$.

For any competitor put $E_h=W_h-bP_h$, $E_0=W_0-aI$, $E=M-M_*$ and $N=\sum_h\|E_h\|_s^2$. For every phase $\omega$, $b(P_h+\omega P_{-h})$ has four identical singular values $|b|$. Its best rank-two squared approximation error is attained by $bP_h$. Comparing any $W_h$ of rank at most two to that choice, expanding and choosing the phase gives
$$
 2|b|\,|\langle P_{-h},E_h\rangle_s|\le\|E_h\|_s^2 .
$$
Thus even allowing the spin space to rotate, the gain in the linear part of $F$ is at most $|g/b|N$.

The quadratic part has a lower bound that uses locality instead of the smallest singular value of $D$. In normalized full trace, $K+K^\dagger=\sum_h H_h$. Among displacements in the support of $E$, one extra hop can connect only the center with a neighbor. Therefore
$$
\begin{aligned}
 \|ED\|^2
 &=s(\|E_0\|_s^2+N)-2c\operatorname{Re}\langle E_0,\sum_h E_h\rangle_s+\|EK\|^2\\
 &=\|cE_0-\sum_h E_h\|_s^2+sN-\|\sum_h E_h\|_s^2+\|EK\|^2\\
 &\ge (s-8)N.
\end{aligned}
$$
The eight arises from Cauchy–Schwarz over eight signed hops. The identity uses unitarity of the links and holds on each field. Adding the differential and the quadratic part proves $F(M)-F(M_*)\ge(s-8-|g/b|)N$. Under strict inequality equality requires $N=0$, and then $E_0=0$ by the center term.

## An extension that does not require isotropy

The same calculation gives an a posteriori certificate for **any** one-hop coefficients on the same stencil. Compute the exact gradient $G$ from the oriented plaquette moments. Suppose $G_0=0$. On each hop select a nonnegative $\lambda_h\le s-8$ such that the proposed $W_h^*$ is a best rank-constrained approximation to $W_h^*-G_h/\lambda_h$ in Frobenius norm (for $\lambda_h=0$ require $G_h=0$). The rank cap can vary by direction. The best-approximation inequality gives
$$
 2\operatorname{Re}\langle G_h,W_h-W_h^*\rangle_s
 \ge -\lambda_h\|W_h-W_h^*\|_s^2 .
$$
Together with the same curvature bound this proves global optimality. Feasibility of the certificate can be tested by singular values and subspaces. It is sufficient, with no assertion that every optimum satisfies it. Without a certificate, the exact unconstrained Gram solution still gives a lower bound on the rank-constrained loss.

The timing question remains empirical. A collective exchange of already projected fields, a second application using the same inputs, or a contraction needing only a trace can change the communication frontier. Likewise a good one-hop inverse need not be an optimal smoother or reduce a physical estimator's uncertainty.
