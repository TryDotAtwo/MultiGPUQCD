# Global energies and local Metropolis draws

[Review](README.md) · [Trajectory correctness](hmc.md) · [Distributed action](hmc-volume.md) · [Domain algorithms](domain-hmc.md)

**Reducing the Hamiltonian and agreeing on the transition are separate operations.** An early multi-rank pure-gauge example in Lyncs-QUDA performs the first and leaves the second to a Python random draw on each process. Even perfectly matched marginal acceptance rates on all ranks can give a nonstationary chain. A later change to the path interface also matters when trying to reproduce the example.

## What was measured

[Yamamoto et al., Lattice 2022, §§3–4](https://arxiv.org/pdf/2212.06657#page=4) illustrate pure-gauge HMC, with plaquette histories on lattices from $16^4$ to $48^4$ including $32^3\times64$. On a Xeon Gold 6130 machine equipped with two P100s the $48^4$, $\beta=6.475$ profile covers 100 HMC steps, 421 s including 17.6 s of setup. The authors assign 1.2% overall and 0.3% of the repeated phase to the Python interface. CuPy computations, including momentum work, are separate. The profile is neither a device timeline nor evidence for using both GPUs in each reported interval.

[Fig. 8 and §4.3](https://arxiv.org/pdf/2212.06657#page=8) instead concern JUWELS Booster with four A100s per node. A single-GPU size sweep and strong scaling at $72^4$ up to four GPUs show a departure from ideal scaling. Time per molecular dynamics unit, plaquette thermalization and the host profile are different observations. None gives the joint law of acceptance decisions. No run manifest tying those figures to the exact revisions below was identified here.

## Follow the revisions

1. [The July 2022 change enabling multiple ranks](https://github.com/Lyncs-API/lyncs.quda/commit/2789075eaf601a9ee57e779d3a55437348262d61) [partitions a global volume](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/examples/hmc.py#L274-L305), constructs a [Cartesian communicator](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/lyncs_quda/lib.py#L254-L259) and calls HMC in a loop. [The helper](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/examples/hmc.py#L51-L100) calls a sum reduction for the action and uses a momentum norm. Follow [the real trace sum](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/lyncs_quda/gauge_field.py#L398-L407), [ten-component momentum norm](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/lyncs_quda/gauge_field.py#L529-L541) and [communicator allreduce](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/lyncs_quda/lattice_field.py#L412-L415). The [drift allocates a fresh field](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/lyncs_quda/gauge_field.py#L719-L741) when no output is supplied, so choosing the old or proposed field matters. The [import](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/examples/hmc.py#L5-L11) and [decision](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/examples/hmc.py#L209-L226) use the standard random function and return a local field without broadcasting the result. The July [path call](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/lyncs_quda/gauge_field.py#L659-L683) uses a shared path list with the last flag false. Its [companion patch](https://github.com/Lyncs-API/lyncs.quda/blob/2789075eaf601a9ee57e779d3a55437348262d61/patches/gauge_force.patch#L171-L189) selects paths by initial direction inside the kernel.
2. [October 2022](https://github.com/Lyncs-API/lyncs.quda/blob/59ce7d1e6b97213eb5e870cf13be9c56b0c1165a/examples/hmc.py#L300-L338) and [develop at e29e727](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/examples/hmc.py#L294-L337) add a logging path with an unbound name in the argument expression for the experiment. In an ordinary standalone module, reaching that expression fails before the loop. The unity option also calls a different name from [the defined initializer](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/examples/hmc.py#L59-L69). Neither issue applies to a caller that directly uses the HMC class with its own setup.
3. The later [helper](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/examples/hmc.py#L28-L57) generates the six pairs $\mu<\nu$. At e29e727 the default [summed-path mode](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L724-L742) goes through [grouping](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L788-L796) and [requires identical per-direction coefficient and length lists](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L676-L691). The initial-direction counts are $3,2,1,0$. The first action therefore fails that check even if the logging name is supplied. This particular check is absent from the July path above. The [later transition class](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/examples/hmc.py#L208-L225) still has the same local draw. To reason about it separately, supply a compatible helper or consider the earlier interface.

[Python's random documentation](https://docs.python.org/3/library/random.html#random.seed) describes the module instance and default seeding. The helper's [Gaussian field seed](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L532-L545) is a different stream. No common Metropolis stream or collective decision appears in these scripts. External synchronization of streams can change the conclusion. Independence of actual jobs is not established by the code.

## How a small control-flow difference enters a Wilson loop

Condition on a global proposal and a shared finite $\Delta H$, with $a=\min(1,\exp(-\Delta H))$. For $P$ independent uniforms the probability of a mixed field is

$$
1-a^P-(1-a)^P
$$

when one means a mix of decisions and both candidate fields differ on every part. Each interface between distinct ranks has discordance probability $2a(1-a)$. With correlated streams this probability is $2(a-\Pr(A_i=A_j=1))$ for equal marginals. It vanishes under a common draw. Local acceptance counters have identical expectations in all these cases.

Here is an exact stationarity test with SU(3) links, including the distributional effect of the boundary. Use a periodic Wilson gauge lattice with even spatial length in $x$ and two time slabs, each thick enough to contain links away from its two boundaries. Let $A=L_xL_yL_z$, $\beta>0$ and $Z=\mathrm{diag}(-1,-1,1)$. Start at the unit field. The full proposal changes every $x$ link to $Z$ and one interior $y$ link in slab one to $W=\mathrm{diag}(e^{i\phi},e^{-i\phi},1)$, with $0<\phi<\pi$. The uniform $Z$ background is flat. The six plaquettes of the defect cost a total $\delta=4\beta(1-\cos\phi)$. At a boundary between different $x$ backgrounds each $xt$ plaquette costs $4\beta/3$ because $\operatorname{ReTr} Z=-1$. Thus one mixed pair incurs $C=8\beta A/3$ from two interfaces. Choose both time neighbors of the defect inside slab one.

Extend the proposal to every field by choosing fixed linkwise SU(3) square roots $V$ of these proposed links and mapping $U\mapsto V U^\dagger V$. This is a Haar-volume-preserving involution on each link. It factors into commuting involutions on the two slabs. Using the global Metropolis test with one common draw is valid for this proposal. It is a test of the **acceptance rule**, without assuming a particular molecular dynamics integration produces this field.

Write $ij$ for applying the two slab maps $i,j$ times to the unit configuration, $a=e^{-\delta}$ and $b=e^{-C}$. The global proposal toggles both bits.

| State | Action above vacuum | Weight | Global acceptance probability |
|---|---:|---:|---:|
| 00 | $0$ | $1$ | $a$ |
| 11 | $\delta$ | $a$ | 1 |
| 10 | $\delta+C$ | $ab$ | 1 |
| 01 | $C$ | $b$ | $a$ |

Suppose both ranks have the correct marginal acceptance, and the draw coupling at a given $a$ is the same for 00 and 01. Let $d$ be the probability of the ordered decision (accept, reject). The opposite ordered split also has probability $d$. For independent draws $d=a(1-a)$. The unnormalized incoming density at 00 is

$$
(1-a-d)+a+b\,d=1-d(1-b).
$$

The three terms are a stay from 00, full return from 11 and a one-slab return from 01. State 10 always goes to 01. Any $d>0$ gives a strict deficit. For the independent rule these densities are continuous in the links, and each partial map has unit Jacobian. The deficit persists on an open neighborhood of positive Haar measure. It is not a zero-measure exception or merely a failure of the usual detailed-balance proof. The added interface action and the marginal acceptance histogram can tell opposite stories.

## Implication for distributed runs

For one global trajectory share the **decision** on exactly the communicator carrying that chain. [PyQUDA's broadcast](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/hmc.py#L494-L495) is an example. Replicas can remain independent. A shared variate still requires identical thresholds and control flow. When energy reduction is already necessary, a root reduction plus a decision broadcast or an allreduce plus an agreed draw are possible implementations. Their costs depend on the existing reduction schedule. Timing a local draw alone omits the semantics it must implement. Correct partial updates are possible with different proposals and filters, as in [Finkenrath, Knechtli and Leder](https://arxiv.org/abs/1204.1306). Those derivations account for interactions between pieces.

The minimal distinguishing record for an existing run would be the decision protocol and, if needed, one instance of differing decisions on the same global proposal. A rank-zero acceptance rate, a single final plaquette or a speedup graph cannot resolve the question.
