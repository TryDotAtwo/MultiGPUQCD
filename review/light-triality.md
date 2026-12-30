# Which fugacity coefficients can a center rotation eliminate?

[Review](README.md) · [Joint charge sectors](two-charge.md) · [Finite grids](replica-alias.md) · [Poles and mock data](density-poles.md)

**The threefold rule applies to total quark number.** With dynamical strangeness, projecting the number of *light* quarks onto multiples of three generally changes the partition function. It can change the limiting zeros even when the real pressure per unit volume has the same limit. This matters when using symmetry to reduce the cost and noise of a distributed polynomial calculation.

## Locate the assumption

[Giordano et al., v2, abstract and numerical setup after Fig. 4](https://arxiv.org/pdf/1911.00043v2#page=7) specify physical $2+1$ flavor 2stout ensembles with $\mu_u=\mu_d=\mu_B/3$ and **strange-quark** $\mu_s=0$. The numerical discussion invokes Roberge–Weiss symmetry to discard powers other than multiples of three. The distinction between $\mu_s$ and the **strangeness** potential $\mu_S$ is explicit in the abstract. [The version record](https://arxiv.org/abs/1911.00043) labels v2 as including the [2021 erratum](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.104.119901) and states that results are unchanged. Both statements about the path and the projection remain in v2. I have not found a separate implementation record resolving how these two statements were used.

[Bonati et al., Fig. 3 and discussion](https://arxiv.org/pdf/1410.5758#page=5) distinguish equal potentials from light-only twists, including a lattice comparison near 208 MeV. [The physical-point RW study](https://arxiv.org/pdf/1602.01426#page=3) states the common-twist argument. [The separate-flavor analysis](https://arxiv.org/pdf/1703.00189#page=2) distinguishes the symmetry argument in QCD from its subsequent PNJL modeling. These sources give a specific reason to question applying the threefold reduction on the stated path.

## Selection rule

Write $\theta_l,\theta_s$ for imaginary **quark** potentials divided by $T$, common to up and down in the light sector. When the discretization and determinant prescription implement the usual transformation, changing integration variables by an SU(3) center element gives

$$
Z(\theta_l,\theta_s)=Z(\theta_l+2\pi/3,\theta_s+2\pi/3).
$$

In a two-angle Fourier expansion, a coefficient of $e^{i(n_l\theta_l+n_s\theta_s)}$ can therefore be nonzero only if $n_l+n_s=0\bmod 3$. Along the diagonal only multiples of three occur. At $\theta_s=0$ the coefficient of light number $n_l$ is the **sum** over $n_s$ with the required compensating residue. A light quark and a strange antiquark already give $(1,-1)$, an allowed color singlet. CP pairing gives the opposite charges as well. Neither term has light number divisible by three.

Write $z=\mu_l/T$ now for the complex argument, $F(z)=Z(\mu_l/T=z,\mu_s/T=0)$ in chemical-potential coordinates. The projection is

$$
(\mathcal PF)(z)=\frac13\sum_{j=0}^2 F(z+2\pi i j/3).
$$

It imposes both $n_l=0\bmod 3$ and $n_s=0\bmod 3$ in the physical joint expansion. This neither sets $n_s=0$ exactly nor leaves all strange sectors unrestricted. The monomial prefactor in the matched Eq. (11) shifts the degree by $3N_s^3/2$ for spatial side $N_s$. On the cited even sides that shift is a multiple of three, so it cannot account for the discrepancy. A prescription that lacks the common transformation would need a separate proof even on the diagonal.

A simple exact check for a positive canonical expansion uses only $F(0)$ and $F(2\pi i/3)$. With charge conjugation the fraction of weight at zero potential removed by the projection is

$$
1-\frac{(\mathcal PF)(0)}{F(0)}
=\frac23\left(1-\frac{\operatorname{Re} F(2\pi i/3)}{F(0)}\right).
$$

As a linear identity it survives without positivity, but it then need not represent a probability. The test uses the **unprojected** function, before any renormalization. If all discarded coefficients are already gone one cannot use the identity to infer they were zero.

## A finite-system counterexample with a thermodynamic limit

Consider $M$ independent cells. Each has a neutral state and one pair of oppositely charged meson states $(1,-1),(-1,1)$ with weights $1,r,r$, $0<r<1/2$. The joint function obeys the common rotation exactly. At strange potential zero it reduces to

$$
F_M(z)=f(z)^M,\qquad f(z)=1+2r\cosh z.
$$

The bound on $r$ keeps the one-cell factor strictly positive on the imaginary axis. At any fixed real $x$, $|f(x\pm2\pi i/3)|<f(x)$ by the strict triangle inequality. Hence $(\mathcal PF_M)(x)/F_M(x)\to1/3$. The intensive real log partition functions agree in the limit, including after normalization at zero.

Nevertheless $F_M$ itself has no zero near $i\pi/3$. Its zeros have imaginary part $\pi$ modulo $2\pi$. Set $z=i\pi/3+u/M$ for real bounded $u$. The first and third rotated factors are conjugates with expansions $1+r\pm i\sqrt3\,r u/M+O(M^{-2})$. The other tends to $1-2r$. Therefore

$$
\frac{3(\mathcal PF_M)(i\pi/3+u/M)}{(1+r)^M}
\longrightarrow 2\cos\!\left(\frac{\sqrt3\,r}{1+r}u\right).
$$

Convergence is uniform on bounded $u$ intervals. The left side is real there. Bracketing the first positive sign change gives zeros of the projected polynomials approaching $i\pi/3$, with real displacement asymptotic to $\pi(1+r)/(2\sqrt3\,rM)$. Thus agreement of the real thermodynamic pressure can coexist with a new accumulation of complex zeros. The radius inferred by first locating finite-volume zeros and then taking the volume limit can differ from the radius of the analytic continuation of the limiting real branch.

This model isolates a mechanism. It does **not** predict the location, direction or size of the effect in a QCD calculation.

## What would resolve the numerical question?

First identify the actual polynomial passed to the root finder. The text alone cannot tell whether all residue classes were retained, projected, or restored from another object. Preserve the unprojected spectrum or coefficients, weight normalizations and the covariance in the gauge average. If available, evaluate the three shifted products directly from each already matched spectrum. The final factors are inexpensive compared with recomputing the dense eigenvalues.

On a simple closed contour where $F$ is holomorphic inside and on the boundary, a sufficient test for identical enclosed zero counts is

$$
|F(z+2\pi i/3)+F(z-2\pi i/3)|<|F(z)|
$$

everywhere on the boundary, assuming the shifted functions are holomorphic too. Apply Rouché's theorem to $F$ and $3\mathcal PF$. The criterion is sufficient, and need not hold near a crossing. A few mesh values without enclosure of interpolation, roundoff and sampling effects do not certify the inequality. A contour resolving each zero separately would bound a displacement. Matching a count on a broad contour does not locate the nearest zero.

For code generation, test the symmetry of the **whole** gauge integral on the chosen path before removing Fourier sectors. A local spectral pairing, a common center transformation of all flavors, and charge conjugation constrain different operations.
