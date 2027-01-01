# From momentum sources to open-index vertices in Chroma and Hadrons

[Review](README.md) · [Subtraction kinematics](npr-bilinears.md) · [Gauge fixing](npr-gauge.md) · [Weak amplitudes](kaon-campaign.md) · [Contraction software](contraction-code.md)

The common output of the paths examined here is a set of **Green functions**. Amputation with inverse external propagators, projection, imposition of a renormalization condition, mass and continuum analysis, and conversion to another scheme are further operations. Seeing a Fourier-projected propagator on disk does not establish which of these have been performed.

## A single propagator and a family of paths

In [Chroma's inline NPR measurement](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/inline/hadron/inline_npr_vertex_w.cc#L371-L430) the forward propagator header must supply a momentum and an origin. The code writes metadata and the Fourier-transformed propagator with negated sink momentum, using a single-file serial QDP writer. It passes one forward field $F$, the gauge field, a maximum link count and an [accept-all callback](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/inline/hadron/inline_npr_vertex_w.cc#L178-L189) to the vertex routine.

The [entry point](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/hadron/npr_vertex_w.cc#L209-L230) builds $B=\gamma_5F^\dagger\gamma_5$ locally, first treating the empty path. For each path $P$ the [inner loop](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/hadron/npr_vertex_w.cc#L35-L66) records the directions, the gamma index and

$$
G_\Gamma(P)=V^{-1}\sum_x B(x)\,\Gamma\,F_P(x).
$$

[The recursion](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/hadron/npr_vertex_w.cc#L93-L173) transports $F$ with a link and a shift for each signed direction, suppressing immediate reversals and stopping at the specified length. The two branches put the adjoint and the shift in different places. With the inline callback this enumerates paths, including paths that can return to a site after several steps. The gamma loop has $N_s^2$ entries per path. This interface has no independent second external momentum for a symmetric subtraction. That observation concerns this measurement only.

## Independent legs and phases in Hadrons

The [momentum source](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MSource/Momentum.hpp#L112-L132) builds $\exp(+i k\cdot x)$ with $k_\mu=2\pi p_\mu/L_\mu$. The [external leg](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/ExternalLeg.hpp#L141-L168) applies the opposite phase before a volume average. The [bilinear module](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/Bilinear.hpp#L161-L212) accepts two propagator names and two momenta. In the combination with an adjoint outgoing propagator the phases give

$$
A_\Gamma(x)=
e^{-i(k_{\rm in}-k_{\rm out})\cdot x}
\gamma_5 Q_{\rm out}(x)^\dagger\gamma_5\Gamma Q_{\rm in}(x).
$$

This agrees with the explicit [phase helper](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/NPRUtils.hpp#L120-L153). The module saves $V^{-1}\sum_x A_\Gamma(x)$ for each gamma. The caller supplies the pair of momenta. The existence of both arguments allows forward and nonforward kinematics without establishing that any particular pair satisfies the equal-virtuality condition.

## What is reduced across ranks?

The [fully connected four-quark module](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/FourQuarkFullyConnected.hpp#L159-L198) keeps the two bilinears at the **same site** until their tensor product is formed,

$$
G_{\Gamma_A\Gamma_B}=V^{-1}\sum_x A_{\Gamma_A}(x)\otimes A_{\Gamma_B}(x).
$$

This carries two phase factors. Multiplying the two separately summed bilinears would also introduce all pairs $x\ne y$. For identical gamma labels the same bilinear is supplied twice. [The gamma-basis option](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/FourQuarkFullyConnected.hpp#L200-L252) distinguishes a Cartesian product, equal pairs and several restricted sets.

In [tensorProdSum](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/NPRUtils.hpp#L54-L75) the two spin and two colour indices of the first factor are looped explicitly. Each component multiplies the second propagator field, followed by one call to the large-object sum. With four spins and three colours that is **144 sum calls per gamma pair**, each returning a spin-colour matrix with 144 complex entries. The full open-index result then contains 20,736 complex entries per pair. These are exact loop and shape counts for this source, independent of the lattice volume.

At the separately pinned [Grid reduction interface](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/lattice/Lattice_reduction.h#L156-L197), both sums have a rank-local stage and a global sum. The large-object path selects a GPU reduction under the CUDA, HIP or SYCL build guards and a CPU path otherwise. The external-leg module uses the ordinary sum. These source calls give neither the number of network messages nor a measured latency. A single rank can execute the same source. The two repository snapshots have not been identified as the linked binaries in a particular physics campaign.

## Loops, subtractions and an action-specific insertion

* [FourQuarkLoop](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/FourQuarkLoop.hpp#L241-L251) divides the input loop by the supplied all-to-all vector count. The [input convention](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/FourQuarkLoop.hpp#L109-L123) assumes a sum at that boundary. The [disconnected branch](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/FourQuarkLoop.hpp#L295-L331) traces the loop with the second gamma. The connected branch inserts it between gammas. The module sums once with one bilinear phase for the two-quark output, then with one additional phase for the four-quark contribution. It leaves the spectator tensor product for later and [saves two records](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/FourQuarkLoop.hpp#L420-L424). This differs from the coincident product above because the spectator in the stated formula is independent of the summed position.
* The [subtraction operators](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/SubtractionOperators.hpp#L219-L244) include left and right derivatives with and without $\gamma_5$, and scalar and pseudoscalar insertions. The [derivative implementation](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/NPRUtils.hpp#L95-L117) uses a half-difference of forward and backward covariant shifts. Its name alone would not identify this stencil.
* The [G1 implementation](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MNPR/G1.hpp#L173-L217) explicitly fixes the gauge action to Iwasaki, differentiates it and combines a link contribution with a parallel-transported shifted term. [McGlynn, Eqs. 2.22 and 2.35 and §§3–4](https://arxiv.org/pdf/1605.08807#page=13) explains why an equation-of-motion relation on physical states can leave important off-shell mixing in $\Delta S=1$ renormalization. The change was resolved in the first matrix comparison and harder to resolve in the noisier step-scaled calculation. The paper gives two ways to eliminate the need for a physical external-state matrix element of $G_1$ and reports Blue Gene/Q resources. The paper and the present source establish different parts of the history.

The [physical-mass neutral-kaon paper](https://arxiv.org/pdf/2404.02297#page=17) separately credits work on transitioning Hadrons NPR to GPUs. It concerns local $\Delta S=2$ mixing. That credit does not establish use of every $\Delta S=1$ loop or subtraction module above.
