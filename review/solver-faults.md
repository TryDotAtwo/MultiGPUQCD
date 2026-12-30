# Fault detection at the operator and solver boundaries

[Review](README.md) · [Accuracy](precision-and-reductions.md) · [Reproducible sums](quda-reproducible.md) · [Trajectory and data recovery](trajectory-reproduction.md)

## Evidence outside the QCD runs

Three different mechanisms are relevant. Their failure models and prices differ.

| Mechanism | Evidence | Limitation for a Dirac solve |
|---|---|---|
| Predict spatial checks from a stencil | [Algorithm-Based Fault Tolerance for Parallel Stencil Computations, §§3–4](https://arxiv.org/pdf/1909.00709#page=16) uses HotSpot3D, $512\times512\times8$ and $64\times64\times8$ tiles, eight OpenMP threads on Xeon E5-2640 v4. The study reports under 8% overhead without faults, with different recovery costs for online correction and periodic detection. | A tolerance of $10^{-5}$ was adequate for the chosen tile experiments. Spatial sums of link-weighted spinors generally do not close under the same recurrence as a constant-coefficient heat stencil. |
| Trust the outer solve and treat inner preconditioning as fallible | [Tolerating Silent Data Corruption in Opaque Preconditioners, Figs. 3–6 and discussion](https://arxiv.org/pdf/1404.5552#page=8) compares nested FGMRES with CG or GMRES and MueLu on an SPD Poisson problem. The comparison includes 32 MPI subdomains. In the example with detectors GMRES needs seven extra preconditioner calls versus twenty for CG. Including explicit residual checking each iteration brings both counts to **26 total applications**, with 91 versus 52 dot products. | The cheaper-looking detector can reverse the preference once right-preconditioned updates are priced. Fixed preconditioning, reliable outer state and the ability to evaluate the original operator are separate assumptions. The paper also treats a nonsymmetric case with ILU. |
| Compare predicted and recomputed recurrence quantities | [Pipe-PR-CG, §§3–6](https://arxiv.org/html/2409.16796v1) studies injected bit flips using Python on an i7-1185G7 without preconditioning. The experiments distinguish convergence-destroying errors from flips after which the method still converges. A relative gap threshold causes false alarms particularly for nos7 and 1138_bus. Adaptation after alarms reduces repeated recovery work. | The convergence label uses the specified tolerance and iteration range. It is not a test of an HMC action, a variable multigrid preconditioner, a GPU collective or a measured failure rate. |

In particular, a scheduler should not infer a failure probability from the fraction detected **conditional on injected faults**. A lower bound on the cost of detection includes any additional reductions, host synchronizations and stored states, even on a run in which no correction is performed.

## A transfer to gauge-dependent blocks

[The block SpMV method, pp. 4–5](https://www.iti.uni-stuttgart.de/fileadmin/rami/files/publications/2016/DSN_SchoeBKW2016.pdf#page=5) prepares weighted column sums of row blocks and compares their action on an input with weighted results. The mechanism generalizes to complex gauge operators as follows.

Let $X$ contain the input spinors, $D$ the fixed intended linear operator including boundary phases, links, normalization and any specified parity map, and $Y$ the computed block. For a test matrix $Z$ in output space, prepare $T=D^\dagger Z$. Then

$$ Z^\dagger Y-T^\dagger X=Z^\dagger E,\qquad E=Y-DX.$$

This algebra works for complex nonsymmetric, rectangular and parity-restricted maps with the proper adjoint. A projection suited to one output face need only use the rows of $D$ feeding that face. Precomputation moves the link dependence into $T$. On a distributed grid its construction can require an adjoint halo. Subsequently both scalar products can be formed where their respective fields reside with one reduction of their differences if the layouts agree. This can cost additional memory reads for $X,Y,Z,T$. It can also require keeping the original $X$ alive across an otherwise in-place operation.

For repeated uses of the same gauge field and coefficients, setup can be amortized. Changing the field during an MD trajectory, changing a shift without updating its diagonal contribution, a changed mass-dependent improvement term or an adaptive preconditioner can invalidate $T$. For a known family $D(\theta)=\sum_j c_j(\theta)D_j$, precomputing $D_j^\dagger Z$ allows recombination with **conjugated** coefficients if that costs less than rebuilding. A new geometry may require migrating or recomputing them. If an erroneous operator is used for both preparation and execution, the equality can hold identically.

## A conditional miss bound with rounding

The following is a derivation, not a measured feature of a QCD library. Consider a specified fault model under which $E$ is independent of the chosen probe, and choose a unit vector $z$ uniformly on the complex sphere in the $n$ output coordinates under test. Restrict $E$ to those coordinates. Suppose the measured row discrepancy $d$ satisfies

$$\|d-z^\dagger E\|_2\le B$$

with a bound uniform over these probes, including errors in preparing $D^\dagger z$ and in both reductions. A bound $\|\Delta T\|_2$ on its preparation contributes at most $\|\Delta T\|_2\|X\|_2$. The definition of nominal operator error must be explicit. If ordinary stencil rounding is excluded from the fault, include a bound on that rounding in $B$ as well. No such budget follows from the storage precision alone.

Accepting $\|d\|_2\le B$ implies $\|z^\dagger E\|_2\le2B$. For $E\ne0$, choose a unit leading left singular vector $u$. Then $\|z^\dagger E\|_2\ge\|E\|_2 |z^\dagger u|$. For $n\ge2$ normalize independent circular complex Gaussian entries to sample the sphere. Rotating $u$ to the first coordinate gives $|z^\dagger u|^2$ as one exponential divided by the sum of $n$ independent unit exponentials. Conditioning on the other $n-1$ entries gives survival probability $(1-t)^{n-1}$ for $0\le t\le1$. Therefore

$$\Pr(\text{pass}\mid E)\le
1-\left(1-\min\{1,(2B/\|E\|_2)^2\}\right)^{n-1}.$$

For $n=1$ the absolute projection factor is exactly one. For several independent probes independent of the same error, requiring all to pass raises the bound to the number of probes. Reusing one probe across iterations does not multiply independent probabilities. A change of algorithm based on older results can also destroy independence. Finite random generators, biased directions, correlated faults or faults in the checking path need their own treatment. The bound can be vacuous at large dimension, which explains the potential value of restricting a probe to a suspected region and the danger of overlooking errors outside it. For any fixed incomplete test space there are nonzero invisible errors.

## Choosing the boundary

A check that prevents propagating corrupt fields through many measurements can be worth more than one at every intermediate multiply. Conversely, an independently recomputed true residual already required at solve completion may settle the needed error bound at no incremental cost. It does not establish that a subsequent [bilinear uses the right source](quda-bilinear.md). A decision should compare the best existing recovery path to the new one. Charge the work caused by false alarms, recomputation, communication, lost overlap and retained storage. Credit avoided losses only over work still exposed, under the numerical and physics requirements. Without rates of harmful errors in that actual workload, the minimum avoided expected loss needed for break-even equals the incremental expected checking and recovery cost. The cited injection experiments alone cannot choose a repetition period.
