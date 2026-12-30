# From a spatial sum to momentum-resolved topological charge

[Review](README.md) · [Zero-mode implementation](charge-blocks.md) · [Separation fits](block-estimation.md) · [Imaginary momentum and moments](axion-moments.md)

[Bonanno et al., Table I and Eqs. (14)–(17)](https://arxiv.org/pdf/2608.12066#page=3) study quenched SU(3) at about 357 MeV, $1.24T_c$. The lattices are $48^3\times12$, $56^3\times14$ and $64^3\times16$, with 53.9k, 21.7k and 15.7k measurements respectively. Spatial extent is about 2.21 fm. They take real momentum along **one** spatial axis. At fixed $N_s/N_t=4$ the allowed spacing in $p/T$ is $\pi/2$ on all three lattices. A continuum extrapolation along this trajectory leaves the same momentum grid. Reaching smaller nonzero $p/T$ by the same projection requires a larger physical box.

## Sufficient data before fitting

For the dimensionless real density on one field, let
$$
Q_k(t)=\sum_{x,y,z} e^{2\pi i kx/N_s}q(x,y,z,t),\qquad
P(x,t)=\sum_{y,z}q(x,y,z,t).
$$
All desired $Q_k(t)$ are the one-dimensional transform of $P$. All axial momenta together determine exactly $P$ by inverse transform. The other coordinates need never be transformed for this target. The product in the paper is $Q_k(t_1)Q_k(t_2)^*/N_s^3$ with a folded time average and ensemble mean to obtain $a^5G_E$.

Two elementary distributed options, assuming initially unique site ownership, are

* accumulate local planes, sum over the ranks splitting the transverse plane, then transform along $x$. Fully replicating the resulting plane sums takes a logical vector of $N_s N_t$ reals. At $64^3\times16$ this is 1,024 reals versus 4,194,304 sites. With an $x$ partition one can exchange plane sums within each time group or distribute the one-dimensional transform.
* accumulate only requested Fourier sums before reduction. For $k$ in $0,\ldots,\lfloor N_s/2\rfloor$ retain one real at DC and at the even-length Nyquist frequency if requested, and two per other selected mode per time. Negative modes are conjugates. For few modes the collective payload can be much smaller at the cost of phase arithmetic. Local time ownership, reduction destinations and the remaining consumers determine whether a full all-reduce is necessary.

These counts are for data vectors, not network byte measurements. A quadratic product must be formed after global summation or with the missing cross-rank terms included explicitly. Separate sums of local autocorrelations discard cross terms. If multiple directions, off-axis momenta, displacement fits or a later change of smearing are needed, the sufficient data change.


## Why a smaller block lattice can lose the mode

For cubic blocks of side $b$ dividing $N_s$, put $n=N_s/b$ and $m_i=b^{-3}\sum_{s\in\{0,\ldots,b-1\}^3}q_{bi+s}$ at a fixed time. Use unnormalized transforms with positive phases. Inserting the fine inverse transform in the block transform gives
$$
b^3\widehat m_\ell=\sum_{r\in\{0,\ldots,b-1\}^3}W_b(\ell+nr)\widehat q_{\ell+nr},\qquad
W_b(k)=b^{-3}\sum_s e^{-2\pi i k\cdot s/N_s}.
$$
At $\ell=0$ the block form factor kills every alias except $k=0$. At a general nonzero mode dividing by a form factor does not remove the other terms. More directly, add $+\delta$ and $-\delta$ at neighboring sites in the same block along an axis where the mode is nonconstant. All block sums are unchanged and that Fourier coefficient changes. This is a statement about the linear map on density arrays. Additional field constraints would require their own sufficiency proof.

Even if $b=1$, a histogram over squared displacements alone loses orientation. Swapping the $x$ and $y$ axes preserves all shells but can change an axial correlator on a given field. Moreover a cubic orbit need not fill a shell. On a large cubic lattice $(3,0,0)$ and $(2,2,1)$ have the same squared length but are unrelated by cubic symmetry. Summing zero modes, fitting shell tails, averaging cubic orbits and projecting fixed momentum answer different questions.


## Time orientation is a diagnostic

Define a directed periodic sum on a field,
$$
W_d=\frac{1}{N_t N_s^3}\sum_t Q_k(t)Q_k(t+d)^* .
$$
Then $W_{N_t-d}=W_d^*$. The real part is symmetric. The imaginary part is odd and can be nonzero. In the ordered-pair convention of Eq. (16) with $0<d<N_t/2$ there are $N_t-d$ pairs with difference $d$ and $d$ with difference $N_t-d$. Compared with the directed periodic sum the wrapping terms are conjugated, so the real parts agree identically. Averaging this ordered convention over all time origins gives
$$
(1-d/N_t) W_d + (d/N_t)W_d^*.
$$
This suppresses the imaginary part by $1-2d/N_t$. The formula uses a time-origin average, which a single chosen origin need not reproduce. Equal times and the half-period have distinct multiplicities. Averaging conjugate orientations equally from the outset would hide an imaginary signal entirely.

[Appendix and Fig. 13](https://arxiv.org/pdf/2608.12066#page=14) report a nonzero phase with lexicographic direction sweeps, even links before odd links for each direction. They attribute it to the broken time-reversal symmetry at finite smoothing. With random cooling or gradient flow on the coarsest lattice, the phase is compatible with zero. Real parts agree within errors at matched mean plaquette. The comparison is at finite resolution. Preserve the specified global coloring and direction barriers across subdomains when reproducing a sequential update. Overlapping two dependent colors with stale neighbor links changes the map. A random order requires a documented distribution and correlation across owners.


## Which quantity increases?

[Eq. (20)](https://arxiv.org/pdf/2608.12066#page=5) defines the Wightman rate as
$$
\Gamma_{\rm top}(\omega,p)=f(\omega)\frac{2T\rho(\omega,p)}{\omega},\qquad
f(\omega)=\frac{\omega/T}{1-e^{-\omega/T}}.
$$
[Table II](https://arxiv.org/pdf/2608.12066#page=12) gives the on-shell $\Gamma_{\rm top}(p,p)/T^4$. The comparison in the **right** panel of [Fig. 12](https://arxiv.org/pdf/2608.12066#page=13) divides by $f$. This difference matters even to the apparent slope.

| $p/T$ | Extrapolate correlator, then invert | Invert first, then extrapolate |
|---:|---:|---:|
| 0 | 0.0687(52) | 0.0606(78) |
| 1.57 | 0.268(36) | 0.200(47) |
| 3.14 | 0.82(12) | 0.757(181) |
| 4.71 | 1.05(20) | 0.98(33) |
| 6.28 | 1.51(21) | 0.99(36) |
| 7.85 | 1.44(22) | 1.29(41) |
| 9.42 | 1.87(45) | unavailable |

The coarsest $N_t=12$ lattice did not permit reliable extraction near its cutoff for the last point in the second strategy. The common inputs preclude treating the two columns as independent replications. The reported approximately linear trend is for the diagonal $\omega=p$ in this range. Even a function decreasing with $p$ at fixed $\omega$ can rise on that diagonal because its derivative there also contains $\partial_\omega\Gamma_{\rm top}$. The observed finite-range trend does not justify an integral to infinite momentum, the insertion of dynamical quarks or the replacement of a light-cone moment by a zero-mode rate.
