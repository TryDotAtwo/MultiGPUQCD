# How much of a multigrid hierarchy survives an update?

[Wilson MG](wilson-multigrid.md) · [Matched denominators](multigrid-denominators.md) · [Tracking under evolution](quda-tracking.md) · [Twist families](twist-projection.md) · [Transition validity](design-transition-selection.md)

The usual setup-versus-solve crossover presumes a fixed setup price. A more basic issue is which setup is really reachable. An operator update, a change of coordinates, a change of subspace and a change of storage have different mathematical requirements. In one public implementation even the advertised distinction between increasing and decreasing a basis disappears in the update routine.

## Trace the public operation before pricing it

In ETMC DDalphaAMG at 9c723a81 the [public header](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/DDalphaAMG.h#L453-L466) says that a decrease in basis size after setup need not run setup again. The [status documentation](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/DDalphaAMG.h#L89-L94) distinguishes parameter update, operator update and renewed setup. Follow an ordinary valid change of just one count with an existing hierarchy.

1. [The implementation](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/DDalphaAMG_interface.c#L172-L190) detects a difference, then assigns the requested count into the global count. For index zero the intervening [parameter update](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/init.c#L1277-L1297) propagates sizes and validates them. The [global-to-level transfer](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/init.c#L1214-L1238) copies the count to the level. The [validation](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/init.c#L1083-L1172) includes build and hierarchy restrictions. For a valid unchanged request through these checks the two operands of the subsequent strict less-than comparison are equal. For nonzero index there is no intervening parameter call at all.
2. Thus the branch that increments the reprojection flag cannot be reached by this decrease. Execution reaches the increase warning and increments the setup counter. The [dispatch](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/DDalphaAMG_interface.c#L323-L338) prioritizes a full setup over reprojection and finalizing operator changes. This is a cost and reachability issue in that revision. The caller need not invoke setup manually because the function itself can do it.
3. The [returned status](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/DDalphaAMG_interface.c#L341-L349) is one plus the setup counter. In the isolated case with a single increment this gives 2 even though setup ran. A pure operator update without an increment gives 1. Multiple increments can also arise from changing several parameters. The integer cannot be used as a reliable classification of work under the header convention.

There is a real lighter path. [Kappa and twisted-mass changes](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/DDalphaAMG_interface.c#L246-L282) can request only operator finalization. [The recursive mass update](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/dirac.c#L676-L702) reaches [fine and packed coarse diagonals](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/dirac_generic.c#L1221-L1270). [The twisted update](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/dirac.c#L705-L741) distinguishes the physical fine operator from depth-dependent factors and auxiliary operators. [Odd and even shifts](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/dirac_generic.c#L1297-L1348) use a projected parity term when the shifts differ. [Finalization](https://github.com/etmc/DDalphaAMG/blob/9c723a818b4b1d69b7547d33087ab0c520eba38c/src/dirac.c#L784-L820) refreshes self couplings and applicable odd–even data recursively. A cheap scalar change in the mathematical operator still has execution costs. This static trace does not establish a distributed GPU timing, the behavior of other forks, or numerical failure.

## A hierarchy update calculus

Take orthonormal block transfer $P$, coarse matrix $C=P^\dagger DP$ and a new transfer $P'=PQ$ with $Q^\dagger Q=I$. Assume exact arithmetic and unchanged inner products. For $D'=D+\Delta$,

$$
C'=Q^\dagger C Q+Q^\dagger P^\dagger\Delta P Q.
$$

* With a nested reduction of the basis and unchanged operator, a coordinate subset gives a principal submatrix. A general rotation requires block products on each coarse edge. The representation of the fine smoother, inverse diagonal blocks, coarse deflation and deeper levels must still be updated. For a nested transfer at the next level, exact reuse of the old composite range requires that it lie in the retained range.
* An additive mass shift $\Delta=\delta I$ contributes $\delta I$ in these coordinates. For a compatible chiral transfer, $\gamma_5P=P\Gamma_5$, an imaginary twisted mass contributes $i\delta\Gamma_5$. A parity-dependent term needs the compressed parity operator. A deliberately enlarged coarse twist is a change of preconditioner, not this exact projection identity. [Twisted-mass DD-αAMG](https://arxiv.org/pdf/1611.01034#page=3) found a substantial gain in a particular coarse regime while retaining the fine target.
* With an extra orthogonal span $W$, the augmented coarse matrix needs $P^\dagger DW$, $W^\dagger DP$ and $W^\dagger DW$ in addition to $C$. Hermiticity or an applicable chiral identity can relate the off-diagonal blocks. Without it one direction alone does not supply both. For unrelated spans the nested formula has no general force.
* With nonorthogonal coordinates the shifted term is $\delta P^\dagger P$. For a distinct restriction $R$ it is $\delta RP$. [Checkerboarding](tracking-geometry.md) can change the Gram matrix and even the rank. A global basis rotation before local truncation need not yield nested retained block spaces.

A scalar shift after Schur reduction is especially dangerous. If the shifted diagonal blocks are $A+\delta I$ and $E+\delta I$ with fixed off-diagonals $B,F$, the Schur difference is

$$
S_\delta-S_0=\delta I+\delta B(A+\delta I)^{-1}A^{-1}F
$$

where the pivots exist. The extra term follows from the resolvent identity. Likewise, for a normal product the exact difference between projecting the product and multiplying the projections is $P^\dagger D^\dagger(I-PP^\dagger)DP$, positive semidefinite and zero exactly when $DP$ stays in the range. [Coarse squared terms](coarse-square.md) show why even the support can differ. These are reasons to preserve the order of elimination, projection and multiplication in the description of a reusable operator.

## Separate operator age from basis quality

At fixed $P$, let $\widetilde C$ be the matrix actually used for a correction $Py$, with current residual $r$. Then

$$
P^\dagger(r-DPy)=
\underbrace{P^\dagger r-\widetilde C y}_{\text{inner residual}}+
\underbrace{(\widetilde C-C)y}_{\text{operator mismatch}} .
$$

The complementary residual is $(I-PP^\dagger)(r-DPy)$. Even a perfect inner solve can leave the second term. A fresh projection can remove it without improving the span. An intentionally modified preconditioner can also have a large mismatch and still win through cheaper iterations. A nonzero complement alone is insufficient to diagnose a bad basis because a smoother may eliminate it cheaply. These distinctions identify the most informative comparison before attributing drift to a stale basis.

[The QUDA tracking study](quda-tracking.md) illustrates the problem. In its pinned experimental Wilson path the [thin branch](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/interface_quda.cpp#L3000-L3034) and [full reset](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/multigrid.cpp#L72-L169) differ in coarse reconstruction. The reported 3,804 versus 2,776 seconds for five trajectories cannot isolate vector learning. The nested path's statistic includes four of 486 top-level direct invocations for 80 outer steps. [Krylov capture](tracking-krylov.md) adds basis indexing, sign and memory requirements. [The separate normalization finding](hmc-volume.md) further limits transfer to distributed physics. The wiki timing binary is unidentified.

The stronger historical comparator is [Lüscher's chronological prediction plus local deflation](https://arxiv.org/pdf/0710.5417#page=5), with explicit refresh costs and tighter tolerances after reversibility studies. [Chroma](https://arxiv.org/pdf/1904.09725#page=14) also discusses preserving, polishing and rebuilding. A frozen stale hierarchy alone is a weak control.

## When the conclusion reverses

* [K computer, one PACS field](https://arxiv.org/pdf/1811.00355) provides a matched negative result. At light mass the tuned setup plus twelve solves wins by about a factor two. For the strange solve the vectors are already available, but reconstruction and the cheaper competing solve reverse the ranking. The additive update in the ETMC source cannot be imputed to that different port.
* [HDCG, Table XV](https://arxiv.org/pdf/1402.2585#page=30) gives 6.9 seconds at zero twist and 9.8 at the largest tabulated twist for mass 0.01 with a reused basis. The [phase analysis](twist-reuse.md) separates the retained span from matrix reconstruction. A similar equation count does not imply equal reuse value.
* [Titan and Juropa comparisons](wilson-multigrid.md) show two other limits. On Titan Iso64, increasing both vector counts from 24 to 32 reduces outer iterations from 18 to 14 while increasing seconds from 3.01 to 3.46 at 128 nodes. Setup was excluded. On Juropa the 22.9 second setup exceeds the 3.15 second solve by more than sevenfold, yet the 91.2 second baseline loses even for one solve.

**Decision.** Keep separate identities for the fine action, boundary and field, transfer span and coordinates, projected coefficients, derived inverse and smoother data, deflation and physical layout. A hierarchy is a collection of partially reusable objects. Exclude a direct reuse only when its needed identity fails. The object can still be useful as an approximate preconditioner with a compatible outer solver and verified original residual. For HMC the update schedule and histories must also respect the transition contract.

For a future decision compare the strongest available maintained hierarchy with a retained-span fresh projection, a legal algebraic update, a polished basis and the best non-MG solve. For each candidate charge only incremental setup, conversion, live storage displacement and communication through the next invalidation. The upper limit on benefit from eliminating all rebuilds is their remaining critical-path contribution if everything else stays fixed. If it is small, the research question moves to coarse solve or measurement work. Where it is large, residual components already available at actual force and measurement call sites can distinguish stale coefficients from expensive inner convergence. Only a matched comparison with a fresh projection at fixed span can attribute the extra value of new vectors. No iteration ratio or machine name supplies that attribution.
