# An exponential clover truncation test with periodic SU(3) links

[Review](README.md) · [Precision in solvers](precision-and-reductions.md) · [Stability at large volume](statistics-and-master-fields.md)

**Finding for Grid revision 15257005.** The radius passed to the Taylor order selector can be smaller than the norm of the exponent. There is a periodic background for which the double-precision degree gives a truncation error above the selector's $10^{-12}$ even in exact arithmetic. This is a statement about an internal approximation, with no inference about the size of a measured physics error.

## What is passed to the helper?

Use ordinary periodic SU(3) links and the four-dimensional Euclidean operator. Write $s,t$ for the stored spatial and temporal clover coefficients and $M$ for the diagonal mass. For isotropic input $c_{\rm sw}$ the [constructor](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/WilsonCloverFermionImplementation.h#L57-L73) sets $s=t=c_{\rm sw}/2$, $M=4+m_0$. [Gauge import](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/WilsonCloverFermionImplementation.h#L114-L136) forms a sum $C$ of three spatial and three temporal terms with those weights. The [generic exponential helper](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/CloverHelpers.h#L131-L181) uses $A=C/M$ and degree $n\ge1$ chosen by the first satisfied test

$$
e^R R^{n+1}/(n+1)!\le\epsilon,\qquad R=3t/M.
$$

It applies $P_n(A)$ and $P_n(-A)$ by Horner evaluation, where $P_n(z)=\sum_{k=0}^n z^k/k!$, with the respective prefactors $M$ and $1/M$. The [compact coefficients](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CompactWilsonCloverFermionImplementation.h#L62-L68), [import](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CompactWilsonCloverFermionImplementation.h#L320-L348) and [compact exponential](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/CloverHelpers.h#L259-L309) use the same radius rule. The double and float helper thresholds are $10^{-12}$ and $10^{-6}$. The usual exponential remainder argument in [Francis et al., Appendix A, Eqs. (A.9)–(A.11)](https://arxiv.org/pdf/1911.04533) requires a nonnegative upper bound on $\|A\|_2$. The coefficient convention is essential.

## A link construction that tests the bound

Take periodic extents divisible by four. Put $H=\mathrm{diag}(1,-1,0)$ and

$$
U_\mu(x)=\exp\left(i\frac{\pi}{2} H\sum_{\nu<\mu} b_{\nu\mu}x_\nu\right),\qquad b_{\nu\mu}\in\{-1,1\}.
$$

Each matrix is special unitary, and the six signs select the six constant oriented plaquette fluxes independently. Indeed the forward $\nu$ difference of the link phase in direction $\mu$ is $b_{\nu\mu}\pi H/2$ for $\nu<\mu$, including across the periodic seam modulo $2\pi$. [The clover field](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/utils/WilsonLoops.h#L623-L639) antisymmetrizes four oriented leaves with factor $1/8$, giving $\pm iH$ for these fluxes. Use the signs such that the **returned** $(B_x,B_y,B_z,E_x,E_y,E_z)$ in the order of the import code are $(+,+,+,-,+,-)\,iH$. This specification absorbs orientation conventions.

On the first color and upper spin pair, the [six fill functions](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/WilsonCloverHelpers.h#L82-L185) then give, in order,
$\sigma_1,\sigma_2,\sigma_3,\sigma_1,\sigma_2,\sigma_3$.
For instance, the $YZ$ entry multiplies $B_x$ by $-i$ off diagonal and $XT$ multiplies $E_x$ by $i$ there. Thus with $s=t=1/2$, this subblock of $C$ is $\sigma_1+\sigma_2+\sigma_3$. Its square is $3I$. There is a positive eigenvalue $\lambda=\sqrt3/M$ of $A$, while the supplied radius is $1.5/M$.

Use the [test's input mass and coefficients](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/tests/core/Test_wilson_exp_clover.cc#L75-L92) $m_0=0.1$, $c_r=c_t=1$. The links above replace the test's hot field. Now $M=4.1$, $0.36<R<0.37$ and $\lambda>0.42$. The selector chooses 10 at $\epsilon=10^{-12}$, since

$$
\frac{0.36^{10}}{10!}>10^{-12},\qquad
\frac{1.45\,(0.37)^{11}}{11!}<10^{-12},\qquad e^{0.37}<1.45.
$$

The terms decrease in the relevant range. On the positive eigenvector every omitted term has the same sign, giving

$$
\|\exp(A)-P_{10}(A)\|_2\ \ge\
e^\lambda-P_{10}(\lambda)>
\frac{0.42^{11}}{11!}>10^{-12}.
$$

This does not rely on equal coefficients concealing anisotropy. Anisotropy creates an additional issue if $s$ can stay appreciable while $t$ approaches zero. The norm of a purely magnetic field need not go to zero with the radius used in the helper.

## Implication for an implementation

The same fill functions tensor each field with a spin matrix of norm one. For unitary links the triangle inequality applied to the four leaves and their adjoints gives $\|F_{\mu\nu}\|_2\le1$. Hence, for real weights and $M\ne0$,

$$
R_{\rm safe}=\frac{3(|s|+|t|)}{|M|}
$$

is sufficient in this normalization. For the usual positive isotropic case this is $3|c_{\rm sw}|/M$, consistent with [Eq. (2.4) and Appendix A](https://arxiv.org/pdf/1911.04533#page=3). A tighter input-dependent bound is possible from the actual block, for instance the maximum absolute row sum for Hermitian $A$. A global degree chosen from measured row sums would incur a maximum reduction. Per-tile degrees avoid that reduction at the cost of divergence or packing. A gauge-dependent degree switch also changes the finite polynomial and needs separate treatment in molecular dynamics. The coefficient bound can be fixed across the trajectory.

[The inverse-composition check](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/tests/core/Test_wilson_exp_clover.cc#L189-L220) compares the product with the identity. That product can hide errors, since $P_{10}(z)P_{10}(-z)$ is even and the leading odd truncation contributions cancel. Generic versus compact equality also permits a common error. The positive eigenvalue above gives a direct scalar reference independent of either implementation. It establishes a failure of the proposed uniform truncation bound, without a need to infer it from solver iterations. Floating-point evaluation, link nonunitarity and a downstream error budget remain separate questions.
