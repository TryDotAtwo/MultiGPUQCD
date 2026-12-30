# Gauge fixing on a forest without an inner Markov chain

[Review](README.md) · [Soft gauge fixing](soft-gauge.md) · [Plaquette refinement](plaquette-levels.md) · [A free-mode construction](forest-modes.md)

Tree gauge is established. [Chatterjee, Proposition 9.2 and Lemma 9.3](https://arxiv.org/pdf/1602.01222#page=20) constructs an axial representative and proves the product-Haar property on a box. [Faria da Veiga and O'Carroll](https://arxiv.org/pdf/1903.09829#page=3) discuss eliminating acyclic bonds in lattice Yang–Mills integrals. [Singha et al., Appendix B](https://arxiv.org/pdf/2609.35722#page=18) track the tree, winding links and independent plaquettes on a torus. The question here is whether a **partial** choice compatible with a machine partition can also support a fixed Fourier kinetic term. The following is an analytic proposal, without a sampling-efficiency claim.

## The exact measure

Use a connected graph of $V$ sites and $E$ oriented independent links with normalized product Haar measure, gauge-invariant Boltzmann factor and gauge-invariant observables. Select a spanning forest $F$ with $r$ components, allowing isolated vertices. Fix one root in each component. The choice can depend on the lattice and layout but is fixed before seeing the sampled field, or drawn from a state-independent law.

At a root put $h=I$. Along each outward tree edge $x\to y$ set $h_y=h_x U_{xy}$, using the inverse for a reversed link. This choice makes $h_x U_{xy}h_y^{-1}=I$ on all forest edges. For each remaining link retain $W_{xy}=h_x U_{xy}h_y^{-1}$. Given the forest links this is independent left and right translation of each remaining Haar variable. Thus for any integrable invariant function $f$,

$$
 \int \prod_e dU_e\,e^{-S(U)} f(U)
 = \int\prod_{e\notin F}dW_e\,e^{-S(I_F,W)} f(I_F,W).
$$

The omitted forest measure integrates to one. The action still includes **every** original loop, including loops crossing rank boundaries. There is no approximation to a gauge-orbit normalization. The remaining variables are independent in the reference product measure, generally **dependent** after weighting by the action. For a periodic hypercubic lattice $E=dV$ and $E-V+r=(d-1)V+r$ links remain. All noncontractible cycles remain represented. A forest cannot fix the last edge of any cycle.

A full tree leaves a simultaneous global conjugation. A forest leaves independent root rotations, one per component, acting on links joining components. No diagonalization of a residual holonomy or extra division by a stabilizer is required. For a full unfixed output, draw independent Haar forest links, reconstruct their $h$, and undo the translations on the remaining links. Equivalently sample the nonroot $h$ independently and build the forest links from them. This restores the full link distribution under the hypotheses. It is unnecessary for an invariant observable.

## A reversible proposal on the remaining links

Let $A$ be a fixed surjective real map from an auxiliary vector space to the Lie algebra coordinates of the retained links. Let $K$ be a fixed positive mass on that space. Sample $P\sim N(0,K)$ and use energy

$$
 {\cal H}(W,P)=S(I_F,W)+\tfrac12 P^T K^{-1}P.
$$

Define $g(W)$ by $\delta S=\langle g,\eta\rangle$ for $\delta W_\ell=\eta_\ell W_\ell$. Alternate kicks and drifts

$$
 P\gets P-h A^T g(W),\qquad
 W_\ell\gets\exp\!\big(h[A K^{-1}P]_\ell\big)W_\ell .
$$

The two operations are separate substeps. Use a symmetric composition with matching half-steps. At fixed $W$ the kick translates $P$, and at fixed $P$ the drift translates each link by a group element. Both preserve the appropriate product volume and invert on time reversal. A final momentum reversal gives an involution. A full Metropolis test with the displayed energy therefore preserves the intended measure in exact arithmetic, followed by disposal of the auxiliary momentum. No assumption about the quality of harmonic mode matching is needed for this invariance. As in [the non-Abelian kinetic analysis](fourier-kinetic.md), a frozen momentum drift need not be the canonical kinetic flow.

Surjectivity ensures that the velocities have positive covariance $D=A K^{-1} A^T$ in every retained coordinate. No explicit inverse of $D$ is needed. The unused part of the enlarged Gaussian contributes a constant to the energy difference: in whitened variables it is orthogonal to the range of $K^{-1/2}A^T$, where all kicks lie. This argument alone does not guarantee mixing for a specific step size or trajectory length.

## Scope and hazards

* For a gauge-invariant fermion determinant the same change of link variables is valid. With pseudofermions one may introduce them **after** the transformation using the operator on $(I_F,W)$. When transporting an existing joint state, rotate charged fields consistently. Include all required determinant factors, boundary phases, solve tolerances and final action tests. There is no reduction theorem for the cost of a Dirac solve.
* Prescribed boundary links, external charged sources, twist identifications and gauge-fixed observables may restrict the allowed transformations. Build a forest only from admissible transformations or supply a new measure argument. This is different from simulating an isolated cell with fixed physical boundary links.
* The construction does not assert that tree links equal to identity bring other links near identity. A retained chord can represent a long product around a cycle. In particular a flat connection on a torus can still have nontrivial holonomy. Gauge invariance protects the target, not the efficiency of a linearization at the trivial field.

[The mode calculation](forest-modes.md) supplies a specific $A,K$ for periodic Wilson theory. [The distributed version](forest-exchange.md) explains when both $A$ and its transpose can be applied locally, and what remains global.
