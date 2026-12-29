# From a free symbol to a bound for ordered gauge paths

[Review index](README.md) · [Brillouin example](brillouin-spectrum.md) · [Spectral windows](chebyshev-window.md) · [Local bounds](sign-local-bound.md)

**Question.** Can one reuse free spectral information when comparing different stencils, path averages and spin bases? A free spectrum alone loses information that matters even for very short paths. The following derivation gives a quantitative way of putting that information back. It applies to finite path sums with matrix coefficients, including the product formed by multiplying a finite stencil by its adjoint. All operator norms below are spectral norms. This is an analytical bound, with no performance measurements or claim to priority.

## Related work and distinctions

* In lattice gauge theory [Adams and Bietenholz](https://arxiv.org/pdf/hep-lat/0307022) use shortest transports in a hypercube. [Adams, Eq. 7](https://arxiv.org/pdf/hep-lat/0309148) discusses smooth-field perturbations of the free bounds for a general hypercubic kernel. We want a computable cost for each path ordering, including terms that vanish on commuting shifts.
* In magnetic spectral theory [Cornean, Theorem 1.1](https://arxiv.org/pdf/0912.0153#page=2) obtains Lipschitz band edges for a class of Harper-like operators as a constant magnetic field varies. This uses more structure than arbitrary colour transport subject to local plaquette bounds.
* In operator theory [Gerhold and Shalit, Lemma 3.3 and Corollary 3.4](https://arxiv.org/pdf/2406.05864#page=9) build dilations of approximately phase-commuting unitaries using shifts on an auxiliary lattice. A bound on the compression of a generator cannot simply be multiplied through a word. Compression need not preserve products. Nor can one assume the existence of nearby commuting unitaries in the same dimension. See the obstruction and additional hypotheses in [Dor-On, Hall and Kachkovskiy](https://arxiv.org/pdf/2510.03674).
* Positive trigonometric polynomials have a separate history. [Geronimo and Lai](https://arxiv.org/pdf/math/0503133) discuss strict positivity and sums of squared moduli. [Bach and Rudi, Theorem 1 and Appendix B](https://arxiv.org/pdf/2211.04889#page=6) use convolution with a positive kernel, Fourier reweighting and Toeplitz forms for the scalar optimization problem. Below the positive form acts on spin and other internal indices and the transport error depends on the **uncollected paths**.

## Data and a basic obstruction

Let $T_i$ be unitary shifts on the space of sites and colours, with adjoints for the reverse directions. Let $\delta_{ij}$ bound $\|[T_i,T_j]\|$. This bound also works with either or both shifts reversed, by multiplication by unitaries. For periodic nearest-neighbour transport the commutator norm is the maximum deviation from the identity of the corresponding elementary plaquette, since one can close the two paths by multiplying by the inverse of one of them. Scalar boundary phases compatible with these plaquettes cause no change.

Write $T_w$ for the ordered product along a finite signed word $w$ and $a(w)\in\mathbb Z^d$ for its signed displacement **before** reduction modulo the lattice. Consider

$$
P=\sum_w M_w\otimes T_w,\qquad
F_a=\sum_{w:a(w)=a}M_w,\qquad
p(z)=\sum_a F_a z^a .
$$

The constant matrices $M_w$ act on separate degrees of freedom. Include adjoint terms so that $P$ and $p$ are Hermitian. Suppose $lI\preceq p(z)\preceq uI$ for every $z$ on the unit torus. A list of free eigenvalues on a single finite grid is generally insufficient. Even flat holonomies can shift the momenta. For a normal product retain the concatenation of the reversed adjoint path and the forward path before collecting $F_a$. The construction requires $D^\dagger D$ or another Hermitian quantity. A free eigenvalue cloud of a nonnormal operator does not furnish its interacting singular values.

For example, take $W=T_1T_2T_1^\dagger T_2^\dagger$ and

$$P=cI-(2I-W-W^\dagger)=cI-(I-W)^\dagger(I-W).$$

The free symbol is $cI$ for all momenta. The exact bottom on a finite lattice is $c-\|[T_1,T_2]\|^2$. Dropping the closed paths would lose this entire correction. Keeping the square structure can also be sharper than charging each swap separately.

## A bound for any finite path set

Fix an axis order. Put $U(n)=T_1^{n_1}\cdots T_d^{n_d}$ in that order. Take a nonnegative finitely supported real sequence $g$ on $\mathbb Z^d$ with $\sum_n g(n)^2=1$. Write $C_a=\sum_n g(n)g(n+a)\in[0,1]$. An isometry and commuting unitary shifts on the enlarged space are

$$
(V\psi)(n)=g(n)U(n)\psi,\qquad (R_a f)(n)=f(n+a).
$$

Suppress identity factors. Fourier transformation gives $lI\preceq p(R)\preceq uI$. Thus $P_0=V^\dagger p(R)V$ obeys these same bounds. In its expansion the transporter for $a$ is the sum of $g(n)g(n+a)U(n)^\dagger U(n+a)$.

Let $e(n,w)$ be any upper bound on $\|U(n)T_w-U(n+a(w))\|$. In the compression add and subtract the word with coefficient $C_{a(w)}M_w$. To use cancellations in the smoothing error one must also compare the different words for a common displacement. In particular $T_w$ need not coincide with $U(a(w))$.

For fixed $a$, compare the missing weight $1-C_a$ using the canonical word $U(a)$. This part costs at most $(1-C_a)(\|F_a\|+\sum_{a(w)=a}\|M_w\|e(0,w))$. For the remaining weight compare each actual word with $U(n)^\dagger U(n+a)$ directly. Thus

$$
\begin{aligned}
 \|P-P_0\|\le E
 &=\sum_a(1-C_a)\|F_a\|\\
 &+\sum_w\|M_w\|\left[(1-C_{a(w)})e(0,w)
   +\sum_n g(n)g(n+a(w))e(n,w)\right].
\end{aligned}
$$

It follows that $(l-E)I\preceq P\preceq(u+E)I$. Direct cancellation of opposite adjacent steps is exact. Swapping adjacent factors of axes $i,j$ costs at most $\delta_{ij}$ by unitarity of all surrounding factors. If $\ell_i(w)$ counts occurrences of either sign of axis $i$ and $J_w$ sums $\delta_{ij}$ over inversions of the axis order inside the word, a valid choice is

$$
 e(n,w)=\min\left(2,\ J_w+\sum_{i<j}\delta_{ij}|n_j|\ell_i(w)\right).
$$

Indeed each step of axis $i$ has to cross at most $|n_j|$ steps of axis $j$ from the canonical prefix for $j>i$. Within one axis powers combine for free. The cap follows from the distance between two unitaries. A different explicit path transformation or an exact holonomy bound may be cheaper.

## A choice of radii with a derived error

Use a product of unit vectors supported on $[-R_i,R_i]$ with integer $R_i\ge0$, each given by

$$
 h_R(k)=(R+1)^{-1/2}\sin\left(\frac{\pi(k+R+1)}{2R+2}\right)
 \quad (|k|\le R)
$$

and zero elsewhere. The nearest-neighbour correlation is $\cos(\pi/(2R+2))$, the largest possible for this support. This follows by diagonalizing the tridiagonal symmetric matrix with off-diagonal entries $1/2$. The displayed sine vector has no internal nodes and corresponds to the largest eigenvalue. For a shift by $a_i$, telescope one-step differences in the Euclidean norm of sequences. Since the squared difference equals twice one minus twice the correlation, and product correlations lie in $[0,1]$,

$$
 1-C_a\le\sum_i a_i^2\left(1-\cos\frac{\pi}{2R_i+2}\right)
 \le\frac{\pi^2}{8}\sum_i\frac{a_i^2}{(R_i+1)^2}.
$$

Dropping the cap in the swap cost gives the explicit bound

$$
 E\le J+\sum_j\left[\frac{A_j}{(R_j+1)^2}+B_j R_j\right],
$$

$$
 J=\sum_w\|M_w\|J_w,\quad
 A_j=\tfrac{\pi^2}8\sum_a\|F_a\|a_j^2,\quad
 B_j=\sum_{i<j}\delta_{ij}\sum_w\|M_w\|\ell_i(w).
$$

The two weights of $J_w$ in the error formula sum to one. For positive $A_j,B_j$, convexity gives the optimal integer radius **for this upper bound and order** by rounding the nonnegative part of $(2A_j/B_j)^{1/3}-1$ both ways and comparing. If $A_j=0$ take zero. If $B_j=0$ one may take the infimum as the radius tends to infinity. These are proof parameters, independent of the memory allocated to an actual solver. Axis permutations change the inversion costs and $B_j$, so an anisotropic result need not prefer the lexicographic order.

For fixed finite paths and $\delta_{ij}\le\delta\to0$ the allowance is $O(\delta^{2/3})$ by taking radii of order $\delta^{-1/3}$. This is an explicit general rate. Other algebraic structure can do better. In particular the [Wilson](wilson-gap.md) and [Brillouin](brillouin-spectrum.md) examples use stronger positivity identities.

## A second option for a prescribed gap

Fix a target $\lambda$ and include $-\lambda I$ as an extra empty-word coefficient in $P-\lambda I$. Call the resulting coefficients $M'_w,F'_a$. Choose a finite list of paths $v_b$, with displacements $b$ (indices may be repeated with different paths). Suppose one has a positive semidefinite block matrix $Q$ with

$$
 \sum_{b-a=k}Q_{ab}=F'_k .
$$

Then $G=\sum_{a,b}Q_{ab}\otimes T_{v_a}^\dagger T_{v_b}$ is positive, by applying $Q$ to the stacked transported vector. The coefficient equalities alone do not make this the desired $P-\lambda I$.

For each displacement $k$ split the matrices into pieces $Z_{w,ab}$ with row sums $M'_w$ and column sums $Q_{ab}$, where $a(w)=b-a=k$. Such splittings exist since the totals agree. Zero rows or columns with an arbitrary path of the required displacement may be added to empty lists. The pieces need not be positive. If $d_{w,ab}$ bounds the distance between the word transport and $T_{v_a}^\dagger T_{v_b}$, then

$$
 P\succeq\left(\lambda-\sum_{w,a,b}\|Z_{w,ab}\|d_{w,ab}\right)I .
$$

This follows by subtracting $G$ one piece at a time. One can use any sequence of swaps and inverse cancellations for each distance. For fixed paths and distances the minimization of this allowance over the positive Gram matrix and linear splitting constraints is convex. Exact feasibility or an explicit bound on the residual of a numerical certificate is required for a rigorous conclusion. A small library of paths may omit the useful factorization.

For any fixed $\lambda<l$, a finite Gram certificate exists. Take the product window above large enough that $C_k>0$ on the support and $\sum_k\|F'_k\|(1/C_k-1)<l-\lambda$. This is possible since all correlations for fixed $k$ tend to one. The adjusted polynomial with coefficients $F'_k/C_k$ is positive by the norm bound. Set those coefficients to zero off support. Use all canonical paths indexed by the window and set

$$
 Q_{ab}=g(a)g(b)F'_{b-a}/C_{b-a}
$$

with the same zero convention. Integrating the adjusted polynomial against the vector polynomial $\sum_b g(b)z^{-b}x_b$ on the torus proves block positivity. The sums on each diagonal give $F'_k$ exactly. Splitting each $M'_w$ in proportions $g(a)g(b)/C_k$ works. This gives a finite linear cost in plaquette deviations for **fixed slack** $l-\lambda$. Its coefficient can diverge as that slack shrinks. Apply the same argument to $-P$ for an upper bound.

The important design choice is between a cheap enclosure, an algebraic factorization tailored to the actual operator identity, and resolving the spectrum by other means. A better certificate matters if it affects eligibility or the total work of a sign approximation, a filter or a preconditioner. Full matrix sizes of this auxiliary argument grow rapidly with path lengths and dimension. Do not turn an existence proof into a compulsory preprocessing pass. Smearing followed by unitary one-link projection is allowed when one uses the resulting plaquettes. Projecting a sum of longer paths nonlinearly, imposing open boundary masks or changing the operator after deflation requires its own argument.
