# Reusing a Krylov polynomial across stochastic sources

**Decision.** A fixed recurrence after a successful seed solve is a serious candidate when repeated dot products or breakdowns dominate. It can be used for a verified initial solution, for a preconditioner, or as part of a corrected trace estimator. The common iteration count by itself certifies neither the accuracy of each solve nor an unbiased estimate of the inverse trace.

## What has been tried

* [Morgan and Wilcox, Lattice 2007](https://arxiv.org/abs/0710.1988) reuse eigeninformation from preceding solves in deflated BiCGStab. Wilson symmetry supplies a route to left vectors. Subsequent solves still adapt. [Embree et al., Algorithms 1–2](https://arxiv.org/pdf/2502.18317#page=13) instead reuse a GMRES polynomial or nested polynomials via harmonic Ritz roots. This is adjacent numerical linear algebra. Their convection–diffusion example does not give an LQCD speed.
* [Luke et al., Lattice 2026, §§2–3](https://arxiv.org/pdf/2611.26854#page=3) save recurrence coefficients and apply them on later noise vectors. Their Twin BiCG recurrence after setup uses one operator application per iteration, Twin BiCGStab two, both without the dot products of the corresponding adaptive recurrences. This permits a fixed length batch. Halo exchanges for distributed operator applications remain. Explicit residual checks, trace contractions and sample statistics can still require reductions.
* [Lashomb et al., §6, Tables 5–6](https://arxiv.org/pdf/2306.09559#page=16), cited in Luke et al. as ref. 5, use different-degree GMRES polynomials, deflation and a multilevel sum of differences. They include the trace of the low-degree polynomial by probing. On their $24^4$ example, increasing eigensolver work shrank the spread in Table 5. For matrix 5 the total changed from 16.3 to 3.22 hours. For matrix 8 the eigenvector stage rose from 44.1 to 73.1 minutes while the last Monte Carlo stage fell from 81 to 35 minutes. This is evidence about the whole allocation of work, not a GPU scaling curve. [Earlier subtraction comparisons](https://arxiv.org/abs/1903.06986) also show sensitivity to hopping parameter, insertion and the separation of the lowest eigenvalues.

### The different speedups in the 2026 paper

| Case in [Figs. 2–5 and Tables 2–3](https://arxiv.org/pdf/2611.26854#page=5) | Reported result | Limits of the comparison |
|---|---|---|
| A, $16^3\times48$, Wilson on $2+1+1$ HISQ sea fields, Delta A100 | Twin BiCGStab 5.22× over ordinary BiCGStab, batched 8.21×. Twin BiCG 4.47× and 7.00×. | Average trace times relative to the slowest average solver. Standard BiCGStab fails on 54% and 86% of the noises on two matrices, zero on the rest. For A9025 the first 15 attempts fail before obtaining a reusable polynomial. |
| B, $24^3\times64$, same discretization combination, different mass | 1.84× and 1.82× for the two unbatched Twin methods. | No batched B result in Table 2. Ordinary BiCGStab beats Twin BiCG on most B matrices, yet two high-failure cases reverse the mean. Both A and B figures specify relative solve tolerance $10^{-3}$, with different volume-scaled trace tolerances. |
| J, $24^4$ quenched Wilson at $\kappa=0.157$, A100 | Polynomial subtraction 3.52× and subtraction plus SVD 17.01× over the Hutchinson baseline. | **Different intervention and ensemble.** The baseline uses BiCGStab with $10^{-5}$ tolerance. The paper includes singular-value work averaging 11% of total time for the combined path. This result must not be multiplied by the Twin factors. |

These are reported timings. They do not give a controlled comparison against a production multigrid solver at a specified decomposition, or a measured savings in inter-node reductions. The difference between mean and typical configuration is consequential even for throughput. Finishing all required fields charges for failed attempts and a long tail. Discarding hard fields can change the physics.

## A test of the isotropy argument

Let $A$ be invertible and $p$ the polynomial built by a successful initial solve with zero initial guess. Set $R=I-Ap(A)$. For **fresh** noise $z$ of conditional second moment $E[zz^\dagger\mid p]=I$, elementary trace identities give

$$
 E[\|Rz\|^2\mid p]=\|R\|_F^2,\qquad
 E[z^\dagger p(A)z\mid p]=\mathrm{tr}\,p(A).
$$

No normality is required. The first equality in the spirit of [§2.1, footnote 1](https://arxiv.org/pdf/2611.26854#page=3) controls an average for independent noise given a polynomial. It does not bound the Frobenius norm by the observed residual on the seed which **selected** the polynomial. The second expectation differs from $\mathrm{tr}\,A^{-1}$ by $-\mathrm{tr}(A^{-1}R)$. Even if the noise is isotropic, the distribution of the seed conditioned on a successful solve can differ from that of later sources.

### Counterexample in exact arithmetic

Take $u=(1,1,2)^T/\sqrt{6}$, $A=I+(\lambda-1)uu^T$ with $\lambda>0$ and $\lambda\ne1$. This matrix is real, symmetric positive definite and has only two distinct eigenvalues. Use independent equiprobable signs in each entry of a three-component source. Run BiCG with equal right and shadow residuals and zero initial guess, stopping on an exact solution. In this case the method reduces to CG.

* Two out of eight seeds are orthogonal to $u$. They solve exactly in one step with $p(A)=I$. On the seed the residual is zero. For fresh signs its expected squared norm is $(1-\lambda)^2$.
* No sign vector is parallel to $u$. Each of the other six seeds has both spectral components and solves exactly in two steps, with a polynomial agreeing with $A^{-1}$ on both eigenvalues. It is correct on all future vectors.

Thus **all seed solves succeed**. On the first branch the expected reused estimate is 3 while the target is $2+1/\lambda$. Even after averaging over the seed the bias for a later source is $(1-1/\lambda)/4$. For independent fourth roots of unity the same example has the first branch with probability $4/64$, since the first two entries must both equal the negative of the third. These probabilities are counts in this example. They say nothing about failure frequencies on an ensemble.

This refutes a general inference from isotropy to unbiased reuse, even with an orthogonal eigenbasis. It does not establish that Luke et al. accepted any source with an excessive residual, or that their code actually used an uncorrected estimate outside tolerance. A fixed-length recurrence can finish at the same iteration for all columns while their true residuals differ.

## How the alternative enters a legal plan

**If the deliverable is a solution per source**, apply the saved recurrence, form $r_j=b_j-Ax_j$ in the required operator and precision, and compare every required criterion. A batched reduction can collect all column norms. Correct failed columns using the residual equation or another supported solver. A common stopping decision must preserve the individual contracts. Keep the original source IDs through compaction. Replacing unsuccessful sources with fresh noise can silently condition the distribution.

**If the deliverable is a trace**, for any fixed approximation $P$ the exact identity is

$$
 \mathrm{tr}(\Gamma A^{-1})
 =\mathrm{tr}(\Gamma P)+\mathrm{tr}(\Gamma A^{-1}(I-AP)).
$$

For $P=p(A)$ this is polynomial subtraction, with a residual solve representation of the correction. Estimate the terms using samples with valid conditional moments, or compute an available term exactly. Pairing, approximate solves and nonlinear products require their own covariance and accuracy analysis. If the polynomial was learned from stochastic sources, use independent measurement noise conditional on training, or a justified leave-out construction. Failed training attempts are setup cost. [Corrected measurement methods](corrected-measurements.md) explain the related split of cheap and expensive samples.

If only a deterministic error bound is needed, Cauchy–Schwarz gives $|\mathrm{tr}(\Gamma A^{-1}R)|\le\|\Gamma A^{-1}\|_F\|R\|_F$. A single training residual does not supply either factor. A full error target also concerns gauge sampling, stochastic noise and the specified physical fit. Apparent precision from increasing the number of reused sources cannot remove a shared systematic error.

**If the goal is time**, compare against the best legal alternative with the same source set. For seed/setup time $S$, later batch cost $B_j$ including verification, repair time $F_j$, and a competing time $T_0$, the fixed-work saving is $T_0-S-\sum_j(B_j+F_j)$ in the serial-batch model. When operations overlap use observed critical-path time instead. Estimate the distribution of $S$ and $\{F_j\}$ jointly. Hard matrices can affect both. Reuse can still win if it avoids repeated breakdowns. With a cheap robust preconditioned baseline, an expensive seed or strong repetition of stencil traffic, it may lose even if no dot product is left inside the recurrence. See [multiple RHS](krylov-and-eigenvectors.md) and [precision and reductions](precision-and-reductions.md).
