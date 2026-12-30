# Exact kinetic subflows by commuting color blocks

[Review](README.md) · [Which kinetic equation?](fourier-kinetic.md) · [Harmonic projectors and FFTs](fourier-updates.md)

A fixed, color-independent inverse mass can couple all links. Can one integrate the **canonical** equations explicitly without solving a coupled nonlinear system at each substep? The following construction combines two established ideas. [Rigid-body splitting, Sec. 2](https://arxiv.org/pdf/1809.04546#page=3) integrates pieces of a Lie–Poisson kinetic energy by rotations. [The Weyl-matrix construction, Proposition 16](https://arxiv.org/pdf/0807.2837#page=18) gives commuting families for prime dimension, related to [orthogonal Cartan decompositions](https://arxiv.org/pdf/quant-ph/0506089). Their use below is a derivation for the fixed gauge mass. Neither reference is a distributed QCD measurement of this proposal.

## Exact step

Use an orthogonal real decomposition of the compact Lie algebra into subspaces $\mathfrak h_j$ whose elements commute **within** each subspace. Let $\Pi_j$ be the corresponding orthogonal projectors. Every orthonormal generator basis provides a fallback with one generator per subspace. For a fixed real symmetric link matrix $D$ acting identically on each generator, write

$$
 K=\sum_j K_j,\quad K_j=\tfrac12\langle\Pi_j p,D\Pi_j p\rangle,\qquad
 v_\ell=(D\Pi_j p)_\ell\in\mathfrak h_j
$$

during subflow $j$. The [right-trivialized equations](fourier-kinetic.md) require $\dot p_\ell=[v_\ell,p_\ell]$. For every $h\in\mathfrak h_j$,

$$
 \frac{d}{dt}\langle h,p_\ell\rangle=\langle[h,v_\ell],p_\ell\rangle=0 .
$$

The projected momenta at **all** links are constant throughout this subflow. Hence so is $v$, even for dense $D$. The exact solution over time $t$ is

$$
 W_\ell=\exp(t v_\ell),\qquad
 U_\ell\gets W_\ell U_\ell,\qquad
 p_\ell\gets W_\ell p_\ell W_\ell^\dagger .
$$

The full momentum must rotate. Updating only the projected coordinates would leave the momentum unchanged. In the next block recompute the projection from the updated momentum. The flows of different blocks need not commute. Exact solution of each piece gives a symplectic composition with splitting error, not an exact full trajectory.

## Four simultaneous pairs in SU(3)

Use the three-dimensional shift $X e_j=e_{j+1\bmod 3}$ and clock $Z e_j=\omega^j e_j$ with $\omega=e^{2\pi i/3}$. For each $W$ in

$$
 Z,\qquad X,\qquad XZ,\qquad XZ^2
$$

take the real span of $(W-W^\dagger)/\sqrt6$ and $i(W+W^\dagger)/\sqrt6$. These are commuting traceless anti-Hermitian matrices. Their norms are one for $\langle A,B\rangle=-\operatorname{Tr}(AB)$ since $\operatorname{Tr}W^2=0$. Distinct pairs are orthogonal: the trace of $X^a Z^b$ is zero unless both indices vanish modulo three, and the four index lines intersect only at zero. This accounts for $4\times2=8$ real dimensions.

Two is the largest possible dimension of such a commuting real subspace in $\mathfrak{su}(3)$ by simultaneous unitary diagonalization and tracelessness. Four blocks are therefore minimal **within orthogonal commuting-block decompositions**. This is not a lower bound for general symplectic algorithms. Fixed diagonalizers of each pair reduce its exponential to three scalar phases in a predetermined basis. The very same inverse-mass projector acts on both real coordinates.

## Cost and scope

For a symmetric second-order step put the potential half-kicks outside a kinetic palindrome $1/2,2/2,3/2,4,3/2,2/2,1/2$, where $j/2$ denotes a half-time flow of block $j$. It has seven dependent applications of $D$ on two color coordinates each. For a Fourier implementation this means seven forward/inverse pairs on two coordinates versus one pair on eight for a frozen-momentum drift. The transformed component volume ratio is $14/8$ for the kinetic part, but there can be **seven times** as many latency-bearing stages. No claim about the total cost follows without including potential forces, halo exchange, intermediate reconstructions and endpoint acceptance. The optimum ordering can depend on the commutators of the blocks.

This route is worth considering when the canonical flow is itself required or improved integration at a given accuracy could repay those stages. A frozen drift already supplies a volume-preserving reversible proposal for a fixed positive mass. If the only goal is unbiased sampling, symplecticity alone gives no reason to pay the extra communication. For a gauge-dependent $D(U)$, a color-mixing kernel, projected constraints or a different symplectic form, rederive the invariants first. The fixed-$D$ construction alone does not solve the Riemannian HMC problem.
