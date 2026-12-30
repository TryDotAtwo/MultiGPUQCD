# What MultiGPUQCD should derive from a calculation

[Evidence by topic](README.md) · [Physics](physics.md) · [End-to-end measurements](scaling-units.md) · [Value of more information](decision-value.md)

**Proposed library design from the review.** Given a physical calculation, identify the transformations that preserve its result, derive their data movement and numerical obligations, and choose an execution plan for the remaining work on the available machines. For example, computing a response on saved gauge fields can call for ordinary solves with new sources, perturbed solves, or both. A new kernel for each name of an action would miss this choice. This page describes capabilities to design and evidence for them. It makes no claim of an implemented or benchmarked MultiGPUQCD runtime.

## Start at the requested result

| The caller specifies or supplies | Infer where the information permits | Decisions for the library |
|---|---|---|
| **Physical quantity.** Action, flavours, ensemble or target measure, masses, boundary maps, insertions, momenta, renormalization, observable and uncertainty target | Which variables are integrated, which fields are fixed, which terms and sample correlations contribute, which symmetries survive the sources and boundary conditions | Order equivalent operations. Offer alternative estimators, source sets or transition algorithms only within the declared scientific freedom |
| **Mathematics.** Link paths, local matrices, index spaces, tensor expressions, sums, inverses, distributions and update rules | Support, adjoints, block structure, invariant subspaces, actual ranks, locality, phase and sign relations, parameter dependencies, force and reconstruction maps | Factor or fuse, choose variables, basis, solver, preconditioner, precision by operation, contraction order, retained intermediates and correction |
| **Data and future uses.** Field versions, measured spectra and residuals if available, source or noise labels, independent jobs, update or invalidation events | Which results are identical, which are useful guesses, which changes invalidate a basis, value or error estimate, how much dependent work remains | Share or replicate, block or stream, reuse or refresh, allocate measurements and decide whether extra information pays |
| **Available system.** Participating devices and ranks, supported operations and formats, live memory, interconnect and storage | Feasible placements, communication routes and contention, actual precision and collective support, local shapes, concurrent live buffers and spill risks | Choose storage, instruction shapes, threads and subgroups, blocks, streams, data and task partitions, topology mapping, communication and I/O together |

Missing physics is not a tuning parameter. For example, a gauge file alone does not identify the disconnected pieces of a requested current correlator or permit a change of sea masses. An opaque operator can still supply a generic apply routine. Unproved shortcuts that need its structure remain unavailable. An unresolved requirement that changes the scientific answer must be surfaced.

## Keep three descriptions connected

1. **The calculation.** A typed expression with ordered state changes. Indices carry their domains, locations, bases and transformations, including colour at each end of a link. Specify where an operation is complex linear, real linear, conjugate linear or nonlinear. Boundary wraps carry the physical action on these indices. Random draws, field updates, accept/reject and checkpoint state have explicit identities. A sample, a tensor expectation and a distribution are different outputs.
2. **The mathematical alternatives.** Each transformation records its domain and how to recover the requested output. Retain exact identities separately from approximations with a bound, estimators with an expectation and covariance argument, and transitions with an invariant-measure argument. Track rounding and stopping separately. A candidate with an unverified condition can be investigated but cannot enter production as if the condition held.
3. **The execution.** Map terms to kernels or library calls, assign layouts and ownership at each edge, then account for conversion, synchronization, lifetime and storage. Use dependencies in both directions. A memory limit can favor a different estimator or basis. A choice of basis can eliminate a communication dimension. A slow interconnect can make replication cheaper than strong scaling.

A backend should expose what it actually consumes, produces and retains, including hidden global state, workspace, in-place writes, supported adjoints and the scope of a reported residual. This permits a specialized library, a generated implementation and a simpler general route to compete on the same job. Unsupported cases must remain explicit. An implemented fallback must meet the same endpoint and fit the available resources.

## Operations the design has to support

| A recurring decision | What changes the choice | Evidence or counterexample |
|---|---|---|
| Partition a field, replicate it for independent sources, or split both ways | Coupling and collective depth, setup per group, tail jobs, capacity, shared I/O and simultaneous progress | [Strong scaling and LapH](scaling-units.md), [four-node groups](campaign-groups.md) |
| Change variables or solve on fewer components | Invertible pivots, source and reconstruction, phases at wraps, floating-point error amplification, derivative of every changed block | [QIRAL](qiral.md), [external fields](field-response.md), [residuals](slinc-bridge.md) |
| Communicate projected values, raw fields, accumulated contributions or extra layers | Rank of the maps across a cut, repeated inputs, path ordering, location of known links and availability of overlap | [Cut rank](halo-rank.md), [staples](staple-support.md), [coarse assembly](direct-gram.md) |
| Choose an index to make dense, a basis to store, or an intermediate to recompute | True dimensions, rank dependence, number of usable right hand sides, live storage, memory transactions and reductions | [Matrix instructions](matrix-engines.md), [moment directions](moment-directions.md), [contractions](contraction-planning.md) |
| Retain a result or only a reusable space | Which field, twist, charge, precision, boundary or configuration changed, and whether the consumer actually uses the stored data | [Valence twists](twist-reuse.md), [charged links](openqxd-charge.md), [HVP cost](milc-hvp-scope.md) |
| Reorder trajectories, measurements or random draws | Required transition, autocorrelation, covariance, coupling of noise between terms and requested reproducibility | [Rank agreement](rank-acceptance.md), [photon draws](photon-draw.md), [trace estimates](trace-estimation.md), [reproducibility](quda-reproducible.md) |

## Worked decisions

* **A family of matrices.** [Discover the symmetry](symmetry-discovery.md) from the coefficient matrices, including boundary terms. Then [count solves](symmetry-solves.md) from the whole request, not the operator dimension alone. For stochastic traces an allowed [change of frame](source-frames.md) can change variance even at fixed inversion count. The [kaon campaign](kaon-campaign.md) illustrates how the same symmetry changes both the evolution algorithm and the measurement schedule.
* **A differentiable action.** [Compare the path, solver and compiler levels](action-compiler.md). Transposing a communication map may permit aggregation on the sender. A locally fused forward computation can also add a stage to the reverse pass. Choose a schedule using both.

## How a choice should be made

**Generate before ranking.** Start with the stated operations and their properties. Generate possible factorizations and schedules from those properties and backend capabilities. Device names, published benchmark dimensions and membership in a popular family supply no mathematical exclusion rule. Keep scientifically distinct calculations distinct. Merge equivalent derivations only when their relevant future choices agree. Track omitted or unexplored possibilities. A winner among explored plans has no general optimality guarantee.

**Use the application objective.** For a supplied list of solves, minimize time to all required results satisfying their tolerances, including setup, transfers, checking and any recovery. For a sampled observable, count time to its requested uncertainty with controlled bias, including correlations, invalid draws and expensive corrections. If the distribution or error model is unknown, make a conditional comparison. Do not silently replace this target by accepted steps, aggregate floating-point rate or mean kernel latency.

**Learn twice.** During research, pursue structural uncertainties that could change the feasible set or the main cost of a real workload. At runtime, use observations for the current action, data, partition and implementation to compare acting now with spending more to learn. Both comparisons use the [remaining-work calculation](decision-value.md) with adverse outcomes, possible invalidation, compilation, coordination and resource use. A new probe must have a way to change the decision and positive expected net value. With weak evidence report break-even conditions, retain a feasible general choice and learn from required work. An old winning schedule is evidence for a candidate, never a reason to erase competitors.

**Return an intelligible result.** Alongside the observable or state, expose the actual transformations and fallback, the attained error evidence, what was reused, work and memory per participating device, transport and end-to-end time to the extent observed. Distinguish measured counters from inferred traffic and unavailable data. Examples of why this matters include [counter coverage](grid-counters.md), [a workflow score](n10-score.md) and [force workspace reuse](cps-eofa-force.md).

## Which part is worth establishing first?

The shared interface between the physics expression, valid alternatives and their cost has high leverage. Decisions about communication and reuse can change the algorithm itself. A per-kernel selector cannot recover a source grouping, a contraction order or a basis that was never generated. Conversely a general symbolic optimizer with no way to call a proven distributed solver would sacrifice the most useful existing implementation evidence.

A useful research test is whether **the same rules** can derive the changed right hand side and reconstruction of a perturbed solve, the communication of a factored operator, the lifetime of a stochastic correction and the ordering constraints of a Markov update. Each tests a different limit of the representation. A method that handles only fixed linear stencils can still serve as one backend. The open question is how much can be inferred and optimized at acceptable cost across these boundaries. The review establishes pieces and necessary conditions, not novelty of the combination or a performance advantage.
