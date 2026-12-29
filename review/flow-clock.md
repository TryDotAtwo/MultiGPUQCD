# Three flow times in one adaptive call

[Review index](README.md) · [Integrator evidence](flow-integration.md) · [Heavy-meson workflow](hadrons-flow.md)

The [Hadrons module PR](https://github.com/aportelli/Hadrons/pull/137) credits Grid's flow implementation. Similar Runge–Kutta stages do not imply the same endpoint or acceptance rule. The distinction below concerns the **adaptive gauge-only path** in the linked code. It does not describe the fixed-step fermion workflow of the [heavy-meson paper](https://arxiv.org/pdf/2603.28517#page=11).

## Endpoint and label

Use positive initial step $h_0$, nonzero steps parameter, positive maximum $M$ and measurement interval one. Count elapsed time from the supplied initial field, which the module measures at zero.

* The [upstream setup](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGradientFlow/GaugeFlow.hpp#L119-L134) supplies the initial step as both step and final time-state argument. The [constructor](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGradientFlow/Utils.hpp#L132-L143) initializes epsilon to $h_0$ and taus to $h_0$. The [caller](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGradientFlow/GaugeFlow.hpp#L167-L191) starts flowt at zero and adds the **proposed** step before calling the update. The [callee](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGradientFlow/Utils.hpp#L220-L270) clips to the remaining interval $M-\mathrm{taus}$ and increments taus by the **used** step. It never subtracts the initial offset.
* The [earlier setup](https://github.com/mbr-phys/Hadrons/blob/579427b57d45b6658e7f84c828d303dafe95ba02/Hadrons/Modules/MGradientFlow/GaugeFlow.hpp#L171-L190), [loop](https://github.com/mbr-phys/Hadrons/blob/579427b57d45b6658e7f84c828d303dafe95ba02/Hadrons/Modules/MGradientFlow/GaugeFlow.hpp#L135-L161) and [update](https://github.com/mbr-phys/Hadrons/blob/579427b57d45b6658e7f84c828d303dafe95ba02/Hadrons/Modules/MGradientFlow/Utils.hpp#L184-L242) have the same split. The HQE fork has [corresponding setup](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/GaugeFlow.hpp#L179-L195), [initialization](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/Utils.hpp#L281-L296), [adaptive loop](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/GaugeFlow.hpp#L224-L252) and [update](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/Utils.hpp#L373-L424).
* In [Grid itself](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/smearing/WilsonFlow.h#L357-L382) elapsed time starts at zero. Its [step](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/smearing/WilsonFlow.h#L301-L354) clips before adding time, restores a rejected field and updates time only on acceptance. Measurement callbacks receive the accepted time.

Write $a_j$ for the proposed and $h_j$ for the clipped step on attempt $j$, and $S_k=\sum_{j=1}^k h_j$. In the Hadrons loop, assuming finite progress, the relation in exact arithmetic is

$$
\mathrm{taus}_k=h_0+S_k,\qquad
\mathrm{flowt}_k=S_k+\sum_{j=1}^{k}(a_j-h_j).
$$

Here $h_0$ denotes the initial proposal and $h_1$ the first applied step. For $M>h_0$ a normally terminating clipped integration therefore advances the gauge by $M-h_0$. Its last label can differ from both times.

For an exactly binary-representable example choose $h_0=1/16$, $M=3/32$ and a nonstationary input with a nonzero embedded difference. The caller adds $1/16$ to the label. The first update uses $1/32$, takes taus to $3/32$, records the field at label $1/16$ and exits. No estimate of the next step is needed to establish the discrepancy. A stationary field could hide it in an observable. The [upstream example](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/tests/Test_gradient_flow.cpp#L38-L48) sets a fixed step count without activating this maximum. Its success would not test the adaptive endpoint.

## How a volume-dependent update can look like poor weak scaling

The [controller](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGradientFlow/Utils.hpp#L251-L270) uses $d=\mathrm{norm2}(U-U')$, advances time unconditionally and proposes $h_{\rm next}=0.95h(10^{-4}/d)^{1/3}$. These constants describe the source. They have no inferred calibration here. [Grid norm2](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/lattice/Lattice_reduction.h#L202-L205) takes the real part of the [globally summed inner product](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/lattice/Lattice_reduction.h#L290-L333). Thus $d$ is a **sum of squares**. In comparison, the Grid controller takes a normalized maximum of square roots over links, and uses an acceptance test.

Consider exact periodic replication of the field $k$ times at unchanged spacing with identical local dynamics. For the same proposed interior step and $d>0$, $d$ scales by $k$ and the next Hadrons step by $k^{-1/3}$, even if all local errors are unchanged. A maximum norm does not change on this replication. For a fixed problem redistributed over more ranks the exact sum is unchanged. This distinction separates a global-volume effect in weak scaling from a reduction or transport cost in strong scaling.

Locally let the embedded difference be $h^3 E+O(h^4)$, $C=\sum\|E\|^2>0$. For example on a linear gauge eigenmode the [auxiliary update](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MGradientFlow/Utils.hpp#L226-L248) uses $-F_0+2F_1$ with first stage at $h/4$, giving $1+z+z^2/2$ compared to $1+z+z^2/2+z^3/6$ on the main path. Then $d\sim Ch^6$ and

$$
h_{\rm next}\sim \frac{0.95(10^{-4}/C)^{1/3}}{h}.
$$

The leading fixed point scales as $C^{-1/6}$ and the linearized slope there is $-1$. In the frozen-coefficient approximation applying this rule twice returns the starting step. That does not prove oscillation on an evolving gauge field. It does show why a cube root suitable for an unsquared third-order difference cannot be transferred unchanged to a squared norm and assumed to damp step errors. The zero-difference case also needs a finite endpoint-aware rule.

## What can be compared

A time comparison should use one clock initialized from the actual supplied field, clip before stepping and advance recorded time only by accepted increments. Include a boundary result if the requested grid requires it even when the usual interval does not divide the number of accepted steps. An error criterion must specify volume dependence and how the local estimator controls the required observable. For a squared third-order indicator a power of $1/6$ follows from homogeneity if the target is that same squared indicator. This does not choose its tolerance or justify accepting a step that violates it. Compare integrated observables at common times, preserve any restart fields, and split time into accepted work, rejected work, estimator reductions and measurements. Otherwise a faster path might simply cover a shorter trajectory.
