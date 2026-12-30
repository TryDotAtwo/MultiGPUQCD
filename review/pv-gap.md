# Which massive domain-wall operator can actually have a zero mode?

[Review](README.md) · [Domain-wall multigrid](hisq-domain-wall.md) · [Fifth dimension](fifth-dimension.md) · [Two-hop geometry](pv-phases.md)

**The full mixed product in Grid's positive-mass Möbius example has no exact null vector in exact arithmetic.** At the specified parameters its smallest singular value exceeds $1.5\times10^{-7}$ uniformly over unitary gauge fields. A projected operator can nevertheless have an exact null vector. Both statements below refer to the same five-dimensional normalization.

## Source of the question

The [parameter record](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L14-L16) and [developer notes on the two-level path](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/skills/multigrid-design-notes.md#L36-L50) describe exact zero modes and difficult coarse convergence. The relevant source uses [a default mass subject to override](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L38-L56), [the fifth extent and height](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L510-L531), [two Möbius operators with masses $m$ and 1](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L612-L616) and [the product $D_1^\dagger D_m$](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L129-L141). The [coarse shift](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_pvdagm.cc#L392-L398) can further change the question. A near-zero singular value, a small Ritz value and an exact kernel are different diagnostics.

The algebra builds on [Brower, Neff and Orginos, Eqs. 2.18–2.22 and Appendix A](https://arxiv.org/pdf/1206.5214#page=10) and [Brower et al., Eq. 2.14 and Appendix B](https://arxiv.org/pdf/2004.07732#page=38). The quantitative five-dimensional bound and the projected example below are deductions for this review.

## Operator and assumptions

Let $D$ be the standard negative-mass Wilson operator with unitary shifts, height $M_5$, $\Gamma=\gamma_5$ and $D^\dagger=\Gamma D\Gamma$. Put

$$
A=I+bD,\quad B=I-cD,\quad F=A+B,\quad H=\Gamma(A-B)F^{-1}.
$$

Take constant real $b\ge c$, $f=2-(b-c)M_5>0$, even $L=L_s\ge2$, and $0<m\le1$. The Wilson term is positive semidefinite before the mass subtraction, so $\operatorname{Re}F\succeq fI$, $\sigma_{\min}(F)\ge f$, and $H$ is Hermitian. See Grid's [Wilson diagonal](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/WilsonFermion5DImplementation.h#L482-L487), [Möbius initialization](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/MobiusFermion.h#L50-L67), [polar coefficients](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L431-L436) and [$b_s,c_s$ convention](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L483-L495).

For $P_\pm=(I\pm\Gamma)/2$ write

$$
(D_m\psi)_s=A\psi_s-B(P_+\psi_{s-1}+P_-\psi_{s+1}),
\qquad \psi_{-1}=-m\psi_{L-1},\quad \psi_L=-m\psi_0.
$$

This is the [full operator](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L303-L340) with [the two boundary signs](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L157-L174), [projector ordering](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5Dcache.h#L71-L80) and no extra background coupling. Denote by $R^\dagger\psi=P_-\psi_0+P_+\psi_{L-1}$ the physical boundary coordinate. Let $Jv$ inject $P_+v$ at slice zero and $P_-v$ at slice $L-1$. Then

$$
D_m=D_1-(1-m)BJ R^\dagger.
$$

Here $B$ on the full space acts slice by slice.

## The regulator and the boundary row of its inverse

Use the unitary antiperiodic fifth Fourier transform with $\theta_j=(2j+1)\pi/L$ and $U_j=\exp(-i\Gamma\theta_j)$. A sign reversal in the transform only permutes modes. Then

$$
D_1(j)=A-BU_j
=F\Gamma[H+i\tan(\theta_j/2)](I+U_j)/2 .
$$

Since $H$ is Hermitian, $\sigma_{\min}(D_1(j))\ge f|\sin(\theta_j/2)|$. Put $\alpha=\pi/(2L)$. It follows that

$$
\|D_1^{-1}\|\le \csc(\alpha)/f,\qquad
\|R^\dagger D_1^{-1}\|\le\sqrt L/f.
$$

For the second bound each Fourier block of $R^\dagger$ is unitary times $1/\sqrt L$. Apply Cauchy–Schwarz and $\sum_{j=0}^{L-1}\csc^2(\alpha+j\pi/L)=L^2$, from logarithmic differentiation of the sine product.

## Wall response without an inverse transfer matrix

Set $Q=D_1^{-1}BJ$. For $\psi=Qv$ use ghost values $\psi_{-1}=v-\psi_{L-1}$ and $\psi_L=v-\psi_0$ so that the recurrence is homogeneous. Write $q_s=P_-\psi_s+P_+\psi_{s-1}$ for $0\le s\le L$. Multiplication of each equation by $2\Gamma F^{-1}$ gives

$$
(I+H)q_{s+1}=(I-H)q_s,\qquad q_0+q_L=v.
$$

In the spectral basis of $H$ this has the unique solution

$$
q_s=W_s v,\qquad W_s=\frac{(I-H)^s(I+H)^{L-s}}{(I+H)^L+(I-H)^L}.
$$

The formula includes $h=\pm1$ by polynomial evaluation. The denominator never vanishes for real $h$ and even $L$. Thus

$$
R^\dagger Q=P_-W_0+P_+W_L=(I-\Gamma\epsilon_L)/2,\qquad
\epsilon_L=W_0-W_L,\quad \|\epsilon_L\|\le1.
$$

The remaining coordinates $q_1,\ldots,q_{L-1}$ together with $R^\dagger\psi$ are a unitary rearrangement of $\psi$. For an eigenvalue $h$, let $e^{-x}$ be the smaller of $|(1-h)/(1+h)|$ and its reciprocal. Reversing the order of $s$ when needed,

$$
\sum_{s=1}^{L-1}|W_s(h)|^2=
\frac{\sum_{s=1}^{L-1}\cosh((L-2s)x)}{4\cosh^2(Lx/2)}
\le \frac{L-1}{4}.
$$

Indeed the mean of the convex even function $\cosh$ over these interior points is at most its uniform integral mean on $[-Lx,Lx]$. Integrate over equal centered cells of width $2x$ and then enlarge the interval symmetrically. The ratio of that mean to $\cosh^2(Lx/2)$ is $2\tanh(Lx/2)/(Lx)\le1$. Limits cover zero and infinity. Hence $\|Q\|\le\sqrt{L+3}/2$.

## Quantitative conclusion

The small boundary operator $E=I-(1-m)R^\dagger Q$ is a perturbation of $(1+m)I/2$ of norm at most $(1-m)/2$, so $\sigma_{\min}(E)\ge m$. The rank update gives

$$
D_m^{-1}=D_1^{-1}+(1-m)Q E^{-1}R^\dagger D_1^{-1}.
$$

In particular

$$
\boxed{\displaystyle
\sigma_{\min}(D_1^\dagger D_m)\ \ge\
\frac{f^2\sin\alpha}{\csc\alpha+(1-m)\sqrt{L(L+3)}/(2m)}.}
$$

For $b=1.5,c=0.5,M_5=1.8,L=24,m=0.00078$, use $f=0.2$, $\sin\alpha>0.065$ and $\sqrt{648}<26$ to get the stated conservative bound. It is a lower bound, not an estimate of the gap on a particular ensemble. It asserts neither Hermiticity nor a useful Krylov iteration count.

## A zero created by Galerkin projection

Use the same parameters, periodic four-dimensional unit links, zero momentum and a single positive chirality spin-color component. On real fifth profiles $u$, $a=1-bM_5=-1.7$ and $d=-1-cM_5=-1.9$ give

$$
u^T D_1^\dagger D_m u
=\sum_{s=1}^{L-1}(a u_s+d u_{s-1})^2+
(a u_0-d u_{L-1})(a u_0-m d u_{L-1}).
$$

Fix $u_{L-1}=1$ and $u_0=d(1+m)/(2a)$. With $r=-a/d$ the smallest possible sum of squares in the bulk is

$$
d^2 (u_0-r^{L-1})^2\Big/\sum_{k=0}^{L-2}r^{2k}.
$$

This follows by telescoping the residuals $u_{s-1}-r u_s$ and taking them proportional to $r^{s-1}$. Here $u_0<0.56$, $|r|^{23}<0.08$ and $1+r^2>1.8$. The minimum divided by $d^2$ is below $0.64^2/1.8$, while the boundary term divided by $d^2$ is $-(1-m)^2/4<-0.249$. The quadratic form is negative. It is positive on a vector supported strictly in the interior. Interpolating gives a nonzero profile with quadratic form zero.

Use that normalized profile, constant in four dimensions within each aggregate, as one basis function per block. The constant coarse source promotes to the zero momentum field. The output has zero projection in **every** block. More basis vectors can be added locally orthogonal to both the profile and its image, including 59 extra vectors at the stated block volumes. This constructs a singular unshifted coarse matrix of the required basis count. It says nothing about which subspace a particular inverse iteration selected.

Changing $m$ to zero, using a different rational sign, adding variable coefficients, changing the preconditioner, or altering precision calls for its own analysis. An observed stall at a coarse tolerance cannot identify the mechanism by itself.
