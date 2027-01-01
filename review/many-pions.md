# From a factorial sum to 6,144 charge sectors

Identical charged mesons admit a change of algorithm large enough to change the accessible physics. Positive spectra, the observable and the statistical estimator matter more than a choice between two dense tensor kernels. Isoscalar scattering, several momenta and a fixed-charge zero-momentum system do not share all these simplifications.

## A chain of algorithms and a counterexample to blind reuse

1. [Detmold et al., multi-pion states](https://arxiv.org/pdf/0803.2728) explain the need for more than double precision in their earlier contraction procedure. [Detmold and Savage](https://arxiv.org/pdf/1001.2768) construct recursions with a matrix multiplication per meson type or source for each application and greatly reduced storage compared with expanded traces. Multiple species and sources become practical, although forming blocks for annihilation diagrams is costly.
2. [Detmold, Orginos and Shi, §II and Figs. 1–2](https://arxiv.org/pdf/1205.4224#page=4) extract coefficients of determinant polynomials. They compare Vandermonde inversion, Fourier sampling, combinations and improved combinations. Large dynamic range and cancellation can defeat even high precision. They show breakdown at 64 decimal digits in a combination example and improvement at 100. The improved procedure avoids the small matrix inversion. They calculate up to 72 charged pions on anisotropic clover ensembles. Coefficients above the maximum allowed by available spin-color-source slots give an exact zero check.
3. [Giedt and Howarth, §§VII–IX and Table II](https://arxiv.org/pdf/1405.4524#page=21) address a different multi-pion problem, including disconnected contractions for a scalar channel in quenched clover QCD with CPS and QUDA. Filling stochastic propagators at $L=8$ took 100.8 s on CPU versus 8.8 s on GPU. The contractions compare an $O(L^7)$ outer-product approach with $O(N_r^2 L^4)$ stochastic operators. Ignoring prefactors suggests $L\gtrsim N_r^{2/3}$. The quoted crossover near 22 assumes reducing the random count to 100. Their undiluted estimate of 1,000 gives about 100 in the same model. Correlating propagator noises within a diagram increased errors. Dropping fully disconnected diagrams changed the result. Neither the crossover nor the physics transfers to charged pions by default.
4. [Hörz and Hanlon, Table VI and surrounding example](https://arxiv.org/pdf/1905.04277#page=8) reuse products across two- and three-pion diagrams. Two equally attractive local pairings differ in whether the product occurs again. Consolidation cuts the number of cubic-in-dilution operations from 44,042,400 to 11,810,400. Common subexpression elimination yields 761,093 with or without prior consolidation. Consolidation can save optimizer work even when it saves no further contractions.
5. [Detmold's mass-inequality paper](https://arxiv.org/pdf/1408.6919#page=2) already expresses coefficients via eigenvalues. [Abbott et al., §§II–III](https://arxiv.org/pdf/2307.15014#page=3) cite it as ref. 20 and combine that identity with a stable positive-spectrum procedure and a quadratic coefficient recurrence. This genealogy matters for priority. The identity, an efficient evaluation and an ensemble analysis are different accomplishments.

## Which operations can disappear?

For their smeared, sparsened zero-momentum charged-pion construction with degenerate light quarks, let $S$ be the spin-color-spatial propagator matrix. The block is $\Pi=SS^\dagger$, Hermitian positive semidefinite. Its eigenvalues are $x_i=\sigma_i(S)^2$. The determinant identity and the paper's normalization give

$$\det(I+z\Pi)=\prod_{i=1}^N(1+zx_i)=\sum_{k=0}^N e_k z^k,\qquad C_n=n!\,e_n.$$

After processing $m$ values, $e_k^{(m)}=e_k^{(m-1)}+x_m e_{k-1}^{(m-1)}$ with $e_0=1$ and out-of-range coefficients zero. This follows by separating subsets containing $m$ from those that exclude it. An in-place serial update must descend in $k$. A parallel update can read an immutable old row. Accidentally reading an already updated entry permits repeated use of the same eigenvalue and changes the polynomial.

The SVD of $S$ avoids forming a Gram matrix whose nonzero spectral condition number is squared. For all charges a dense decomposition costs $O(N^3)$, then the coefficients take $O(N^2)$ work and can use $O(N)$ scratch. The older sequence of $N$ dense matrix operations can take $O(N^4)$. With very few requested charges, the comparison changes. For $n=1$, the squared Frobenius norm already suffices. For $n=N$, the log determinant can use a factorization of $S$ with rank and numerical stability checks. The all-charge recurrence does not imply that every subproblem should buy a full SVD.

[Table I and §III A](https://arxiv.org/pdf/2307.15014#page=5) give 201 configurations at $48^3\times96$ and 322 at $64^3\times128$ with Wilson-clover fermions at $a\simeq0.091$ fm. Grid spacings of six and eight lattice units give 512 locations on each. Thus $N=12\cdot512=6144$ even though the lattice volumes differ. At 16 bytes per complex value one such square input is **576 MiB**. Retaining all 96 or 128 slices at once would take 54 or 72 GiB for those inputs alone. One can instead distribute slices or configurations, keeping each matrix local if it and the factorization workspace fit. This memory arithmetic is a derivation. It is not a reported multi-GPU execution, a proof that input distribution is free or a mandate to keep the point grid fixed as volume changes.

For a block made from unequal masses or nonzero momentum, its spectrum may be complex. The algebraic determinant identity still holds but singular values squared generally belong to a different matrix. For a single scalar $S_1=1,S_2=i$, $S_1 S_2^\dagger=-i$, while a squared singular value is nonnegative. A general complex path and cancellation-aware errors are needed. Disconnected terms can also invalidate the starting contraction identity.

## Three numerical questions

**Dynamic range.** The paper reports ranges exceeding $10^5$ orders of magnitude. Positive sums remove a cancellation mechanism but ordinary floating-point exponents still run out. One possible implementation holds $\log e_k$, treats exact zero as $-\infty$, combines terms by a maximum-shifted log sum and adds $\log(n!)$ only when needed. A common charge-dependent normalization cancels in a time ratio only if it is identical at both times. A rescale that varies by field or time must be restored before averaging.

**SVD sensitivity.** When $x_i>0$ and $e_n>0$,

$$\frac{\partial\log e_n}{\partial\log x_i}
=\frac{x_i e_{n-1}(x_{\ne i})}{e_n(x)}\in[0,1],\qquad
\sum_i\frac{\partial\log e_n}{\partial\log x_i}=n.$$

Each derivative is the fraction of the nonnegative sum containing index $i$. A tiny mode can have little influence at small $n$. At $n=N$ every derivative is one. More generally if each $\widehat x_i/x_i\in[1-\delta,1+\delta]$ for $0\le\delta<1$, the ratio of the two coefficients lies between $(1-\delta)^n$ and $(1+\delta)^n$ before recurrence roundoff. For heterogeneous bounds, use the products of the $n$ smallest lower and $n$ largest upper ratios. This is a worst-case envelope. It supplies no estimate of correlations of errors across times.

**What was checked.** [Published Appendix A and Figs. 15–16](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.108.114506#page=14) compare four procedures on 12-by-12 blocks, and double versus emulated double-double and triple-double SVDs on a single configuration for the large system. The text reports individual eigenvalue errors reaching order ten percent and correlator errors below one part in $10^5$. Fig. 16 names the **logarithm** of the correlator. These error definitions are not interchangeable. For $C>0$ and $\ell=\log C$, the relative error in $C$ is $\exp(\widehat\ell-\ell)-1$. At $|\ell|=10^5$, a relative log error of $10^{-5}$ permits an absolute log error of one. The discriminating quantities are the absolute difference of logs and its change between times, or an explicitly computed relative error in $C$. The publication alone does not resolve the caption/text ambiguity.

## Statistical audit of the log-normal model

[Published §§IV A–C, Eqs. 19–26 and Appendix B](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.108.114506#page=7) analyze a positive $C$ on each field, treating the logarithm as approximately normal. Below are independent derivations under exactly independent, identically distributed $Y_i=\log C_i\sim N(\mu,\sigma^2)$, with sample count $K>1$. These assumptions should not be inferred from the quality of a GPU solve.

Let $m=E[C]=e^{\mu+\sigma^2/2}$. For the arithmetic sample mean the diagonal terms give $K m^2 e^{\sigma^2}$ and the distinct-index terms give $K(K-1)m^2$ before dividing by $K^2$. Thus

$$E[\overline C^2]=m^2\left(1+\frac{e^{\sigma^2}-1}{K}\right),\qquad
\frac{\mathrm{Var}(\overline C)}{m^2}=\frac{e^{\sigma^2}-1}{K}.$$

**Correction to Eq. 22.** The printed expression retains only the diagonal term $m^2 e^{\sigma^2}/K$. For a constant correlator it would give $m^2/K$ instead of $m^2$. Taking relative standard deviation at most one as an illustrative precision target leads to $K\ge e^{\sigma^2}-1$, compared with the paper's $e^{\sigma^2}/2$ heuristic. Neither criterion proves a finite-sample normal approximation. The qualitative exponential difficulty of direct averaging at high variance survives.

The alternative estimator uses $\widehat L=\overline Y+s_Y^2/2$ with the sample variance denominator $K-1$. By independence of the Gaussian sample mean and sample variance, and $(K-1)s_Y^2/\sigma^2\sim\chi^2_{K-1}$,

$$E[\widehat L]=\log m,\qquad \mathrm{Var}(\widehat L)=\frac{\sigma^2}{K}+\frac{\sigma^4}{2(K-1)}.$$

This explains why an error in the argument about the direct mean does **not** by itself invalidate the log-based energy estimator. Differences of $\widehat L$ are unbiased for differences of population log means under the model. They require cross-time covariance. For a forward decay $C(t)\propto e^{-Et}$, $aE=L(t-a)-L(t)$ with times in physical units. Eq. 26 prints the reverse log ratio with unit time steps. On the backward side of a periodic lattice the sign reverses. The fit windows include both sides. Reproducing positive energies requires making the orientation or folding convention explicit. The printed ratio alone does not establish how the analysis code treated it.

For the amplitude, exponentiation adds a different issue. Integrating the Gaussian and chi-squared factors gives

$$E[e^{\widehat L}]=e^{\mu+\sigma^2/(2K)}
\left(1-\frac{\sigma^2}{K-1}\right)^{-(K-1)/2},\qquad \sigma^2<K-1.$$

Outside this domain the idealized unbounded log-normal model gives an infinite expectation for this plug-in amplitude. This statement concerns repeated samples from that model. It says nothing about divergence of a finite-lattice QCD observable. Avoid exponentiating merely to take the log again.

Normality tests and the noisy third-cumulant comparison at $n=6000$ are evidence at the available statistics. They do not bound every omitted cumulant or rare tail. A mixture with a small weight $\epsilon$ at a much larger log value $b$ can have no such observation with probability $(1-\epsilon)^K$ while shifting the mean by $\epsilon(e^b-m)$. This family illustrates non-identifiability without additional tail information. No mixture weight is being assigned to the published ensembles. For serially correlated fields use the relevant [joint autocorrelations](statistics-and-master-fields.md).

## What transfers to the equation of state?

[Abbott et al., subsequent analysis, Eqs. 1–11, Table I and supplement](https://arxiv.org/pdf/2406.09273#page=2) explicitly inherit the polynomial algorithm and log analysis from ref. 19. Four clover ensembles now include $72^3\times192$ and $96^3\times192$ at $a\simeq0.070$ fm. They use the energies in a low-temperature approximation $\sum_{n=0}^{n_{\max}}\exp[-\beta(E_n-\mu_I n)]$ and vary $\mu_I$ as input. The earlier analysis differentiates energy with respect to charge. Finite charge range, suppression of excited and nonmaximal projection states, plateau choice and interpolation or extrapolation are additional uncertainties. A dominant charge within range does not alone bound a finite-temperature tail.

[Direct scans and comparisons at finite isospin](isospin.md) give a second set of physics constraints. [Brandt, Cuteri and Endrődi](https://arxiv.org/pdf/2212.14016#page=4) instead introduce isospin chemical potential in a rooted staggered action, simulate with a pion source and extrapolate that source to zero, using density to construct thermodynamic quantities. Their convention places onset at $\mu_I=m_\pi/2$. The charged-pion convention above places it at $m_\pi$. Compare the same quark chemical-potential difference before interpreting disagreement. Direct simulations shift the expensive work toward generation, low modes and reweighting across parameter values. The positive measure for isospin or the distinct two-color setting in [this review of QCD-like theories](https://arxiv.org/pdf/2607.04624) does not establish a positive-weight algorithm at real baryon chemical potential in three-color QCD.

The consequential implementation comparison is the total cost for a stated range of charges or chemical potentials at controlled errors. One SVD serves all charges but its output is strongly correlated. Parallelizing different charges by repeating the same SVD wastes that reuse. If matrices fit, splitting independent configurations or times is a natural candidate. If inputs are already distributed, compare redistribution with a distributed factorization and count all workspaces and recovery of the physical covariance.
