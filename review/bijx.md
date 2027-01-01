# From a single SU(3) matrix to lattice flows

[Review](README.md) · [Trivializing maps](trivializing-cost.md) · [Missing modes](missing-modes.md) · [Fermion weights](direct-flow.md) · [Multiscale comparisons](diffusion-cost.md) · [Defect flows](defect-flow.md)

The [lattice software directory](https://lattice-software.github.io/list/static/) lists Bijx under simulation. The package and related papers provide evidence at several scales. A change of target, even on the same group, can make two reported percentages incomparable.

## Which density is actually fitted?

[Gerdes and Cheng, JOSS 10, 9521, pp. 2–3](https://joss.theoj.org/papers/10.21105/joss.09521.pdf#page=2) demonstrate a continuous flow from Haar measure for a **single** matrix $U\in\mathrm{SU}(3)$. A potential built from invariant features generates the vector field. Write $F(U)=\sum_{i=1}^3 c_i\,\mathrm{Re}\,\mathrm{tr}(U^i)$ with $c=(0.17,-0.65,1.22)$.

| Record | Log density up to an additive constant |
|---|---|
| [Submitted paper source](https://github.com/mathisgerdes/bijx/blob/f88c8daa2ec5e3aac1d68c7c684e3ab93793e72a/paper/paper.md#L104-L111) and the journal equation | $-\beta F(U)$ |
| [v1.1.2 example parameters](https://github.com/mathisgerdes/bijx/blob/3a19928510ac479ad45c220614edde76b61db66c/docs/source/tutorials/su3-flow.ipynb#L57-L71) and [target evaluator](https://github.com/mathisgerdes/bijx/blob/3a19928510ac479ad45c220614edde76b61db66c/docs/source/tutorials/su3-flow.ipynb#L89-L109) | $+(\beta/3)F(U)$ with $\beta=9$ |
| [Gerdes et al., v2, Eqs. (1), (21) and Table I, target 1](https://arxiv.org/pdf/2410.13161v2#page=5) | $S=-(\beta/N)F$, $p\propto e^{-S}$, hence $+(\beta/3)F(U)$ at $N=3$ |

The [JOSS review record](https://github.com/openjournals/joss-reviews/issues/9521) identifies the paper branch and software version. The sign and scale difference survives in the source and is not a density normalization. At a common positive $\beta$ the two displayed densities differ. Matching them would require changing the parameter convention. The notebook agrees with the research paper on this point. The JOSS illustration alone does not identify the fitted law numerically.

The [notebook loss](https://github.com/mathisgerdes/bijx/blob/3a19928510ac479ad45c220614edde76b61db66c/docs/source/tutorials/su3-flow.ipynb#L525-L533) subtracts the target log density from the model log density. Its [stored output](https://github.com/mathisgerdes/bijx/blob/3a19928510ac479ad45c220614edde76b61db66c/docs/source/tutorials/su3-flow.ipynb#L611-L625) shows 94.15% for 1,000 proposal draws. The [weight diagnostic](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/utils.py#L274-L300) is

$$
e=\frac{(\sum_i w_i)^2}{n\sum_i w_i^2},\qquad w_i\propto p(U_i)/q(U_i).
$$

This is a sample estimate of weight overlap for that single-matrix problem. It cannot supply a Markov-chain autocorrelation, acceptance rate or time to a specified error on a lattice.

## What the package and tests cover

The later source supports [Haar sampling](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/lie.py#L149-L205) and [Lie derivatives](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/lie.py#L614-L744). Its [Crouch–Grossmann integration](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/bijections/continuous.py#L321-L353) advances a manifold state and log density, using a supplied vector field and a specified number of steps. The [transformed sampler](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/samplers.py#L63-L117) propagates densities forward and uses a reverse map for evaluation. Group preservation and accurate integration of log density are distinct numerical properties. A finite-step integration of the continuous density equation alone does not demonstrate the exact Jacobian of the discrete map.

The [lattice routine](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/lattice/gauge.py#L157-L243) forms oriented plaquettes in every coordinate plane, takes the real trace, sums over sites and multiplies by $\beta/N$. It uses [periodic array shifts](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/src/bijx/lattice/general.py#L10-L42) and vectorization over batches. The [gauge module tests](https://github.com/mathisgerdes/bijx/blob/f476c5b4a3d51cb4b2883a17cef8bd5501f211cd/tests/test_lattice_gauge.py#L22-L52) specify SU(2) action checks on $4^2$ under coordinate symmetries and $3^2$ under local gauge transformations. These are test definitions. The sources here do not supply a partition, inter-device trace or strong-scaling curve for these operations. The paper explicitly relates its Lie and integration infrastructure to Bijx. This does not identify every research run with the present software revision.

## Published comparisons on two-dimensional pure gauge fields

For the $16^2$ Wilson SU(3) target, the reported fractional weight ESS values are percentages. Rows follow the citations in the later comparisons, with the original values retained once.

| Method and evidence | $\beta=4$ | $\beta=5$ | $\beta=6$ | $\beta=8$ |
|---|---:|---:|---:|---:|
| [Boyda et al., discrete gauge-equivariant transforms, Table V](https://arxiv.org/pdf/2008.05456#page=12) | 88 | 75 | 48 | — |
| [Bacchio et al., Table I, perturbative next-order coefficients](https://arxiv.org/pdf/2212.08469#page=4) | 42 | 4 | <1 | — |
| Same table, gradient flow A, 14 parameters | 91 | 65 | 26 | — |
| Same table, gradient flow B, 420 parameters | 98 | 88 | 70 | — |
| [Gerdes et al., continuous equivariant flow, Table II](https://arxiv.org/pdf/2410.13161v2#page=6) | — | 86 | 76 | 23 |

The ordering of B and the more general continuous model reverses between 5 and 6 in the reported central values. There is no matched estimate of the uncertainty in their difference or end-to-end cost in this table. A dash is an absent comparison. The earlier rows reprinted in later papers are not independent replications.

* Boyda et al. use a minibatch of 3,072 during training and also examine errors of observables and repeats in a Metropolis chain in [§IV and Fig. 13](https://arxiv.org/pdf/2008.05456#page=14).
* Bacchio et al. initialize A from the [perturbative construction](https://arxiv.org/abs/0907.5491) and B from A, expanding from seven loops to 42 with spline coefficients. They use 20 third-order steps, a batch of 1,024 and checkpointing. The [implementation statement](https://arxiv.org/pdf/2212.08469#page=5) names Lyncs, QUDA and Cyclamen P100 GPUs. It supplies no simultaneous device count or strong-scaling measurement. The authors identify a transformed HMC force as future work there.
* Gerdes et al. allow a vector field beyond the gradient ansatz on a lattice. They start training with 40 second-order steps, 32-bit arithmetic and batch size 32, later switch to 64-bit and 128, and evaluate ESS with 40 third-order steps at 64 bits. [Appendix F](https://arxiv.org/pdf/2410.13161v2#page=12) uses 20,480-step independence Metropolis chains. At $\beta=5,6,8$ the SU(3) acceptance rates on $16^2$ are 78, 71 and 38 percent. They compare rectangular Wilson loops and a coincident Polyakov-loop correlator against analytic values. The correction requires the proposal density entering the ratio to correspond to the actual proposals.
* On $8^2$ at $\beta=8,12$, Table III reports 64 and 27 percent weight ESS versus 35 and 13 with a multiscale prior and 25 and 3 with a Haar prior followed by a flow. [Abbott et al., §3.2](https://arxiv.org/pdf/2404.10819#page=6) start the multiscale version at $2^2$ and use another fine flow. Their separate $4^4$ comparison uses a [different diagnostic](diffusion-cost.md). Even the $\beta=8$ result of 64% on $8^2$ and 23% on $16^2$ cautions against quoting a group and coupling alone.

## A different four-dimensional comparison

The [conference account](https://arxiv.org/pdf/2409.18861) and [Bulgarelli, Cellini and Nada, Table I and §§IV–V](https://arxiv.org/pdf/2412.00200#page=7) examine **stochastic** normalizing flows on four-dimensional pure SU(3) with the Wilson action. Their initial law is already thermalized at a smaller $\beta$. Each update combines one heat bath and four overrelaxations. The learned path adds invertible smearing layers. Here overlap refers to reweighting the path.

For $L/a=10,12,16,20$, they change $\beta$ throughout the volume from 5.896 to 6.037 or 6.02 to 6.178. Against ordinary nonequilibrium evolution the authors report about a factor two in steps at comparable overlap. The curves approximately collapse against steps divided by $(L/a)^4$ in **both** methods. This is empirical volume dependence over those ranges. It leaves the volume dependence of work per step and the machine decomposition unmeasured by that collapse.

Two qualifications change the interpretation. [Their cost discussion and negative control](https://arxiv.org/pdf/2412.00200#page=9) put the extra smearing around one quarter of an update in their implementation. Removing stochastic updates failed to yield satisfactory results for this simple layer, even when initialized from the stochastic flow. Training with 16, 32 and 64 steps transfers to longer schedules. Local layer losses omit downstream parameter dependence and reduce gradient storage. The authors saw no discernible degradation relative to whole-path training in their comparison. This supplies no general identity between gradients.

The authors say topology was still mobile in these ensembles. The later [defect calculations](defect-flow.md) change a localized boundary region and test susceptibility much closer to freezing. Their [cost and autocorrelation evidence](defect-cost.md) addresses another question. Neither the overlap percentages nor the step-count comparison establish a distributed wall-time advantage at fixed uncertainty in dynamical QCD.
