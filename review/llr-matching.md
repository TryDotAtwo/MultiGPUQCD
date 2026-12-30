# Replica exchange with overlapping choices of partner

[Review](README.md) · [Hard-window LLR](llr-windows.md) · [Twisted boundaries and tempering](topology-and-replicas.md)

**A local Metropolis factor can be correct while the parallel assignment of pairs breaks stationarity.** Here is a finite counterexample for a Gaussian-window path preserved in the history of HiRep LLR. This concerns the exchange kernel alone. It does not apply to the half-overlapping hard windows in the pure-gauge calculation.

## Which path?

In revision c7e44ed, the [HMC driver](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LLR_HMC/llr_hmc.c#L206-L267) and [example input](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LLR_HMC/input_file#L57-L64) supply context. [At fixed slopes](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LibHR/Update/llr.c#L95-L114) and [during slope updates](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LibHR/Update/llr.c#L123-L180), the non-LLRHB branch with WITH_UMBRELLA can call exchange after the generalized HMC update. [The checked-in flags](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/Make/MkFlags#L28-L31) select the other branch. No claim about a compiled binary follows.

[The code](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LibHR/Update/llr.c#L223-L275) orders replicas by window center, fills the nearest-neighbor edges with their change in action and sorts these edges in [ascending order](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LibHR/Update/llr.c#L208-L219). [It reserves both endpoints of a chosen edge before deciding acceptance](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LibHR/Update/llr.c#L283-L312), so rejection also excludes neighboring edges. [It installs the parameters](https://github.com/dave452/Hirep-LLR-SU/blob/c7e44ed2eaec3f58c9e28653458957cc5e3cad47/LibHR/Update/llr.c#L318-L324) without moving the local field. In center order that is a permutation of the fields.

A later revision still has [the scheduling logic](https://github.com/dave452/Hirep-LLR-SU/blob/9568e07a77ee9c67deb6f38a9cfd4172e517cc87/LibHR/Update/llr.c#L331-L392), but [some members](https://github.com/dave452/Hirep-LLR-SU/blob/9568e07a77ee9c67deb6f38a9cfd4172e517cc87/LibHR/Update/llr.c#L29-L43) are conditional on LLRHB, while [uses of those members](https://github.com/dave452/Hirep-LLR-SU/blob/9568e07a77ee9c67deb6f38a9cfd4172e517cc87/LibHR/Update/llr.c#L229-L254) remain in the non-LLRHB preprocessed path. In particular the assignment to the energy at the end needs a member absent from that declaration. Treat the code as evidence of a proposed algorithm, with no inference that this alternative built in that revision.

## Test on the conditional permutation distribution

Condition on three distinct fields and write $E_i$ for the energy currently assigned to center $c_i$. Common field weights cancel. With positive width $\sigma_i$ the exchange routine corresponds to

$$
\pi(E_0,E_1,E_2)\ \propto\ 
\prod_i \exp\left[a_i E_i-\frac{(E_i-c_i)^2}{2\sigma_i^2}\right].
$$

Let the slopes be equal, widths one and centers $(0,1,2)$. For the adjacent transposition $T_i$, the negative log ratio $\Delta_i=-\log[\pi(T_i E)/\pi(E)]$ reduces to $E_{i+1}-E_i$. Each permutation has strictly positive mass. No two overlapping pairs can both be chosen.

| Current assignment | $(\Delta_0,\Delta_1)$ | First edge | Can the step end at $(3,1,0)$? |
|---|---|---|---|
| $(3,1,0)$ | $(-2,-1)$ | left | No. Acceptance is one. |
| $(1,3,0)$ | $(2,-3)$ | right | No. Only the left swap could do so. |
| $(3,0,1)$ | $(-3,1)$ | left | No. Only the right swap could do so. |

The other three permutations would need more than one adjacent swap. Hence the target state has **zero incoming probability**, including from itself, contradicting stationarity. No reliance on detailed balance as a necessary condition is involved. All comparisons are strict. For continuous energies the obstruction survives on open neighborhoods of the three values wherever the base measure supports them. Common translations of centers and energies and a common rescaling including widths preserve this example. The failure concerns this transition, independently of whether another part of a larger workflow might resample or mask it.

### Why adding more replicas cannot generally fix this rule

Suppose each adjacent ratio of window factors $f_{i+1}(e)/f_i(e)$ is strictly increasing on a common interval. Equal Gaussian widths and slopes with increasing centers have this property. Consider any number $n\ge3$ of replicas with distinct energies in the interval and the unique assignment in strictly **decreasing** order. A predecessor must differ by a matching $M$ of disjoint adjacent transpositions, including possibly the empty matching. At every edge outside $M$ the predecessor still has a larger energy on the left. Swaps across other edges can only increase that left value or decrease the right value. At every edge in $M$ the predecessor has ascending values.

The path contains adjacent edges, so at least one edge lies outside $M$. Such edges give strictly negative $\Delta$ by the ratio assumption. The first greedy selection must choose one of them, accept, and freeze its two endpoints in ascending order. It cannot reach the descending assignment. This excludes all predecessors independently of the tie convention. The probability of this particular ordering can be very small. The proof gives no lower bound of practical importance on the induced error in a specified observable.

## Alternatives with an explicit invariant distribution

[Chodera and Shirts](https://arxiv.org/pdf/1105.5749#page=4) formulate assignments as a conditional permutation problem. [Syed et al.](https://arxiv.org/pdf/1905.02939#page=3) discuss stochastic and deterministic even–odd schedules in distributed parallel tempering. A fixed matching with ordinary pairwise Metropolis updates preserves the product because the disjoint kernels act on independent coordinates. A state-independent mixture and a composition of such matchings both preserve it. The composition need not be reversible. Recompute the second color's ratios after the first color changes assignments. These statements require no claim about equilibration between exchanges.

[Łącki and Miasojedow, Eqs. (1)–(2)](https://arxiv.org/pdf/1406.3218#page=3) include the reverse selection probability for a state-dependent pair. A deterministic greedy edge without a reverse proposal then has zero acceptance. The following distinct alternative makes both probabilities computable and keeps support on every matching when all weights are positive.

## A path construction using the existing exchange payload

Let $r_i(x)=\exp[-\Delta_i(x)]$ and $g_i(x)=r_i(x)/(1+r_i(x))$, one of the balancing functions discussed by [Zanella](https://arxiv.org/abs/1711.07424). Its useful identity is $g(1/r)=g(r)/r$. Choose a matching with probability proportional to $\prod_{i\in M}g_i(x)$, including weight one for the empty matching. For the first $k$ vertices the partition sum is

$$
D_0=D_1=1,\qquad D_k(x)=D_{k-1}(x)+g_{k-2}(x)D_{k-2}(x).
$$

The two terms separate leaving the last vertex alone and pairing it with its predecessor. Draw backwards in proportion to these terms, reducing $k$ by one or two as appropriate. Propose *all* the swaps in the drawn matching to obtain $y$. The reverse uses the same matching. Each selected ratio inverts and disjointness gives $\pi(y)/\pi(x)=\prod_{i\in M}r_i(x)$. Thus the entire Hastings factor becomes

$$
\frac{\pi(y)q(M\mid y)}{\pi(x)q(M\mid x)}=\frac{D_n(x)}{D_n(y)}.
$$

Recompute the sum on the proposed order, including the **unselected** edges whose neighbors changed. Accept the entire proposal with the minimum of one and this ratio. The proof holds term by term even if several matchings represent the same field state. Use stable logarithmic sums or scaled recurrences. All operations use the energies and window parameters already held by the leader. Work and stored prefix sums are linear in replica count. This is a derivation for a path, with no new QCD performance measurement or priority claim.

An adverse case is informative. A single global rejection can suppress many useful remote moves at once. Breaking the path into a state-independent set of disjoint blocks and shifting their boundaries between sweeps restores separate acceptance decisions and permits exchange across every boundary. Even–odd remains a simple baseline. Compare the full cost to reach a specified statistical error, including local evolution, waits, motion across the slow region and autocorrelations of the actual estimator. More accepted pairs alone do not establish a better method.
