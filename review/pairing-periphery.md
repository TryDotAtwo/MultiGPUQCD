# Multiplicity of the leading staggered gap eigenvalue

[Review](README.md) · [Map and assumptions](pairing-kernel.md) · [Leading sector](pairing-positive.md) · [Computable bounds](pairing-bounds.md)

[Yokota et al., Figs. 6–9](https://arxiv.org/pdf/2302.11273v2#page=13) find that the first two levels approach each other at zero mass. At $m=0.4$ in the illustrated $8^3\times128$ calculation they find a split and a preference for the scalar condensate. A peak and a small splitting on sampled boxes do not fix the multiplicity at every volume. Here is a finite-matrix argument for their **staggered kernel A.23**. The proof does not determine the size of the splitting or the proportions of the different spin and taste components.

## Claim and domain

Use even positive lengths, the shifted temporal grid A.8, the common real $m,\mu$, the vertex A.15, Feynman-gauge weights strictly positive for every nonzero fine transfer and zero weight only for $k=0$. Assume the free inverses exist. Write $\lambda_*=\rho(\mathcal M)$. In the attractive color channel after the color tensor has been factored out,

* $\lambda_*>0$ is the only eigenvalue of its modulus. It is semisimple.
* Its complex multiplicity is **one for $m\ne0$ and two for $m=0$**, both on the full pair space and after the physical exchange restriction.
* The $b=0$ sector always has a simple leading eigenvalue. At zero mass its partner is in $b=(1,1,1,1)$.

No uniform lower bound on the gap to the rest of the spectrum is asserted. This result is derived here for the printed operator. Angular projections, removing all folded self transfers, additional gauge interactions or different propagators can invalidate its premises.

## A small set of transfers controls the full space

On reduced representatives the positive map sums $K_{p q} F(q) K_{p q}^\dagger$ over $q$ and the allowed transfer labels. Up to nonzero scalar factors the individual matrices are

$$K_{p q,\nu a}=\gamma_\nu S_a R(q),\qquad k=q-p+\pi a\pmod{2\pi}.$$

Only keep nonzero weights. Each such matrix is invertible. Every ordered pair $p,q$ has at least one. For a spatial vertex one can choose its alias bit to select a nonzero cosine or sine of the half-sum. The other bits allow avoiding $k=0$. In particular $\mathcal M\mathbf I\succ0$, so it dominates $c\mathbf I$ for some $c>0$ on this finite set. Iteration gives $\lambda_*\ge c$.

Consider a family of subspaces $W_q\subseteq\mathbb C^{16}$ mapped into $W_p$ by all these matrices. The dimensions are equal by invertibility and both directions of connection, so each inclusion is an equality. Fix a momentum $p_*$ with spatial coordinates zero and temporal coordinate $\pi/L_4$ up to folding. Put $s=\sin(\bar p_{*4})\ne0$. Then

$$R(p_*)=(mI-i s\gamma_4)/(m^2+s^2).$$

For a spatial direction $j$, the self transfers with $a_j=0,\ a\ne0$ all have nonzero weight. Ratios $K_{** ,j a}K_{** ,j a'}^{-1}$ give $S_{a\oplus a'}$ up to sign. Differences of two nonzero bit vectors in that three-dimensional bit subspace exhaust it. Varying $j$ gives every single-bit sign. Thus $W_*$ is invariant under a complete set of diagonal characters and is spanned by a subset of the 16 coordinate axes.

The spatial matrices at this momentum connect $\rho$ to $\rho\oplus e_j\oplus e_4$ through the nonzero $s$ term, and to $\rho\oplus e_j$ when $m\ne0$. The first three flips generate all even bit changes. The second set joins the two parity classes. Consequently the only nontrivial proper possibility is one parity class at zero mass. In that case $\epsilon=S_{(1,1,1,1)}$ anticommutes with all $\gamma_\nu$ and $R(q)$, and commutes with each $K$. The same parity class then holds at every momentum.

## Full rank on both sides

The [positive eigenfield construction](pairing-positive.md) applies to the map and to its adjoint in the sum of trace pairings, since both are positive. Average each over the commuting conjugations by $T_j$. The ranges of a positive eigenfield form an invariant family as above, since each summand is positive. For the adjoint, the orthogonal complements of the ranges form an invariant family for the original matrices. A single parity class cannot survive as the support or kernel of a $T_j$-invariant field, since $T_j$ flips parity. Both eigenfields therefore have full rank everywhere.

Choose the right field $H$ also invariant under physical exchange, and at zero mass under $F\mapsto\epsilon F\epsilon$. These averages preserve the eigenvalue, trace and positivity and commute with the other projections. Denote the strictly positive left field by $D$.

## No further phases or modes

Rescale to a unital positive map $\Phi$ with coefficients

$$A_{p q}=\lambda_*^{-1/2} H(p)^{-1/2} K_{p q} H(q)^{1/2},\qquad
\sum_{q,\nu,a} A_{p q} A_{p q}^\dagger=I.$$

Here $K$ includes the square root of the weight. The trace functional with field $H^{1/2} D H^{1/2}$ is faithful and invariant for $\Phi$. For a peripheral eigenfield $\Phi(X)=\omega X,\ |\omega|=1$, expand the identity at each $p$,

$$\sum_{q,\nu,a}
(A_{p q} X(q)-\omega X(p)A_{p q})
(A_{p q} X(q)-\omega X(p)A_{p q})^\dagger
=\Phi(XX^\dagger)(p)-X(p)X(p)^\dagger.$$

The invariant functional gives zero. Each square must vanish. Hence $Z(p)=H(p)^{1/2} X(p) H(p)^{-1/2}$ satisfies

$$K_{p q} Z(q)=\omega Z(p) K_{p q}.$$

At $p_*$ this makes $Z_*$ commute with the same self-transfer ratios, so it is diagonal. It cannot vanish since all momenta are connected. The temporal self transfer $a=e_4$ has nonzero vertex proportional to $s$ and its matrix has a nonzero diagonal at every bit via $\gamma_4 S_{e_4}\gamma_4$. The diagonal equation forces $\omega=1$. The spatial flips then force $Z_*$ to be constant, or at zero mass constant per parity class. One invertible transfer from $p_*$ to each $p$ propagates these exact constants. Thus the eigenfields of $\mathcal M$ are spanned at the leading modulus by $H$ and, only for $m=0$, $\epsilon H$. Both obey exchange because $H$ then commutes with $\epsilon$. The latter changes sign under every $T_j$ conjugation.

Finally the unital map is a contraction in maximum block operator norm. At each output, the row of $A$ matrices has norm one and sandwiches a block diagonal matrix of the inputs. Its powers are bounded, excluding nontrivial Jordan blocks on the unit circle. This proves the multiplicities including algebraic multiplicity.

## Use in iteration

A positive definite start in $b=0$ has nonzero overlap with the positive left field. In exact arithmetic normalized powers converge to the leading mode in that sector. In the massless case its partner follows by a diagonal sign. This bypasses a two-vector deflation for this specific pair. For the next distinct levels [Appendix B.2](https://arxiv.org/pdf/2302.11273v2#page=27) uses a pseudo-Hermitian metric with nonzero metric norms. The argument above supplies no positivity after that deflation. Numerical loss of symmetry, a narrow gap and ill-conditioned propagators still matter. Compare invariant subspaces when a choice of basis inside the degenerate pair is immaterial.
