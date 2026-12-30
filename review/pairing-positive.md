# One staggered sector contains a leading physical eigenvector

[Review](README.md) · [Derivation of the map](pairing-kernel.md) · [Fourier application](pairing-fft.md) · [Bounds and degeneracies](pairing-bounds.md)

**Claim.** For the finite staggered one-gluon operator of [Yokota et al., Eq. A.23](https://arxiv.org/pdf/2302.11273v2#page=23) under the [specified conditions](pairing-kernel.md), its spectral radius is a nonnegative real eigenvalue in the physical exchange subspace. A fixed sector with only 16 complex components at each **reduced** momentum contains a corresponding eigenvector. Computing the leading value in this sector gives the unrestricted physical maximum. There is no assumption of a unique leading mode.

This is a derivation for the printed kernel. Related pairing arguments use [entrywise nonnegative singlet kernels](https://arxiv.org/pdf/1402.7061#page=2). Here the matrix entries in momentum and staggered indices can be complex. The relevant order is the cone of **pointwise positive semidefinite matrices**. See also the [operator form of Perron and Collatz–Wielandt theory](https://arxiv.org/pdf/1710.07402#page=1). A finite-dimensional proof follows.

## Existence before symmetry reduction

Use the rephased field $F$ on one set of reduced representatives. Lifts to the full fermion grid are conjugations by diagonal sign matrices $S_a$. Every term of the map is a nonnegative weight multiplying $A F(q) A^\dagger$, including those signs in $A$. The zero gluon mode has weight zero. Consequently $\mathcal M$ preserves the product cone of Hermitian positive semidefinite matrices. Its complexification on the real space of Hermitian fields is the full complex-linear pair operator.

Let $\tau(F)=\sum_p\operatorname{tr} F(p)$ on reduced representatives, and let $\mathbf I$ be the identity field. For $\epsilon>0$, set $\mathcal M_\epsilon F=\mathcal M F+\epsilon\tau(F)\mathbf I$. On the compact convex set $F\succeq0,\ \tau(F)=1$, normalize the image to unit trace. Brouwer's theorem supplies a fixed point $H_\epsilon\succ0$ with $\mathcal M_\epsilon H_\epsilon=\lambda_\epsilon H_\epsilon$. Any Hermitian field lies between $\pm cH_\epsilon$ for some $c$. Positivity transports these bounds to $\pm c\lambda_\epsilon^n H_\epsilon$ after $n$ powers. Hence the spectral radius on the real space and its complexification is $\lambda_\epsilon$. Compactness and continuity of the finite-dimensional spectral radius let $\epsilon$ tend to zero along a subsequence. A unit-trace positive semidefinite eigenfield for $\rho(\mathcal M)$ remains. No perturbation is added to the physical calculation.

## Which symmetries commute?

Let $e_j$ flip bit $j$. In addition to the left Clifford action $\gamma_j$ in the [kernel](pairing-kernel.md), define a right action

$$ (T_j f)_\rho=(-1)^{\sum_{i>j}\rho_i} f_{\rho\oplus e_j}.$$

The $T_j$ are real symmetric orthogonal involutions. They anticommute in distinct directions. Each $T_j$ commutes with every $\gamma_\nu$. In fact flipping $j$ changes the left sign precisely when $j<\nu$, the same condition under which flipping $\nu$ changes the right sign. Two sign changes cancel. Also $T_j S_a=(-1)^{a_j} S_a T_j$. Thus

$$\mathcal P_j F=T_j F T_j^T$$

is compatible with the lift. The four conjugations commute with one another despite anticommuting generators. They preserve positivity, total trace and the kernel because $R$ is a function of the left Clifford matrices. The physical exchange involution $\mathcal J F(p)=F(-p)^T$ follows from [Eq. B.3](https://arxiv.org/pdf/2302.11273v2#page=26) after rephasing. It also preserves the cone and total trace, including any representative signs. It commutes with each $\mathcal P_j$ and with $\mathcal M$ by reversing $k$ and using $R(-q)=\overline{R(q)}$.

Apply to the positive Perron field the projection

$$\frac{I+\mathcal J}{2}\prod_{j=1}^4\frac{I+\mathcal P_j}{2}.$$

Every average preserves positive semidefiniteness and total trace one. In particular the result **cannot vanish**. It remains an eigenvector for the same eigenvalue. This is the step that justifies selecting the common positive-sign sector. Commutation alone would justify block diagonalization without identifying which block attains the maximum.

## Explicit coordinates and dimension

For $b,d\in\{0,1\}^4$ put

$$B_d=\gamma_4^{d_4}\gamma_3^{d_3}\gamma_2^{d_2}\gamma_1^{d_1},\qquad B_{b,d}=S_b B_d.$$

$B_d$ connects row $\rho$ only to column $\rho\oplus d$. Different $d$ give disjoint supports. At fixed $d$, varying $b$ gives the 16 orthogonal sign characters of the row index. Hence these 256 matrices form an orthogonal basis with squared Frobenius norm 16. Conjugation by $T_j$ has eigenvalue $(-1)^{b_j}$ on $B_{b,d}$. Each sector has 16 matrices per representative. The proven leading sector has $b=0$.

The 16 matrices $B_d$ span a unital star algebra. Replacing the generators by any faithful four-dimensional Euclidean Dirac representation preserves multiplication and adjoints. The corresponding 16 products are independent by trace orthogonality and span all $4\times4$ complex matrices. The map between these algebras and its inverse preserve positivity since positive elements have square roots in the algebra. Thus each positive-sector matrix can be stored and tested as a $4\times4$ matrix. Transpose symmetry is safest in the coefficient basis below since a new Dirac basis need not be real.

For coefficients $f_{b,d}$ of $B_{b,d}$, the lift and exchange become

$$ f_{b,d}(p+\pi a)=(-1)^{a\cdot d} f_{b,d}(p),\qquad
f_{b,d}(p)=(-1)^{b\cdot d+|d|(|d|-1)/2} f_{b,d}(-p).$$

The first identity follows by conjugating $B_d$ with $S_a$. The second uses reversal of the $|d|$ anticommuting generators under transpose and commuting $S_b$ back to the left. Here $|d|$ is Hamming weight. At a momentum equal to its negative up to a fold, apply **both** signs. A negative combined sign forces a zero coefficient.

## Scope

Before exchange, the dimension is $16V$ complex numbers for all sectors and $V$ for a fixed sector. For $L_4$ divisible by four there are no reduced fixed points under temporal momentum reversal, so exchange halves both complex dimensions. The factor 16 is a dimension ratio. It is not a timing result. To find the full leading eigenspace, characterize all condensate components, or obtain subleading levels, retain the other sectors unless another argument excludes them. The proof depends on a nonnegative transfer kernel and conjugate pairing. It makes no general claim for unequal masses, unmatched chemical potentials, a different exchange rule, the Wilson vertex, or a fluctuating gauge background.
