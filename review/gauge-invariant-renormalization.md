# From separated gauge-invariant correlators to a mixing matrix

[Review](README.md) · [Off-shell comparisons](npr-bilinears.md) · [Finite-volume evolution](operator-running.md) · [Neutral-kaon mixing](kaon-mixing.md) · [Momentum fractions](mellin.md)

A position-space prescription can impose renormalization conditions on gauge-invariant operators at distinct points. This removes gauge fixing from those measurements and avoids contact terms between the separated insertions. It changes the required correlation functions, the treatment of lattice directions and the source of statistical uncertainty. Conversion to $\overline{\rm MS}$ still needs a matching calculation.

## The direction of a separation survives at finite spacing

[The early X-space study](https://arxiv.org/pdf/hep-lat/0406019) treats dimension-three bilinears with improved Wilson fermions in the quenched approximation. The distance should be long compared with $a$ and short on hadronic scales. [Cichy, Jansen and Korcyl](https://arxiv.org/pdf/1608.02481#page=9) combine a coordinate-space condition with successive scale doublings, again quenched, with twisted-mass valence fields. The different choices of direction reach different physical scales at fixed lattice units.

Their [vector and axial-vector control](https://arxiv.org/pdf/1608.02481#page=27) has a known continuum step-scaling function of unity. Directions proportional to $(1,1,1,0)$ or $(1,1,1,1)$ give continuum estimates within 1.3 standard deviations, while $(1,1,0,0)$ gives deviations up to three. They had already excluded single-axis points for large cutoff effects. The check probes the whole extrapolation including directional artefacts.

[Tomii and Christ](https://arxiv.org/pdf/1811.11238) interpolate the lattice correlator and average on a sphere. The resulting function can be evaluated at the same physical radius at different spacings. On three $2+1$ domain-wall ensembles with inverse spacings spanning 1.79–3.15 GeV they report reduced cutoff effects and a wider useful window for scalar-current mass renormalization. Spherical averaging still leaves a finite-spacing dependence. This study changes the fermion and sea setup as well as the treatment of orientations.

## How precise were the measured matrix elements?

[Costa et al.](https://arxiv.org/pdf/2102.00858) formulate the gauge-invariant renormalization scheme (GIRS) for bilinears and the energy-momentum tensor. Gauge-variant mixing partners drop out of the separated gauge-invariant conditions. Multiple gauge-invariant operators can still have identical quantum numbers. Three-point functions can supply information missing in the two-point matrix.

[Spanoudes et al., Lattice 2022, Tables 1–3](https://arxiv.org/pdf/2212.07730#page=7) report preliminary measurements with four degenerate flavours of clover-improved twisted-mass fermions. Their nonsinglet one-derivative vector calculation uses a one-end estimator with time dilution, 5–12 stochastic sources depending on the ensemble, and time-reflection averaging. The off-diagonal Lorentz component at 2 GeV after conversion to $\overline{\rm MS}$ gives

| Ensemble | GIRS | RI/MOM |
|---|---:|---:|
| cB4.060.24 | 1.1234(1)(46) | 1.1209(5)(142) |
| cC4.050.32 | 1.1558(1)(43) | 1.1490(3)(111) |
| cD4.040.48 | 1.2239(104)(131) | 1.1995(4)(113) |

The very small first errors in the first two GIRS rows do not persist in the third. The separate [singlet tensor mixing result](https://arxiv.org/pdf/2212.07730#page=9) uses the smaller $12^3\times24$ cB4.060.12 ensemble at about 0.080 fm. Its quark diagonal entry is 1.054(4)(5), while the gluon-quark and quark-gluon entries are 0.035(114)(34) and 0.152(95)(68). These entries have very different resolving power. The proceedings leave finer-spacing mixing, the mass dependence, diagonal Lorentz components and the trace for further study. The authors acknowledge Cyclone, UCY HPC and JUWELS Cluster. They give no matched GPU-time comparison of the two columns above.

## Which sets of conditions can determine four-quark mixing?

[Constantinou et al., following Eq. 64](https://arxiv.org/pdf/2406.08065#page=17) study $\Delta F=2$ four-quark operators at one loop. In their parity-conserving sector the symmetric two-point system supplies 15 conditions for 25 matrix entries. They supplement these by choosing ten of 30 three-point conditions. They report examining all $\binom{30}{10}=30\,045\,015$ sets and finding 205,088 with a unique solution in that calculation.

There are three distinct decisions in that result.

1. Linear dependence or incompatibility prevents a unique determination within the stated system. This is a solvability test.
2. Among solvable systems the authors compare the sum of squares of off-diagonal conversion coefficients. They report many similar values. For the example they also avoid tensor bilinears on noise grounds and favour scalar or pseudoscalar insertions on computational grounds.
3. A comparison of full uncertainties and costs in a simulation would additionally require the covariance of measured correlators, cutoff effects and the effect of higher orders. The enumeration reports no such measurement. The [conference account](https://arxiv.org/pdf/2501.13939) also describes dimensional regularization and one-loop conversion matrices.

The follow-up [Spanoudes et al., §IV.3, Eqs. 84–96](https://arxiv.org/pdf/2511.04305#page=18) explains the obstruction. After normalizing the two-point matrices the remaining transformation is orthogonal in the real convention used there. It has $n(n-1)/2$ continuous parameters. A common rotation of the three-point columns preserves their lengths and mutual inner products. Inconsistent target lengths or angles cannot be imposed by adding more equalities. Their alternative prescription aligns successive directions after orthogonal projection against the preceding columns, using Gram–Schmidt bases. It treats the mixing operators symmetrically. The selected conversion matrix is closer to identity at the reported order. Whether this yields better numerical control in lattice data remains open.

The number of conditions is sensitive to which Green functions are allowed. In the parity-odd blocks the [earlier Table VI and discussion](https://arxiv.org/pdf/2406.08065#page=16) list spatial and mixed space-time tensors separately, count eight alternatives per two-operator block and report two and three unique choices for the respective blocks. [The later Eqs. 66–69](https://arxiv.org/pdf/2511.04305#page=14) use three bilinear labels, with the spatial tensor alone among the tensors, and report two unique choices out of six in each block. For example the earlier rows for operators 4 and 5 have equal coefficients between the two tensor orientations for each operator. The count of labelled choices is sensitive to this duplication. The shared large enumeration concerns the other parity sector.

The later flavour classification covers the $\Delta F=2$ operators and partners in the same representations protected against mixing with lower-dimensional operators. It explicitly leaves power-divergent lower-dimensional mixing open. The bilinear and tensor measurements above do not constitute a lattice validation of all these four-quark prescriptions.
