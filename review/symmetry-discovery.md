# Detecting real and quaternionic structure without guessing a basis

[Library design](library.md) · [Number of solves](symmetry-solves.md) · [Kaon example](kaon-campaign.md) · [Symbolic transformations](qiral.md)

**A finite test for the library.** For a specified family of square complex matrices, decide whether a common antiunitary $J$ commutes with them and squares to a specified sign. Multiplicities, reducible blocks and non-Hermitian matrices are allowed. The procedure below needs linear systems, rank and orthogonal projections. It either constructs a symmetry or excludes one within the stated class in exact arithmetic. It is intended for small structural tensors and repeated index spaces. No claim of a new general matrix algorithm or of measured performance is needed.

## Why infer the sign?

* [Two-colour QCD, Eqs. 2.5 and 2.7](https://arxiv.org/pdf/0804.3929#page=2) has a concrete distinction. In the fundamental representation the continuum spin-colour antiunitary squares to $+I$. With staggered phases in place of spin matrices the colour antiunitary squares to $-I$. The gauge group label alone would give a wrong rule. A generic fundamental SU(3) background does not supply the same colour identity.
* A doubled spin-flavour field with [G-parity boundaries](https://pos.sissa.it/453/335/pdf#page=4) can instead have a real structure. Restricting to a fixed real subspace is possible for the positive sign. For the negative sign it discards every nonzero vector. Pairing can still help.
* A transferable precedent is [Qsymm, §§III–IV, especially Eqs. 34–45](https://arxiv.org/pdf/1806.08363#page=7). It reduces Hamiltonian families into irreducible blocks and obtains linear intertwining equations with unitary solutions up to scale between appropriate reduced blocks. [DIRAC](https://arxiv.org/pdf/2002.06121#page=5) exploits time reversal and spatial symmetries in relativistic molecular calculations. Neither application supplies a QCD timing. The following direct test avoids having to select irreducible copies first.

## Turn a property of a family into a matrix space

Fix conjugation $K$ in the supplied coordinates. Write $J=UK$ with $U$ unitary. Then $J^2=\epsilon I$ is equivalent to $U^T=\epsilon U$ for $\epsilon=\pm1$. For all $M_i$ in the family solve the homogeneous **complex-linear** equations

$$
M_i S=S\bar M_i,\qquad M_i^\dagger S=S M_i^T,\qquad S^T=\epsilon S.
$$

Here $\bar M$ is entrywise conjugation. The second relation follows by transposing the first with the prescribed symmetry of $S$. Keeping it explicit makes the generalization clear. More generally admit any list of equations $L_i S=S R_i$ together with $L_i^\dagger S=S R_i^\dagger$ and the transpose constraint. Call the solution space $\mathcal V$. Adjoint equations are necessary for a unitary solution and are essential to the argument below.

* A site or sector permutation $\pi$ can be specified by including $P_{\pi(x)}S=S\bar P_x$ for the orthogonal sector projectors. The permutation must square to the identity on nonzero sectors. Requiring a common internal block at every site can be imposed by intertwining the corresponding site matrix units. These are structural choices. A failure with site-local $S$ says nothing about a symmetry mixing sites.
* A common symmetry for $M(t)$ need only be tested on a basis of its **real** linear span. For example, expand independent real coefficients of path matrices, including the seam. Testing a larger span is sufficient for a positive result but can give a false exclusion for the desired family. Testing a few configurations gives only a necessary condition unless they span it. Complex coefficients require their real and imaginary contributions. A symmetry taking one parameter value or background to another is a relation between two jobs, not automatically a reduction of a single job.

An invertible $S$ in this space suffices. Indeed $S^\dagger S$ commutes with each $R_i$ by the two intertwining relations. The unitary polar factor $U=S(S^\dagger S)^{-1/2}$ then intertwines too. Uniqueness of the unitary polar factor and compatibility with transpose give $U^T=\epsilon U$. Equivalently transpose a singular value decomposition. Thus we need the maximum attainable ordinary rank in this particular space.

## A constructive rank test

Compute a linear basis $T_1,\ldots,T_d$ of $\mathcal V$ and start with $S=0$. At each step form

$$
P=I-SS^+,\qquad Q=I-S^+S ,
$$

the orthogonal projections onto the unused output and input spaces. The superscript $+$ denotes the Moore–Penrose inverse. It is enough to compute null spaces and their orthogonal projectors.

1. If $S$ has full rank, return its unitary polar factor.
2. If some $P T_j Q$ is nonzero, replace $S$ by $S+P T_j Q$ and repeat.
3. Otherwise return the rank of $S$ as the maximum and the pair of unused spaces as witnesses.

Each augmentation has orthogonal domain and range to the existing nonzero block. Ranks add. The number of augmentations is at most the matrix dimension, with no random linear combination or guess about multiplicities.

### Why the projection and stopping test work

For any $S\in\mathcal V$, $SS^\dagger$ commutes with the left tuple and $S^\dagger S$ with the right tuple. Their support projectors have the same property. Since $S^T=\epsilon S$, $P^T=Q$. These facts imply $P T Q\in\mathcal V$ for every $T\in\mathcal V$.

The inverse on the support, $S^+$, intertwines in the reverse direction and $(S^+)^T=\epsilon S^+$. For instance $S^+=(S^\dagger S)^+ S^\dagger$ and the first factor commutes with the right tuple. Consequently

$$
T(S^+T)^k\in\mathcal V,\qquad k=0,1,2,\ldots .
$$

The intertwiners alternate and the product is a palindrome with an odd number of factors, so transpose gives exactly the required sign.

Suppose step 3 holds. By linearity $P T Q=0$ for **every** $T\in\mathcal V$, hence also $P T(S^+T)^k Q=0$. To see why a higher rank cannot hide in off-diagonal couplings, split the domain into the support of $S^\dagger S$ and its kernel, and the range analogously using $SS^\dagger$. For small $z$ the upper-left block of $S+zT$ stays invertible between the supports. Eliminate it. Expansion of that block inverse gives the Schur complement on the unused spaces

$$
z P T Q-z^2 P T S^+ T Q+z^3 P T S^+T S^+T Q-\cdots=0.
$$

Thus $\operatorname{rank}(S+zT)=\operatorname{rank}S$ in a neighbourhood of zero. Every larger minor is a polynomial in $z$ that vanishes on this neighbourhood. Its leading coefficient at the full degree of that minor is the corresponding minor of $T$. All such minors of $T$ vanish. This proves the maximum-rank claim, including the case where many singular intertwiners exist.

The closure under the projected and alternating products is specific. For an unrestricted list of additional linear constraints the same stopping test can be wrong. For example the span of $\operatorname{diag}(1,0)$ and the two-by-two exchange matrix has a zero unused corner at the first generator, although the second is invertible. That space lacks the required closure.

## From a certificate to a distributed choice

For an elementary example take $M=\operatorname{diag}(iI_p,-iI_q)$. The two diagonal blocks of $S$ must vanish, and the others are $B$ and $\epsilon B^T$. The largest rank is $2\min(p,q)$. An unmatched sector prevents a global symmetry of either sign. When $p=q$, both signs are available. Returning the first sign found and discarding the other would prejudge the layout and the source set.

Run this reasoning on the smallest tensors whose lifting is justified. For example, for a site-independent internal symmetry, each ordered pair of sites requires only $M_{xy}S=S\bar M_{xy}$. Repeated blocks on equivalent local paths supply the same equation. Sum aliased displacements before testing them for a specified small volume. Preserve distinct wrap matrices and twists. A family-wide certificate can outlive a gauge update. A certificate for one realized matrix may not.

The candidate still needs [source closure, recovery and precision](symmetry-solves.md). Distinct valid $U$ may have very different sparsity, storage, communication and compatibility with other kernels. The rank test proves existence, not that the returned representative is best, and it does not search all possible index actions. Floating-point near-zeros alone do not certify an exact null space. Use a symbolic identity, a justified error bound for an explicitly approximate method, or the original general path. Dense global rank computations would usually defeat the purpose on a production lattice. No timing or feasibility of such a global computation is assumed here.
