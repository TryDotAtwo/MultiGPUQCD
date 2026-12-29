# Dynamical overlap fermions and what a crossing buys

[Review index](README.md) · [Five-dimensional solve](four-or-five.md) · [Exact determinant corrections](determinant-corrections.md) · [Topology and replicas](topology-and-replicas.md) · [Statistical efficiency](statistics-and-master-fields.md)

A small eigenvalue of the Hermitian kernel can change the overlap index as a link moves. The action with an exact matrix sign can then jump. Distinguish encounters with the surface, transmissions at an encounter, a net change of the accepted endpoint, and the statistical error of an observable. The literature contains evidence at each of these levels, often in different experiments.

## A sequence of competing choices

1. [Fodor, Katz and Szabó, Table 1 and §2](https://arxiv.org/pdf/hep-lat/0311010#page=5) interrupt the link update at a kernel zero. In unit kinetic normalization, uphill transmission requires $p_n^2>2\Delta S$. Replace the incoming normal momentum by the outgoing value of the same sign and magnitude $\sqrt{p_n^2-2\Delta S}$, or reflect if there is insufficient energy. Complete the remaining flight. Event location, orientation, the reverse path and the measure of the composite update matter. [Cundy et al., §§4–5 and appendices](https://arxiv.org/pdf/hep-lat/0502007) analyze correction steps and energy conservation. Their Table 10 timings are for $4^4$ on four ALiCE nodes. Their tests across sizes did not find a simple proportionality between correction count and volume.
2. [DeGrand and Schaefer, Eq. (12), Fig. 1 and Tables I–II](https://arxiv.org/pdf/hep-lat/0506021) distinguish the physical determinant ratio from a pseudofermion action jump on two-flavour $8^4$ ensembles. The latter can reject crossings that would pass with the physical step. Similar plaquette correlations and acceptance concealed substantial mass dependence in the topology. Roughly a fifth to a quarter of cost went to crossing inversions, with poor starting vectors. Computing eight slowly varying kernel modes was only about a tenth. A history useful for one solve need not help the expensive event solve.
3. [Cundy et al., Lattice 2007, Eq. (3.1)](https://arxiv.org/pdf/0710.1785#page=4) and [the later study, §§3–5](https://arxiv.org/pdf/0803.0294) factor a smooth approximate determinant and include the small discontinuous factor explicitly in the action and force. At $\mu=0.04$ on $8^3\times16$ the reported transmission changed from 9.2% to 75.2% for algorithms A and C, with about twice the trajectory cost. The authors flag imperfect tuning of the comparison, pion masses around 450–550 MeV and potential large-volume force problems. Their inferred overall factor of about four relies on the interpretation of transmission as decorrelation.
4. **A reversal in the same research line.** [Cundy and Lee, discussion around Eqs. (16)–(18)](https://arxiv.org/pdf/1110.1948) say that large force fluctuations led them to stop using the Zolotarev variant. The earlier conference paper had reported stable evolution on its small tests. The later approach shifted the sign discontinuity to a chosen $\Lambda_n$, handled a smaller determinant and paid for the extra discontinuity. Their Eq. (22) further modifies MD while keeping Eq. (21) at Metropolis. The reference to the conference work is best resolved by title, [PoS LAT2007 030](https://arxiv.org/abs/0710.1785). The identifier printed in ref. 23 of the later preprint points to an unrelated subject.
5. [Golterman and Shamir](https://arxiv.org/pdf/0705.2928) propose lifting selected low modes out of the suppressing determinant during MD with a correction at acceptance. Appendix B explicitly models acceptance and calls for numerical tests. This is distinct from observing improved mixing in a production calculation. [Egri et al.](https://arxiv.org/pdf/hep-lat/0510117) instead reflect within each sector and estimate its relative weight at the wall. The statistical and integration issues of that alternative are discussed [separately](sector-flux.md).

## Recompute a comparable rate before interpreting it

[Cundy and Lee, Table 1 and §§4.1–4.2](https://arxiv.org/pdf/1110.1948#page=19), two flavours, $8^3\times32$, $\beta=8.15$, $\mu=0.1$, eight-core 2.93 GHz Intel desktop. The caption says length 2 and the prose says 2.25. Use the reported trajectory as unit, without choosing between the two MD lengths.

| Ensemble | HMC acceptance | Transmission | Index changes | Trajectories | s/trajectory |
|---|---:|---:|---:|---:|---:|
| 1 | 84.1% | 29.9% | 38 | 151 | 48,688 |
| 2 | 82.1% | 72.2% | 117 | 162 | 54,026 |
| Fixed $Q=-3$ | 86.1% | — | — | 101 | 17,801 |
| Fixed $Q=0$ | 86.8% | — | — | 167 | 15,699 |

For the two algorithms sampling the same target, the ratio of **reported index changes per second** is

$$\frac{117/(162\cdot54026)}{38/(151\cdot48688)}\simeq2.59.$$

This includes the difference in time and attempted encounters. Multiplying by a second independent acceptance probability would require evidence about which trajectories carry the changes. The authors explicitly warn of reversals within a trajectory and insufficient history to estimate global-charge autocorrelation. If $\eta_i$ is the fraction converting counted events to accepted trajectories with different endpoint charge (at most one credit per trajectory), even the net-change ranking requires $\eta_2/\eta_1$ above about 0.387 when $\eta_1>0$. Neither fraction is supplied by the table.

## Even an exact net-change rate cannot rank the physics

Consider a symmetric reversible chain on $Q=-2,-1,0,1,2$ with uniform invariant law, probability $a$ each way on the two inner edges and $b$ each way on the two outer edges. Stay with the remaining probability. Take $a,b>0$ and fix $s=a+b<1/2$ so every choice is valid and aperiodic. The probability of a change per step is $4s/5$ for all such chains. Charge-reflection symmetry is exact.

For a centered function $f$ write $I_e$ for the sum of its entries to the left of edge $e$. Solving $(I-P)u=f$ on the path gives $u_i-u_{i+1}=I_e/p_e$ by summing the equations up to edge $e$. Therefore $\langle f,u\rangle_\pi=\sum_e I_e^2/(5p_e)$. The asymptotic variance relative to independent draws is $2\langle f,u\rangle_\pi/\operatorname{Var}_\pi f-1$. In particular,

$$R_{Q^2}=\frac{8/b+2/a}{7}-1,\qquad R_Q=\frac{8/b+18/a}{5}-1.$$

For $Q^2-2$ the edge sums are $2,1,-1,-2$. For $Q$ they are $-2,-3,-3,-2$. Either variance ratio can diverge at a fixed change rate. Minimizing with $a+b$ fixed gives $b/a=2$ for the susceptibility numerator and $b/a=2/3$ for charge. Even the **preferred distribution of moves** differs. This example disproves a general implication. It does not model the measured ensembles.

## Fixed topology as a different calculation

[JLQCD, Fig. 2](https://arxiv.org/pdf/hep-lat/0610011#page=4) reports about 5% overhead in Wilson products for the extra suppressing term, whereas monitoring and crossing work in a comparison run used roughly half or more. The two panels have different $(\beta,am)$, respectively $(2.35,0.110)$ and $(2.45,0.090)$. Their anticipated quadratic volume cost is a forecast. [Fukaya et al.](https://arxiv.org/pdf/hep-lat/0607020) motivate the heavy Wilson and twisted-mass ghost combination. It changes the gauge weight and suppresses near-zero modes.

The [JLQCD archive](https://www.jldg.org/ildg-data/JLQCD_RgOvrNF2config.html) identifies the released two-flavour $16^3\times32$ fields there as periodic, $Q=0$, $M_0=1.6$, $\mu=0.2$, ten poles with explicit low modes at $|H_W|\le0.108$. The 4D and 5D series implement the low-mode correction differently. Preserve series and trajectory identifiers. The fixed-sector samples alone cannot supply the distribution of the very charge that was fixed. [Borsányi et al., §§2–4](https://arxiv.org/pdf/1204.4089) used two-flavour overlap with two HEX steps at $12^3\times6$ and $16^3\times8$. They note significant sector dependence in scale setting and the line of constant physics in their volumes and call for larger volumes.

On many devices one can split independent chains or sectors instead of shrinking a single local volume. A changing-index run has irregular eigenvector work and event solves on its critical path. A fixed-sector calculation can require separate sectors and finite-volume or relative-weight information. Compare complete error propagation, including correlations and systematic effects, at the required lattice spacing and masses. The timings above are not GPU throughput predictions.
