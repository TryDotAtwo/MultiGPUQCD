# When a reversible integrator fails a numerical test

[Review](README.md) · [Hybrid Monte Carlo](hmc.md) · [Trajectory replay](trajectory-reproduction.md) · [Force implementations](trajectory-code.md) · [Solver precision](precision-and-reductions.md) · [Statistics](statistics-and-master-fields.md)

The literature contains apparently opposing assessments of single precision. The experiments vary **which operations** are rounded, whether the integrator is stable, and what is tested. Numerical reversibility, the energy change used to accept a proposal, and the bias and variance in an ensemble average have separate diagnostics.

## The cost of taking a larger step

[De Forcrand and Takaishi, 1996, Eqs. 10–19 and §3](https://arxiv.org/pdf/hep-lat/9606020#page=4) compared two short steps with a long one and symmetrized the local error estimate between the endpoints. For a reversible underlying integrator and a uniquely determined step satisfying the symmetric equation, exchanging endpoints gives the same step magnitude. In the actual trial the previous step initializes the iteration. They solve the **error equation** within 5% and estimate a possible forward versus backward step difference of order 1%. They accumulate steps until the requested trajectory length is exceeded.

In [Tables 1–3](https://arxiv.org/pdf/hep-lat/9606020#page=12), the standard step is interpolated at equal acceptance and matched mean trajectory length. The adaptive method spends four force evaluations per trial for an advance of two steps. The last column therefore counts twice the average number of trials.

| Dynamical SU(3) case | Mean adaptive step divided by matched fixed step | Force cost per step in fixed-step units |
|---|---:|---:|
| $4^4,\ \beta=0,\ \kappa=0.215$ | 1.016(15) | 4.50 |
| $4^4,\ \beta=0,\ \kappa=0.230$ | 1.029(22) | 4.90 |
| $4^4,\ \beta=5.4,\ \kappa=0.162$ | 1.0(1) | 2.26 |
| $8^4,\ \beta=0,\ \kappa=0.215$ | 1.00(3) | 2.30 |

There was little headroom even before accounting for the extra force evaluations. The authors also found weak correlation between the local error and energy violation. This is a negative work comparison for this controller on small lattices. The symmetry argument for a single step alone does not establish phase-space volume preservation or detailed balance of a trajectory with a history-dependent start and stopping rule.

An instructive adjacent result is [Okudo and Suzuki, 2017, §§4–5](https://www.jstage.jst.go.jp/article/jsiaml/9/0/9_33/_pdf/-char/en#page=3). Their explicit scheme preserves volume in an **extended** state. A step-control variable has its own density in the acceptance ratio. Its uniform interval in the experiment was set by preliminary runs. At equal step count and similar acceptance, mean effective sample size for a function of the first coordinate rose from 9.2 to 15.0, with 13.0 versus 14.0 s per 10,000 samples. Their example is a 200-dimensional two-Gaussian mixture. It changes both the transition and the endpoint of the comparison. It provides no measurement for dynamical gauge fields. [Differentiating integrator parameters across trajectories](differentiable-tuning.md) is another distinct question.

## Precision of a trajectory versus precision of the decision

[Liu, Jaster and Jansen, 1997, §5](https://arxiv.org/pdf/hep-lat/9708017#page=13) started two evolutions on common configurations. The 32-bit program retained **64-bit scalar products and sums over the lattice**. The reference used 64-bit arithmetic throughout. The paired comparison in this section uses SU(2). Its results should be distinguished from the paper's Lyapunov exponent studies.

* The discrepancies of the selected observables did not show strong growth with volume in these tests. The authors discuss the limited distance over which information may have travelled.
* For the dynamical theory their [Eq. 20](https://arxiv.org/pdf/hep-lat/9708017#page=17) instead compares $\langle|\Delta H_{32}-\Delta H_{64}|\rangle/\langle|\Delta H_{64}|\rangle$. Over 100 trajectories with just ten steps of 0.02 it was about 0.08%, 0.18% and 0.70% on $8^4,12^4,16^4$. The quoted roughly 5% on $32^4$ is an extrapolation. Even a measured ratio of this kind would not give the percentage of changed accept/reject decisions or a measured bias in a mass.

[Joó et al., 2000, §§II E and III G](https://arxiv.org/pdf/hep-lat/0005023#page=10) varied the solver criterion on ten starting configurations with two clover-improved Wilson flavours, $16^3\times32$, $\beta=5.2$, $c_{\rm SW}=2.0171$, $\kappa=0.1355$. They used BiCGStab followed by restarted CG. The stopping quantity was the **recursively accumulated** relative CG residual. Two different scans are relevant.

| Varied | Held or matched | Result and limit |
|---|---|---|
| Solver target $r$ | Step $1/180$ | [Fig. 5](https://arxiv.org/pdf/hep-lat/0005023#page=12) has a shallow minimum near $5\times10^{-6}$, about 0.75 of the cost at $10^{-7}$. Acceptance falls sharply above $10^{-5}$. Cost here is total solver iterations divided by acceptance. The study explicitly lacks autocorrelation estimates. |
| Step and then quark mass | Length $175/180$ in the step scan | [Figs. 8–10](https://arxiv.org/pdf/hep-lat/0005023#page=18) locate onset of instability between 0.0105 and 0.0110 at the quoted parameters. A step of 0.012 becomes stable on lowering $\kappa$. In a separate comparison the instability persists in double precision. |

Their favourable assessment of single precision is confined to a stable region and includes a warning about conditioning at lighter masses. The paper's high-order stability analysis of a harmonic oscillator is a model result. Neither the empirical residual nor the step threshold transfers to an arbitrary action.

## Which parts of a GPU update were changed?

[Bonati et al., 2011, §4.4](https://arxiv.org/pdf/1106.5673#page=11) used two degenerate staggered flavours, $am=0.01335$, $\beta=5.264$, $16^3\times4$ and $32^3\times4$, two pseudofermions and a multiscale 2MN integrator. Rational degrees were 8 for molecular dynamics and 15 for the Metropolis calculation. The runs had order $10^3$ unit trajectories per test. Reversing momenta at time one and integrating to time two gave RMS gauge and momentum return errors $\Delta C$ and $\Delta M$ per degree of freedom, with the sign of the momentum reversal included.

At the larger volume their MP1 settings used single-precision MD inversions with target $10^{-3}$ and double-precision Metropolis inversions with target $10^{-9}$. The [comparison in Eqs. 16–17](https://arxiv.org/pdf/1106.5673#page=15) kept single-precision momentum storage.

| Update arithmetic | $\Delta C$ | $\Delta M$ |
|---|---:|---:|
| Original | $4.73\times10^{-6}$ | $1.13\times10^{-5}$ |
| Gauge and momentum updates in double precision | $8.74\times10^{-7}$ | $2.08\times10^{-6}$ |

The authors report negligible overhead for that change. Across the inverter settings the return defects differed at about the 1% level and tracked the total number of gauge updates in the additional step scans. In contrast, the larger-volume Metropolis calculation was sensitive to precision in the endpoint solves. The [separate multi-GPU timings](history.md) do not measure the return error as a function of device count.

[Dürr et al., BMW, physical-point simulations, §2](https://arxiv.org/pdf/1011.2711#page=6) describe quadruple-precision MD updates aimed at reversibility to double accuracy, alongside a mixed-precision solver for a twice HEX-smeared clover action. That is a production arithmetic choice. The account supplies no matched comparison with the staggered GPU test above.

## What could the ensemble have detected?

[Urbach, §V](https://arxiv.org/pdf/1710.07526#page=14) deliberately rounded pure SU(2) trajectories. Deviations of $\langle e^{-\Delta H}\rangle$ from unity became visible around a standard deviation of the round-trip energy defect $\delta\Delta H$ of 0.1 at the available statistics. The paper explicitly anticipates sensitivity below that value at higher statistics. The plaquette and selected Wilson loops did not show a significant discrepancy even where the energy diagnostic did. Varying the coupling at fixed site count and approaching the continuum at fixed physical volume gave different trends.

Thus three superficially similar numbers can refer to a relative discrepancy **between arithmetic versions**, an RMS **return error in fields**, or a **spread of return errors in energy**. None is a universal tolerance. The evidence above also leaves open the dependence of physics errors on rank count and reduction order for a fixed modern production trajectory. [Replay tests](trajectory-reproduction.md), [distributed Hamiltonian normalization](hmc-volume.md) and [solver reliability](precision-and-reductions.md) cover different failure modes.
