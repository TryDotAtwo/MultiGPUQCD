# Which notion of scaling improves under a trivializing map?

[Review](README.md) · [Neural variables](neural-variables.md) · [Domain-wall example](field-transformed-hmc.md) · [Units of scaling](scaling-units.md)

[The original trivializing-map program](https://arxiv.org/abs/0907.5491) asks for a field transformation that cancels the interaction against its Jacobian. An approximate map can still be used with the properly transformed target in HMC. Two reduced models identify where seemingly positive results fail to answer the distributed cost question.

## Fixed physical range versus fixed stencil

[Albandea et al., Figs. 3–4 and Eq. (40)](https://arxiv.org/pdf/2302.08408#page=8) study two-dimensional scalar $\phi^4$ theory. A single coupling layer with fixed convolution width $3,5,7$ reduces magnetization autocorrelations, but the ratio relative to HMC appears to saturate. When the width grows roughly with the correlation length $\xi$ (5 at $L=16$, 11 at 40, 21 at 80), the fitted magnetization exponents change from $2.19(4)$ to $1.94(6)$ for $\tau=a\xi^z+b$. The authors caution against interpreting the fit errors as Gaussian and explicitly leave the overhead of automatic differentiation out of the cost argument. The leapfrog step was tuned to roughly 90% acceptance for both algorithms.

Even taking the fitted powers literally, the implied autocorrelation advantage grows only as $\xi^{0.25}$ asymptotically. It pays for a growing **relative** trajectory cost only if that growth is sufficiently slow. A direct dense convolution of width proportional to $\xi$ in two dimensions has work per output proportional to $\xi^2$ for fixed channel counts. This does not prove that all implementations are slower. Separable, multiscale or transform-based representations have different costs and their expressivity must be checked.

On a fixed-size local rectangle $\ell_x\times\ell_y$, one dense stencil of radius $r$ needs up to $(\ell_x+2r)(\ell_y+2r)-\ell_x\ell_y$ extra sites in a straightforward padded representation, before periodic reuse. If $r$ exceeds a neighbor extent, immediate-neighbor data alone do not cover the support. Holding the physical footprint fixed therefore changes the communication problem under refinement. Treating it as the same halo at every lattice spacing can reverse the estimated gain.

## Batch latency versus throughput at matched acceptance

[Chamness, Kovner and Orginos, Sec. on transformed HMC and Table I](https://arxiv.org/pdf/2611.35427#page=33) provide a particularly informative negative result for two-dimensional O(3) on Perlmutter A100s, using JAX and XLA. Both paths use a second-order minimum-norm MD integrator, unit-length trajectories, 500 discarded and 5,000 measured trajectories in the comparison. The direct run chooses the first tested step count reaching the desired acceptance in a preliminary run. The transformed counts were chosen more coarsely for high acceptance. Trajectory length was fixed. For magnetic susceptibility the two endpoints of [Table I](https://arxiv.org/pdf/2611.35427#page=37) are

| $L$ | MD steps direct / transformed | $\tau_{\rm int}$ direct / transformed | Timed batch ms direct / transformed | Published ratio of time times $\tau_{\rm int}$ |
|---|---:|---:|---:|---:|
| 14 | 3 / 8 | 11.75(31) / 1.195(94) | 7.00 / 1175 | 17.1(1.4) |
| 44 | 8 / 80 | 92.8(6.1) / 7.6(1.4) | 8.39 / 4134 | 40.2(8.1) |

* **Latency.** Direct HMC times 128 streams together. Transformed HMC times one stream. Both include measurement every trajectory. The ratio in the table compares the time to advance a chain when wrapped in those batches. Multiplying it by 128 would account for sample counts with those particular batches and uniform stream quality. It would still leave the transformed GPU underused.
* **Throughput.** [The separate saturation study](https://arxiv.org/pdf/2611.35427#page=36) removes measurements and compares the marginal time per stream-trajectory on the same A100. The preferred transformed batches drop from 64 through $L=32$ to 8 from $L=36$, as memory or performance limits appear. The transformed cost per independent sample is reported as $3.9\times10^3$ to $2.2\times10^4$ times the single-precision direct cost, or $1.8\times10^3$ to $10^4$ times the double-precision direct cost. These figures have a different denominator from the table.
* **Mechanism.** [The operation counts](https://arxiv.org/pdf/2611.35427#page=37) also penalize the transformed method. Changing the endpoint integrator lowers the reported trajectory and measurement operation count by only 7–37%, despite a large isolated saving, because repeated transformed forces dominate. This evidence argues against attributing the entire loss to underfilled batches.
* **Target.** [The authors' discretization caveat](https://arxiv.org/pdf/2611.35427#page=33) matters. The endpoint uses a 16-step implicit fourth-order map and quadrature of the divergence. Its log Jacobian differs from that of the discrete map by $O(h^4)$. Metropolis corrects to the implemented endpoint action. The stated fourth-order discrepancy with the intended measure remains. A cheaper eight-step force inside reversible volume-preserving MD has a different role and can affect acceptance without causing that discrepancy.

These are useful stress tests of proposed mechanisms. The interaction, dimensionality and cost of an untransformed update change in dynamical QCD. Neither the measured slowdowns nor the fitted powers should be transferred to the [domain-wall simulation](field-transformed-hmc.md).
