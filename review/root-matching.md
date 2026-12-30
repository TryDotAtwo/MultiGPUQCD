# Geometric rooting after a GPU eigensolve

[Review](README.md) · [Direct density tests](real-density-tests.md) · [Light-number projection](light-triality.md) · [Dense memory and parallelism](magma-reduction.md)

## The method and the level of evidence

[Golterman, Shamir and Svetitsky](https://arxiv.org/abs/hep-lat/0602026) discussed the phase ambiguity of taking a fourth root at nonzero real chemical potential and the need to resolve taste multiplets. [Giordano et al., Sec. II C and Eqs. (9)–(11)](https://arxiv.org/pdf/1911.00043v2#page=6) take a related route in the reduced spectrum. For two light flavors, they group eigenvalues into doublets minimizing the total distance, with the Blossom algorithm. Their Ref. 75 is Kolmogorov's [Blossom V](https://pub.ista.ac.at/~vnk/software.html), whose source code is identified by its author as licensed for research use. The analysis does not identify a parallel matching implementation.

For each pair take the square root of its product on the side nearest the two original eigenvalues. Rotate all representatives by a common phase so the product inside the unit circle is real positive. The reciprocal-conjugate partners must remain paired consistently. With spatial lattice volume $V_s=N_s^3$, this leaves $3V_s$ representatives $\widetilde\xi_i$ from $6V_s$ inputs. The ratio in quark fugacity $w=\exp(\mu_q/T)$ on each field is

$$
w^{-3V_s/2}\prod_{i=1}^{3V_s}\frac{\widetilde\xi_i-w}{\widetilde\xi_i-1}.
$$

Matching first gives a finite Laurent polynomial on the even lattices considered. The nonanalytic choices in the gauge field include a change of optimal matching and the global phase convention. This defines a finite-spacing alternative to continuing square roots term by term in $\mu_q$, with no automatic guarantee of an equivalent continuum extrapolation or differentiability for a molecular-dynamics force.

[Sec. III and Figs. 4–11](https://arxiv.org/pdf/1911.00043v2#page=7) use $N_t=4$, spatial sides 6, 8, 10 and 12, $\beta=3.32$ to 3.35 and around 20,000 configurations per point separated by ten HMC trajectories. The authors identify full GPU MAGMA diagonalization on each field as the most expensive step, scaling approximately as $N_s^9$. Their Ref. 76 itself cites the [Magma algebra system](https://magma.maths.usyd.edu.au/magma/faq/citing), a bibliographic mismatch. They report arbitrary-precision polynomial coefficients, gauge averaging and arbitrary-precision Aberth root finding. Timing of the matching, precision schedule and multi-node scaling are not given by that attribution.

The authors found positive phase correlation between prescriptions, particularly for small real chemical potential. Removing coefficients statistically compatible with zero left the nearby zeros stable in their Fig. 6 comparison. At $\beta=3.35$ their linear fits in inverse volume use sides 8, 10 and 12. The exponent could not be fitted freely. They report a limiting radius around $\mu_B/T=2$ near crossover and the leading singularity away from the real axis. No well-separated taste doublets were observed on these coarse lattices. [The light-only path raises an additional symmetry question](light-triality.md). Testing a truncation of uncertain coefficients after imposing a restriction cannot test whether that restriction itself was valid.

## What a distributed implementation must decide

For Euclidean distance, inversion $J(\xi)=1/\xi^*$ changes distances by $|J(x)-J(y)|=|x-y|/(|x||y|)$. Minimizing the total distance separately in the two halves need not give reciprocal matchings.

Consider four distinct real points $d<0<a<b<c$ of magnitude below one. For four ordered points on a line the unique minimum pairs consecutive points, since either alternative adds twice the central gap. The inner solution pairs $(d,a),(b,c)$. The sorted reciprocals correspond to $(d,c,b,a)$, giving $(d,c),(b,a)$ in original labels. A common rotation preserves these distances and can set the interior product phase to zero. A small angular perturbation followed by another common rotation also breaks any square-root sign tie while preserving the strict matching gaps. This is a metric counterexample, without an assumption that such a quadruple is a complete QCD spectrum.

Matching inside and transporting the pairs outside retains the prescribed inside objective. If instead the required objective is the sum of *both* halves with constrained reciprocal pairing, optimize the inside matching with edge costs $|x-y|+|J(x)-J(y)|$. These are distinct objectives. The cited description of pair choice and its symmetric partner is insufficient to infer all graph restrictions or tie rules of an executable. Partitioning by angle, device or arbitrary nearest-neighbor count can exclude an optimal edge. Sorting within a tile does not resolve that problem.

An explicit stability condition is available. With fixed labels and an unchanged admissible graph, suppose every point $i$ moves by at most $\delta_i$. Each perfect matching's Euclidean cost changes by at most $\sum_i\delta_i$, since each vertex is used once. If a lower bound on the gap to any other matching exceeds twice this sum, its identity is stable. Include the errors of the reciprocal points as well if they enter the objective. A small residual of a nonnormal eigensolve alone need not bound $\delta_i$. Failure of the gap test does not prove a switch. Degeneracy, membership across the unit circle and branch choices need their own treatment.

A useful division of labor is to distribute fields first when one spectrum can be obtained within the memory limit, then move spectra and the necessary metadata to matching and coefficient tasks. For one full complex binary64 spectrum that is $16(6V_s)$ bytes, versus $16(6V_s)^2$ bytes for one dense matrix before workspace. A naïve complete edge list for matching can bring quadratic storage back. Evidence of a fast GPU eigensolve is insufficient to choose a complete-graph layout or to bound time to a statistically stable zero. The common phase, polynomial normalization, arithmetic precision, and correlated resampling across coefficients all survive a change in device assignment.
