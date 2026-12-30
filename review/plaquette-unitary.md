# A four-dimensional bound away from the identity

[Review](README.md) · [Flat spectrum](plaquette-spectrum.md) · [Constraint generator](plaquette-levels.md) · [What crosses a rank face](plaquette-traffic.md)

Consider a single directional refinement in four dimensions using [Singha et al., Eqs. (39) and (43)](https://arxiv.org/pdf/2609.35722#page=25). Hold the coarse links fixed. Use a periodic lattice, unitary matrices in any fixed representation and equal weights for all plaquettes. Write $R(F)$ for the **full list of fine plaquettes** as a function of the free factors at this level. Norms below sum squared Frobenius norms over sites and orientations, counting each positive face once.

**Claim.** For arbitrary free fields $F,G$ and arbitrary coarse field,

$$
 \boxed{\displaystyle
 2\|F-G\|^2\ \le\ \|R(F)-R(G)\|^2\ \le\ 14\|F-G\|^2.}
$$

In particular $2I\preceq J^\ast J\preceq14I$ on tangent vectors and $\kappa_2(J^\ast J)\le7$. The constants are sharp uniformly over fields and sizes, as seen by infinitesimal longitudinal and highest-frequency transverse modes at the trivial field on even lattices. There is no small-field hypothesis in the finite-difference inequality. It does not require simultaneous diagonalization of covariant shifts.

## Reduce the difference of two plaquette systems to a curl

Generated and complementary split faces contribute exactly two copies of $\|F-G\|^2$, by unitary invariance. Copied faces do not change. The remaining faces are the plaquettes in the three transverse directions of the new slices. Their links are $A_i=F_i U_i^c$ or $B_i=G_i U_i^c$.

On the Hilbert space of matrix fields define **mixed transports**

$$
 (T_i H)(x)=A_i(x)H(x+\hat i)B_i(x)^\dagger.
$$

Each $T_i$ is unitary. With $\mathbf 1$ the identity field, set $x_i=(T_i-I)\mathbf 1$. Then $\sum_i\|x_i\|^2=\|F-G\|^2$. For plaquettes $P^A_{ij},P^B_{ij}$,

$$
 (T_iT_jT_i^{-1}T_j^{-1}-I)\mathbf 1=P^A_{ij}(P^B_{ij})^\dagger-\mathbf 1.
$$

Its norm is exactly the plaquette difference. Apply the unitary $T_j^{-1}T_i^{-1}$ to this expression. With $S_i=T_i^{-1}$ and $v_i=T_i^{-1}x_i=(I-S_i)\mathbf 1$, it becomes

$$
 (S_iS_j-S_jS_i)\mathbf 1=(S_j-I)v_i-(S_i-I)v_j.
$$

Thus the problem reduces to a norm estimate for the antisymmetric differences of three unitaries. The transported variables use the two fields on opposite sides of the matrix, so the reduction is exact at finite separation.

## Three-unitary inequality

Let $S_1,S_2,S_3$ be any unitaries on one Hilbert space. For cyclic $(i,j,k)$ define

$$
 (Cv)_i=(S_j-I)v_k-(S_k-I)v_j.
$$

We prove $\|C\|\le 2\sqrt3$. Pair $Cv$ with an arbitrary test triple $w$ and normalize $\|v\|=\|w\|=1$. Let $a$ and $b$ be the squared norms of their projections onto triples summing to zero. The identity part of $C$ takes pair differences. It kills constant triples, has zero-sum output and has norm $\sqrt3$ on the zero-sum subspace. Thus its pairing costs at most $\sqrt{3ab}$.

Collect the remaining terms by the unitary $S_i$. Up to an overall sign, each pair has the form

$$
 \langle w_j,S_i v_k\rangle-\langle w_k,S_i v_j\rangle
 =\tfrac12\langle w_j-w_k,S_i(v_j+v_k)\rangle
 -\tfrac12\langle w_j+w_k,S_i(v_j-v_k)\rangle .
$$

Over the three unordered pairs, $\sum\|v_j-v_k\|^2=3a$ and $\sum\|v_j+v_k\|^2=4-3a$ by the parallelogram identity. The same holds for $w,b$. By Cauchy–Schwarz the full pairing is at most

$$
 \sqrt{3ab}+
 \tfrac12\sqrt{3b(4-3a)}+
 \tfrac12\sqrt{3a(4-3b)}.
$$

Put $a=\tfrac43\sin^2 u$, $b=\tfrac43\sin^2 v'$ with $u,v'\in[0,\pi/3]$ and $s=u+v'$. The bound becomes

$$
 \frac4{\sqrt3}\sin u\sin v'+2\sin s
 \le \frac2{\sqrt3}(1-\cos s)+2\sin s
 \le 2\sqrt3 .
$$

The first inequality uses $\cos(u-v')\le1$, the second the amplitude of the sine and cosine terms. Taking the supremum proves the inequality. The three transverse plaquette differences therefore contribute at most $12\|F-G\|^2$. Adding the two split-face copies proves the claim.

## What it controls

A perturbation to the stored **free** factors on a fixed coarse background cannot be amplified in the completed list by more than $\sqrt{14}$ in this norm, independent of rank count, lattice size or field curvature. A componentwise quantization policy would still need to translate this into the actual observable tolerance. The bound does not include errors in the coarse links, the learned conditional, repeated levels, an accept decision or a product of weights. Nor is the embedding metric generally the Hessian of the Wilson action away from a flat field. The calculation uses the explicit link reconstruction. It does not bound conditioning in a different elimination basis or after anisotropic weighting.
