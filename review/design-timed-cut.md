# Can the necessary halo arrive in time?

[Static cut ranks](halo-rank.md) · [Buffer release](halo-lifetime.md) · [Mapping measurements](mapping-evidence.md) · [Policy reachability](quda-policy-state.md)

Minimizing total bytes and dividing by peak bandwidth omits the order in which producers finish and consumers need their inputs. For one cooperative cut there is an exact linear answer. The result below combines rank-profile factorization with interval scheduling. It is a derivation in a restricted model, without a priority claim or measured speedup.

## The single-cut question

Let $A$ map inputs owned on one side to required output contributions on the other, with coefficients fixed and known on both sides. Each independent complex coordinate $x_j$ becomes available at the start of integer slot $r_j$. Output $i$ must be known by the end of slot $d_i$. In slot $t$ the directed link can transmit $c_t$ complex scalars, a nonnegative integer. Assume unrestricted local linear algebra and storage on each side, no earlier copies, fixed communication schedules, exact linear messages, and delivery in the slot used. The other side's own inputs can be set to zero. Indices with the same time may be ordered arbitrarily.

**Claim.** A schedule exists exactly when both conditions hold.

1. $A_{ij}=0$ whenever $r_j>d_i$.
2. For every nonempty slot interval $[a,b]$,

$$
\operatorname{rank} A_{\{i:d_i\le b\},\{j:r_j\ge a\}}
\ \le\ \sum_{t=a}^b c_t .
$$

When feasible, exactly $\operatorname{rank} A$ transmitted scalars suffice in total. A feasible serial order of scalar transmissions can still require an expensive change in local computation.

**Necessity.** An output cannot depend on data unavailable by its deadline. Vary only coordinates released at or after $a$. All earlier messages stay fixed. The outside outputs due by $b$ factor through the outgoing transcript in the interval. Its dimension bounds the indicated rank even with linear feedback. One interval covering the whole computation gives the static cut bound.

**Construction.** Order rows by increasing deadline and columns by **decreasing** release. Use $A=L E U$ in these orders, with nonsingular lower and upper triangular factors and a rectangular subpermutation matrix $E$. [Dumas, Pernet and Sultan, rank-profile theorem and §6.1](https://arxiv.org/pdf/1601.01798) describe the rank profile and LEU construction. For clarity the needed existence also follows by elimination. Take the first nonzero row and its leftmost nonzero entry. Scale it, clear its column below by lower row operations and its row to the right by upper column operations. Remove the pivot row and column, keeping the inherited orders, and repeat. The removed pivot has no residual coupling. Inverting the triangular operations gives the stated form.

For every pivot $E_{ij}=1$ send $(Ux)_j$. This uses only columns $k\ge j$, all released by $r_j$. Its contributions under $L$ are needed only by rows $h\ge i$, so the message can be assigned any slot in $[r_j,d_i]$. Triangular invertibility preserves the rank of every leading rectangle, since its factors restrict to invertible leading triangular blocks. Thus the count of pivots with release at least $a$ and deadline at most $b$ equals exactly the rank in condition 2. A pivot with an empty window would contradict condition 1 by the same rectangle argument.

Make $c_t$ copies of each slot and match each pivot to one allowed copy. For any subset of pivots, split the union of its integer windows into disjoint maximal intervals, retaining even slots of zero capacity. Each pivot lies in one such interval. Condition 2 bounds the count there by the available copies. Hall's condition follows for every subset. Decoding multiplies by $L$ as the required rows become due. Related [network-flow scheduling work](https://business.columbia.edu/sites/default/files-efs/pubfiles/4103/federgruen_preemptive.pdf#page=2) treats release dates, processing times and machine capacity. The interval matching argument here needs only unit messages.

## Why it can reverse the verdict

Consider two slots with capacity one each. For inputs released at slots one and two and outputs due at one and two, the identity matrix fits. With both inputs released at two and both outputs due at two, it fails on $[2,2]$ despite equal volume, rank, earliest possible run start and link budget. In contrast if both late outputs require the same linear combination of both late inputs, one message suffices. This separates dependence, release and capacity. A latency shift known in advance can be charged by advancing each effective transmission deadline. Arbitrary startup costs and packet-dependent latency require a different model.

For independent right-hand sides with identical windows, each interval rank scales by the number of columns, by the direct-sum identity. With different windows the ranks **add per interval**. A nominally identical batch size can therefore require different peak service depending on when columns become ready. For a constant integer capacity the smallest feasible capacity is the maximum over intervals of the ceiling of rank divided by interval length, provided condition 1 holds.

## What this says about lattice operators

* **Wilson.** Under the [brick assumptions](halo-rank.md), a single projected face of a site needs two spin components per color. Two distinct axes already span the four. If the receiver group can cooperate and all components are ready together, one face due early and two more faces due later need two spin components by the first deadline and four total. Send the first projected pair and a complementary pair. A third face adds no dimension. If two independent faces are due early, all four components are needed early. Sharing across a later third face reduces the total but cannot relieve that early obligation. Independent receiving GPUs without free internal delivery return to the pairwise constraints.
* **Improved staggered.** A nonzero invertible three-link coupling can expose the union of three layers in the full cut. For a partial deadline only the rows actually consumed qualify. In particular a far exterior output at distance three needs the boundary input, whereas a near output can combine a one-link and a three-link contribution. Counting every touched input as an independent early message can overstate rank. [Naik coefficient changes](naik-mass.md) can also change the support.
* **Gauge action and forces.** [The mixed-derivative argument](gauge-cut.md) addresses nonlinear dependence with a different model. The linear sufficiency proof above does not construct a nonlinear force exchange. [Strong scaling of a powered stencil](power-halos.md) also requires its actual composed map and available intermediate results.

## Follow the consumer, not just the network transfer

In QUDA 406f3e7 the [basic Dslash policy](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_policy.hpp#L373-L399) preposts receives, initiates packing and gathering, launches the interior and can invoke an auxiliary worker. Its [progress loop](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_policy.hpp#L398-L429) checks gather dependencies and both directional completions. The [exterior launch](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_policy.hpp#L428-L449) also waits for the preceding exterior dependency and applicable scatter events. All these exterior launches use the default stream. A single face arriving early need not release a kernel. An alternative fused policy has a different consumer graph. The [default policy list](quda-policy-state.md) can itself depend on an earlier RHS width in an NVSHMEM build. A width comparison is ambiguous until candidate membership and actual dispatch are known.

There are two additional barriers to transferring the mathematical result. The [Grid directed-face case](grid-face-contract.md) shows that matching payload sizes alone does not ensure matching send and receive envelopes. [QUDA rejoin and release cases](quda-release.md) show why delivered data can still be overwritten or read from another slot. The matching proof assumes received messages remain available. It cannot waive these dependencies.

## Design decision

Preserve input availability, required output subspaces, consumer deadlines, directed physical capacity and buffer lifetimes separately. For a proposed completion time, take deadlines from the remaining dependency path and releases from preceding work. Optimistic releases, latest legal deadlines and an upper envelope on usable capacity give a necessary test. Failure excludes that time **for the specified cut and dependencies**. A heuristic packing estimate cannot safely exclude a different representation. Passing does not prove a multi-link schedule or numerically stable transforms. In particular triangular factors can be dense and poorly conditioned.

The strongest practical comparator is the best already supported overlapping schedule with valid communicator and peer settings. A useful future distinction is whether a critical interval is forced by operator rank, by a policy joining faces, or by a shared interface. In the first case rearranging equivalent packets on that interface cannot meet the deadline. In the second, changing consumer granularity may help. In the third, changing placement or the number of independent groups may help. Charge transforms, synchronization, extra launches, local redistribution and lost occupancy before attributing any end-to-end benefit. The [published placement reversals](mapping-evidence.md) already exclude a general ranking by aggregate bytes.
