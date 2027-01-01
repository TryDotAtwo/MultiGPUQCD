# From a Euclidean Wilson loop to a finite-medium splitting rate

[Review](README.md) · [Local operator expansion and normalization](jet-normalization.md) · [Four-dimensional GPU calculation](jet-flow.md) · [Multilevel measurements](multilevel-measurements.md) · [Real-time gauge fields](glasma-dynamics.md)

The same jet can be characterized by a transverse collision kernel, a second moment of that kernel, or a radiation rate obtained from an evolution equation. These quantities have different ultraviolet sensitivity. In a convention with measure $d^2q/(2\pi)^2$,

$$
 C(b)=\int\frac{d^2q}{(2\pi)^2}\,[1-e^{i q\cdot b}]\,C(q),\qquad
 \hat q(\Lambda)=\int_{|q|<\Lambda}\frac{d^2q}{(2\pi)^2}\,q^2C(q).
$$

For an isotropic kernel and finite cutoff the angular average gives $1-J_0(qb)=q^2 b^2/4+\cdots$. A $1/q^4$ tail makes the moment logarithmically sensitive to the upper scale. Removing the cutoff before the small-$b$ expansion then produces a logarithm in the coefficient of $b^2$. This is why two fitted numbers called $\hat q$ need more information than units and temperature.

## Which part of a lightlike observable was accessible?

[Caron-Huot](https://arxiv.org/pdf/0811.1603#page=3) relates the soft contribution at momenta of order $gT$ to a spacelike calculation and dimensional reduction. The insensitivity of this sector to a small change in probe velocity at the light cone is essential. [Laine and Rothkopf, Fig. 7](https://arxiv.org/pdf/1304.4443#page=13) varied velocity in classical real-time lattice gauge theory and observed no qualitative discontinuity on crossing the light cone. They found stronger interactions than at leading order, while lattice artifacts limited quantitative interpretation. This supports the soft argument without extending it to all hard quantum modes.

The earliest estimates used a further reduction to the magnetic scale. [Laine, Eqs. 22–23](https://arxiv.org/pdf/1208.5707#page=4) used three-dimensional static-potential information, finding an ultrasoft contribution of about $0.08g_E^6$, smaller under the assumptions there than the electric-scale term of about $0.47g_E^4m_E$. [Benzke et al., §4](https://arxiv.org/pdf/1208.4253#page=26) discuss the same [Lüscher–Weisz static data](https://arxiv.org/pdf/hep-lat/0207003) in a gauge-invariant formulation. They explicitly restrict the long-distance series and identify the short-distance matching and the other scales needed for a full result. Laine's note added mentions revisions to the early comparison. The two uses of the static potential are dependent evidence.

## What changed in electrostatic QCD?

[Panero, Rummukainen and Schäfer](https://arxiv.org/pdf/1307.5850#page=13) included the electric sector in three-dimensional electrostatic QCD (EQCD). Gauge links and the exponential of the adjoint scalar build a decorated Wilson loop. The large-length logarithmic decay at transverse separation $b$ determines a potential related to $C(b)$. A multilevel estimator reduces noise. The two-flavour parameter sets correspond to about 398 MeV and 2 GeV. The authors varied transverse separations in independent simulations.

Their [Debye-mass comparison and error discussion](https://arxiv.org/pdf/1307.5850#page=21) and [conclusions](https://arxiv.org/pdf/1307.5850#page=25) give about 6 GeV$^2$/fm **including perturbative contributions** at the lower temperature, with an estimated 15–20% uncertainty. The same conclusions state 0.4 GeV and later print 400 GeV. The ensemble definition and Eq. 32 fix the intended unit as MeV for the latter number. At the lower temperature scale separation was itself a source of uncertainty. A [subsequent momentum-space reconstruction](https://arxiv.org/pdf/1310.2413#page=6) used data supplied by Panero and identified sensitivity to extrapolating beyond the available separations.

[Moore and Schlusser, §§3–4](https://arxiv.org/pdf/1911.13127#page=6) distinguish the volume, loop-length and continuum limits. They used improved operator and action matching, four sublattices along the long direction and 80 separate sweeps before an update of the whole volume. A variable-projection fit separated the long-loop exponent from excited contributions. The ordinary link heat-bath average is obstructed by a term containing both link and scalar, with both appearing in the observable. Neighbour and quartic interactions also complicate an independent scalar average. The authors used multilevel averaging.

[Table 2 and its qualification](https://arxiv.org/pdf/1911.13127#page=11) are particularly revealing. Except at the smallest separation, each point used at least three spacings. At the smallest separation only one spacing was available. The authors borrowed the $a^2$ coefficient from the next point and assigned a 100% uncertainty to that correction. The fitted coefficient uses $g_{3d}^2 b\leq0.75$ and the specified logarithmic term. [The authors caution](https://arxiv.org/pdf/1911.13127#page=15) that fitting a few points is less informative than the full kernel. The negative linear term at small $b$ makes the EQCD result there unsuitable as a standalone probabilistic kernel, in just the region where the effective theory is breaking down.

## Reused data and matching

[Moore et al., Eq. 2.5 and Table 1](https://arxiv.org/pdf/2105.01679#page=6) add the perturbative difference between full QCD and a subtraction for the part already represented in EQCD. The last column below uses the **same nonperturbative data** as the preceding one. It gives the constant after separating the scale-dependent logarithm in [Eqs. 2.7–2.8](https://arxiv.org/pdf/2105.01679#page=8).

| Temperature | Matched flavour count | EQCD fit $\hat q/g_{3d}^6$ | Matched $\hat q_0/g_{3d}^6$ |
|---|---:|---:|---:|
| 250 MeV | 3 | 0.1847(78) | 0.1465(78) |
| 500 MeV | 3 | 0.230(10) | 0.185(10) |
| 1 GeV | 4 | 0.3637(60) | 0.3136(60) |
| 100 GeV | 5 | 0.6424(47) | 0.5665(47) |

Matching largely removes the negative dip. Some central values remain negative. [§2.4](https://arxiv.org/pdf/2105.01679#page=9) describes varying the switch to short- and long-distance asymptotics and retaining interpolating splines compatible with the data. Their spread enters the interpolation uncertainty. The approximate collapse of rescaled 250 and 500 MeV curves applies over the range shown. It does not license a temperature-independent normalization for arbitrary media.

## Does the difference survive in a physical rate?

The [infinite-medium calculation](https://arxiv.org/pdf/2105.01679#page=16) uses the resulting function over separations. In the cases studied the nonperturbative rates move closer to next-to-leading order for soft transfers, closer to leading order in the high-energy interference-dominated regime. The data, matching and interpolation together enter the rate.

[Schlichting and Soudi](https://arxiv.org/pdf/2111.13731#page=9) transform the matched kernel to momentum space and study a medium of finite extent. One comparison uses a quark with $P=300T$, $T=500$ MeV. [The conference figures](https://arxiv.org/pdf/2207.13592#page=4) compare gluon fractions 0.05 and 0.5. The rate starts below the leading-order result when hard transfers matter and settles above it as multiple softer transfers become important. The [paper's conclusion](https://arxiv.org/pdf/2111.13731#page=12) reports differences of order 30% between kernels in relevant cases. Within their domains several approximations for solving the rate equation have a smaller impact. This is a change of a predicted rate, with no corresponding claim of computational speedup.

## Reading the published consumer of the kernel

The finite-medium paper points to software in Ref. 51. At [revision dc4acad](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/README.md#L1-L22) the following path is visible.

* The [Makefile](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/Makefile#L1-L21) selects collision kernel and process at compile time. For the full rate it compiles C++ with OpenMP, Cuba and GSL. Its checked-in process is quark to quark plus gluon. The README illustrates the gluon case. [The time evolution](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/FiniteMedium.cpp#L729-L757) calls the common setup.
* [Parameter handling](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/Parameters.cpp#L471-L499) reads energy, fraction, temperature and coupling. In the lattice kernel branch [EQCD setup](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/EQCDInMomentumSpace.cpp#L108-L130) then selects row 1 of a zero-based table. The rows contain the four **matched** constants above. The selected row sets $g^2=2.763515753$, $N_f=3$ and requests the 500 MeV transformed file. A temperature argument alone does not select a different table, and this setup reassigns the coupling.
* [The dispatcher](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/Parameters.cpp#L271-L296) calls the momentum-space function. [The interpolation](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/EQCDInMomentumSpace.cpp#L56-L88) uses the first and third table columns and an Akima spline with per-thread lookup state. [The tails](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/EQCDInMomentumSpace.cpp#L31-L53) use inverse cubic and quadratic terms below the tabulated range and inverse fourth power above. [The rate integrand](https://github.com/ismasou/Finite-Medium-Splitting-Rates-Using-Non-perturbative-Kernel/blob/dc4acad882bc76af97a2c5c7254a7314f31d024e/src/FiniteMedium.cpp#L18-L29) samples at multiple fraction-dependent momenta. The input is a function over momentum transfer. Substituting a single fitted moment would change the calculation.

The early EQCD paper credits CSC in Espoo for part of its work, the [later lattice paper](https://arxiv.org/pdf/1911.13127#page=15) Lichtenberg at TU Darmstadt, and the rate paper PC2 at Paderborn. The published consumer demonstrates one CPU-parallel analysis path. Device counts for the original EQCD lattice runs cannot be inferred from it.

## A related observable where matching remained incomplete

The force–force integral entering an asymptotic thermal mass is a distinct example. [Moore and Schlusser](https://arxiv.org/pdf/2009.06614#page=16) deferred a full $Z_g$ determination in the absence of cross-correlations and matching. [Ghiglieri et al.](https://arxiv.org/pdf/2112.01407#page=20) supplied all EQCD correlators and the next-to-leading short-distance treatment. The [hard thermal scale calculation](https://arxiv.org/pdf/2312.11731#page=22) cancels specified infrared and ultraviolet divergences across the two theories, while identifying additional double logarithms in the longitudinal-minus-transverse part. [The authors explicitly withhold a convergence conclusion](https://arxiv.org/pdf/2312.11731#page=23) even for a partial sum turning negative. The unresolved terms in that paper concern a different integral from the matched collision kernel. The two negative signals do not diagnose the same failure.
