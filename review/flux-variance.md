# Variance of the charge-shift weights on a line of constant physics

[Review](README.md) · [Definition and exact Jacobian](flux-map.md) · [Published sector experiments](sector-sampling.md) · [Why tail control matters](missing-modes.md)

## Result

Consider periodic pure 2D U(1) with $V$ plaquettes, the Wilson action and the principal-angle definition of charge. Let $\beta/V\to\kappa\in(0,\infty)$ and keep a nonzero integer $q$ fixed. Use the full-sector maps $f_{\pm q}$ and weights $W_{\pm q}$ of [the construction](flux-map.md) on the **same** zero-sector target draw. Write $\bar W=(W_q+W_{-q})/2$ and $\mathrm{CV}^2(Y)=\operatorname{Var}_0(Y)/(\mathbb E_0Y)^2$. Then

$$
\begin{aligned}
 \mathbb E_0 W_q=\mathbb E_0\bar W&=Z_q/Z_0\ \longrightarrow\ \exp(-2\pi^2\kappa q^2),\\
 \mathrm{CV}^2(W_q)&\sim \frac{2\pi^2 q^2}{3\kappa V^2},\\
 \mathrm{CV}^2(\bar W)&\sim \frac{2\pi^4 q^4}{V^3}.
\end{aligned}
$$

The equality of expectations uses charge conjugation. The variance statement is about reweighting one equilibrium draw, independent of the method used to obtain it. It makes no assertion about the time to equilibrate, a continuous Markov chain's asymptotic variance, growing charge, a general observable within a sector or a dynamical fermion measure.

The first limit is the usual constant-flux cost. The question here is whether an exact repair at the cut spoils the second moment, and whether averaging the two signs buys more than a constant factor. A small probability of visiting the repair region alone would not suffice.

## 1. A uniform comparison for the true zero-sector law

On $H=\{x:\sum_j x_j=0\}$ let $G$ be the Gaussian with covariance $P/\beta$, $P=I-\mathbf1\mathbf1^T/V$. Write $D_0=H\cap(-\pi,\pi)^V$. Relative to $G$ the Wilson law on $D_0$ has density $L/\mathbb E_G L$ where

$$
 L=\mathbf1_{D_0}\exp\left(\beta\sum_j h(x_j)\right),\qquad
 h(t)=t^2/2-(1-\cos t).
$$

On the interval, $0\le h(t)\le t^4/24$ and $h(t)\le(1/2-2/\pi^2)t^2$ by the sine chord bound. We show $L$ is uniformly bounded in some $L^p(G)$ with $p>1$. This does **not** require a square-integrable likelihood ratio uniformly in volume.

Choose any $p>1$ and $0<\eta<1$ satisfying $p(1-4/\pi^2)<\eta$, possible since $1-4/\pi^2<1$. Put $m=\lfloor\eta V\rfloor$. Average over all subsets $I$ of size $m$. The exponential of the average log product is bounded by the average product, so
$$
 L^p\le \mathbb E_I\prod_{i\in I}\left[
 \mathbf1_{|x_i|<\pi}\exp\{(pV/m)\beta h(x_i)\}\right].
$$
Inside the cube each coordinate occurs a fraction $m/V$ of the time. Outside it the left side is zero. The Gaussian marginal on $I$ has covariance $\beta^{-1}(I_m-\mathbf1\mathbf1^T/V)$, hence its density relative to independent $N(0,1/\beta)$ entries is bounded by $(1-m/V)^{-1/2}$. This follows from the determinant and the positive semidefinite increase in precision.

For one such independent entry, the expected bracket is at most $1+O(1/\beta)$. Indeed use $e^z-1\le z e^z$ for $z\ge0$, the quartic bound in front and the quadratic bound in the exponent. On rescaling by $\sqrt\beta$ the remaining Gaussian has a strictly positive decay rate by the choice of $\eta$. Raising to $m$ and using $V/\beta=O(1)$ proves the claim.

Under $G$, write $x_j=(z_j-\bar z)/\sqrt\beta$ for iid standard normals $z_j$. The cube has probability tending to one and Taylor expansion gives
$$
 \beta\sum_j h(x_j)=\frac{1}{24\beta}\sum_j(z_j-\bar z)^4+o_P(1)
 \longrightarrow 1/(8\kappa)
$$
since the sixth-order remainder has expectation $O(V/\beta^2)$. Thus $L/\mathbb E_G L\to1$ in $L^s(G)$ for $1<s<p$ by uniform integrability. Hölder now transfers the limiting moments of variables bounded in all fixed Gaussian moments to the Wilson law. No Gaussian approximation of rare weights has been assumed.

## 2. The exterior cannot dominate any fixed moment

Let $c=2\pi q/V$, $a=|c|/\pi$, $S_2=\sum x_j^2$. The map uses a plain shift unless $p_0+h_q>1$, where $p_0=\max|x_j|/\pi$ and $h_q\le p_0/(1-a)$ are the two gauges. Thus the exterior implies $\max |x_j|>\pi(1-a)/(2-a)$. A Gaussian tail bound, a union over components and the preceding Hölder comparison give probability exponentially small in $V$ under the true law, for either sign.

Everywhere the applied field change is $\delta=c\mathbf1+u x$ with $|u|\le a$, and $|\log J_q|$ is bounded for fixed $q$ at large $V$. By Taylor's theorem with second derivative bounded by one for $1-\cos x$,
$$
 |S(x+\delta)-S(x)|\le
 \beta\left[
 |c|\,\left|\sum\sin x_j\right| + aS_2+
 \tfrac12(Vc^2+a^2 S_2)
 \right].
$$
Since $\sum x_j=0$, $|\sum\sin x_j|\le\sum |x_j|^3/6\le\pi S_2/6$. Hence $|\log W_{\pm q}|\le C_q(1+S_2)$ uniformly along this sequence. The same bound holds for the formal uncorrected shift weight evaluated everywhere. Under $G$, $\beta S_2$ is chi-squared with $d=V-1$ degrees of freedom. All fixed exponential moments of $S_2$ are uniformly bounded for sufficiently large $V$, also under the conditional Wilson law by Step 1.

Applying Hölder once more, the difference between the exact weight and the formal shift expression is exponentially small in every fixed finite $L^r$ norm. This replacement is for the asymptotic proof only. The exact finite-volume weight always uses its prescribed branch.

## 3. The even and odd fluctuations

Write $C=\sum\cos x_j$, $T=\sum\sin x_j$ and $U=V-C-d/(2\beta)$. The following moment estimates under the conditional Wilson law hold for every fixed finite $r\ge1$:
$$
 \|U\|_r=O(V^{-1/2}),\qquad
 \|T\|_r=O(V^{-1}),\qquad
 \operatorname{Var}_0 U\sim\frac{V}{2\beta^2},\qquad
 \operatorname{Var}_0 T\sim\frac{V}{6\beta^3}.
$$

To see this, under $G$ the leading terms are $(S_2-d/\beta)/2$ and $-\sum x_j^3/6$. Their remainders have norms at most $O(V/\beta^2)$ and $O(V/\beta^{5/2})$ by the fourth- and fifth-power Taylor bounds, respectively. The first variance follows from the chi-squared law. For the second, Wick contraction gives
$$
 \mathbb E_G(\sum x_j^3)^2
 =\beta^{-3}\sum_{ij}(9P_{ii}P_{jj}P_{ij}+6P_{ij}^3)
 =6\beta^{-3}(V-3+2/V).
$$
The first sum vanishes since $P$ has constant diagonal and zero row sums. All fixed moments of the scaled leading terms are bounded. For the cubic this also follows by expanding $\sum(z_j-\bar z)^3=\sum z_j^3-3\bar z\sum z_j^2+2V\bar z^3$, whose fixed norms are $O(\sqrt V)$. Applying Step 1 to the rescaled terms and their squares gives the displayed Wilson variances, including centering.

## 4. Cancellation on a common draw

Set $\alpha=\beta(1-\cos c)$, $b=\beta\sin c$, $K=\exp[-\alpha(V-d/(2\beta))]$. Here $\alpha=O(V^{-1})$, $b=O(1)$ and $K\to\exp(-2\pi^2\kappa q^2)$. Up to the exponentially small terms of Step 2,
$$
 W_{\pm q}/K=e^{\alpha U\mp bT},\qquad \bar W/K=e^{\alpha U}\cosh(bT).
$$

The linear expansion of either signed exponential has a remainder of $L^2$ norm $O(V^{-2})$, by $|e^z-1-z|\le z^2 e^{|z|}/2$, the moment bounds of Step 3 and exponential control from Step 2. Thus
$$
 W_q/K=1-bT+O_{L^2}(V^{-3/2}),\qquad
 \bar W/K=1+\alpha U+O_{L^2}(V^{-2}).
$$
Both means divided by $K$ tend to one. The leading relative variances are $b^2 V/(6\beta^3)$ and $\alpha^2 V/(2\beta^2)$, respectively. Substitution gives the constants above. Independent fields for the two signs would lose the cancellation of the odd term.

## Scope and comparison

The constant-flux exponent is consistent with [the sector construction, Eq. (3)](https://arxiv.org/pdf/2609.07781#page=2). Finite-volume observables can be compared against [the character-expansion formulas used in the winding study](https://arxiv.org/pdf/2106.14234#page=2). The result here concerns the second moments of **specific corrected estimators** on that sequence. It does not use a finite-volume Gaussian ansatz for the charge probabilities.

The proof does not justify dropping the outer correction, omitting a tail of sectors at a requested tolerance, extrapolating to $q$ growing with $V$, or claiming these coefficients for a learned reference with uncontrolled likelihood ratios. In particular, using the comparison Gaussian itself as an importance proposal would need a different second-moment analysis. At large $V$ the relevant fluctuation may be smaller than numerical errors of naive action subtraction. The stable scalar formulas and the joint covariance of the two signs matter before comparing device costs.
