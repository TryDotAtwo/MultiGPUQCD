# What determines the cost of lattice QCD across GPUs and nodes?

[Evidence index](README.md) · [Measured comparisons](measured-comparisons.md) · [Software and source map](software-map.md) · [Research programme](programme.md)

**The strongest production evidence is for changing several dependent decisions together.** A representation can change the determinant factors, the solves inside a force, the useful machine partition and ultimately the number of accepted samples delivered. The largest published machine counts often come from another source altogether, concurrent independent measurements. The two findings coexist. Neither implies that an arbitrary solve can use the whole machine efficiently.

The literature answers three questions with different confidence. There are working distributed paths for many discretizations and measurements. There are credible within-study comparisons of complete trajectories, solves and groups of measurements. There is much less matched evidence for selecting among them on a new physical problem at fixed **final** uncertainty. That last gap matters most for a new library.

## 1. Where the calculation ends

For zero-density importance sampling, write the target schematically as

$$
\langle O\rangle=Z^{-1}\int [dU]\,e^{-S_g[U]}\prod_f\det D_f[U]\ O[U,D^{-1}].
$$

Flavor multiplicities, roots, boundary terms and corrections belong to the specified measure. $O$ may itself be an estimator, a vector of correlators entering a fit, or a derivative. A single fixed-field inversion has a much shorter contract. [Physics map](physics.md) and [production examples](four-flavor-dwf.md).

For a stationary chain define $\Gamma(k)$ as the lagged covariance of the measured vector, including source noise. For a smooth scalar target $F$ of its mean, with gradient $g$, summable covariances and a valid central limit approximation,

$$
\mathrm{Var}(\widehat F)\simeq
\frac{g^\top[\Gamma(0)+\sum_{k>0}(\Gamma(k)+\Gamma(k)^\top)]g}{n}.
$$

Thus the time for statistical standard error $\epsilon$ in a long serial campaign is approximately the amortized time per observation times the numerator divided by $\epsilon^2$, plus costs outside steady state. A different cadence changes both factors. Parallel groups require the actual completion schedule. Nonlinear fits with poor identification, long unobserved modes and fluctuating reweighting denominators can invalidate this approximation. Discretization, finite volume, excited states, model and solver bias require separate control. [Statistical assumptions](statistics-and-master-fields.md) · [reweighting](wilson-reweighting.md) · [rare sectors](rare-sectors.md).

A concrete illustration is [Alexandrou et al., Tables I–IV and Eq. 31](https://arxiv.org/pdf/2612.25310). On 1,418 HISQ fields at $64^3\times96$, clover valence quarks give a 140.6 MeV pion against a 128.2 MeV sea Goldstone pion. The mixed action is nonunitary at this spacing. The calculation uses 200 positions and 12 stochastic sources per field, time-diluted equal-time blocks and twelve inversions per complete sequential structure. Aligned jackknives give correlation 0.73245 between the two isospin inputs. Their positive cross term contributes to a propagated 23.1 MeV statistical error on the sigma term. The quoted 60–135 times more independent measurements follows from $(23.1/3)^2$ to $(23.1/2)^2$ at unchanged efficiency and correlation. Multiplying positions on the same fields by that factor has no such guarantee. Simultaneous fits are compatible with the ratio fits but cannot independently resolve the interaction signs. The paper credits QUDA and several European machines without a matched scaling experiment for this observable.

**A limit on what hardware can change.** For unbiased independent source draws conditional on a field, the variance of a field average over $m$ draws is $\mathrm{Var}_U E[Y|U]+E_U\mathrm{Var}(Y|U)/m$. The first term survives arbitrarily many draws. Shared noise changes the second term through covariance. For spectral inference, even exact finitely many Euclidean moments may permit distinct spectra with different target values. A fixed smearing width, a bound under positivity and a zero-width model extrapolation answer different questions. [One-end estimators](one-end-covariance.md) · [spectral certificates](spectral-certificates.md) · [thermal resolution](thermal-resolution.md) · [finite-volume limits](spectral-volume.md).

## 2. The same algebra creates work and removes it

For a block partition with invertible $A$, eliminating the first component of $D x=b$ gives

$$
S=D_{22}-D_{21}A^{-1}D_{12},\quad
Sx_2=b_2-D_{21}A^{-1}b_1,\quad
x_1=A^{-1}(b_1-D_{12}x_2),\quad
\det D=\det A\det S.
$$

This identity connects even–odd reduction, domain elimination and determinant splitting. The savings differ because $A^{-1}$ can be site-local, an entire block solve or dense along an extra dimension. An approximate inverse can precondition an outer iteration. Substituting it into a determinant identity without correction generally changes the measure. Parity must respect every wrap edge. A twist, open boundary or charge-conjugating identification can change the permitted map and the transport across the cut. [Domain HMC](domain-hmc.md) · [fifth dimension](fifth-dimension.md) · [twists](twist-reuse.md) · [C-star transport](cstar-placement.md).

| Physical workload | Main competing routes | What constrains the comparison |
|---|---|---|
| Light Wilson and clover propagators | Krylov with local Schwarz, deflation or adaptive multigrid, block and recycled spaces | Near-null components slow local iteration. A coarse space $P$ moves them to $RDP$. Setup, projection, coarse reductions and loss of parallel volume can dominate. Recheck the residual in the original equations including reconstruction. [Wilson MG](wilson-multigrid.md) · [coarse systems](coarse-square.md) |
| Staggered and HISQ sea or many masses | Improved links, one- and three-hop terms, shifted Krylov recurrences, aggregation and mass-specific solves | A common shifted space needs compatible systems and residuals. Mass-dependent terms or generic preconditioning can break the relation. Long hops change the halo. [HISQ](hisq-domain-wall.md) · [Naik masses](naik-mass.md) · [shift history](shift-history.md) |
| Domain-wall and overlap | Four- or five-dimensional formulations, low-mode projection, rational sign approximants, EOFA and Pauli–Villars preconditioning | Chiral accuracy, rational interval, fifth extent, storage and treatment of crossings constrain equivalence. A small inner residual need not certify a sign approximation. [Comparison](four-or-five.md) · [accuracy](overlap-accuracy.md) · [crossings](overlap-crossings.md) |
| Gauge evolution and fermion forces | Mass factorization, rational approximations, nested time scales, force gradients, domain decompositions | A positive factor $M$ represented by $\phi^\dagger M^{-1}\phi$ has derivative $-x^\dagger(\partial M)x$ for Hermitian $M$ and exact $x=M^{-1}\phi$. Inexact paths, history and rounding affect reversibility. Acceptance alone cannot certify stationarity. [HMC](hmc.md) · [RHMD](rhmd.md) · [replay](trajectory-reproduction.md) |
| Hadronic matrix elements and multi-particle spectra | Point, sequential and stochastic solves, LapH, dilution, sparse grids, alternative Wick contractions | Source and sink projections determine which sums survive. LapH moves cost into eigenvectors, perambulators and dense contractions. Changing the interpolator changes overlap and the fit range. [Distillation](distillation.md) · [nuclear contractions](nuclear-contractions.md) · [quantization](quantization-software.md) |
| QED, magnetic fields, weak amplitudes, HVP and parton structure | Perturbative insertions, direct backgrounds, shared propagators, low modes and corrected approximations | Boundary and zero-mode prescriptions, disconnected terms, renormalization, tails and matching are parts of the result. [QED](qed-cost.md) · [magnetic lines](magnetic-lines.md) · [weak decays](rare-weak.md) · [HVP](hvp-combination.md) · [partons](parton-machines.md) |

For invertible $D$, $\|x-\hat x\|\leq\|D^{-1}\|\|b-D\hat x\|$. Conditioning and the observable determine how informative the bound is. Normal equations square the two-norm condition number. Recursive residuals, heavy-quark norms and true residuals can disagree. Mixed precision with reliable updates is established in production, while its safe range depends on the system and accumulation. [Residual definitions](qphix-residuals.md) · [precision and reductions](precision-and-reductions.md) · [CG excursions](cg-excursions.md).

## 3. From a lattice operator to a machine limit

For a rectangular local volume $V=\prod_\mu l_\mu$, a face stencil exchanging depth $d_\mu$ with both neighbors in each partitioned direction sends $2V\sum_\mu d_\mu s_\mu/l_\mu$ bytes for per-site payload $s_\mu$ under direct, distinct face packing. Local work scales with $V$. This explains pressure at small local extent. Corners, short axes, collapsed neighbors, projected spinors, staged forwarding, replicated links and factored paths all change the expression. It measures sent payload, excluding headers and device packing traffic. [Halo accounting](halo-bytes.md) · [staple support](staple-support.md) · [short axes](grid-short-axis.md).

For fixed work, necessary time bounds include the dependency path, operations divided by achievable peak capacity, required memory bytes divided by bandwidth and bytes crossing each network cut divided by its directional capacity. Overlapping resources justify taking a maximum as a lower bound. Summing requires evidence of serialization. Congestion, launch gaps, reductions and capacity-driven spills explain why a bound can be loose. A predicted traffic figure is only a bound for the representations over which it has been established. [Mapping evidence](mapping-evidence.md) · [buffer lifetime](halo-lifetime.md) · [placement](placement.md).

This also explains the historical transition from [dedicated meshes](dedicated-machines.md) and [QPACE](qpace.md) to [vector co-design](fugaku.md), [GPU clusters](machine-crosswalk.md) and [alternative accelerators](spin-accelerators.md). Fine-grid stencils often move little arithmetic per byte. Reusing links over sources or turning a coarse block into dense algebra changes the balance. Padding, registers, reduction length and batches determine useful work. A tile, die, package, rank and node need separate accounting. [Matrix engines](matrix-engines.md) · [portable shapes](shape-portability.md) · [China ports](china-ports.md) · [FPGA](fpga.md).

### Comparisons that reverse a conclusion

| Controlled comparison | Observation | Scope of inference |
|---|---|---|
| [Summit clover](https://arxiv.org/pdf/1904.09725#page=15), $64^3\times128$, 128 V100s | 1,878 to 439 seconds per trajectory | Multigrid, factorization, guesses and integration changed together. The roughly 4.28 ratio belongs to the package. [Revision history](chroma-ecp.md) |
| [Summit 96I](summit-96i.md), CG and EOFA(2), 128 to 1,024 nodes | About 19,200 to 2,800 seconds, about 683 to 796 node-hours | The quicker dependent step consumes more resources. The source bars cannot settle small differences in effective samples. |
| [G-parity 40ID](kaon-campaign.md), Perlmutter | 4.36 to 1.12 hours at 32 nodes, then 1.61 at 16 with the changed treatment | The real representation and determinant treatment alter the useful group size. The 16-node case costs about 25.8 node-hours against the original 139.5. |
| [SIMULATeQCD](https://arxiv.org/pdf/2306.01098#page=13), FP32 one-RHS HISQ | At 256 workers Perlmutter leads Frontier about 30% to 21% for fixed $96^4$ relative to four workers. Frontier leads about 93% to 41% for fixed local $32^4$ relative to a node. | Different work and references reverse the ranking. The two machines also count workers differently. [Definitions](scaling-units.md) |
| [JUWELS coarse solve](https://arxiv.org/pdf/2205.09104#page=19), CPU | Pipelining reduces reduction wait from 0.330 to 0.0896 seconds while the solve grows from 2.00 to 2.18 seconds. | The matvec including communication grows. The attribution to contention remains conditional. |
| [El Capitan scattering](https://arxiv.org/pdf/2510.26313#page=5) | Individual subtasks studied on 6–128 nodes, eight-node groups used concurrently up to 10,752 nodes | The largest allocation measures campaign breadth. [Sierra](campaign-groups.md) likewise used small groups. Neither number establishes a single solve at that width. |

The last comparison has a simple explanation. For $M$ identical independent tasks, $P$ workers and width $w$, ideal makespan is $\lceil M/\lfloor P/w\rfloor\rceil t_w$. Shared files, setup, queueing and communication can invalidate independence. Consecutive Markov updates have an additional dependency. [QIO and ILDG](ildg-messages.md), [parallel HDF5](qdp-hdf5.md), [METAQ](task-states.md), [checkpoint behavior](grid-replay.md) and [energy accounting](energy-work.md) set different system boundaries. A projected ensemble rate and a measured concurrent rate deserve separate labels, as the [MILC case](milc-campaign.md) demonstrates.

## 4. What is automatic in existing software?

The [source map](software-map.md) ties each family to interfaces and revisions. Four levels of automation recur.

1. **Expressions and mathematical transformations.** [QIRAL](qiral.md) exposes algebraic rewrites. [HILA](hila-communication.md), [QDP-JIT](qdp-jit.md) and [Grid](grid-padded.md) expose data-parallel operations and communication with different restrictions. A generated kernel inherits a choice of operator and algebra.
2. **Solvers and evolution.** Chroma, MILC, CPS, tmLQCD and openQxD delegate different subsets to [QUDA](quda-interfaces.md). [Native openQCD](openqcd-and-tuning.md), [BQCD](bqcd.md), [HiRep](hirep.md), [JuliaQCD](julia-wilson.md) and [NISSA](nissa.md) expose alternative boundaries between algorithm, grid selection and backend. A documented action does not guarantee the same distributed path for its force and its measurement.
3. **Experiments inside a run.** [QUDA policies](quda-policy-state.md), [cache semantics](quda-cache.md), [GPT](gpt-cache.md) and [solver search](adaptation-evidence.md) vary in which alternatives reach timing, which failures are retained and what is reused. Optimizing a measured subroutine with a Bayesian model leaves a separate decision about the value of another trial over the remaining workload.
4. **Consumers.** [Redstar](redstar.md), [contraction generators](contraction-code.md), [Qlattice](qlat-shifts.md) and [LapH](distillation-code.md) expose different tensor orderings, shifts and reuse. Reordering a contraction after its inputs exist cannot remove an unnecessary propagator already computed.

A representative quantitative limit comes from the [ten-mass MILC study](https://arxiv.org/pdf/2212.12559#page=9). Extra setup of 39,000 in the reported units against 300 saved per propagator implies nominal equality at 130 compatible uses. [The 144 HVP sources](milc-hvp-scope.md) have different masses, precision and deflation. The apparent crossover cannot decide that production choice. Reuse depends on what survives unchanged.

## 5. Where the physical problem changes the verdict

**Sampling and slow modes.** [Replica methods](topology-and-replicas.md), [defect flows](defect-cost.md), [multilevel estimators](multilevel-measurements.md) and [master fields](statistics-and-master-fields.md) move effort between transitions, local conditional samples and translation averages. A charge that changes more often is useful evidence about motion. It leaves open the variance of an observable with reweighting, residual determinant factors and correlated work. [Gauge metrics](riemannian-hmc.md), [Fourier methods](fourier-hmc.md), [momentum refresh](refresh-order.md) and [longer trajectories](trajectory-length.md) likewise require a stationary target and an observable-specific comparison.

**Learned and transformed measures.** [Direct proposals](direct-flow.md), [missing modes](missing-modes.md), [learned forces](learned-md.md), [controls](flow-variance.md), [preconditioners](learned-setup.md) and [population sampling](transport-population.md) address different terms in the cost. An exact correction may preserve the target while leaving a very small effective sample. Training, refresh, overlap, Jacobians and communication matter. Results on [plaquette reductions](integrating-plaquettes.md), [reduced models](schwinger-cg.md) and [diffusion](diffusion-cost.md) establish mechanisms within their domains. Available evidence does not transfer their speed factors to four-dimensional dynamical QCD.

**Density and real time.** At real chemical potential a complex weight can destroy a positive sampling interpretation. If a mean phase decays as $\exp(-V\Delta f/T)$ with order-one variance, direct independent phase sampling at fixed relative error costs order $\exp(2V\Delta f/T)$. This conditional statement concerns that estimator. [Taylor derivatives](taylor-series.md), [imaginary chemical potential](imaginary-hisq.md), [canonical projection](fugacity-phase.md), [complex Langevin](complex-langevin.md) and [tensor methods](strong-coupling-tensors.md) replace it with other convergence, cancellation, drift or truncation questions. [Classical real-time evolution](glasma-dynamics.md) and [Euclidean rate inference](sphaleron-rate.md) also have different physical targets.

**Conflicting evidence.** [Vacuum and hadronic rapidity evolution](tmd-vacuum.md) illustrate the need to follow citations in both directions. One common source discusses a linear input and a constant evolution kernel under additional assumptions. Fine quenched vacuum ratios and dynamical hadron results still disagree over part of the measured range. [Joint fits](tmd-joint.md) reuse lattice points. [Spectral regularization](spectral-regularization.md) and [truncation](spectral-truncation.md) document differences between equations and implementations. These distinctions survive perfect machine timing.

## 6. Scope and stopping point

The [search and comparison criteria](README.md#how-to-interpret-the-evidence) combine reviews, conference material, backward references, later applications, documentation and source inspection. At [the evidence snapshot](https://github.com/TryDotAtwo/MultiGPUQCD/tree/85a2739d554b67e45d4d273deb9b424ff120c6b5/review), the main index contains 489 entries before the supplementary section. Inline links there yield 1,393 distinct arXiv identifiers after collapsing versions and 146 GitHub repositories with links containing a full revision in a blob, tree or commit path. These are navigation counts including adjacent work. They cannot count independent calculations, verify reproduction or establish search recall. Twelve supplementary entries are separate from those counts.

This is a critical scoping review. There is no complete registry of negative runs, private code, unpublished machine settings or common benchmark across all methods. No new runs underpin the comparisons. The strongest unresolved choices depend on matched data about reuse, covariance, participation and interference. Further unmatched kernel records cannot resolve those choices. The [ranked programme](programme.md) states what evidence would change each conclusion. No absence in this corpus establishes novelty.
