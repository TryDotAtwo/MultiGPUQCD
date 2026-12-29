# Could a small projected matrix have missed a mode?

[Review index](README.md) · [Paired moments](paired-moments.md) · [Sign and coverage](sign-projection.md) · [Measurement noise](trace-estimation.md)

The problem is to distinguish a complete projected space from a strict subset when the small matrix already looks nonsingular. This note derives a one-sided randomized check with explicit hypotheses. It concerns the rank **inside a fixed contour**. No such test can recover a root left outside that contour. The probability below concerns random test vectors conditional on a fixed operator. It is not a rate of exceptional configurations, a posterior probability of a correct sign, or a proof of deterministic completeness.

## Relation to existing methods

[Di Napoli, Polizzi and Saad](https://arxiv.org/pdf/1308.4275) study stochastic estimates to size spectral intervals. Rounding an approximate trace to choose a block size is useful even when a parity decision could not tolerate an error of one. [Yin](https://arxiv.org/pdf/1503.05035) studies counting by contour integration with a semisimplicity assumption. [Imakura, Morikuni and Takayasu](https://arxiv.org/pdf/1904.06277) study verified partial eigenpairs of a Hermitian generalized problem. One cannot simply transfer the latter's hypotheses to an indefinite metric.

Related mathematical tools include [Shah, §2](https://math.berkeley.edu/~rdshah/files/compressions.pdf?v=j2a#page=3), which reduces random compression questions to Schur complements and small-ball probabilities, and the analysis of unstable indefinite Nyström cores by [Nakatsukasa and Park](https://arxiv.org/pdf/2212.01127) and [Chen et al.](https://arxiv.org/pdf/2608.20531). The following argument exploits idempotence and a unitary involution. It does not assume a well-conditioned eigenvector matrix. No assertion about first use or performance follows.

## A held-out scalar

Let $P^2=P$, $P^\dagger J=JP$, $J=J^\dagger=J^{-1}$. After all choices made from previous observations, freeze a trial block $W$ with $k$ columns for which $K=W^\dagger JPW$ is proven invertible. Allow an empty block. Write $Z=PW$. Then $K=Z^\dagger JZ$ and

$$P_0=ZK^{-1}Z^\dagger J,\qquad F=P-P_0.$$

$P_0$ is the $J$-orthogonal projector onto the span of $Z$. Since $PP_0=P_0P=P_0$, $F$ is itself a $J$-self-adjoint projector of rank $\operatorname{rank}P-k$. Thus $H=JF$ is Hermitian, and each nonzero eigenvalue has magnitude **at least one**. Indeed multiplication by $J$ preserves singular values. In an orthonormal basis beginning with the range of $F$, its nonzero row block has the form $[I,B]$, whose squared singular values are those of $I+BB^\dagger$.

Draw a fresh vector $y$ of independent standard circular complex normals with $\mathbb E|y_i|^2=1$ on the independent lattice degrees of freedom. The extra row and column of the augmented moment suffice. Set

$$b=W^\dagger JPy,\qquad d=y^\dagger JPy,\qquad s=d-b^\dagger K^{-1}b=y^\dagger H y.$$

If the space is complete, $s=0$ identically. If a dimension is missing, for every $t\ge0$,

$$\Pr\{|s|\le t\mid P,W\}\ \le\ 1-e^{-t}.$$

**Proof.** Diagonalize $H$. Unitary invariance writes $s$ as a signed sum of independent unit exponentials with coefficient magnitudes at least one. If all coefficients have the same sign, the magnitude dominates one exponential. Otherwise retain one opposite-sign pair $aX-b'Y$ with $a,b'\ge1$ and condition on the rest. The pair has density $e^{-x/a}/(a+b')$ for $x\ge0$ and $e^{x/b'}/(a+b')$ for $x<0$, by convolution. Among intervals of length $2t$, the maximum mass occurs with equal endpoint densities, at endpoints $-2b't/(a+b')$ and $2at/(a+b')$. The mass is $1-e^{-2t/(a+b')}\le1-e^{-t}$. Conditioning removes all dependence on the other terms. The bound is attained already by an orthogonal rank-one missed direction.

This proof uses the variance convention explicitly. Dividing $y$ by its measured norm changes the law. For real random signs, take $P$ projecting onto $(1,-1)/\sqrt2$ in a positive chiral block, $W$ empty. Half the sign vectors give zero even though a dimension is missing. A vector used to choose $W$ or the contour is not held out.

## What can be certified with imperfect solves?

Let the Hermitian augmented matrix with blocks $K,b,b^\dagger,d$ be $B$. Suppose the calculated Hermitian $\widehat B$ has an operator-norm error bound $\epsilon$, and $\sigma_{\min}(K)\ge g>0$ is certified. For any computed coefficient vector $c$, put $v=(-c,1)^T$ and let $u$ bound $\|b-Kc\|_2$. Completing the square gives

$$|s-v^\dagger\widehat B v|\le \epsilon(1+\|c\|_2^2)+u^2/g.$$

Here $u$ can be the norm of the calculated block residual plus $\epsilon\|v\|_2$ with the needed arithmetic bounds. The inner small solve enters quadratically. Take $\epsilon$ from the actual quadrature, solve and rounding analysis, for example the [paired-moment bounds](paired-moments.md). Errors amplified by a nearly singular core can make the result inconclusive. A finite Gaussian generator also requires its own justification. If one has a coupling to an ideal draw with vector difference at most $\eta$, add at most $\|H\|_2(2\|\widehat y\|_2\eta+\eta^2)$ for this difference and include any probability that the coupling fails. The mathematical result alone makes no claim about a particular generator.

With predetermined $t$ report a small witness only if the entire enclosure implies $|s|\le t$. An enclosure excluding zero proves incompleteness under the deterministic error assumptions, even if no probability model is trusted. Ambiguous enclosures can be refined for that **same** draw without silently replacing difficult probes.

For $q$ independent held-out probes with the same frozen problem and threshold, requiring all to be small bounds the false-completeness probability by $(1-e^{-t})^q$. Given an allowed failure probability $\alpha$ in $(0,1)$ this requires $t\le-\log(1-\alpha^{1/q})$. This is a risk bound specified by a numerical contract, not a reason to invent an acceptable failure probability. Repeated attempts with new contours, widths, or draws after failure require a simultaneous or sequential guarantee across all decisions. Avoid selecting the most favourable draw or conditioning on easy solver convergence. If probabilistic sign errors are inadmissible, use this only to **detect** missing dimensions or prioritize a deterministic check.

## Work that can reverse the decision

The augmented block includes cross terms. With stored $Z$ one may form $b=Z^\dagger Jy$. Without it, paired half-contour contractions need the old and new columns or equivalent retained data. A fresh probe after discarding every shifted solution can require another pass. Independently drawn probes can be reserved before the original pass only if every choice defining $P,W$ remains independent of their information, including any data-dependent termination affecting that choice. Count that reservation and its opportunity cost. Compare with full-space checks, deterministic dimension bounds and falling back to another sign method on the same field. A large worst-case projection error may dominate any benefit from less stringent local residuals. Actual usefulness on distributed Wilson ensembles is open.
