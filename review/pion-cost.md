# Correlated pion ensembles and a training-cost discrepancy

[Review](README.md) · [Later cost analysis](flow-variance.md) · [Joint field sampling](direct-flow.md) · [When a probe is useful](decision-value.md)

In [the correlated-ensemble work](https://arxiv.org/abs/2401.10874), [the Lattice 2024 update](https://pos.sissa.it/466/066/pdf#page=6) and [the later derivative study](https://arxiv.org/abs/2603.02984), the trained flow correlates nearby actions. A Feynman–Hellmann derivative of a pion mass with respect to a gluonic insertion can then be estimated from a difference of very strongly correlated quantities. This use does not require generating a physical ensemble from a simple independent base measure.

## Which experiment?

The proceedings move from the earlier quenched example to two twisted-mass flavors, Lüscher–Weisz gauge action, $\beta=3.8,\kappa=0.164111,\mu=0.012$, $12^3\times24$, $am_\pi=0.276(2)$, $m_\pi L\sim3.31$ and deformation 0.005. There are 10,000 Chroma configurations. [Section 3 of the arXiv version](https://arxiv.org/pdf/2502.00263#page=6) describe separate training on $4^4$ for the 48-layer marginal gauge flow and 16-layer conditional pseudofermion flow. The latter permits parallel transport with either field. The marginal model changes the training-volume fractional ESS from 94% to 99.7%. At measurement volume, the marginal flow with four pseudofermion draws and no learned conditional map gives 53%, rising to 58% with that map. Ordinary reweighting over the full displacement would give below $10^{-3}$.

The **measurement** comparison instead uses small-displacement reweighting as baseline. The reported standard errors decrease by about 2–3 and the quoted required-configuration gain is 5–10, depending on fit. These are distinct from the weight ESS changes. The bare matrix element, fit window, derivative step and excited-state contamination remain part of the comparison.

## The published numbers give two different setup costs

[Equation (19) and the paragraph below it](https://pos.sissa.it/466/066/pdf#page=7) give the following A100 GPU-hours. The generation and measurement figures are each 0.17 per field, the flow costs 0.01, and stochastic reweighting costs 0.04. Applying the stated formula gives
$$
b=0.17+0.17=0.34,\qquad f=0.17+2(0.17)+0.01+0.04=0.56 .
$$
The per-field factor is about 1.65 using the rounded inputs. The text gives both **8 days on 16 A100s** and **4,608 GPU-hours**. The former multiplies to 3,072 GPU-hours. The latter would require 12 days at 16 devices or extra work. [The arXiv account](https://arxiv.org/pdf/2502.00263#page=7) contains the same discrepancy. There is insufficient evidence to choose one or to attribute the difference to particular devices, queues or training phases.

Let $R$ be the gain in required field count at fixed statistical error and $n$ the number of fields **with** the flow. If the two paths have matched systematics and the same inverse-count scaling over the relevant range, use the flow when $n(Rb-f)>G$ with training cost $G$.

| Scenario | $R$ | Fields at equality for $G=3072$ | Fields at equality for $G=4608$ |
|---|---:|---:|---:|
| Include generation | 5 | 2,695 | 4,042 |
| Include generation | 10 | 1,082 | 1,623 |
| Gauge fields already available to both paths | 5 | 6,678 | 10,017 |
| Gauge fields already available to both paths | 10 | 2,345 | 3,518 |

Counts are rounded equality points, not strict cutoffs on integer runs. The last two rows use $b=0.17,\ f=0.39$ and assume enough archived fields for both strategies. Reusing existing propagators or a trained model changes the remaining costs further.

The roughly 4,000-field crossover quoted by the authors is consistent with the higher setup cost, full generation and $R$ near five. At 10,000 **flowed** fields both setup readings support a net gain under the full model. With archived fields and $R=5$, one reading favors the flow while the other is essentially at equality, within rounding. If 10,000 instead denotes the **baseline** requirement, $n=10000/R$ and even the model with generation included can lead to a different choice. The remaining statistical target and the direction of the comparison matter more than resolving a small per-kernel cost.

## Keep the lineage separate

* [The earlier quenched study, Eq. (30) and Fig. 3](https://arxiv.org/pdf/2401.10874#page=6) uses $8^3\times16$, $\beta=6,\kappa=0.132$, a roughly 1.2 GeV pion, 14,000 fields and a midpoint effective mass with four smeared sources and point sinks. It reports 84% weight ESS against about 2% for direct reweighting. In the mass **difference**, covariance between the two estimates is the point.
* [The later study, Secs. V–VI](https://arxiv.org/pdf/2603.02984#page=11) uses $16^3\times32$, 8,576 fields, deformation 0.002, three pseudofermion samples and about 4,000 A100 GPU-hours of training. It discusses reusing a propagator solution and a different balance of measurement and generation. It neither resolves the earlier arithmetic nor provides an independent replication at the earlier settings. See [the three observables compared](flow-variance.md).

Training on 16 devices is evidence of multi-device use. A scaling result would additionally need matched work, comparable training quality and a reference device count. No parallel efficiency can be inferred from the quoted device-hours alone.
