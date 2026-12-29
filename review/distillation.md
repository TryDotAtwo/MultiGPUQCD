# Distillation, stochastic LapH and reduced spatial representations

The end product in spectroscopy is an identifiable set of finite-volume energy levels or matrix elements with uncertainties. A fast contraction can lose a state through a poor operator basis. A changed smearing can improve the same spectrum fit without reducing the number of Dirac solves. A stochastic approximation to a **specified** correlation matrix, a different interpolating operator, and an exact change of coordinates need different acceptance tests.

## The original trade and its descendants

[Peardon et al., §§II–IV](https://arxiv.org/abs/0905.2160) form a low-rank smearing operator on each time slice from eigenvectors of the spatial gauge-covariant Laplacian. For orthonormal columns $V_t$, the projector is $V_tV_t^\dagger$. Perambulators $V_t^\dagger D^{-1}(t,u)V_u$ separate propagation from the operator-dependent elemental tensors. Momenta and many interpolators can reuse the same solutions. The paper anticipated increasing rank with spatial physical volume, and a stochastic route to mitigate cost. Its argument about approaching the continuum at fixed physical volume is a separate expectation. Refining at fixed volume and enlarging the box at fixed lattice spacing are distinct experiments.

At fixed rank $e$, four spins, $s$ source times and $T$ sink times, a straightforward exact projected propagator for one flavour requires $4es$ source columns and stores $16e^2sT$ complex numbers if retained densely. “Exact” applies to the chosen projection, up to solve and arithmetic errors. It does not restore a current component that was excluded by smearing. [Blending](blending.md) treats this explicitly. At fixed smearing scale with $e$ growing as spatial volume $V_s$, both the number of sources and the work per inversion can grow as $V_s$, even before growth in iterations. Storage for all pairs of modes is quadratic in $e$. Reuse across many irreducible representations, paths, momentum choices and operators changes the economics of the setup.

[Morningstar et al., §§II–III](https://arxiv.org/pdf/1104.3870#page=7) add noise in the LapH subspace and dilute in time, spin and eigenvector. Within a line both ends use the same noise. Different lines in the direct product estimator need independent noise or an explicitly corrected joint construction. The proposed light-quark workload uses five forward-line noises with four source times, full spin and interlace-eight modes, plus two same-time noises with interlace-16 time, full spin and interlace-eight modes. Hence
$$
 5(4\cdot4\cdot8)+2(16\cdot4\cdot8)=1664
$$
solves per configuration. Exact all-time costs quoted for $24^3\times128$ and $32^3\times256$ with ranks 112 and 264 are 57,344 and 270,336. The fixed stochastic count is motivated by observed approach to the gauge-noise floor in their tests. These are illustrative requirements for different coverage, not ratios of time to a universal precision. Further stochastic work can surface in line combinations, block storage and noisy products.

### Where the cost moves

[Nguyen and Hörz, Figs. 1–3](https://arxiv.org/abs/2211.16278) optimize stochastic baryon-block construction by blocking dilution and spatial indices and using a JIT microkernel for momentum projection. At fixed momentum choices work scales with spatial volume times the cube of the number of dilution indices. They report up to 7.2× over their previous kernel and integration in chroma_laph. On Xeon Platinum 8358 CPUs their 64-way speedup of 62.5× at fixed frequency becomes 39.6× with turbo despite slightly better absolute performance. A ratio to an accelerated single-core reference can go down while the job gets faster. These are CPU results.

The GPU case is much more than this kernel. [Clark et al.](https://arxiv.org/abs/2510.26313) use subcommunicators for simultaneous three-dimensional eigensolves, a tiled projection, batched solvers and work queues. [The source comparison](distillation-code.md) traces contrasting implementations down to loop order, partial batches, reduction scope and output. [Baeza-Ballesteros et al., §II, Table I and acknowledgements](https://arxiv.org/abs/2610.23332) report a later two-nucleon calculation using QUDA-LapH in part. Their perambulators also use QDP++ plus QUDA, mode triplets use QDP++ and PRIMME, and contractions use NumPy and CuPy. D251 perambulators ran on Alps, J250 perambulators and the two ensembles' contractions on JUWELS. They store $O(e^4)$-work baryon blocks until their last use, then combine them with $O(e^2)$ work. An application can change machine, representation and parallel axes several times.

The next table uses their ensemble parameters and the dense formula above. It is **derived capacity accounting** for the full rectangular result on one configuration, one flavour, 16 bytes per complex coefficient. The actual files may restrict sink times, exploit symmetry, shard, compress or use different precision.

| Ensemble | Spatial extent, $T$ | $m_\pi$ in MeV | $e$ | $s$ | Columns | Dense GiB |
|---|---|---:|---:|---:|---:|---:|
| C103 | $48^3,96$ | 709 | 384 | 8 | 12,288 | 27 |
| D251 | $64^3,128$ | 283 | 160 | 128 | 81,920 | 100 |
| J250 | $64^3,192$ | 199 | 160 | 96 | 61,440 | 112.5 |

D251 has more source columns than J250, yet its full result is smaller. Resolution of the spectrum also requires a basis of two-nucleon operators and an amplitude analysis. The paper treats the one-pion-exchange left-hand cut with two formalisms. Its light ensembles are at one lattice spacing, about 0.064 fm. Propagator throughput does not establish a continuum scattering amplitude.

## Coordinate changes and physical changes

With a unitary $U_t$ in a fixed retained space, $V_t\to V_tU_t$ leaves the projector unchanged and the perambulator becomes $U_t^\dagger\tau(t,u)U_u$. Transform all elementals, conjugated legs and any covariance factors consistently. This preserves complete deterministic contractions, including the case of degenerate eigenvectors. A cut splitting a degeneracy can change the retained projector. A diagonal profile $f(\lambda)$ generally becomes a matrix under rotation. A fixed sparse mask or dilution in the new coordinates need not have the same variance or reproduce the same noise sample.

* [Knechtli et al.](https://arxiv.org/abs/2205.11564) optimize creation operators within a smooth space for charmonium. [Static-light and static-charm tests](https://arxiv.org/abs/2501.12863) find improved mass plateaus but still require more eigenvectors to access excited states. [The 2026 conference study, Fig. 5](https://arxiv.org/abs/2609.37723) extends the idea to multi-meson operators and studies baryons and glueball operator design. A profile can improve overlap using existing perambulators. This is a changed interpolating operator. It needs a new assessment of spectral contamination.
* [Lang, Edwards and Peardon, §§II–V](https://arxiv.org/abs/2411.10395) localize a basis, concentrate large contributions and sample sums by Hansen–Hurwitz. With independent draws from $p_i>0$ wherever $a_i\ne0$, $\frac1m\sum_j a_{I_j}/p_{I_j}$ estimates $\sum_i a_i$. Its complex mean-square fluctuation is $(\sum_i |a_i|^2/p_i-|\sum_i a_i|^2)/m$. The minimum at $p_i\propto |a_i|$ still suffers phase cancellation and computing the ideal weights may cost as much as the sum. A proxy assigning zero to omitted terms needs an exact zero certificate or a complementary estimator. Their baryon bottleneck is saturation of the second temporary. The roughly tenfold tetraquark estimate is an extrapolation of a sampling model.
* An exact contraction with $d$ fields per end can use successive temporaries instead of a direct double sum over all indices. For the simple topology in that paper the work goes from order $e^{2d}$ to $e^{d+1}$. This is why a sample count must be compared to **already factorized** contractions. Repeated index pairs reduce the number of distinct temporaries, and can make time nonlinear in the number of samples. The exponent depends on the actual network, symmetries and sharing.

## Spatial sampling, blocking and aliasing

On a periodic one-dimensional grid of extent $L$ with stride $h\mid L$, the Fourier sum on a single residue class, with its volume normalization restored, is
$$
 h\sum_{x\equiv r\bmod h} f(x)e^{-2\pi i k x/L}
 =\sum_{j=0}^{h-1} e^{-2\pi i jr/h}\,\widetilde f(k-jL/h),
 \qquad \widetilde f(k)=\sum_x f(x)e^{-2\pi i k x/L}.
$$
Expand the indicator in roots of unity to obtain the formula. Independent uniform offsets remove the nonzero aliases in expectation. In a product, sharing the offset can leave opposite alias momenta whose phases cancel. In three dimensions take the product of the masks. With a fixed sparse grid, overlap onto higher momenta can change while the lowest energy in a particular channel stays accessible. This is not an identity for the full correlator.

| Evidence | Interpretation |
|---|---|
| [Detmold et al.](https://arxiv.org/abs/1908.07050) | Ground-state masses and binding energies agree within uncertainties on a single Wilson-clover ensemble near 800 MeV. Excited-state couplings change. The paper also considers correcting the reduced estimator. |
| [Li et al., §VI](https://arxiv.org/abs/2009.01029) | A fixed grid introduces higher-momentum contamination. Random field selection adds sampling noise. In their tests point counts can fall by roughly 100 for point operators and 1,000 for Gaussian-smeared ones at about 15% higher statistical error. These are point counts, not wall-time ratios. |
| [Grebe et al., Fig. 3 and footnote 1](https://arxiv.org/pdf/2312.00321#page=5) | Point-like nucleon correlators can differ substantially in the usable time range. Gaussian smearing with radius equal to their sparse spacing makes the differences small in that study. Random source and sink choices gave appreciable noise for point-like fields. This qualifies generalization of the previous noise result. |
| [Christian and Detmold](https://arxiv.org/abs/2501.05404) | Repeated weighted covariant averaging before decimation improves agreement in their two- and three-point tests. The ratio alone can hide cancellation between distorted correlators. Inspect the numerator and denominator and their covariance. |

[Stump and Green, preliminary proceedings](https://arxiv.org/abs/2412.09246) saw a downward shift from adding two local tetraquark operators to a two-bilocal basis, small relative to the uncertainty. The [expanded study, Eqs. 14–24 and §V](https://arxiv.org/abs/2510.26459) changes contraction order and uses randomly displaced grids at the local ends. In the topology studied, forming a rank-four local elemental and contracting it in mode space leads to $O(e^5)$ work. The position-space route has cubic spatial volume scaling in their model with an adjustable prefactor. In a local–local sum independent random offsets restore both sums. Reuse of an offset across sink times for a given end can be useful for the covariance of energy estimates. The larger study sees faster spectral convergence with local operators and significant shifts in some levels depending on ensemble. The conclusion is also limited by its single-channel scattering analysis.

This concern does not disappear with many operators. [Wagman, Lattice 2021](https://arxiv.org/abs/2112.13474) gives an example where a set of 40 interpolators misses the ground state found by another set. Reducing operator count or the set of Wick topologies solely because contractions are expensive can change the physics reach. The relevant controls include level stability under changes in operator content, time windows, volume and the scattering analysis itself.

## Wavelets and a worked decision at fixed precision

[Chakraborty, Mathur and Basak, §§IV–VI and Appendices A–C](https://arxiv.org/abs/2610.23207) study both a gauge-covariant biorthogonal wavelet transform and a basis from a Laplacian resolvent acting on localized sources. The latter avoids explicit Laplace eigenpairs. It changes the space. At $e=81,192$, Table III gives squared overlap per mode with the eigenbasis of 0.883 and 0.881, with Gram condition numbers $7.9\times10^3$ and $3.2\times10^4$ before orthonormalization. For rank-$e$ orthogonal projectors $P,Q$ the exact identity $\|P-Q\|_F^2/(2e)=1-\mathrm{tr}(PQ)/e$ makes the difference explicit. Similar fitted energies are an empirical result, not a unitary equivalence.

On the CLS $24^3\times48$ clover ensemble near 429 MeV, [Table IV](https://arxiv.org/pdf/2610.23207#page=51) uses 32 Xeon Platinum 8358 cores. At 192 modes the PRIMME versus even-odd CG basis times are 36.5 and 2.91 minutes, whereas the two Chebyshev routes give 3.07 and 0.56 minutes. The comparison of the faster implementations is about 5.5× for basis generation. At 81 modes the exact basis needs 324 Wilson source columns per flavour and source time. Both stochastic methods use 144 with their six noises and six mode-dilution sectors, full spin dilution and MILC inversions at stated tolerance $10^{-12}$. This is not a comparison of inversion throughput.

[Tables V and VI and Eq. 68](https://arxiv.org/pdf/2610.23207#page=54) time just the nucleon sink contraction with 32 OpenMP threads. At 81 modes the full sink takes 156.8 s. For 200 and 1,600 site draws per noise triple the estimates take 11.53 and 41.23 s, with reported variance ratios 2.028 and 1.104. At 192 modes and 1,600 draws the reported 23.51× concerns one configuration and two sink slices, without a corresponding ensemble energy-variance entry. The 81-mode variance data cannot simply be copied to that case.

### What changes if the rest of the job is expensive?

Let $C$ be additional common seconds paid per statistically equivalent configuration on the same allocation. For illustration assume the reported ratios $r$ represent relative fitted variance, costs and variances remain stable, independent sampling scales inversely with count, and no other accuracy limit binds. Time to equal statistical variance is proportional to $r(C+t)$. A sampled sink beats the full one if
$$
 (r-1)C<156.8-rt.
$$
For 200 draws this would require $C$ below about 130 s. For 1,600 draws it would require $C$ below about 1,070 s. Between those limits one can reject the faster 200-draw sink while retaining the 1,600-draw option. Other sample counts can still be better. If the gauge set is already fixed, increasing it to compensate may be impossible, and sunk preparation time is not a prospective charge.

One subtlety changes the confidence of this decision. [Eq. 68](https://arxiv.org/html/2610.23207v1) uses paired fits, with $r=1+\mathrm{Var}(\Delta)/\mathrm{Var}(E)$, where $E$ is the exact-sink fitted energy and $\Delta=E_{\rm sampled}-E$. The actual ratio $\mathrm{Var}(E+\Delta)/\mathrm{Var}(E)$ also contains $2\mathrm{Cov}(E,\Delta)/\mathrm{Var}(E)$. Conditional mean-zero sampling of a linear correlator gives the required orthogonality for that correlator. A nonlinear fitted energy need not inherit it exactly. If only $r$ is known, Cauchy–Schwarz gives the interval
$$
 (1-\sqrt{r-1})^2\ \le\ \frac{\mathrm{Var}(E+\Delta)}{\mathrm{Var}(E)}
 \ \le\ (1+\sqrt{r-1})^2 .
$$
For $r=1.104$ the upper end is about 1.75. A cost advantage for the 1,600-draw case robust to this full covariance range follows only for $C$ below about 113 s under the other assumptions above. This bound can be loose. Existing paired fit values would resolve the missing covariance more directly than new inversions. A change in bias or excited-state contamination must be evaluated separately from any variance criterion.

The example shows why one should choose the observable, projection and sampling plan jointly with the device allocation. It supplies no transferable hardware threshold. In particular, a contraction-only acceleration can make an operator basis feasible even when it would not save much total time on a smaller basis.
