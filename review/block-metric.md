# Which residual does a preconditioned block solve control?

[Review index](README.md) · [Block and independent sources](krylov-and-eigenvectors.md) · [Domain-wall multigrid](hisq-domain-wall.md) · [Numerical accuracy](precision-and-reductions.md)

The [domain-wall multiple-RHS study by Boyle, §2.2, Fig. 2](https://arxiv.org/html/2409.03904v1#S2.F2) raises two separate questions. One concerns a factor in the printed solution update. The other survives even when that factor is restored and arithmetic is exact. A metric that is natural to the recurrence need not certify the requested residual.

## What the preceding and subsequent algorithms say

* [Dubrulle, Fig. 6.1](https://www.emis.de/ft/7593#page=11) updates the iterate using the direction block, an inverse small Gram matrix **and** the triangular factor of the residual. [Clark et al., Algorithm 1, line 10](https://arxiv.org/pdf/1710.09745#page=4) use the same product in the complex lattice case. They also deal with drift from mixed-precision arithmetic.
* [Boyle, Fig. 2, left and right line 10](https://arxiv.org/pdf/2409.03904v1#page=7) prints an update without the terminal $C_k$ on either side. The preconditioned column also mixes subscripts in the equation defining $S$. Below, $S$ always denotes the factor produced in the current iteration.
* [Meurant and Tichý, §8 and Algorithm 4](https://arxiv.org/pdf/2502.14979#page=17) give a Dubrulle-R recurrence retaining this factor and distinguish handling of dependent residuals. [Meurant, Papež and Tichý, §5, Algorithm 8](https://www.gerard-meurant.fr/Meurant_Papez_Tichy_2025.pdf#page=19) give a related split-preconditioned version for least squares. Its triangular factor multiplies the step on the right. Their setting involves a factor of the preconditioner and the normal equations. Access to an arbitrary multigrid application need not provide such a factor. This is algebraic corroboration, not evidence of the same implementation or an earlier domain-wall run.

### Derivation

Let $A$ denote the positive-definite Hermitian system on the relevant space, $P$ a fixed Hermitian positive-definite inverse preconditioner, $R=B-AX=qC$, $q^\dagger Pq=I$ and $Q=Pq$. This uses $P$ in place of the paper's $M^{-1}$. Assume full column rank at each factorization below and exact arithmetic. Let $D$ be the direction block, $Z=AD$, $N=(D^\dagger Z)^{-1}$ and let the next factorization be

$$
t=q-ZN=q_+S,\qquad S^\dagger S=t^\dagger Pt,\qquad C_+=SC .
$$

Then $q_+C_+=R-ADNC$. To preserve $B-AX_+=q_+C_+$, the step must be

$$
X_+ = X + D N C .
$$

Without $C$, the residual from the iterate differs from the recurrence by $ADN(C-I)$. Already for one RHS and a positive real rescaling of $B$ from a zero initial guess, the normalized direction stays the same while the solution increment must scale. This is also why changing the order of the two small factors is unsafe for a block.

The pinned [Grid update](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L285-L322) **includes the factor**. It forms the inverse of $D^\dagger Z$, multiplies it by the current $C$, updates the solution and both residual representatives, and applies the new $S$ to $C$. [The actual multiply](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/deflation/MultiRHSBlockCGLinalg.h#L115-L144) has the field columns on the left. The discrepancy is in the displayed recurrence. It does not establish a failure of the reported computation.

## A different issue in the stopping rule

[Initialization](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L227-L254) computes $Z=B-AX$ and $MZ=PZ$ in the code's notation. [ThinQRfact](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L125-L147) forms $(PZ)^\dagger Z$, symmetrizes the small matrix, factors it by Cholesky and rotates both blocks using the inverse triangular factor. [The denominators](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L167-L172) are ordinary squared source norms. [The block test](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L325-L371) uses the largest diagonal ratio of $C^\dagger C$ to those norms. Under the stated hypotheses the square root for column $i$ is

$$
\eta_i=\frac{\sqrt{r_i^\dagger P r_i}}{\|b_i\|_2},
\qquad
\rho_i=\frac{\|b_i-Ax_i\|_2}{\|b_i\|_2}.
$$

Knowing $0<\alpha I\preceq P\preceq\beta I$ on the actual residual space would give $\sqrt{\alpha}\rho_i\le\eta_i\le\sqrt{\beta}\rho_i$. In exact arithmetic $\eta_i\le\sqrt{\alpha}\,\tau$ would suffice for $\rho_i\le\tau$. Positive definiteness alone supplies no common numerical value of $\alpha$ for a family of preconditioners. Good conditioning of the preconditioned **operator** does not fix the scale of $P$ either.

### Counterexample for any requested $0<\tau<1/2$

Use one column, $A=\operatorname{diag}(1,3)$, $b=(1,1)^T$, $x_0=0$, and $P=\tau^2 I$. The first factor is $C_0=\tau\sqrt{2}$ and $D_0=\tau b/\sqrt{2}$. Hence $D_0^\dagger AD_0=2\tau^2$. The corrected update gives

$$
x_1=(1/2,1/2)^T,\quad r_1=(1/2,-1/2)^T,\quad
\rho_1=1/2,\quad\eta_1=\tau/2<\tau .
$$

There is no loss of rank at this step and no roundoff is required. Taking direct sums with distinct nonoverlapping source supports gives arbitrary block width. The statement is about the insufficiency of this test for a Euclidean acceptance rule. It does **not** say that the HDCG preconditioners of the paper have this scale. The metric may itself be the intended progress measure.

### What is actually checked?

[Grid's HDCG parameters](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGridParams.h#L87-L118) default to flexible PCG. The [construction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L528-L554) selects the block algorithm explicitly and warns about a nonstationary preconditioner if both the smoother and the coarse method are not set to Chebyshev together. The warning allows execution to continue. Fixed iteration count in an inner CG does not imply a fixed linear map. Even the first CG coefficient depends on the input direction. Fixed polynomials address this variability, without by themselves proving a positive lower bound in the required metric.

* [Flexible PCG](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L459-L478) instead updates the residual vectors and [checks their worst relative norm](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L493-L538). Finite-precision drift is still possible.
* Both branches recompute and print each true fine-system residual after their internal stopping decisions. In the inspected functions, a larger recomputed value does not force another step. The [outer vector wrapper](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L571-L595) reports the maximum again. [The example](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_hdcg_multigrid.cc#L154-L169) uses random sources and zero guesses. A consumer can use the existing residuals as acceptance evidence, rejecting nonfinite results and checking the worst column against the intended tolerance.
* [The fine operator](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L42-L48) here is the checkerboard Schur-preconditioned normal system. A condition on the original Dirac equation after reconstruction is a separate contract. The [block timer](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L256-L276) starts after initial preconditioning and QR and stops before the true residual loop. The loop index starts at zero. The wider wrapper timer includes the inner diagnostic loop and excludes its own final check and the preceding cache eviction. Consequently even seconds per solve can have distinct meanings within this revision.
* [The factorization](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/iterative/AdefMrhs.h#L134-L146) explicitly inverts a Cholesky factor. Dependent sources or converged columns can make it singular. A general QR implementation that completes an orthogonal basis under rank loss does not justify that inverse. For dependent columns, preserve the reconstruction map to every physical RHS, or switch to independent solves for unresolved columns. A direct QR of the unweighted fields would change the metric. See [projection and TSQR](blending.md) for a related, unweighted case.

## What can be assigned to the block method?

[Table 2 and §3.4.3](https://arxiv.org/html/2409.03904v1#S3) concern $48^3\times96\times24$, 18 Frontier nodes and twelve solves. At 62 eigenvectors, compare 602 s for FlexADEF2, 570 s for FlexADEF2 with the stationary preconditioner and 480 s for PrecBlockCGrQ. With that preconditioner held fixed, the observed ratio is **570/480 = 1.1875**. At 62 filtered vectors the 720 to 499 s comparison also changes the preconditioner. The roughly twentyfold ratio to red-black CG includes the entire hierarchy and a different baseline. No equal setup cost or matched residual distributions follow from those ratios.

With filtering, raising the block size from 12 to 24 reduces the reported outer count from 123 to 108. To improve time per RHS, if these counts carry over exactly, the cost per iteration for the block of 24 must be below $2(123/108)$ times that of 12, ignoring any change in setup. The paper reports that the linear algebra grows to over 20% and the iteration reduction does not pay. The 24-column result is a counterweight to choosing the largest available tile.

There is an unresolved timing distinction in this preprint. Table 2's fastest entry is 460 s (108 iterations, 64 eigenvectors). Table 4 calls its breakdown the fastest run and lists a total of 417 s. Its components include a 368 s preconditioner, with 223 s smoothing and 100 s coarse solve inside it. The text also gives a 22.5 ratio, whereas the Table 2 entries give $9288/460\simeq20.19$. Without common timing boundaries or run identity, retain the rows separately. The later source's multiple timers illustrate a possible mechanism, not a retrospective explanation.

**Consequence.** Compare time to the same accepted residual on every needed RHS. The printed $C$ omission, preconditioner scaling, finite-precision drift, rank loss and timing boundaries are different issues with different remedies. A faster Gram product alone resolves none of them.
