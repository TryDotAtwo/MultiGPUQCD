# Thermal QCD in a moving frame, from a changed boundary to 130 million core-hours

[Review](README.md) · [Conventional equation of state](thermal-eos.md) · [Resource accounting](resources-and-use.md) · [Spectral guards in RHMC](rational-guard.md) · [Topology at high temperature](thermal-topology.md)

## Which part is a direct lattice result?

The [shifted-boundary construction](https://arxiv.org/pdf/1311.1012) relates an entropy measurement to the response of the free energy. [Bresciani, Dalla Brida, Giusti and Pepe, Eqs. 1 and 6, Table I](https://arxiv.org/pdf/2501.11603#page=2) applied it to massless three-flavour improved Wilson QCD. Spatial directions are periodic. Crossing the compact direction translates the field by $-L_0\boldsymbol{\xi}$ and adds a minus sign for fermions. Thus $T^{-1}=L_0\sqrt{1+\boldsymbol{\xi}^2}$. Ordinary antiperiodicity without the translation describes different data at the temporal boundary.

For $\boldsymbol{\xi}=(1,0,0)$ they obtained continuum $s/T^3$ at **nine** temperatures, from $19.58(17)$ at $3.04(8)$ GeV to $20.13(8)$ at $165(6)$ GeV. The production geometry is $(L_0/a)\times144^3$ with compact extents 4, 6, 8 and 10. A nonperturbative running coupling sets a line of constant physics. The shift derivative removes the vacuum contribution. A finite difference of free energies is still required. They separate a pure-gauge term integrated in the bare coupling and a fermionic difference integrated in the quark mass. Each quadrature point and the two shifts add simulation work. [Giusti and Laudicina, §3.2](https://arxiv.org/pdf/2411.14127#page=4) explain the related choice of shift in the meson and baryon screening programme to share gauge generation.

[The detailed paper, Fig. 7 and Eqs. 23–26](https://arxiv.org/pdf/2511.09160) extends the parametrization down to **500 MeV** with outside lattice input. It relates pressure coefficients to the entropy and checks them by integrating $s$ from a reference $p/T^4=4.050(38)$ at 500 MeV. The curves agree. This gives neither nine additional raw pressure measurements nor a new simulation at each intermediate temperature. Extension to massive four- and five-flavour theories is discussed separately. At the top of the measured range the departure from the ideal-gas entropy is still about 3%. The comparison with perturbation theory is more demanding at percent precision than a test of the overall rise toward the ideal limit.

## What the production account actually covers

[Bresciani's HPC talk, slides 6–7 of 8](https://agenda.infn.it/event/50625/contributions/293008/attachments/149917/229381/bresciani.pdf#page=16) reports more than 2,000 simulations, over 1,700 CPU cores per simulation, of order a thousand measurements per simulation and roughly **130 million core-hours** invested. The detailed paper credits MareNostrum4 and Leonardo among the resources. Two qualifications matter.

* The illustrative table at fixed $T$ pairs $L_0/a=4,6,8,10$ with 0.3, 1.5, 4 and 8 million core-hours. The corresponding quoted errors in $s/T^3$ change from 0.05% through 0.2% and 0.5% to 1%. Fitting those times alone to a **fixed-precision** law would confuse two changing quantities. The slide's $a^{-9}$ to $a^{-10}$ guides are theoretical scaling estimates.
* The next slide uses Leonardo **DCGP** and plots a Wilson operator on $8\times192\times256\times128$ for strong scaling and $8^4$ sites per process for weak scaling, with axes to 128 nodes. Its accounting of 144 link doubles and ten times 24 spinor doubles per site gives $3072/1920=1.6$ bytes per flop. These are algorithmic bytes for the example. They do not measure NIC traffic, full HMC performance, or the time on Leonardo's GPU partition.

## Which choices were tested and which were held fixed?

[The simulation and statistics appendices E–G](https://arxiv.org/pdf/2511.09160#page=20) distinguish three decisions that could easily be collapsed into a single speedup.

| Quantity | Evidence | Limitation |
|---|---|---|
| Cost of an HMC proposal | Modified openQCD 1.6, even-odd preconditioning, chronological CG, doublet Hasenbusch splitting and single-flavour RHMC. Initial comparisons used $6\times48^3$, one representative bare coupling, multiple hopping parameters and time divided by acceptance with a floor near 90%. More elaborate splits were uncompetitive over part of that range. | The floor was an empirical choice. The spectral endpoints for RHMC were enlarged to $0.7\lambda_{\min}$ and $1.2\lambda_{\max}$ from sampled spectra. These margins and the 3–10 poles characterize this campaign. They are not uniform spectral bounds. |
| Variance at one mass | Eq. F11 subtracts the leading nontrivial hopping term with vanishing trace. Fig. 13 and the text report up to a factor 2.5 reduction in the statistical error of the fermionic free-energy derivative at little additional cost relative to propagation. | This is a component error ratio. Squaring it would require an appropriate variance law and unchanged overheads to imply work saved. |
| Number of measurements at each mass | Appendix G uses squared Gauss weights, measured cost and mass-dependent variances under a target error, with a Lagrange multiplier. Little benefit at extents 4 and 6 led to equal counts there. At 8 and 10 the paper reports up to a factor two saving at equal target accuracy against equal counts. | The targets 0.5% for 4, 6 and 8 and 1% for 10 refer to the **fermionic contribution**. A temperature-dependent increase in counts and a fixed 100 noise sources remained. The gains above are neither independent nor multiplicative measurements of total runtime. |

The variance allocation presumes the error combination specified in Appendix G. It does not measure an online decision to spend additional time learning the variances. This is a useful counterexample to treating every use of uncertainty as Bayesian runtime tuning.

## Failure modes considered by the authors

Small-volume thermalization fields were expanded after checking their centre phase and topology, with a separate construction at a low temperature and heavy mass. The authors monitored plaquette, energy-momentum components, Polyakov loop and charge, and discarded another 50–100 trajectories on target volumes. The replicated starting field is a single correlated initial condition.

[Sections V.A–B](https://arxiv.org/pdf/2511.09160) use bare energy-momentum matrix elements as a cheaper volume diagnostic at two temperatures on $6\times144^3$ and $6\times288^3$. No volume effect was resolved there. They also compare sector-restricted plaquette and scalar-density estimates where nonzero charge occurred and enlarge the pure-gauge error near the low end. The argument for suppressing nonzero sectors depends on the temperature, masses and observable. A topological susceptibility measurement would probe precisely the events that matter little for this entropy determination.
