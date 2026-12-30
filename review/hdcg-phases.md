# HDCG phase probes on a torus

[Review](README.md) · [Domain-wall multigrid](hisq-domain-wall.md) · [Coarse matrix kernels](dense-bottom.md) · [Accuracy contracts](precision-and-reductions.md)

**For the full 81-point geometry the change of probe frequencies already in Grid turns a condition number growing as the eighth power of the linear extent into one bounded by 16.** A residual departure from perfect conditioning on incompatible periodic grids is unavoidable even allowing position-dependent probes. The bound below concerns extraction of matrix entries. It says nothing by itself about the condition number of the Dirac matrix.

## Three specifications

For each basis column, probing multiplies the prolongator on block $b$ by $e^{iq\cdot b}$. Apply the fine operator, project on each block and undo the row phase. A row with coefficients $A_{b,\delta}$ then returns $\sum_\delta e^{iq\cdot\delta} A_{b,\delta}$ provided the phase is periodic. Here $\delta$ runs from the row to the source block. This fixes the sign even if the bra and ket labels change between equations.

* [Boyle 2014, Eqs. 31–36](https://arxiv.org/pdf/1402.2585#page=20) uses 81 probes per basis vector for the coarse normal Schur operator. The fifth dimension lies within each block. The text prints $n_\mu\pi/L_\mu$ for $n_\mu\in\{-1,0,1\}$. If $L_\mu$ counts sites around that coarse circle, the odd modes are antiperiodic. Across the wrap the factor is negated. One cannot then apply the same Eq. 35 at every row without a correction. This is a qualification on that notation.
* [Boyle 2024, Eqs. 16–18](https://arxiv.org/pdf/2409.03904#page=12) gives $2\pi\delta_{p\mu}/L_\mu$. The [older Grid implementation, now under deprecated](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/deprecated/GeneralCoarsenedMatrix.h#L393-L437) constructs this matrix and uses those phases. The conjugation on the row gives source coordinate minus row coordinate. The intermediate difference in Eq. 17 has the opposite sign to that convention, while the final positive shift phase is consistent.
* The [HDCG constructor](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L62-L104) uses the four-hop geometry. [Geometry construction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L137-L181) enumerates distinct displacements in four physical dimensions, skipping the extra coordinate. It keeps only 0 for extent 1 and $-1,0$ for extent 2. [The active extraction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L668-L727) takes $K_\mu=\mathrm{round}(L_\mu/3)$ for $L_\mu\ge3$ and uses $2\pi K_\mu\delta_{p\mu}/L_\mu$. It reports the SVD condition number. [The fine and coarse phase generators](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L766-L799) use the same multipliers. [Accumulation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L810-L834) conjugates the output phase. The inverse indices can be interchanged because the phase matrix is symmetric, even though generally complex.

The comparison uses the implementation at the linked revision. The papers alone do not establish which revision produced a particular run.

## A closed formula

The full extraction matrix, up to permutation, is a Kronecker product over the physical axes. For $L\ge3$ one factor is $F_{uv}=\exp(i\theta\,uv)$ with $u,v\in\{-1,0,1\}$ as integer indices and $\theta=2\pi K/L$. Set $c=\cos\theta$. In the symmetric and antisymmetric combinations of the two nonzero labels the odd block has magnitude $2|\sin\theta|$. The even block and its two eigenvalues are

$$
\begin{pmatrix}1&\sqrt2\\\sqrt2&2c\end{pmatrix},
\qquad
\lambda_\pm=\frac{1+2c\pm\sqrt{(1-2c)^2+8}}{2}.
$$

The three singular values are $|\lambda_\pm|,2|\sin\theta|$. The spectral condition numbers multiply across dimensions. Extents one and two contribute condition number one on the reduced labels, the latter by a two-point Hadamard matrix.

**Old choice.** As $\theta\to0$, $\lambda_+\to3$ and $|\lambda_-|=2(1-c)/\lambda_+\sim\theta^2/3$. Thus each growing extent contributes $9(L/2\pi)^2$ asymptotically. At a common large side length $L$, the product grows as $L^8$.

**Current choice.** For integer $L\ge3$, $K/L\in[1/4,2/5]$ by considering the three residues modulo 3. For $\theta\in[\pi/2,2\pi/3]$, both even magnitudes are in $[1,2]$ and the odd one in $[\sqrt3,2]$. For $\theta\in[2\pi/3,4\pi/5]$, the even magnitudes lie between $(1+\sqrt5)/2$ and $\sqrt5$ by the formula and monotonicity in $c$. The odd one lies between $2\sin(\pi/5)$ and $\sqrt3$. The latter interval of angles gives a ratio at most $\sqrt5/(2\sin(\pi/5))<2$. Consequently

$$
\kappa_2(F_{\rm full})\le 2^4=16.
$$

Equality holds at $4^4$. When all four extents are multiples of three the matrix is a scaled unitary. For $24,24,16,32$ the bound improves to 4 because the first two factors are perfect. The unspread choice there exceeds $10^8$ since for $L\ge16$, $\lambda_+\ge (5+4\cos\theta)/3>\sqrt8$ by a Rayleigh quotient and $2(1-c)\le\theta^2$. Thus the source comment about a change from roughly $2.7\cdot10^5$ to 20 **cannot refer to this full product at those extents**. Truncating by hop count changes the matrix even at identical lattice size.

## Can arbitrary probes make all rows perfect?

Consider independent row recovery of a full radius-one box in $d$ periodic axes of lengths at least three. There are $m=3^d$ unknown coefficients per row per basis pair. In the absence of further relations between rows, each probe gives one scalar per row, so $m$ is necessary. Allow **any** $m$ probes, including ones that are neither separable nor plane waves. Attach to each site its vector of values across the probes. Every translated box has an $m\times m$ matrix of these vectors. Let $\kappa$ be the worst row condition number.

If one axis has length $L=3a+1$ or $3a+2$, then

$$
\frac{\kappa^2-1}{\kappa^2+1}\ \ge\ \sin\frac{\pi}{4a+2}.
$$

To see this, call the left side $\eta$. Spans of disjoint column groups in any box have absolute normalized overlap at most $\eta$. Indeed, take unit preimages in the disjoint coordinate groups. Their two-dimensional Gram compression has eigenvalue ratio at most $\kappa^2$. For a positive $2\times2$ matrix with eigenvalues $u\le v$, the normalized off-diagonal magnitude is largest at equal diagonal entries and then equals $(v-u)/(v+u)$.

Fix the other coordinates of the box and write $U_j$ for the span of the slab at position $j$ on this axis. Three consecutive slabs form a basis. The two middle slabs shared between consecutive boxes span $W=U_{j+1}+U_{j+2}$. Both $U_j$ and $U_{j+3}$ have the dimension of $W^\perp$. Each lies within maximum principal angle $\arcsin\eta$ of $W^\perp$, by the overlap bound. This angle is symmetric for equal dimensions, as follows from the singular values of the cross-Gram matrix of orthonormal bases. Therefore one step of length three costs at most $2\arcsin\eta$ in angle. Equivalently, project a unit vector to the common complement and then to the next slab, normalizing each time, and use the angle triangle inequality.

After $a$ steps the displacement is $-1$ or $-2$ modulo $L$. The initial and final slabs share a box and every pair of unit vectors across the two has angle at least $\arccos\eta$. Thus $2a\arcsin\eta\ge\arccos\eta$, as claimed. A singular row already fails the target.

This proves an exact criterion for perfect conditioning at the minimum rowwise probe count. Every active three-label extent must be divisible by three. For fixed dimension and comparable growing sides the rounded Fourier choice has $\kappa-1=O(1/L)$ by the singular-value formula, matching the obstruction in order on incompatible sizes. This does not prove the best constant for each lattice. More probes, joint use of Hermiticity or access to path-resolved entries change the recovery problem.

## What the bound leaves out

A four-hop fine stencil and blocks of width at least four suffice for this support. Missing longer couplings on smaller blocks are a modeling error, independent of inversion conditioning. [Grid warns on that geometry](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L94-L104). [Its consistency routine](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/HDCGMultiGrid.h#L384-L409) compares the coarsened action with explicit $P^\dagger A P$ on a seeded vector and checks a Hermitian pairing. These can detect an error in action. The [example caller](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/examples/Example_hdcg_multigrid.cc#L145-L152) prints the diagnostics and proceeds to coarse Lanczos without branching on the result. The diagnostics give no operator-norm bound. The FP32 implementation must also form phases, reduce block sums, convert coefficients and accumulate terms. An exact conditioning result controls only one amplification mechanism.
