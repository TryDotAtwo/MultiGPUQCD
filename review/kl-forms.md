# Three rational evaluations and two sides of a polynomial solve

[Review index](README.md) · [Observable comparisons](brillouin-cost.md) · [QPB v1 residual](qpb-residual.md) · [Overlap error](overlap-accuracy.md) · [Four versus five dimensions](four-or-five.md)

**Two distinct questions.** How should a rational function be applied to a vector? How should a linear system *containing* that rational function be solved? The least expensive answer to the former can lose on the latter. There is also a consequential difference between multiplying through on the left and changing variables on the right.

## What the timing tables actually say

[Dürr, Gregoriou and Koutsou, Tables I–II and Appendix A](https://arxiv.org/pdf/2606.27989#page=4) compare variants on the same quenched configuration at $24^3\times48$, $\beta=6.2$, one APE step with weight 0.72, $\rho=1$ and $c_{\rm SW}=0$. Their JURECA-DC setup distinguishes single-node applications from physical calculations on eight nodes, with two 64-core CPUs per node. There are three forms.

* SF evaluates a single fraction by solving for the polynomial denominator.
* PF decomposes it into positive shifts of the squared kernel and shares a Krylov space through multi-shift CG.
* MU clears the denominator in the massive inversion itself. This avoids an inner sign solve at each step but changes conditioning and the residual.

For one **massless forward application** on a Gaussian random vector, the SF and PF costs at order one are 0.091 and 0.072 core-hours on Wilson, 0.078 and 0.071 on Brillouin. At order five they are $>384$ and 0.221 on Wilson, 4.80 and 0.203 on Brillouin. A censored run gives a lower bound on the cost. The high-order loss of the single denominator is substantial.

For a **massive inversion** at $am=0.15$, Table II gives the following average core-hours per spinor using CGNR. An inequality remains an inequality.

| Kernel | Form | $n=1$ | $n=2$ | $n=3$ | $n=4$ |
|---|---|---:|---:|---:|---:|
| Wilson | PF | 15.4 | 21.6 | 24.8 | 26.8 |
| Wilson | MU | 27.5 | >297 | >6144 | >6144 |
| Wilson | SF | 18.6 | 226.0 | >2048 | >6144 |
| Brillouin | PF | 8.04 | 15.0 | 20.2 | 23.6 |
| Brillouin | MU | 2.45 | 9.73 | 27.9 | 68.3 |
| Brillouin | SF | 9.01 | 36.8 | 107.0 | 260.0 |

The text following Eq. 12 favours PF over both alternatives and quotes uncertainties at most 5%. **Brillouin MU is less expensive at orders one and two** by factors about 3.28 and 1.54. Even opposite 5% perturbations to each cost would leave these two orderings intact. At three and four PF wins. The low orders may fail a chiral or observable requirement. A low-order MU point cannot take the place of a point satisfying that requirement without the corresponding accuracy evidence.

## Why the side matters

Use $\Gamma=\gamma_5$, $X=\Gamma D=X^\dagger$ for the shifted kernel and $Y=X^2$. Write $m$ in lattice units, $c=\rho-m/2\ne0$, $d=(\rho+m/2)/c$ with $\rho>0$. For the order $n$ diagonal Kenney–Laub (KL) rational function $f_n(X)=XPQ^{-1}$ put

$$
 P=\sum_{k=0}^n {2n+1\choose 2k+1}Y^k,\quad
 Q=\sum_{k=0}^n {2n+1\choose 2k}Y^k,\quad
 M=c(dI+\Gamma f_n(X)).
$$

[Appendix C, Eqs. C8–C11](https://arxiv.org/pdf/2606.27989#page=16) gives these coefficients and the PF form. $Q\succeq I$ commutes with $X$ but need not commute with $\Gamma$. $M^\dagger=\Gamma M\Gamma$ for this fixed approximation.

**Left.** The paper's Eq. 12 applies $T=Q\Gamma$ on the left, solving $TMx=Tb$. The coefficient operator is $c(dQ\Gamma+XP)$. An ordinary transformed residual divided by $\|Tb\|$ can underestimate the original relative residual by up to a factor $\kappa_2(T)$ in the norm bound. CGNR adds another transformation. With $r=b-Mx$, its normal residual is $M^\dagger T^\dagger T r$ and the corresponding source is $M^\dagger T^\dagger T b$. If $M$ is invertible, a relative norm below $\epsilon$ implies only the general estimate

$$
 \frac{\|r\|}{\|b\|}\le
 \kappa_2(M^\dagger T^\dagger T)\,\epsilon
 \le\kappa_2(M)\kappa_2(Q)^2\,\epsilon .
$$

This applies to exact residuals for fixed operators, with $T=I$ for ordinary CGNR. It is a worst-case upper bound, not a prediction of actual loss. Appendix A compares squared norms to $\epsilon_{\rm CG}^2$ for the modified problem with $\epsilon_{\rm CG}=10^{-6}$, tightening MU for Wilson starting at $10^{-7}$ at order one to obtain consistent results. The multi-shift tolerance is given as at most $10^{-6}$. The absence of a significant PCAC change in their tighter test cannot be imposed as an error guarantee on other observables.

**Right.** Substitute $x=Qy$ and solve $A y=b/c$ with $A=MQ/c=dQ+DP$. Now

$$
 b-MQy=c(b/c-Ay),\qquad (\Gamma M Q)^\dagger=Q\Gamma M.
$$

The first identity preserves the relative norm of the **ordinary** residual before reconstruction in exact arithmetic. The second shows that the two coefficient operators before scalar normalization have identical singular values. A conditioning argument using only those singular values cannot determine which formulation has the better stopping contract. The Krylov methods, sources and error propagation upon evaluating $Qy$ still matter. In floating point a reconstruction error $e$ can add up to $\|M\|\|e\|$ to the residual norm. The physical equation here still uses a finite KL approximation.

## An actual right-side implementation

[QPB's example selector](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/mainprogs/overlap-kl/invert/main.c#L442-L516) offers BiCGStab v2 for one or two applications of the KL11 map. [The driver](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/mainprogs/overlap-kl/invert/main.c#L921-L988) initializes the chosen solver once before the source loop. Link preparation precedes its timer. [The dispatch](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L100-L144) sets the negative kernel mass and selects ordinary or Brillouin, with or without clover. The temporal conditions require attention as described in the [v1 trace](qpb-residual.md). The following observations are about this public code, with no assumed link to the executable behind Table II.

| Quantity | One KL11 | KL11 composed twice |
|---|---:|---:|
| Effective diagonal order $n$ | 1 | 4 |
| $P$ coefficients, ascending powers | 3, 1 | 9, 84, 126, 36, 1 |
| $Q$ coefficients, ascending powers | 1, 3 | 1, 36, 126, 84, 9 |
| Kernel calls per $A$ application | 3 | 9 |
| Kernel calls per reconstruction | 2 | 8 |
| BiCGStab plus operator workspace fields | 8 + 4 | 8 + 7 |

The entries follow from [the one-level polynomial](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L19-L74) and [the two-level polynomial](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L19-L115). Two applications of the Hermitian kernel make $Y$. The code reuses powers to form both polynomials then applies $D$ once. The two-level reconstruction comment still mentions $1+3A$ but the function actually evaluates the degree-four denominator. The order follows from [the KL composition law](https://arxiv.org/pdf/1701.00726#page=9). These counts exclude external vectors, gauge and clover fields, halos and preconditioning. The current implementations allocate workspace even for inactive preconditioning branches.

The RHS is scaled by $1/c$ in [the first solver](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L171-L204) and [the second](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L213-L246). For an ordinary unpreconditioned iteration without residual refresh both apply $A$ twice. That costs six or eighteen kernel traversals plus the vector work and dots. [One-level completion](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L206-L282) and [two-level completion](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L248-L324) recompute the residual of $A$ before applying $Q$ and returning the physical vector. The stop test in the loop uses the squared relative norm directly against the argument epsilon. The after-loop failure branch tests the iteration limit. No independent acceptance test of the reconstructed field follows there.

In a distributed implementation the polynomial route exchanges repeated stencil halos and requires storing or recomputing powers. A PF solve instead pays for active shifted vectors, updates and common reductions. Neither the number of fractions nor the step count by itself predicts which will win. Include preconditioning, solver resets across sources, the singular range of the actual kernel, final residual accuracy, live memory and communication on the proposed partition. A [separate issue with reused search directions](qpb-directions.md) can affect the source loop before performance comparisons are even meaningful.
