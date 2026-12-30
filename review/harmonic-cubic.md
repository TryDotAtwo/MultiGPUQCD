# Where the harmonic approximation stops

[Review](README.md) · [Gauge Fourier acceleration](fourier-hmc.md) · [Link and plaquette norms](plaquette-unitary.md)

[Ostmeyer and Buividovich, Eq. (32) and Appendix C.2, Eq. (55)](https://arxiv.org/pdf/2404.09723#page=21) give a fourth-order remainder after expanding the real traced plaquette through second order. The text argues that only even powers survive. This is true for commuting generators. For general non-Abelian link coordinates a cubic term already occurs in the full Wilson action.

## Three links suffice

Use a periodic lattice with at least three sites in each direction and at least two dimensions. On one positively oriented elementary square put the four **oriented** factors

$$
 e^{it\sigma_1},\quad e^{it\sigma_2},\quad e^{it\sigma_3},\quad I .
$$

Here $\sigma_i$ are Pauli matrices. The underlying third forward link is $e^{-it\sigma_3}$ since that factor is traversed backwards. All other links are identity. This follows the [ordered product in Eqs. (29)–(31)](https://arxiv.org/pdf/2404.09723#page=11). The paper's real coordinates $x$ for these links have nonzero components $\pm 2t$.

With $c=\cos t$ and $s=\sin t$, the normalized real trace is $c^3+s^3$. Single Pauli matrices and products of two distinct ones have zero trace, while $\sigma_1\sigma_2\sigma_3=iI$. Thus the plaquette term is

$$
 1-c^3-s^3=\tfrac32t^2-t^3+O(t^4).
$$

No other elementary square in the positive-orientation action contains all three selected links. A product involving at most two distinct Pauli axes has even real trace here, so the cubic coefficient cannot cancel against the rest of the lattice. Embedding the block in SU($N$) simply multiplies this normalized contribution by $2/N$. Reversing all link coordinates reverses this cubic term. It does not reverse the order of multiplication, which would be required to take the dagger of the entire loop.

## What survives

The quadratic Hessian and its transverse projector are unchanged. For small link coordinates of order $\beta^{-1/2}$ at fixed volume, the cubic term in the action can be of order $\beta^{-1/2}$ after multiplication by $\beta$, whereas a quartic remainder would begin at order $\beta^{-1}$. This is pointwise power counting near the identity. Integrating an odd perturbation against a symmetric Gaussian can make the first-order contribution to an even observable vanish. No contradiction with a particular weak-coupling plaquette expansion follows.

There is a second issue with replacing “small plaquettes” by “small links”. A pure gauge field $U_\mu(x)=g(x)g(x+\hat\mu)^\dagger$ has identity plaquettes and can have large, spatially varying links. The action is unchanged on this orbit, but a fixed ordinary Fourier projector on color components generally does not commute with the site-dependent adjoint rotations. [Appendix C.2](https://arxiv.org/pdf/2404.09723#page=22) also notes the distinction between the Abelian and non-Abelian settings. This motivates comparing gauge-covariant metrics, gauge fixing with a controlled measure, and a fixed harmonic kinetic term as distinct proposals.

The calculation corrects a remainder estimate. The [source trajectory](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L20-L34) still uses the full gauge force and a Metropolis test. An inexact harmonic preconditioner alone does not establish bias in that algorithm. For the purpose of forecasting mixing, neither the exact harmonic theorem nor the even-power argument supplies a uniform control at finite coupling.
