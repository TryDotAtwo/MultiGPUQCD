# What a learned multigrid setup actually saves

[Review](README.md) · [Wilson multigrid](wilson-multigrid.md) · [A learned preconditioner in FGMRES](ptc-code.md) · [Tracking under field evolution](quda-tracking.md)

## Transport between fields or predict from a new field?

[Pfahler et al., Lattice 2026, slides 27–36](https://simon-pfahler.github.io/permanent/Lattice26/slides_Lattice26.pdf#page=27) exploit **successive** gauge fields, a different source of information from amortizing a network across an ensemble. They use quenched Wilson $\beta=6$ fields with Wilson–clover. The smaller $8^3\times16$ chain uses heatbath, the larger $16^3\times32$ one HMC. Dynamical ensembles are future work. [The authors link the slides, results and scripts](https://simon-pfahler.github.io/permanent/Lattice26/Lattice26.html).

[The model path](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/src/get_iteration_count_model.py#L109-L157) updates low modes through the intervening configurations. [The GMRES path](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/src/get_iteration_count_GMRES.py#L108-L157) approximately solves the homogeneous equation from each vector then normalizes it. GMRES4 denotes four allowed iterations per vector per transition. Skipping the intervening fields or using randomly ordered configurations changes the problem.

[The recorded solve score](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/src/get_iteration_count_model.py#L181-L205) is
$$
 7\,\mathrm{len(history)}+N_{\rm coarse}\frac{N_{\rm low}}{12V_{\rm block}} .
$$
The test uses one source, tolerance $10^{-8}$ and limit 10,000. [The cycle](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/src/utility.py#L25-L65) uses three pre- and three post-smoothing steps and a coarse GMRES tolerance $10^{-6}$ with cap 100. Counting fine iteration work and discounting coarse applications in proportion to field size is a proxy. Coarse dense blocks, latency and global reductions need not scale like the number of field components.

For example, take the same $16^3\times32$ volume, $4^4$ blocks, 12 low modes, $\Delta m=0.001$ and fields $3000\to3010$. The stored scores are [8317.27 for GMRES4](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/results/results_16c32_beta6_b4_N12_GMRES4.dat#L1), [4968.28 for the network transferred from the small lattice](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/results/results_16c32_beta6_b4_N12_model_4layer_short_loops_8c16.dat#L1) and [3488.15 for the larger-volume model](https://github.com/simon-pfahler/Lattice26/blob/b431af083d9a2d9325f645c7987334cbc23e9379/results/results_16c32_beta6_b4_N12_model_4layer_short_loops_16c32.dat#L2). This matched record illustrates the definition, without estimating an ensemble speedup. The counter excludes training, vector transport and building the coarse operator. Comparing with recycled bases requires counting transitions, data residency and any missing configurations.

## Another experiment measures setup time directly

[Choi and Ohno, Secs. 2–4](https://arxiv.org/pdf/2610.30982#page=5) generate $K$ test vectors from a network on a **single field**. Training minimizes the Rayleigh–Ritz trace
$$
 \operatorname{tr}\big[(V^\dagger V)^{-1} V^\dagger D^\dagger D V\big]
$$
for full-rank output $V$. A change of basis in its column space leaves the training objective unchanged. Low global Ritz values are a proxy for useful local spaces after chiral aggregation, SAP and coarse solution.

The operator is Wilson on $16^3\times32$, quenched heatbath at $\beta=6$. The Julia implementation builds on Gaugefields.jl and LatticeDiracOperators.jl. They train separately for each $K$ at $\kappa=0.158$, monitor loss on 20 fields held out from the 320 training fields, and evaluate multigrid with the 4,000-step checkpoint on **two** fields. All phases are on one A100 80 GB PCIe. The conventional method uses random vectors, three SAP iterations and six adaptive V-cycle iterations. The learned setup includes inference and five SAP iterations, with no adaptive V-cycle refinement. Both finish with chiral coarsening and construction of $P^\dagger DP$. The measured change bundles the source of vectors with the changed refinement schedule.

[Table 1](https://arxiv.org/pdf/2610.30982#page=8) gives seconds per setup. Each pair is learned / conventional. The critical points were located separately using eigenvalues on each test field. They are stress tests, not a fixed common bare parameter across fields.

| $K$ | A at 0.157 | B at 0.157 | A at 0.15775 | B at 0.1586 |
|---:|---:|---:|---:|---:|
| 12 | 5.6 / 8.2 | 5.6 / 8.5 | 5.5 / 10.0 | 5.5 / 11.3 |
| 24 | 7.9 / 21.6 | 7.9 / 24.3 | 7.9 / 29.1 | 7.8 / 31.9 |
| 48 | 13.7 / 83.3 | 13.7 / 98.8 | 13.7 / 106.0 | 13.6 / 109.1 |
| 64 | 18.6 / 156.6 | 18.5 / 183.2 | 18.4 / 188.0 | 18.5 / 204.3 |

The same FGMRES settings aim at residual $10^{-10}$ with 200 restart cycles of length 25. Near criticality on B both setups fail for $K=12$. At $K=24$ the conventional one fails and the learned one succeeds. A converged time cannot be inferred from the cap. On A near criticality at $K=12$ the slower solve **more than consumes** the setup saving for one right-hand side. At $0.157$ and $K=48,64$ both test fields also gain in solve time.

## When does the training pay?

Training to the checkpoint takes about 19–25 hours **per model**. Holding $K$ fixed at 64 and using the two $0.157$ setup differences, the saving is 138.0 or 164.7 s per rebuild. If only setup matters and these rates persist, $68400/164.7$ to $90000/138.0$ gives about **416–653 rebuilds** after rounding up. At $K=24$ the same arithmetic with 13.7–16.4 s gives about **4,171–6,570**. These are sensitivity endpoints from the reported range, not fitted confidence intervals. The training range is not resolved by $K$. No repurchase is due for already available compatible weights.

A full comparison minimizes over feasible basis sizes and methods separately. For a fixed pair of plans on field $j$, the saving before training is
$$
 G_j=S_{0j}-S_{1j}+\sum_{r=1}^{R_j}(T_{0jr}-T_{1jr}),
$$
where $S$ includes construction, transfer and changes to the stored state, and $T$ includes verification of the physical residual and any required recovery. Fresh training must earn back its cost from the remaining sum. Extra right-hand sides share setup. They multiply only the solve difference. At $0.157$ on A a conventional 24-vector setup already takes 21.6 s, only 3.0 s longer than the learned **64**-vector setup. Ranking by the largest same-$K$ speedup would miss that choice, its different solve time and the different memory footprint.

Neither of these 2026 results establishes distributed acceleration. The first needs the actual costs of moving through the sequence, including any transfers between devices. The second needs the costs of larger coarse spaces, aggregation, halo traffic and coarse reductions when partitioned. Both should be compared to maintaining and refreshing an existing basis if the fields arrive in sequence. A one-time setup on each independent field is a different workload.
