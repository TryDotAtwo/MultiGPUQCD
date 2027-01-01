# When does dilution reduce the cost of a disconnected loop?

[Estimating traces](trace-estimation.md) · [One-end identities](one-end-sign.md) · [Correlated products](one-end-covariance.md)

A diluted source separates subspaces of a noise vector. The extra solves can suppress stochastic fluctuations on a fixed gauge field. A disconnected nucleon charge also involves gauge fluctuations, the nucleon correlator, a projection and the treatment of excited states. The literature compares at least three distinct endpoints.

## From one field to an ensemble

* [Alexandrou, Christaras, Ó Cais and Strelchenko, Figs. 3–4 and conclusions](https://arxiv.org/pdf/1012.5168#page=5) compared stochastic loops with an explicit all-to-all reference on a small two-flavour Wilson system. The SESAM lattice was $16^3\times32$ with a pion mass near 884 MeV. Their estimates of the work per time slice to reach gauge noise with full spin dilution vary from 5 inversions for the identity to 37 for $\gamma_5$ and 174 for $\gamma_1\gamma_3$. Those thresholds belong to their channels and noise comparison. Even the reference calculation did not yield a stable singlet mass plateau at their gauge statistics.
* [Jin et al., Table 1](https://arxiv.org/pdf/1501.06555#page=3) studied finite-temperature three-flavour improved Wilson fermions on $32^3\times8$. At fixed work for 25-iteration solves on one configuration, the ratio of improved to baseline **standard deviation** for the condensate was 1.14 for spin and colour dilution alone. With additional space-time separation at distance 8 it was 0.28. Full use of the latter partition involves $256\times12$ vectors. The authors discuss why this is impractical for the full truncated-solver calculation. This table does not measure the uncertainty of a screening mass across the ensemble.
* [Bhattacharya, Gupta and Yoon, §§2.2 and 3](https://arxiv.org/pdf/1503.05975#page=4) studied disconnected nucleon charges with clover valence quarks on $2+1+1$-flavour HISQ ensembles. Spin or colour dilution gave no cost advantage in those tests. The gain in errors from time dilution roughly paid for its additional work. Even the fitted scale for stochastic versus gauge noise depended strongly on the insertion. On a12m310 they quote $X_{\rm TSM}$ around 40, 650 and 15,000 for light scalar, axial and tensor channels respectively.

The first report asks when a stochastic loop reaches a noise floor. The second changes a partition at fixed truncated work. The third estimates ensemble observables. A reduction in noise in the second comparison can coexist with flat or worse cost in the third.

## Opposite rankings on the same GPU system

[Alexandrou et al., Figs. 9–10 and Table II](https://arxiv.org/pdf/1309.2256#page=13) studied twisted-mass B55.32, $N_f=2+1+1$, $32^3\times64$, $a\simeq0.082$ fm and $m_\pi\simeq370$ MeV. They compared the one-end trick with and without the truncated solver method (TSM). The latter combines many approximate solves with a correction from paired accurate solves. The reference used 24 accurate sources. The TSM runs used 8 accurate and 200 or 300 approximate sources depending on mass.

| Insertion | Loop cost per field, plain → TSM | Reported absolute error, plain → TSM | Reported cost × error², plain → TSM |
|---|---:|---:|---:|
| Strange scalar | 754 → 809 | 5.1 → 4.9 MeV | 0.019 → 0.019 |
| Strange axial | 754 → 809 | 0.076 → 0.023 | 4.36 → 0.43 |
| Charm scalar | 144 → 692 | 95 → 61 MeV | 1.30 → 2.57 |
| Charm axial | 144 → 692 | 0.076 → 0.0215 | 0.83 → 0.32 |

Costs are seconds per GPU node with two Tesla M2070 GPUs. Pre- and post-processing are included. For charm they account for 65 and 409 seconds respectively. Scalar errors enter the last column in GeV. The printed cost products use the authors' precision. Compare within rows only. The statistic is a proxy for loop work at fixed statistical error under inverse-sample variance scaling. No scaling run across nodes or full cost of generating gauge fields follows from it.

The authors used 18,628 measurements in their comparison of the one-end and time-diluted approaches. The former fixed the sink at $16a$, the latter the insertion at $8a$. For strange axial charge, time dilution with both hopping-parameter expansion and TSM gives 0.40 against 0.43 for one-end plus TSM. For the strange scalar the corresponding values are 0.029 and 0.019. Other insertion times and other observables available from the same solves matter to what was delivered. The small axial difference has no established statistical significance in this table.

## What the code and production papers establish

At Hadrons revision `54ae6f39`, the following interfaces fit together.

1. [Z2](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MSource/Z2.hpp#L129-L154) puts one complex noise field on the spin-colour diagonal over the chosen time interval. The columns share its spatial samples.
2. [GaugeProp](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MFermion/GaugeProp.hpp#L195-L249) iterates over spin and representation indices, calls the solver in batches and assembles the propagator. Four spins in the fundamental representation of SU(3) give twelve right-hand sides.
3. [Loop](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MContraction/Loop.hpp#L116-L123) forms $q(x)\eta(x)^\dagger$. The right factor restricts the local loop to the support of the source, even if the solution propagates beyond it.
4. [DiscLoop](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MContraction/DiscLoop.hpp#L180-L196) accepts a gamma list or all insertions. Its [contraction](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/Modules/MContraction/DiscLoop.hpp#L235-L269) evaluates the momentum phase, gamma multiplication, trace and spatial sum for each time. It can also retain the trace field.

This is a source-level reconstruction of compatible modules. A specific production input joining them, the scheduling of their solves across devices and a cost comparison with undiluted noise are unestablished here.

Separately, [the strange electromagnetic form-factor study](https://arxiv.org/pdf/1909.10744#page=3) and [the physical-point proton spin study, Table III](https://arxiv.org/pdf/2003.08486#page=7) document spin-colour dilution in combination with hierarchical probing and twisted-mass estimators. The latter reports $1\times512\times12$ inversions per field for each of light and strange quarks, with 200 low modes only for light, and $12\times32\times12$ for charm. These are examples of production use. They do not isolate the gain from the factor of twelve. The [full estimator comparison](trace-estimation.md) discusses operator dependence, low modes and displaced currents.