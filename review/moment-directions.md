# A streamed alternative for the symmetric pion moment

[Review](README.md) · [Physics and datasets](mellin.md) · [Order of the operators](moment-order.md) · [Linear ranks and face payloads](moment-transport.md) · [OpenLat](stabilized-wilson.md)

**Question.** What if the lowest-width simultaneous recurrence is too large for available device memory? For the temporal symmetric traceless combination through rank six, a sequence of 26 independent directional contractions suffices. Each can stream through the lattice. This trades extra transport for smaller live state or more coarse-grained parallelism. It is an alternative derivation, without a performance or novelty claim.

## Exact angular average

Use the [normalized trace projection](moment-order.md) in four Euclidean dimensions, $v=(i\omega,1)$ with $\omega\in S^2$. Contract the gamma and all $n-1$ derivative indices with the **same** $v$. The polynomial $P_n(x)=\mathbb E_\omega[(v\cdot x)^n]$ is traceless since $v\cdot v=0$, invariant under spatial rotations and normalized by $P_n(e_4)=1$. Indeed the coefficient of $x_4^{n-2j}|\mathbf x|^{2j}$ is $(-1)^j\binom{n}{2j}/(2j+1)$. Only the scalar coefficients commute. Expanding the directional operator generates every ordered link product in its original order.

For the ranks used in [Francis et al., Table II](https://arxiv.org/html/2510.26738v1#S4.T2) the following normalized rule integrates the required polynomials exactly.

| Orbit under signs and permutations | Number | Weight per point |
|---|---:|---:|
| $(1,0,0)$ | 6 | $1/21$ |
| $(1,1,0)/\sqrt2$ | 12 | $4/105$ |
| $(1,1,1)/\sqrt3$ | 8 | $9/280$ |

This is the 26-point degree-seven spherical quadrature in the [Lebedev family](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.lebedev_rule.html). The weights here sum to one. To derive them, reflection cancels every odd coordinate power. For even monomials of total degree six only $\omega_x^6,\omega_x^4\omega_y^2,\omega_x^2\omega_y^2\omega_z^2$ remain up to permutation. Their sphere averages are $1/7,1/35,1/105$ by the uniform axial marginal and $\sum_i\omega_i^2=1$. The mixed three-axis moment fixes the corner weight first, the two-axis moment fixes the edge weight, then the first fixes the axis weight. Lower even degrees follow by multiplication by powers of $\sum_i\omega_i^2$. There is no Monte Carlo error. Nothing requires rotational invariance of an individual gauge configuration or equality of measurements on distinct spatial axes.

For larger target ranks a constructive general option uses $n+1$ equally spaced azimuths and $\lceil(n+1)/2\rceil$ Gauss–Legendre nodes for the polar cosine. Nonzero azimuthal frequencies through $n$ average to zero. The remaining polynomial has degree at most $n$. This product rule grows quadratically and gives 28 rather than 26 points at rank six. Other dimensions, target tensors or extra angular dependence require their own exact degree.

## One-sided shifted paths

Use lattice units. Let $z$ advance the final insertion-time series by one. In the notation of [the ordered calculation](moment-order.md), apply

$$
D_v(z)=i\sum_{j=1}^3\omega_j(T_j^+-T_j^-)/2+
\big[(1+z^{-1})T_4^+-(1+z)T_4^-\big]/4
$$

to the forward propagator. At depth $k$ store the Laurent coefficients $F_{k,p}$ of $D_v(z)^k S$ for $-k\le p\le k$. Each step only couples orders $p,p-1,p+1$ and nearest neighbours. Contract each output coefficient with the sequential field and $\gamma(v)$, retaining any common $\gamma_5$ and prefactors of the observable. Spatially sum, shift the resulting scalar series by $p$, then add with the indicated angular weight. Time shifts act on completed contractions, never on a gauge link alone. The same intermediate sequence supplies all ranks through six.

A dense two-buffer version needs at most $9+11=20$ lattice fields for the last update in one direction. Fusing the last contraction removes the need to store its 11 output fields. The [harmonic recurrence](moment-transport.md) in a direct two-layer realization peaks at $35+46=81$ fields. This comparison counts recurrence state only, before input, links, halo, flow, kernel scratch and output. It does not prove a lower bound on storage with fusion or recomputation.

### Why the smaller state can move more data

For the simple unfused streamed schedule the five input widths are $1,3,5,7,9$, summing to 25. Each temporal face participates for every angular point. A fixed spatial axis participates at two axial, eight edge and eight corner points. With independently executed directions, sending every active input Laurent coefficient once per step therefore gives the following **field-equivalents per oriented face site**, excluding link payloads, latency and final scalar reductions.

| Schedule through rank six | Spatial face | Temporal face |
|---|---:|---:|
| Simultaneous harmonic recurrence with the face compression derived [here](moment-transport.md) | 68 | 75 |
| Streamed directional channels, independent exchanges | $18\cdot25=450$ | $26\cdot25=650$ |
| Same, retaining common first input halo across directions | $1+18\cdot24=433$ | $1+26\cdot24=625$ |

The common input can be shared only where ownership and storage permit. Assigning complete angular channels to separate devices can eliminate **these** inter-rank faces if each field then fits locally. It can also duplicate initial fields and flow work. Moving fewer bytes is only valuable where it changes exposed time, resource feasibility or energy.

A second accounting unit is the number of directional spin-color contractions per insertion-time sample. The independent shifts of [Eqs. (22)–(26)](https://arxiv.org/html/2510.26738v1#S4.E22) give $2^{n_4}$ for a word with $n_4$ temporal derivatives. For the full traceless tensor, require even multiplicity of every spatial index among **all** indices. Projecting onto these parities by sign averaging gives

$$
N_n=\frac18\sum_{\epsilon_j=\pm1}
(1+\textstyle\sum_j\epsilon_j)(2+\textstyle\sum_j\epsilon_j)^{n-1}
=\frac{4\cdot5^{n-1}+6\cdot3^{n-1}-2(-1)^{n-1}}8 .
$$

The gamma slot carries unit temporal weight, explaining the first factor. This yields 5, 19, 83, 373 and 1,745 for ranks two through six. It assumes the symmetric index set consistent with the stated 544 rank-six words. The explicit angular/Laurent version uses $26\sum_{k=1}^5(2k+1)=910$ directional contractions across those ranks, compared with 2,225 in the word count. A directional gamma combination can itself require several operations. Reusing intermediates, projecting spin and summing before contraction alter actual work. In particular the count gives no wall-time ratio.

## Relation to a real displacement primitive

For unit length, [Chroma's displacement](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/smear/displace.cc#L52-L72) implements $T^+,T^-$. The [leftRightNablaT helper](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/smear/displace.cc#L394-L413) forms
$(1+e^{-ip})T^--(1+e^{ip})T^+$ with $p=2\pi m/L$. Multiplying by $-1/4$ gives the time expression above at $z=e^{-ip}$, and the spatial difference at $p=0$. [The path overload](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/meas/smear/displace.cc#L456-L487) visits positive one-based directions from first to last, replacing the intermediate field each time. A two-entry path therefore applies the second operator on the left of the first. That matters for a prescribed word. The complete symmetric sum is invariant under reversing the list **of all words**.

The helper acts on one field. It illustrates a Fourier evaluation of the independently shifted convention. The [published paper](https://doi.org/10.1103/vw4v-nyvw) and [preprint acknowledgments](https://arxiv.org/pdf/2510.26738#page=23) do not identify this helper as the production implementation. The equation and table references for the derivation are specifically to the accessible v1 text.

## Derivatives on separate legs

If the definition instead expands the two field derivatives before shifting, keep the legs distinct as in [the order analysis](moment-order.md). For each $v$ build powers of the left and right covariant derivatives up to the required depth. At degree $k$ combine the $k+1$ pairs with weights $2^{-k}(-1)^j\binom{k}{j}$ for $j$ left actions. Apply the same angular rule. A daggered implementation must conjugate directional coefficients when forming the field **before** taking its adjoint. The rule does not permit replacing the left–right expansion by the one-sided polynomial if the shifted and unshifted transports fail to commute.

Through rank six that direct route uses $26\sum_{k=1}^5(k+1)=520$ pair contractions before other reuse. It answers a different operator question. No timing comparison between those two definitions can authorize exchanging them. In either case cancellation among directions, small ratios at high order, statistical covariance, continuum extrapolation and short-flow matching constrain usable precision.
