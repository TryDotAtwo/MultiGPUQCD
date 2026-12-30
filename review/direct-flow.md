# Independent gauge proposals with noisy fermion weights

[Review](README.md) · [Correlated pion ensembles](pion-cost.md) · [Stochastic defect paths](defect-flow.md) · [Allocating paths per field](defect-planning.md)

## What the sampling tests established

A proposal draws $U\sim q_g$ and, conditional on the same $U$, auxiliary fields $\phi\sim q_f(\cdot\mid U)$. The exact target has marginal $p_g$ and conditional $p_f$. This factorization lets the gauge model, auxiliary model and fermion determinant representation change separately. The correction still has to represent the intended measure.

* [Abbott et al., Sec. IV A and Figs. 2–4](https://arxiv.org/pdf/2207.08945#page=8) trained a joint model in the two-dimensional Schwinger model. At $L=16$ with even–odd reduction and three Hasenbusch splittings, four auxiliary models and a gauge model gave about 5% joint weight ESS, 35% marginal ESS and 18% independence Metropolis acceptance. Those are three distinct diagnostics. Across 40k-field tests the mean condition number fell from about 960 to 195 with even–odd reduction, with extremes still of order $10^5$. In the four-factor example each measured maximum was below 100. These are samples from different trained proposals. Splitting simplifies a conditional target while adding channels, networks, work and live fields. The same paper's [2D SU(3) experiment](https://arxiv.org/pdf/2207.08945#page=10) at $16^2,\beta=6,\kappa=0.265$ gives about 3% joint ESS and 8% acceptance after 54k training steps with one split.
* [The 4D QCD demonstration, Sec. 3 and Fig. 2](https://arxiv.org/pdf/2208.03832#page=4) used $N_f=2$, $4^4,\beta=1,\kappa=0.1$. A Haar prior with 48 gauge layers was trained first, then a Gaussian conditional with 36 pseudofermion layers. The training regulator in $DD^\dagger$ was removed at evaluation. Fractional weight ESS was about 0.1 with **512 conditional draws per gauge field**, versus at most about $10^{-4}$ by directly weighting 65k Haar draws with exact determinants. The latter is a base-distribution comparison.
* The authors compared 65k weighted proposals with a Chroma HMC ensemble of 65k, eight streams, an initial 500 trajectories per stream discarded, length 0.5, five leapfrog steps, about 95% acceptance and thinning by ten for comparison. They found agreement for the plaquette, Polyakov loop, point-source pion correlator and clover charge after Wilson flow to $t/a^2=4$. The nominal 6.5k effective samples on either side do not fix the relative covariance of these observables or the time to a given error. There is no inference to physical-mass four-dimensional production cost here.
* [The later learned-loop comparison, Fig. 1](https://arxiv.org/pdf/2502.00263#page=5) moved from about 20% to almost 80% ESS on the $4^4,\beta=2$ **pure-gauge** plaquette target. In the same proceedings, Sec. 3 changes the problem to correlating nearby ensembles for a derivative. Neither number measures an improvement over the above dynamical independent sampler.

## What can actually be parallelized

Take normalized ratios $w=p_g/q_g$ and $r=p_f/q_f$, with absolute continuity and finite required moments. Write $v(U)=\operatorname{Var}(r\mid U)$. For $m$ conditionally independent draws the ratio $W=w\sum_i r_i/m$ has mean one. Evaluation of the product can cancel unknown marginal normalizers, up to one constant common to all proposals. [Appendix A of the joint-model paper](https://arxiv.org/pdf/2207.08945#page=11) implies

$$
e_m^{-1}=\mathbb E_q W^2
=\mathbb E_{q_g}\big[w^2(1+v/m)\big].
$$

For self-normalized independent proposals and a deterministic gauge observable $O$, the corresponding asymptotic covariance per proposal is

$$
\Sigma_m=\mathbb E_{q_g}\big[w^2(1+v/m)(O-\mu)(O-\mu)^\dagger\big],
\qquad \mu=\mathbb E_{p_g} O .
$$

This follows by linearizing the ratio of sums. At fixed $U$, adding draws only reduces the term with $v$. If $w^2(O-\mu)(O-\mu)^\dagger$ already dominates, the marginal model or a different estimator can change the result much more. Shared noisy measurements of $O$ require the joint influence function. These expressions do not describe autocorrelations of an accept–reject chain.

Whole proposals can run independently on devices. Splitting conditional draws across groups instead replicates or shares $U$, its setup and any common factors, then combines **sums and counts** before forming one field weight. Unequal partitions make an unweighted mean of group means unsafe. A per-draw determinant split requires a product over the monomials in the intended joint draw. If the factors use independent banks of noise, a product of bank means is a different, also unbiased estimator with a different variance. Shared noise needs its own argument. Device memory may favor streaming or spatial decomposition of a single solve. The choice depends on the measured marginal and conditional costs, live fields, collective traffic and the remaining error requirement.

## Two implementation traps

For independence Metropolis, let $Q$ include the gauge and all auxiliary proposals. The extended target $WQ$ has gauge marginal $p_g$. The transition with acceptance $\min(1,W'/W)$ is reversible since the accepted pair measure is $Q(dx)Q(dy)\min(W(x),W(y))$. On rejection **keep the old realized weight**. Saving that scalar suffices for this acceptance test when the rest of the state need not access the old auxiliaries. See [Andrieu and Roberts, Table 1 and Sec. 1](https://arxiv.org/pdf/0903.5480#page=3).

Two exact checks illustrate what can go wrong in a parallel scheduler.

1. Suppose both proposal and target are uniform on two states. At state 0 the noisy ratio is 1. At state 1 a fresh draw gives $1/2$ or $3/2$ with equal probability. Recomputing both denominators and numerators with fresh noise gives transition probabilities $P_{01}=3/8$, $P_{10}=5/12$, hence invariant mass $9/19$ on state 1. Under the extended target the two noises at state 1 have probabilities $1/4,3/4$, restoring equal flux.
2. Choosing $m=m(U)$ before any conditional draws is valid under the same conditional-mean argument. Stopping after a first $3/2$ and otherwise averaging the first and a second draw gives conditional mean $9/8$ at state 1. Even retaining this weight produces the wrong marginal. A separate pilot may select the count if the final estimator is conditionally unbiased given the pilot. Updating a proposal during a chain requires a separate invariance or adaptation argument.

These are algebraic counterexamples for candidate implementations, without attributing either shortcut to the cited codes.
