# What can a scheduler change without changing the ensemble?

[HMC](hmc.md) · [Trajectory call paths](trajectory-code.md) · [Markov-time measurement allocation](design-chain-allocation.md) · [Production groups](campaign-groups.md)

An adaptive library faces three distinct choices. It can change how a specified transition is evaluated, choose a different transition, or change which states are measured. The distinction is consequential even with exact arithmetic, perfect convergence and negligible scheduling cost.

## 1. A fast choice among exact updates can bias the chain

Let $K_i$ each preserve a target $\pi$. A fixed mixture preserves $\pi$ by linearity. A prescribed sequence independent of the states also preserves a stationary initial law at every step, though mixing and error analysis can change. With probabilities $w_i(x)$ depending on the field, the condition is instead

$$
\sum_i\int \pi(dx)w_i(x)K_i(x,dy)=\pi(dy).
$$

For reversible components the density relative to $\pi$ on the left is $\sum_i K_i w_i(y)$. Normalization of the weights at $y$ alone does not imply the required identity. For instance let the target be uniform on two states and each kernel flip with probability $p_i$ and otherwise stay, with $0<p_i<1$. Both are ergodic and reversible. Choosing kernel 0 at state 0 and kernel 1 at state 1 gives stationary mass $p_1/(p_0+p_1)$ at zero. This discrepancy survives arbitrarily many observations. A predictor of solve time can create the same logical problem if it acts as a state proxy and changes the transition.

There is published machinery for this case.

* [Maire and Vandekerkhove, Algorithm 1 and Proposition 1](https://arxiv.org/pdf/1806.09000) draw $i$ with probability $w_i(x)$, use a reversible $K_i$ to propose $y$, then accept with $\min(1,w_i(y)/w_i(x))$. The off-diagonal flux has the symmetric factor $\min(w_i(x),w_i(y))$. A deterministic region selector can reject every crossing of its own region boundary, preserving the law while destroying exploration.
* [Their Algorithm 2 and Proposition 6](https://arxiv.org/pdf/1806.09000) combine selection and Metropolis correction under their MH hypotheses. If the original ratio is $r$ and the selection ratio is $s$, $\min(1,rs)\geq\min(1,r)\min(1,s)$. The asymptotic variance ordering under the theorem need not order wall times. The integrated rule may require expensive reverse selection information even on proposals that the base test would reject.
* [GIST, Theorem 3](https://arxiv.org/pdf/2404.15253) includes tuning parameters in an auxiliary-variable construction with a measure-preserving involution and the appropriate reverse conditional density. [AutoStep, Propositions 4.8–4.9](https://arxiv.org/pdf/2410.18929) separates almost-sure termination of step search from the expected number of scale trials. These are adjacent methods. Neither result establishes a distributed QCD gain.

For an extended HMC state $z$ and fixed-index volume-preserving involution $T_i$, the forward joint density is proportional to $\exp[-H(z)]w_i(z)$. If the index is preserved by reversal, the integrated acceptance is

$$
\min\{1,\exp[H(z)-H(T_i z)]w_i(T_i z)/w_i(z)\}.
$$

Changing the reverse index, state-dependent Jacobians or internal random paths requires their actual reverse law. Timing observations affected by hidden load and mutable caches do not in general supply an evaluable $w_i$. A learned choice based on the chain history is a further problem. The fixed mixture proof cannot be invoked by conditioning on a history that already reveals the current state.

## 2. Locate the decision in a real application

In the pinned MILC HISQ path [refresh, force and endpoint](trajectory-code.md) use distinct rational data and stopping parameters. The [final action and decision](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/ks_imp_rhmc/update_rhmc.c#L743-L765) compute the action before the HMC conditional. In the HMC build one random variate is broadcast, the ordinary exponential of the endpoint action difference is tested, and a rejection restores the links for positive step count and invalidates fermion links under the corresponding build flag. The alternate branch reports the difference. There is no selection-density term in that decision. This is consistent with its ordinary use. It would not automatically correct an added field-conditioned choice of trajectory parameters.

| Choice | Required distinction |
|---|---|
| Change a layout, communicator or backend | If the mathematical transition including the random law is unchanged, no index correction follows merely from placement. Verify reductions and their scopes. The [experimental QUDA volume analysis](hmc-volume.md) gives a static counterexample where an intensive plaquette was converted to an extensive term using the local volume. It is specific to that driver. |
| Vary the force approximation | A deterministic momentum kick by a function of the current coordinates is a shear. It can preserve volume and be inverted by the opposite kick even if its force is approximate. Symmetric composition, consistency of replay and the correct endpoint Hamiltonian still matter. [Chronological guesses](shift-history.md) can introduce hidden state. |
| Choose a whole integrator from the initial field | Reversing the endpoint may choose another map. A proper auxiliary selection rule, an invariant partition with sufficient communication between states by other moves, or a choice independent of the state is needed. |
| Stop when a diagnostic looks favorable | Even a gauge-invariant diagnostic does not ensure that the same path is accessible in reverse. [Subtrajectory tests](trajectory-length.md) and [prefix corrections](recycling-hmc.md) distinguish valid observations from biased intermediate samples. |
| Omit the test | [RHMD](rhmd.md) needs its own bias analysis. In this MILC branch the endpoint actions remain in the execution. Counting them as eliminated overstates the saving. |

A fixed proposal policy alone is insufficient when the implemented energy is wrong. Conversely changing the evaluation order of a force is not necessarily changing the proposal family in exact arithmetic. Rounding, solver history, different reduction trees and mixed precision make the scope of that equivalence an empirical and numerical question. [Reproducibility](trajectory-reproduction.md) and [roundoff](trajectory-roundoff.md).

## 3. A second selection effect at the output boundary

Suppose a chain in stationarity holds the last committed state $x$ while computing its successor. Write $m(x)$ for the mean holding time. In the Markov jump model of [Anytime Monte Carlo, Proposition 1 and Corollary 2](https://arxiv.org/pdf/1612.03319) the stationary clock-time marginal is

$$
\pi_{\rm clock}(dx)=\frac{m(x)\pi(dx)}{E_\pi m}.
$$

For an observable $O$ the shift is $\mathrm{Cov}_\pi(O,m)/E_\pi m$. If two equally probable states take mean times one and three, the slower one occurs with probability three quarters in a stationary wall-clock snapshot. A correct Metropolis step leaves this distinct effect untouched.

The theorem concerns the state occupied at a time, not the ordinary sequence of completed, indexed transitions. Saving the last state for restart differs from counting it as an independent draw at each deadline. Fixed-index thinning with repetitions on rejection differs from keeping only accepted proposals. In the latter case the embedded jump chain weights states by departure probability, under the usual stationary jump assumptions.

[Proposition 5](https://arxiv.org/pdf/1612.03319) gives a specific alternative with an additional chain and cyclic service. Under the paper's conditions the active chain carries the length bias and the remaining chains have the target product marginal at stationarity. The extra fields, independent random states, caches and transitions cost memory and time. Shared adaptive service or taking the first workers to finish does not inherit that theorem. Where the desired sample is already specified by trajectory index, retaining those indices avoids introducing the clock-time objective at all.

## 4. What the lattice data permit

[De Forcrand and Takaishi, Tables 1–3 and Fig. 5](https://arxiv.org/pdf/hep-lat/9606020) found mean adaptive steps only about 1.00–1.03 times the matched fixed steps in four small dynamical SU(3) cases, at 2.26–4.90 times the force evaluations per step. Their local surrogate correlated poorly with energy violation. [The conference report, §2](https://arxiv.org/pdf/hep-lat/9608093) summarizes the same failure. It is not a second trial. The reported choice to accumulate steps until passing a length threshold also needs a path-level argument separate from single-step symmetry.

A different comparison varies a prescribed trajectory length. [Meyer et al., Tables 1, 3 and 4](https://arxiv.org/pdf/hep-lat/0606004#page=7) report for the two-flavor Schrödinger-functional case a midpoint decay-constant integrated time of 14(4) versus 4.2(8) in MD units at lengths 0.5 and 2. Acceptance changes from 90% to 91%. At the central values, equal equilibrium variance and equal measurement cadence in MD units, the longer choice could cost up to about $14/4.2$ times as much **per MD unit** before losing that statistical advantage. The midpoint mass gives only $9.5/6.8$ by the same arithmetic and has substantial uncertainty. This is a conditional crossover, not a measured machine speedup. [Later pure-gauge data](https://arxiv.org/pdf/2604.01287#page=6) distinguish changes in prefactor from changes in critical exponent.

[Partial refresh comparisons](kramers-hmc.md) likewise show cheap steps with longer plaquette correlations and an unresolved light-mass regime. [Rational MD comparisons](rhmd.md) include a visible plaquette shift and flow scales compatible within larger errors. Neither result certifies a thermal subtraction whose bias is the difference of two shifts. Thus the strongest comparator for a proposed online controller is an already well-chosen fixed protocol at the same target accuracy, including trajectory length, determinant factors, precision, autocorrelation, and measurement interval.

## Design verdict

Keep three separate records of mathematical effect. The transition specifies the extended state, random draws, reversal, corrections and target action. Its execution specifies communicator ownership, solver history, precision and failure recovery. Sampling specifies the state index, retained repetitions, observable and deadline semantics. A performance cache may reuse facts about execution without silently introducing a new state-dependent transition or a new sampling law.

The high-value alternative to per-step search is to exploit existing replica histories to choose among complete protocols before a production segment with an appropriate equilibration policy. A state-dependent scheme merits consideration only if its corrected kernel remains usable and its expected remaining improvement in target variance times cost exceeds selection, reverse evaluation, discarded work and setup. The first distinguishing evidence is which cost dominates in the existing protocol and which observable actually mixes slowly. A high acceptance rate or a faster rank-local force cannot supply either answer.
