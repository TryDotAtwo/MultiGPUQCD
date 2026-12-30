# A spectrum is not a numerical range in the Pauli–Villars argument

[Review](README.md) · [Wall response and a full gap](pv-gap.md) · [Comparison of solvers](hisq-domain-wall.md)

**There is a gap in a right-half-plane proof for the mixed domain-wall product.** It occurs even for the original Shamir kernel. Here is a free SU(3) example and a sharp criterion for the stronger property that would suffice for that proof. Failing this criterion does not exhibit a left-half-plane eigenvalue of the mixed product.

## The step that matters

[Brower et al., Phys. Rev. D 102, 094517, Eqs. 28–29 and Appendix B](https://doi.org/10.1103/PhysRevD.102.094517) discuss $D_1^\dagger D_m$. See the [journal text, B1–B5](https://scoap3-prod-backend.s3.cern.ch/media/files/58344/10.1103/PhysRevD.102.094517.pdf) and [preprint, Appendix B](https://arxiv.org/pdf/2004.07732#page=38). [Boyle and Yamaguchi, §II.A.1 on Pauli–Villars preconditioning](https://arxiv.org/pdf/2103.05034#page=4) also use the half-plane property. The distinction affects what can be certified when replacing the exact inverse by an adjoint.

Put $N=D_1^\dagger D_1$ and $K=D_1^{-1}D_m$. The spectral disk for the effective overlap operator gives the spectrum of $K$ together with extra ones. In B2 the first equality for arbitrary unit vectors should be a Cauchy–Schwarz inequality. That edit preserves the disk bound. The more consequential step is B5. If $NKv=\lambda v$ then

$$
v^\dagger K v = \lambda\, v^\dagger N^{-1} v .
$$

The denominator is strictly positive. The numerator is a Rayleigh quotient of $K$ up to normalization, on an eigenvector of **another matrix**. Bounds on the eigenvalues of $K$ alone give no sign for this quantity.

## Exact test for an individual kernel

Use the assumptions and notation of [the wall calculation](pv-gap.md). In the source convention of [Eq. 2.3](https://arxiv.org/pdf/2004.07732#page=5) positive fifth hops become negative by the common unitary change $\psi_s\mapsto(-1)^s\psi_s$ at even $L$. The Wilson mass in that notation is $-M_5$. In the rearranged coordinates $(R^\dagger\psi,q_1,\ldots,q_{L-1})$ write $W=(W_1,\ldots,W_{L-1})^T$ as a block column, $s=1-m$, $\epsilon=\epsilon_L(H)$. Then

$$
K=\begin{pmatrix}E&0\\-s W&I\end{pmatrix},
\qquad E=(1+m)I/2+s\Gamma\epsilon/2 .
$$

The lower left block can be large. Completing the square in the bulk coordinate $y$, for a boundary vector $u$,

$$
\operatorname{Re}(u,y)^\dagger K(u,y)
=\|y-sWu/2\|^2+u^\dagger
\left[\frac{1+m}{2}I+\frac{s}{4}\{\Gamma,\epsilon\}
-\frac{s^2}{4}W^\dagger W\right]u .
$$

Strict accretivity is equivalent to positive definiteness of the bracket. A positive overlap gap by itself omits the last term.

For a concrete violation take periodic free links, zero four-momentum, positive chirality, Shamir $b=1,c=0$, $M_5=3/2$, $L=4$ and $m=1/100$. The scalar transfer ratio in the decaying direction is $-1/2$. On that unit vector,

$$
E=(1+16m)/17,\qquad \|Wu\|^2=(64+16+4)/289.
$$

Thus $y=sWu/2$ gives $(17(1+16m)-21(1-m)^2)/289<0$. All eigenvalues of $K$ still have positive real part. This is an actual Wilson field and fifth-direction matrix. The chosen vector need not be an eigenvector of $NK$.

## Sharp universal test, allowing all heights in the class

For fixed even $L$ and $0<m\le1$ define, by continuous limits at 0 and 1,

$$
g(t)=\frac{\sqrt t}{2}\coth\!\left(\frac{2}{L}\operatorname{atanh}\sqrt t\right)
-\frac{1+t}{4},\qquad 0\le t\le1 .
$$

The infimum of the bracket's smallest eigenvalue over the class in [the wall calculation](pv-gap.md), **including variation of the Wilson height**, equals

$$
\min_{0\le e\le1}
\left[\frac{1+m}{2}-\frac{s e}{2}-\frac{s^2}{4}g(e^2)\right].
$$

To see this, reverse the fifth coordinate if needed and set the smaller absolute transfer ratio to $e^{-x}$. Then $|\epsilon(h)|=\tanh(Lx/2)$, and the geometric sum of the squared interior coefficients is $g(\epsilon(h)^2)$. Hence $W^\dagger W=g(\epsilon^2)$.

The key point in passing to a noncommuting $\Gamma$ is concavity of $g$. Set $\alpha=2/L$ and $k(t)=1-\alpha\sqrt t\coth(\alpha\operatorname{atanh}\sqrt t)$. It is analytic for $|t|<1$ by the even expansion in $\sqrt t$ and $0<\alpha\le1$. Its derivative satisfies

$$
2t(1-t)k'+k=k^2+(1-\alpha^2)t-tk.
$$

The Taylor coefficients obey $k_0=0$, $k_1=(1-\alpha^2)/3$ and for $n\ge2$,

$$
(2n+1)k_n=(2n-3)k_{n-1}+\sum_{j=1}^{n-1}k_jk_{n-j}.
$$

All are nonnegative. Consequently $g=(1-k)/(2\alpha)-(1+t)/4$ is decreasing and concave. For any unit $u$ put $e=\|\epsilon u\|$. The cross term is bounded below by $-se/2$ and the scalar spectral Jensen inequality gives $u^\dagger g(\epsilon^2)u\le g(e^2)$. These yield the displayed lower bound.

Both inequalities are equalities on the free positive-chirality zero-momentum mode with $M_5=1+r$, $0\le r<1$, for which $e=(1-r^L)/(1+r^L)$. This fills the required interval up to the limiting endpoint. More strongly, the infimum of the smallest eigenvalue of $\operatorname{Re}K$ itself is the minimum, over the same $e$, of the smaller eigenvalue of

$$
\begin{pmatrix}
(1+m-se)/2 & -s\sqrt{g(e^2)}/2\\
-s\sqrt{g(e^2)}/2 & 1
\end{pmatrix}.
$$

Apply Cauchy–Schwarz to the cross term at fixed boundary and bulk norms. The same fields attain equality by taking the bulk vector parallel to $Wu$ when it is nonzero.

## What the criterion buys

A positive minimum proves the B5 conclusion for every field in scope. A negative minimum rules out a proof by uniform accretivity. At zero one must distinguish an attained equality from an infimum at a missing endpoint. For $L=2$ the minimum is $m$, using $g(e^2)=(1-e^2)/4$. For fixed $L\ge4$ small enough positive masses fail the uniform test, since $g(e^2)$ vanishes more slowly than $1-e$ as $e$ approaches one.

The large-$L$ boundary can be read without fitting. With $s=1-m$, $g(0)=(L-1)/4$ gives the sufficient condition $m>s^2(L-1)/16$ and the necessary condition $(1+m)/2\ge s^2(L-1)/16$ for uniform nonnegativity. Thus the critical $s$ is asymptotic to $4/\sqrt L$. This statement allows all the heights above. Applying the resulting worst case as if it were a measured threshold at fixed field or fixed height would discard information.

A different argument about $NK$ is required outside this regime. In particular neither the negative Rayleigh quotient here nor the singular compression in [the earlier example](pv-gap.md) by itself contradicts the claimed full spectral location.
