# Which Wilson pairing channel contains the leading value?

[Review](README.md) · [Staggered problem](pairing-kernel.md) · [Transfer argument](pairing-periphery.md) · [Fourier action](pairing-wilson-fft.md)

[Yokota et al., §3.3 and Figs. 10–12](https://arxiv.org/pdf/2302.11273v2#page=17) compare Wilson and staggered discretizations. They report better agreement at small chemical potential on the larger box and additional Wilson peaks at larger chemical potential. At $8^3\times128$, $\kappa=0.12195$, they find a nearly spatially symmetric scalar contribution for multiple flavors and competing components in the one-flavor case. The distinction between a visible separation in a plot and an exact inequality matters for choosing an eigensolver.

**Derived result.** For the flavor-independent spin-momentum matrix of [A.25 and B.9–10](https://arxiv.org/pdf/2302.11273v2#page=25), the leading spectral radius is a simple positive eigenvalue, strictly dominant in modulus. Its spin-momentum pair is antisymmetric. Thus any two or more degenerate flavors admit the value, whereas the one-flavor restriction has **strictly smaller spectral radius**. Flavor multiplicities must be restored separately. This is an ordering of the finite-dimensional operators. It gives no estimate of the size of the difference in a plot and does not select a continuum phase.

## Boundary condition affects even existence

Take spatial periodic momenta, and a uniform periodic or antiperiodic temporal grid closed under reflection. Assume lengths at least two, common finite real $m,\mu$, real Wilson parameter $r\ne0$, finite free inverses and the stated gluon weight, strictly positive for $p\ne q$ with $G(0)=0$. Eq. A.26 as printed in the linked preprint has integer temporal frequencies for Wilson. The explicit antiperiodic condition in A.1 concerns staggered fields. [Lattice 2021, Fig. 4](https://pos.sissa.it/396/562/pdf#page=7) and the full Wilson figures do not give a frequency-resolved implementation.

There is a useful internal constraint. For $r=1$ put $c=1+m+\sum_{i=1}^3(1-\cos p_i)>0$ in the quoted regime. With $t=p_4-i\mu$, the free denominator reduces to

$$\sum_i\sin^2 p_i+\sin^2 t+(c-\cos t)^2
=2c(\cosh E(\mathbf p)-\cos t),$$

where the spatial sum is over $i=1,2,3$ and $E$ is exactly the dispersion in Eq. 3.23. A periodic grid contains $p_4=0$. At the exact $\mu=E(\mathbf p)$ of a sampled spatial mode its inverse is singular. Dropping only $G(0)$ leaves transfers to other momenta. In particular [the Fig. 12 caption](https://arxiv.org/pdf/2302.11273v2#page=18) specifies just such a shell. A half-frequency shift avoids this pole in that regime. A rounded or displaced chemical potential, another prescription, or a different implemented grid would also change the argument. The finite results therefore cannot all be read literally as unregularized exact-shell inversions on the printed periodic grid. The implemented resolution is unverified.

## Put the pair in positive-map form

Use Hermitian Euclidean Dirac matrices. One choice has spatial off-diagonal blocks $-i\sigma_j,i\sigma_j$ with Pauli matrices and temporal off-diagonal blocks $I,I$. Then $B=\gamma_1\gamma_3$ is real unitary, $B^T=-B$, and $B\overline{\gamma_\nu}B^\dagger=\gamma_\nu$ where the overline denotes entrywise conjugation. This follows because only directions 1 and 3 are imaginary in this basis.

For the free propagator $R$ in Fig. 15, $B\overline{R(-q)}B^\dagger=R(q)$. Set $\mu_\nu=\mu\delta_{\nu4}$ and write the first vertex as

$$V_\nu(p,q)=\Pi_\nu(p,-q)=\gamma_\nu\cos t_\nu-i r I\sin t_\nu,\qquad
t_\nu=-(p_\nu+q_\nu)/2-i\mu_\nu.$$

Reversing both momenta sends $t_\nu$ to $-\overline{t_\nu}$, hence sends $V$ to $B\overline V B^\dagger$. With $A_{p q,\nu}=V_\nu(p,q)R(-q)$, Eq. A.25 acts on the spin pair $X(q)$ by summing $A_{p q,\nu} X(q)(B\overline{A_{p q,\nu}}B^\dagger)^T$ with positive weights. Substitute $X=F B^T$ and cancel the right $B^T$. The result is

$$\mathcal W(F)(p)=\frac{N_c+1}{V}\sum_{q\ne p,\nu}G(q-p) A_{p q,\nu}F(q)A_{p q,\nu}^\dagger.$$

The spin exchange $X(p)\mapsto X(-p)^T$ corresponds to **minus** the positive involution $\mathcal C F(p)=B F(-p)^T B^\dagger$. This follows from $B^T=-B$. The involution commutes with the map. The [positive-cone existence proof](pairing-positive.md) and averaging with $\mathcal C$ therefore give a nonzero leading field with $\mathcal C F=F$. Its spin exchange sign is negative. The antisymmetric flavor tensor needed to make the combined exchange positive exists precisely for $N_f\ge2$.

## Strictness without assuming the answer from the plot

Write $K$ for $A$ times the positive square root of its weight. Every spatial $V_i$ is invertible for real nonzero $r$, since its eigenvalues are $\pm\cos t_i-i r\sin t_i$ at real $t_i$. Thus every pair $p\ne q$ is linked in both directions by invertible maps, and $\mathcal W\mathbf I$ is strictly positive.

For an invariant family of subspaces as in the [transfer proof](pairing-periphery.md), all dimensions are equal. At fixed $p$, the space is invariant under $K_{p q,i} K_{p q,j}^{-1}=V_i V_j^{-1}$ for $i,j$ spatial, $i\ne j$. The following choices are available on the assumed grids.

1. Fix $q_j=-p_j$ modulo $2\pi$, so $V_j=\pm\gamma_j$. Taking $q_i=-p_i$ then gives $\pm\gamma_i\gamma_j$. Another coordinate can always ensure $q\ne p$.
2. Vary $q_i$ by one momentum increment. The new ratio is a linear combination of $\gamma_i\gamma_j$ and $\gamma_j$ with nonzero second coefficient, since $r\ne0$ and $\sin(\pi/L_i)\ne0$. This gives invariance under every spatial $\gamma_j$.
3. Use $V_4 V_j^{-1}$ with $q_4=-p_4$ modulo $2\pi$. Its $\gamma_4\gamma_j$ coefficient is proportional to $\cosh\mu\ne0$. This gives $\gamma_4$ as well. The temporal transfer need not be inverted.

The four generators span the full matrix algebra through their products. The family is trivial. The range and orthogonal-complement arguments give strictly positive right and left fields. The unital rescaling and sum of squares in the [same proof](pairing-periphery.md) now imply $K_{p q,\nu} Z(q)=\omega Z(p)K_{p q,\nu}$ for any eigenvalue of modulus equal to the radius, with phase $\omega$. Hence each $Z(p)$ commutes with all the above ratios and is scalar. For every distinct pair its scalar coefficients obey $z(q)=\omega z(p)$. Two-step and three-step return paths force $\omega=1$, after which all scalars agree. Power boundedness after rescaling excludes Jordan blocks there.

The leading spin mode is consequently unique. Its allowed antisymmetric flavor space has dimension $N_f(N_f-1)/2$ before any extra physical restrictions. The one-flavor symmetric spin subspace contains no eigenvalue of that modulus. A positive power iteration in the full spin space would give the wrong answer for one flavor even if perfectly converged. The [Fourier product](pairing-wilson-fft.md) applies to both signs, provided the required spin exchange is retained.
