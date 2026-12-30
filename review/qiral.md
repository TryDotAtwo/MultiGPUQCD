# Deriving the stencil and checking the inverse in QIRAL

[Review](README.md) · [QDP-JIT](qdp-jit.md) · [QPhiX](qphix-layout.md) · [Schur and full residuals](qphix-residuals.md) · [Generating observables](lqcdmaster.md)

**Choosing a preconditioner, proving that its pivot exists, and proving that the resulting algorithm solves the requested equation are three different operations.** A published generation rule makes the distinction observable even in exact arithmetic. Its reduced solve can be exact while the full relative residual is at least 0.875 for a unit source.

## An algorithm as a replacement rule

Barthou et al. [Lattice 2012, Figs. 1–5 and Algorithms 1–2](https://arxiv.org/pdf/1208.4035) start above the level of a stencil. Direct sums encode site-dependent color matrices, permutations shift sites, tensor products add spin and color structure. A separate algorithm recognizes a solve and introduces lower-level solves and products. The paper includes sample generated C and convergence curves on $4^4$. It describes distributed generation and heterogeneous layout work as future extensions.

The [follow-up, §§2–4](https://arxiv.org/pdf/1401.2039) and [long report, Figs. 5–6 and §V](https://www.cri.minesparis.psl.eu/classement/doc/E-395.pdf) give a more precise boundary.

* The user supplies the LaTeX rules and their composition order. In the worked goal the Schur transformation acts first, then CGNR. The Maude representation uses directed equations, including expansion of products over sums, to eliminate zeros and expose structure. Failure to establish an algorithm's precondition can reject it. The order and orientation matter for which candidates exist.
* Dependence analysis fuses compatible consecutive loops with common iterators until exhausted. Loop-local arrays are promoted and aligned. The generated Schur inner loop calls small specialized library operations. The library includes hand-written intrinsics. Neither maximal fusion nor distributive expansion alone minimizes spills or work on a new target.
* The long report explicitly limits this implementation to one threaded node. [Barthou's 2014 workshop slides, p. 14](https://indico.ph.ed.ac.uk/event/8/contributions/629/attachments/517/575/workshop2014.pdf#page=14) list distributed execution and GPUs as work in progress, mentioning StarPU. The sources here establish no multi-GPU timing for QIRAL.

## Which algebraic differences matter?

Use standard Hermitian Euclidean gamma matrices, unitary links and real $\kappa,\mu$. On an even periodic bipartite lattice the diagonal block for the displayed twisted Wilson operator is $M=I+2i\kappa\mu\gamma_5$. Its inverse is $(I-2i\kappa\mu\gamma_5)/(1+4\kappa^2\mu^2)$. This supplies a reason the pivot exists. The bare identity in the later Fig. 2 for $I\pm c\gamma_5$ requires $c\ne\pm1$ on a spin space with both chiralities. An odd periodic extent also spoils the inference that every hopping term is off diagonal in parity.

The earlier Fig. 1 has opposite hopping sign and interchanges the spin projectors relative to the later Fig. 1. With identical directed links, shifts and boundary phases this can be a change of basis. Conjugating by $\epsilon(x)\gamma_5$, $\epsilon(x)=(-1)^{\sum x_\nu}$, negates every hop and interchanges $I\pm\gamma_\nu$, leaving $M$ unchanged. Sources, solutions and insertions must transform with the basis. That equivalence does **not** remove the following difference.

### A source-dependent defect

Write $D_{ij}$ for the four parity blocks, $b=(b_e,b_o)$ and $S=D_{22}-D_{21}D_{11}^{-1}D_{12}$. Both descriptions match $x=A^{-1}b$. Define the signed Schur defect

$$
d=Sx_o-(b_o-D_{21}D_{11}^{-1}b_e).
$$

The earlier Algorithm 2 reconstructs $x_e=D_{11}^{-1}(b_e-D_{12}x_o)$. In the later Fig. 4 and long report Fig. 5 the even source is reassigned to $2\kappa b_e$ **after** forming the odd solution. Direct substitution in the matched equation gives

$$
Ax-b=\begin{pmatrix}(2\kappa-1)b_e\\ d+(2\kappa-1)D_{21}D_{11}^{-1}b_e\end{pmatrix}.
$$

The defect in the first row is independent of solver convergence. With exact Schur inversion the output differs from the correct one by the local term $((2\kappa-1)D_{11}^{-1}b_e,0)$. For this operator a point source changes the propagator **only at its source site**. Thus an odd-only source, checking only the reduced solution, or checking only noncoincident sink points can all miss it. A consistent hopping-parameter conversion would transform the full right-hand side or the full output. If a contact-subtracted observable were intended, it would require a different specification.

For a concrete analytic check take all periodic extents even and at least four, $\mu=0,\ \kappa=1/16$ and a unit even point source. Each direction's paired transport times complementary spin projectors has norm 2 with the unhalved convention. Hence the hopping perturbation has norm at most $8\kappa=1/2$ and the system is invertible for any such SU(3) links. The eight outputs of the point source are distinct. Summing their squares gives $\|D_{21}b_e\|^2=16\kappa^2$. With $d=0$ the full relative residual is $7\sqrt{17}/32$. The earlier rule gives zero.

This calculation concerns the printed rule. The generated excerpt in the long report displays a stencil loop and does not settle which reconstruction ran in the timed executable. A useful low-cost compiler check here is to keep the Schur solve as an opaque operation with residual $d$ and require the symbolic full defect to reduce to $(0,d)$, with any declared normalizations applied. It checks both reconstruction and the source convention without iterating or materializing the lattice.

## What did the timings select?

[Follow-up, Figs. 3, 5–6](https://arxiv.org/pdf/1401.2039) reports MCR2 fastest per iteration, CGNR with Schur fastest overall on the Nehalem-EX and Sandy Bridge comparisons. The displayed CGNR loop compares a recursively updated **squared** residual with its tolerance. The caption's error $10^{-14}$ alone does not specify a full reconstructed relative norm of that size.

The architecture comparison uses seconds times cores on $24^3\times48$. QIRAL without SSE intrinsics on Nehalem-EX was over twice as slow as tmLQCD. The ISPC route fell short of tuned intrinsics in this study. There was no corresponding tmLQCD Phi result in that comparison. The Phi efficiency plot uses a four-core baseline with four threads per core and goes to 60 cores. The Nehalem-EX efficiency plot instead uses $64^3\times128$, exceeds 95% through 32 cores with appropriate placement and then drops as the run crosses the machine's switch boundary.

An existing record can therefore reverse an iteration-based choice before trying any new timings. How often a generated specialization will be reused determines whether a further search is worthwhile. This evidence does not rank distributed plans at a common verified physical tolerance.
