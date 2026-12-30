# Two magnetic insertions on one winding loop

[Review](README.md) · [Production setting](simulate-production.md) · [Ordered products](polyakov.md) · [Distributed transforms](temporal-fft.md)

[Altenkort et al., Eqs. (1)–(3)](https://scoap3-prod-backend.s3.cern.ch/media/files/86147/10.1103/PhysRevD.109.114505.pdf#page=2) define the Euclidean magnetic correlator along a fundamental Wilson line at fixed spatial position. The normalization uses the **ensemble mean** traced Polyakov line. Retain numerator and denominator on each configuration and their covariance. Taking the mean of individual ratios changes the estimator.

Below is an algebraic derivation for the **clover** path in the linked source. It keeps the complex trace, temporal winding, all time origins and all separations. It gives alternatives of different arithmetic depth and workspace. No run or priority claim is implied.

## Work that is repeated

Write $T=N_\tau$, $m=\lfloor T/2\rfloor$, $U_i$ for a temporal link and $B_i$ for a site-based clover insertion in one plane. The [initializer](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.cpp#L51-L66) multiplies the $T-1$ links starting at $i+1$ for every origin $i$. For separations $d=1,\ldots,m$, the [kernel](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.cpp#L212-L250) starts over from the first insertion, walks $d$ links, inserts the second field and closes the loop with a saved complementary product. Three spatial planes are summed and the result divided by nine. The complement for the next separation is obtained by left multiplying by $U_{i+d}^\dagger$. This identity uses unitarity. [The dimensions](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.h#L36-L46) and [the host loop](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.cpp#L254-L278) show a full SU(3) matrix per local four-site for that product, a reduction per separation and normalization by the global four-volume.

The explicit forward traversal does $3\sum_{d=1}^m d=3m(m+1)/2$ link multiplications per four-site, or **513** at $T=36$. This excludes clover construction, closure, initializing and shortening the complement. The asymptotic cost of forward traversals is cubic in $T$ per spatial line.

A direct alternative carries the forward product as well. Start with the identity, append one link per separation, and use the same transporter for all three planes. At $T=36$ that takes 18 forward extensions per origin. It adds state and changes multiplication order. One can replace the initial $T-1$ loop at each origin by prefix and suffix products along the line. A multi-separation reduction can save latency even if the arithmetic is left unchanged. Compare these inexpensive options before attributing an advantage to a Fourier transform.

## An ordered correlation without a gauge choice in the ensemble

Set $P_0=I$, $P_j=U_0\cdots U_{j-1}$, $H=P_T$ and $A_j=P_j B_j P_j^{-1}$. Each $A_j$ and $H$ transforms by the same conjugation at the base site. For $i<j$ the two path segments are $P_i^{-1}P_j$ and $P_j^{-1}HP_i$. By trace cyclicity the contribution is $\mathrm{tr}(A_i A_j H)$. A pair starting at $j$ and wrapping to $i$ gives the **same** trace, since the second start is a cyclic relabelling of the closed product. No commutation of color matrices is used.

Define the one-sided, non-wrapping sum

$$
D(d)=\sum_{i=0}^{T-1-d}\operatorname{tr}(A_i A_{i+d} H).
$$

For identical insertions the sum over all origins at separation $0<d<T$ is exactly

$$
C(d)=D(d)+D(T-d).
$$

The first part accounts for $T-d$ starts, the second for $d$. For even $T$, $C(T/2)=2D(T/2)$ because both choices of origin are counted. At zero separation use $D(0)$ alone subject to the contact-term definition. For two distinct insertion types reverse their order in the second sum. A naive periodic autocorrelation of $A$ alone loses the position of $H$ under a wrap.

For a concrete failure of that shortcut, work in an embedded two-color block with $A_0=\sigma_1$, $A_1=\sigma_2$, both zero on the third color, and $H=\mathrm{diag}(i,-i,1)$. For $T=2$ the two ordered traces have opposite signs, $-2$ and $+2$. A cyclic sum with $H$ always on the right of the two time-indexed matrices gives zero. The correctly wrapped sum gives $-4$. Equivalently choose $U_0=I,U_1=H$ in this matrix identity. This is an algebraic ordering example, not an assertion about the distribution of clovers in an ensemble.

## One inverse transform after summing spatial lines

Zero pad $A$ to length $L\geq 2T-1$. Take the forward transform with negative exponential and the inverse with the reciprocal normalization. Form

$$
S(k)=\operatorname{tr}\!\left[\widehat A(-k)\widehat A(k) H\right].
$$

Expansion of the two transforms gives a factor $\exp[-2\pi i k(j-i)/L]$. Thus the inverse transform at $d$ gives $D(d)$ without circular aliasing for $0\le d<T$. Negative frequency here is an index. Conjugating the wrong matrix or using a scalar absolute square would change this bilinear expression. For Hermitian $A_t$ one may use $\widehat A(-k)=\widehat A(k)^\dagger$. The matrix $H$ is still required.

Form the trace **before** summing over spatial lines because each has its own holonomy. Sum over the three planes and local spatial positions in frequency space. Linearity permits a single inverse transform of this scalar vector per rank, followed by folding to $m$ entries and one vector reduction. Alternatively reduce $L$ complex entries and invert at the destination. The latter has a larger payload for the same separation list. Normalize by $9V_4$ to match the clover numerator in this implementation. The denominator is available from the same $H$ with its own normalization.

The transform path costs $O(T\log T)$ per spatial line at fixed color, with linear workspace per active line and a batch of small transforms. Without FFT the transported matrices also give a direct $O(T^2)$ all-pairs contraction, or $O(T\,|{\cal D}|)$ for a requested subset of lags $\mathcal D$. A full temporal FFT distributed over all spatial ranks is unnecessary. A time-decomposed input can use an ordered scan of segment products followed by distribution of $H$ and redistribution of complete lines across members of each temporal group. Another option moves temporal links and local insertions to line owners first. Compare both with reading directly in a spatial layout and with a blocked direct contraction. Include the cost of making the insertions, any extra halos, temporary spectra, reductions and layout changes on the critical path.

### Scope and numerical checks

* The equalities hold in exact algebra with invertible transporters. For SU(3), the inverse is the dagger. Link drift, roundoff in prefixes, cancellation in nearly zero correlators and FFT rounding can distinguish the numerical implementations. A reference comparison should retain both trace components and the mean line, especially at the shortest and midpoint separations. A change in summation order does not provide bitwise replay.
* The [naive point-split paths](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/colorMagneticCorr.cpp#L99-L142) put part of the line at displaced spatial positions. The above single-line formula does not directly apply. Open temporal boundaries, nonidentical operators and additional windings also change the counting.
* A matched implementation must preserve the selected flow times, operator normalization, matching and analysis. The relevant comparison is the complete measurement at the required error. At $T=20$–36 the extra transforms and field storage may cost more than the shared direct recurrence. The published ensemble table alone cannot separate those cases.
