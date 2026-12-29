# Brillouin boundary rank and the role of the transverse phase

[Review index](README.md) · [QPB exchange](qpb-exchange.md) · [Linear communication model](halo-rank.md) · [Powers](power-halos.md)

**Question.** Can the common-cut Wilson half-spinor count be used for an 81-point Brillouin action? This derivation uses exact rational stencil coefficients. It also shows why inspecting each individual hop is insufficient. The result concerns linear communication for all external outputs together. It is neither a bound on actual MPI packet lengths nor an approximation rule for small singular values.

## From published coefficients to a displacement

Use [Ammer and Dürr, Eqs. 3–9 and 23–24](https://arxiv.org/pdf/2302.11261) and [Ammer, thesis §3.5](https://elekpub.bib.uni-wuppertal.de/ubwhs/download/pdf/7693371#page=30) to disambiguate the sums in [Dürr, Eqs. 11–14](https://arxiv.org/pdf/2112.14640#page=19). For $r=1$, a displacement $\delta$ with $k$ nonzero components $\pm1$ has coefficient

$$\left(\rho_k\sum_\mu \delta_\mu\gamma_\mu-\tfrac12\lambda_k I\right)\otimes W_\delta,\quad
\rho_k=\frac{4^{4-k}}{432},\qquad \lambda_k=\frac{2^{4-k}}{64}.$$

The derivative fixes its gamma index and counts $(k-1)!$ permutations of the rest. The Laplacian counts $k!$. The permutation factors in the ordered formula cancel accordingly. The path average inside $W_\delta$ is a separate operation. See QPB's [generated one-axis coefficients](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_apply_bri_dslash_site.h#L18-L38), [two-axis example](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_apply_bri_dslash_site.h#L112-L120) and [three- and four-axis examples](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_apply_bri_dslash_site.h#L643-L668). On-site terms do not contribute across the cut.

Each spin coefficient has eigenvalues $-\lambda_k/2\pm\rho_k\sqrt{k}$, twice each. All are nonzero. For $k=3$ the smaller magnitude is $\sqrt{3}/108-1/64\simeq 0.000413$. Deleting the small component would change the operator. With nonsingular $W_\delta$ each single coupling is full rank. Different displacements can nevertheless cancel in a linear combination of boundary inputs.

## Statement for a rectangular cut

Consider a rectangular set $S$ in four dimensions with $d\ge1$ split axes $J$. On each split axis both the interval and the remaining interval have length at least two. Unsplit axes are whole circles. Assume free links and scalar unit boundary twists of finite order, including signs. Use a full spinor field of $N_c$ colors. Write $V$ for the volume of $S$ and

$$b=V-\prod_{i\in J}(\ell_i-2)\prod_{j\notin J}\ell_j.$$

For the map from the input in $S$ to **all** outside outputs the complex rank is

* $4N_c b$ for $d\ge 2$,
* $4N_c b$ for $d=1$ if at least one transverse twist excludes zero momentum,
* $4N_c b-4N_c$ for $d=1$ with all transverse directions periodic.

In the last case exactly one momentum on each of the two faces loses two spin components per color. Antiperiodicity along the **normal** alone does not remove that exception. A spin rotation independent of the input cannot evade these ranks.

## Reduce a boundary to a family of four-by-four matrices

No strictly interior input couples outside, giving the upper bound $4N_c b$. To prove necessity, take one face. Select an output one step beyond the face and displaced by $+1$ on every other split axis, for each transverse position on the face. The normal coordinate forces all input contributions from $S$ to come from that same face. In each of the other split coordinates the contributing input indices are at least the chosen input index. The exterior-length assumption prevents spurious wrap-around. In lexicographic order the resulting face matrix is therefore block triangular. Phase factors on split axes can be put on a seam or absorbed into the rows and columns.

Its diagonal blocks have fixed displacement signs on all $d$ split axes and are convolutions over the other $s=4-d$ axes. Use a Fourier basis there, so $e^{ip_j\ell_j}$ is the prescribed twist up to sign convention. Set $c_j=\cos p_j$. The four-spin matrix after summing the remaining displacements and dividing by the positive $\prod_j(4+2c_j)/432$ is

$$B=\sum_{i\in J}\sigma_i\gamma_i+i\sum_{j\notin J} t_j\gamma_j-u I,\quad
t_j=\frac{\sin p_j}{2+c_j},\quad f_j=\frac{1+c_j}{2+c_j},\quad
u=\frac{27}{8}\prod_{j\notin J} f_j.$$

Indeed each unused axis contributes a factor $4+2c_j$ to the first term and $2+2c_j$ to the scalar, while a gamma on that axis replaces $4+2c_j$ with $2i\sin p_j$. Since $(B+uI)^2=(d-\sum_j t_j^2)I$ and the gamma sum has zero trace, singularity requires and is equivalent to

$$\left(\frac{27}{8}\right)^2\prod_j f_j^2+\sum_j(2 f_j-3 f_j^2)=d. \tag{1}$$

Here $2 f_j-3 f_j^2=t_j^2\le1/3$. The square on the imaginary gamma contribution matters.

## A finite-volume exclusion without enumerating sizes

All $\zeta_j=e^{ip_j}$ are roots of unity. If any equals $-1$ the product in (1) vanishes and the remaining sum is at most $2/3$, too small. Otherwise embed the cyclotomic field into an algebraic closure of the 2-adic numbers. Use the extended valuation $v$ normalized by $v(2)=1$ (for existence see [Crew, §1.2.2, Corollary 1.2.2.5](https://people.clas.ufl.edu/rcrew/files/LCFT.pdf#page=25)). Only the facts that valuations add under multiplication and that a unique term of least valuation cannot cancel are needed below.

For $z=\zeta+\zeta^{-1}$, $f=(2+z)/(4+z)$. Its possible valuations are

| Root | $v(f)$ |
|---|---:|
| $1$ | $1$ |
| $\pm i$ | $-1$ |
| Any other remaining root | $0$ |

To check the last line, suppose $v(z)\ge1$. Then $(\zeta-\zeta^{-1})^2=z^2-4$ has valuation at least two, so $v(\zeta^2-1)\ge1$. Also $v(\zeta^2+1)\ge1$, hence $v(\zeta^4-1)\ge2$. A root of unity of the form $1+x$ with $v(x)>1$ must equal one. For nonzero $x$ an odd positive power preserves the finite valuation of the difference from one by the binomial formula, while each squaring raises it by exactly one. No finite power could yield one. Therefore $\zeta^4=1$. Outside these cases $v(z)<1$, so $v(2+z)=v(4+z)=v(z)$.

The product term in (1) has valuation $-6+2\sum_j v(f_j)$. If some $v(f_j)=-1$, that valuation is at most $-4$ since $s\le3$. Every other term, including $-d$, has valuation at least $-2$. Cancellation is impossible. Otherwise all remaining terms have nonnegative valuation, so the product requires $\sum_j v(f_j)\ge3$. This forces $s=3$ and all $\zeta_j=1$. There (1) holds with $d=1$, $u=1$ and the spin matrix has rank two.

For $d\ge2$ the triangular face minor is consequently invertible for every face. Any vector with zero external output vanishes on each face separately, hence on their union. This use of the null space avoids adding overlapping row counts. For $d=1$ the Fourier blocks already describe the complete two disjoint faces, including the rank-two exception. This proves the statement.

## What survives gauge fields and floating point?

* For QPB's three split spatial axes with $8^3$ local spatial volume, $b=296\ell_t$. Free-field exact communication to a cooperating exterior needs every boundary spinor once. The [staged shell](qpb-exchange.md) moves $488\ell_t$ spinors in total. Those counts refer to different resources. The gap cannot be booked as a saving in a nearest-neighbor network.
* With unprojected averages of products of SU links, the cross entries are real analytic in the links. The nonzero minor in the full-rank cases survives on an open dense subset of the connected product of link groups. Even for a periodic slab and $N_c\ge2$ there is a full-rank witness. Insert a nonidentity center element on a transverse seam, giving a flat connection with a common nontrivial twist. This removes the zero transverse momentum. Hence full rank is generic there as well. A specified gauge field needs its own argument. The extension assumes an analytic link construction on that connected domain. Projection algorithms with singularities or branch choices require separate treatment.
* Exact rational weights matter for the exceptional cancellation. The generated decimal constants are rounded, and accumulation, norm conventions and input quantization can perturb a zero. Exact rank supplies neither a numerical rank at some tolerance nor a lower bound on nonzero singular values. Twist angles of infinite order do not satisfy the finite-root argument. For them use the actual symbols, not a periodic lookup table. Alternative actions with different weights must start again at the displacement formula.
