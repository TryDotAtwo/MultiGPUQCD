# Free Wilson spectrum on the 16-cell honeycomb

[Review index](README.md) · [Hypercubic Wilson](wilson-gap.md) · [Brillouin](brillouin-spectrum.md) · [Rational scaling](kl-scale.md)

**Result of this analysis.** Normalize the nearest-neighbour Wilson term by $ar p_{\rm phys}^2/2$ at small physical momentum and take $r=1$. On the continuous free momentum torus the **exact** range of squared singular values of $aD-\rho I$ on the physical branch $0\le\rho\le4$ is $[l(\rho),u(\rho)]$ with

$$
 l(\rho)=
 \begin{cases}
  \rho^2 & 0\le\rho\le1,\\
  2-(\rho-2)^2 & 1\le\rho\le3,\\
  (4-\rho)^2 & 3\le\rho\le4 ,
 \end{cases}
 \qquad u(\rho)=\max\big\{\rho^2,(16/3-\rho)^2\big\}.
$$

The minimum condition ratio $u/l$ on the open branch is $41/9$ at $\rho=13/5$. This is a free-field baseline for an overlap kernel. It does not determine the shift on interacting links or imply that changing it is an admissible optimization for a fixed action.

## Lattice and normalization

[Katz and Nogradi, §§II–IV](https://arxiv.org/pdf/2512.10604#page=2) use the union of the integer lattice and its translate by $(1,1,1,1)/2$. In units of the nearest-neighbour spacing the directions $\mathcal N$ are $\pm e_i$ and all 16 vectors $(\pm1,\pm1,\pm1,\pm1)/2$. The reciprocal lattice in dimensionless momentum is $2\pi\{k\in\mathbb Z^4:\sum k_i\text{ even}\}$. The axial directions require integer $k$ and the half shift requires even sum. Thus a single cubic momentum zone misses **one of two sheets**. One can work in an ordinary cubic cell containing two sites and keep both bands.

For dimensionless momentum $p$ write explicitly

$$
 aD(p)=rW(p)I+\mathrm i\sum_i\gamma_i K_i(p),\qquad
 W=\frac16\sum_{v\in\mathcal N}(1-\cos(v\cdot p)),\qquad
 K=\frac16\sum_{v\in\mathcal N} v\sin(v\cdot p).
$$

This fixes the factor-of-two convention for the sum in Eq. 4. With a positive single-bond difference square of symbol $2(1-\cos(v\cdot p))$, use the 12 undirected bonds with coefficient $r/6$, or all 24 directed ones with $r/12$. Summing that particular difference square over all 24 with $r/6$ would double the stated small-momentum Wilson term. Independent checks on the convention are the pole shifts in [Nogradi, Eqs. 1–4](https://arxiv.org/pdf/2611.40592#page=3), reproduced below.

The second moment of the 24 directions is $6I$. For the fourth moment the diagonal $iiii$ sum is three, the $iijj$ sum for $i\ne j$ is one and odd powers vanish. It follows that

$$
 K=p-\tfrac1{12}p\,|p|^2+O(|p|^5),\qquad W=\tfrac12|p|^2+O(|p|^4),
$$

$$
 (aD)^\dagger(aD)=\left[|p|^2+(r^2/4-1/6)|p|^4+O(|p|^6)\right]I .
$$

The $-1/6$ in [Eq. 6](https://arxiv.org/pdf/2512.10604#page=4) is reproduced by the derivative part alone. For the full massless Wilson product with the stated normalization there is also $r^2/4$. The quartic polynomial is still rotationally invariant and vanishes on the leading massless shell after continuation. This distinction in the off-shell coefficient does not reinstate a direction-dependent correction at that order.

## Locate the poles first

Let $c_i=\cos(p_i/2)$, $s_i=\sin(p_i/2)$, $x_i=c_i^2$, $P=\prod_i c_i$, and denote the elementary symmetric functions of the four $x_i$ by $e_j$. Directly summing the directions gives

$$
 W=\tfrac23(8-e_1-4P),\qquad
 K_i=\tfrac23 s_i(c_i+2\prod_{j\ne i}c_j).
$$

The sign of $P$ keeps track of the two sheets when no cosine vanishes. A zero of the shifted operator requires $K=0$ and $\rho=rW$. The following recovers the multiplicities and chiralities of the naive poles in [Nogradi, §2](https://arxiv.org/pdf/2611.40592#page=2), where 44 of the unwanted modes have anisotropic quadratic dispersion.

| $W$ | Multiplicity | Sign of $\det(\partial K/\partial p)$ | Squared slopes at a pole |
|---:|---:|:---:|---|
| $0$ | 1 | $+$ | $1,1,1,1$ |
| $4$ | 12 | $-$ | $1,1/9,1/9,1/9$ |
| $9/2$ | 32 | $+$ | $1/4,1/4,1/16,1/16$ |
| $14/3$ | 24 | $-$ | $1/9,1/9,1/9,1/9$ |
| $16/3$ | 3 | $+$ | $1/9,1/9,1/9,1/9$ |

* If any cosine vanishes, at least two must. All remaining cosines then have magnitude one or vanish too. With $k=2,3,4$ zeros there are $2\binom4k$ momenta, counting both sheets, and $W=2(4+k)/3$. For two zeros the two active slopes come from a block with diagonal $-1/3$ and off-diagonal $\pm2/3$. With at least three zeros the Jacobian is diagonal, $-1/3$ on zero cosines and $1/3$ elsewhere.
* With no zero cosines call an axis active if $s_i\ne0$. With none active the two sheets have $P=1,-1$, giving $W=0,16/3$ and common slope $(1+2P)/3$. Otherwise every active $x_i$ equals $x=-2P$ and $x=2x^{k/2}$ for $k$ active axes. Only $(k,x)=(3,1/4),(4,1/2)$ are possible. There are $\binom4k2^k$ choices because precisely one sheet has negative product. The active Jacobian, up to diagonal signs, is $(1-x)(\mathbf1\mathbf1^T-2I)/3$, where $\mathbf1$ is an all-ones column. Each inactive slope is $(1-x)/3$.

For $r=1$ normalize $(\rho-W,K)$ to a unit 4-sphere away from the critical shifts. The degree, with the north-pole chart oriented by $K$, is the signed count with $W<\rho$. Across the successive intervals from below zero to above $16/3$ it is $0,1,-11,21,-3,0$. Compare the use of degree for a different lattice kernel by [Adams and Bietenholz, §3](https://arxiv.org/pdf/hep-lat/0307022#page=16). Here the count is for a smooth momentum map. A proof of the interacting anomaly or index for a specified discretization requires more than this count.

## Global boundaries of the dispersion

The useful stronger statement is

$$
 0\le W\le16/3,\qquad
 2W-\tfrac12W^2\ \le |K|^2\ \le\ (16/3)W-W^2. \tag{1}
$$

For the scalar term use $e_1\le4$, $|P|\le1$ and $4|P|\le4\sqrt{|P|}\le e_1$ by AM–GM. The direct expansion for $F_\rho=(W-\rho)^2+|K|^2$ gives

$$
 9F_\rho=(16-3\rho)^2+(12\rho-60)e_1+8e_2+16e_3+
 16(e_1+3\rho-12)P .
$$

For the upper inequality in (1) take $\rho=8/3$. Use $e_2\le3e_1^2/8$, $e_3\le e_1^3/16$ and $|P|\le e_1^2/16$. The first two follow by equalizing entries in pairs at fixed sum, since this increases the pair product with a nonnegative coefficient. Then

$$
 9F_{8/3}-64\le -28e_1+3e_1^2+e_1^3+(4-e_1)e_1^2
 =7e_1(e_1-4)\le0 .
$$

For the lower inequality set

$$
 E=9\left(|K|^2-2W+\tfrac12W^2\right)
 =32-16e_1-2e_1^2+8e_2+16e_3-16P-32P^2.
$$

The worst choice at fixed $x_i$ is $P=+\sqrt{\prod x_i}$. A minimum exists on the cube. If some $x_i=0$, the remaining expression is concave separately in each coordinate, so its minimum there is attained at a corner. If two interior entries are distinct, hold their product and all other entries fixed and vary their sum. The expression is **strictly concave** in that sum with quadratic coefficient $-2$. The feasible sums range from twice the square root of the product to one plus the product. A distinct interior pair lies strictly between those endpoints and cannot minimize. Thus with no zero entries, all interior entries are equal and all others are one.

To evaluate the remaining cases write $y_i=1-x_i$ and let $s,u,v$ be the sum, third elementary symmetric function and product of the $y_i$. Then

$$ E=8(1-P)^2-2s^2+24u-40v .$$

With $k$ entries of $x$ equal to $z^2$ and the rest one, the values for $0\le z\le1$ are

| $k$ | $E$ |
|---:|---|
| 0 | $0$ |
| 1 | $2(1-z)^3(3+z)$ |
| 2 | $0$ |
| 3 | $(1-z)^3(14+42z+48z^2+16z^3)$ |
| 4 | $32(1-z^2)^3(1+z^2)$ |

This includes every corner by $z=0$ and proves (1). The equal pair $k=2$ traces the entire lower arc for $0\le W=4(1-z^2)\le4$.

## Optimizing only the free condition ratio

The upper bound in (1) makes $F_\rho\le\rho^2+(16/3-2\rho)W$, with equality at both extremal scalar points. On $0\le W\le4$ the minimum is exactly the minimum of $\rho^2+2(1-\rho)W+W^2/2$ by the lower arc. Clip the quadratic minimizer $2(\rho-1)$ to $[0,4]$. At $W\ge4$ and $0\le\rho\le4$ the scalar square alone is at least $(4-\rho)^2$, already attained. The momentum torus is connected and the continuous image therefore fills the entire interval.

For $1\le\rho\le8/3$ the ratio is $(16/3-\rho)^2/[2-(\rho-2)^2]$. The derivative changes from negative to positive when $(\rho-2)(16/3-2)=2$, giving $\rho=13/5$. The ratio decreases up to $\rho=1$ on the first piece of the domain and increases for $\rho\ge8/3$ on the remaining pieces. At the optimum $l=41/25$ and $u=(41/15)^2$. At $\rho=1$ the ratio would instead be $169/9$.

Finite volumes and phases can omit the extremizers. Link fluctuations split momenta and invalidate the free functional calculus. Unlike a [path sum built from four independent shifts](path-enclosure.md), the 24 neighbours have extra relations, and independent link matrices around a triangle can violate them. Plaquettes of a cubic sublattice alone are insufficient. Any reduction to primitive generators must charge the other paths, for example through bounds on the actual elementary triangles. The above gives no cost reduction for dynamical evolution or guarantee for a smeared, improved kernel.
