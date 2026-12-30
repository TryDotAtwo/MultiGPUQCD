# Harmonic gauge updates without a moving eigenbasis

[Review](README.md) · [Fourier HMC data and source](fourier-hmc.md) · [Harmonic remainder](harmonic-cubic.md) · [Distributed FFT alternatives](temporal-fft.md)

The [harmonic matrix routine](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_harmonic.c#L35-L79) constructs a basis for each nonzero mode. The [sampling](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_harmonic.c#L96-L126), [energy](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_harmonic.c#L129-L161) and [velocity](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_harmonic.c#L163-L190) routines use only **two** distinct spectral sectors. The following simplification is for this isotropic quadratic form. It does not diagonalize the finite-field Wilson action.

## A projector, including the complex phase

For each momentum $k$ in the source's direction order put

$$
 v_\mu=e^{ik_\mu/2}\sin(k_\mu/2),\quad
 d_k=v^\dagger v,\quad
 P_L x = v (v^\dagger x)/d_k,\qquad P_T x=x-P_L x .
$$

The first vector stored by the routine is $v/\sqrt{d_k}$. The other columns are orthogonal to it, as is seen by canceling the two nonzero terms in each dot product before orthogonalization. With $f$ equal to [the group-dependent factor](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_harmonic.c#L27-L33), $4\beta$ for U(1) and $2\beta/N_c$ for SU($N_c$), the transverse eigenvalue is $\lambda=f d_k$. Let $m$ denote the positive null-sector mass used by the source. For each color generator the multipliers are

| Operation | Longitudinal | Transverse |
|---|---:|---:|
| Draw momentum from white noise | $m$ | $\sqrt{\lambda}$ |
| Apply the inverse mass for drift | $m^{-2}$ | $\lambda^{-1}$ |
| Twice kinetic energy | $\|P_L p\|^2/m^2$ | $\|P_T p\|^2/\lambda$ |

At $k=0$ use only the longitudinal rule on the **whole** direction space. For the code's projected $m=0$ convention omit null components instead of taking an inverse. [The resulting dynamics need a separate ergodicity argument](fourier-hmc.md). Use the original transform normalization. Since $v(-k)=-\overline{v(k)}$, the projector respects conjugate pairing, including self-conjugate modes. Omitting the half-link phase generally changes the operator.

The action of any such multiplier is $b_T x+(b_L-b_T)P_Lx$. It needs one complex contraction and an update per direction vector. In ill-conditioned cases evaluate contributions separately, especially the transverse norm, to avoid subtracting nearly equal squared norms. The reduction from quadratic to linear work in the number of directions is small in four dimensions. Avoiding repeated Gram–Schmidt, branches and spills can matter more.

One concrete conditioning issue in [the pivot loop](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_harmonic.c#L43-L74) is that the running maximum is initialized to zero and never updated. The last nonzero sine is selected. For a pivot $r$ and $w_\mu=\sin(k_\mu/2)$, the unnormalized transverse Gram matrix is $w_r^2 I+w_{\ne r} w_{\ne r}^T$. In at least three dimensions the condition number of the column matrix is $\sqrt{d_k}/|w_r|$. A largest-magnitude pivot would bound it by the square root of the dimension. Choosing a nonzero but small pivot still spans the right subspace in exact arithmetic. No measured loss of accuracy follows from this observation alone.

## Where to keep the momentum

Count one transform for a batched field over all directions and generators. Follow [one trajectory](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L87-L126) with [the implemented $s$-kick leapfrog](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L72-L85), positive $s$, and acceleration enabled.

| Work | Source, position momentum | Candidate, Fourier momentum |
|---|---:|---:|
| Initial real white field into stored momentum | 2 | 1 |
| Initial and final kinetic sums | 2 | 0 |
| Force kicks | 0 | $s$ |
| Link drifts, including endpoints | $2(s+1)$ | $s+1$ |
| Total | $2s+6$ | $2s+2$ |

The candidate stores the unnormalized forward transform of the momentum. Transform each force once and add the scaled spectrum to that momentum. Inverse-transform a separate velocity spectrum with the drift coefficient and the inverse-volume factor. Keep links in position space for the original exponentials and forces. For the kinetic sum divide by the volume after weighting the stored half spectrum. The compacted zero plane and an even-length Nyquist plane count once, remaining planes twice. The first and last half drifts use their own time factors.

A direct spectral draw can remove one further transform if its real-mode variances, constrained planes and conjugacy are correct. That changes the random stream mapping. With a real-space draw one can reuse the original physical noise, though reordering arithmetic can still change a decision. The [source allocation](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L155-L185) has one complex spectral workspace and three real fields. A persistent spectrum must survive the inverse transform. [FFTW's planner rules](https://fftw.org/fftw3.pdf#page=32) allow a destructive complex-to-real transform even out of place. The additional live spectrum can be partly offset by retiring the real momentum buffer after the draw. Include padding and FFT work areas in the actual memory test.

This saves a **fixed four** batched transforms per trajectory with the same input draw. It does not change the leading two transforms per kick. On distributed layouts a larger effect is possible if the force transform can stop at a transposed layout consumed directly by the projector and inverse. Count actual shuffles and boundary transposes before predicting a gain. The [reference plans](https://github.com/j-ostmeyer/lattice_gauge_fa/blob/30d00c4f8386b0f03b8033d66109402ad5f2aff8/gauge_hmc.c#L180-L186) are serial-interface FFTW plans, so the table is a dependency count and supplies no multi-GPU timing.
