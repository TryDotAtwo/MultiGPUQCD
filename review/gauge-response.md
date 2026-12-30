# Half the interface for a linearized gauge force

[Review](README.md) · [Exact cut](gauge-cut.md) · [Accuracy in bits](gauge-bits.md) · [Gauge paths](rectangle-support.md)

**For a two-layer response, a local polynomial can attain the best worst-case error of sending only one layer of coordinates.** For the tree-level Lüscher–Weisz coefficients, one application of a transverse nearest-neighbor operator in the encoder suffices. The theorem is for a specific tangent map with a known background and fixed temporal links. It gives neither an exact nonlinear force nor an HMC accuracy certificate.

## Start with the loops that actually execute

Use coefficients $p,s,r$ for a temporal plaquette, a rectangle long in space, and a rectangle long in time, each counted once per base and transverse direction with the convention $n-\operatorname{ReTr}W$. Suppress a common factor such as $\beta/n$.

* The tree-level example $(5/3,-1/12,-1/12)$ is the [Lüscher–Weisz choice in Ramos and Sint, §2](https://arxiv.org/pdf/1508.05552#page=5). Chroma's [tree-level constructor](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/lw_tree_gaugeact.cc#L66-L78) puts the normalization into the plaquette coefficient and has rectangle-to-plaquette ratio $-1/(20u_0^2)$. The stated numbers apply after common rescaling for isotropic $u_0=1$.
* Anisotropic spectroscopy has a physical reason to omit rectangles of length two in time. See [Lin et al., Eq. 1](https://arxiv.org/pdf/0810.3588#page=3) and [Klassen, §2](https://arxiv.org/pdf/hep-lat/9705025#page=6). In the first action, $r=0$ and $s/p=-1/(16u_s^2)$. The quoted $u_s=0.7336$ gives a positive lower bound $p+4s=p(1-1/(4u_s^2))$. Compare [Chroma's temporal coefficients](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/aniso_sym_temporal_gaugeact.cc#L181-L203).
* [A Chroma test input](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/tests/t_leapfrog/t_leapfrog.rect_gaugeact_omit2linkT.ini.xml#L7-L27) includes a nonzero coefficient for the tall rectangle **and** a flag omitting it. Follow [the parser](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/rect_gaugeact.cc#L50-L97), [the action loop](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/rect_gaugeact.cc#L460-L497), [the derivative loop](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/rect_gaugeact.cc#L288-L317) and [the long-side shifts](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/rect_gaugeact.cc#L601-L630). The flag wins. The test has Schrödinger functional boundaries. It illustrates selection only, without serving as periodic data below.
* [Morningstar and Peardon](https://arxiv.org/pdf/hep-lat/9911003) also introduce a product of spatial plaquettes one time step apart to address the scalar glueball dip. [Chroma combines such a term with omission of tall rectangles](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/gauge/gaugeacts/aniso_spectrum_gaugeact.cc#L105-L128). The extra term couples slices, even though the first derivatives of real plaquette traces vanish at unity. The three-coefficient calculation below excludes it on general backgrounds.

## The mixed response

Use the [common boundary frame](gauge-cut.md) on slices $-1,0,1,2$ and keep its temporal links fixed. At the reference field let the transverse links on these slices be identical, $B_a(x)$. Equivalently the intervening temporal plaquettes are identity. The spatial curvature need not vanish. Use left variations $\exp(X)B$ and the real Frobenius metric on the Lie algebra. The background is known on both sides. Orient each side's coordinates from near to far, $(0,-1)$ and $(1,2)$.

On one slice of dimension $D=(n^2-1)(d-1)A$ define

$$
(SX)_a(x)=\operatorname{Ad}_{B_a(x)} X_a(x+\hat a),\qquad J=I+S.
$$

$S$ is orthogonal by periodicity and unitarity. A two-link spatial product varies on its left by $X_a(x)+\operatorname{Ad}_{B_a(x)}X_a(x+\hat a)$, explaining $J$. The mixed second derivative of a matched loop with two sides $P,Q$ at $P=Q$ contributes minus the inner product of their left variations. The negative mixed derivative mapping right perturbations to left force increments is therefore

$$
H=\begin{pmatrix}C&rI\\rI&0\end{pmatrix},\qquad
C=pI+sJ^*J=(p+2s)I+s(S+S^*).
$$

Each long temporal rectangle couples a near plane on one side to a far plane on the other. There is no far-to-far term. On the unit field the eigenvalues of $C$ are $p+4s\cos^2(k_a/2)$ per direction. In general $0\preceq J^*J\preceq4I$, with the upper endpoint attained. On any periodic line choose a nonzero traceless anti-Hermitian matrix commuting with its holonomy (diagonalize the holonomy), and transport it consistently around the line to obtain $SX=X$.

Take $s\le0$ and $a=p+4s>0$, $b=p$. Every eigenvalue $u$ of $C$ lies in $[a,b]$, and $a$ occurs. For $r=0$ the response has rank exactly $D$. For $r\ne0$ every two-dimensional block has singular values

$$
s_\pm(u)=\frac{\sqrt{u^2+4r^2}\pm u}{2}.
$$

All $D$ large singular values exceed every small one. The smallest attainable absolute operator-norm error using $D$ real coordinates is

$$
\delta=s_-(a),\qquad \delta(a+\delta)=r^2 .
$$

Indeed any rank-$D$ linear approximation has a null vector on the leading $D+1$ singular subspace. Even a continuous nonlinear encoder of $D$ reals identifies two antipodal unit inputs there by [Borsuk–Ulam](https://mtaylor.web.unc.edu/wp-content/uploads/sites/16915/2021/11/borsuk.pdf#page=1). A common decoder must err by at least $\delta$ on one of them. This bound is for a unit ball in the stated coordinates.

## Attainment with transverse shifts only

A dense singular-vector transform is unnecessary. For a polynomial $t$ send one tangent field $w=y_1+t(C)y_2$ and decode it as $(Cw,t(C)Cw)$. The error in the block at $u$ is

$$
E(u)=\begin{pmatrix}
0&r-u t(u)\\
r-u t(u)&-u t(u)^2
\end{pmatrix}.
$$

Testing $\delta I\pm E\succeq0$ gives exactly

$$
u\delta t^2+(r-u t)^2\le\delta^2.
$$

The left side is minimized at $t_*(u)=r/(u+\delta)$. Use the polynomial of degree at most $k$,

$$
t_k(u)=\frac{r}{a+\delta}
\left[1-\frac{u-a}{b+\delta}
\sum_{j=0}^{k-1}\left(\frac{b-u}{b+\delta}\right)^j\right].
$$

Its error relative to $t_*$ is $r(u-a)((b-u)/(b+\delta))^k/[(a+\delta)(u+\delta)]$. Completing the square shows that the target holds at $u=a$ and, for $u>a$, whenever

$$
u(u-a)\left(\frac{b-u}{b+\delta}\right)^{2k}\le r^2.
$$

This condition becomes uniform for some finite $k$ as $(b-a)/(b+\delta)<1$. It supplies a degree test from the action. No spectral sampling or fitted weights are required. The construction solves a norm criterion, without asserting that its degree minimizes runtime.

For tree-level Lüscher–Weisz, $a=4/3,b=5/3,r=-1/12$. With $k=1$ the left side is bounded by $4b(b-a)^3/[27(b+\delta)^2]$ using the maximum of $z(1-z)^2$ on $[0,1]$. This is less than $4/1215<1/144$. Thus a degree-one encoder achieves the optimum

$$
\delta=(\sqrt{65}-8)/12\simeq0.00519 .
$$

Dropping the far field and both off-diagonal couplings has error $|r|=1/12$, over sixteen times larger for the same transmitted dimension. The constant polynomial of this family fails at the upper endpoint on a unit field with even spatial sides. One application of $C$ has transverse range one. The decoder needs $Cw$ and then $t_1(C)$ on it. If the transverse plane is distributed, those operations can require their own exchanges.

## A bound away from the matched background

Use transported fields $B_j$ and let $\tau$ be the largest spectral norm of $B_{j+1,a}(x)-B_{j,a}(x)$ for intervening pairs. This equals the largest distance of the corresponding temporal plaquette from identity. Use $B_0$ for the reference $C$. For a real trace pairing with mismatch $P Q^\dagger$, the bilinear form on left variations changes in operator norm by at most $\|P Q^\dagger-I\|_2$, by Frobenius Cauchy–Schwarz. For two spatial links the product mismatch is at most $2\tau$. Also $\|J_j\|\le2$ and $\|J_1-J_0\|\le2\tau$ from the adjoint action.

Thus the near block changes by at most $(|p|+12|s|)\tau$, including $8|s|\tau$ from the mismatch and $4|s|\tau$ from the right derivative. Each off-diagonal block changes by at most $2|r|\tau$. Together the off-diagonal changes have norm at most their maximum. The same code built from $B_0$ has absolute error at most

$$
\delta+(|p|+12|s|+2|r|)\tau
$$

on the actual mixed **tangent** map. The coefficient is $17/6$ in the example. This bound can be too large to support any compression decision. The transmitting side must already know $B_0$ or pay to obtain it. The full link-force norm, including temporal-link variations, would additionally involve the two frame Jacobians.

The useful regime would require repeated responses on one background, a compatible error budget and enough exposed inter-slab time to pay for setup and transverse stencils. Compare against the best exact route and approximations consistent with the same physical target. Substituting a linearized response for the nonlinear endpoint, dropping a term in the action, or treating the absolute norm above as an error on an observable has no justification from this result.
