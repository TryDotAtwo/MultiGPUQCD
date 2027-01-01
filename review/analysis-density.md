# Finite density as a test of what a library may change

[Comparative review](synthesis.md) · [Many sources](analysis-many-sources.md) · [Sampling and assignment](design-chain-allocation.md)

Finite density supplies a stringent test for a general library because a cheaper calculation can preserve the operator while changing the random estimator, preserve every measured derivative while changing the inferred pressure, or preserve the bulk pressure within errors while moving an inferred singularity. Each change needs different evidence. The practical priority emerging from these cases is to distinguish **which output must be invariant** before counting repeated solves or choosing a distribution across GPUs.

## 1. Which algorithm is a competitor?

| Requested result | Direct alternatives supported by the review | Where comparability ends |
|---|---|---|
| Derivatives at zero chemical potential | Sparse inversions organized as trace trees, two-sided contractions or triangular recurrences. Reduced spectra can supply many derivatives on one field. | Fix the charge path, action prescription, trace list, noise law and subtraction. Linear and exponential couplings have different finite-spacing terms. |
| Canonical coefficients or values at many imaginary angles | Reduced determinants, Fourier projection, center averaging, separate or extended angle ensembles. | Fix rooting, charge labels, angular mesh and normalization. Fourier analysis of a derivative of log pressure does not return canonical partition coefficients. |
| Real-axis pressure and response | Direct sign or phase ensembles, zero-density reweighting, continuation, constrained windows and complex Langevin. | Validate overlap, drift, truncation, finite size, observable and derivative path separately. A successful comparison at one temperature does not set a safe interval elsewhere. |
| Critical structure | Finite-volume zeros, poles of a continuation, entropy contours, scaling of an inferred edge. | These objects require different limits. Matching low orders cannot certify an endpoint. |
| Strong-coupling or weak-coupling limits | Tensor blocking or a linearized pairing eigenproblem. | Both change the physical approximation. Neither substitutes for a full finite-coupling dynamical ensemble. |

### A controlled reduction in work and two weaker comparisons

On a fixed gauge field with $z=a\mu_q$ and chemical charge factors $\pm1,\pm3$ on the temporal hops, the exponential HISQ prescription gives $M_{j+4}=10M_{j+2}-9M_j$ for derivatives $j\ge1$. The onsite mass prevents extending that identity blindly to zero. The [MILC and SIMULATeQCD paths](taylor-paths.md) use different matrix normalization, parity reconstruction and output conventions. A deflated initial guess does not supply a separate low-mode trace. Surrounding gathers and contractions need their own residency accounting.

| Algebraic task | Count and status | Implication |
|---|---|---|
| Inspected MILC sixth-order straight-line path | 105 calls in the traced calculation. [A forward construction](taylor-words.md) uses 15 solved fields for the specified fixed-noise log samples and inverse-derivative vectors. | Sevenfold reduction in the **number** for that reference path in exact arithmetic. Sharp only in the stated formal forward model. No elapsed-time result and no guarantee of bitwise sample equality with inexact solves. |
| Separate trace classes through six plus inverse observables | [Ten-solve construction](taylor-cuts.md) uses seven forward and three adjoint applications for 31 cyclic classes plus two outputs. A presentation reports 33 traces in ten calls. | Compatibility of counts does not identify the historical word list. A cyclic rotation preserves the trace but can change a random quadratic form. |
| Combined log derivatives and inverse series | [Triangular propagation](taylor-series.md) needs six solves through log order six, seven including the sixth inverse coefficient, or eight through log order eight alone. | This can be a stronger comparator when only the expected combinations are fixed. It cannot be credited as a drop-in reproduction of every trace sample. The older 20-inversion order-eight construction targets separate words. |

For $A_j=M^{(j)}(0)/j!$, $R=A_0^{-1}$, take $x_0=R\eta$ and $x_k=-R\sum_{j=1}^k A_j x_{k-j}$. Matching powers proves the inverse recurrence. Jacobi's identity gives the log coefficient from $\eta^\dagger\sum_{j=1}^k jA_jx_{k-j}$ divided by $k$ in expectation for unit-covariance noise. This shows why the log requires one fewer solved vector. It also exposes a serial dependency along order even when independent noise fields can run concurrently.

For computed coefficients define defects $f_k=\delta_{k0}\eta-\sum_{j=0}^k A_j\hat x_{k-j}$. If $R_j$ are the matrix coefficients of $M(z)^{-1}$, the exact error identity is

$$
x_k-\hat x_k=\sum_{i=0}^k R_{k-i} f_i .
$$

This follows by multiplying the residual series by the inverse series. A small residual at the last solve alone cannot certify the final coefficient. Conversely demanding the same worst-case accuracy for every intermediate does not follow from the identity. Coefficient amplification, propagated contraction errors and floating-point cancellation determine the scope. [The early study](taylor-series.md) reports a deflation loss from extra multiplies and changing iterations with the stopping normalization. Those observations are relevant even after reducing the call count.

For a cost illustration assume identical cost per call, perfect replacement of just those calls and a fraction $f$ of original time there. Then the 105-to-15 intervention gives time fraction $1-6f/7$ before extra work. For a changed estimator in independent blocks the relevant ratio is instead total block cost ratio times asymptotic variance ratio for the target. For example, seven versus fifteen equal-cost solves can tolerate a variance ratio below $15/7$ only in the solve-only model. Common field overhead drives this crossover toward one. The required variance is that of the **final combination** including correlations and gauge noise.

### Information lost at the output interface

[Trace column conventions](dense-columns.md) show why storing a mean and error by numerical operator ID is insufficient. The historical reader and the newer producer use different IDs, and summarizing destroys the pairing of noise rows. [Mixed trace products](mixed-noise.md) expose a separate normalization issue. A recurrence summing assignments of several operator types and an increasing-index sum in one fixed order have different multiplicities. They agree for powers of one operator. No amount of additional source averaging corrects a fixed combinatorial factor.

[Unequal source counts](noise-masks.md) were useful in production, including 2,000 for a noisy first trace and 500 for others in one report. A masked design needs the identities of available types on each independent row and the allowed distinct-row assignments. Separate mass streams, reused shifts, dilution and shared noise cannot be inferred from equal counts. [Exponential resummation](noise-exponential.md) then adds another distinction between unbiased coefficients, exponentiating a truncated log determinant, the full determinant ratio and taking a logarithm after ensemble averaging. Restoring biased products in a cumulant comparison moved estimates toward the direct exponential. Apparent higher-order physics can therefore have a stochastic explanation.

**Keep** the trace expression, definition of the derivative variable, normalization, source identities and joint estimator through the distributed reduction. **Reconsider** a producer that emits all intermediates by default. **Exclude** treating equality of means as equality of paired samples when the next operation multiplies or exponentiates them.

## 2. When a dense spectrum can replace many sparse operations

For a reduced order $d$ and $M$ angles, direct dense factorizations can cost order $Md^3$ after reduction. A full general eigensolve costs order $d^3$ followed by order $Md$ scalar factors. These orders presume the same reduction, comparable accuracy and no special structure. They leave out construction, eigenvalue matching, memory, polynomial precision and communication. A comparison to the original sparse problem requires its own timing. With $d$ proportional to spatial volume, the cubic term grows as $N_s^9$ and one full matrix as $N_s^6$.

* [The MAGMA reconstruction](magma-reduction.md) separates the reported expensive GPU diagonalization from the hybrid reduction and host Hessenberg QR in inspected paths. The cited algebra-system reference does not identify a GPU executable. [Distributed Schur alternatives](distributed-schur.md) demonstrate parallelism on general complex Hessenberg problems, including 2,577 to 238 seconds on one to sixteen historical CPU processes at order 2,000. That is evidence for the algorithmic stage, with no QCD multi-GPU speed ratio.
* [Wilson fugacity studies](wilson-fugacity.md) show why a partial spectrum is a different contract. Ring filtering on a small reduced matrix missed inner eigenvalues even when 50 and 100 quadrature points agreed. More starting vectors and narrower rings helped. A stable answer under one refinement is insufficient to certify spectral completeness.
* [Root matching](root-matching.md) uses global pairing, a phase convention and high-precision downstream polynomial and root calculations. A retained pair list can matter as much as eigenvalues. [The unit-circle check](fugacity-phase.md) finds a factor $w^{3N_s^3}$ in the uncentered product in the examined formula. At $N_s=16$ on the stated 192-angle grid it equals one everywhere. A mesh-specific success cannot establish a generic rooting rule. Taking a modulus at real chemical potential changes the weight.

The strongest choice therefore depends on how many masses and angles reuse a certified spectrum, and whether full spectral information is required. Exact accepted columns, determinant ratios at specified angles, and all polynomial coefficients admit different competitors. A solver-only library would miss both the amortization and the high-precision bottleneck.

### Which symmetry can remove angles?

[Center orbit conditioning](center-orbits.md) averages with the orbit's conditional weights under the original measure. [Bridge strategies](orbit-bridges.md) include extended ensembles and fixed-angle chains with different normalization and overlap problems. A center-sensitive observable requires transforming the insertion as well as the weight. With two charges, [factorization of requested bins](two-charge.md) permits two length-$3M$ transforms and three products per selected bin in the derived setting. It competes with accumulating the mesh across fields before transforming. The number of bins and the need for per-block statistical reconstruction control the communication.

The center rule acts on **total** quark number. [Light-only projection](light-triality.md) can remove physical light-strange mesonic sectors. Even identical limiting real pressure does not force identical limiting zeros in the constructed example. [The imaginary HISQ generator](imaginary-hisq.md) at equal imaginary quark potentials spans a particular path. A scan at $\mu_s=0$ with nonzero light potential and one at $\mu_S=0$ use different charge conventions. Record the actual quark potentials and the map from conserved charges, including derivatives along the path.

[Replica derivatives](replica-derivatives.md) distinguish integer convolutions from fractional powers. [Aliasing and positivity](replica-alias.md) show that a positive angle function raised to a fractional power can yield a negative projected coefficient. Increasing FFT resolution may remove aliasing but cannot make that coefficient a valid input to a real logarithm. A charge cutoff, a resolved signal and a positive projected coefficient are three separate conditions.

## 3. A small uncertainty in the wrong quantity

For a real-axis ratio $m=\int B\,d\nu/\int A\,d\nu$, sampling with density $q/Q$ gives independent-sample asymptotic variance coefficient

$$
\frac{Q}{(\int A\,d\nu)^2}\int\frac{|B-mA|^2}{q}\,d\nu.
$$

The formal oracle $q\propto|B-mA|$ depends on the answer and may fail required support. Its role is to identify the relevant fluctuations. [Sign versus phase sampling](sign-ensembles.md) yields different apparent advantages for a complex mean and its real projection. [Observable-level examples](sign-observables.md) reverse the ranking even with a constant sign. On a regular zero of $A=\operatorname{Re}w$ with nonvanishing derivative numerator and smooth positive reference density, sampling $|A|$ produces a local logarithmic divergence of the derivative's second moment. This is conditional on that zero geometry. It cannot be diagnosed from the denominator error alone. With Markov sampling the lag sum of the influence variable is needed whenever the variance exists.

[Direct 2stout tests](real-density-tests.md) on $16^3\times8$ provide a more useful reference than an isolated extrapolation. Sixth-order agreement for light density reached $\mu_B/T=3$ at 160 MeV and about 1.2 at 170 MeV in the comparison. Eighth order agreed over the tested range through 3. The common tree-level correction and correlated data limit the inference. None of these results supplies a universal order for a new temperature, action or volume.

[Density-of-states windows](density-windows.md) expose parallelism across constraints. Heavy-dense LLR could resolve a phase expectation near $10^{-6}$ in one regime yet struggled near onset with oscillatory slopes where ordinary reweighting worked better. [Gaussian transport](window-transport.md) can soften a constraint from existing data under the stated common order parameter. [Window flow](window-flow.md) identifies a retained-coefficient contribution to the first missing pressure order. The unknown conditional higher derivative remains. Varying the window using the same fields supplies sensitivity evidence without independently measuring that missing term.

### The limit is sometimes information, even at unlimited arithmetic precision

[Continuation and poles](density-poles.md) compare a trajectory inferred from published Taylor coefficients, multi-point HISQ fits and high-statistics 4HEX results. Different lattice sizes, temperature domains, rational variables and fits intervene. A [3,3] analysis gave a statistical-only central estimate near $(105,422)$ MeV for $(T,\mu_B)$. The 4HEX analysis placed its 84% statement on an endpoint below 103 MeV or absence within its procedure. At 107.71 MeV, HISQ pole patterns resembled those from a noisy analytic hadron gas. Repeated choices of fit interval on the same samples cannot be counted as independent confirmation.

[Finite-angle identifiability](finite-angle-information.md) constructs distinct admissible functions agreeing on finite supplied information. Even changes at an additional imaginary angle can be exponentially suppressed in volume at fixed derivative order. This is a limitation of that information class, without excluding stronger QCD constraints. [Entropy contours](entropy-contours.md) likewise separate an effective expansion for bulk thermodynamics from a coalescence diagnostic. The decisive evidence would change the available constraints or discriminate a null model. Repeating a fit at higher floating-point precision cannot resolve an exact ambiguity.

## 4. Alternatives that change the computational graph

| Route | What survives and what changes | Consequence for distributed work |
|---|---|---|
| [Complex Langevin](complex-langevin.md) and [complex link transport](sl3-transport.md) | A stochastic adjoint solve can supply a drift across links. Gauge cooling changes nonunitarity without changing holomorphic closed traces under conjugation. Backward hops need the inverse in $\mathrm{SL}(3,\mathbb C)$. Ordinary SU(3) reconstruction need not apply. | Keep cooling, drift diagnostics, failures and adaptively accumulated Langevin time. [Machine reports](langevin-machines.md) separate a P100 solver at about 38 GFLOP/s from an approximately 80% efficiency statement on 16 Oakbridge-CX nodes with an unspecified reference. Increasing iterations during thermalization can defeat per-iteration scaling. |
| [Hot equation of state](langevin-eos.md) and [response](langevin-response.md) | The physical 2+1+1 study uses $N_t=8,10,12,16$ and the last three in a continuum fit. Several reports share a data lineage. For $z=\mu_B/T$, the temperature derivative at fixed dimensional chemical potential includes $-z\partial_z$ relative to the fixed-$z$ logarithmic derivative. | Fit covariance, temperature and density paths, and the response operator survive into the output. Good bulk agreement cannot certify a differentiated response or correct drift convergence. |
| [Strong-coupling three-color tensors](strong-coupling-tensors.md) | A direct multi-GPU 3+1 dimensional calculation uses anisotropic blocking, temporal antiperiodicity and retained dimensions 55 and 120 in the cited thermal case. | Contraction, truncation, permutation and peak intermediates replace the Dirac solve. [Distribution evidence](tensor-distribution.md) includes Ising performance plots. They cannot supply the QCD scaling curve. |
| [Finite-volume pairing](pairing-kernel.md) | Weak-coupling linearized onset is an eigenproblem with exchange symmetry. Its parameter scans and power iteration belong to a different calculation from the Langevin update even when a machine report discusses both. | Independent parameter points can use different groups. The leading admissible eigenvalue, the full spectrum and a condensate require different sectors and stopping evidence. |

### Where symmetry is strong enough to change the algorithm

For the stated staggered one-gluon kernel, [positivity and averaging](pairing-positive.md) place a leading eigenvector in a 16-component sector. [The Fourier construction](pairing-fft.md) reduces each sector to structured local products and convolutions. At the cited $8^3\times128$ geometry one complex-double reduced field occupies 1 MiB versus 16 MiB across sectors. This excludes workspaces, coefficients and all simultaneous iterates. [Positive-map bounds](pairing-bounds.md) address the leading value more directly than an eigenpair residual alone.

[Peripheral multiplicity](pairing-periphery.md) places a massless partner in another sector. [Small-mass splitting](pairing-split.md) is quadratic under the fixed-box hypotheses. A slow separation in an unrestricted iteration therefore need not be paid for a leading-value-only request when the admissible sector has been proved. It gives no uniform gap inside that sector. In the [Wilson version](pairing-wilson.md) the leading spin-momentum antisymmetry has different consequences for one and several degenerate flavors. [Projected Fourier faces](pairing-wilson-fft.md) at Wilson parameter one can require $8A$ instead of $32A$ complex entries for the specified two layers and area $A$. This is a local payload result. The required FFT transposes and sector checks still cost time.

This is the strongest type of algebraic opportunity in this part of the corpus. A proof about the desired spectral quantity removes a subspace and a possible convergence obstruction together. Commutation alone would license block diagonalization but would not identify which block contains the answer. Transferring the reduction to interacting QCD or to another observable without that proof would change the problem.

## Decisions and remaining uncertainty

1. **First distinguish three levels of equivalence.** A fixed sample, an unbiased measurement and an inferred thermodynamic limit have different admissible rewrites. For density derivatives the first comparison is the 15-solve construction against the actual repeated-call path. When samples may change, compare against the triangular recurrence and the strongest existing trace tree at equal final covariance, retaining source generation, correction, intermediate memory and reductions. If existing production already shares the relevant work, the 105-call count provides no headroom estimate for it.
2. **Choose between parameter reuse and independent groups from the requested domain.** A full reduced spectrum is plausible when many values on the same field justify it and root handling is controlled. Sparse solves or selected coefficients are stronger alternatives when reuse is short, the dense workspace does not fit or only a local derivative is needed. A measured advantage requires the complete reduction, host stages, precision and subsequent observable. No general GPU crossover follows from cubic arithmetic.
3. **Do not spend a statistical budget on an identification problem.** Separate removable solver error, stochastic fluctuations, overlap and unknown continuation terms. Where fits share data, retain correlations. When admissible alternatives remain indistinguishable under the existing observation map, a useful new observation must separate them. If only a different physical limit would do that, report the unresolved limit.

These decisions use existing measurements and analytical restrictions. The high-leverage unknowns are paired variance for the rewritten contractions, actual numbers of compatible angle consumers, and how much full campaign time survives outside the accelerated stage. No published timing in this comparison settles all three.
