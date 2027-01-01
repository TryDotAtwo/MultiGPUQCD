# Lattice QCD across GPUs and nodes

This is a critical scoping review of calculations with lattice gauge fields. The unit of comparison is a claim about a specified operation under specified physical, numerical and machine conditions. All timings are literature results unless explicitly marked as derivations. No software mentioned here has been benchmarked by this review.

## Main conclusions

Read the [comparative synthesis](synthesis.md) for the mathematics, production comparisons, conflicting evidence and limits of coverage. The [ranked research programme](programme.md) connects the findings to five hypotheses and the evidence that would change their priority.

## From literature to comparative analysis

The literature collection closes with the [indexed corpus](https://github.com/TryDotAtwo/MultiGPUQCD/tree/85a2739d554b67e45d4d273deb9b424ff120c6b5/review) and the targeted additions linked here. The remaining limitations concern matched evidence. Published measurements rarely hold the estimator, accepted error, machine participation, setup reuse and simultaneous traffic fixed together. Code inspection resolves reachability but cannot recover missing timing or uncertainty records.

[Many sources from the physics request to the matrix instruction](analysis-many-sources.md) compares the strongest available controls for batching, block Krylov methods and dense operations. It gives a necessary rank bound for simultaneous residual targets and identifies when source compression cannot help.

[Finite density and critical phenomena](analysis-density.md) compares derivative schedules, noise contracts, reduced spectra, canonical and real-axis methods, continuation limits, complex Langevin, strong-coupling tensors and weak-coupling pairing.

[Thermal rates, HVP and spectral information](analysis-spectral-targets.md) compares exact reductions, conditional spectral bounds, real-time simulations and inference limits, from spatial ownership to final uncertainties.

[Learning at fixed physical targets](analysis-learning.md) compares corrected measurements, changes of sampling law and inverse setup, including analytic alternatives and failures of coverage.

[Slow modes and sector information](analysis-dynamics.md) distinguishes rare events, trapped chains and measurement loss, then compares trajectory, metric and refresh choices.

## Reassessing the design hypotheses

The programme above is provisional. [Exact contraction demands](design-observable-bound.md) show when adaptive queries cannot eliminate solves. [LapH archive reuse](design-projected-reuse.md) follows the actual source signs, projections, record layout and batch boundaries that determine whether the mathematical saving reaches execution.

[Joint precision requirements](design-joint-precision.md) reconstruct a two-observable comparison from measured charm loops and derive when a mixture of estimators can outperform either uniform choice. The mixture is a conditional prediction.

[Markov-time allocation](design-chain-allocation.md) derives how field assignment changes the variance of a mixture. [Adaptive transitions and clock-time sampling](design-transition-selection.md) distinguish changes to the measured sequence, the transition law and its distributed execution.

[Hierarchy reuse](design-hierarchy-reuse.md) traces an unreachable basis reduction branch in ETMC DDalphaAMG, derives exact update conditions and distinguishes stale projections from stale subspaces.

[Time-resolved communication limits](design-timed-cut.md) derive an exact single-cut criterion with release times and deadlines and separate it from QUDA and Grid execution dependencies.

[Delivery through intermediate nodes](design-relay-capacity.md) extends the communication analysis to several routes, staged production, finite relay memory and a common deadline. It traces the actual Grid placement and QUDA buffer constraints.

## Reading routes

Start with [matched measurements](measured-comparisons.md) or [the software map](software-map.md). Identify [the physics](physics.md), [the scaling unit](scaling-units.md) and [the path to a distributed launch](execution-paths.md). For a simulation campaign connect [trajectory correctness](trajectory-code.md), [statistical error](statistics-and-master-fields.md) and [scheduling](campaign-groups.md).

The [evidence conventions](#how-to-interpret-the-evidence) distinguish measurements, source inspection and interpretation. Some technical notes also derive bounds or discuss hypothetical cases. The [project proposals and exploratory appendices](#supplementary-analysis-and-proposals) are separate from the published findings.

1. [Starting points](#starting-points)
2. [Measured campaigns and scaling limits](#measured-campaigns-and-scaling-limits)
3. [Production ensembles and measurements](#production-ensembles-and-measurements)
4. [Software and portable implementations](#software-and-portable-implementations)
5. [Communication and placement](#communication-and-placement)
6. [Execution policies and local kernels](#execution-policies-and-local-kernels)
7. [Solvers and multigrid](#solvers-and-multigrid)
8. [Overlap and domain walls](#overlap-and-domain-walls)
9. [Twists and coarse operators](#twists-and-coarse-operators)
10. [Stencil alternatives and analytic bounds](#stencil-alternatives-and-analytic-bounds)
11. [Evolution and forces](#evolution-and-forces)
12. [Clover formulations and external fields](#clover-formulations-and-external-fields)
13. [Determinant corrections and spectral tests](#determinant-corrections-and-spectral-tests)
14. [Sampling rare sectors and topology](#sampling-rare-sectors-and-topology)
15. [Flow and differentiated observables](#flow-and-differentiated-observables)
16. [Measurements and stochastic estimation](#measurements-and-stochastic-estimation)
17. [Contractions and spectroscopy](#contractions-and-spectroscopy)
18. [Vacuum polarization and spectral reconstruction](#vacuum-polarization-and-spectral-reconstruction)
19. [Gauge fixing and electromagnetism](#gauge-fixing-and-electromagnetism)
20. [Storage and campaign scheduling](#storage-and-campaign-scheduling)
21. [Reliability and energy](#reliability-and-energy)
22. [Density derivatives](#density-derivatives)
23. [Canonical and imaginary chemical potentials](#canonical-and-imaginary-chemical-potentials)
24. [Real density and criticality](#real-density-and-criticality)
25. [Complex Langevin and finite volume pairing](#complex-langevin-and-finite-volume-pairing)
26. [Thermal rates and real time](#thermal-rates-and-real-time)
27. [Learned estimators and local controls](#learned-estimators-and-local-controls)
28. [Transformed dynamics and defect flows](#transformed-dynamics-and-defect-flows)
29. [Learned actions and sector proposals](#learned-actions-and-sector-proposals)
30. [Learned solvers and inverse approximations](#learned-solvers-and-inverse-approximations)
31. [Plaquette variables and local refinement](#plaquette-variables-and-local-refinement)
32. [Diffusion and population sampling](#diffusion-and-population-sampling)
33. [Fourier dynamics and momentum refresh](#fourier-dynamics-and-momentum-refresh)
34. [Gauge metrics and coordinates](#gauge-metrics-and-coordinates)
35. [Extended trajectories and measurements](#extended-trajectories-and-measurements)
36. [Supplementary analysis and proposals](#supplementary-analysis-and-proposals)

### Starting points

* [What changed the cost of a lattice calculation?](measured-comparisons.md) Matches trajectory, application, allocation and throughput results to their physical denominator.
* [Where the choice is made in lattice software](software-map.md) Compares applications, solvers, generators, contractions and workflows by the decisions they expose.
* [What does “scales” mean?](scaling-units.md) Worked strong, weak and campaign comparisons, including a change of ranking and the effect of the reference allocation.
* [From a lattice operator to a distributed launch](execution-paths.md) Call sites, control flow, eligibility, tuning and measurement boundaries in QUDA, Grid and SIMULATeQCD.
* [Which physical problem is being solved?](physics.md) Actions, symmetries, boundary conditions, thermal and precision observables, and the meaning of an accuracy claim.
* [How the main paths diverged](history.md) Original multi-GPU experiments, adverse results and how later work followed them.
* [From device time to an error bar](statistics-and-master-fields.md) Statistical and numerical stability, covariance windows, fixed topology and the volume needed for a master field.

### Measured campaigns and scaling limits

* [Following a machine overview back to its workloads](machine-crosswalk.md) Separates offload, node scaling, baseline choice and energy across four systems.
* [The APE and QCDSP/QCDOC families](dedicated-machines.md) Separate design simulations, pipeline occupancy, solver measurements, superlinear scaling and changing RHMC samples.
* [From PetaQCD through four QPACE generations](qpace.md) Trace a fivefold claim to Stampede, compare equal-device times, and follow reversals in storage precision and scale.
* [From allocations to time per trajectory](resources-and-use.md) Compare EuroHPC, Aurora and Fugaku records. Reconstruct the two factors of ten in a review of physical-point tmLQCD.
* [Commodity clusters and cloud measurements](commodity-clusters.md) Direct links, variable EC2 placement, participating GPU subsets and incompatible L-CSC power figures.
* [A MILC campaign](milc-campaign.md) Build identity, simulation mode, process grids and a reversal under a change of rank placement.
* [MILC, serial copies and a resident matrix loop](milc-proxies.md) Compare SPEC and SU3_Bench, including distinct timer boundaries, transfer penalties, memory accounting and simulation.
* [What is timed in the JUPITER Chroma benchmark?](jupiter-hmc.md) Reconstruct the 3+1 warm-up, 24 multishift calls per update, 264 shift checks and live vector storage.
* [The 2048-GPU JUWELS measurements](jupiter-scale.md) Geometry, reference records, a large per-site cost jump and the difference between generated and recorded solver targets.
* [One clover trajectory from Titan to NVL72](chroma-ecp.md) Changes to the determinant split and integrator, dated measurements, active and reserved devices and changing ECP score definitions.
* [NERSC-10 timers and correctness](n10-score.md) A save outside the timer reverses the sign of I/O in the score. The patched 3G1F loop, trajectory extrapolation and an AWK false pass.
* [Fugaku and QWS](fugaku.md) Issue scheduling, small collectives, rank placement and an audit of the 102 PFLOP/s convention and stopping counters.
* [Fugaku project records for inclusive decays](inclusive-fugaku.md) Three project allocations, one reported process layout and conflicting time extents and thread counts.
* [Neff scaling and the Schur convention](domain-wall-scaling.md) Separate a physical approximation from a variable change, derive a test for independent layers and bound the condition-number search.
* [Reconstructing Grid comparisons](grid-records.md) 28 archived records, matched geometries, policy reversals, units and the free-propagator check.
* [Aurora domain walls from one node to 512](aurora-grid.md) Reconstructs per-node weak scaling and the cost hidden by moving the baseline from one node to two.
* [Automatic schedules from Sunway to DCUs](sunway.md) A manual win over genetic scheduling, later virtual-machine gains, sender identification and a reversal between QCD modules.
* [Distillation on Hygon DCUs](chromaxx-dcu.md) ChromaXX from registration to binary output, eight-card weak scaling and an unrelated 1,024-card validation.
* [Chinese accelerator deployment](china-ports.md) From early ROCm functionality to cross-node OpenChiral timings, mixed-action measurements and limitations of DCU and Sunway support.
* [PyQCU and QUDA on NVIDIA and Hygon machines](pyqcu-evidence.md) Trace-off medians, negative scaling, multi-node results on corrected software and the role of independent residuals.
* [Wilson and smearing in programmable logic](fpga.md) Trace the gap between arithmetic estimates, local routing, placement failures and measured FPGA rates.
* [What is in an accelerator HPCG result?](hpcg-fpga.md) Read a neighbouring benchmark's initialization, smoothing, halo and timing paths before transferring a claim.
* [Spin models and tensor-network accelerators](spin-accelerators.md) Successive TPU and V100 baselines, a unit discrepancy in an FPGA comparison and fixed and growing spin slabs on up to 64 GPUs.

### Production ensembles and measurements

* [96I on Summit](summit-96i.md) Compare trajectory costs, occupancy and restart evidence across successive reports.
* [Four-flavor domain walls and decay constants](four-flavor-dwf.md) Tie a campaign-wide Perlmutter estimate to a physical observable, ensemble dependence and the public fit code.
* [One CPS trajectory](cps-integrator.md) Derive the embedded step count, force work and resident field requirements from a public input.
* [EOFA force buffers](cps-eofa-force.md) Trace a left solution overwritten by a right source and show why reversibility can miss the changed force.
* [Electric charge fluctuations](wb-charge.md) Connect discretization effects to source work, continuum checks and finite-volume controls.
* [SIMULATeQCD campaigns](simulate-production.md) Separate RHMC scaling from dynamical static potentials and quenched magnetic measurements.
* [The thermal equation of state](thermal-eos.md) Which HISQ and stout discrepancies remained after extrapolation, what adding charm changes and what Wilson flow revealed about the equation of motion.
* [The strong coupling from step scaling, decoupling and static energy](running-coupling.md) A shared low-energy scale, the ALPHA campaign cost, twisted Yang–Mills flow, four-flavour QEX and reanalysis of HISQ fields.
* [Finite-volume evolution of operators](operator-running.md) Shared gauge ensembles, scheme-dependent denominators, matrix running and the distinct work of an MPI perturbative code.
* [Moving-frame thermodynamics to 165 GeV](shifted-eos.md) Follow a changed temporal boundary through mass integration, the 130 million core-hour account, statistics allocation and the continuum pressure.
* [Thermal spectroscopy on anisotropic lattices](fastsum.md) Distinguish changes of solver, instruction set, pion mass and temporal resolution in FASTSUM and inspect the truncated cold-correlator controls.
* [Do the Wilson lines imply screening?](static-screening.md) Raw and vacuum-subtracted correlators on the same ensembles can give opposite answers. An exact two-dimensional counterexample tests the inference.
* [Magnetic insertions](magnetic-lines.md) Reuse ordered products or contract all separations by transforms while retaining temporal winding.
* [HISQ solver reuse and HVP](milc-hvp-scope.md) Derive two multigrid crossovers and distinguish propagator tasks from wall sources and eigenpairs.
* [Kaon kinematics and a change in resource cost](kaon-campaign.md) Separate periodic and G-parity calculations, trajectory time and node-hours, and the split-grid measurement stage.
* [Neutral-kaon mixing and the split in the bag parameters](kaon-mixing.md) The same hadronic data, competing intermediate schemes, a revised anomalous dimension and overlapping ensembles change the interpretation of the disagreement.
* [Rare decays and neutral-kaon mixing](rare-weak.md) Compare error reduction before fitting, evidence for the sign of a form factor, reuse across observables and a missing counterterm calculation.
* [Long-distance neutral charm mixing](charm-mixing.md) Counted kaon propagators, proposed charm contractions and the ordered limits in a spectral calculation.
* [Heavy quarks with an initial time](heavy-evolution.md) FASTNRQCD, Chroma and thermal B mesons. Separate source parallelism, wall identity, gauge copies and time dependence.
* [Heavy-meson form factors](heavy-recoil.md) Recoil and mass coverage across three actions, disputed continuum fits for scalar currents and two overlapping blinded programs.
* [Inclusive charm widths and moments](inclusive-charm.md) Matched flavor coefficients, disconnected diagrams, finite-volume evidence, Chebyshev bounds and released bootstrap samples.
* [Inclusive bottom decay from four-point functions](inclusive-bottom.md) Source placement and signal loss, changing heavy masses, static interpolation and the uncertainties on the CKM element.
* [Currents with a two-hadron final state](multihadron-decays.md) Two opposing factors of two in a radiative transition, partial-wave mixing and the dipion mass dependence of a weak decay.

### Software and portable implementations

* [Native openQCD, openQxD and tmLQCD](openqcd-and-tuning.md) Solver port versus dynamical use, Bayesian optimization, and a trace of the residual check from CUDA to the log parser.
* [Qlua in the stack and in proton structure](qlua.md) Layout callbacks, solver return values and shared correlators in two distinct measurements.
* [From Python to a distributed HMC step](quda-interfaces.md) Lyncs profiles, MPI versus Dask, collective energies and acceptance, and which PyQUDA grid policy actually runs.
* [BQCD through the r399 branch](bqcd.md) Identify actual HMC solver calls, absolute and relative stopping, and CPU scaling from Blue Gene/P to XC40.
* [NISSA and OpenStaPLE](nissa.md) Separate an early two-GPU comparison, Blue Gene/Q trajectories, later twisted-clover dispatch and production for the chiral line.
* [Kokkos and OpenMP](portable-kernels.md) Team coverage, effective bandwidth, compiler behavior and the transfer limits of miniature applications.
* [SYCL and representation](sycl-and-representation.md) Changing the data representation changes backend comparisons. Separate experimental ports from defaults.
* [Accelerator ports](accelerator-ports.md) AMD, Intel and other runtime paths, with a study of what an HMC comparison includes.
* [HiRep](hirep.md) Representation dependence, inter-group links and conflicting updates at face intersections.
* [HILA Wilson hop](hila-wilson.md) Directional support and an analytic counterexample at two source revisions, with the limits of attribution.
* [HILA transport](hila-communication.md) MPI vs NCCL/RCCL, effective overlap and numerical errors traced to stream order and cache state.
* [Independent ensembles and heterogeneous slabs](heterogeneous-slabs.md) Early gauge simulations, multi-device decomposition, and a coverage condition for the QCDGPU map.
* [OpenCL thermal lattices and source partitioning](opencl-fermions.md) CL2QCD, SANAM, differing resource units and a counterexample to using a single fastest batch size.
* [CL2QCD v1.1 execution path](cl2qcd.md) Device discovery, decomposition, OpenCL copies, and the time and unit arithmetic of a reported rate.
* [From QDP expressions to a Chroma job](qdp-jit.md) Trace the early accelerator, JIT and QUDA comparisons, their included phases and the call inside a solver timer.
* [Projected shifts in distributed expressions](qdp-shifts.md) What the packer sends, which work waits, how QMP requests persist and when staged and direct paths fit.
* [What a reusable permutation must preserve](qdp-map-contract.md) Equal message counts with different site membership, peer identities and request reuse for general maps.
* [What does a QPhiX residual certify?](qphix-residuals.md) An exact Wilson intermediate solution lost before the update, outer stagnation, collective counts and a sharp two-stage residual bound.
* [When vectorization changes the process grid](vector-lineage.md) Reconcile multi-source HISQ rankings, KNC proxies, KNL solver and force scaling, and a 16,000-rank experiment.
* [From generated vectors to matched messages](qphix-layout.md) Where parameters enter, a tile counterexample, live storage and the condition for sending the first ready face on a periodic two-rank axis.
* [Generated observables against released arrays](lqcdmaster.md) Reconcile benchmark counts, task definitions, existing correlators, rank layouts and the separation between preparation and computation.
* [Symbolic generation of a Schur solve](qiral.md) Compare QIRAL's early and later rules, isolate a contact defect invisible off source and read full-solve versus iteration rankings.
* [From instruction scheduling to the strange force](bagel.md) Trace QCDOC simulations, measurements and memory transitions into BAGEL and the changing optimal layout of two Blue Gene/Q trajectories.
* [IroIro++ storage and site coverage](iroiro.md) Count conversion temporaries, follow backend selection and derive when rational reconstruction projects the heat bath onto a proper subspace.
* [A halo in JuliaQCD has separate wire and storage geometries](julia-halos.md) Traces device selection, staged copies, allocated capacity and an exact axis-order rule for compact slabs.
* [When half a Wilson spinor is sufficient in JuliaQCD](julia-wilson.md) Relates projected communication, public results, private scratch, seam phases and available interior work.

### Communication and placement

* [Stencil bytes and extended gauge halos](halo-bytes.md) Finite-bundle operands, message lengths, edge forwarding, alignment and a source-level bound on padding.
* [Rank mapping and transport](placement.md) Graph cuts, policy cache identity, ready-send preconditions, and allocation-dependent rankings.
* [Gauge staples and MPI](staple-support.md) What scaled on LineShine, what ran on one GPU and which directional link messages suffice in kwqft.
* [Remote receive-buffer lifetime](halo-lifetime.md) A graph bound on simultaneous halo versions and the different roles of delivery and release in HILA, QUDA and Jacobi.
* [What must cross a cut?](halo-rank.md) Tree matrix representations, Wilson spin spaces and overlapping Naik layers, including when grouping destinations cannot help.
* [Batching powers across a slab](power-halos.md) Sharp linear bandwidth for Wilson, improved staggered, smearing, normal and even–odd products versus latency and replication.
* [QPB sends a whole shell](qpb-exchange.md) Projection choices, a concrete read of a pending MPI receive in the axial path and work repeated across skin lists.
* [Which spinors a slab can reuse](slab-order.md) Exact site footprints, checkerboard index separations and a change of ranking under a different locality measure.
* [The cost of choosing a process map](mapping-evidence.md) Negative results, GPU-HeiPa selection and storage costs, graph scores and exposed halo time.
* [From Tofu routing to the physical box](qws-shape.md) K and Fugaku predictions checked against measured waits. A successful QWS remap can change global extents.
* [When Cartesian blocks lose](torus-hosts.md) A periodic family with exact best peak and total sends. Disconnected rank sets can be required.
* [When Cartesian blocks suffice](nested-cuts.md) Product bounds and an exact assignment across nested groups for processes arranged in cycles of lengths two and four.
* [When link prices change the optimum](price-torus.md) Four placements solve the nested 3 by 4n case over all positive face and tier weights. Conditions for learning the prices.
* [When the accessible peer is the wrong neighbor](peer-identity.md) MPI rank order, NVSHMEM bootstrap, application subgroups and a four-rank Wilson witness.
* [Multi-node NVLink from handle to usable halo](mnnvl.md) Measured scope on NVL72, implementation history, conditional exchanges and the memory cost of retaining GDR.
* [A one-layer rectangle and a two-layer failure](rectangle-support.md) Exact minimum raw halo for translated rectangle sums, a wrong-plane example, global averaging and boundary staples.
* [Information across a planar gauge-action cut](gauge-cut.md) Axial transport, nondegenerate mixed derivatives and exact continuous counts with interactive communication for values and forces.
* [Gauge communication at fixed error](gauge-bits.md) Sharp leading bit costs at fixed geometry for worst inputs, including protocols allowed to fail with bounded probability.
* [Linearized gauge forces with one layer of data](gauge-response.md) A local polynomial attains the minimax two-layer response error on a class of curved backgrounds. Includes the Chroma anisotropy switch.
* [Which rows enter a reported rate?](grid-padded.md) Recover a factor of six between padded products and retained rows, then follow the implementation that avoids it.
* [When a wrap cannot identify a ghost](grid-short-axis.md) Trace a row-count mismatch on a split extent of two and its distinct effect on adjoint construction.
* [What Grid's DWF communication counter can tell us](grid-counters.md) Follows byte counting, local MPI routes and overlap windows to the reported rate.
* [Two conditions for a legal Grid halo schedule](grid-face-contract.md) Constructs a directed Dirichlet mismatch and a separate shared-barrier participation counterexample.

### Execution policies and local kernels

* [Matrix engines and useful columns](matrix-engines.md) Möbius fifth dimension or many RHS, build widths, register arithmetic, padding and a fixed-batch comparison.
* [Two-link staggered smearing](two-link.md) From corrected A100 and MI250X comparisons to a baryon job, gauge lifetime and time-slice ownership.
* [A block solver’s residual metric](block-metric.md) Recovering a missing factor, a scale counterexample, and the scope of the diagnostics in Grid.
* [Dense coarse solves](dense-bottom.md) A source-level accounting of simultaneous matrix copies, split-process collectives and the order of Cartesian exchanges.
* [Portability of the dense stages](shape-portability.md) Cross-backend shape dependence, staging, useful widths and rank-sensitive thin factorizations.
* [Which batch selected the Dslash policies?](quda-policy-state.md) Default NVSHMEM eligibility across a changing batch, a single Wilson request and the block-level constraints.
* [QUDA halo reuse and split-grid rejoin](quda-release.md) Separate two reported failures and trace a further conditional ordering gap at a fused remote writer.
* [Two staggered packing paths](quda-tile-pack.md) Why the Dslash runtime stride is meaningful on one path and absent on another, despite successful builds.
* [When an untuned baseline persists](quda-cache.md) A temporary change to a C++ flag can replace measured entries and suppress later searches.
* [What an occupancy sweep selects](quda-sweep.md) From Kepler HISQ to QUDA's proposed joint sweep, with a feasibility proof, exclusions, first-call effects and decision value.
* [Solver selection and batched arithmetic in PyQCU](pyqcu-code.md) Differences between the shipped residual checks, staged search, setup reuse and fused multi-RHS kernels.
* [Which field does a fused HISQ force differentiate?](hisq-fusion.md) Two hidden ordering conditions traced through PyQUDA, MILC and QUDA, with a flat-link residual witness.
* [Charm mass and Naik conventions](naik-mass.md) Resolve two historical ensemble coefficients and construct commuting operators for which the first Krylov space misses the second inverse.
* [From LUMI-G tuning histories to the next tmLQCD call](tm-tuning.md) The retained set, printed optimum, solver output and communicator-wide timing have different roles.
* [Search cost, reuse and statistical stopping](search-cost.md) Adjacent measurements from kernel and application search, prior warm starts, failure handling and the assumptions of Bayesian stopping results.
* [What is automatic in a lattice calculation?](adaptation-evidence.md) Follow candidate eligibility, search, pruning and the state used by the next real call across five lattice studies.
* [Sparse-propagator request ordering in GPT](gpt-cache.md) Source permutation, effective capacity, entry traffic and a family where a correct reorder incurs unbounded extra line loads.

### Solvers and multigrid

* [How Wilson multigrid changes the work](wilson-multigrid.md) Construction, setup, many right-hand sides, and competing coarse operators with source traces.
* [When multigrid wins at low efficiency](multigrid-denominators.md) K computer light and strange solves, QPACE 2 setup with many right-hand sides and the difference between kernel, setup and solve speedups.
* [Multigrid and NUMA placement in qc](qc-multigrid.md) Separate partial CPU nodes, hierarchy memory, a collective error path, Schur stopping and a pion test.
* [Staggered and domain-wall solvers](hisq-domain-wall.md) Kähler–Dirac blocking, rational shifts, alternative 5D coarsenings, split grids and convergence checks.
* [What many sources share](krylov-and-eigenvectors.md) Separate batched, block, shifted and split-grid approaches, deflation and spectral measurements.
* [Accuracy and synchronization](precision-and-reductions.md) Residual definitions, local errors, lower precision, mixed arithmetic and collective wait times.
* [Which residual protects a distant correlator?](distance-metric.md) A source-dependent bound after unweighting and a free Wilson family separating two adjoints in QUDA.
* [What did the HMC multigrid refresh save?](quda-tracking.md) Separate setup policies, ordinary and nested GCR counters and four endpoint solves in a comparison of five trajectories.
* [Tracking after checkerboarding](tracking-geometry.md) A free Wilson counterexample to orthogonality after parity restriction, the odd lift and the role of a forecast rotation.
* [Which Krylov vectors reach a tracked subspace?](tracking-krylov.md) Derive the CG recording convention, contrast GCR residual histories and count storage that escapes the nominal pool cap.
* [How far can a CG residual move between checks?](cg-excursions.md) A sharp interval bound, its shifted extension and realization on free staggered lattices, including late crossings.
* [Which Wilson updates actually execute?](quda-shift-worker.md) Follow each deferred shift through the QUDA Dslash worker, a two-step free-field example, the process counter and optional repair.
* [Which source enters the action?](quda-bilinear.md) Two QUDA bilinear normalization counterexamples that survive exact inversion and their scope for trajectory drivers.
* [17 stored blocks and 33 source offsets](coarse-square.md) An explicit Shamir witness and an exact covariant Laplacian correction when the first-order projection is squared.
* [Assembling a mixed product from split one-hop tiles](direct-gram.md) Local assembly, mass reuse and a two-stage face exchange with explicit counts for the 33-point domain-wall setup.

### Overlap and domain walls

* [Overlap pipelines on clusters](overlap-performance.md) Two eigensystems, background-field multiplicity, clover and HISQ comparisons, GPU fusion and file conventions.
* [Choosing a spectral investment](overlap-solvers.md) A mode count that wins only under uncertainty, sign relaxation, deflation, SUMR and Wilson preconditioning.
* [From sign accuracy to the propagator](overlap-accuracy.md) Bounds, chiral defects, mass-shift identities, a one-mode example and index sensitivity.
* [Chroma overlap code](chroma-overlap.md) Four paths through an exact projected source, mass-shift cancellation and early convergence with unequal tolerances.
* [Four- and five-dimensional realizations](four-or-five.md) Schur complements, transfer of residuals, and what changed in a dynamical overlap comparison.
* [Choices along the fifth dimension](fifth-dimension.md) Polar and optimal approximations, reflection symmetry, determinant cancellation and the limits of dispatch.
* [From TWQCD to DWFQCD](twqcd.md) Which jobs use a shared lattice, how stream ancestry changes uncertainties and why rejected states matter.
* [What is an overlap crossing worth?](overlap-crossings.md) Transmission, true changes and observable-specific autocorrelation in exact-sign simulations.
* [Topological weights from boundary encounters](sector-flux.md) Surface density, grazing singularities, flux and virtual moves under a reversible kernel.
* [Blocked overlap in JuliaQCD](julia-overlap.md) Wilson spinors, MPI transport, live mixed-precision storage and extra fields in a two-flavour force.
* [Which projection can be batched?](julia-projection.md) An accepted pair of degenerate free Wilson modes distinguishes two projection orders and their adjoints.
* [What if the rational sign equals one at the lower endpoint?](overlap-normalization.md) One-sided extrema, a check of the reflection-symmetric DWF formula and a sharp massive gap on a free lattice.
* [Polling after the device has converged](julia-polling.md) Work still issued on split lattices, a posterior decision for the full iteration horizon and a distribution-free bound.

### Twists and coarse operators

* [Probing a four-hop coarse operator](hdcg-phases.md) The measured object, published momenta and Grid implementation. A uniform bound for the full box and an obstruction for arbitrary phase patterns.
* [A better conditioned two-hop extraction at fixed work count](pv-phases.md) Split 33 probes by reversal symmetry and change a parity character without adding any fine matrix applications.
* [How many probes for condition number one?](pv-orthogonal.md) An exact result for a small periodic two-hop grid even with arbitrary complex mixing of basis columns, and an explicit attaining construction.
* [Changing a valence twist](twist-reuse.md) Compare reuse in HDCG, EigCG and a fifth-dimensional implementation, including the phase actually applied.
* [Which windings need separate projections?](twist-projection.md) Count independent projections from the character table on the requested twists, including coincident neighbors.
* [Temporary seam phases](seam-probes.md) Extract radius-one offsets with fixed conditioning even on incompatible periodic lengths.
* [Recover a Hermitian box in 41 waves](hermitian-probes.md) Use reciprocal directed weights and translated adjoints to reach the complete-probe dimension bound.
* [The distributed price of paired probes](probe-exchange.md) Count extra coefficient transfers, exploit local axes and derive a finite cycle decoder.
* [Seventeen complete two-hop probes](hermitian-ball.md) Certify a 33-offset collision pattern and its exact condition number on every torus.
* [A massive regulator product and a singular projection](pv-gap.md) Prove a uniform five-dimensional singular value bound and exhibit an exact coarse null vector at the same parameters.
* [Eigenvalues versus the quadratic form](pv-form.md) Audit the Pauli–Villars proof, give a free Shamir counterexample to uniform accretivity and an exact test for it.
* [What spectral location can be proved?](pv-resolvent.md) Reduce the problem to a boundary resolvent, exclude the nonpositive real axis for Shamir and prove the half-plane bound for normal kernels.

### Stencil alternatives and analytic bounds

* [Exact Brillouin boundary rank](brillouin-rank.md) All finite periodic and antiperiodic extents, a zero-momentum exception and transfer to generic link averages.
* [Does a stable Ritz ratio enclose the spectrum?](chebyshev-window.md) A Wilson counterexample, interpolation error on and beyond the chosen interval, and the cost of narrowing it.
* [Which vector did QPB accept?](qpb-residual.md) Two updates to one solution, a two-mode counterexample at any squared tolerance between zero and one, and a trace through file output.
* [Bounds for the Brillouin overlap kernel](brillouin-spectrum.md) A continuous free enclosure, a positive operator construction for shortest-path averages and its explicit plaquette costs.
* [A sharper Wilson smoothness test](wilson-gap.md) One commutator per pair, a site bound and a family of four-dimensional SU(3) fields proving first-order sharpness.
* [From arbitrary path sums to spectral bounds](path-enclosure.md) Transfer a matrix-valued free symbol to noncommuting transports, keeping loops and independent costs for ordering.
* [From a multiply to a chiral observable](brillouin-cost.md) Threading reversals, multi-node timings, cascaded solves and two different targets for the fitted critical mass.
* [Clearing a rational denominator on either side](kl-forms.md) An order-dependent reversal in the inversion table, stopping norms and executable Wilson and Brillouin polynomial paths.
* [What survives from the previous right-hand side?](qpb-directions.md) Two well-conditioned sources that break the shared QPB v2 recurrence, and the effect of perturbing the second one.
* [Scaling and stopping diagonal Kenney–Laub](kl-scale.md) An exact interval test, a bound for residuals with imperfect collinearity and matching worst-case growth when only norms are known.
* [Does a different space group change the cost?](honeycomb.md) Early scaling disagreements, pure gauge and quenched comparisons, operator mixing and the conditions for a large saving.
* [Free Wilson spectrum of the 16-cell honeycomb](honeycomb-spectrum.md) Dispersion conventions, poles, chiralities and an exact optimal negative mass for the free interval.
* [Wilson communication on the honeycomb](honeycomb-cut.md) Exact ranks for a generic or free rectangular cut, phase exceptions and the obstruction to two-colour elimination.

### Evolution and forces

* [What an accepted trajectory costs](hmc.md) Determinant factorization, rational corrections, parallel force work, tuning, stability and production evidence.
* [Selecting integrator parameters in published simulations](differentiable-tuning.md) Shadow Hamiltonian predictions, measured trajectory costs and differentiating a stochastic acceptance estimate in QEX.
* [The full trajectory in application code](trajectory-code.md) Follow solver choices, cache state, refresh, force, rejection, failure and checkpoint paths from application to device.
* [Ensemble scans and acceptance control in hmcdj](hmcdj.md) Separate compiled theories, ensemble identity, job resumption, monitored acceptance and the actual termination path.
* [Domain-decomposed HMC](domain-hmc.md) Boundary determinants, production choices in PACS, an operator-cost bound, mask coverage, and precision confounders in Grid.
* [Bridge++ from solver papers to trajectory records](bridge-trajectories.md) Contrast clover scaling and the scope of six public domain-wall logs, including the acceptance switch and timing boundaries.
* [Communication and capacity in the same run](bridge-buffers.md) Reconstruct padded buffers and show why minimizing transmitted bytes and allocated space selects different process grids.
* [From the scaled matrix to the link derivative](bridge-force.md) Isolate missing column factors and a stale boundary sign in one public OpenACC source tree.
* [Does distributing a field change its Boltzmann weight?](hmc-volume.md) Follow the gauge term to Metropolis in an experimental QUDA branch, including an exact single-link diagnostic and the limits of return tests.
* [Two implementations of a displaced force](force-gradient-paths.md) Follow openQCD and QUDA schedules through temporary gauge shifts, coarse projections and history-dependent choices.
* [Mass splits and twist splits on Summit](twisted-ratios.md) Acceptance, trajectory time and the actual branches behind the single-source and multiple-source interfaces.
* [The order of the stout pullback](hasenbusch-force.md) A projected sign change in the three-ratio Chroma path at the public input parameters and what it does and does not imply for acceptance.
* [One right-hand side per twist](shifted-columns.md) An exact Hermitian reduction, residual and action controls, coarse projections and limits of evidence from product solves.
* [Which rational function decides acceptance?](rhmc-endpoints.md) Refresh and endpoint consistency, a two-state stationary-law calculation and the difference between 37 and 47 pole outputs.
* [Global energies and local draws](rank-acceptance.md) A pure-gauge HMC example across revisions and a two-slab Wilson proof of stationarity loss under partial acceptance.
* [What is saved by deferring shifted updates?](shift-replay.md) Single and double passes, Qlattice history and an exact vector traffic comparison with changes of active RHS.
* [Rank of a delayed multi-shift CG update](shift-history.md) Exact linear storage for continued searches and separate solutions. Accounts for current seed fields and old shifted states.
* [What does omitting the Metropolis step buy?](rhmd.md) Matched HISQ observables, equation-of-state exceptions, SMD evidence and the endpoint work retained by MILC.
* [The plaquette can miss integration errors](rhmd-orientation.md) For 3G1F timings on the transverse free field, the mean can be exact while temporal and spatial shifts have opposite signs.
* [Which HISQ filter runs?](hisq-filter-path.md) Force constants at the kernel, unpopulated host diagnostic sums and a host buffer with no returned increment under QUDA momentum residency.
* [Is a filtered force a gradient?](hisq-filter-geometry.md) From nHYP and HISQ evidence to an explicit SU(3) Fat7 example with circulation across a cutoff and in its interior.
* [Does refreshing the fermions restore stationarity?](filter-stationarity.md) Short-trajectory limit of a force switch under a refreshed pseudofermion measure and the scope of a distributional obstruction.

### Clover formulations and external fields

* [Exponential clover on large volumes](stabilized-wilson.md) Separate spectral and stability arguments, trajectory cost and autocorrelations in ensemble comparisons.
* [From the Fréchet derivative to a force](clover-differential.md) How a local adjoint permits reuse across force bilinears, with evidence from openQCD and HiRep.
* [A bound for exponential truncation](grid-clover-radius.md) A periodic SU(3) example distinguishes the radius in a Taylor selector from a uniform bound.
* [Which clover force is available in Grid?](grid-clover-force.md) Separate construction, missing derivative paths and the effect of direction indexing in an anisotropic force.
* [Two gauge fields in a single solve](slinc-bridge.md) What Chroma sends to QUDA for SLiNC, how the full residual follows and which time is reported.
* [Keeping a response through a change of solver](field-response.md) Derive the perturbation of both Schur operator and source. Trace the seed to the consuming column solve.

### Determinant corrections and spectral tests

* [Which weight count?](reweight-counts.md) Trace a normalization through JLQCD references and bound concentration and block influence.
* [Three low-mode corrections](determinant-corrections.md) Separate exact subspace updates, truncated spectra and stochastic determinants, with error bounds for weighted observables.
* [Wilson corrections in production](wilson-reweighting.md) Follow variance and sign effects through openQCD, measurement papers and field-level CLS metadata.
* [Can more noise samples rescue a singular correlator?](noise-tail.md) Compare the integrability of repeated draws, fitted weights, frequency splitting and spectral projection.
* [A spectral condition behind the RHMC tolerance](rational-guard.md) Count shifted calls, derive an in-interval remainder bound and isolate a failure outside the interval.
* [Which sign does a contour establish?](sign-projection.md) Polynomial Arnoldi, spectral flow, the double-negative CLS case, left-bound estimates and the count actually needed.
* [Parallel contours in lattice QCD](contour-solves.md) Four numerical targets, measured convergences and the difference between an even shift and a shifted full matrix.
* [Distributed solves and replicated moments](julia-contours.md) Julia source and tests, a global storage term, an equivalent reduction and a noncircular selection counterexample.
* [Can a local bound settle a sign?](sign-local-bound.md) Magnetic graph bounds, colour holonomy, local positive lifts, quadratic residuals and a rank obstruction.
* [Two small matrices for a Wilson sign](paired-moments.md) The role of the indefinite metric, half the quadrature nodes versus paired correction, error bounds and a trace test.
* [Could the projected space have missed a mode?](moment-rank.md) A sharp independent Gaussian witness, limitations of discrete probes, numerical enclosures and repeated testing.

### Sampling rare sectors and topology

* [Replica exchange, boundary defects and biases](topology-and-replicas.md) Two autocorrelation conventions, full and quenched evidence, which fields move in OpenStaPLE and MetaQCD.jl.
* [Can a flow measurement screen for nonzero index?](charge-proxy.md) An empirical upper bound on variance reduction from published paired counts, and the difference between correcting measurements and changing the measure.
* [Buying a rare sector](rare-sectors.md) Direct, constrained and multicanonical determinations, a negative result traced to both original tables, and a work-ranking reversal.
* [How often to compute the spectrum](spectral-cadence.md) Two different thermal boundary conditions, a general bound for nested measurement strides, and what new sampling evidence resolves.
* [What is the cost of a mass derivative?](topology-response.md) Chiral response, a parameter ambiguity and where more stochastic solves help.
* [Which staggered modes are reweighted?](mode-windows.md) Pair counting, the determinant, a source discrepancy and limits on selection uncertainty.
* [How much independent information is in the θ curve?](theta-information.md) Sharp joint bounds from integer moments, a rounding specification and the different costs of resolving tails and cancellations.
* [Thermal topology across ensembles](thermal-topology.md) Compare four estimators and matched-temperature counts. The nominal field size and the incidence of a nonzero charge both change.
* [What does the slab parabola determine?](slab-curvature.md) A correlator identity, an ideal-gas counterexample, adjacent-sector checks and reuse of distributed slice profiles.
* [Hard-window density of states](llr-windows.md) Replica balance, serialized heat bath, and two implementation caveats in MPI HiRep LLR.
* [Which replicas exchange?](llr-matching.md) A zero-inflow obstruction for greedy Gaussian-window pairings and an alternative with linear work on a path.

### Flow and differentiated observables

* [When adding an output changes the charge](flow-observables.md) Three analytical fields or output selections distinguish cache reuse across operators, insufficient halo depth and shared scratch storage.
* [Perturbative series with dynamical fermions](nspt.md) APEmille processor-seconds, GridNSPT twisted inverses and stochastic instabilities that limit the retained plaquette order.
* [Twisted volume reduction at large colour number](volume-reduction.md) Broken symmetries, a four-P100 trajectory test, precision of a flowed coupling and independent GPU solves in one-site spectroscopy.
* [Adaptive and fixed gradient flow](flow-integration.md) Why the preferred integrator changes with the flow horizon, and how five applications handle stage costs, reductions and tolerances.
* [A three-field adaptive flow schedule](flow-storage.md) Field-copy and halo accounting, a constructive packing bound with rollback, and how the rank of future stage combinations controls reuse.
* [Gauge history for adjoint flow](adjoint-replay.md) A fixed-slot quadratic family in QUDA, a constructive binomial alternative and a weighted break-even test.
* [Which discrete adjoint?](discrete-adjoint.md) Anisotropy and order, a transverse Fourier witness, the resident gauge after return, projection and norm sensitivity.
* [Where to put flow noise](fermion-flow.md) WHOT-QCD, LatticeGPU.jl, endpoint-dependent cost reversal and the variance of forward-only higher-point contractions.
* [Heavy-meson workflow in Hadrons](hadrons-flow.md) Application and module history, field names, boundary repeats, a reusable Laplacian and the actual stage-history fork.
* [A traced winding line](polyakov.md) Five library paths, colour normalization, a gauge transformation witness and the choice between ordered segment products and reuse.
* [Which time did the integrator reach?](flow-clock.md) An adaptive gauge-flow endpoint example and how a global squared norm changes the numerical work in weak scaling.

### Measurements and stochastic estimation

* [Conditional sampling across sublattices](multilevel-measurements.md) Where pair reuse helps HVP or glueballs, biased versus corrected loops, real communication and memory in SIMULATeQCD.
* [Corrected solves and low modes](corrected-measurements.md) When the correction reverses an estimator ranking, eigenvector storage and executable paths for HVP.
* [Periodic distance coloring](probing-geometry.md) A counterexample at the seam, a minimum within the linear rule, and variance identities for randomized masks.
* [Choosing stochastic trace estimators](trace-estimation.md) Costed comparisons, adverse results, displaced masks in code, and allocation at a prescribed error.
* [Does dilution pay for disconnected loops?](loop-queries.md) Fixed-field variance, gauge noise and GPU-node cost for scalar and axial charges, with the Hadrons source path.
* [Mixed levels in a two-point function](projected-correlators.md) Check transfer dimensions, retain off-diagonal contributions and project time-dependent insertions.
* [Reusing polynomials across right-hand sides](reused-polynomials.md) A100 trace timings, failed seed solves, an isotropic-noise counterexample and correction paths.
* [A sign and a basis in disconnected vector loops](one-end-sign.md) Resolve two insertion orders in kaon and HVP equations. A finite SU(3) field separates them from an unrotated contraction.
* [Sharing stochastic sources across masses](one-end-covariance.md) Conditional covariance, a sharp two-interval bound, a lattice counterexample to further improvement and unbiased products.

### Contractions and spectroscopy

* [Which states survive compression?](distillation.md) LapH, profiles, fixed grids, sparse sampling and a cost boundary for wavelet contractions at fixed precision.
* [From an eigenvector to an output column](distillation-code.md) QUDA-LapH, EasyDistillation with PyQUDA, Hadrons and Grid. Source packing, staging, collectives and liveness.
* [Keeping local currents unsmeared](local-current-fields.md) What 500 TB measures on Tursa, how Hadrons partitions files and where two noise indexing conventions differ.
* [Restoring components outside the smooth subspace](blending.md) Weights for repeated noise labels, inversion accounting and a QR alternative to per-pair synchronization.
* [When a contraction fits only if its path is generated](contraction-planning.md) ConCorD's candidate filters, a triton memory reversal, cache semantics, numerical fallback and batching.
* [Redstar and the sign of multi-GPU scaling](redstar.md) Counterexamples on the same host, conflicting traffic series, MemHC, MICCO and scheduling a shared DAG.
* [Nuclear correlators and term selection](nuclear-contractions.md) Exact antisymmetry, recursion, determinants, node-level timings, losses invisible to effective masses and NBS wave functions.
* [Two-baryon workloads on K, HA-PACS, Fugaku and exascale systems](two-baryon-machines.md) NBS kernels, complete measurements, independent tasks and two C103 software paths.
* [From quark expressions to GPU reductions](contraction-code.md) QCT, Qlattice, bilocal blocks, Halide, harom, PyTorTractor and a pinned Tiramisu GPU generator and wrapper.
* [Light-by-light scattering and adaptive summation](hlbl.md) Coordinate sampling, contacts, normalization and sampled-point storage in Qlattice.
* [Thousands of pions at fixed charge](many-pions.md) Generating functions, dynamic range, statistics, finite-time energies and the map to chemical potential.
* [Isospin density and the speed of sound](isospin.md) Direct pion-source scans, singular values versus complex eigenvalues, SLEPc, charge reconstruction, pressure bounds and a leading QED correction.
* [From transfer-matrix moments to energy levels](spectroscopy.md) Prony, block Lanczos, the noise debate, missing levels and the consequences for sources and sinks.
* [Which space does the operator basis span?](operator-bases.md) Compare opbasis, MHI and OpTion in source and trace projection coefficients to a Kπ resonance.
* [Two-meson workloads](pion-scattering.md) One-end, stochastic LapH and exact distillation, current construction, the cost of recomputing eigenvectors and what survives in public data.
* [From levels to the ρ and K*](vector-poles.md) Pole and real-axis definitions on the same samples, window sampling, cutoff estimates and a discrepancy within one version.
* [Timelike pion and kaon form factors](timelike-forms.md) Reused current insertions, a 160 versus 162 discrepancy, coupled-channel covariance and the order of spectral limits.
* [Pion scattering near threshold](pion-threshold.md) G-parity and periodic boxes, support of precision corrections and a change of ordering between thermal subtractions.
* [What resolves a scalar pole?](scalar-poles.md) Crossed channels, quark masses and two different ambiguities in the σ and κ analyses.
* [From a quantization condition to a numerical root](quantization-software.md) TwoHadronsInBox and AmPyL in source, including compiled spin limits, determinants, kernel selection and root filtering.
* [Three mesons at maximal isospin](three-meson.md) From the contraction count to the amplitudes. Joint and sequential fits, kernel significance versus goodness of fit on E250.
* [Resonances in three-pion systems](three-resonances.md) QUDA perambulators, available levels, poles and resonant pairs. What changes when the three-body parametrization varies.
* [Doubly charmed tetraquarks and the left-hand cut](tcc-spectrum.md) A change of pole type on reused spectra, QUDA-LapH measurements and the different near-physical potential result.
* [Doubly bottom tetraquarks and the correlation matrix](tbb-operators.md) Which levels survive changing the operator basis, the heavy action, the stochastic sources and the channel treatment?
* [Hidden charm near threshold](hidden-charm.md) Annihilation, missing levels and nonunique amplitudes. Cusp and pole interpretations, including the influence of experimental data.
* [Which two-baryon levels were resolved?](two-baryon-spectrum.md) The binding controversy across correlated data, competing spectral assumptions, physical channels and pole types.
* [Neutrinoless double beta decay](double-beta.md) Distinguish a one-GPU convolution, full CPU configuration times, a failed thinning test and conflicting matrix-element normalizations.
* [Open baryon colors under local gauge transformations](open-color.md) A sink transpose can reverse the sign and rescale the gauge average. Derive the orbit mean and a variance floor.
* [Are those spin-color columns or independent noise vectors?](probe-columns.md) A change in contraction alters the mean and, even after renormalization, inflates conditional loop variance at the same solve count.
* [Extracting pion and kaon moments](mellin.md) Boosts, positive flow time and nonlocal reanalysis, including statistics, renormalization and a different insertion in LALIBE.
* [Measuring the nucleon axial charge](axial-charge.md) Titan and Sierra, fixed sinks and summed insertions, LALIBE and CalLat source, and why thirteen measurement sets describe eleven MILC ensembles.
* [Which ensemble paid for deflation?](nucleon-loops.md) Separate B96 from D96, memory forecasts from the E112 light-loop counts, and two different subsets of shared fields.
* [When satisfying PCAC is insufficient](axial-form-factors.md) Projection, pion–nucleon states, explicit reanalysis, the role of current components and what changes between axial-radius averages.
* [Nonlocal nucleon structure from common propagators](nonlocal-partons.md) Quasi- and pseudo-PDF data reuse, momentum-dependent statistics and a PartonKit double ratio.
* [Does one Wilson-line subtraction transfer?](flowed-lines.md) Order of limits, paired flow radii, hadronic double ratios and a higher central value from the static potential.
* [Light-cone amplitudes and transverse structure](parton-machines.md) LPC site counts, competing staple renormalizations, Collins–Soper evolution and the difference between signal gain and final uncertainty.
* [Quark rapidity evolution](tmd-evolution.md) Beam functions, moment ratios and wave functions, alternative analyses and the reach of automated reanalysis.
* [Joint fits with Drell–Yan data](tmd-joint.md) How seven lattice points recur in the literature, dependence between fit inputs and the effect on inferred uncertainties.
* [Coulomb-gauge measurements](tmd-coulomb.md) Shared propagators, sloppy and exact solves, soft information and the scope of the public LaMETLat analysis.
* [Does the kernel level off?](tmd-vacuum.md) Complex directions in vacuum loops, an unresolved denominator, three fine quenched lattices and divergent readings of a common citation.
* [Gluon rapidity evolution](tmd-gluon.md) Which quark comparison underlies the cost ratio and what the gluon measurement counts.
* [Two-coordinate baryon amplitudes](baryon-amplitudes.md) Proton and Λ exchange symmetry, which ensembles enter each extrapolation and a source-count discrepancy across companion papers.
* [Gluon distributions and the price of a normalization](gluon-distributions.md) Which measurements can share sources, how quark mixing entered and when a momentum fraction came from another ensemble.
* [Which covariant derivative product?](moment-order.md) Recover a symmetric traceless table, then separate two time-shift prescriptions with a gauge-field counterexample.
* [How many fields must travel for a high moment?](moment-transport.md) Derive the exact coefficient space and one-step face ranks while retaining all orderings of the links.
* [Directional evaluation of high moments](moment-directions.md) Compare live fields, halo traffic and contractions with a symmetric recurrence, including the role of derivative order.

### Vacuum polarization and spectral reconstruction

* [What a selected HVP field sums](qlat-hvp.md) Follow Qlattice from field selection to host reduction and identify a case where forced sites preserve the total but bias the time bins.
* [When the batch changes the residual](qlat-shifts.md) Separate per-RHS stopping, epsilon retirement, exposed split support and counts of active versus reported staggered applications.
* [Computational anatomy of BMW HVP](bmw-hvp.md) Distinguish algorithm, ensemble, device and hybrid long-distance data in the QCD+QED error budget.
* [How leading HVP was combined](hvp-combination.md) What the white paper averaged, uncertainty shared by different totals and the ETMC comparison at two definitions of isosymmetric QCD.
* [RBC/UKQCD measurements and GPT on 96I](gpt-96i.md) Separate physical states from basis vectors, scheduled work from optional code, and file counts from processor counts.
* [Distributed staggered meson fields](hvp-meson-fields.md) LL, HL and HH evidence, cancellation of a phase difference, exact parity compression and the support of sampled links.
* [Two sampled current insertions](hvp-grid-alias.md) Joint sampling criterion and a free staggered example in which identical uniform origins admit nonzero momentum, with either sign of the error.
* [Which long-distance calculation pays?](hvp-tail-record.md) LMA, exclusive states, fits and bounding on shared ensembles, with a case where partial spectroscopy widens the error.
* [Smeared hadronic cross sections](smeared-ratio.md) Lattice results with similar nominal resolution and different conclusions near the rho resonance.
* [Experimental inputs to the HVP comparisons](hvp-references.md) Two-pion data, spacelike running and hadronic tau decays with their distinct kernels, integration ranges and correlations.
* [An integrated bound without a pointwise bound](hvp-integral.md) Distinguish a forward HVP target from a folded anchor and derive the sharp role of the tail length.
* [Higher-order HVP](hvp-nlo.md) Two time kernels cancel in the tail. A double insertion changes the volume correction.
* [Shape of the muon time kernel](hvp-kernel.md) Derive a log-concavity inequality, its window conditions and a property of time-weight polynomials.
* [Which operator directions retain the best bound?](two-time-matrix.md) Exact two-time matrix result for one weighted forward observable. A counterexample to direct cubing and a sharp construction using a resolvent.
* [What does a zero-width spectral interval identify?](spectral-span.md) Read a recent 16-level example after kernel transformation, distinguish the weighted Lorentzian from the polynomial and quantify the worst ambiguity.
* [Regularization and posterior variance](spectral-regularization.md) The matched estimator, sign in a variance identity, conditional uncertainty and direction of the parameter scan.
* [Truncating a spectral reconstruction](spectral-truncation.md) Consecutive and cumulative mode tests, whitening and joint interpretation of mock-data pulls.
* [How rmsd and pyspec select a reconstruction](spectral-codes.md) Fixed and fitted regulators, time correlations, plateau selection and the error returned to the caller.
* [Positive spectral measures in LSDensities](spectral-certificates.md) A dual bound, the periodic mass convention, covariance calibration and numerical conditions on the kernel.
* [Transforming a smeared spectrum](spectral-smearing.md) Fixed centers and fixed widths, modeled noise from 12 to 40 points, and the upper endpoint in transker.
* [Integral transforms for discrete and incomplete data](spectral-transforms.md) Regular sampling, cutoff improvement and missing late times have different hypotheses.
* [Smearing and finite spatial volume](spectral-volume.md) Two derivations of a leading vector-channel term and a model where the width controls the exponential scale.
* [Which uncertainty survives positivity?](spectral-noise.md) Published calibration tests, a coverage failure and a sharp robust two-time bound using simultaneous uncertainty in the measured matrices.

### Gauge fixing and electromagnetism

* [Gauge fixing on many devices](gauge-fixing.md) Separate copy choice, convergence, timing and temporal links in cuLGT, MILC, GLU, QUDA and Grid.
* [Gauge fixing in momentum subtraction](npr-gauge.md) Separate tests of copy selection, residual gauge error and inversion tolerance explain a changed interpretation of long Wilson lines.
* [The smaller conversion with the larger total error](npr-bilinears.md) Overlap, domain-wall and HISQ calculations expose different infrared, perturbative and extrapolation errors for scalar and tensor bilinears.
* [Momentum sources and open-index vertex reductions](npr-code.md) Chroma and Hadrons follow different external kinematics, path, gamma, phase and tensor-product conventions down to Grid reductions.
* [Renormalization from separated gauge-invariant correlators](gauge-invariant-renormalization.md) Coordinate directions, stochastic measurements of singlet mixing and which sets of four-quark conditions have a unique solution.
* [A removed Fourier mode and a long open line](fix-cutoff.md) An exact SU(3) field with positive divergence, zero functional change and a finite open-line error.
* [How a color permutation changes a Coulomb test](glu-metric.md) The contracted components of GLU's search and stopping metric and their relation to the invariant norm.
* [Which Fourier operations cross ranks?](temporal-fft.md) Grid packing to MPI, the QUDA transform count and the linearized effect of mixing time in Coulomb gauge.
* [A periodic Poisson step across time slabs](time-slab-poisson.md) Exact communication dimensions, zero modes, band removal and the boundary conditions of GPU tridiagonal solvers.
* [When does a different QCD+QED treatment pay?](qed-cost.md) Fixed inversions, fixed configurations and equal core-hours rank valence, sea and photon estimators differently.
* [Which photon field does the code make?](photon-paths.md) Reweighting a shell, deterministic argument order and a distinct path in Hadrons.
* [A specified Fourier sample versus a specified photon law](photon-draw.md) Exact communication dimensions for two slabs, a periodic recurrence and the joint Feynman–Coulomb draw.
* [When to add a sea-quark source](sea-noise.md) What scaled variance can identify, the distinct-pair curve and a cost criterion for measurements on further configurations.
* [Subtracting means at sampled photon vertices](photon-centering.md) Exact correction with and without replacement, coincident sites and the cost of estimating a mean.
* [A shifted boundary changes the peer graph](cstar-placement.md) Exact placement cost on a split network for spatial charge-conjugating boundaries.
* [Which charge is on the device?](openqxd-charge.md) Returning to a solver handle after a different charged field can bypass a necessary update.
* [Which HMC factor reaches QUDA?](openqxd-hmc.md) Trace the mass used in a public openQxD action and force, including the workspace and status paths.

### Storage and campaign scheduling

* [From ILDG and QIO to a different reader grid](io-layout.md) Compare Lemon and parallel HDF5 at application scale and count chunk intersections and file runs exactly.
* [Which ensembles can be reused?](ensemble-release.md) Contrast the ILDG 2.0 service and published archive records with physical weights, missing trajectories, source counts and release plans.
* [What survives compression?](field-compression.md) Trace link reconstruction, mixed-precision eigensystems, sparse propagators and lossy storage of measured correlators.
* [Digitizing group elements](link-digitization.md) Reconstruction, projection after sampling, freezing of local updates and changes of action have distinct physical tests.
* [Two ways to change a plaquette in HDF5](qdp-hdf5.md) Derive the selected slab and pointer stride in QDP++ and contrast a separate coordinate-order discrepancy.
* [Which sources survive a subspace cache hit?](grid-replay.md) Follow Grid's random fields across reloads and separate an operator cache from HMC restart state.
* [Four-node tasks at machine scale](campaign-groups.md) Compare METAQ and mpi_jm timelines, Sierra and Summit throughput, productive occupancy and grouping over the remaining workload.
* [Which ILDG update was read?](ildg-messages.md) Two correctly selected byte ranges can give 1 and 8/9 for the mean plaquette. Open boundaries, site storage and global count limits in two readers.
* [Scheduler completion and scientific inclusion](task-states.md) METAQ and mpi_jm state transitions, a block placement example approaching a factor of two and a selection bias condition.

### Reliability and energy

* [Trajectory replay](trajectory-reproduction.md) Separate fault detection, retry policy, continuation and selection of accepted output.
* [Step control, stability and roundoff](trajectory-roundoff.md) A negative adaptive-step result, arithmetic in the force and endpoint, and the sensitivity of return errors and ensemble tests.
* [Reproducible QUDA sums](quda-reproducible.md) Trace accumulator transport through MPI and distinguish reproducibility from sorting rank partials.
* [Solver faults](solver-faults.md) Compare detector coverage, conditional miss bounds and the price of checking an application.
* [Energy and allocation](energy-work.md) Relate device power, resident jobs and node utilization to energy per physical work unit.

### Density derivatives

* [Chemical-potential derivatives on two code paths](taylor-paths.md) Follow the source, inversion, field normalization, branch count and MPI sums through MILC and SIMULATeQCD.
* [How many inversions does a Taylor series need?](taylor-series.md) Separate the lattice prescription, output combinations and estimator. Construct a mixed-order example using the published HotQCD source counts.
* [Prescribed MILC samples in fifteen solves](taylor-words.md) A constructive rank calculation preserves all sixth-order log samples and inverse-derivative fields in an exact linear model.
* [Ten solves using both sides of a trace](taylor-cuts.md) Cover 31 cyclic classes with forward and adjoint branches. Compare the sharp pure-word bounds to a historical conference count.
* [From a trace identifier to a charge susceptibility](dense-columns.md) Historical AnalysisToolbox and SIMULATeQCD conventions, mass-dependent stream positions and shared-source exclusion.
* [The multiplicity in mixed stochastic products](mixed-noise.md) Resolve differing normalizations in the published recurrence and ordered sums using a generating polynomial and an earlier thesis.
* [Unequal stochastic source sets](noise-masks.md) Merge coefficients through a target order with arbitrary source overlap or a small state for two nested sets.
* [Which exponential is unbiased?](noise-exponential.md) Contrast finite-order corrections, an impossibility under a fixed sample cap, randomized products and noisy Monte Carlo experience.

### Canonical and imaginary chemical potentials

* [Center sectors and conditional averaging](center-orbits.md) Use every determinant table row, compare independently sampled configurations and construct an explicit reversal under autocorrelation.
* [Centering the reduced determinant](fugacity-phase.md) Why the printed phase can be invisible on the production mesh and reappear off grid or in derivatives.
* [Dense eigenvalue work at finite density](magma-reduction.md) Two masses per configuration, host QR, local GPU matrix distribution and the cost of enlarging the lattice.
* [The distributed complex QR alternative](distributed-schur.md) ScaLAPACK process grids, non-monotone GPU results for real Schur and the missing eigenvalue assignment after realification.
* [Multiple imaginary-potential ensembles](orbit-bridges.md) Combine center orbits using multistate weights and distinguish overlap of sampled states from accuracy of a signed target.
* [Projecting baryon number and strangeness together](two-charge.md) Two one-dimensional transforms and the exact three products per charge pair on the stated uniform grid.
* [Replica normalization and the susceptibility](replica-derivatives.md) Charge step sizes, the printed derivatives, and reuse of pressure sums at fixed integer charge.
* [Replica limit versus angle count](replica-alias.md) A fixed-mesh failure, a tilted-law error bound and a fractional-power counterexample.
* [Imaginary chemical potential through HISQ](imaginary-hisq.md) A common link angle, the Naik determinant in halo storage, both molecular dynamics paths and a partial force test.
* [Wilson determinants and the canonical cutoff](wilson-fugacity.md) Compare reduced spectra and repeated LU, missed contour modes, precision-dependent zeros and a counterexample to last-term stopping.
* [Identifiability from exact imaginary-axis data](finite-angle-information.md) A construction preserving charge symmetry, positivity and extensive support with the same derivatives but different real-axis limits.
* [Geometric rooting after diagonalization](root-matching.md) Global matching, reciprocal spectra, sensitivity to roundoff, and which step was timed.
* [Triality and the strange quark](light-triality.md) A common twist and a light-only twist impose different selection rules. A projection can create limiting zeros.

### Real density and criticality

* [Lee–Yang inferences and negative controls](density-poles.md) Different observables inside a Padé fit, high-statistics campaigns, pole residues and the noisy hadron-gas comparison.
* [Entropy contours](entropy-contours.md) Pressure interpolation, proposed crossing tests and how the critical-point inference changed.
* [Constraints at baryon density](density-windows.md) Earlier positive and null results, the physical-mass potential and the distinction between fixed and retuned chemical potentials.
* [Reuse of Gaussian windows](window-transport.md) Transport a density and its chemical-potential derivatives to softer constraints, with an explicit coverage bound.
* [Width dependence of the reconstructed pressure](window-flow.md) Interpolate between two continuation methods and separate generated from missing eighth-order terms.
* [Direct sign and phase ensembles](sign-ensembles.md) Mean-sign precision, the real projection, and the different dense kernels used for acceptance and measurement.
* [Sign nodes and observable variance](sign-observables.md) A conditional divergence of a density estimate and an interpolation with a convex independent-draw objective.
* [Direct tests of continuation](real-density-tests.md) Same-box comparisons, noisy versus exact derivatives and a low-temperature rooting artifact.
* [Multi-GPU Grassmann contractions at strong coupling](strong-coupling-tensors.md) The three-colour finite-density endpoint, comparison with dual Monte Carlo, and what the higher-order expansion tested.
* [Parallel tensor renormalization](tensor-distribution.md) How bond indices and intermediate tensors were distributed, which GPU comparisons used Ising spins and what the open code implements.

### Complex Langevin and finite volume pairing

* [Complex Langevin comparisons](complex-langevin.md) Cooling, drift tails, wrong onset and stabilization bias in dynamical QCD.
* [Complexified links in transit](sl3-transport.md) Why unitary reconstruction fails, what a determinant chart saves and how errors enter the drift.
* [Pressure at real density](langevin-eos.md) Reconcile path, step control and validity windows in two equation-of-state calculations.
* [From fitted pressure to response](langevin-response.md) How differentiation and constraints change the uncertainty at fixed chemical potential and density.
* [Which part ran on the accelerator?](langevin-machines.md) Solver offload, coarse-grained MPI evidence and an external-field measurement have different denominators.
* [The perturbative gap matrix](pairing-kernel.md) Read the published power method and reconstruct normal and folded terms of the staggered kernel.
* [Finding the leading sector](pairing-positive.md) Prove a sixteenfold dimension reduction for the largest staggered value by cone-preserving averaging.
* [A reduced Fourier product](pairing-fft.md) Derive the signed lift, short dual stencil and communication alternatives, with comparisons to Eliashberg solvers.
* [Critical coupling intervals](pairing-bounds.md) Bound the leading value from existing products and recover an exact scalar limit at zero chemical potential.
* [Multiplicity in finite volume](pairing-periphery.md) Prove simple and double leading levels under the stated staggered assumptions.
* [Near the massless pair](pairing-split.md) A strictly quadratic splitting controls mode separation and need not control critical-coupling accuracy.
* [Wilson flavor restrictions](pairing-wilson.md) Prove strict dominance in a flavor-antisymmetric channel and locate a temporal-grid ambiguity at the pole.
* [Wilson pairing across a cut](pairing-wilson-fft.md) Short dual stencil, spin rank and the cost of distributing parity grids.

### Thermal rates and real time

* [Sphaleron estimates in pure gauge and full QCD](sphaleron-rate.md) Compare cooling, flow, spectral models, Euclidean crossings and the availability of matched statistical inputs.
* [Heavy-quark diffusion](heavy-diffusion.md) Compare currents with force insertions, magnetic matching, shared dynamical fields and the limits taken at each temperature.
* [Bulk viscosity and sum rules](bulk-sum-rules.md) The sound pole, high-frequency cancellation and reanalysis of near-transition data.
* [Viscosity from multilevel and GPU studies](viscosity.md) Temperature, spectral width and entropy normalization, with an implementation trace and full-QCD status.
* [What fixes the slope at zero frequency?](electric-conductivity.md) Three analyses share a vector correlator. FASTSUM tests the effect of thinning Euclidean times.
* [Conductivity along and across a magnetic field](magnetoconductivity.md) Weak and strong fields separate a longitudinal signal, failed transverse extractions and cutoff effects in the inferred relaxation time.
* [Which chiral current is measured?](chiral-currents.md) A conserved insertion changes the equilibrium result. Local profiles, separated-time correlators and the reversed source measure different responses.
* [What changes when a lattice kernel enters jet evolution?](jet-kernel.md) Soft and hard contributions, shared EQCD data, negative short-distance values and the finite-medium rate code.
* [Quark broadening and entropy density](jet-normalization.md) Follow a factor of two through three published conventions, from the scattering coefficient to the Euclidean operator.
* [SIMULATeQCD and the thermal matrix element](jet-flow.md) A GPU campaign, the actual time-slice reduction, discretization choices and the scale uncertainty in the final estimate.
* [Axial feedback and time windows](axial-window.md) A finite-window Ward inequality and a joint flavor constraint distinguish short-time intensity from long-time diffusion.
* [Classical time and scale matching](classical-rate.md) Langevin refresh, conductivity, high-occupancy evolution and the variance of a global jump count.
* [Real-time simulations of the Glasma](glasma-dynamics.md) Which transitions strict boost invariance removes, curraun on GPUs, longitudinal MPI and nonmonotone increments.
* [TempLat and CosmoLattice](templat-scaling.md) Separate SU(2), scalar and matter benchmarks. Equal off-node payload can coexist with unequal rank traffic.
* [Euclidean topological charge in SIMULATeQCD](charge-blocks.md) Trace slice and block reductions, exact normalization, time ownership and an ambiguity in the sparse output.
* [Spatial correlations and noisy tails](block-estimation.md) FFT and block precedents, fitted tails and the variance price of exact correction.
* [A thermal target at the midpoint](thermal-kernel.md) An exact reference at width twice the temperature and sharp single-neighbor inequalities.
* [Bounds using all consecutive lags](thermal-quadrature.md) Gaussian and Radau quadrature, the last moment at high frequency and simultaneous bounds with errors.
* [What zero width requires](thermal-resolution.md) Pointwise ambiguity with a fixed ultraviolet tail and a conditional minimax result under bounded curvature.
* [Real momentum and orientation](topological-momentum.md) Two inversion orders, sufficient planes, block aliasing and sensitivity to cooling order.
* [Thermal photon measurements](photon-moments.md) From stochastic wall sources to continuum and tail errors, including what two moments resolve about an energy interval.
* [Light-cone moments at imaginary momentum](axion-moments.md) The MILC study, screening gaps and a projection before spatial FFTs.
* [A factor in the radial conversion](axion-normalization.md) Compare commutator, retarded and produced number conventions in the axion preprint.
* [Upper bound on integrated production](axion-bound.md) A sharp envelope for two subtracted moments and the limits of the central-value example.
* [What an extra frequency could settle](axion-third.md) A lower endpoint from nonstatic modes, its measurable gap and an alternative using ultraviolet information.

### Learned estimators and local controls

* [When training pays](flow-variance.md) One source derivative, the pure gauge loss, and the different cost balance for hadrons.
* [Learning a generating functional](learned-moments.md) Why a joint transport can improve both insertions and which glueball tests have been reported.
* [Derivative estimator in source](glueball-controls.md) Which tangent fields symmetry excludes and which derivatives the consumer uses.
* [Training and connected subtraction](control-crossfit.md) The one-sided identity, a two-sided failure and the limits of a grouped jackknife.
* [Few-parameter controls](local-controls.md) A competing pure gauge method, shared work across loops and the limits of operation counts.
* [Support and conditional variance](control-support.md) An exact variance floor, product rules and the difference between one-point and final targets.
* [One lattice spacing](adjacent-links.md) A joint divergence correction for neighboring temporal sides with the color sum removed.
* [Heat baths through CUDA measurement](multihit-cuda.md) What the hit count means, when a spatial operator changes the method and which radii need special treatment.
* [Composing two sources](mixed-controls.md) A zero-step formula, the commutator and a support test for reusing time correlations.
* [Common pseudofermions](coupled-weights.md) A conditional cross moment, finite-difference stability and a separate sample-product correction.
* [All source pairs](determinant-pairs.md) Three ways to retain nonlocal determinant curvature and share Dirac solutions across channels.
* [Averaging within hardware groups](noise-rotation.md) A provable variance ordering at fixed solves, partial layouts and a paired estimate of the gain.

### Transformed dynamics and defect flows

* [Learned molecular dynamics](learned-md.md) Distributed training over chains and an SU(3) closure criterion for masked updates.
* [Changing variables](neural-variables.md) Different cost denominators in CP models, U(1), and an SU(3) neural force on A100.
* [Range and batch size](trivializing-cost.md) Physical footprint versus stencil width, and an O(3) example where sampling slower modes faster costs more.
* [Bijx and the target density](bijx.md) The paper and the tagged single-matrix example specify different weights. Two- and four-dimensional results change the task.
* [Field transformation with 2+1 domain-wall fermions](field-transformed-hmc.md) The measured overhead, which autocorrelation improved and the Grid path through the Jacobian force.
* [Closing a defect](defect-flow.md) Periodic topology from weighted trajectories, the training transfer rule and its fine-lattice follow-up.
* [Two switching implementations](defect-code.md) Why local action increments match global heat subtraction, and which fields PyTorch distributes.
* [The fine-lattice cost curve](defect-cost.md) Table-level reconstruction, a slope discrepancy and sensitivity to the observable and common scale uncertainty.
* [Longer switches or extra starts](defect-planning.md) When the proposed ESS optimum moves and how to reuse fields without weighting them by device count.

### Learned actions and sector proposals

* [Correlated pions and setup cost](pion-cost.md) A dynamical Feynman–Hellmann example with two incompatible readings of the published training cost.
* [Learning a fixed-point action](fixed-point-action.md) Which action is simulated, what the weights and force code do and which discretization effects justify a coarser lattice.
* [Covariant channel exchange](covariant-channels.md) Exact linear message dimensions when transported channels enter local bilinears or only their traces.
* [Independent gauge proposals](direct-flow.md) Joint and marginal diagnostics, the 4D QCD test and two counterexamples for handling pseudofermion weights.
* [Why global ESS can mislead](missing-modes.md) Sharp sector bound, slow rare events with acceptance near one and losses confined to irrelevant modes.
* [Transported replica swaps](flow-exchange.md) Wilson hopping-parameter tempering, T-REX and DR-REX with the cost of sector renewal.
* [Sector proposals in two dimensions](sector-sampling.md) Windings, instantons, learned sector densities, constrained heat baths and the measured cost of exact fermion corrections.
* [Completing a wrapped flux orbit](flux-orbits.md) Every orbit meets charge zero. Correct for varying multiplicity and evaluate the pure U(1) charge sums in linear work.
* [A full-sector map using scalar reductions](flux-map.md) Keep the shift on smooth fields, match both boundaries exactly on each ray and include its Jacobian.
* [Tail control and charge conjugation](flux-variance.md) At fixed charge and physical volume in 2D pure U(1), pairing signs changes the leading order of the relative variance.

### Learned solvers and inverse approximations

* [Neural Wilson–clover preconditioners](learned-preconditioners.md) Compare high-mode layers, covariant pooling, longer paths and discrepancies in the reported stopping tolerance.
* [The GPT path into FGMRES](ptc-code.md) Normalized training pairs, right versus left inverse residuals and histories censored by layer-dependent limits.
* [Learning the multigrid setup](learned-setup.md) Separate sequential mode transport from amortization across fields with setup times, transfer records and failures.
* [Neural prolongation in live Wilson HMC](gauge-rice.md) Gauge-RICE code and timing records, transfer to larger fields, source matching, precision and the limits of a single-device trajectory comparison.
* [Two costs for neural CG](schwinger-cg.md) How two operation tables reverse the value of repeated solves, plus source, tolerance and shape issues in the JAX paths.
* [What GMRES bounds](gmres-bound.md) Match the objective in the Wilson propagator comparison and test the claimed polynomial bound on an explicit four-dimensional field.
* [An exact one-hop baseline](one-hop-fit.md) Compute a shared optimum from oriented plaquette moments. Relate published spin weights to the message size.
* [Optimality at half-spin traffic](projector-optimum.md) A sufficient condition over arbitrary rank-two hop matrices and an extension to anisotropic moments.
* [Reach and missing propagator weight](transport-reach.md) A recursive circulant distance, two reported geometries and a lower bound from pseudoscalar contractions.

### Plaquette variables and local refinement

* [Open plaquettes on a periodic torus](holonomy-corner.md) Two corrections in the SU(3) notebook, conditional sampling and dependencies between fields.
* [How noisy is the corner weight?](corner-weight.md) Compute a large-area SU(3) benchmark and distinguish a finite second moment from an infinite fourth moment.
* [Integrating exterior plaquettes](integrating-plaquettes.md) One omitted factor can bound the weight for a restricted observable. Character tails control approximation error.
* [An obstruction at higher rank](corner-rank.md) Continuity of the Weyl numerator rules out the direct Vandermonde formula for SU(N) from N = 4 onward.
* [Solving constraints during generation](plaquette-levels.md) Exact geometry, comparison with link models and how the coordinates in training differ from the short stencil.
* [How the refinement spectrum depends on shape](plaquette-spectrum.md) An exact transverse momentum calculation including odd extents.
* [A sharp bound for noncommuting fields](plaquette-unitary.md) The finite difference of completed 4D plaquettes stays between two fixed multiples of the input difference at fixed coarse links.
* [Communication in directional refinement](plaquette-traffic.md) Derive the payload and show why reordering axis doublings cannot lower its sum on a fixed process grid.

### Diffusion and population sampling

* [Which distribution is corrected?](diffusion-weights.md) Compare finite annealing, noisy log densities, path weights and the sign of a gauge score.
* [Model quality or relaxation time?](annealing-controls.md) The U(2) code path and a matched-step comparison including annealing without a learned drift.
* [The acceptance law on a compact group](maala-branches.md) A Wilson counterexample to a single-branch ratio, the published exact extension and a finite-work bound on winding.
* [A conserved ratio can lose its signal](creutz-signal.md) Derive the late-time variance of a joint Creutz-ratio estimate under link diffusion.
* [Four-dimensional diffusion and correction](diffusion-cost.md) Identify the work in an SU(3) predictor and HMD callback and the limits of a thermalization comparison.
* [Path weights across a population](transport-population.md) Inspect periodic displacements, shared ancestors, independent run errors and one-device batching in ASTRA.
* [Communication after population resampling](resampling-traffic.md) Keep systematic order fixed and distinguish transmitting children from importing a parent once.

### Fourier dynamics and momentum refresh

* [Fourier acceleration in the gauge code and in the paper](fourier-hmc.md) Connects autocorrelations, mass conventions, the input reader and a periodic U(1) obstruction.
* [Where the harmonic approximation stops](harmonic-cubic.md) Exhibits a cubic term of the real traced non-Abelian action on a periodic lattice.
* [Harmonic updates without a moving basis](fourier-updates.md) Reduces three spectral operations to one projector and accounts for endpoint FFTs.
* [The non-Abelian kinetic equation](fourier-kinetic.md) Derives the commutator and separates symplecticity from the volume condition for Metropolis.
* [Commuting color blocks](color-splitting.md) Constructs exact subflows for a fixed color-scalar inverse mass and counts the dependent transforms.
* [Collective agreement in Qlat](qlat-refresh.md) Constructs even two-rank inputs that lead to incompatible refresh paths.
* [Balance in a Fourier frame](refresh-frame.md) Derives the path correction and tests the representative assumption with a pure gauge pair.
* [The order of momentum updates](refresh-order.md) Locates the reflected boundary and gives an explicit failure of stationarity for an asymmetric protocol.
* [Sparse mode refresh across ranks](sparse-refresh.md) Combines both inputs before a single reduction and gives a conditional cut-rank lower bound.

### Gauge metrics and coordinates

* [Which derivative reaches the Grid momentum update?](grid-metric-force.md) Traces the rational metric force to the returned matrix and gives a nonzero SU(3) test with the opposite sign.
* [A minimal bilinear expansion for a rational metric force](metric-contraction.md) Finds a four-pair representation and bounds what a contraction change can save.
* [Two rational square roots and the intended joint measure](metric-measure.md) Propagates approximation errors through the momentum draw, its covariance and the joint density.
* [What the Riemannian HMC measurements establish](riemannian-hmc.md) Separates equilibrium sampling, finite-step issues and response per fermion step.
* [Soft gauge fixing, center tunneling and the baseline trajectory](soft-gauge.md) Follows the center observable through a boundary change and a longer control trajectory.
* [Gauge fixing on a forest without an inner Markov chain](forest-gauge.md) Derives an exact quotient and a lifted reversible update for a rooted forest.
* [One free-field spectrum for every spanning forest](forest-modes.md) Factors the free Wilson Hessian under arbitrary rooted forest coordinates and treats the zero modes.
* [Which forest projections can run without a new halo?](forest-exchange.md) Derives a directed cut rank and the vertex-cover condition for local projections.
* [A strong Fourier result in a different symmetry class](chiral-fourier.md) Identifies the transferable cost terms and the limits of a principal chiral model comparison.

### Extended trajectories and measurements

* [Nambu dynamics and the cost of an auxiliary observable](nambu-hmc.md) Follows an auxiliary Wilson loop through the dynamics, acceptance and sampling comparison.
* [An auxiliary rotation that respects color transformations](auxiliary-rotation.md) Constructs an exactly solvable color-covariant mixing block with explicit assumptions.
* [Partial momentum refresh, Kramers dynamics and a disagreement resolved](kramers-hmc.md) Distinguishes cost per decorrelated observable from trajectory count and follows later comparisons back to the original data.
* [Trajectory length can reverse a comparison](trajectory-length.md) Connects acceptance, autocorrelations, polarization and competing trajectory selection rules.
* [Recycling intermediate gauge fields without changing the chain](recycling-hmc.md) Distinguishes a valid prefix estimator from an endpoint acceptance argument with an explicit counterexample.

### Supplementary analysis and proposals

* [What MultiGPUQCD should derive from a calculation](library.md) A proposed design connecting physical inputs, provable transformations and automatic choices over the work left on a machine.
* [What is another measurement worth?](decision-value.md) Online knowledge gradient, QCD decision examples and sharp upper bounds for two plans and finite scenarios without a fitted prior.
* [Finding a real or quaternionic form](symmetry-discovery.md) A constructive linear test with a maximum-rank proof under explicit constraints, including reducible and nonnormal operators.
* [Counting solves for a whole source space](symmetry-solves.md) Exact counts with an antiunitary symmetry, the real adjoint and the two reduction paths in Grid_meas.
* [Changing a basis of stochastic sources](source-frames.md) An exact conditional variance for fixed-column frames and a signed graph for two signatures with the same inversion count.
* [Where to differentiate a distributed calculation](action-compiler.md) What GPT, Gaugefields.jl, Enzyme and xDSL derive, and why a change to the forward kernel changes reverse communication.
* [Which plans can reach selection?](plan-generation.md) Compare algebra generation, scheduling and cache behavior. A shared materialization can defeat every single-consumer improvement.
* [A common layout question from registers to nodes](layout-owners.md) Exact logical arrivals with replication, a regular-layout count and the limits of reducing movement to time.
* [Choosing a process grid and vector layout together](joint-geometry.md) QEX and NISSA illustrate two obstructions. An integral flow solves a hierarchical model, with a separate bound for uncertain prices.
* [When can a slower prefix be removed?](continuation-value.md) Physical state and information both affect replacement. A weighted deficiency bound prices a missing observation over future decisions.
* [Eliminating contracted sink fields](sink-bank.md) A common spectral product and finite shell coefficients for a family of widths, including the excited profile.
* [Observable queries in an information model](observable-queries.md) An exploratory analysis of exact inversion counts under restricted access to an inverse.

## How to interpret the evidence

The search starts from the [USQCD computing report](https://arxiv.org/abs/1904.09725), the [computational frontier white paper](https://arxiv.org/abs/2204.00039), [Boyle's algorithms review](https://arxiv.org/abs/2401.16620), the [Lattice QFT Software List](https://lattice-software.github.io/list/static/), [conference programmes](https://indico.fnal.gov/event/57249/sessions/22876/) and [ECP workloads](https://www.exascaleproject.org/research-project/latticeqcd/). These cover different populations. A solver review can miss contractions, a code catalogue can miss experimental methods, and a project score can hide changes in the physics workload.

**Selection.** Follow the physical workflow from sampling to uncertainty. Search by mathematical problem and operation as well as by package, architecture and collaboration. Follow references back to the method, then look for later citations, independent adoptions, failures and production uses. Inspect code at named call sites when the implementation changes the interpretation. Include CPU, non-QCD and reduced-model results where they change a candidate mechanism or establish a limitation. Keep their evidence domain explicit. Treat versions of one work as one evidentiary lineage. A preprint and conference presentation of the same runs are not replications.

**Reading convention.** A proposal motivates a hypothesis. A documented interface establishes stated support. A source path establishes an implementation in a revision. A timing establishes a result for its measured scope. An observable with error analysis is stronger evidence for a physics claim. Each step can fail to imply the next. Citations and section pointers are attached to the relevant claims. A missing condition stays unknown. Recommendations and derived comparisons are the review's interpretation.

**Comparison fields.** Preserve the action, gauge ensemble, masses, spacing, global and local geometry, fifth dimension, boundary conditions, source and estimator, solver and stopping norm, precision by operation, included setup and I/O, topology, node/device unit, measured work, reference and uncertainty to the extent needed and reported. The useful endpoint depends on the job. It may be seconds per accepted solve, effective samples of a specified observable per device-hour, or time to a fixed error including systematic effects. An absence of evidence here is a search result, not a priority or novelty claim.
