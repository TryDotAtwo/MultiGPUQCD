# Reconstructing gauge history for a fermion adjoint

[Review index](README.md) · [Flow integration](flow-integration.md) · [Live fields](flow-storage.md)

**Result from source and algebra.** In the examined QUDA hierarchy a fixed positive number of checkpoint entries can leave asymptotically the full leading quadratic replay cost along an infinite family of step counts. With two entries and 1000 steps the loop trace below gives 402,679 full gauge advances. A binomial schedule using two entries needs 29,820 under the same counting convention. Both perform 3000 batched spinor Laplacians. These are counts, with no claim of a corresponding speedup.

## Which history is required?

[Lüscher, Appendix E](https://arxiv.org/pdf/1302.5246) constructs the adjoint of a **discrete** linear quark flow at fixed initial gauge field. Each backward spinor step needs the gauge field at the start of that forward step and its first two intermediate stages. The adjoint spinor update smooths. Integrating the gauge equation backwards is exponentially unstable. Recomputing the gauge trajectory forwards avoids that instability. Appendix E.3 uses nearly equal blocks and one saved intermediate, for work of order $m^{3/2}$ in $m$ steps. E.4 nests such blocks and shares the gauge history across spinors. Its $n_s$ counts saved intermediates beyond the start. The estimate of about $5m$ through 1000 steps is for four such intermediates.

The [QUDA description](https://github.com/lattice/quda/wiki/Fermionic-Flow) and [public routines](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/quda.h#L1780-L1817) motivate checking the actual partition. Use non-restart, isotropic, three-stage Wilson flow, positive step count, unchanged boundary and precision, and no measurement that mutates the gauge trajectory. Count a prefix W as one call of WFlowStep and a replay G as the W1, W2, VT triplet of GFlowStep. [Both then invoke the same three gauge stages with an extended-ghost exchange after each](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_wilson_flow.cpp#L20-L79). These are exchange calls. Which calls generate network traffic depends on decomposition and implementation.

* The [direct method](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L5829-L5876) and [inner method](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L5890-L5979) run $d,d-1,\dots,1$ G advances in a block of length $d$, hence $T(d)=d(d+1)/2$. Each backward step has three gauge copies into the Laplacian representation, ghost exchanges and three batched Laplacians. Even the final VT in each inner sweep is generated, though the three spinor applications read W2, W1 and W0.
* The [allocation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L6036-L6105) takes $s$ entries from adj_n_save, **including** the block start at entry zero. Distinguish the resident gauge, independent gauge temporaries, temporary copies inside the methods, spinor inputs/outputs and five device temporaries per spinor. The live bytes exceed $s$ times a single field. Neither a field count nor free device memory alone determines feasibility.
* [Initial list](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L5982-L6003) generation repeatedly divides by $b=\lceil m^{1/(s+1)}\rceil$ with integer truncation in the list. It puts the remainder at the **front**. [Initialization](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L6104-L6136) raises the threshold to at least the last length and materializes the block starts by successive W advances.
* The [loop](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L6147-L6193) immediately runs the entire last length by the triangular method before dropping its entry. [Refinement](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L6005-L6027) picks the rightmost length over threshold, or finishes the remaining blocks by the triangular method. With one freed slot a selected length $d$ is replaced by $\lfloor d/b\rfloor,d-\lfloor d/b\rfloor$ for $d>b$. This time the remainder goes to the **back**. One new checkpoint costs the left length in W advances.

## A lower bound independent of threshold choice

Consider the integer model with fixed $s\ge2$, $m=b^{s+1}$ and integer $b\ge2$ returned by the root calculation. This qualification matters for floating point ceil at powers. Initially the list is

$$
\left[m-\sum_{j=1}^{s-1}b^j,\ b^{s-1},\dots,b\right].
$$

Every split is of a length greater than or equal to $b+1$, since the threshold is at least $b$. All lengths stay positive. Mark the first length. When it is split, mark its right child. While the marked length exceeds threshold, no slot to its left can be selected for splitting. Each marked split moves it one place toward the back and retains at least a fraction $1-1/b$. If it ever falls below or reaches threshold it cannot be split again. The positive lengths ensure eventual consumption. A marked descendant of length at least

$$
D=\left(m-\sum_{j=1}^{s-1} b^j\right)(1-1/b)^{s-1}
$$

therefore goes to a triangular replay. This is $(1-o(1))m$ at fixed $s$. Conversely splitting $x+y$ adds $x$ prefix advances and saves $xy$ inner advances before any further splits. The initial series of prefixes has the same accounting by peeling off the first block successively. Thus total work is at most $T(m)$, and the work divided by $T(m)$ tends to one on this family. For $s=1$ the loop already processes the sole block directly. This is a property of the partition rule, not a lower bound on hierarchical checkpointing.

## Same checkpoint entries, different order

Let $F_s(m)$ be minimum unit gauge work in a nested start-state model. The terminal spinor is given. Charge the whole last gauge triplet as in the current loops. A block start occupies one slot. In addition to slots, allow fixed scratch for forward stepping, a saved copy while consuming the innermost block, and the same adjoint workspace throughout. No stages are kept between blocks. An executable construction saves the state after $x$ forward advances, consumes the right child using one fewer available slot, releases that state, and then consumes the left child. The parent start stays live. This gives

$$
F_1(m)=T(m),\qquad F_s(0)=0,\qquad
F_s(m)=\min_{0\le x<m}\{x+F_s(x)+F_{s-1}(m-x)\},\quad s\ge2.
$$

Zero means forgoing a slot. For positive $x$ the right subtree has its own start, which explains the slot count. Optimality here follows by decomposing **this class** at the first split. A general implementation can consider other uses of memory.

The discrete marginal prices of $F_1$ are $1,2,\ldots$. For increasing (possibly tied) marginal prices the minimum over splits merges two sorted lists, taking the cheapest $m$ items since every earlier item in a chosen list is no dearer. For $s$ merge the prices of $F_{s-1}$ and the prices of $F_s$ shifted up by one. This construction is well founded by price, starting at one. The first price on the right is one and the first shifted price is two, so the forbidden split $x=m$ is unnecessary. Thus the multiplicity of price $j$ is

$$
a_s(j)=a_{s-1}(j)+a_s(j-1)=\binom{j+s-2}{s-1}
$$

with $a_s(0)=0$, $a_1(j)=1$ for $j\ge1$. Filling through price $q$ covers $\binom{q+s-1}{s}$ advances of the requested length. This gives $\Theta(m^{1+1/s})$ work at fixed $s$. Equivalently the count is $m$ plus the conventional recomputations in [Zhang and Constantinescu, Prop. 2.1, Eq. 4](https://arxiv.org/pdf/2106.13879), which credits Griewank and Walther. Their CAMS results also explain how retaining internal stages can change the optimum. The scheduling principle predates this application.

For two slots simply use chronological block lengths $d_i$ for $i=1,\ldots,k$. Regenerate each later start from the initial field, process that block in reverse, then free its entry. The G count is $\sum_i T(d_i)$ and the W count is $\sum_i(k-i)d_i$. Adding item $j$ in a block with $r$ later blocks costs $j+r$. There are $j$ items at total price $j$ across all blocks. Positive unequal costs $c_G,c_W$ replace the item price by $j c_G+r c_W$. A price cut always selects valid prefixes and a consecutive set of blocks, breaking ties consistently. This generalization assumes constant per-type costs and no per-block overhead.

### Concrete trace

Take $m=1000,s=2,b=10$. A requested threshold of 6 as in [the test defaults](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/tests/utils/command_line_params.cpp#L319-L327) becomes 10. The two-slot choice and length override the defaults via [test options](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/tests/utils/command_line_params.cpp#L1197-L1216). The implementation prints $b$ and the effective threshold. The table assumes those values, independent of host math-library rounding.

| Schedule or list before consumption | W to reach the new start | Block consumed | G |
|---|---:|---:|---:|
| [990, 10] | 990 | 10 | 55 |
| [99, 891] | 99 | 891 | 397,386 |
| [9, 90] | 9 | 90 | 4,095 |
| [9] | 0 | 9 | 45 |
| **Hierarchy total** | **1,098** | **1,000** | **401,581** |
| Direct | 0 | 1,000 | 500,500 |
| **Two-slot binomial** | **14,235** | **1,000** | **15,585** |

For the last row $T(44)=990$. Start with chronological lengths $1,2,\ldots,44$, add one to each of the last ten, and consume from the end. The sum of prices is $\sum_{j=1}^{44}j^2+10\cdot45=29{,}820$. The comparison is 1,208,037 versus 89,460 gauge stage and extended-exchange calls. It excludes unchanged Laplacian work and its exchanges. It does **not** assume an equal number of messages per call.

Let $\Delta$ be the added overhead of the latter schedule including block copies, synchronization, selection and any extra setup, over the relevant horizon expressed per such replay. For fixed marginal costs it wins if

$$
13{,}137 c_W+\Delta <385{,}996 c_G .
$$

This is a break-even test, not fitted odds. A larger spinor batch may reduce replay per source yet reduce available slots. Jointly price partition, batch, checkpoint tier, stage representation and rank-local memory peak, including the worst participating rank. If step costs or stage reuse vary, solve a weighted interval problem on the actual grid. Keep the direct path for insufficient memory or an unsupported replay state. An adaptive trajectory needs the accepted steps, state dependencies and a reproducible replay contract. Record the measured result at the required flow times, including its accuracy, before using time saved per configuration.
