# A boundary resolvent for the Pauli–Villars half-plane problem

[Review](README.md) · [The numerical-range issue](pv-form.md) · [Wall response](pv-gap.md) · [Gauge-field gap bounds](wilson-gap.md)

**Two results survive without the disputed numerical-range step.** For the Shamir action on any unitary gauge field the mixed product has no eigenvalues on the nonpositive real axis. For a normal Wilson kernel its spectrum lies in the open right half-plane, also for constant Möbius coefficients in the stated class. The first assertion leaves complex eigenvalues with nonpositive real part undecided. These are deductions for the spectral question in [Brower et al., Eqs. 28–29 and Appendix B](https://doi.org/10.1103/PhysRevD.102.094517).

## Replace a five-dimensional eigenvalue claim by a boundary condition

Start with Shamir $A=I+D$, $B=I$ in the [wall notation](pv-gap.md), even fifth length $L$ and $0<m\le1$. More generally $A^\dagger=\Gamma A\Gamma$ suffices with $\Gamma$ a Hermitian involution. The antiperiodic fifth shift $U$ is $P_+$ times the backward shift plus $P_-$ times the forward shift. Set

$$
X=A-U,\qquad N=X^\dagger X,\qquad
T(z)=R^\dagger(N+zI)^{-1}X^\dagger J .
$$

Here $R^\dagger\psi=P_-\psi_0+P_+\psi_{L-1}$, $Jv$ puts $P_+v$ at zero and $P_-v$ at $L-1$. In a fifth Fourier mode $\theta_j=(2j+1)\pi/L$, $\Gamma X=\Gamma(A-\cos\theta_j)+i\sin\theta_j$. The real part is Hermitian and $\sin\theta_j\ne0$. Thus $X$ is invertible even if $A+I$ is singular.

For $\operatorname{Re} z\ge0$, the determinant identity for a rank update gives

$$
-z\in\sigma(D_1^\dagger D_m)\quad\Longleftrightarrow\quad
I-(1-m)T(z)\ \text{is singular}.
$$

This test retains the dependence on the trial eigenvalue. Checking only $T(0)$ would address only exact zero.

## Why the negative real axis is excluded

Double the four-dimensional space. For real $r$ choose

$$
\widehat\Gamma=\begin{pmatrix}\Gamma&0\\0&-\Gamma\end{pmatrix},
\qquad
\widehat A=\begin{pmatrix}A&r\Gamma\\-r\Gamma&A\end{pmatrix}.
$$

The doubled matrix satisfies the same adjoint relation with $\widehat\Gamma$. Its fifth shift is $\operatorname{diag}(U,U^\dagger)$. Because $X^\dagger\Gamma=\Gamma(A-U^\dagger)$, the off-diagonal blocks of $\widehat X^\dagger\widehat X$ vanish and its first diagonal block is $N+r^2 I$. Hence the first diagonal block of $\widehat R^\dagger\widehat X^{-1}\widehat J$ is $T(r^2)$.

For every such kernel with $A+I$ invertible the [wall argument](pv-gap.md) gives

$$
I-2T(0)=\Gamma\epsilon_L\big(\Gamma(A-I)(A+I)^{-1}\big),
\qquad \|I-2T(0)\|\le1 .
$$

This uses only Hermiticity of the inner argument and even $L$. Continuity in a real scalar shift of $A$ covers a singular $A+I$ because $X$ stays invertible. Apply the statement to the doubled kernel and compress to the first component. It follows that $\|I-2T(z)\|\le1$ for all **real** $z\ge0$. The test matrix therefore has smallest singular value at least $m$. Complex $r$ would break the adjoint identity, so analytic continuation of this norm inequality would be unjustified.

## An exact formula that does continue

Set

$$
G(z)=\frac1L\sum_{j=0}^{L-1}
[I+A^\dagger A-(A+A^\dagger)\cos\theta_j+zI]^{-1}.
$$

Then

$$
I-2T(z)=(A-I)G(z)(A^\dagger+I)+z\Gamma G(z)\Gamma .
$$

One derivation starts from the polar rational function

$$
\epsilon_L(x)=\frac1L\sum_j
\frac{x}{x^2\cos^2(\theta_j/2)+\sin^2(\theta_j/2)} .
$$

This follows by factoring $(1+x)^L+(1-x)^L$ over the antiperiodic roots, or by summing the finite geometric progression for the wall response. Insert $H=\Gamma(A-I)(A+I)^{-1}$ at zero shift. Clearing $A+I$ in each denominator gives $(A-I)G(0)(A^\dagger+I)$. Now apply the zero-shift formula to the real doubled construction. The two diagonal blocks in the sum for $\widehat G(0)$ are $G(r^2)$ and the off-diagonal blocks vanish. Compressing yields the displayed identity on the real half-line. Equality of these rational matrices extends it away from poles.

## Right half-plane for a normal kernel

If $A$ is normal, $\Gamma$ maps its $\zeta$ eigenspace to that of $\bar\zeta$ and the average $G(z)$ is a common scalar on the two. Put

$$
d_j=1+|\zeta|^2-2\operatorname{Re}(\zeta)\cos\theta_j>0,\qquad
g(z)=\frac1L\sum_j(d_j+z)^{-1},\qquad Z(z)=1/g(z).
$$

For $\operatorname{Re}z\ge0$, $g$ has strictly positive real part and

$$
\operatorname{Re} Z(z)=
\frac{\operatorname{Re}g(z)}{|g(z)|^2}\ge Z(0).
$$

Indeed, weighted Cauchy–Schwarz bounds $|g(z)|^2$ by the product of the mean of $1/d_j$ and the mean of $d_j/|d_j+z|^2$. The latter is at most $\operatorname{Re}g(z)$.

For $m<1$ singularity would require

$$
\frac{1+m}{1-m}Z(z)+(\zeta-1)(\bar\zeta+1)+z=0 .
$$

At zero shift the contraction above gives $Z(0)\ge|(\zeta-1)(\bar\zeta+1)|$. Thus the real part of the left side is strictly positive throughout the closed right half-plane. For $m=1$ the original matrix is $N$. This proves the asserted result without assuming accretivity of $D_1^{-1}D_m$.

For a normal Wilson $D$, both $A=I+bD$ and $B=I-cD$ are functions of it. On each conjugate pair $B^\dagger B$ is scalar. If nonzero, factor out $B$ on the left of both five-dimensional operators. The mixed product on that invariant space becomes a positive multiple of the Shamir-form product with kernel $B^{-1}A$. If $B=0$ on the pair, only $A^\dagger A$ remains, positive under [the stated assumptions](pv-gap.md). This includes the free-field counterexample to the stronger quadratic-form claim in [the preceding note](pv-form.md).

## What is still at stake for an interacting field?

The scalar proof uses joint reduction of $A$, $G(z)$ and its chiral conjugate. For a nonnormal Wilson matrix the last term $z\Gamma G(z)\Gamma$ need not equal $zG(z)$. The real-axis doubling argument for Shamir still applies. For complex $z$, the exact rational test isolates the additional question. Even a strict spectral half-plane bound would leave conditioning of the eigenvectors, convergence of a restarted method, coarse compression, mixed precision and full solve cost to be assessed separately.
