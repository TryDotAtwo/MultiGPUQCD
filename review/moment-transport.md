# How many fields must travel for a high moment?

[Review index](README.md) · [Two operator definitions](moment-order.md) · [Linear cut model](halo-rank.md) · [Physical costs](mellin.md)

The input is a forward and a sequential field at one flow time. The outputs are insertion-time series for the symmetric traceless temporal moments through rank $n$. The derivative order is $n-1$. We want to reuse the **sum** of contributions which have the same future coefficients, preserving every ordered product of gauge links. We first consider Eqs. 22–26 in [Francis et al.](https://arxiv.org/pdf/2510.26738v1#page=7) in lattice units with the symmetric tensor of the [previous note](moment-order.md). A separate construction at the end treats derivatives acting on the two fields. Nothing here requires an approximation to a low numerical rank.

## From strings to coefficients

The original depth-first strategy can retain just a path of intermediate fields and its pending branches. After spatial differences have been combined by linearity, each index word has $2^h$ temporal sign choices, with $h$ the number of temporal **derivatives**. Projecting spatial multiplicities to even parity as before, the total number of signed words to feed separate traces is

$$
 W_n=\frac18\sum_{s=3,1,-1,-3} \binom3{(3-s)/2}(1+s)(2+s)^{n-1}
 =\frac{4\cdot5^{n-1}+6\cdot3^{n-1}-2(-1)^{n-1}}8 .
$$

The gamma slot has a single temporal choice and the others have two. This gives 5, 19, 83, 373 and 1,745 for ranks 2 through 6. These are expansion counts, with no assumption of one kernel launch per word.

A first improvement is to sum right-to-left over all words with the same counts of the three spatial labels and two oriented temporal labels. For each admissible last update, apply that label's transport to the sum for the counts with one occurrence removed. Each word has one last update. Summing these choices reproduces every ordering once even if no two matrices commute. A dense table has $\binom{k+4}4$ fields at depth $k$. This is already polynomial, but the number of labels still overstates how much information the trace can see.

## A smaller exact recurrence

Let $d\mu$ be normalized area measure on the unit two-sphere, use real spherical harmonics, and set $v=(i\omega,1)$, where $i$ here is the imaginary unit. As derived [from the harmonic tensor](moment-order.md), sphere integration is exactly the desired contraction of indices. Let $T_\mu^\pm$ be gauge-covariant nearest-neighbour transports with no sign included, $A_j=(T_j^+-T_j^-)/2$ and $z$ a formal Laurent variable acting on **finished correlators** as a time shift. Start with $F_0=S$, the forward field, and update

$$
 F_{k+1}=\Pi_{k+1}\left[
 i\sum_{j=1}^3\omega_j A_j F_k+
 \frac{1+z^{-1}}4T_4^+F_k-\frac{1+z}4T_4^-F_k\right].
$$

Here $\Pi_k$ retains angular degrees $\ell\le L_k=\min(k,n-k)$. Multiplying by $\omega_j$ sends degree $\ell$ to $\ell-1,\ell+1$ only, by the harmonic decomposition of a coordinate times a homogeneous harmonic polynomial. Temporal hops preserve degree. A term above $n-k$ cannot reach a scalar with the remaining derivatives and one gamma slot, even for the highest target. Lower ranks impose a stronger bound at their output. The dropped terms therefore affect none of the requested traces. To emit rank $k+1$, integrate $\gamma(v)F_k$ against $d\mu$, contract with the common left row (including $\gamma_5$), sum over space, then apply the Laurent shifts. Only degrees zero and one enter this emission. Do not pass the insertion shifts through a time-dependent link.

No angular quadrature is necessary. Keep the coefficients of harmonics and Laurent polynomials. A sparse multiplication rule on these coefficients, independent of the sites, couples ordinary transport stencils acting on the fields. All intermediate tensors in the calculation below are exact algebraic spans over the complex numbers. Rounding, summation order and the conditioning of the chosen basis remain implementation concerns.

### Exact dimension at depth $k$

For degree $\ell$, write $d=k-\ell$. The allowed numbers of time hops are $h=d,d-2,\ldots\ge0$. Products of the other $k-h$ spatial coordinates span the degree-$\ell$ harmonics since extra pairs may be supplied as $\omega\cdot\omega=1$. An arbitrary harmonic of that degree can be isolated by linear combinations. For $h$ time hops the time factors span

$$
 V_h=(1+z)^h\operatorname{span}\{1,z^{-1},\ldots,z^{-h}\}.
$$

Scalars and orientation signs do not change the span. Put $S_d=V_d+V_{d-2}+\cdots$. Then

$$
 r_0=\dim S_0=1,\qquad r_d=\dim S_d=2d\quad(d>0).
$$

**Proof.** All polynomials have support in $[-d,d]$. For odd $d$ they vanish at $-1$, and for even positive $d$ their derivative vanishes there. These describe one constraint in either case. Equality is immediate for $d=1,2$. For $d\ge3$, the subspace of $V_d$ supported on $[-d+2,d-2]$ consists of multiples of $(1+z)^d$ in that support, of dimension $d-3$ after clearing negative powers. It meets the value or derivative constraint for $S_{d-2}$ automatically, so by induction it is exactly the intersection. Adding dimensions gives $(d+1)+2(d-2)-(d-3)=2d$. This also gives a simple coordinate representation by eliminating a coefficient with nonzero weight in the constraint.

It follows that the width is

$$
 D_k=\sum_{\ell=0}^{L_k}(2\ell+1)r_{k-\ell}.
$$

This is an exact **linear word coefficient rank**. To specify the lower bound precisely, form a matrix with columns indexed by length-$k$ words already applied and rows by remaining words, gamma slot and output time exponent. Entries are the coefficients of the fully expanded answer for the highest rank. Treat the five input transport letters as formal, keeping distinct strings even when a particular gauge field makes them equal. The recurrence factors this matrix through $D_k$ coordinates. Conversely each harmonic coefficient of degree $\ell\le L_k$ can be isolated in the future by taking a linear combination of $\ell$ spatial slots forming its dual harmonic and filling the other $n-k-\ell$ slots with temporal choices. The gamma slot can be spatial or temporal as required. The resulting common nonzero Laurent factor cannot annihilate a nonzero coefficient polynomial. Every retained channel is thus observable and the spanning argument above makes it reachable. This proves equality. Independent shifts are understood formally or on a periodic series of length greater than $2(n-1)$, sufficient to avoid aliasing the output exponents.

This is the unfolding-rank principle of [tensor trains](https://epubs.siam.org/doi/10.1137/090752286) applied to the coefficient tensor. It does not bound all ways of computing the physical correlator. Gauge identities, immediate backtracking, a special input, a restricted time projection, extra passes, recomputation or simultaneous processing from the other end can change the problem.

## How much of a layer crosses a face?

Fix one step $k\to k+1$ on a rectangular partition with separate neighbours, unitary links and a single ordinary oriented flat face. The receiver needs the new coefficients before subsequent steps. Count in units of one complex field payload per face site (all colour, spin and source components being processed). The transfer is the coefficient map of **that direction** tensored with invertible colour transport and identity on the remaining indices. The rank is sufficient by packing independent combinations on the sender and expanding on the receiver. It is necessary for exact linear communication of arbitrary current coefficients when this is the only copy on that side. These assumptions exclude pre-replication, joint coding across steps and final contraction on the sender.

For $2k<n$ every current coefficient can pass. The temporal multiplier is nonzero and multiplication by one spatial coordinate is injective on polynomials restricted to the sphere. There is no loss to the next projection. Each face rank is $D_k$.

For $2k\ge n$ let $L=n-k$ and $u=k-L$. The next step retains degrees through $L-1$. The ranks for one oriented temporal and one oriented spatial direction are respectively

$$
 R_t=D_k-(2L+1)r_u,\qquad
 R_s=D_k-(L+1)r_u-Lr_{u+1}.
$$

For time, only the degree $L$ sector is annihilated. For space rotate the harmonic coordinates so the face normal is the polar axis. Multiplication by $\cos\theta$ couples only adjacent $\ell$ at fixed azimuthal index $m_z$, with nonzero weights for every allowed transition. Put $a=|m_z|$. For a null vector the output at $a$ requires the input at $a+1$ to vanish if present. Subsequent rows through $L-1$ force inputs of parity opposite to $a$ to vanish and the others to be proportional to one polynomial. This includes $a=L$ with no rows. The polynomial spaces of the surviving parity are nested, $S_{d-2}\subset S_d$, so that polynomial ranges over the smallest one, at the largest allowed input degree of that parity. There are $L+1$ azimuthal indices ending at $L$ and $L$ ending at $L-1$. This gives exactly the subtracted terms. Implementations can obtain the factors from the small coefficient matrices without rotating site data.

For $n=6$ the counts per depth are as follows. The last row emits an answer with no further derivative.

| $k$ | Dense multiset width | $D_k$ | Send per spatial face | Send per time face |
|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 1 | 1 |
| 1 | 5 | 5 | 5 | 5 |
| 2 | 15 | 15 | 15 | 15 |
| 3 | 35 | 35 | 25 | 28 |
| 4 | 70 | 46 | 22 | 26 |
| 5 | 126 | 34 | — | — |

With a fixed partition this sums to 68 field payloads per spatial face site or 75 per time face site over all five layers. Sending every active coefficient once per step would give 102. Multiply by the corresponding face areas and bytes per site, with both signs for split directions. These are field exchanges only. Contributions to the same time series can be reduced together by linearity. The shifted output still needs time-boundary data if it remains distributed. The links, packing traffic, network path, time reductions and local cost of changing basis matter. A lower rank can lose to a direct send when packing dominates or an exchange is hidden.

## Separate-field derivatives and storage

For the other ordering $Q_m$ in the [derivation](moment-order.md), leave the left derivatives on the left field. At every depth propagate the harmonic coefficients of each field with its own directional difference. Insert the minus sign for each left derivative and use the factors $2^{-m}\binom mj$ for $j$ left and $m-j$ right. Average their product with the gamma slot. Form the left polynomial as a row linear in $v$, or conjugate $v$ before applying a column representation whose result is adjointed. Otherwise conjugation changes spatial signs. Gamma time couples equal degrees, and spatial gamma couples adjacent degrees. One can therefore accumulate these pairings without a dense matrix of all pairs.

Here no Laurent variable is needed. The same angular proof gives width $(L_k+1)^2$ on each side, or 1, 4, 9, 16, 9, 4 at rank six. In the face calculation replace every $r$ by 1, giving 1, 4, 9, 9, 4 per oriented face on **each** side. These counts apply to producing the layers. A forward layer can be reused across sequential fields, but one may need to retain or regenerate earlier layers of the other side to emit all pairings. This construction evaluates a different finite-spacing ordering unless equivalence is established. The face counts are not interchangeable measurements of speed.

**Capacity is decisive.** At the $96\times48^3$ size in [Table I](https://arxiv.org/pdf/2510.26738v1#page=5), one dense $12\times12$ complex single-precision field would take $96\cdot48^3\cdot144\cdot8$ bytes, about 11.39 GiB globally. Retaining the two adjacent independent-shift layers of sizes 35 and 46 in full would require about 923 GiB just for those coefficients. One source column at a time divides that part by twelve if the trace and input representation permit streaming. The choice of precision here illustrates capacity only. This is not a reconstruction of the production allocation. An implementation should cost the maximum per rank after ownership, scratch, halos, forward and sequential fields, links and live flow state. A depth-first traversal, recomputation of selected layers, batching columns, sparse polynomial propagation and split execution have very different peaks. Keep the ordinary ordered evaluation available. Only time at the same measured error, including solves, flow, contraction, exchange and output, could decide among the admissible schedules.
