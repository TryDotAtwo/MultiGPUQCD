# Can the SU(2) and SU(3) corner formula be used at higher rank?

[Review](README.md) · [Origin of the density](holonomy-corner.md) · [Moments and variance](corner-weight.md)

[Equation (3.31) and Sec. V](https://arxiv.org/pdf/2610.09147#page=14) give, for SU(2) and SU(3), a compact formula for the Haar density of the commutator of two independent Haar matrices. If $z_j=e^{i\phi_j}$ with $0\le\phi_j<2\pi$ and $\Delta$ denotes the Vandermonde, the formula is

$$
 \rho(z)=\frac1N\frac{|\Delta(\phi)|}{|\Delta(z)|}.
$$

The authors ask about higher $N$. Here is an obstruction to **this same expression with any nonzero constant prefactor** for all $N\ge4$. It leaves room for other closed forms, piecewise formulas or terms handling changes of angle branch.

## A continuous numerator

[Mulase and Penkava, Proposition 3.1](https://arxiv.org/pdf/math/0212012#page=14), give $\rho=\sum_\lambda \chi_\lambda/d_\lambda$ in the distributional sense for Haar probability. For SU($N$), index a dominant weight by its adjacent highest-weight differences plus one, $m_i\ge1$, $i=1,\ldots,N-1$. By the [Weyl character and dimension formulas](https://www.math.columbia.edu/~woit/LieGroups-2012/weylcharacter.pdf),

$$
 d_\lambda=\prod_{1\le i<j\le N}\frac{m_i+\cdots+m_{j-1}}{j-i}.
$$

Every factor is at least one. Keep the intervals of lengths one and two and bound each two-term average by the geometric mean. If $N\ge3$, each $m_i$ occurs in at least one two-term factor. Thus $d_\lambda\ge\prod_i m_i^{3/2}$ and $\sum 1/d_\lambda<\infty$.

The alternating determinant for $\Delta(z)\chi_\lambda(z)$ has absolute value at most $N!$ on the unit torus and vanishes whenever two eigenvalues agree. Consequently

$$
 F(z)=\sum_\lambda \frac{\Delta(z)\chi_\lambda(z)}{d_\lambda}
$$

converges absolutely and uniformly. It is continuous even at coincident eigenvalues and vanishes there. On the regular set it represents $\Delta(z)\rho(z)$ almost everywhere. Indeed the character series is square summable and its partial sums converge to the density in $L^2$ by character orthogonality. On any regular open set away from the angle seam the candidate formula for $|F|$ is continuous too, so almost-everywhere equality would imply equality throughout that set.

## Approach the same eigenvalue from opposite sides

Take $z_1=e^{it}$, $z_2=e^{-it}$ with $t\downarrow0$. Choose $N-2$ fixed, pairwise distinct, eigenvalues on the unit circle with product one, all different from 1. Such a set exists for every $N-2\ge2$. For instance take all roots of $x^{N-2}=-1$ when the degree is even. For odd degree at least three, choose distinct generic phases for all but one and impose the product on the last, avoiding the finite set of collisions.

By continuity $|F|\to0$. Yet the first two angles in the stated convention approach 0 and $2\pi$. All limiting angles are distinct as real numbers, so $|\Delta(\phi)|$ tends to a **positive** value. This contradicts the proposed equality for any nonzero prefactor. For SU(3) the single remaining eigenvalue would have to be 1, forcing a collision of the limiting angles in this construction.

A program extending the lower-rank sampler must derive the appropriate density for the larger group. Changing the matrix size in the sinc product loses the continuous numerator required by representation theory. [Multiple Bernoulli series and Witten sums](https://oa.tib.eu/renate/bitstreams/9b765e42-4d0b-47f5-a702-5aadf82acfef/download) offer related tools for evaluating character expansions. This argument concerns the marginal alone, with no lower bound on the cost of drawing the conditional law.
