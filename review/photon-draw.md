# The communication cost of a photon draw

[Review](README.md) · [Implementations and normalizations](photon-paths.md) · [Periodic Green function](time-slab-poisson.md) · [FFT traffic](temporal-fft.md) · [Replay](grid-replay.md)

**Preserving a sampled field for fixed Fourier noise, applying the positive square root to fixed time-domain noise, and drawing from a specified Gaussian law have different communication requirements.** For periodic massless $\mathrm{QED}_L$ on two equal time slabs, retaining only the law removes a factor proportional to the slab depth in an exact linear communication model. Coulomb projection can further reduce the dimension of the part that needs any communication.

## Domain and precedents

[Electroquenched QCD+QED, Eqs. 2.12–2.14](https://arxiv.org/pdf/1706.05293#page=6) generates Gaussian modes in Feynman gauge and can transform to Coulomb gauge. [A derivation in the noncompact formulation, App. C](https://inspirehep.net/files/36bcd3d486145e06dfbf7b2d54a3d561#page=101) also starts from independent momentum variables. [Spectral factors and recursions for Gaussian random fields](https://arxiv.org/pdf/2208.10059#page=5) give a more general construction. We use a finite cycle, with the periodic closing factor retained exactly.

Let $V_s$ be the number of spatial sites, $T=2L$ the number of Euclidean times and $L\ge2$. Each rank owns all spatial sites on its slab. In a **real** spatial eigenbasis the $V_s-1$ nonconstant modes have $\lambda=\sum_{j=1}^3|\hat k_j|^2>0$. On each of four real photon components in Feynman gauge the time covariance is

$$
C=c A^{-1},\qquad A=(2+\lambda)I-S-S^\top,\qquad (Sx)_t=x_{t+1\bmod T},
$$

where $c>0$ is one or a prescribed spatial shell factor. The source and target conventions use unit-variance real normals and unitary Fourier coordinates. This is the free conditional photon draw. A charged dynamical sea generally changes that distribution.

## Three problems at one spatial mode

**Fixed momentum draws.** Take the [Grid stochastic construction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/gauge/Photon.h#L295-L311) with complex input normals split into two sets of $L$ temporal frequencies, one per rank. Given only the local draws, both ranks want their own $L$ consecutive real outputs. For the other rank's frequencies $K$, the complex restriction to those times is a square Vandermonde matrix on $L$ distinct roots of unity, up to nonzero column factors. It is invertible. Its real projection is onto $\mathbb R^L$ because any real vector is also a complex target. Spatial basis change at fixed time frequency is invertible on the spatial mean-zero complement. Thus **$L$ real coordinates per direction** per mode and component are necessary for continuous protocols, and sending the opposite contribution attains the count. This is exact arithmetic with fixed input variables. Preserving a particular floating-point FFT reduction order may cost more.

**Fixed white noise in time and the symmetric square root.** The cross block of $A^{-1/2}$ has full rank $L$ as well. To see why even though the inverse has rank two across the same cut, use the scalar integral from $s=xv^2$,

$$
x^{-1/2}=\frac1\pi\int_0^\infty\frac{s^{-1/2}}{x+s}\,ds.
$$

Apply it to the positive eigenvalues of $A$. Order the two halves outward from their common boundary, so cross distances are $1+i+j$, $0\le i,j<L$. Write $u+u^{-1}=2+\lambda+s$, $0<u<1$. By the [periodic inverse formula](time-slab-poisson.md) the quadratic form of this reflected cross block for a real vector $a$ has integrand proportional to

$$
\frac{u(\sum_i a_i u^i)^2+u^{T-1}(\sum_i a_i u^{-i})^2}
{(1-u^T)(u^{-1}-u)}.
$$

It is nonnegative, and the first polynomial cannot vanish on the entire interval of $u$ unless $a=0$. Integration gives strict positivity. Reflection permutes rows or columns and preserves rank. The same proof works with $s^{-\nu}$ and the appropriate positive normalization for $A^{-\nu}$, $0<\nu<1$. The inverse at $\nu=1$ lies outside this integral argument.

**Specified law with private independent randomness.** Put $u=\exp[-2\,\operatorname{asinh}(\sqrt{\lambda}/2)]$. The identity

$$
A=u^{-1}(I-uS)(I-uS^\top)
$$

gives a different square factor. With independent real standard normals $z_t$, solve

$$
x_t=u x_{t+1}+\sqrt{cu}\,z_t,\qquad x_T=x_0.
$$

This gives covariance $c A^{-1}$ exactly since the two circulant factors commute. Starting the recurrence at zero with no periodic correction would give a different law.

Each length-$n$ slab exports the affine relation $x_{\rm first}=u^n x_{\rm next}+b$, with $b=\sqrt{cu}\sum_{j=0}^{n-1}u^j z_{\rm first+j}$. The slope is known. Exchange only $b$. For two slabs with offsets $b_0,b_1$ the initial value is $(b_0+u^L b_1)/(1-u^T)$, and the analogous formula with the two interchanged gives the neighboring endpoint. Both sides can complete their reverse sweeps. For many slabs use associative affine composition and ordered scans. Compute $1-u^T$ with expm1 for the soft modes.

The law requires at least **two real coordinates in total** per mode and component among linear protocols with private independent standard Gaussian vectors. Write the two outputs in terms of independent left and right draws as $X=Fa+Gb$ and $Y=Ha+Jb$. Every influence of $b$ on $X$ must pass through the messages arriving on the left, so $\operatorname{rank}G$ is bounded by their total dimension. The same holds for $H$ in the opposite direction. Consequently

$$
\operatorname{rank}\operatorname{Cov}(X,Y)
=\operatorname{rank}(FH^\top+GJ^\top)
\le\operatorname{rank}H+\operatorname{rank}G.
$$

The required cross covariance has [rank two](time-slab-poisson.md). The recurrence attains the total with one scalar each way. This argument applies directly to the direct sum of modes and components, even if an implementation mixes their messages. It does not force a particular division between directions.

## Coulomb projection eliminates a time correlation

For one spatial wave vector write $v=(\hat k_1,\hat k_2,\hat k_3)^\top$, $w=\hat k_4$, $\lambda=v^\dagger v$, $P=I-vv^\dagger/\lambda$. The [spatial projection](https://github.com/aportelli/Hadrons/blob/54ae6f39df8809c4d11e42d16db31b1a85ee7fd4/Hadrons/EmField.hpp#L151-L185) maps $(a,b)$ to $(Pa,b-wv^\dagger a/\lambda)$, where $b$ denotes the temporal component. Beginning with Feynman covariance $cI/(\lambda+|w|^2)$ gives

$$
C_{ss}=\frac{cP}{\lambda+|w|^2},\qquad
C_{s4}=0,\qquad C_{44}=\frac{c}{\lambda}.
$$

The last identity follows from $1+|w|^2/\lambda$ in the transformed variance. Thus for the marginal Coulomb law only the two transverse spatial polarizations need the recurrence. The temporal component is spatially correlated but **white in time** and independent of them. A real transverse basis exists on each real spatial eigenspace by pairing conjugate momenta and using real bases at self-conjugate ones. Equivalently, use a real singular value decomposition of the spatial difference operator. Dropping the longitudinal component while leaving the original temporal variance unchanged would be incorrect.

| Output on both slabs | Fixed complex momentum inputs, minimum per direction | Private Gaussian inputs, minimum total across both directions |
|---|---:|---:|
| Feynman field | $4L(V_s-1)$ | $8(V_s-1)$ |
| Coulomb field alone | $3L(V_s-1)$ | $4(V_s-1)$ |
| The same Feynman field and its Coulomb transform, standard contiguous frequency halves | $(4L+1)(V_s-1)$ | $8(V_s-1)$ |

For the middle entry in the fixed-input column, the range at each temporal frequency consists of arbitrary transverse and temporal components. The transverse space does not depend on temporal frequency, so the same Vandermonde argument applies on those three components. For the joint fixed-input output, the cross restriction of the Feynman output alone has full real row rank. The joint output also needs the **adjacent** spatial longitudinal contribution to the temporal projection. The following boundary qualification matters.

In the positive-exponent inverse convention, $w=(e^{ik_4}-1)/i$. Define $q=i v^\dagger a/\lambda$ so that the temporal change is $(S-I)q$. This is a real spatial field in position variables by conjugate symmetry. Local Feynman values determine the transform except for the first $q$ of the next slab. For fixed momentum inputs on the standard halves $K=\{0,\ldots,L-1\}$ and its complement, each side's $K\cup(-K)$ contains $2L-1$ frequencies. On $L+1$ consecutive times the real parts of complex waves from $K$ therefore span all $L+1$ real coordinates. Indeed their complexified span contains all waves of the union, giving a full row rank Vandermonde matrix for $L\ge2$. The longitudinal coordinate can be chosen independently of both transverse components and the temporal input. Thus one additional real number per spatial mode is necessary and sufficient. For different ownership, use the actual restriction rank.

For the **joint law**, by contrast, each side already obtains the neighboring Feynman endpoint from the two affine offsets. Forming the projected partner uses that endpoint with no extra exchange. Generating independent Feynman and Coulomb draws would change the paired covariance and could alter the error of a gauge comparison.

## Boundaries of the result

* These are real-coordinate counts for a cut. The fixed-input lower bounds use continuous messages with fixed schedules. The sampling lower bounds assume linear generation with private randomness. Replicated random streams can exchange communication for redundant work. They require their own cost and replay analysis.
* The periodic covariance is exact in real arithmetic. The alternative factor changes the mapping from random numbers to samples. Preserve the original map if required by replay or by a joint estimator. Check the law and any shared-noise covariance, projection and zero modes when changing it. A marginal check cannot certify coupling.
* A positive mass replaces $\lambda$ by $\lambda+m^2$ in the Feynman recurrence, but the Coulomb projector still divides by $\lambda$. The projected temporal covariance at nonzero spatial momentum then becomes $c(\lambda+|w|^2)/[\lambda(\lambda+m^2+|w|^2)]$, so the white shortcut fails. The spatially constant sector, charge-conjugation boundaries and interacting photon action require separate treatment.
* Compare end-to-end, including spatial FFTs, random generation, layout changes, local recurrences, finite-precision error and quark inversions. These counts alone do not say that photon sampling dominates. A diagonal or already cached momentum field may be better left in that layout. This is a mathematical option with no distributed QCD timing asserted here.
