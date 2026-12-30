# A minimal bilinear expansion for a rational metric force

[Review](README.md) · [A Grid derivative discrepancy](grid-metric-force.md) · [Force reuse for shifted systems](shifted-columns.md)

A direct correction of [this Grid contraction](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L264-L294) would retain all eight weighted terms per quadratic denominator. The same equal-input derivative can be obtained with two elementary bilinear contractions per denominator. This follows by taking the divided difference **before** expanding the translated fields. The minimality result below concerns exact algebraic representations in a specified class, not the minimum number of network packets.

## Derivation for noncommuting perturbations

Let $L$ be self-adjoint, with admissible spectrum away from poles. Write $f=c+\sum_i r_i$, and suppress $i$ in

$$
 r(x)=\frac{a_0+a_1 x}{b_0+b_1 x+b_2x^2}=\frac{A(x)}{B(x)}.
$$

For $E=\delta L$ and $G=f(L)p$ the real variation of the quadratic form $\|f(L)p\|^2$ is $2\operatorname{Re}\langle G,\delta f(L)p\rangle$. The derivative of a rational function in an eigenbasis multiplies $E_{ij}$ by $[r(x_i)-r(x_j)]/(x_i-x_j)$, continued at equality by $r'$. This follows from the product rule and $\delta B^{-1}=-B^{-1}(\delta B)B^{-1}$. Here

$$
 r[x,y]=\frac{(a_1 b_0-a_0 b_1)-a_0b_2(x+y)-a_1b_2xy}{B(x)B(y)} .
$$

Put $u=B(L)^{-1}p$, $w=B(L)^{-1}G$, $\alpha=a_1b_0-a_0b_1$, $\eta=-a_0b_2$ and $\gamma=-a_1b_2$. Define $J(s,t)$ by pairing it against a link perturbation to obtain $\operatorname{Re}\langle s,Et\rangle$. The contribution is exactly

$$
 2J(w,\alpha u+\eta Lu)+2J(Lw,\eta u+\gamma Lu).
$$

This includes the derivative of both factors of $f$. In particular the $xy$ term is necessary for a linear numerator. Replacing $\delta f$ by $f'(L)E$ generally fails, since a local link perturbation mixes different eigenvectors. Use the source's sign and generator normalization consistently when mapping $J$ to [the symmetric two-shift helper](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L148-L164). Both [single-input derivative calls](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L303-L319) are covered. An arbitrary left-right matrix element needs its own product rule.

## Why four pairs suffice and are necessary for the displayed inverse metric

Consider universal expressions $\sum_{j=1}^m J(s_j(L)p,t_j(L)p)$ for arbitrary self-adjoint matrices and perturbations with spectrum of $L$ in an interval. For real functions a single pair contributes a **symmetric** coefficient matrix of rank at most two on any finite set of spectral points, by symmetrizing the outer product of the two evaluation vectors. Thus the rank of the kernel $(f^2)[x,y]$ gives a lower bound of half that rank on $m$.

In the [driver's scaled variable](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L570-L599), $f=1+500/(x+0.5)^2-500/(x+0.6)^2$. The square has two distinct poles, each of order four. A term $(x-z)^{-k}$ contributes

$$
 -\sum_{a=1}^{k}(x-z)^{-a}(y-z)^{-(k+1-a)}
$$

to its divided difference. In the four reciprocal powers at one pole the coefficient block is anti-triangular with a nonzero anti-diagonal from the order-four residue. The two blocks are independent, and the constant term drops out. The eight basis functions are linearly independent on an interval, by uniqueness of the principal parts at the two poles. Evaluation on eight distinct admissible points is already full rank, since multiplying any such combination by the common degree-eight denominator gives a polynomial of degree at most seven. The kernel therefore has rank eight. Four pairs are necessary and the two-per-term formula attains that number.

This bound does not rule out exploiting restricted spectra, lattice-specific perturbations, special sources, input-dependent coefficients, or a representation outside this class. Proportional numerators, pole cancellations or different rational degrees call for a fresh rank calculation.

## Work exposed by the source

* [First pass](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L207-L230) solves for each $u$ and builds $G$. [The second](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L231-L261) solves for $w$, requests the same $u$ again, and forms further products. In exact arithmetic two systems per term suffice. At finite precision the additional call may act as refinement. Reuse requires a sufficient residual for the actual force tolerance, including cancellation. Storing all $u$ trades live memory against recomputation. $Lu$ can be retained from the first pass or reconstructed.
* The eight calls in the intended sum each shift both inputs in every direction. For four momentum directions, two denominators and four shift axes the expression contains $4\cdot2\cdot8\cdot2\cdot4=512$ field shifts. Two contractions per term use 128 before cross-term batching. This counts source operations in the corrected expression. It is not a claim about optimized machine code for the discarded accumulator, concurrent messages, or physical bytes.
* Each [quadratic operator application](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/algorithms/LinearOperator.h#L483-L492) itself applies two lattice stencils. The [distributed implementation](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L245-L263) starts communication before [local contributions](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L299-L343) and then [adds remote legs](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L347-L399). Mixed-CG iteration counts, reductions and fixed-point convergence can dominate the contraction. A reduction in shift expressions by a factor of four cannot be assigned to the entire trajectory.

The useful baseline is a force consistent with the same kinetic energy. Preserve the independent action check and the momentum and link iteration criteria. If the force contraction is a small fraction of the total cost, this algebraic minimum is principally a simpler way of establishing the derivative.
