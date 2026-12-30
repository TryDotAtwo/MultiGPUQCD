# What is saved by deferring shifted updates?

[Review](README.md) · [Qlattice stopping rules and source boundary](qlat-shifts.md) · [QUDA callback scheduling](quda-shift-worker.md) · [Krylov methods](krylov-and-eigenvectors.md)

**Repeating the sparse operation, storing residuals and postponing only some updates solve different resource problems.** The Qlattice window keeps all solutions, trades extra live fields for fewer reads and writes of the shifted states, and can leave both seed reductions intact. A count of vector traffic gives a simple exact scheduling result for one source. It stops working even for independent sources processed together.

## Why the crossover is worth revisiting

* [Neuberger (1998)](https://arxiv.org/pdf/hep-lat/9811019) forms a weighted sum for the overlap operator. Reconstructing the seed trajectory in a second pass removes the long list of shifted states. He reports the second method 30% faster at equal accuracy on a four-processor SGI O2000, Fortran 90, 64-bit, $8^3$, **three-dimensional SU(2)**, $n=32$, low eigenvalues of $DD^\dagger$. He also suggests that optimizing both codes could reverse the result. The paper's cache explanation is a hypothesis.
* [Chiu & Hsieh, Table 3](https://arxiv.org/pdf/hep-lat/0306025#page=11) measure a reversal **within** a study. One propagator column, 16 masses, $8^3\times24$ Wilson SU(3) gauge field at $\beta=5.8$, 32 projected modes, outer and inner tolerances $10^{-11},2\,10^{-12}$, Pentium 4 at 2.53 GHz. Measured seconds for (double, single) pass are (2452, 2372) at polar degree 13, (2454, 2520) at 14 and (2456, 4089) at 32. At 32 their operation estimate still favors single pass. The shift storage at issue is in the **inner** sign function. Changing degree changes the sign error. Compare the methods within a row. The neighboring rows are close and do not establish a universal threshold.
* [Heybrock, Figs. 3–4](https://arxiv.org/pdf/1010.2592#page=5) moves to non-Hermitian finite-density overlap and BiCGstab$(\ell)$. The pseudo-double pass keeps basis history, avoiding regeneration. Fig. 4 favors it at $12^3\times24,\ \mu=0.016667$, 44 deflated modes, 16 poles and accuracy $10^{-10}$ on an Opteron/Infiniband cluster. The ordinate is **wall time times core count**. Too few cores constrain memory, too many raise network cost. At larger chemical potential the paper also reports earlier stagnation than nested Krylov–Ritz. Fig. 3 deliberately uses little deflation with many poles. The advantage can shrink with a shorter rational expansion.
* [Limited-memory comparison, Experiment 5.3](https://eprints.maths.manchester.ac.uk/2769/1/papernew.pdf) already distinguishes sparse product count from vector work via a model charging $1M+12V$ for a seed iteration and $5V$ per extra system. [Casulli & Simunec, §3](https://arxiv.org/pdf/2403.04390) compress an outer Krylov basis using small rational Krylov problems. Under their pole and cycle assumptions the projected **function action** is preserved in exact arithmetic for a matched type $(k-1,k)$ rational function, with $m+k$ basis vectors for cycles of length $m$. A general function adds approximation error. A request for every pole solution, or continuation of each shifted search, changes the output contract.

All these results can coexist with [single-mass solves winning on a GPU](krylov-and-eigenvectors.md). Regenerating a seed on many ranks repeats sparse halos and global reductions. Retaining a residual locally need not add a network message. A rational force may consume separate pole vectors even where the corresponding action only requires a sum.

## A third schedule in Qlattice

This is a source trace at e943075. The [missing-header qualification](qlat-shifts.md) applies throughout. Let $h$ be the RHS count, $N$ local complex entries **per RHS**, $J=1+m$ shifts including the seed, $u$ bytes per solution entry, $t$ per direction or residual entry, $s$ per real history coefficient. A shifted update first adds a multiple of its old direction to its solution and then combines the new seed residual with that direction. Qlattice can defer both operations.

* The [generic automatic accelerator rule](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L1353-L1367) takes $\max(1,\lfloor m/2\rfloor)$. The [staggered helper](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_staggered_multishift_mcg.h#L192-L243) instead takes $\max(1,\lfloor J f\rfloor)$ with default $f=1$, before a configured positive cap, doubled with saturation under its single-history conditions. A host-only generic path only accepts 0 or 1. These are source rules. Which wrapper and override a split run reached is a separate question.
* For requested width $H>1$ and $m>0$, [workspace growth](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L1170-L1255) requests additional history payload
  $$Hh\,[Nt+(2+3J)s].$$
  The [history scalar](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L871-L903) follows the solution type. This excludes allocator rounding, pointer tables, existing seed and shifted vectors, pending work and reductions. Existing vectors can be larger. [Cached workspaces and conversion](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L1372-L1404) mean reducing a request need not return that memory. Even a short last window can inherit the full allocation.
* [The coefficient loop](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2496-L2565) ORs shift bits, records the last needed step for each group and flags each RHS with work. Its zero test uses the residual multiplier converted to update precision. This is a numerical gate on the entire shifted update. An unrepresentable multiplier does not by itself imply an unrepresentable solution coefficient, which uses a **ratio**. That observation alone gives no frequency or final error.
* [History staging](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2576-L2629) copies active RHS runs of the residual and the full coefficient row for a delayed step. Loss of future work, a full window or the limit can flush a partial window. Width one bypasses history. [Dispatch](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2234-L2327) includes shift group sizes 1, 2, 4 and 6, dense specializations for windows 4, 8 and 16 plus a runtime length, and compact work lists. Shared staging of three coefficients per lane per step uses a 32 KiB test. [Dense](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L940-L1000) and [sparse](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L1014-L1089) replay keep solution and direction temporaries across steps. Compiler allocation and spills are unknown.
* The [seed iteration](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2387-L2493) still has a matrix path, a direction product and a residual reduction. The [seed vector kernel](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/include/qlat/vector_utils/utils_multi_shift_cg.h#L2618-L2630) still has a barrier on the shown accelerator path. This is temporal blocking of local **shifted** work. It does not implement communication-avoiding seed CG.

## A traffic identity with retirement

Derived here. Count logical vector bytes only. Use one old direction read even if two expressions refer to it. Assume no spills, no fusion across the history copy, an unchanged grouping, and one residual read per needed group and step. For one RHS with all shifts present throughout a window of $w$ steps and $g$ shift groups, the immediate and staged counts are

$$
B_1=Nw[2m(u+t)+gt],\qquad
B_w=N[2m(u+t)+(g+2)tw].
$$

The extra two residual streams are the read and write for making the copy. Even a window with one step costs these bytes if it uses the delayed path. For arbitrary masks let $A$ count actual shifted updates, $D$ distinct (RHS, shift) pairs touched, and $W$ the sum over steps of RHS counts with any shifted work. With the sparse kernel skipping empty group-steps, their residual reads cancel from the difference. The saving is

$$
B_1-B_w=2N[(u+t)(A-D)-tW].
$$

The sign can reverse at fixed $J,H$. A full window with just one active shift, equal vector types and two steps breaks even. Several shifts updated just once each lose bytes on staging. Coefficient transfers, kernel launches, reductions, cache effects, occupancy, partition imbalance and any time hidden under other work still separate this count from elapsed time.

## Which windows minimize these bytes?

Assume retirements are permanent, active sets nested, and the last step with work is known for this accounting exercise. Allow immediate single steps and delayed windows of length 2 through $H$ with fixed capacity. For step $i$ let $m_i$ count active nonseed pairs and $h_i$ count RHS with such pairs. Divide savings by $2N$. A delayed interval $[l,r]$ earns

$$
S(l,r)=-t h_l+\sum_{i=l+1}^r [(u+t)m_i-t h_i].
$$

This follows because each distinct pair in the interval is present at its start. The maximal saving through step $r$ obeys
$$
F(0)=0,\quad F(r)=\max\left(F(r-1),\max_{2\le r-l+1\le H}\{F(l-1)+S(l,r)\}\right).
$$
Prefix sums and a sliding maximum give linear time. If the prefix of the bracket is $P$, the sliding keys are $F(l-1)-th_l-P(l)$. A measured interval cost with different occupancy or launch classes can require the unsimplified recurrence. If it depends on state retained across windows, include that state too.

**One RHS admits an even simpler optimum.** Take longest windows from the start and use an immediate step for a singleton tail, provided $u\ge t$. Indeed, each window pays the same $t$ and earns the nonincreasing positive sequence $v_i=(u+t)m_i-t$ at its noninitial steps. For any fixed number of windows shift them left across unused singletons, then move length from later windows to earlier ones up to capacity. The latter move replaces a skipped early start by a skipped later start. A last window reduced to one can be deleted, saving its startup. Equivalently, the $j$th earning step cannot occur before $j+\lceil j/(H-1)\rceil$ and needs at least $\lceil j/(H-1)\rceil$ starts through it. Full early windows attain both bounds for every prefix. Each new window with at least two steps earns at least its startup since $v_i\ge u\ge t$. Width one is immediate throughout. This is a statement about an offline byte minimum. An unpredictable final singleton may already have been copied.

**Batching breaks the rule.** Let $H=2,\ u=t$. At a retirement boundary four RHS have work, then just one with two shifts on the next two steps. On steps 1–2 the saving divided by $2N$ is $-4t+3t=-t$. On steps 2–3 it is $-t+3t=2t$. The change is driven by RHS retirement even with monotonically decreasing work. A shared fixed alignment can be worse than immediate updates. This is a mask example, independent of any specific convergence trace.

For a deployed choice the future masks are hidden. Use only completed iterations, known limits and applicable prior histories, and distinguish a known last step from a prediction. Compare conditional **remaining full solve** costs with the best feasible choice without new timing, including numerical correction and the chance that work ends before reuse. A probe is justified only by the expected reduction in that cost after changing the decision, net of all probe costs. In the absence of transferable timings the identity supplies a traffic boundary and the recurrence an offline comparator. Neither gives probabilities or a GPU speedup.
