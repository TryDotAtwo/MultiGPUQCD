# Coulomb-gauge parton measurements and the public LaMETLat analysis

[Gauge fixing](gauge-fixing.md) · [All-mode averaging](corrected-measurements.md) · [Quark kernel fits](tmd-joint.md) · [Gluon kernel](tmd-gluon.md)

## A comparison with the same quark propagators

[Bollweg et al., §§3–5 and Figs. 2 and 4](https://arxiv.org/pdf/2403.00664) calculate a pion quasi transverse-momentum-dependent wave function in Coulomb gauge and a gauge-invariant counterpart with a staple of extent $12a$. After gauge fixing they share quark propagators. Extra Wilson-line transport enters the second contraction. This isolates the operator comparison better than comparing two separate machine allocations.

* The unitary domain-wall calculation uses 64 configurations on RBC/UKQCD 64I, $64^3\times128$ with fifth dimension 12 and spacing 0.0836 fm. The propagator solver uses 2,000 deflation vectors. The two source profiles target momentum indices 0 and 8. Additional momenta up to 1.85 GeV are available by contracting the same profiles.
* The all-mode averages use one exact and 32 approximate solutions at lower momentum indices, two and 128 at indices 4–8. These counts cannot be multiplied by every momentum and every sampled displacement to infer new inversions.
* In this sample the authors omit the staple result beyond $4a$ from the kernel comparison because of noise. The Coulomb-gauge data remain useful out to about 1 fm. The comparison at shared separations and the reach of the longer curve are different claims. Gauge-fixed and gauge-invariant estimators have their own matching conditions.
* The analysis restricts pairs of boosts to neighboring indices and imposes $2x_0P^zb_\perp>1$ and $2x_0P^z>0.7$ GeV to define an interior momentum-fraction range. The first transverse lattice separation is excluded. The determination favors near-linear behavior at large separation within this single-spacing study.

A change in signal decay on these data is direct empirical evidence. A reduction in distributed wall time including gauge fixing and at matched total uncertainty was not measured in that comparison.

## One paper contains three different workloads

[The subsequent pion structure study, §III](https://arxiv.org/pdf/2504.04625v5#page=5) uses a $48^3\times64$, 0.06 fm HotQCD $2+1$ HISQ ensemble and clover valence quarks. The valence mass and source choices depend on the observable.

| Quantity | Physical and numerical inputs | Role in the analysis |
|---|---|---|
| Pion quasi-TMD beam function | 300 MeV pion, off-axis boosts up to about 3 GeV, 553 configurations. At $t_{\rm sep}/a=6$ one exact and 32 approximate sources, at 8, 10, 12 four and 128. Inversion thresholds $10^{-10}$ and $10^{-4}$ respectively for exact and approximate solves. | Three-point fits, the quark Collins–Soper kernel and a valence distribution. |
| Form factor with two simultaneous currents | 670 MeV pion, $P^z=2.58$ GeV, a subset of 100 configurations, wall sources on 64 time slices | An input to the intrinsic soft function. The authors invoke hadron independence of that function in choosing a heavier pion. |
| Quasi-TMD wave function for the soft-factor analysis | Same heavier valence pion, all 553 configurations, one exact and 32 approximate sources, momentum indices 8–10 along the axis up to 4.30 GeV | Consistency with the mass used in the form factor. The maximum momentum here must not be assigned to the 300 MeV distribution. |

The [computing statement before Appendix A](https://arxiv.org/pdf/2504.04625v5#page=13) connects QLua measurements to the QUDA multigrid solver and the subsequent analysis to LaMETLat. It credits facilities including Argonne, Oak Ridge, NERSC, USQCD and Swing. It does not partition these three workloads by device or provide a strong-scaling curve.

## What can be traced in LaMETLat?

The [public examples](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/README.md#L59-L68) use synthetic data. The [package metadata](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/pyproject.toml#L7) names version 0.1.0 at the linked revision. This pins an inspectable implementation without identifying a publication run.

1. [The ground-state example](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/examples/gsfit.py#L68-L126) reads HDF5 arrays for two-point, quasi-TMD wave-function and distribution data. Its 96 bootstrap samples use the same seed, 1984. Identical random indices represent a paired draw only if observations align across inputs.
2. [The resampling helper](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/src/lametlat/correlators/resampling.py#L191-L208) constructs Gaussian variables from the sample covariance within the supplied array. [The multi-separation path](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/src/lametlat/correlators/resampling.py#L266-L283) carries covariance across source-sink separations. Independent conversions of real and imaginary arrays do not retain the cross-covariance between those conversions.
3. [The fit interface](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/src/lametlat/ground_state/qda_fit.py#L49-L93) accommodates a TMD wave function and defaults to a two-state fit with both components. The time window is an input. [The example](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/examples/gsfit.py#L156-L175) chooses the real component for the quasi distribution amplitude, $5\le t<12$, and uses separations 6, 8 and 10 with a cut of 3 for three-point data. This path has no automatic plateau search. In particular the example separation list is shorter than the production list.
4. [The matching source](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/src/lametlat/perturbative_matching/cg_tmd.py#L37-L45) cites Eq. (A4) of the pion study. [The wave-function implementation](https://github.com/Greyyy-HJC/LaMETLat/blob/8999d771d150a5dc27b9cd71fd650294c1e5bee3/src/lametlat/perturbative_matching/cg_tmd.py#L119-L126) combines factors at $x$ and $1-x$, with fixed-order and renormalization-group-resummed choices and default scale 2 GeV.

The source supports a direct connection between published formulae and available analysis operations. It does not make synthetic fit choices evidence of actual analysis settings or supply a complete path from the original gauge configurations to the published uncertainty.
