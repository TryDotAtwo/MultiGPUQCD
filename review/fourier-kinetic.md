# A fixed nonlocal gauge mass changes the kinetic flow

[Review](README.md) · [Fourier HMC source](fourier-hmc.md) · [Mode projectors](fourier-updates.md)

A separable Hamiltonian on a product of non-Abelian groups need not have the familiar kinetic flow with frozen momentum. The distinction matters for analyses based on shadow Hamiltonians. It has a different implication for a Metropolis test.

## Which cancellation is used?

[Kennedy, Silva and Clark, Eqs. (8)–(10)](https://arxiv.org/pdf/1210.6600) derive the momentum part of the Hamiltonian vector field on a Lie group. In their standard kinetic example the structure constants contract with two copies of the same momentum, giving zero by antisymmetry. [Barp, Sec. 2.3](https://arxiv.org/pdf/1903.04662#page=4) gives the more general Euler–Arnold and reconstruction equations. Sign conventions depend on the trivialization. Here the velocity multiplies the link from the left as in [the source drift](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L51-L69).

Use anti-Hermitian momenta with an invariant real inner product. Write $v_\ell=\dot U_\ell U_\ell^{-1}$, $\eta_\ell=\delta U_\ell U_\ell^{-1}$, and take

$$
 K=\tfrac12\sum_{\ell m}D_{\ell m}\langle p_\ell,p_m\rangle
$$

with a fixed real symmetric positive inverse mass $D$ acting on link indices, scalar in color. Variation of $\int (\sum_\ell\langle p_\ell,v_\ell\rangle-K)\,dt$ uses $\delta v=\dot\eta+[\eta,v]$. Integration by parts gives

$$
 v_\ell=(Dp)_\ell,\qquad \dot U_\ell=v_\ell U_\ell,\qquad
 \dot p_\ell=[v_\ell,p_\ell].
$$

Independent scalar masses for each link make the last term zero. A nonzero $D_{\ell m}$ for $\ell\ne m$ need not. Choose momenta on those two links along $i\sigma_1$ and $i\sigma_2$ in an SU(2) subgroup, all others zero. The commutator at $\ell$ is $D_{\ell m}[i\sigma_2,i\sigma_1]\ne0$. Thus for this class the cancellation holds for **all** inputs exactly for a link-diagonal $D$. Nonconstant Fourier multipliers supply ordinary examples of off-site couplings. Direction mixing can also couple distinct links at the same site.

## What the frozen update preserves

The [implemented loop](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L72-L85) changes momentum in the force kick and uses $U_\ell\gets\exp(h(Dp)_\ell)U_\ell$ at fixed $p$ during the drift. In the noncommuting example this differs at first order from the canonical kinetic flow. In fact the frozen family generally fails the infinitesimal symplectic test. Its generator differs from the Hamiltonian field by a vertical vector $-[Dp,p]$. Contracting that vector into the canonical two-form gives, up to sign, $\sum_\ell\langle[(Dp)_\ell,p_\ell],dU_\ell U_\ell^{-1}\rangle$. The exterior derivative has a nonzero mixed momentum-link component wherever this quadratic coefficient has a nonzero momentum derivative. A symplectic one-parameter family would require a closed form.

Nevertheless:

* At each fixed $p$ this drift is a product of Haar-preserving translations. At each fixed $U$ the potential kick translates momentum. Their composition preserves the product volume.
* Both substeps invert on changing the time sign, and momentum reversal changes each to its inverse. A symmetric composition is reversible under the same flip.
* For a positive fixed mass with correctly distributed initial momenta, exact group arithmetic, and the [full Hamiltonian acceptance test](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L101-L125), these properties suffice for invariance. Compose with a final momentum flip to get a volume-preserving involution and integrate out the momenta. The argument does not require symplecticity.

There is also a first-order cancellation in the energy: $\langle v_\ell,[v_\ell,p_\ell]\rangle=0$. Dropping the commutator changes paths even though that term alone does no work. Small energy violations therefore cannot establish that the canonical kinetic trajectories were followed. Bounds that specifically use a symplectic shadow Hamiltonian require fresh justification.

This conclusion assumes a fixed mass independent of the links. For $D(U)$ the conditional translation argument fails, the Gaussian normalization depends on the field, and derivatives of the metric matter. [Matsumoto et al., Eq. (1) and Appendix B](https://arxiv.org/pdf/2412.19904) discuss the separate problem of a field-dependent covariant mass. Projected, singular masses also fall outside the positive-density argument. [An explicit split for the fixed-mass canonical flow](color-splitting.md) gives a more expensive comparator if canonical trajectories are needed.
