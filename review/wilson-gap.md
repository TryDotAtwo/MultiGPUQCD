# A pairwise bound for the Wilson kernel

[Review index](README.md) · [Chebyshev windows](chebyshev-window.md) · [Brillouin](brillouin-spectrum.md) · [Sign and inertia](sign-local-bound.md)

**Result derived here.** For the standard Wilson operator with $r=1$, no clover term, lattice spacing set to one and unitary shifts $T_i$, define

$$
 C_i=\tfrac12(T_i+T_i^\dagger),\qquad
 S_i=(T_i-T_i^\dagger)/(2\mathrm i),\qquad
 D_\rho=\sum_i(1-C_i+\mathrm i\gamma_i S_i)-\rho I .
$$

The Euclidean gamma matrices are Hermitian, satisfy the Clifford relations and commute with the shifts. The shifts need not commute with each other. Write $\delta_{ij}=\|[T_i,T_j]\|$ in operator norm. Then

$$
\boxed{\quad D_1^\dagger D_1\succeq
 \left(1-\sum_{i<j}\delta_{ij}\right)I.\quad}
$$

For four dimensions and $\rho=1$, a uniform plaquette deviation strictly below $1/6$ suffices for a gap. This is only a sufficient test. Below we also obtain a site-dependent bound, a count of possible low modes and a first-order sharpness example. We compare specific published inequalities without claiming priority.

## Relation to the literature

* [Hernández, Jansen and Lüscher, Eq. 2.16 and Appendix C](https://arxiv.org/pdf/hep-lat/9808010#page=7) obtain $1-30\epsilon$ for the squared kernel in four dimensions at $s=0$ under a uniform smoothness bound.
* [Neuberger, pp. 10–13](https://arxiv.org/pdf/hep-lat/9911004#page=10) uses a positive contribution and three remainder terms. Their norm allowances add to $(2+\sqrt2)\sum_{i<j}\delta_{ij}$. The coefficient here changes because one can keep a spin-dependent **positive** term and rotate the entire remainder of each pair into one off-diagonal commutator.
* [Adams, §2 and Appendix](https://arxiv.org/pdf/hep-lat/9907005#page=3) distinguishes the interval around mass one, the doubler intervals and variation of the Wilson parameter. The estimate above uses the first center and $r=1$.
* A parallel derivation in topological band theory is [Doll, Loring and Schulz-Baldes, Proposition 31](https://doi.org/10.1007/s11040-025-09508-0), with coefficient seven for unitaries. Their Clifford form with mass component $(d-1)I-\sum C_i$ has the same square after identifying the gamma matrices (multiply the Wilson form by its chirality matrix in even dimension). Proposition 34 treats more general operators. Our identity requires exact unitarity.

## One pair, exactly

Put $U_i=C_i-\mathrm i\gamma_i S_i$, $B_i=I-U_i$, $A_i=I-C_i$. Each $U_i$ is unitary and $B_i^\dagger B_i=B_i+B_i^\dagger$. Consequently all single-axis terms cancel,

$$
 D_1^\dagger D_1=I+\sum_{i<j}(B_i^\dagger B_j+B_j^\dagger B_i).
$$

For a fixed pair use $U_i^\dagger\gamma_j=\gamma_j U_i$ to write

$$
\begin{aligned}
 B_i^\dagger B_j+B_j^\dagger B_i
 &=B_i^\dagger A_j B_i+E_{ij},\\
 E_{ij}&=U_i^\dagger C_j U_i-C_j-\mathrm i\gamma_j[U_i,S_j].
\end{aligned}
$$

Indeed the scalar part before the split is $B_i^\dagger A_j+A_j B_i$. Subtracting the sandwich leaves $A_j-U_i^\dagger A_j U_i$. The sandwich is positive since $A_j=(I-T_j)^\dagger(I-T_j)/2$.

Choose a spin basis for this pair alone in which $\gamma_i=\operatorname{diag}(-I,I)$ and $\gamma_j$ exchanges the two blocks. Such a basis exists since $\gamma_j$ maps the two eigenspaces unitarily onto one another. Suppress the common spin multiplicity. Write $T=T_i$, $W=\operatorname{diag}(I,T)$ and $\Delta L=T^\dagger L T-L$. Then $U_i=\operatorname{diag}(T,T^\dagger)$ and

$$
 W^\dagger E_{ij} W =
 \begin{pmatrix}
  \Delta C_j & -\mathrm i\Delta S_j\\
  \mathrm i\Delta S_j & -\Delta C_j
 \end{pmatrix}.
$$

For instance $[T^\dagger,S_j]T=\Delta S_j$ and $T^\dagger[T,S_j]=-\Delta S_j$. The fixed two-by-two Hadamard rotation sends this Hermitian matrix to

$$
 \begin{pmatrix}0&Z\\ Z^\dagger&0\end{pmatrix},
 \qquad Z=\Delta C_j+\mathrm i\Delta S_j=T^\dagger[T_j,T].
$$

No commutation of $\Delta C_j$ with $\Delta S_j$ was used. Squaring the block matrix gives the two positive products of $Z$ and $Z^\dagger$. Thus $\|E_{ij}\|=\delta_{ij}$ exactly. Adding the individual lower bounds proves the result, even though the helpful spin bases need not be common to all pairs.

## How much slack can there be?

With periodic constant links use the zero momentum sector, two nontrivial colours, $T_1=\exp(\mathrm it\sigma_x)$ and $T_2=\exp(\mathrm it\sigma_y)$ there, and identity links on all other axes. Here $\sigma$ denotes a Pauli matrix. Embed the colour block in $SU(3)$ by appending a unit entry. The full shift commutator has norm $\delta=2\sin^2t$. In the displayed sector $A_2=(1-\cos t)I$, $B_1^\dagger B_1=2(1-\cos t)I$ and the pair remainder has eigenvalues $\pm\delta$. Hence

$$
 1-\delta\le\lambda_{\min}(D_1^\dagger D_1)
 \le 1-\delta+2(1-\cos t)^2 .
$$

The last term is $O(\delta^2)$ as $t\to0$. No smaller universal multiplier of the **sum** of pair norms can work, even for smooth links. This two-axis example alone does not settle sharpness for a **single maximum** over all planes in four-dimensional $SU(3)$.

## Can all six losses add in four dimensions?

Yes, at first order in the smooth-field limit, even with three colours. Here is a separate construction. It lets the lattice size grow, as is appropriate for a volume-independent bound. It does not locate the first configuration with a zero mode.

On either two-dimensional chiral spin subspace let $G_{ij}$ be the restriction of $\gamma_i\gamma_j$ for $i\ne j$. Each is anti-Hermitian and unitary. Its trace is zero since a product $\gamma_i\gamma_k$ with $k$ distinct from both indices preserves chirality and anticommutes with it. In a fixed basis put $K_{ij}=\overline{G_{ij}}$ on two colours and zero on the third, with $K_{ji}=-K_{ij}$, $K_{ii}=0$. These are traceless anti-Hermitian colour matrices. The fixed unit vector

$$
 \Omega=2^{-1/2}\sum_{r=1}^2 e_r\otimes e_r
$$

in the chosen spin and colour bases obeys $(\gamma_i\gamma_j\otimes K_{ij})\Omega=\Omega$ for **every** pair, by $G_{ij}G_{ij}^\dagger=I$.

Use a periodic box of side $4N$. Take $f(k)=k$ on $[-N,N]$, continuing by $2N-k$ on $[N,3N]$ and by periodicity. The slopes have absolute value one. Set $t=N^{-3}$ and use the forward links

$$
 L_i(x)=\exp a_i(x),\qquad a_i(x)=\tfrac{t}{2}\sum_k f(x_k)K_{ki},\qquad
 (T_i\psi)(x)=L_i(x)\psi(x+\hat i).
$$

They lie in $SU(3)$. Uniformly $a_i=O(N^{-2})$ and $L_i=I+a_i+O(N^{-4})$. The reverse link uses $-a_i(x)$ since $a_i$ is independent of $x_i$. For signs $s,r\in\{-1,1\}$ the coefficient of the shift by $s\hat i+r\hat j$ in $[T_i^s,T_j^r]$ is

$$
 \tfrac{t}{2}\big[r(f(x_i+s)-f(x_i))+s(f(x_j+r)-f(x_j))\big]K_{ij}
 +O(N^{-4}).
$$

This follows by subtracting the two ordered products to first order in the links. Its norm is at most $t+O(N^{-4})$ everywhere and it equals $sr\,t K_{ij}+O(N^{-4})$ as a matrix in the central box away from its boundary. Thus each $\delta_{ij}=t+O(N^{-4})$.

Test with a normalized smooth envelope proportional to $h(x/N)\Omega$ for a fixed nonzero smooth $h$ compactly supported in $(-1/2,1/2)^4$. Denote this vector by $\psi$. A fixed translation changes it by $O(N^{-1})$ in norm and a centered second difference is $O(N^{-2})$, by Taylor expansion and normalization. The links differ from the identity by $O(N^{-2})$, hence $\|A_i\psi\|=O(N^{-2})$. The signed commutators above therefore act as $sr\,t K_{ij}$ on $\psi$ up to $O(N^{-4})$. Taking their sums and differences gives

$$
 [A_i,S_j]\psi=O(N^{-4}),\qquad
 [S_i,S_j]\psi=-t K_{ij}\psi+O(N^{-4}).
$$

Expand the original pair directly. In expectation on $\psi$, $\{A_i,A_j\}$ contributes $O(N^{-4})$ by Cauchy–Schwarz. The mixed terms $\mathrm i\gamma_j[A_i,S_j]+\mathrm i\gamma_i[A_j,S_i]$ have that same order. The last term $\gamma_i\gamma_j[S_i,S_j]$ contributes $-t+O(N^{-4})$ for every pair. The Rayleigh quotient is $1-6t+O(N^{-4})$. With $\epsilon=\max_{i<j}\delta_{ij}$ the proved lower bound gives

$$
 \lim_{N\to\infty}
 \frac{1-\lambda_{\min}(D_1^\dagger D_1)}{\epsilon}=6 .
$$

The scale requirements are $N^{-4}=o(t)$ for the envelope contribution and $(Nt)^2=o(t)$ for nonlinear link products. The chosen exponent satisfies both. Thus the linear coefficient six is sharp for a uniform maximum in this setting. A nonlinear bound could still give a larger admissible region at finite deviation.

## A local refinement and a counting bound

For site transport with periodic boundaries (including compatible unit phases) write $p_{ij}(x)$ for $\|I-P_{ij}(x)\|$ on the plaquette with base $x$ and forward directions $i,j$. Let

$$
 b_{ij}(x)=\max_{s,r\in\{0,1\}}p_{ij}(x-s\hat i-r\hat j),\qquad
 b(x)=\sum_{i<j}b_{ij}(x).
$$

Then in the site basis

$$
 D_1^\dagger D_1\succeq \operatorname{diag}_x\big[(1-b(x))I\big].
$$

To see this, $Z$ above is a forward $j$ shift whose coefficient at $x$ has norm $p_{ij}(x-\hat i)$. Multiply the difference of the two links by the inverse direct link to see the closed plaquette up to transport and reversal. The absolute value of the rotated block matrix is $\operatorname{diag}((ZZ^\dagger)^{1/2},(Z^\dagger Z)^{1/2})$. Its two site blocks are bounded by $p_{ij}(x-\hat i)$ and $p_{ij}(x-\hat i-\hat j)$ times identity. Use their maximum before undoing the spin rotation. Conjugation by $W$ then introduces the same maximum evaluated at $x+\hat i$ on the second component. Taking the larger of the two yields exactly $b_{ij}(x)$. Since $E_{ij}\succeq-|E_{ij}|$, this proves the claim.

Consequently the global allowance can be reduced to $\max_x b(x)\le\sum_{i<j}\max_x p_{ij}(x)$. For any real $q$, the number of squared singular values strictly below $q$ is at most the number of sites with $1-b(x)<q$ times the site dimension, by the min–max principle. This can matter if rough regions are sparse. It does not identify eigenvectors or certify that a computed deflation basis captures them.

## Physics, costs and limitations

At other shifts apply $s_{\min}(D_\rho)\ge\max(0,\sqrt{\max(0,1-\max b)}-|1-\rho|)$ by singular-value perturbation. In particular, a positive lower bound for $\rho=1.6$ follows from $\max b<0.64$. For even dimension the usual $X=\gamma_5D_\rho$ has $X^2=D_\rho^\dagger D_\rho$. The upper bound $\|D_\rho\|\le |d-\rho|+d$ follows from the $U_i$. A bounded clover perturbation costs its own operator norm in the singular-value estimate. Nonunitary links, truncated boundaries, anisotropic coefficients, a Schur complement or a different Wilson parameter require further analysis.

[Fukaya et al., Eqs. 3–4, Table VII and §VI C](https://arxiv.org/pdf/hep-lat/0510116#page=22) illustrate three different quantities. The operator-norm test on every plaquette differs from a constraint on $1-\operatorname{ReTr}P/3$ in the gauge action. The probability of a small eigenvalue differs from a localization length. On quenched $20^4$ at $r_0/a$ near 5.3 and $\rho=1.6$, the reported probabilities below 0.1 in $|aH_W|$ are 0.414(29) for the standard gauge action and 0.090(14) with inverse action parameter one. The authors see no marked change in their locality comparison. These ensembles and measurements do not establish how often the bound here succeeds.

Before paying for a distributed diagnostic, reuse any applicable field bounds. If already available, for $SU(3)$ a trace deficit $q_P=1-\operatorname{ReTr}P/3$ gives $\|I-P\|^2\le\|I-P\|_F^2=6q_P$ and also $\|I-P\|^2\ge2q_P$. In fact the determinant constraint makes each eigenvalue the inverse product of the other two. Its distance from one is at most the sum of their distances, so the Frobenius norm squared is at least $3/2$ times the squared operator norm. This improves the upper estimate to $4q_P$. A **maximum** of the latter lower estimate may already rule out a proposed uniform certificate. An ensemble average cannot certify the required maxima. Evaluating the local version needs incident plaquettes across rank boundaries, a maximum reduction and controlled numerical rounding. A useful bound could change a polynomial degree or a deflation decision on many sources. Failure of the test gives no evidence for a zero mode and no reason to change the gauge action of a specified calculation.

The inequality does not establish the sign of a determinant, a topological sector, sufficient tunnelling, an empirical speedup or the error of any specific implementation.
