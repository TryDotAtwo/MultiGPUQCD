# Zolotarev normalization • a one-sided sign error and a sharp massive gap

[Review index](README.md) · [Overlap accuracy](overlap-accuracy.md) · [Implementation using endpoint normalization](julia-overlap.md) · [TWQCD campaigns](twqcd.md)

Which uniform bound is appropriate when a code has the Zolotarev poles but fixes the sign to be exactly one at the lower positive endpoint? The distinction matters even with complete spectrum coverage, exact shifted solves and no projected modes. The calculation below also checks a claim in a published domain-wall construction.

## Match the rational functions

Write $x=|\lambda|/l\in[1,u/l]$, where $l,u$ bound the absolute eigenvalues of the Hermitian kernel. For degree $(n,n)$ write the positive-half minimax sign approximation as

$$ f(x)=x d_0\prod_{j=1}^n\frac{x^2+c_{2j}}{x^2+c_{2j-1}}. $$

The error $1-f$ alternates at $2n+2$ points from $+d$ at $x=1$ to $-d$ at $x=u/l$. See [Chiu et al., Eqs. (29)–(35)](https://arxiv.org/pdf/hep-lat/0206007) and [Chiu, Phys. Lett. B 744 (2015), Appendix A](https://doi.org/10.1016/j.physletb.2015.03.036). Here $d$ is the minimax **sign** error, not a bound on the square of the sign.

[The Julia coefficient builder](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L14-L43) uses the complementary ratio $l/u$ in the arithmetic–geometric mean. Its back substitution evaluates the amplitude for multiples of $K/(2n+1)$ with $K$ the complete integral at modulus $\sqrt{1-(l/u)^2}$. Compare [DLMF 22.20.1–5](https://dlmf.nist.gov/22.20#ii). The returned nodes are $l^2\tan^2\varphi=l^2 c_j$ with alternating poles and zeros. But the product normalization is $l^{-1}\prod(1+c_{2j-1})/(1+c_{2j})$. After rescaling to $x$, this is the coefficient in [Eqs. (16)–(17) of the published paper](https://scoap3-prod-backend.s3.cern.ch/media/files/9656/10.1016/j.physletb.2015.03.036.pdf#page=4). This identifies the mathematical target of the finite-precision implementation. It does not equate the entire four-dimensional code with a particular five-dimensional action.

## Scaling the function also scales the ripple

For any positive multiplier $s$, the error becomes $1-s+s(1-f)$. The following intervals in exact arithmetic are attained at the alternating extrema.

| Choice | $s$ | Range of $1-sf$ |
|---|---:|---:|
| Equal ripple about zero | $1$ | $[-d,d]$ |
| No overshoot | $1/(1+d)$ | $[0,2d/(1+d)]$ |
| No undershoot, exact lower endpoint | $1/(1-d)$ | $[-2d/(1-d),0]$ |

The paper's [§3 after Eq. (17) and §5](https://scoap3-prod-backend.s3.cern.ch/media/files/9656/10.1016/j.physletb.2015.03.036.pdf#page=5) give $2d$ for both one-sided extrema and describe a constant shift in the deviation. The same statement occurs in the [preprint](https://arxiv.org/pdf/1503.01750#page=11). As an exact statement it conflicts with the coefficients in the paper. In particular the no-undershoot variant **exceeds** $2d$ by $2d^2/(1-d)$ for $0<d<1$. The no-overshoot variant stays below $2d$. The distinction is second order when $d$ is small. At the quoted $d\simeq5.39\times10^{-6}$ for degree $(8,8)$ in Fig. 1(b), the difference from $2d$ is only about $5.8\times10^{-11}$. The plots would hardly discriminate the formulas.

The reported $24^3\times48$, $2+1$ flavour experiment used **even** $N_s=16$ and Eq. (9) for the sea. Reflection symmetry then enforces nonnegative deviation on the positive interval. The valence residual masses with and without reflection symmetry were $0.00024(1)$ and $0.00014(1)$ in lattice units on the same ensemble. Their ratio is an observable-dependent comparison, incapable of testing the exact extremum of the odd-$N_s$ sign function. This algebra does not invalidate those measurements.

## A bound with physical units fixed

Take the [overlap convention](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/docs/src/overlap.md#L38-L49)

$$ D_m=(\rho+m/2)I+(\rho-m/2)J E,\quad J=\gamma_5,\quad 0<m<2\rho. $$

Extend $sf$ oddly over the negative interval to form $E$. If overshoot is at most $P$ then $\|E\|_2\le 1+P$ and, by the reverse triangle inequality,

$$ \sigma_{\min}(D_m)\ \ge\ m-(\rho-m/2)P . $$

For lower-endpoint normalization this is $(m-2\rho d)/(1-d)$. Strict positivity is guaranteed when $m>2\rho d$. If the bound fails, an actual small singular value depends on the spectrum and on how $J$ acts. The sign-square defect can reach $4d/(1-d)^2$ since $\max(sf)=(1+d)/(1-d)$. These are uniform statements about the fixed rational map before coefficient rounding, inexact applications, or projection.

## An elementary witness at the boundary

The following illustration allows the equality case to be checked without elliptic function software. Put $r=\sqrt{21/5}$, $K_*=3r/5>1$, and on $[1,7r]$ take

$$ h(x)=\frac{x(x^2+63)}{15x^2+49}. $$

Indeed $h(x)-1=(x-1)(x-7)^2/(15x^2+49)$, and $h'(x)=15(x^2-49)(x^2-21/5)/(15x^2+49)^2$. Hence the successive values at $1,r,7,7r$ are $1,K_*,1,K_*$. It follows that $2h/(1+K_*)$ is the degree $(1,1)$ minimax solution with $d=(K_*-1)/(K_*+1)$. To improve strictly on these four alternating deviations a competing function $xR(x^2)$ would need three crossings. After cancelling $x$ and clearing the pole-free denominators the difference has degree at most two in $x^2$. This also fixes the endpoint-normalized shape. In domain-wall notation $(1-h)/(1+h)=(1-x)(7-x)^2/[(1+x)(7+x)^2]$, the transfer product for palindromic dimensionless weights $(1/7,1,1/7)$.

Now choose an even periodic free four-dimensional Wilson lattice, $\rho=1$, $\kappa=1/6$. With $a_\mu=1-\cos p_\mu\in[0,2]$ the squared absolute kernel eigenvalues are

$$ |\lambda(p)|^2=\frac{(\sum_\mu a_\mu-1)^2+\sum_\mu\sin^2 p_\mu}{9}
=\frac{1+2\sum_{\mu<\nu}a_\mu a_\nu}{9}. $$

Thus $1/3\le|\lambda|\le7/3$. Set $l=1/(3r)$ and $u=7/3$. This is a valid enclosing interval, including slack at the lower end. At zero momentum $H=-J/3$ and $|\lambda|/l=r$. Applying the endpoint-normalized odd function gives $JE=-K_* I$ there. With $m=2d>0$ the approximate massive block vanishes exactly while the exact overlap block is $m I$. The lower bound is sharp within this class of Wilson problems. The example deliberately uses **one pole** to exhibit a logical failure of a uniform guarantee. It says nothing about the incidence of a near-singular solve at production degrees or default parameters.

## What a selector can decide without a trial

Suppose the admissible positive-half deviation has lower limit $-P$ and upper limit $N$, $P\ge0$, $0\le N<1$. Within the family of positive rescalings of this shape the complete feasible interval is

$$ \frac{1-N}{1-d}\le s\le\frac{1+P}{1+d},\qquad
d\le\frac{P+N}{2+P-N}. $$

The second inequality is equivalent to nonemptiness. It follows from the two attained extrema. The contract may impose additional constraints through reflection symmetry, an exact endpoint, the determinant being simulated or a required massive gap. Deduct other error contributions before using a uniform allowance. Filter by these constraints before comparing storage, poles, shifted iterations and device layout. A different normalization of a sea operator changes the measure and requires a physically justified correction or a different ensemble. No timing study can decide that equivalence.
