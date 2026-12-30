# SIMULATeQCD from generation to two different heavy-quark measurements

[Review](README.md) · [Code paths](execution-paths.md) · [Temporal products](polyakov.md) · [Gradient flow](flow-integration.md) · [Volume reductions](charge-blocks.md)

A machine comparison, an ensemble catalogue and a physics analysis supply different denominators. The $96^3\times36$ geometry offers a useful cross-check on scale. The two kinds of heavy-quark correlator below also illustrate why the measurement can change the admissible process grid.

## How far does one scaling curve reach?

[Bollweg et al., §3 and Fig. 3](https://arxiv.org/pdf/2111.10354#page=5) attribute about 60% of a typical HISQ RHMC run to CG. Three panels address three questions.

| Scope | Fixed and varied quantities | Inference limit |
|---|---|---|
| Stacked Dslash | FP32, one JUWELS Booster node, RHS and GPU count varied, up to 19 TFLOP/s and 1.36 TB/s reported | Multiple independent vectors can reuse links. A single dependent trajectory does not automatically supply that batch. |
| Intra-node | $64^3\times16$, FP32, Dslash and RHMC speedups | The whole-algorithm curve includes work outside the stencil. |
| Inter-node | $96^3\times36$, FP64, RHMC from two to four nodes with four A100s each | This range starts at eight GPUs. Changing precision, volume and reference together precludes splicing it onto the intra-node curve. |

Holding the reported 60% share fixed before an intervention, accelerating **all** CG by $s$ at unchanged outer work gives $1/(0.4+0.6/s)$, bounded by 2.5. Using the Dslash speedup for $s$ already assumes every other solver operation gets the same gain. The bound can change if the integrator, acceptance or mixing changes. [The ensemble survey, §2.10](https://arxiv.org/pdf/2212.10138#page=13) describes Omelyan evolution, approximate 70% acceptance, trajectory lengths 0.5–1.0 in MD units, configuration formats and physical-mass production at several resolutions. These are programme-level details, not a benchmark input deck.

## Static potential in dynamical QCD

[Unscreened forces in the quark-gluon plasma?, p. 2 and Appendix A, Table I](https://scoap3-prod-backend.s3.cern.ch/media/files/85208/10.1103/PhysRevD.109.074504.pdf#page=5) uses Coulomb-gauge Wilson lines in $2+1$ flavour HISQ. The authors credit SIMULATeQCD for RHMC on JUWELS Booster, Marconi100 and Perlmutter, also MILC on Cori and configurations from JLab. They retain every fifth trajectory on the $N_\sigma=96$ ensembles and every tenth for 64 after thermalization.

At $\beta=8.249$, $am_s=0.01011$, $m_s/m_l=5$ and $N_\sigma=96$ the inputs are

| $N_\tau$ | $T$ in MeV | Configurations | $\tau_F/a^2$ |
|---:|---:|---:|---|
| 20 | 352 | 3,200 | 0.125 |
| 24 | 293 | 856 | 0.125 |
| 28 | 251 | 2,400 | 0.2 |
| 32 | 220 | 1,100 | 0.4 |
| 36 | 195 | 2,400 | 0.6 |
| 56 | 126 | 1,000 | 0.125, 0.2, 0.4, 0.6 |

The 195 MeV row shares the benchmark dimensions. Assigning it a particular code, node count or cost per saved configuration from Fig. 3 alone would require missing provenance. The sea masses also differ from a physical light-quark calculation. For a distinct production use, [Clarke et al., Lattice 2023, p. 4](https://pos.sissa.it/453/168/pdf#page=4) report SIMULATeQCD generation with $2+1$ HISQ, $m_s/m_l=27$, imaginary chemical potential and 1,800–16,000 configurations per parameter choice on $36^3\times6$ for a Lee–Yang analysis. This supplies a high-statistics small-volume counterpoint to the strong-scaling test. The last row makes successive measurements on a common flow path attractive, provided the integration and measurement conventions permit reuse. Gauge fixing must not overwrite the field used for further flow. The independence unit for errors is larger than a single flow-time record.

## Magnetic insertions in a quenched plasma

[Altenkort et al., §§III–IV, Tables I–II](https://scoap3-prod-backend.s3.cern.ch/media/files/86147/10.1103/PhysRevD.109.114505.pdf#page=4) use periodic Wilson gauge fields with no dynamical fermions. A sweep contains one heat bath and four overrelaxations. They discard the first 4,000 sweeps and measure every 500th. The four ensembles $80^3\times20$, $96^3\times24$, $120^3\times30$ and $144^3\times36$ have 10,000 configurations each. The respective $T/T_c$ values 1.4734, 1.4848, 1.5118 and 1.5042 quantify a temperature mismatch neglected in their extrapolation. Three further $96^3\times\{96,120,144\}$ ensembles with 1,000 configurations each provide coupling information. The [acknowledgments](https://scoap3-prod-backend.s3.cern.ch/media/files/86147/10.1103/PhysRevD.109.114505.pdf) identify the Bielefeld GPU cluster. The authors assign generation, Zeuthen flow and correlation measurements to SIMULATeQCD, followed by analysis and spectral reconstruction with CORRELATORS_FLOW.

Equal counts hide a factor $(36/20)^4=10.4976$ in site visits per full sweep at the two extremes. There is no sea-quark CG work to accelerate. The continuum limit at fixed flow followed by the small-flow limit and the matching of the magnetic insertion are integral to the observable. A faster bare correlator by itself cannot fix scale or reconstruction errors.

### A constraint visible in the executable path

At the inspected revision [gradientFlow](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/applications/main_gradientFlow.cpp#L785-L799) records the real and imaginary parts of **both** the Polyakov loop and the clover correlator at selected flow times. [The naive branch](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.cpp#L172-L198) and [the clover branch](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.cpp#L254-L278) each reject a split temporal direction. The [loop itself](polyakov.md) has the same constraint. The [standalone benchmark](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/profiling/main_colorElectricMagneticCloverBenchmark.cpp#L24-L52) loads a configuration, updates halos and times the two clover measurements. It does not reproduce the above campaign. No assumption about the exact revision used in production is needed for this source-level constraint.

For an in-memory workflow compare a common spatial grid with changing the grid between phases. If $G_s$ and $G_g$ are generation times on the common and generation-specific grids, retaining the latter helps only if $G_s-G_g$ exceeds the exposed conversion cost, including any return, when measurement and acceptance are otherwise equal. A saved configuration that must already be read can instead be read in the measurement layout. Count only **incremental** redistribution, plus peak live storage during the transition. Several flow times following one conversion can share it. Independent configuration groups remain available even where strong scaling stalls. No source above supplies a complete timing of that choice.
