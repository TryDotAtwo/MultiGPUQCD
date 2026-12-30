# The cost of a plane cut in a gauge action

[Review](README.md) · [Linear operator cuts](halo-rank.md) · [Direct link exchange](rectangle-support.md) · [Multilevel estimators](multilevel-measurements.md)

**One and two layers reappear even if either side may send arbitrary continuous summaries and ask questions of the other.** For a planar interface of area $A$ sites in four-dimensional SU(3), the minimum for one scalar cross-interface action on one side is locally $24A$ real coordinates for Wilson and $48A$ for plaquettes plus nonzero straight rectangles of temporal extent two. If each side needs its own forces, those costs apply **in each direction**. The model, constants and exclusions below matter. These are neither MPI call counts nor lower bounds on bytes at fixed floating-point accuracy.

## Origins of the calculation

* [Lüscher and Weisz (1984), §§2–3](https://www-library.desy.de/preparch/desy/postpr/1984/desy84-018.pdf#page=3) discuss longer temporal couplings and the transfer matrix for improved gauge actions. Positivity of the original Wilson transfer matrix need not survive. [Klassen, §§2.1–2.2](https://arxiv.org/pdf/hep-lat/9705025#page=6) distinguishes actions with no tall temporal rectangles from those with a double time layer. This is a physical reason to track which direction is long.
* [Abelson, §2](https://publications.csail.mit.edu/lcs/pubs/pdf/MIT-LCS-TM-102.pdf#page=5) bounds differentiable two-way communication by a mixed derivative matrix. See also [Luo and Tsitsiklis, Theorem 1.1](https://www.mit.edu/~jnt/Papers/J035-91-luo-comm-polyn.pdf#page=2) for the bound and its limitations, and [Hirsch, §4](https://topology.nipissingu.ca/tp/reprints/v17/tp17027.pdf#page=18) for the one-way function-space view.
* [openQCD's boundary staples](rectangle-support.md) are a concrete reason to consider messages other than raw links. The derivation here combines boundary transport with a rank argument. No claim of priority is needed.

## Model and result

Use SU($n$), $n\ge2$, with ordinary positively stored links owned by their start site. Consider a single cut between slices 0 and 1. The transverse lattice has $A$ sites and $d-1$ periodic axes. A side may compute freely internally. All terms crossing the cut are gauge-invariant closed-loop terms in the strip $1-K,\ldots,K$, with temporal span at most $K$, without winding through another interface. Group the action as $S_L+F+S_R$, with $F$ the crossing part. A right-only or left-only summand can be assigned to its side. The results use fresh inputs on disjoint owners without previously shared link-dependent state.

A sufficient hypothesis for sharpness is that terms of maximal span $K$ are straight $1\times K$ rectangles in every transverse direction at every crossing start, each with a nonzero net coefficient of $n-\operatorname{ReTr}W$. For $K=1$ use plaquettes. Lower-span terms can be more general. Equivalently the proof only needs the full-rank outer-slice mixed blocks shown below. One may test that condition for other actions. Do not impose the conclusion on an action solely from its declared reach.

Use exact real messages in a finite deterministic schedule. Their values are continuous in the sender's data and previous messages. Charge every scalar in either direction, with no timing or routing channel. The minimum is **local** in configuration space, on sufficiently small open sets about identity for the interface fields. Write

$$
D=(n^2-1)(d-1)A,\qquad M=KD .
$$

| Required output | Minimum total scalar transmissions |
|---|---:|
| $F$ available on one specified side | $M$ |
| $S_L+F+S_R$ on one specified side | $M+1$ |
| Same full scalar on both sides | $M+2$ |
| Each side's own gauge force | $2M$, at least $M$ each way |
| Both local forces and both copies of the full scalar | $2M+2$ |

Rows with extra scalar costs assume the corresponding side has an independently variable internal action at fixed strip data. For example, vary a link far enough inside that side, near a value with nonzero action derivative. This assumption need not hold for thin slabs. The table does not count a decision bit as a real action, and does not specify how a global reduction on many ranks is implemented.

## Attainment by a common boundary frame

Write $T_j(x)$ for the link from transverse position $x$ on slice $j$ to slice $j+1$. Use $G_1(x)=I$ and transport the frame in the strip by

$$
G_{j+1}(x)=G_j(x)T_j(x).
$$

The right side propagates forward. The left side propagates backward using $T_j^\dagger$, including $T_0^\dagger$ on the owner of the crossing links. No communication is needed to build these two frame fields. The temporal links become identity and the transverse links are

$$
B_{j,a}(x)=G_j(x)U_a(j,x)G_j(x+\hat a)^\dagger .
$$

Each side holds $K(d-1)A$ such matrices. The product on each closed path changes by conjugation, so all of $F$ is a function of the two bundles. No global periodic temporal gauge was assumed. In the $K=2$ case the right bundle consists of its first transverse plane and the next plane transported back by three-link staples. The left bundle transports both planes through the cut link it owns.

A local coordinate chart uses $n^2-1$ reals per matrix. Send the right bundle to the left to evaluate $F$. Include the right interior action if necessary, and return the total if both require it. For forces, exchange both bundles. Each side can differentiate through its **own** transport with the other bundle held fixed. This includes the derivative through $T_0$ on the left. Merely dropping all temporal derivatives after the frame change would give the wrong force. One scalar each way suffices in addition for two complete energies.

## Why fewer coordinates fail, including with feedback

Fix the temporal links to identity. Vary the transverse links on the $K$ left and $K$ right slices in orthonormal Lie-algebra coordinates, independently. Call the two resulting $M$-vectors $x$ and $y$. Use $-\operatorname{ReTr}(XY)$ as the algebra metric for anti-Hermitian $X,Y$. For one matched pair,

$$
n-\operatorname{ReTr}(\exp X\exp(-Y))=\tfrac12\|X-Y\|^2+O((\|X\|+\|Y\|)^3).
$$

Order the left rows by $i=1-K,\ldots,0$ and right columns by $j=1,\ldots,K$. The mixed derivative $H=F_{xy}$ vanishes for $j>i+K$. On $j=i+K$ the matched transverse-link rectangles give invertible diagonal blocks, minus their coefficients times the algebra identity on each link. Every shorter-range term lies strictly below that block diagonal. Hence $\operatorname{rank}H=M$. This also explains why a small nonzero outer coefficient still counts in exact arithmetic.

Here is a direct argument allowing continuous messages even without derivatives of the protocol. Make nonsingular linear changes of $x,y$ so that $H(0,0)=I$. Take a small convex ball on which the symmetric part of $H$ is bounded below by $cI$ for some $c>0$. Integrating twice along the two segments from $v$ to $u$ gives

$$
F(u,u)+F(v,v)-F(u,v)-F(v,u)\ \ge\ c\|u-v\|^2 .
$$

If two input pairs have the same entire transcript, then both crossed pairs have that transcript too, by induction over messages. Any output computed by the left side is the same for fixed left data at that transcript. Its four-term difference must vanish. The right side works identically. Thus the transcript restricted to diagonal pairs $(u,u)$ must be injective. A continuous injection of an open $M$-ball into fewer than $M$ reals is impossible by [Borsuk–Ulam, Corollary 1.4](https://mtaylor.web.unc.edu/wp-content/uploads/sites/16915/2021/11/borsuk.pdf#page=1), applied on an interior sphere.

Interior terms cancel in the four-term difference. If the left needs the full sum, vary an independent right internal scalar as well. Equal transcripts still force $u=v$, then equal left input and equal total force those right scalars to coincide. For two outputs include **both** internal scalars. With $u=v$ use the crossed pairs to hold each side fixed in turn. This proves injectivity on $M+1$ or $M+2$ parameters respectively.

For the left force, fix the left input. The derivative of its selected transverse components with respect to the right vector has rank $M$ by the same mixed block, up to an invertible change of force coordinates. The inverse function theorem gives local injectivity. All dependence on right data must enter through right-to-left messages since the left can reconstruct every message it sends. Thus at least $M$ coordinates must travel right to left. Swap sides. If the full energy is also required by each side, after determining the other interface vector its independent interior scalar still has to be distinguished in each direction. This proves the remaining rows.

## Limits and implementation consequences

* For two well-separated periodic cuts grouping the same processors, the mixed submatrices are disjoint and their ranks add. Apply the interior-sum count to the **group**, not once per face. If the strips overlap, there can be shared variables. With transverse subdivision, producing and using the bundles can itself require edge exchange. An isolated planar bound need not be simultaneously attainable on a network.
* The upper bound uses local coordinates. A global continuous eight-real encoder for every SU(3) link is not implied. Nine, twelve or eighteen stored reals, chart choices, finite precision, reconstruction error and branching are separate constraints. On the $K=1$ Wilson cut even a continuous transcript on all diagonal link pairs must separate every pair of distinct bundles since $n-\operatorname{ReTr}(UV^\dagger)=\|U-V\|_F^2/2$. A compact manifold of positive dimension without boundary cannot embed continuously into Euclidean space of its own dimension by [invariance of domain, §2](https://www.maths.gla.ac.uk/~mpowell/Topological-manifolds-lecture-notes-after-seminar.pdf#page=7).
* For $K=2,d=4$ the scalar construction sends $6A$ SU(3) matrices toward one owner under a full-matrix implementation. Compare **like objectives**. The [midpoint raw halo](rectangle-support.md) for a one-axis slab receives $7A$ matrices per rank across two neighbors, with uniform per-site work. Over a periodic series of slabs the one-way construction sends $6A$ per interface, one incoming bundle per rank. Full forces require extra information or reverse accumulation. Compare additional transport products, reconstruction, storage and synchronization over all consumers before changing the plan.
* The finite-error analogue depends on conditioning. A continuous transcript with fewer than $M$ coordinates on a radius-$r$ sphere above identifies two antipodes. A uniformly accurate scalar calculation would have four errors summing in magnitude to at most $4\varepsilon$, so it requires $\varepsilon\ge cr^2$. The constants refer to the transformed coordinates and the neighborhood. This argument alone does not quantify a practical precision, a probability of a large defect or an ensemble error.

This derivation concerns gauge-only crossing terms. Effective fermion determinants, local auxiliary fields, fixed boundary links, open paths and conditional subdomain updates require their own dependency analysis.
