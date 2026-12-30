# 41 instead of 81 wave probes for a Hermitian box

[Review](README.md) · [Periodic probes](hdcg-phases.md) · [Temporary seam phases](seam-probes.md) · [Winding channels](twist-projection.md) · [Domain-wall multigrid](hisq-domain-wall.md)

**A Hermitian stencil on the full four-dimensional radius-one box can be recovered with 41 complete basis probes, at condition number at most $2+\sqrt3$, if reciprocal directed weights are available during setup.** At $b$ basis vectors per block this means $41b$ fine input columns. It reaches a dimension bound for complete matrix-valued probes. The method couples different rows during decoding. It is a mathematical proposal, not a timing or a feature attributed to a production library.

## Why change the allowed probes?

[Boyle's HDCG, Eqs. 31–36](https://arxiv.org/pdf/1402.2585#page=20) and [the multiple-RHS formulation, Eqs. 16–18](https://arxiv.org/pdf/2409.03904#page=12) motivate counting 81 fine applications per basis vector. Standard matrix recovery also distinguishes independent rows from symmetry-based substitution. See [Gebremedhin et al. on star and acyclic coloring](https://www.cs.purdue.edu/homes/apothen/Papers/acyclic-SISC.pdf) and [fixed-sparsity recovery, §1.3.1](https://arxiv.org/pdf/2402.09379#page=5). The construction here instead uses known shifts, adjoint pairing and a change in the operator that generates each observation.

A useful physical precedent for the algebra is the use of reciprocal forward and backward weights in Wilson fermions. [Danzer and Gattringer 2008, Eqs. 5–8](https://arxiv.org/pdf/0809.2736#page=2) collect them at a boundary. [Their 2012 study, Eqs. 2–4](https://arxiv.org/pdf/1204.1020#page=2) uses a Laurent expansion and conjugacy of opposite sectors. Here weights label open paths between blocks of a **fixed linear operator**. No determinant is changed and no new ensemble or physical chemical potential is proposed.

## Hypotheses and observation

Consider a periodic block lattice of any size. The support on its covering lattice is a box of integer offsets $-r_\mu,\ldots,r_\mu$ in dimension $\mu$, of odd size $2M+1>1$. Use balanced mixed radices

$$
w_1=1,\quad w_\mu=\prod_{\nu<\mu}(2r_\nu+1),\qquad
k=w\cdot\delta.
$$

The first digit fills an integer interval. Translating the interval already filled by consecutive multiples of its length gives a larger interval with no overlap. By induction this labels the box bijectively by $-M,\ldots,M$, with $\delta_{-k}=-\delta_k$. In four dimensions at radius one, $w=(1,3,9,27)$ and $M=40$.

Let $C_k(a)$ be the $b\times b$ matrix from row block $a$ to $a+\delta_k$. It includes the chosen base field and boundary signs. Assume the lifted coefficients satisfy

$$
C_0(a)=C_0(a)^\dagger,\qquad C_{-k}(a)=C_k(a-\delta_k)^\dagger.
$$

Adjoint-paired paths on the cover have this property. With coincident periodic neighbors, Hermiticity of the folded matrix alone would be insufficient.

A complete observation at $z\ne0$ returns, at every row,

$$
Y(a;z)=\sum_{k=-M}^M z^k C_k(a).
$$

To realize this, use one block-constant coarse source per basis component. Weight a directed fine hop crossing a block boundary in direction $\pm\mu$ by $z^{\pm w_\mu}$. Count the global wrap with its actual direction. Within-block hops have weight one. Crossings telescope along each path. The fifth dimension may be entirely within a block. Local four-dimensional pivots and on-site terms are unchanged. This needs no fine path expansion when each constituent hop can be tagged.

**Crucial adjoint rule.** For a Hermitian product $H=S^\dagger S$ with tagged constituent $S(z)$ one needs

$$
H(z)=S(1/\bar z)^\dagger S(z).
$$

Indeed, a term tagged $z^k$ in $S$ must carry $z^{-k}$ after reversal. Calling the ordinary normal product of $S(z)$ would give $\bar z^k$ instead. These agree only on the unit circle in general. In particular a retraced path must receive weight one. The nonunitary products here are evaluated, never passed to CG as physical Hermitian systems.

## Recovery

Put $n=M+1$, choose $\rho>1$, and evaluate at $z_j=\rho\exp(2\pi i j/n)$ for $0\le j<n$. Compute the discrete Fourier coefficients $Y_k=n^{-1}\sum_j e^{-2\pi i jk/n}Y(z_j)$. The zero channel is $C_0$. Every other channel has just two terms. With $e=n-k$ and $\tau=\rho^{-n}$,

$$
D_k(a)=\rho^{-k}Y_k(a)
=C_k(a)+\tau\,C_e(a-\delta_e)^\dagger,\qquad 1\le k\le M.
$$

Collect the positive labels as $C$. The second operation is a real-linear isometry $J$, a permutation followed by conjugate transpose. Thus $D=(I+\tau J)C$ and the inverse exists because $\tau<1$. The remaining coefficients follow by adjoint pairing. In particular

$$
(J^2 C)_k(a)=C_k(a-\delta_k-\delta_e).
$$

This is a pure translation, so its order is finite on the torus. The inverse can be implemented by a cyclic recurrence, a sum of permuted blocks, or a controlled local approximation. The cost of that choice is material.

## Exact information comparison

Per block there are $(2M+1)b^2$ independent real parameters in the unrestricted lifted Hermitian family. Each complete probe returns at most $2b^2$ real numbers per block. Hence at least $M+1$ complete probes are needed. Adaptive linear queries have the same lower bound by perturbing inside the nullspace of the observations on a reference instance. A positive-definiteness constraint does not reduce dimension near a strictly positive scalar diagonal. The construction attains the bound.

With only unit-modulus waves, even joint decoding can require $2M+1$ complete probes. Restrict the unknowns to coefficients constant in $a$. Then every block returns the same **Hermitian** matrix at any single wave, just $b^2$ real numbers. Hermiticity alone therefore does not halve the number of ordinary Fourier samples.

These counts concern full waves with all $b$ basis inputs and arbitrary lifted coefficients. With individual input columns the real dimension lower bound is $\lceil(2M+1)b/2\rceil$, potentially below $(M+1)b$. The proof does not exclude savings from non-wave measurements of a fixed operator, additional fine structure or a reduced target that sums some windings.

## Conditioning in the lifted Frobenius norm

Use the sum of squared Frobenius norms of all coefficients, including both signs, and the mean squared norm of the samples over $j$, summed over sites. Parseval turns the latter into the sum of squared norms of the $Y_k$. In a pair $k,e$ the extreme singular values of the map on positive coefficients, before counting their negative copies, are those of

$$
B_k=\begin{pmatrix}\rho^k&\rho^{-e}\\\rho^{-k}&\rho^e\end{pmatrix}
=\operatorname{diag}(\rho^k,\rho^e)
\begin{pmatrix}1&\tau\\\tau&1\end{pmatrix}.
$$

For the upper bound apply the triangle inequality to the two components since the cross terms are isometries. For the lower bound solve for either component by eliminating the other. The remaining operator has the form $I-\tau^2 T$ with $T$ a translation, whose inverse norm is at most $1/(1-\tau^2)$. This bounds the inverse componentwise by $|B_k^{-1}|$, which has the same spectral norm as $B_k^{-1}$ by diagonal sign flips. Constant real scalar multiples of the identity attain both extremes. When $k=e$, constant Hermitian and anti-Hermitian inputs respectively realize the plus and minus cases.

Write $t=n\log\rho$. The determinant is $2\sinh t$ and the squared Frobenius norm is $4\cosh t\cosh((k-e)t/n)$. Hence for the ratio $K_k$ of the two singular values,

$$
K_k+K_k^{-1}=2\coth t\,\cosh((k-e)t/n).
$$

All pairs have the same determinant, so the largest singular value and smallest singular value both occur at the extreme labels $1,M$. To include the diagonal channel with gain one, choose

$$
t=\operatorname{arsinh}(1)=\log(1+\sqrt2),\qquad \rho=e^{t/n}.
$$

Each pair's singular values in the stated norm are those of $B_k$ divided by $\sqrt2$, because a negative copy is determined by every positive channel. Their product is then exactly one. The diagonal channel lies between them, and $K+K^{-1}\le2\coth t\cosh t=4$. This proves $K\le2+\sqrt3$ independently of volume and box size. The bound approaches equality as $M$ grows. This radius is justified by balancing the determinant in the chosen norm. It is not a claim of fastest runtime.

Only decoding is covered by this bound. Nonunitary tagging can change cancellation in the fine application, and transfer and reduction precision still matter. The most amplified net path weight here is $\rho^M<1+\sqrt2$. This is not a forward-error bound for an arbitrary chain of intermediate operations.

## Where the software path differs

[Grid's Möbius HDCG example](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_hdcg_multigrid.cc#L124-L150) wraps [the Schur operator and its dagger](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/LinearOperator.h#L414-L436) through [the normal product](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/LinearOperator.h#L375-L400) and [a Hermitian adaptor](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/LinearOperator.h#L256-L267). [Gauge import](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/WilsonFermion5DImplementation.h#L144-L175) calls [a doubled store](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/WilsonImpl.h#L136-L165) that obtains backward phases by conjugation. Merely supplying a nonunit boundary phase to that interface is wrong for this experiment. A possible implementation separates immutable physical links from two directed weights and evaluates the reversed factor with the reciprocal-conjugate parameter. On a single-link out-and-back path the two factors must cancel. The fine operator and physical stopping rule used after setup are unchanged.

A full comparison must count the new tags, projection precision, decoding, extra storage and communication against the $40b$ fine applications avoided in the four-dimensional case. [The earlier comparison of domain-wall algorithms](https://arxiv.org/pdf/2103.05034#page=1) reports over 4000 applications for an 81-point setup and also develops ways of avoiding that stencil in the first place. A lower probe count does not establish that the four-hop choice wins against those alternatives.
