# The spectrum of a directional plaquette refinement

[Review](README.md) · [Evidence and coordinates](plaquette-levels.md) · [Neighbor traffic](plaquette-traffic.md)

[Singha et al., Eqs. (39)–(43), Tables 3 and 5](https://arxiv.org/pdf/2609.35722#page=25) report single-refinement condition numbers $1,5,7,9$ for dimensions $2,3,4,5$ in their local coordinates. The tabulated tests include even extents 4 and 8. Translation invariance allows diagonalization, but by itself does not guarantee the same extremal eigenvalue on every momentum grid. Below is a direct formula including odd and anisotropic transverse sizes.

## State and norm

Fix coarse links and split direction $\mu$. There are $p=d-1$ transverse directions. At each old site $X$ the new coordinates are the free plaquettes $F_i(X)$ in split planes with $i\ne\mu$. Measure the infinitesimal input and the list of all fine plaquettes in the ordinary unweighted sum of squared tangent norms. With completion Jacobian $J$, the quantity of interest is $\kappa_2(J^\ast J)$. In the Abelian angle chart $J^\ast J=I+\Gamma^\top\Gamma$ for the map from free to determined angles. This is a metric of the embedding in the full list of faces. It is distinct from the Haar Jacobian of the map to independent links, which is one.

For each old site the generated and complementary classes have $p$ faces each. The copied and newly determined transverse classes have $\binom p2$ faces each. Their sum is $d(d-1)$, the number on two fine sites. The sentence assigning $d-1$ faces to **each** class after Eq. (39) gives the correct count for all four classes simultaneously only in $d=4$ among $d\ge2$. The free count in Eq. (40) survives.

## Spectrum for U(1), and for the identity linearization

Let $x_i$ be an infinitesimal change in a free angle. The generated and complementary outputs give $x_i$ and $-x_i$. Copied faces give zero. Each new transverse face gives the forward curl

$$
 (Cx)_{ij}=\nabla_i x_j-\nabla_j x_i,\qquad
 \nabla_i f(X)=f(X+\hat i)-f(X).
$$

Hence $J^\ast J=2I+C^\ast C$. The same statement holds for each color component at trivial links for SU($N$). With periodic boundary conditions on the transverse lattice, put $z_i=e^{2\pi i n_i/L_i}-1$. At a single momentum,

$$
 \sum_{i<j}|z_i x_j-z_j x_i|^2
 =\|z\|^2\|x\|^2-|z^\ast x|^2 .
$$

For nonzero $z$, there is one eigenvalue 2 along $z$ and $p-1$ eigenvalues $2+\|z\|^2$ normal to it. At $z=0$ all are 2. The split coordinate only repeats the blocks.

For $d=2$ there are no transverse pairs and the condition number is 1. For $d\ge3$ it is exactly

$$
 \boxed{\displaystyle
 \kappa_2(J^\ast J)=1+2\sum_{i\ne\mu}
 \sin^2\!\left(\frac{\pi\lfloor L_i/2\rfloor}{L_i}\right)}.
$$

This gives $2d-1$ for even transverse sizes. With three transverse sizes equal to 3 it gives $11/2$ in four dimensions. The extremum at phase $\pi$ is absent on an odd circle. The bound $2d-1$ still holds on every such lattice. The condition number of $J$ itself is the square root of the displayed result.

## How it can be used

In the Abelian quadratic approximation this spectrum measures the anisotropy of the conditional at fixed coarse field. It applies to a single level, at uniform plaquette weights, and to the specific free variables above. It does not transfer directly to the trained elimination basis, the joint Hessian across levels, or a score network. The singular values can change under a determinant-one coordinate transformation. At arbitrary non-Abelian links the transport shifts need not commute. Momentum diagonalization then needs a replacement.
