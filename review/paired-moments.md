# Getting the sign from two small matrices

[Review index](README.md) · [Contour evidence](contour-solves.md) · [Sign and coverage](sign-projection.md) · [Local positivity](sign-local-bound.md) · [Julia moments](julia-contours.md)

This is an analysis of a possible **sign-only** path. It draws on [spectral projection for Wilson sign determination](https://arxiv.org/html/2609.28646v1), [contour moments](https://arxiv.org/pdf/1004.0292) and [non-Hermitian FEAST](https://arxiv.org/pdf/1506.04463). The cited tests do not benchmark the combination below. No claim of novelty is needed.

## Allow positive real modes inside the contour

Let $A^\dagger=JAJ$, $J=J^\dagger=J^{-1}$, and assume $A$ nonsingular. Let a conjugation-symmetric contour separate a conjugation-closed set containing **all** negative real eigenvalues. It can include positive real eigenvalues. Use the exact Riesz projector $P$ and a trial matrix $Y$. Define

$$B_0=Y^\dagger JPY,\qquad B_1=Y^\dagger JAPY.$$

Suppose a column combination matrix $C$ makes $Z=PYC$ a basis of the enclosed generalized eigenspace. The two matrices $K_i=C^\dagger B_i C$ are Hermitian. Then

$$\operatorname{sign}\det A=(-1)^{n_-(K_1)-n_-(K_0)}.$$

To prove this, the resolvent identity and conjugation symmetry give $P^\dagger J=JP$. Its range and kernel are $J$-orthogonal. Since they are complementary and $J$ is nonsingular, the form on the range is nondegenerate. Thus $K_0=Z^\dagger J Z$ is invertible and $K_1=Z^\dagger J A Z$. Writing $AZ=ZT$ gives $K_1=K_0 T$. Their determinant ratio is the determinant of the restriction. The complement has positive determinant because its real eigenvalues are positive and its non-real eigenvalues pair. No diagonalizability is required. The rank-zero case uses the empty determinant. Include any separate odd-block sign if $A$ is a Schur operator.

This resolves a limitation of the simpler rank-parity rule for a contour ending just to the right of zero. For instance $A=\operatorname{diag}(-1,\epsilon)$ and $J=\operatorname{diag}(1,-1)$ with $\epsilon>0$ and both modes inside give even rank. For $Y=C=I$, $K_0$ has one negative eigenvalue and $K_1$ has two. The answer is negative. As $\epsilon$ tends to zero it becomes increasingly hard to certify $K_1$.

## Half the nodes, or a better residual bound

Write $R_z=(zI-A)^{-1}$ and $D_z=Y^\dagger J R_zY$. Then

$$R_{\bar z}=J R_z^\dagger J,\qquad D_{\bar z}=D_z^\dagger.$$

In a conjugate-paired quadrature with conjugate weights, both $B_i$ are obtained by adding $\omega_z z^i D_z$ and its adjoint for each nonreal pair, with any real nodes treated separately. This follows by integrating $1$ and $z$ against the resolvent. One side of each pair suffices. It does **not** generally supply $R_{\bar z}Y$ from $R_zY$ for complex gauge fields. If actual eigenvectors or a full projected field are required, the calculation changes.

With approximate solutions $Q_z$, residuals $E_z=Y-(zI-A)Q_z$ and proven lower bounds $g_z>0$ on the corresponding smallest singular values, the error of $Y^\dagger JQ_z$ is at most $\|Y\|_2\|E_z\|_2/g_z$. If both systems are available, use instead

$$\widetilde D_z=Y^\dagger JQ_z+Q_{\bar z}^\dagger J E_z,\qquad
D_z-\widetilde D_z=E_{\bar z}^\dagger J R_z E_z.$$

Substitute $Y=(\bar zI-A)Q_{\bar z}+E_{\bar z}$ on the left. The error bound becomes $\|E_{\bar z}\|_2\|E_z\|_2/g_z$. This gives a concrete competing plan when tightly converging one side costs more than two looser solves and a cross product. If paired nodes are on different device groups, the correction may require shipping a field or computing it twice. An ordinary half-contour contraction can communicate just the small matrices. Count shared seed work, local field traffic, reductions and live storage. Half as many shifts need not give half the time.

## Separate quadrature error from solve error

Here is one sufficient norm bound for the midpoint ellipse rule. It can be very conservative. Set $z(w)=c+p w+q/w$ with real $c$, $p=(a+b)/2$, $q=(a-b)/2$, $a\ge b>0$. Suppose the entire contour has a certified singular-value gap $g>0$ for $zI-A$. Lower bounds at points can cover arcs by the 1-Lipschitz property of the least singular value, subtracting the maximum distance to a covered point. Merely checking nonsingularity at all nodes is insufficient.

For $u>0$ such that $a(e^u-1)<g$, throughout $e^{-u}\le |w|\le e^u$ the distance from $z(w)$ to the contour point of equal angle is at most $a(e^u-1)$. The norm of the matrix integrand for moment $i=0,1$ in the normalized angular average is bounded by

$$M_i=\frac{\|Y\|_2^2 a e^u (|c|+a e^u)^i}{g-a(e^u-1)}.$$

Indeed the Jacobian contributes $p w-q/w$. The gap dominates the shift in the annulus. The $N$-point midpoint average aliases only nonzero multiples of $N$ into the constant coefficient, with modulus-one phase factors. Summing the two geometric tails gives quadrature error at most $2M_i/(e^{uN}-1)$, as in [Trefethen and Weideman, Theorem 2.2](https://people.maths.ox.ac.uk/trefethen/publication/PDF/2014_149.pdf#page=10) after normalizing the integral. Apply the scalar estimate between arbitrary unit test vectors.

Add the sum of $|\omega_z z^i|$ times the node error bounds and arithmetic uncertainty. Projecting to $C$ multiplies a norm bound by at most $\|C\|_2^2$. Symmetrizing a computed matrix cannot increase its distance in operator norm to the Hermitian target. If each projected matrix has verified distance to singularity larger than its error bound, its inertia is settled. The large factor $\|Y\|_2^2$ and the cost of proving a resolvent gap may make the test unattractive. The error in a computed invariant-space dimension is a **separate** question.

## One deterministic bound on the missing dimension

A nonsingular $k$-column $K_0$ proves at least $k$ dimensions. For an upper bound let the enclosed region satisfy $\operatorname{Re}z\le t$ and let $L\preceq(A+A^\dagger)/2$. Write the eigenvalues of $L$ in ascending order. If

$$\sum_{j=1}^{k+1}\lambda_j(L)>(k+1)t,$$

then no more than $k$ dimensions are enclosed. Otherwise order $k+1$ enclosed eigenvalues first in a unitary Schur decomposition. The trace of the Hermitian part on that invariant subspace is their summed real part, at most $(k+1)t$, contradicting the variational lower sum. This argument also covers Jordan blocks. A block-diagonal $L$ can provide the sum with local spectra and distributed selection. The [link construction](sign-local-bound.md) applies to a full Wilson form under its stated assumptions. Re-derive bounds for a Schur operator.

Deep negative values or a weak lower bound can defeat this test. A [randomized alternative](moment-rank.md) has different assumptions and residual risk. If the required decision needs deterministic assurance and neither an upper count nor a reliable fallback is available, the answer stays unresolved. A speed comparison must include how often this happens and the cost of resolving those fields.
