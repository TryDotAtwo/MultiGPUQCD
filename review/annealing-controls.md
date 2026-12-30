# What annealing, duration and learned drift each change

[Review](README.md) · [Exact and implemented Metropolis tests](maala-branches.md) · [Four-dimensional diffusion](diffusion-cost.md) · [Charge coverage](missing-modes.md)

The [first U(2) and SU(2) study](https://arxiv.org/pdf/2601.19552#page=4) and [long companion](https://arxiv.org/pdf/2611.03530#page=13) share a method and [code base](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/README.md#L1-L4). The most informative comparison changes the **drift at matched update count**, then changes the time available to relax. The test is in two dimensions. There are no dynamical quarks.

## A result that changes with the observable

The first U(2) study starts from 100,000 HMC training configurations at $L=16,\beta_0=2$. MAALA starts the reverse path from Haar and, at each diffusion time, integrates another Langevin process. The learned drift is rescaled by $\beta/\beta_0$. The [first schedule and Table I](https://arxiv.org/pdf/2601.19552#page=8) use 800 time points, 250 updates per point at $h=0.005$, and adjustment in the last 2% of time points. The authors report about 20 hours per 10,000 generated configurations at $L=16$ on one H100 SXM5. This is an amortized 7.2 seconds per output at that throughput. It gives neither a multi-device scaling curve nor training-inclusive production cost.

| U(2), $L=16,\beta=18$ | $2\times2$ loop | $4\times4$ loop | $\chi_{\rm top}$ |
| --- | ---: | ---: | ---: |
| 250 updates per time | 0.61824(7) | 0.1450(1) | 0.00837(5) |
| 2,500 updates per time | 0.6187(5) | 0.1467(5) | 0.00645(9) |
| Analytic reference in Table I | 0.618647 | 0.146478 | 0.006399 |

At the shorter duration, the fractional discrepancy in the first loop is below 0.1% while the susceptibility is high by about 31%. Increasing duration by a factor of ten changes that conclusion. The same table includes 1,000 samples each for $L=32,64$ at the shorter duration, both with susceptibility 0.0084(1). A separate SU(2) loop table does not establish a U(2) charge result.

## Controls in the companion study

* [Figs. 6–8](https://arxiv.org/pdf/2611.03530#page=14) separate **reverse SDE** extrapolation at $\beta=2$ up to $L=256$ (only 500 configurations on each of the two largest sizes) from MAALA. A small residual plaquette bias becomes visible and is reduced by corrected ordinary Langevin steps. The uncertainty on charge is larger. The **MAALA** size comparison in Fig. 12 instead runs to $L=44$ at $\beta=2,14$ and uses acceptance as its metric.
* [Figs. 9–14](https://arxiv.org/pdf/2611.03530#page=15) include longer trajectories at fixed step and shorter steps at fixed trajectory length. Small steps alone cannot supply missing relaxation time. A one-layer model failed the acceptance comparison at $\beta=18,L=16$. Three deeper models behaved similarly. The companion applies adjustment over the last **5%**. Its agreement through $\beta=16$ and the first study's shorter-schedule errors should not be merged into a universal threshold.
* [Figs. 15–16](https://arxiv.org/pdf/2611.03530#page=17) compare fixed-coupling stochastic quantization, linear annealing of the Wilson coupling, and a learned score at $\beta=18,L=16$. All use $h=0.005$ and matched step counts, with terminal Metropolis adjustment. All recover the plaquette, yet **none** reaches the charge reference at the shorter duration. Both annealed methods help charge relaxation. The difference narrows with more steps. Matching update counts leaves out the very different work per drift evaluation.
* [Fig. 17 and Eqs. (96)–(99)](https://arxiv.org/pdf/2611.03530#page=18) discriminate dynamics by the difference of products of neighboring traced plaquettes with one orientation reversed. The difference vanishes for the factorized one-plaquette law (open boundaries or the large-volume argument used there). It develops during diffusion. Merely varying the Wilson coupling cannot reproduce that intermediate law under the factorization hypothesis. This structural difference alone cannot rank the endpoint sampling efficiency.

## Implementation and scaling

The [production loop](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_diffusion_model.py#L256-L303) uses the same $\beta/\beta_0$ multiplier at the old and trial fields on learned steps. The final outer iteration uses the analytic action gradient even when the option named "analytic_action_step" is false, as the flag shortens the loop while the test uses its new last index. Before the adjustment threshold proposals are unconditional. The [adjustment](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_diffusion_model.py#L177-L216) sums over both lattice directions and links of each field. It uses a principal logarithm. The [companion's exact extension and its practical difference](maala-branches.md) require separate attention.

A useful device split first considers independent trajectories at fixed model, keeping the per-field score and accept calculation local. At fixed GPU memory a batch also competes with intermediate channels, old and new links, and both endpoint scores. Sharding a field adds repeated communication for neighbor transport and global decisions. The loop requests a host copy of the acceptance statistic on **every adjusted update**. Deferring that copy in a path where history is used only for reporting could remove synchronization without changing the accept sequence. Its exposed cost is unmeasured. Independent generation from a common learned model addresses serial correlation between trajectories. It cannot remove a common error from finite path length or model training. For choosing a method, the relevant baseline includes the cheaper unlearned anneal at matched charge error, including training, the number of remaining outputs, and uncertainty across trained models.
