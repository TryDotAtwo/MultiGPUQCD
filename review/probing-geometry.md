# Periodic probing needs a check at the seam

**Result of the review.** On the nearest-neighbour site torus $64\times32^3$, the minimum modulus of the stated integer linear coloring rule for distance two is **16**. A construction with 16 even covers distance three. At distance three this is optimal among *all* colorings. The distance-two lower bound here is restricted to the linear rule. This calculation audits a guarantee which matters for estimating traces on a periodic lattice. It is not a claim of priority for a coloring or evidence that a particular program produced biased data.

## What is being compared?

[Papace et al., published version, §3.2, Eq. 16 and Table 1](https://onlinelibrary.wiley.com/doi/10.1002/pamm.70246), the corresponding [preprint, Eq. 15](https://arxiv.org/abs/2606.00394), and [Frommer et al., conference account, Eq. 15 and Table 1](https://arxiv.org/abs/2607.05157) give the rule

$$
 c(x)=\left(\sum_{j=1}^D \sigma_j x_j\right)\bmod q
$$

up to a constant offset, and list ten colors for distance two in four dimensions on the above torus. Use consecutive integer site coordinates $0,\ldots,L_j-1$ in each direction, periodic edges, and the papers' requirement that **every distinct pair at graph distance at most $d$** have different colors. Spin and color dilution are separate.

There is a two-site test independent of the multipliers. Keep all but a length-32 coordinate fixed. Positions 1 and 31 are two edges apart via 0. They differ by 30, hence have equal color modulo 10 for every integer multiplier. The issue persists on shifting the origin. A different seam treatment, a nonlinear relabeling of sites, or a graph without that periodic edge would require a different specification.

## A general criterion before choosing a geometry

Let $\delta_j=y_j-x_j$ be the **ordinary signed** difference of the chosen representatives. Define

$$
 h_L(\delta)=\sum_j\min(|\delta_j|,L_j-|\delta_j|).
$$

A multiplier coloring has the requested distance if and only if

$$
 \sum_j\sigma_j\delta_j\not\equiv0\pmod q
 \quad\text{for all}\quad |\delta_j|\le L_j-1,\quad 0<h_L(\delta)\le d .
$$

Every pair gives one such difference. Conversely each listed difference can be realized by choosing the two endpoints independently in each coordinate, starting at zero on the appropriate side. This proves both directions. There is no need to enumerate the volume or to form an inverse matrix. Checking only short unwrapped differences is sufficient when all $\sigma_jL_j$ vanish modulo $q$. Otherwise two representatives of the same short periodic step can have different color changes. Requiring divisibility in all cases would discard potentially legal choices.

For distance two and $L_j\ge5$ this simplifies further. Denote the sign class of residue $a$ modulo $q$ by $[a]=\{a,-a\}$. In direction $j$ form

$$
 S_j=\{[\sigma_j],[(L_j-1)\sigma_j]\}.
$$

The following conditions are necessary and sufficient.

1. Neither one-step residue is zero. Neither $2\sigma_j$ nor $(L_j-2)\sigma_j$ is zero modulo $q$.
2. The sets $S_j$ are disjoint for distinct axes.

The first condition checks a single moving coordinate. In a two-axis move of total distance two each coordinate takes a signed ordinary one-step or wrapped one-step value. The two contributions cancel precisely if the axes share a sign class. An offset of the color labels has no effect. The criterion applies globally across ranks. A process-local origin reset is a different coloring unless its offsets are consistent.

### Exact lower bound for the reported example

The closed one-neighbourhood of a vertex has nine sites at pairwise distance at most two, so at least nine colors are needed. The remaining exclusions follow from the criterion. Here “spatial” refers to any of the three length-32 axes.

| $q$ | Obstruction |
|---:|---|
| 9 | The length-64 wrap has difference 63, divisible by 9. |
| 10 | A spatial two-step wrap has difference 30. |
| 11 | Spatial multiplier 31 for the wrap equals $-2$ modulo 11. Each spatial axis consumes two distinct nonzero sign classes. Six are needed and only five exist. |
| 12 | The two-step test $30\sigma_j\ne0$ modulo 12 forces every spatial coefficient to be odd. The available classes are $[1],[3],[5]$. Multiplication by 31 interchanges $[1],[5]$ and fixes $[3]$. At most two spatial sets can be disjoint. |
| 13 | Multiplication by 31 equals multiplication by 5. There is no nonzero fixed sign class. The three spatial axes use all six classes, leaving none for time. |
| 14 | Multiplication by 31 equals multiplication by 3. A spatial singleton would need $2\sigma_j$ or $4\sigma_j$ zero, forcing 0 or 7, both forbidden. Neither a valid spatial coefficient nor its triple can occupy $[7]$. The three pairs exhaust $[1]$ through $[6]$. Time also cannot take 7 by the two-step test. |
| 15 | A spatial two-step wrap again has difference 30. |

For $q=16$, use coefficients $(1,3,5,7)$. All lengths are divisible by 16, so a step contributes the signed coefficient even when it wraps. One or three steps give an odd residue. Two steps on different axes have different sign classes, and twice any coefficient is nonzero. Opposite steps on the same axis return to the starting point. This proves validity through distance three and completes the distance-two minimum within the formula.

There is also a simple **unrestricted** distance-three lower bound. Take the union of the closed one-neighbourhoods of two adjacent sites. Every pair in the union is separated by at most three steps. There are $9+9-2=16$ sites, since these even tori have no triangles. More generally this gives $4D$ for a nearest-neighbour $D$-torus of lengths at least four. If all lengths are multiples of $4D$, choosing the $D$ odd coefficients $1,3,\ldots,2D-1$ modulo $4D$ gives the matching upper bound by the same sign and parity argument. This construction addresses distance three, without a claim that the best unrestricted distance-two coloring is the same.

### A smaller, nonlinear family from graph coloring

A size bound for an unrestricted distance-two coloring comes from a different community. For all lengths divisible by four, reduce each coordinate modulo four. This maps a torus edge to an edge of a product of four-cycles. A path of length at most two between distinct sites cannot become a closed walk under this reduction. Its nonzero integer net displacement has absolute coordinate sum at most two, and therefore cannot lie in $(4\mathbb Z)^D$. Now label each four-cycle successively by $00,01,11,10$. The product is the ordinary $2D$-dimensional binary cube. Composing **any** distance-two coloring of that cube with these two maps gives a distance-two coloring of the original torus. More generally a reduction to periods dividing the corresponding lengths and strictly larger than $d$ preserves all distinct pairs at distance at most $d$ in this sense.

For $D=4$ use the [13-coloring of the square of the 8-cube by Kokkala and Östergård, §4, pp. 10–11](https://arxiv.org/pdf/1607.01605#page=11). They give the classes by an orbit description in even length-nine words. Append one parity bit to the eight Gray bits to look up a class. Distances one or two become two, whereas two different members of the same class have distance at least four. Thus one 256-entry table suffices. The class sizes in the cited example are 16 and twelve copies of 20, so the diluted sources have unequal support sizes. A class label lookup can be evaluated locally with global low coordinate bits. This is a transfer of a published construction. No device timing is implied.

Consequently on the stated four-dimensional volume the **unrestricted** distance-two minimum lies in **[10,13]**. For the lower end, balls of radius one centered at vertices of one color are disjoint. With nine colors each color would need exactly $V/9$ sites to cover $V$ vertices in total. Here $9$ does not divide $V$. The 13-color upper bound already improves on the linear minimum of 16. Optimality of 13 on the small cube does not establish optimality on the large torus. For the three-dimensional $32^3$ time slice the same counting excludes seven colors, and coefficients $(1,2,3)$ modulo eight pass the distance-two test. The eight-color entry for this slice therefore has a separate justification.

For a sparse deterministic trace where distance two suffices, 13 classes may save three right-hand sides relative to the linear construction. For a dense inverse, a set of 16 eliminating **also** distance three can compensate in variance. At equal cost per class and with complete independent random groups, let $v_{13},v_{16}$ be the respective group variances at fixed gauge field. In the continuous sampling limit the 13-color option wins only if $13v_{13}<16v_{16}$. A batch-width limit, an already-computed hierarchy, or a gauge-variance floor changes the decision. Geometry generates alternatives, it does not rank them.

## Which conclusions about uncertainty survive?

A collision is not by itself a bias in a randomized trace estimate. With independent mean-zero unit-variance signs on the sites of each class and a sum over disjoint classes, the expectation is still the trace. The promised variance cancellation of **all** near pairs fails if two close sites share a class. For a deterministic trace of a sparse polynomial using one indicator per color, a collision on the support can instead create actual error. A sufficient certificate there is absence of same-color off-diagonals on the support, with any additional spin and color structure included. This distinction matters for the [hopping expansion discussed in Harris, §3](https://arxiv.org/abs/2605.00643).

### A direct comparison of the kernels of the estimators

For a fixed complex matrix $A$, take a real Rademacher vector $z$ and real deterministic probes $h_m$. Use the **same** $z$ across a group, with weights $b_m$, and put $K=\sum_m b_m h_m h_m^T$. The estimator is $z^T(A\circ K)z$. Directly expanding and averaging independent signs gives

$$
 E[\widehat t]=\sum_p A_{pp}K_{pp},\qquad
 E|\widehat t-E\widehat t|^2=
 \sum_{p<r}|A_{pr}+A_{rp}|^2 |K_{pr}|^2 .
$$

For complex independent fourth-root noise the off-diagonal variance instead sums $|A_{pr}K_{pr}|^2$ over ordered $p\ne r$. These identities are for one group. Average independent groups with their actual weights. Unequal sample counts or independently randomizing each dense column change the covariance.

* For disjoint indicators take $b_m=1$ to give unit diagonal. For $s$ unscaled dense Hadamard columns take $b_m=1/s$. For example, $A=I$ gives $s\,{\rm tr}(I)$ if the latter normalization is omitted. With the stated $\pm1$ convention, the displayed sums in published Eqs. 11 and 13 require that normalization or an equivalent scaling of the probes. This is an algebraic check of the displayed formulas, not an inference about software.
* [Stathopoulos, Laeuchli and Orginos](https://arxiv.org/abs/1302.4018) use nested distance colorings and ordered probes to reuse earlier work. Cancellation by a completed set of dense Hadamard columns need not persist for an incomplete extension. If the old off-diagonal sum is zero, adding a single dense $\pm1$ column changes it to $\pm1$ before normalization. In particular an odd number of such columns cannot have a vanishing pairwise row dot product. This disagrees with retaining zero everywhere in Range 1 of the published Eq. 26 for a general partial set. A construction with sparse supports would need different hypotheses.
* The journal version makes **tail domination** explicit in Lemma 3.2, Eqs. 21–24 and Remark 3.3. This matters when interpreting the [preprint's argument](https://arxiv.org/pdf/2606.00394#page=7). For actual normalized kernels, a valid new coloring removes all terms up to its distance. Thus the old variance on that range is a nonnegative gain, including any old short-distance terms revived by partial extension. Compare it to the net additional tail variance of the new kernel. If the former exceeds the latter, the new variance is smaller. That conditional conclusion does not need Range 1 to vanish. A same-color pair alone need not give strict improvement if its symmetrized matrix element vanishes, or if tail loss offsets the gain.
* An upper envelope for inverse entries does not imply a positive lower bound for every symmetrized pair. Even with a two-sided envelope, shell counts in the tail bound matter. On the infinite grid the exact count at radius $\ell\ge1$ is
$$
 N_D(\ell)=\sum_{j=1}^{\min(D,\ell)} 2^j {D\choose j}{\ell-1\choose j-1}.
$$
Choose the nonzero axes, their signs, and a composition of $\ell$. This upper-bounds torus shells by taking one minimal representative per point. For $D=4$ it is $(8\ell^3+16\ell)/3$. The leading term $2^D\ell^{D-1}/(D-1)!$ alone used as a bound in Remark 3.3 is too small, already at radius one. For a finite torus the exact shell counts are the coefficients of
$$
 \prod_j\left(1+2\sum_{k=1}^{\lfloor(L_j-1)/2\rfloor}x^k+
 \mathbf 1_{2\mid L_j} x^{L_j/2}\right),
$$
where the last monomial is included only for even $L_j$. With $|A_{pr}+A_{rp}|\le2C e^{-m\ell}$, $N$ sites, unit indicator masks and those finite shell counts $a_\ell$, an upper bound on the new variance beyond $d$ is $2C^2N\sum_{\ell>d}a_\ell e^{-2m\ell}$. This is a conditional bound, not a measured decay model for all QCD operators.

## What to reuse on several GPUs

A legal formula based on global site coordinates can be evaluated independently on each rank. Layout, parity packing and reorderings must retain the original coordinates. If masks are constructed on smaller repeated tiles, check the seams of both the tile and the physical volume. A one-link Wilson graph, a Naik path, a displaced loop and a squared or preconditioned operator have different support. For a periodic translation-invariant stencil a useful generalization is to take the reachable offsets of up to $d$ steps in the **actual** stencil and test the ordinary coordinate differences representing those offsets, including wraps. For boundaries or gauge-dependent sparsity use the actual graph or a proven supergraph.

Distance is a support guarantee. A hardware choice also depends on the cost of a complete useful probe set, stochastic replicates, existing solves reusable through nesting, and the variance left after deflation or a split. The numerical comparisons in these papers remain evidence on their tested observables. Neither the table issue nor a proof about normalized masks determines what code ran or invalidates a measured result by itself.
