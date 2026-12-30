# What did four-dimensional diffusion sampling buy?

[Review](README.md) · [Learned actions](fixed-point-action.md) · [Independent proposals](direct-flow.md) · [Population correction](transport-population.md)

[The SU(N) diffusion study, Sec. III D and Figs. 5–6](https://arxiv.org/pdf/2605.06134#page=14), tests **pure Wilson SU(3) on $4^4$**. At each coupling the authors train on 4,096 HMC configurations for 300 epochs. Four Wilson loops are the primary tests. The work comparison counts staple evaluations. It omits the production of the training ensemble, training itself, non-staple overhead, and any correction to the target measure.

| Coupling | Learned score and reverse procedure | Result and comparator |
| --- | --- | --- |
| $\beta=3$ | Four layers, channels $1,4,4,4,1$, one RK4 step | Four loops within one quoted standard deviation. Roughly five trajectories of ten leapfrog steps by staple count, compared to an assumed ten trajectories for HMC thermalization. |
| $\beta=6$ | Six layers, 21 input channels summed across layers, 20 RK4 steps | ODE alone costs $20\times4\times21/15=112$ trajectory equivalents. Reverse evolution misses the $2\times2$ loop by up to about 40% even after reducing step size. |
| $\beta=6$ with stochastic correction | HMD after each of the first 19 steps | About 511 equivalents in total versus 60 HMC trajectories of 15 steps each in the figure. The increment is 399 equivalents. Even eliminating that entire increment would leave the predictor above the displayed HMC trajectory count. |

A hot-start thermalization allowance is a different quantity from the integrated correlation time of a retained observable along a production chain. Neither reference fixes the cost of measuring topology at specified error. A [Langevin comparison](https://arxiv.org/pdf/2605.06134#page=18) at signal-to-noise parameter 0.1 favored HMD in this setting. The study explicitly leaves dependence on both correctors' parameters open.

## Public implementation boundary

* The [reverse loop](https://github.com/jkomijani/lattice_ml/blob/08908b47c65e526532d8914b9f960f9c3131f332/src/lattice_ml/diffusion/gauge/_lie_diffusion_model.py#L201-L254) evaluates the [learned drift](https://github.com/jkomijani/lattice_ml/blob/08908b47c65e526532d8914b9f960f9c3131f332/src/lattice_ml/diffusion/gauge/_lie_diffusion_model.py#L256-L306) at decreasing times and uses the SDE integration interface.
* The [general ODE loop](https://github.com/jkomijani/lattice_ml/blob/08908b47c65e526532d8914b9f960f9c3131f332/src/lattice_ml/integrate/_odeint.py#L168-L219) supports a corrector callback after each predictor except the last. The [denoising SDE path](https://github.com/jkomijani/lattice_ml/blob/08908b47c65e526532d8914b9f960f9c3131f332/src/lattice_ml/diffusion/gauge/_lie_denoising_sdeint.py#L126-L158) has its own Langevin correction. Selecting reverse integration alone is insufficient to specify which combination ran.
* The [HMD callback](https://github.com/jkomijani/lattice_ml/blob/08908b47c65e526532d8914b9f960f9c3131f332/src/lattice_ml/diffusion/gauge/_lie_corrector.py#L90-L111) fixes score time, draws a traceless anti-Hermitian momentum, executes symplectic evolution and returns the field. This matches the absence of a Metropolis step in [Algorithm 3](https://arxiv.org/pdf/2605.06134#page=11). A learned score need not be the gradient of an exact log density.

These components support batched PyTorch operations. They do not establish a multi-rank, spatially distributed run of the paper's sampler. The [code statement](https://arxiv.org/pdf/2605.06134#page=18) distinguishes the public components from the gauge-equivariant U-Net withheld at publication. Treat the existence of a generic callback separately from a reproducible run at the reported parameters.

## What the direction of integration can change

Let $\pi$ be the target, $H$ the product Haar law and $T$ the exact **learned** forward ODE map, assumed measurably invertible between endpoints. The reverse law is $q=T^{-1}_*H$. A change of variables gives

$$
 d_{\rm TV}(\pi,q)=d_{\rm TV}(T_*\pi,H),\qquad
 D_{\rm KL}(\pi\Vert q)=D_{\rm KL}(T_*\pi\Vert H).
$$

For total variation, sets in one space correspond bijectively to sets in the other. For KL, the common Jacobian cancels in the density ratio. Thus terminal mismatch can look negligible for the forward loops and large for the reverse loops without increasing either of these divergences. A reverse loop $O$ tests $O\circ T^{-1}$ at the terminal endpoint. A few simple loops there need not probe that function. In particular $|\pi O-qO|\le(\sup O-\inf O)d_{\rm TV}$ for real bounded $O$. A relative discrepancy alone gives no such absolute scale. At a singular time endpoint or with a reverse solver that is not the actual inverse, the equalities require a separate argument.

An exact target-invariant HMC kernel $K$ applied $m$ times after an approximate start yields $qK^m$, with $\pi K^m=\pi$. These identities do not imply $qK^m=\pi$ for fixed $m$. For example, a two-state reversible kernel with flip probability $a$ at a uniform target contracts an initial imbalance by $(1-2a)^m$. The distinction matters when interpreting the paper's [suggestion of a few terminal HMC steps](https://arxiv.org/pdf/2605.06134#page=11). A valid whole-proposal accept/reject ratio or correctly weighted path is a different route.

## An alternative changing the prior

[Abbott et al., Sec. 4.1 and Fig. 4](https://arxiv.org/pdf/2404.10819#page=7) double coarse directions from a Haar $2^4$ prior to a periodic $4^4$ lattice, followed by a fine flow with 48 coupling layers for U(1) or 64 updates for SU(3). Adding multiscale structure lowers their estimated KL relative to a deliberately small fine flow alone, especially at larger $\beta$. The shared estimate of $\log Z$ within each coupling allows comparing differences. It does not give an independent absolute calibration of the divergence. The assumption of independence at a given scale conditional on the coarser ones limits expressivity. Replacing an initial law, improving the score and correcting residual weights address different errors. Neither these KL comparisons nor the loop study establishes a time ranking with dynamical quarks.
