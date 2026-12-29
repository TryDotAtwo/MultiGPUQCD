# Which scales and residuals are admissible for a diagonal KL approximation?

[Review index](README.md) · [Rational implementations](kl-forms.md) · [Error layers](overlap-accuracy.md) · [Spectral interval](chebyshev-window.md) · [Physics tests](brillouin-cost.md)

The assertion that evaluating a rational function needs no preliminary eigensolve is different from a guarantee that a particular order meets a prescribed accuracy. The following derivations separate two decisions. The **approximation** depends on the spectrum. The **application error** for the partial fractions can sometimes be bounded without any spectral probe. The analysis is for Hermitian kernels with the ordinary real sign and exact arithmetic on the stated input vectors. It does not apply unchanged to the [non-Hermitian overlap at nonzero chemical potential](https://arxiv.org/pdf/0910.1048).

## Even and odd exponents

[Neuberger, 1998](https://arxiv.org/pdf/hep-lat/9806025#page=4) discusses rescaling but cautions that a uniform criterion can differ from the low-mode physics of interest. [Edwards, Heller and Narayanan, Eqs. 18–20](https://arxiv.org/pdf/hep-lat/9807017#page=7) take an **even** exponent and give the inverse geometric mean of the spectral endpoints as the optimal scale for the uniform problem there. [Brower, Neff and Orginos, Fig. 1 and §2](https://arxiv.org/pdf/1206.5214#page=6) describe the reciprocal symmetry of the even polar approximation and the role of rescaling a Möbius kernel at finite fifth dimension.

For diagonal Kenney–Laub (KL) order $n\ge1$, write $m=2n+1$, now an **odd** exponent. This $m$ is unrelated to a quark mass. For $x>0$ define

$$
 q(x)=\frac{1-x}{1+x},\qquad
 f_n(x)=\frac{1-q(x)^m}{1+q(x)^m}.
$$

Extend by oddness to negative arguments and by zero at zero. This is [Dürr and Koutsou, Eqs. 11–14](https://arxiv.org/pdf/1701.00726#page=7). On $x>0$, $f_n$ increases from zero through one to infinity, and $f_n(1/x)=1/f_n(x)$. In particular it overshoots one on the high side. Composition multiplies **exponents** because $q(f_n(x))=q(x)^m$. In the indexing of [Eqs. C4–C8](https://arxiv.org/pdf/2606.27989#page=15), the order after composition must satisfy $2n''+1=(2n+1)(2n'+1)$. [The line after C4 in v1](https://arxiv.org/html/2606.27989v1) sets the order itself equal to the product, which is inconsistent with the binomial degrees. Two order-one maps give order four, as can also be checked from [the executable coefficients](kl-forms.md).

## Exact interval test

Suppose the relevant spectrum of $|X|$ is enclosed in $[l,u]$, $0<l\le u$. Deflated modes must be accounted for separately. For an allowed uniform absolute sign error $0<\tau<1$ and scale $s>0$, put

$$
 A=\left(\frac{\tau}{2-\tau}\right)^{1/m},\qquad
 B=\left(\frac{\tau}{2+\tau}\right)^{1/m}.
$$

The requirement on the whole interval is equivalent to

$$
 \boxed{\quad
 \frac{1-A}{(1+A)l}\ \le s\ \le\
 \frac{1+B}{(1-B)u}.\quad}
$$

Indeed the smallest positive value must be at least $1-\tau$, giving $q(sl)^m\le\tau/(2-\tau)$, and the largest at most $1+\tau$, giving $q(su)^m\ge-\tau/(2+\tau)$. Inverting the real odd power and the decreasing $q$ gives the endpoints. Emptiness rules out a uniform guarantee on that interval at that order. The actual spectrum may occupy a smaller set. Increasing $n$ expands the feasible range, so the first admissible order is specified without an empirical cutoff.

For $l<u$ the unique minimizer of the worst endpoint error solves $f_n(sl)+f_n(su)=2$. At the inverse geometric mean the two positive values are reciprocal and unequal, so their sum exceeds two. The optimum for the odd form is strictly **smaller**. For $l=u$ the scale $1/l$ is exact. For a uniform sign-squared bound $\|f_n(sX)^2-I\|\le\zeta<1$, use the same two tests with lower and upper endpoint demands $\sqrt{1-\zeta}$ and $\sqrt{1+\zeta}$. A squared relative defect on sampled vectors is a different criterion.

A change of $s$ leaves the exact sign invariant. It changes the finite rational operator and is only a candidate where that change is allowed. The same applies to $n$ and low-mode replacement. Spectral bounds can come from [verified Wilson](wilson-gap.md) or [Brillouin](brillouin-spectrum.md) hypotheses or another applicable enclosure. If there is no positive lower bound, no fixed finite order covers an interval extending down to zero with $\tau<1$.

At fixed $n$ and positive shift $\sigma$, a condition-ratio bound for $s^2X^2+\sigma I$ is $(s^2u^2+\sigma)/(s^2l^2+\sigma)$. It increases with $s$ if $u>l$. The same monotonicity holds for $Q_n(s^2u^2)/Q_n(s^2l^2)$ for the positive-coefficient single denominator. Indeed the logarithmic derivative of $Q_n(y)$ with respect to $\log y$ is the mean power under weights proportional to its terms, and the derivative of that mean is the variance. These are algebraic weights. Thus the smallest feasible scale minimizes these upper bounds at that order. Neither argument minimizes elapsed time, predicts the conditioning of the full massive problem, nor prices the loss of approximation margin.

## Partial fractions with correlated and independent residuals

Let $H=sX$, $\theta_j=(2j-1)\pi/(2m)$, $\sigma_j=\tan^2\theta_j$, $c_j=2/(m\cos^2\theta_j)$ for $1\le j\le n$. [Eqs. C9–C12](https://arxiv.org/pdf/2606.27989#page=16) give

$$
 f_n(H)b=\frac{Hb}{m}+\sum_{j=1}^n c_jH(H^2+\sigma_j I)^{-1}b .
$$

If $r_j=b-(H^2+\sigma_j I)y_j$ are true residuals, the application error from replacing the shifted solutions by $y_j$ is

$$
 e=\sum_j c_j H(H^2+\sigma_j I)^{-1}r_j .
$$

The following bounds concern **this term alone**. Solving for an RHS of $Hb$ instead changes the residual identity. For $x\ge0$ put

$$
 h_j(x)=\frac{c_j x}{x^2+\sigma_j},\quad
 p_j=\max h_j=\frac{2}{m\sin(2\theta_j)},\quad
 g(x)=\sum_j h_j(x)=f_n(x)-x/m .
$$

There is a global $G=\max_{x\ge0}g(x)<1$. For $x=\tanh y$ in $[0,1)$ we have $f_n(x)=\tanh(my)$ and $f'_n(x)=m\cosh^2 y/\cosh^2(my)$. This derivative decreases strictly from $m$ to zero because $m\tanh(my)>\tanh y$ for $y>0$. Hence $g$ attains its maximum there at the unique positive $y$ with $\cosh(my)=m\cosh y$, and the value is less than one. At one $g=1-1/m$. For $x=\coth y>1$, $f_n(x)=\coth(my)$ and $f'_n(x)=m\sinh^2y/\sinh^2(my)<1/m$, so $g$ decreases on that whole ray. One can simply use 1 instead of computing $G$.

**Collinear case.** If $r_j=\alpha_j r$ and $|\alpha_j|\le1$, the scalar absolute value of the summed multiplier at any eigenvalue $\lambda$ is bounded by $g(|\lambda|)$. Thus $\|e\|\le G\|r\|$. This is sharp over arbitrary Hermitian spectra and such residuals by taking a common residual at the maximizing eigenvalue. It does not assert that a specific multi-shift recurrence reaches the extremizer.

**General case.** More generally, write $r_j=\alpha_j r+d_j$, $|\alpha_j|\le1$. The deviations may point in any directions. Then

$$
 \boxed{\quad
 \|e\|\le G\|r\|+\left(G\sum_j p_j\|d_j\|^2\right)^{1/2}.\quad}
$$

At each eigenvalue apply Cauchy–Schwarz to $\sum h_j d_j$ with weights $h_j\ge0$. Its squared modulus is at most $(\sum h_j)\sum h_j |d_j|^2$. Sum over the eigenbasis and use $g\le G$, $h_j\le p_j$. This proves the bound, including the conservative choice $r=0$. When a narrower enclosure is known the maxima can instead be taken over that range. For very unequal residual sizes also compare the elementary triangle bound $\sum p_j\|r_j\|$.

If every residual has norm at most $\epsilon$, then $\|e\|\le\epsilon\sqrt{G H_n}$, where $H_n=\sum_{k=1}^n1/k$. Indeed $k_j=\min(2j-1,m-2j+1)$ runs once through $1,\ldots,n$ by parity. Since $\sin(\pi k_j/m)\ge2k_j/m$, $p_j\le1/k_j$. Thus even without collinearity one can improve the harmonic growth of the elementary separate-pole sum to its square root.

## Why a constant cannot suffice in the independent case

Here is an analytic worst-case family for **norm information alone**. For each complete group $j=2^k,\ldots,2^{k+1}-1$ with $2^{k+1}\le m/4$, use an orthogonal eigenvector $v_k$ of a positive diagonal matrix with eigenvalue $x_k=2^k\pi/m$. Set $r_j=\epsilon v_k$ for that group and the remaining residuals to zero. For any common $b$ these can be realized as residuals of approximate solutions by defining $y_j=(H^2+\sigma_j I)^{-1}(b-r_j)$.

In a group $\theta_j\le 2x_k\le\pi/4$, so $\tan\theta_j\le(4/\pi)\theta_j\le(8/\pi)x_k$ by convexity on this interval. Also $c_j\ge 2/m$. Summing the $2^k$ terms yields

$$
 \sum_{\text{group }k}h_j(x_k)
 \ge\frac{2}{\pi(1+(8/\pi)^2)}.
$$

The groups contribute on orthogonal eigenvectors. Hence a bound based only on equal individual residual limits needs a factor at least a constant times the square root of the number of groups, which grows as $\sqrt{\log m}$ in the resulting norm. The upper and lower orders match. This example lets the spectral range expand towards zero. It does not prove such deterioration on a fixed gapped interval, for exact multi-shift CG or on a QCD ensemble.

## Comparison with error estimators

* [Van den Eshof et al., Theorem 7](https://arxiv.org/pdf/hep-lat/0202025#page=21) exploit the shifted residual relation and the uniform rational approximation. [Frommer and Simoncini](https://www.dm.unibo.it/~simoncin/stopping.pdf) use Krylov information and quadrature for rational matrix functions. These conditions provide more information than individual residual caps.
* [Frommer, Kahl, Lippert and Rittich, Algorithm 4.1 and Figs. 6.2–6.3](https://arxiv.org/pdf/1204.5052#page=16) recover a secondary Lanczos process from recurrence data. Their upper bounds require an appropriate lower spectral bound and account for a lag. The Wilson tests use Zolotarev and remove 30 low modes. The effective squared condition ratio is about 50,000 on $8^4$ and 3,700 on $16^4$. The larger problem converges better here. The number of modes alone does not describe the remaining interval. For their separate cylindrical-shell example they estimate a lower endpoint from a nearly stationary Ritz value. That heuristic cannot replace a spectral certificate for a new input.
* True collinearity, the shift-by-shift recursive scalar estimates and explicit residuals after rounding or early removal of poles are distinct. The multipliers may be known in exact arithmetic while the deviations $d_j$ are unknown. A weighted-sum-only implementation may lack the vectors to check them. A conservative norm guarantee is useful if available from the existing algorithm. Additional shifted operator applications, reductions or basis storage need to be priced before deciding to obtain sharper information.

The final error budget must still include the sign approximation, subspace leakage, floating-point evaluation and outer solve as appropriate to the observable. A simple admissible plan can dominate a more finely tuned one when only a few vectors remain.
