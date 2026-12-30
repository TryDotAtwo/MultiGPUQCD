# From 4,000 eigenpairs to a distributed current correlator

[Review](README.md) · [Low modes and correction](corrected-measurements.md) · [BMW HVP](bmw-hvp.md) · [Distillation fields](distillation.md) · [Selected propagators](qlat-hvp.md)

**For the one-hop spatial current, complete staggered pairs permit a single complex $n\times n$ matrix per time and direction in place of a general complex $2n\times2n$ matrix.** The representation survives real spatial sampling of whole current insertions. It does not certify the stochastic product of two sampled insertions. The arithmetic below is a derivation from the stated measurement, separate from the timing claims of the authors.

## What was actually measured?

The observable is the light-quark **connected** HVP contribution to the muon anomaly. LL, HL (including its reverse ordering where indicated) and HH refer to the spectral parts of the two valence propagators. Do not compare their sum directly to a total including strange, charm, disconnected and isospin corrections.

* [Aubin et al., Eqs. 32–33 and discussion of Fig. 2](https://arxiv.org/pdf/1905.09307#page=12) use paired modes of a staggered valence operator **without the Naik term** and the corresponding point-split current. Memory and compute constrained the $96^3$ calculation to $2\times2000$ modes compared with $2\times3000$ on the coarser ensembles. They saw a reduced noise benefit despite the size of the low contribution appearing mostly saturated. A large mean fraction is not the variance fraction. [Their follow-up, Table 1](https://arxiv.org/pdf/2204.12256#page=6) uses 8,000 modes, including on $96^3\times192$.
* [Moningi et al., LATTICE2024, §§4–5](https://arxiv.org/pdf/2602.24200#page=5) separate HL from HH. At every source time they replace the sum of inversions over $2N_\mathrm{low}$ modes by random linear combinations with matching conjugate weights at the sink. Unit covariance of the weights kills the cross terms in expectation. On $64^3\times96$, 31 configurations in each component, they report a 6.78% improvement in total error for one hit and 23.7% for ten hits in the 2.3–3.3 fm window. The demonstration of LL sparsening in Fig. 4 uses **one** $64^3$ configuration and 800 modes.
* [The same report, §5.1](https://arxiv.org/pdf/2602.24200#page=7) explicitly says the preliminary $144^3\times288$ results used the new HL but **had not yet** sparsened LL. The table gives 6, 13, 17 configurations for LL, HL and HH. One hit on all 288 slices replaced a formal $288\times8000=2{,}304{,}000$ HL sources by 288, with stochastic error. HH used $4^3$ point sources on eight slices, i.e. 512. The full deterministic source count is a reference, not a benchmark known to have been run.
* [Moningi et al., LATTICE2025, §§3–5](https://arxiv.org/pdf/2602.24190#page=3) explicitly include sparsened LL, with $s=4$ on six 144c configurations in the Fig. 1 comparison and $s=2$ on 24 48I configurations. The 144c production table now gives **20, 22, 27** configurations, $m_\pi=134.5$ MeV, $a=0.04262$ fm, 4,000 preconditioned and 8,000 full modes. One HL hit was feasible there. The 27% quoted improvement for ten hits refers to **64c and 2.4–3.2 fm**. The interval differs from the earlier 23.7% comparison. The cited multigrid or learned HL predictors in §7 are future possibilities in that paper.
* [Tables 2–3, Eqs. 7–10](https://arxiv.org/pdf/2602.24190#page=5) give the raw 144c value $658.4(15.3)(4.7)$ and continuum results $661(10)$ with NNLO staggered chiral corrections and $652(10)$ with the chiral vector model, all in $10^{-10}$. The earlier values quoted there were $646(14)$ and $638(14)$. The factor 1.4 in total uncertainty includes adding a finer spacing to a multi-ensemble fit. It does not isolate the effect of skipping sites. Table 2 distinguishes 48I and 48II, with the latter identified as CalLat in a footnote.

The two proceedings have nearby 2026 arXiv identifiers in the opposite order to the conference sequence. They are updates within a research program. The quoted counts do not establish how the configuration sets overlap. For three component means the covariance of a pair includes their shared gauge samples and any shared noise. With independent configurations and paired covariance $\sigma_{ab}$ on the overlap alone it is $N_{ab}\sigma_{ab}/(N_aN_b)$. The three marginal counts cannot recover $N_{ab}$ or the sign of that covariance.

## A phase difference that disappears from LL

Order paired eigenvectors by $v_n,\varepsilon v_n$ where $\varepsilon(x)=(-1)^{\sum x_\nu}$. The anti-Hermitian hopping operator anticommutes with $\varepsilon$. This requires a bipartite lattice and an opposite-parity hopping term. For the forward matrix element from site $x$ to $x+\hat\mu$, using stored **positive representatives** with parity bits $r,s$ on bra and ket, the factor is
$$
\varepsilon(x)^r\varepsilon(x+\hat\mu)^s=(-1)^{(r+s)|x|+s},\qquad |x|=\sum_\nu x_\nu .
$$
It agrees with [Aubin et al., Eq. 32](https://arxiv.org/pdf/1905.09307#page=12). If the actual signed eigenvectors are used in the overlaps, the factors are already present, as allowed by [the earlier proceedings, Eq. 12](https://arxiv.org/pdf/2602.24200#page=4).

[The later proceedings, immediately before Eq. 5](https://arxiv.org/html/2602.24190v1) print $(m+n)(x+m)$ in the exponent. Under the interleaved representative convention, this would differ by $rs$ modulo two. Only the negative–negative block changes sign. In a product of entries $ij$ and $ji$ in Eq. 5 this extra **real symmetric** sign occurs twice, including for adjoints, and cancels exactly. A comparison of LL scalars cannot resolve that convention. Comparing the single forward element for two negative partners does. There is no inference here about the sign in the authors' code.

## Compress before communicating

Let $J_t$ be the Hermitian spatial current matrix on a time slice, including both orientations of every retained link with the same real weight. Strip any overall convention-dependent imaginary factor and keep it separately in the correlator. Let $V$ contain $n$ orthonormal positive representatives. The matrix in paired order $[V,\varepsilon V]$ (all positive first) is
$$
\mathcal J_t=
\begin{pmatrix}
H_t & K_t\\ -K_t&-H_t
\end{pmatrix},\qquad
H_t=V^\dagger J_t V,\quad K_t=V^\dagger J_t\varepsilon V.
$$
Indeed $\{J_t,\varepsilon\}=0$ site by site, $H_t^\dagger=H_t$ and $K_t^\dagger=-K_t$. Thus the single matrix
$$
B_t=H_t+K_t=2V^\dagger J_t P_{\rm even}V
$$
suffices. Its Hermitian and anti-Hermitian parts recover $H_t,K_t$ exactly. In parity rather than sign basis this is the off-diagonal block and the opposite block is its adjoint. No extra current insertions are required. A real mask can vary arbitrarily with site and time while preserving the identities. If the two orientations have unrelated masks, or an incomplete pair is retained, the corresponding reconstruction requires separate terms.

For example let $W=\mathrm{diag}(w_i,w_i^*)$ in grouped order, $w_i=(m+i\lambda_i)^{-1}=a_i-i b_i$ for positive eigenvalue magnitudes. The unnormalized trace $\mathrm{Tr}(W\mathcal J_tW\mathcal J_u)$ is
$$
2\sum_{ij}\big[(a_i a_j-b_i b_j)H_{t,ij}H^*_{u,ij}
+(a_i a_j+b_i b_j)K_{t,ij}K^*_{u,ij}\big].
$$
Expand the four sign blocks and use their adjoint relations. Overall charge, taste, current convention, Wick sign and volume normalizations are external. The first coefficient need not be positive. Norms of the two blocks alone are insufficient.

This representation uses $2n^2$ reals, one quarter of a general full complex matrix or one half of a Hermitian packed matrix. It is dimensionally exact for arbitrary Hermitian matrices anticommuting with the partner swap, since any complex $B$ gives one. This dimension is not a lower bound for a special spectrum, spatial rank deficiency or a single scalar contraction. Handle zero modes, unpaired modes and residual mixing separately. If computed vectors are only approximate, defining their partners algebraically preserves that relation, but the projected approximation and complement must still satisfy the measurement's correction identity.

## What fits on a rank?

For $144^3\times288$, $n=4000$ and three spatial currents, storing all times gives the following **aggregate logical payloads** at 8 bytes per complex entry. They are examples of storage choices, not a reconstruction of the reported hardware.

| Object | Complex entries | Bytes |
|---|---:|---:|
| Three full $8000^2$ matrices per time | $3\cdot288\cdot8000^2$ | 442,368,000,000 |
| Three $B$ matrices per time | $3\cdot288\cdot4000^2$ | 110,592,000,000 |
| $4000$ three-color full-site representatives | $3\cdot4000\cdot144^3\cdot288$ | 82,556,485,632,000 |
| Same representatives at $s=4$ anchor sites only | preceding count divided by 64 | 1,289,945,088,000 |
| Anchor and required forward neighbors, shared across directions | preceding count multiplied by $20/8$ | 3,224,862,720,000 |

The last two rows assume regular, periodically repeated spatial $2^3$ blocks, one kept in every $s^3$ blocks, all times, exactly the one-link point-split geometry in Eq. 4. Eight anchors need four additional sites on each of three positive faces. For $s\ge2$ the resulting 20-site sets are disjoint across retained blocks. A single raw gather of all needed endpoints therefore has ratio $20/(8s^3)$ to full storage. The factor 64 counts starts. Computing transported vectors before discarding sites, streaming, recomputing, storing only one parity, or bringing neighbors in through halos changes which copies are live. A three-link current has different support.

One possible distributed schedule forms local $B$ tiles at the owners of selected links, reduces spatial contributions to the **owners of mode pairs** and brings together both $ij$ and $ji$ across all required times at those owners. They can then form the trace locally and reduce time bins. For a translation average with periodic time and fixed weights per separation, the inner sums over origin time are circular cross-correlations, permitting direct sums or temporal FFTs. Multiplication of two unreduced same-rank fields would lose cross-rank products. A time split, small local row rank, reuse of current matrices for many masses, insertion smearing, memory peaks and network topology can all change whether moving endpoints or projected tiles is cheaper. No specific GPU participation or measured speedup follows from these byte counts.
