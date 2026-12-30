# A shape constraint on the muon time kernel

[Review](README.md) · [Forward and folded tails](hvp-integral.md) · [HVP measurement choices](hvp-tail-record.md)

This note derives a property useful for deciding how many operator combinations are required for a **forward** spectral bound. The full leading-order muon time weight $g(t)$ is increasing and log-concave for positive time. More specifically,
$$
0\le g\,g''\le \tfrac{25}{32}(g')^2.
$$
The claim is about the weight multiplying $C(t)$, including any powers of $t$ placed outside a named kernel. It is independent of whether the measured lattice correlator is positive. The following is a sufficient inequality. There is no claim of an optimal constant.

## From photon momentum to uniform intervals

Up to positive normalizations, [Bernecker and Meyer, Eqs. 12–15 and 83–85](https://arxiv.org/pdf/1107.4388#page=8) give
$$
g(t)=\int_0^\infty\left(t^2-\frac{2(1-\cos Qt)}{Q^2}\right)dP(Q),
\quad dP(Q)\propto K_E(Q^2)\,dQ^2 .
$$
Normalize $P$ to one. Set $Q=m_\mu y/\sqrt{1-y}$, $0<y<1$. In [their Eq. 14](https://arxiv.org/pdf/1107.4388#page=3), $\hat s Z(\hat s)=y$, $\hat s=Q^2/m_\mu^2$, so that $K_E(Q^2)dQ^2=(1-y)dy$. Thus the density in $Q$ is proportional to
$$
\frac{2(1-y)^{5/2}}{m_\mu(2-y)}.
$$
It decreases with $Q$. A decreasing differentiable density $p(Q)$ of this form is a mixture of uniforms on $[0,b]$ with mixing weight $-b p'(b)\,db$. Integrate $1/b$ against this weight from $b=Q$ to infinity to recover $p(Q)$. The argument below therefore applies to a larger class of weights. Simply observing log-concavity for each frequency separately would not justify it for a mixture.

## A linear inequality before mixing

Write expectations over $Q$ as
$$
a=\mathbb E\frac{\sin Qt}{Qt},\qquad
b_0=\mathbb E\frac{2(1-\cos Qt)}{(Qt)^2},\qquad
c_0=\mathbb E\cos Qt .
$$
Then $g=t^2(1-b_0)$, $g'=2t(1-a)$ and $g''=2(1-c_0)$. All three are nonnegative. The integrands and derivatives are bounded on every bounded time interval, uniformly in $Q$.

For a uniform interval with endpoint $b$, set $x=bt$. Direct integration gives $a=\mathrm{Si}(x)/x$, $c_0=\sin(x)/x$ and $b_0=2a-2(1-\cos x)/x^2$. We claim
$$
(1-c_0)+4(1-b_0)\le5(1-a).
$$
After clearing factors this is precisely
$$
F(x)=3x\,\mathrm{Si}(x)+x\sin x-8(1-\cos x)\ge0,\qquad
\mathrm{Si}(x)=\int_0^x\frac{\sin u}{u}\,du .
$$

* $F(0)=F'(0)=0$, $F'=3\mathrm{Si}(x)-4\sin x+x\cos x$ and $xF''=(3-x^2)\sin x-3x\cos x$. On $[0,\pi]$ the derivative of $xF''$ is $x(\sin x-x\cos x)\ge0$ by differentiating the parenthesis. From $\pi$ to $3\pi/2$ both terms of $xF''$ are nonnegative.
* Between $3\pi/2$ and $2\pi$, $F'$ is positive by the signs of sine and cosine and the positivity of $\mathrm{Si}$. For the latter, pair successive half periods with the decreasing factor $1/u$.
* For $x\ge2\pi$, integration by parts on the remaining sine integral gives $\mathrm{Si}(x)\ge\pi/2-2/x$. The infinite integral follows, for example, by damping with $e^{-hu}$, integrating to get $\arctan(1/h)$ and taking $h\downarrow0$. Thus $F(x)\ge(3\pi/2-1)x-22>0$ in this region.

The claimed inequality is linear in expectations and survives mixing. The arithmetic-geometric mean inequality now gives
$$
\frac{g\,g''}{(g')^2}
=\frac{(1-b_0)(1-c_0)}{2(1-a)^2}
\le\frac{25}{32}.
$$

## Consequences for the discrete observable

Sampling on any uniform positive time grid yields $w_k^2\ge w_{k-1}w_{k+1}$. Multiplication by a geometric decay, restriction to an interval and reduction of endpoint weights for a trapezoidal rule preserve this inequality and contiguous positive support. So does multiplication by a log-concave window.

In particular the [long-distance window in Bazavov et al., Eq. 3](https://arxiv.org/pdf/2412.18491#page=2) and its short-distance counterpart are logistic functions. Their logarithms are concave. A difference of two increasing steps with a common width and distinct centers is proportional to
$$
[\cosh((t-t_1)/\Delta)\cosh((t-t_2)/\Delta)]^{-1}
$$
and hence also log-concave. An intermediate window can therefore have this property even though its weights decrease in the far tail and the monotonicity test for the [finite-time upper bound](hvp-integral.md) need not apply.

There is a further useful transformation. For a finite nonnegative log-concave sequence $w$ with contiguous support define
$$
H(x)=\sum_{k\ge2}w_k(1+x+\cdots+x^{k-2})
=\sum_{j\ge0}h_jx^j,\qquad h_j=\sum_{k\ge j+2}w_k .
$$
If the sequence has a positive term at $k\ge2$, then $1/H$ is convex on $[0,1]$. To see this, tail sums of a nonnegative log-concave sequence with contiguous support are log-concave. Indeed the tail divided by its first positive weight is a sum of products of successive ratios. Each product decreases as the starting index advances. The reciprocal is a nondecreasing hazard, equivalent to decreasing tail ratios. Leading zeros give constant initial tails.

For $0<x\le1$ give $N=j$ probability $h_jx^j/H(x)$. Its masses and hence its survival probabilities $S_j=\Pr(N\ge j)$ are log-concave. Thus $S_{i+j}\le S_i S_j$ and
$$
\tfrac12\mathbb E[N(N-1)]=\sum_{i,j\ge1}S_{i+j}
\le\big(\sum_{i\ge1}S_i\big)^2=(\mathbb E N)^2 .
$$
This is $HH''\le 2(H')^2$. At zero use continuity. For nonconstant finite $H$ the inequality is strict at $x>0$ since the survival function eventually vanishes. This scalar property allows a matrix lower bound using one resolvent. It imposes no claim of reflection positivity on an action, or of log-concavity on a noisy integrand.
