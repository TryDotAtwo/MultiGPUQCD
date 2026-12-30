# Which sign and basis does the light–strange one-end identity require?

[Review](README.md) · [Stochastic traces](trace-estimation.md) · [Projected correlators](projected-correlators.md) · [Twisted-mass HVP and source reuse](one-end-covariance.md)

**Result.** With the physical valence action specified below, the insertion order in Alexandrou et al. (56) gives the stated vector-loop difference. The order in Di Palma et al. (39) gives its negative. A different trap is to feed the twisted-basis inverse from a low-mode formula directly into the physical-basis contraction. That gives zero after the exact volume sum. A finite flat SU(3) field distinguishes all three outcomes. This compares printed algebra. No conclusion about the sign in production software or in the reported physics results follows without the corresponding implementation and conventions.

## A citation chain with a consequential difference

* [Boucaud et al., §2 and (11)](https://arxiv.org/pdf/0803.0224#page=7) relate the twisted and physical quark fields at maximal twist. [Giusti, Harris, Nada and Schaefer, §§4–5](https://arxiv.org/pdf/1903.10447#page=11) develop the split-even estimator for standard Wilson fermions. Moving the noise between insertions changes which sum is exact.
* [Di Palma et al. v1](https://arxiv.org/html/2504.08680v1) and [v2](https://arxiv.org/html/2504.08680v2) use a generalized one-end trick for a disconnected contribution to radiative kaon decay. See (23), (33), (38) and (39). For the loop they report 100 volume sources on 300 B96 configurations. The other trace uses spin-diluted time-wall sources. The comparison here is to the arXiv equations.
* [Alexandrou et al. v1](https://arxiv.org/pdf/2610.22224v1#page=18) and [v2](https://arxiv.org/pdf/2610.22224v2#page=18) apply the identity to the octet part of isospin-symmetric hadronic vacuum polarization (HVP). Their (56) cites the kaon work. Each pair of preprint versions has the same respective ordering. Both works take light minus strange on the left, opposite Wilson signs, a positive mass sum on the right and light first in the first trace. At the vector insertion the HVP equation has $\gamma_i\gamma_5$, the kaon equation $\gamma_5\gamma_i$. Anticommuting these reverses both traces.
* The [HVP setup around (35)](https://arxiv.org/pdf/2610.22224v2#page=13) points back to [the mixed action, (A4)](https://arxiv.org/pdf/2411.08852#page=14). The [eigenmode construction, (8)–(13)](https://arxiv.org/pdf/2606.27072#page=5), uses a twisted basis. These two representations need a conversion even when the same propagator symbol is used.

## Fixed-field derivation

Use Hermitian Euclidean gamma matrices. Write $K$ for the covariant symmetric derivative contracted with gamma matrices and $W$ for the Wilson, critical-mass and optional clover term. Assume $K^\dagger=-K$, $\{K,\gamma_5\}=0$, $W^\dagger=W$ and $[W,\gamma_5]=0$. Both flavors use the same links and boundary phases. With Wilson sign $r=\pm1$ define the physical-basis operator and inverse

$$D_r(m)=m+K-ir\gamma_5 W=m+iH,\qquad H=-iK-r\gamma_5W=H^\dagger,\qquad S_m=D_r(m)^{-1}.$$

For the opposite sign at mass $n$ let $T_n=D_{-r}(n)^{-1}=\gamma_5 S_n^\dagger\gamma_5$. Use positive masses. Take $J=P_z\gamma_i$, where $P_z$ selects a site. A real weighted sum of such insertions works too. A full trace now includes the position sum at the other insertion. As $\gamma_5 J\gamma_5=-J$,

$$
\begin{aligned}
L&=\operatorname{Tr}J(S_m-T_n)
 =\operatorname{Tr}J(S_m+S_n^\dagger)\\
 &=(m+n)\operatorname{Tr}J S_n^\dagger S_m .
\end{aligned}
$$

The last line follows from $S_m^{-1}+(S_n^\dagger)^{-1}=(m+n)I$. The inverses commute as functions of $H$. Under the full trace the two terms on the HVP right-hand side reduce separately to

$$
\begin{aligned}
\operatorname{Tr}(\gamma_5S_m J\gamma_5 T_n)&=\operatorname{Tr}J S_n^\dagger S_m,\\
\operatorname{Tr}(\gamma_5T_n J\gamma_5 S_m)&=-\operatorname{Tr}J S_m S_n^\dagger .
\end{aligned}
$$

Subtract and multiply by $(m+n)/2$ to get $L$. Inserting $\gamma_5 J$ instead of $J\gamma_5$ gives $-L$. This check does not require $J$ to commute with $H$. Cyclicity of the full trace does **not** identify the two stochastic samples obtained by replacing the trace with an individual noise vector.

Averaging over $r$ retains the imaginary vector loop because $\operatorname{Tr}J T_n=-(\operatorname{Tr}J S_n)^*$. For a disconnected product, reversing both factors can leave the product invariant. Reversing just one factor in an interference or mixed-flavor term can affect it. Agreement of a squared loop is insufficient to certify the single-loop convention.

## Why a direct substitution gives zero

Let $D_W=K+W$, $Q=D_W\gamma_5$, $R_r=\exp(ir\pi\gamma_5/4)$. The unprojected version of the spectral inverse in [HVP (44)–(46)](https://arxiv.org/pdf/2610.22224v2#page=15) is

$$\widetilde S_{m,r}=(D_W+irm\gamma_5)^{-1}=\gamma_5(Q+irm)^{-1}.$$

Physical fields require a rotation at **both** ends,

$$S_m=R_r\widetilde S_{m,r}R_r,\qquad T_n=R_{-r}\widetilde S_{n,-r}R_{-r}.$$

Indeed $R_r^{-1}(D_W+irm\gamma_5)R_r^{-1}=K-ir\gamma_5 W+m$. Although $R_r J R_r=J$ protects each same-flavor single trace, the mixed-flavor insertion bridges different rotations. Substituting the unrotated inverses into the right side of (56) would yield a trace proportional to

$$\operatorname{Tr}(A J B-B J A)=\operatorname{Tr}J(BA-AB)=0,\qquad
 A=(Q+irm)^{-1},\quad B=(Q-irn)^{-1}.$$

Both are functions of $Q$. The properly rotated full trace has no such cancellation in general. For a projected inverse the exact resolvent identity additionally requires the complementary contributions. A solver may work entirely in the twisted basis by transforming the sources and insertions consistently.

## A nonzero witness without a numerical inversion

Use a $2^4$ lattice with periodic spatial and antiperiodic temporal fermions, the usual nearest-neighbor Wilson term in lattice units and zero bare critical shift for this algebraic test. Set every link to the identity except for the constant links

$$U_1=\operatorname{diag}(e^{i\pi/4},e^{i\pi/4},e^{-i\pi/2}).$$

All plaquettes are identity. The spatial holonomy is nontrivial. Sum the vector insertion over all sites, $J=\gamma_1$. For each color let $\phi=p_1+\theta$ include its link phase. Write $b=\sum_{\nu\ne1}(1-\cos p_\nu)\ge0$ and
$x=\sin^2\phi+\sum_{\nu\ne1}\sin^2 p_\nu+(b+1-\cos\phi)^2$.
The spin block has $H^2=xI$ and $\operatorname{tr}_{s}\gamma_1 H=4\sin\phi$. Its contribution to $L$ is

$$-4i\sin\phi\ F(x),\qquad F(x)=\frac{1}{m^2+x}-\frac{1}{n^2+x}.$$

For $0<m<n$ this function is strictly decreasing. The two allowed $p_1$ values are $0,\pi$. The third color cancels since the two cosines vanish and the sines are opposite. For each of the first two colors the positive sine is paired with the smaller $x$ because $b+1>0$. Each momentum pair therefore contributes a strictly negative imaginary number. The sum is nonzero and survives Wilson-sign averaging. Translation invariance also makes the per-site answer nonzero. This witness uses a fixed background, not an ensemble expectation value.

## Implementation consequence

Preserve the map between solver basis, external fields and local current. Gamma factors can be folded into packing or contractions, but the order and the flavor-dependent rotations must survive that rewrite. The two orientations of the exact trace allow a choice of stochastic estimator. Their covariance and denominator in time to a fixed error are a [separate question](one-end-covariance.md).
