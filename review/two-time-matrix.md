# How many operator directions retain a sharp two-time spectral bound?

[Review](README.md) · [Time-weight proof](hvp-kernel.md) · [HVP comparisons](hvp-tail-record.md) · [Spectroscopy](spectroscopy.md) · [Distillation code](distillation-code.md)

**For one specified forward time sum, the strongest lower bound from two complete correlation matrices can be retained with the target operator and at most one more linear combination.** The second direction depends on both matrices, the target and its weights. There is an explicit construction of a compatible spectrum attaining the bound. A scalar lower bound can be strictly weaker, and simply propagating the compressed matrix can give a false lower bound.

This is a derivation for a restricted information set. For context, [Abbott, Jay and Oare](https://arxiv.org/pdf/2508.01377) study the matrix Hamburger problem and bounds on a smeared spectral function via the Stieltjes transform. [Abbott et al., §VI D](https://arxiv.org/pdf/2605.20509#page=13) compare one and two operators for a toy HVP target, with 20 time slices. [Hackett and Wagman](https://arxiv.org/pdf/2412.04444) develop block Lanczos for energies and matrix elements. The question here fixes just **two** matrix moments, a compact positive transfer spectrum and one scalar time sum. No spectral resolution or general priority claim follows.

## Data and allowed spectra

Suppose a correlator has a positive matrix-valued forward representation $C(t)=\int e^{-Et}\,dS(E)$, $E\ge E_*$. Take $M_k=e^{k a E_*}C(t_0+ka)$, where $a>0$ is a sampling interval. Remove exact null directions of $M_0$, and set
$$
A=M_0^{-1/2}M_1 M_0^{-1/2},\qquad
v=M_0^{1/2}q/\sqrt{q^\dagger M_0 q}.
$$
Here $q$ selects the physical operator. Then $0\preceq A\preceq I$. With $x=e^{-a(E-E_*)}$ the whitened moments are compressions $V^\dagger X^k V$, $V^\dagger V=I$, $0\preceq X\preceq I$, $V^\dagger X V=A$. For example, embed a constant vector in the inner-product space of the normalized matrix measure and let $X$ multiply by $x$. Conversely the spectral projections of any such $X$ supply an allowed matrix measure.

For a finite weighted sum of $q^\dagger C(t_0+ka)q$ divide out $q^\dagger M_0 q$ and put the factor $e^{-kaE_*}$ into its weights $w_k$. We seek the extreme values of
$$
(Vv)^\dagger g(X)(Vv),\qquad g(x)=\sum_{k=0}^{K}w_kx^k
$$
over all compatible spectra. Assume the weights at $k\ge2$ are nonnegative, log-concave with contiguous support, including at least one positive weight at $k\ge3$. A single future time qualifies. So do the forward full and standard windowed leading-order muon weights under the conditions in the [kernel note](hvp-kernel.md). The affine part is already known.

This assumes exact means at two times for a common positive spectrum. Neither unrestricted backward propagation, signed staggered sectors, a finite-temperature subtraction, nor arbitrary rectangular source/sink matrices are covered.

## The bound

Write $\ell(x)=g(0)(1-x)+g(1)x$, $G(x)=x(1-x)$ and
$$
H(x)=\frac{\ell(x)-g(x)}{G(x)}
=\sum_{k\ge2} w_k(1+x+\cdots+x^{k-2}),\qquad B(x)=1/H(x).
$$
Use polynomial continuation at the endpoints. The [tail argument](hvp-kernel.md) gives $B''(s)>0$ for $0<s<1$. The proof below works more generally whenever $H$ is positive, $H'>0$, $B''>0$ in the interior and the tangent to $B$ stays positive through 1.

For $0<s<1$ let
$$
p_s=s+\frac{H(s)}{H'(s)},\qquad
T_s(x)=B(s)+B'(s)(x-s)=(-B'(s))(p_s-x),\qquad
f_s(x)=\ell(x)-\frac{G(x)}{T_s(x)} .
$$
Here $p_s>1$ since $H(s)-(1-s)H'(s)=\sum_{k\ge2}(k-1)w_k s^{k-2}>0$. The exact interval is
$$
\boxed{\displaystyle
\max_{0<s<1} v^\dagger f_s(A)v
\ \le\ (Vv)^\dagger g(X)(Vv)\ \le\
v^\dagger\ell(A)v .}
$$
If $v$ has no spectral weight in the interior of $A$, both sides equal the chord. If $v$ has interior weight, take the unique root
$$
v^\dagger G(A)(A-sI)(p_s I-A)^{-2}v=0.
$$
This is a scalar equation on the interval spanned by the contributing interior eigenvalues. No upper cutoff on $E$ or discretization of possible unseen levels is required.

**Why a root exists and gives the maximum.** Differentiate $f_s(x)$ to obtain $G(x)B''(s)(x-s)/T_s(x)^2$. The root equation equates $s$ to a weighted mean of eigenvalues with weights proportional to their squared overlaps times $G(x)/(p_s-x)^2$. Since $p_s'=2-HH''/(H')^2>0$, the relative weights of larger eigenvalues decrease with $s$. The mean is nonincreasing. It crosses the identity once, including the case of one distinct interior eigenvalue.

## Proof and extremizers

1. **Upper.** $g\le\ell$ on $[0,1]$. The matrix measure with masses $I-A$ at zero and $A$ at one gives equality. This upper result uses only the scalar first moment in direction $v$.

2. **Lower.** Convexity gives $0<T_s\le B$, so $f_s\le g$ with equality at $0,s,1$. Moreover
   $$
   \frac{-G(x)}{p-x}=\frac{p(p-1)}{p-x}+1-p-x.
   $$
   Thus $f_s$ is affine plus a positive multiple of a resolvent. By the Schur complement, $V^\dagger(pI-X)^{-1}V\succeq(pI-A)^{-1}$ for $p>1$. These two inequalities give the lower bound for every $s$.

3. **Sharpness.** Fix the root $s$, put $p=p_s$, $r=(pI-A)^{-1}v$, $h=(A-sI)r$, and abbreviate $G=G(A)$. If $h^\dagger G h=0$, $v$ already has support on $0,s,1$ in $A$, so choose $X=A$. Otherwise let
   $$
   b=G h/\sqrt{h^\dagger G h},\quad
   d=b^\dagger A^+ b,\quad
   X=\begin{pmatrix}A&b\\ b^\dagger&d\end{pmatrix},\quad Vu=(u,0).
   $$
   The plus superscript is the Moore–Penrose inverse. On the interior spectral subspace $A^{-1}+(I-A)^{-1}=G^{-1}$. Hence $b^\dagger G^+ b=1$, $1-d=b^\dagger(I-A)^+ b$, and the Schur complements prove $0\preceq X\preceq I$. The root gives $b^\dagger r=0$. Therefore $(pI-X)^{-1}Vv=Vr$, attaining the resolvent inequality in direction $v$.

   Also $(X-sI)Vr=Vh$ and the top block of $X(I-X)$ is $G-bb^\dagger$, which annihilates $h$. Positivity gives $X(I-X)Vh=0$. Multiplying by $pI-X$ shows
   $$
   X(I-X)(X-sI)Vv=0 .
   $$
   Thus $Vv$ sees only $0,s,1$ and the pointwise inequality is also an equality. Other operator directions need not see only those levels.

The compact endpoint $x=0$ represents infinite energy. If finite energies are required and $A$ is positive definite, mix the extremizing operator by arbitrarily little with $A\oplus(1/2)$ on the same extension, preserving its compression. The operator then has a positive minimum eigenvalue. Use $A$ on the measured subspace and $I/2$ on any larger complement for other realizations. The displayed limits remain sharp as infimum and supremum. If a common finite maximum energy is imposed, rederive the interval for that support.

## A minimal operator subspace for this output

Retain $\operatorname{span}\{v,r\}$ in the whitened basis. The compressed system at $p_s$ still solves for the same $r$, so the value of the resolvent in direction $v$ is unchanged. The lower certificate at $s$ is retained. Discarding constraints cannot raise the best lower bound, and the full extremizer remains feasible after restriction. Hence this subspace retains **the entire interval**. In the original basis the two directions are
$$
q,\qquad (p_s M_0-M_1)^{-1} M_0 q .
$$
If $Av$ is not proportional to $v$, one direction alone loses information. The scalar minimum is $g(v^\dagger Av)$ by convexity. Equality for strictly convex $g$ would require $XVv=(v^\dagger Av)Vv$, implying $Av=(v^\dagger Av)v$. The full minimum is attained on the compact support, so the loss is strict. If $Av$ is proportional to $v$, the scalar result is already optimal. For a quadratic the same argument uses the subspace spanned by $v,Av$ and the elementary inequality $V^\dagger X^2V\succeq A^2$.

## Why matrix powers alone are unsafe

Take $g(x)=x^3$, so $H=1+x$, $p_s=1+2s$ and
$$
x^3-f_s(x)=\frac{x(1-x)(x-s)^2}{1+2s-x}.
$$
With $A=\mathrm{diag}(1/4,3/4)$, $v=(1,1)/\sqrt2$, $b=(2,-1)/(4\sqrt5)$, $d=67/240$, form the block matrix above. The Schur complements of $X$ and $I-X$ against the measured blocks are $1/16$ and $29/48$. All energies can therefore be finite and strictly above the threshold. Yet
$$
(Vv)^\dagger X^3(Vv)-v^\dagger A^3v
=2\mathrm{Re}[(v^\dagger A b)(b^\dagger v)]+d|b^\dagger v|^2
=-53/38400 .
$$
A matrix-power extrapolation can overestimate even the exact target. This does not contradict variational bounds on individual Ritz values.

## What work could actually disappear?

This is a sufficiency result **after** the two matrices are specified. Obtaining $r$ can require their full information, or queries that apply them to vectors. One cannot select the second combination from the scalar data alone. When an existing ensemble supplies a basis, the result can guide which linear combinations to store, contract repeatedly or move between ranks. It may also identify a missing cross-correlator. Different windows or parameters can change the second direction. An adaptive direction estimated on noisy data is itself random. Its benefit must survive uncertainty propagation, possible selection bias and the cost of forming the linear combinations. No reduction in gauge statistics, total GPU time or precision loss is established by this exact-data result.
