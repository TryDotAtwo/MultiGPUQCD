# How far does openQxD offload a twisted-mass HMC factor?

[Review](README.md) · [Published solver evidence](openqcd-and-tuning.md) · [Charged field reuse](openqxd-charge.md) · [Shifted grid](cstar-placement.md) · [HMC](hmc.md)

**Scope.** The public development source eb36e2ce contains QUDA calls within one unpreconditioned pseudofermion force and its action. Both branches explicitly set the twisted mass to zero. This supports a more specific statement than either “only a standalone solver” or “the general trajectory runs on GPUs”.

## Separate the records

[Gruber et al., §§4–6](https://arxiv.org/pdf/2502.02490#page=6) measure solves, including the cost context of a different host layout, and discuss ensemble generation as a next step. [Lattice 2026, software session, contribution 118](https://indico.global/event/16565/sessions/23995/) lists work on accelerating HMC in openQxD using QUDA. It does not identify the pinned source below or establish a time per accepted trajectory. The [development README](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/README.md#L110-L125) identifies a measurement utility. Its example alone misses a separate path in the code.

The [main build](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/main/Makefile#L22-L31) makes QUDA optional. When enabled, [qcd1 initializes the interface](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/main/qcd1.c#L648-L659) before reading the actions and solvers. [The solver reader](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/flags/solver_parms.c#L288-L334) obtains a per-ID handle and adopts its tolerance. The relevant routines for the unpreconditioned TM1 factor are

| Stage | Call | Inside the inspected path |
|---|---|---|
| Refresh | [setpf1](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/update/hmc.c#L671-L680) | [Sample the Gaussian and apply the requested mass](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L163-L192). The returned initial action is the noise norm squared. |
| Molecular dynamics | [force1](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/update/mdint.c#L683-L701) | [Set the mass to zero and perform two QUDA inversions](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L480-L506) with spin transformations. The branch also calls the host Wilson operator. |
| Force assembly | [Tensor and vector contributions](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L512-L531) | The surrounding implementation forms clover and hopping forces for SU(3) and U(1). Offloading the two inversions does not remove these calls. |
| Endpoint | [action1](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/update/hmc.c#L751-L759) | [Set the mass to zero, solve once and take a squared norm](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L613-L642). |

The even–odd branch calls force4/action4. The conclusions for TM1 do not describe all rational factors, other forks, later releases or every use of the library. In particular the $\mu$ here is a twisted mass parameter, distinct from a chemical potential and from the quark electric charge.

## Why a force check can miss a changed action

The [specified action](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L28-L46) is

$$
S_\mu=\phi^\dagger(D^\dagger D+\mu^2 I)^{-1}\phi.
$$

Suppose the nonzero-$\mu$ path above is selected, $D$ is invertible and the zero-mass solver is exact. For $A=D^\dagger D$ the difference at any unchanged gauge field is

$$
S_0-S_\mu=\mu^2\phi^\dagger A^{-1}(A+\mu^2 I)^{-1}\phi.
$$

This is strictly positive for nonzero $\phi,\mu$. On an eigenmode of $A$ with eigenvalue $\lambda$, the ratio of actions is $1+\mu^2/\lambda$. Decreasing the solver residual cannot remove the change. Even without evolving any links, a refresh constructed for $S_\mu$ and an endpoint evaluated as $S_0$ need not agree. A force comparison against the derivative of that same zero-mass endpoint could still be internally consistent.

[The development check](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/devel/forces/check6.c#L151-L170) includes a fourth solver when QUDA is enabled. [Solver 3](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/devel/forces/check6.in#L56-L75) is a QUDA multigrid case and [the selected mass for it](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/devel/forces/check6.c#L239-L261) is zero. This is appropriate for the implemented restriction. Such a check cannot establish nonzero-$\mu$ support. I have not identified a production run that made the inconsistent choice. A plan selector should restrict this branch to its supported mass and use a compatible solver otherwise, retaining the original action and requested tolerances.

## Two further implementation boundaries

* The two force calls write to status and status plus one. The local post-solve check at [this site](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L487-L501) tests only the first slot. In [the upstream QUDA interface](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/openqcd_interface.cpp#L1822-L1876) a failed true-residual criterion can return a negative status for the corresponding source. In that protocol, a successful first solve cannot certify the second. A downstream counter is not a substitute for checking before consuming the solution.
* The branch [reserves one pair of work fields](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/forces/force1.c#L216-L224), releases a reservation at line 496, consumes the aliases again and reaches the common release at line 530. [The workspace stack](https://github.com/ChristopherBignamini/openQxD-devel/blob/eb36e2ced3ebc5027937bb06bc0c405b4cbad08a/modules/utils/wspace.c#L861-L909) discards the last reservation, clears its pointer slots and returns zero on an empty stack. This does not immediately erase the underlying spinor storage. A call with no outer reservation and no intervening reuse can retain the numerical values. With an outer reservation the second release can pop the caller's block. The lifetime needed for the final contractions extends to their last use.

These observations sharpen the measurement boundary. An offload decision needs the number and type of solves, host transformations, gauge and clover changes, force assembly, acceptance and autocorrelations. A speedup of the background-field inversion alone cannot decide that comparison.
