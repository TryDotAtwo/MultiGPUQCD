# What a direct comparison at real density validates

[Review](README.md) · [Sign and phase ensembles](sign-ensembles.md) · [Noise in an exponential](noise-exponential.md) · [Density poles](density-poles.md)

## A same-discretization test

[The 2stout equation-of-state comparison, Figs. 1–3 and outlook](https://arxiv.org/pdf/2208.05398) compares several quantities in the same physical-mass, tree-level improved, $16^3\times8$ setup. Chemical potential is applied to the light quarks with $\mu_s=0$. Write $z=\mu_B/T$. The authors use two constructions of the pressure difference from phase-quenched samples, compare with reweighting from zero, and also use imaginary chemical potentials for temperature-shift fits. They apply a common tree-level correction dividing the pressure difference and light density by 1.28. The stated temperature scan and the separate zero-density samples differ. The latter are listed as 140, 150, 160 and 170 MeV. Agreement of several estimates on these small boxes provides a reference over the scanned range, subject to the common lattice definition and correlations among estimates.

| Approximation | Reported comparison to the direct data |
|---|---|
| Taylor through fourth order in pressure | Light density at the largest two $z$ values is low below about 150 MeV and high above it. |
| Through sixth order | Agreement to $z=3$ at 160 MeV but only to about 1.2 at 170 MeV in the quoted comparison. |
| Through eighth order | Agreement over the tested range through $z=3$. |
| Temperature shift of density normalized by its Stefan–Boltzmann value through $\lambda_4$ | Also agrees through $z=3$. This representation uses thermodynamic coefficients through sixth order. Shifting the density divided only by $z$ at order $\kappa_4$ leaves a high-temperature discrepancy. |
| Exponential of truncated derivatives on each field | The second-order truncation stays close, but adding terms stops improving the comparison beyond roughly $z^2=4$. |

The last comparison uses reduced matrices to determine the field derivatives without random-source noise. Distinct-source corrections cannot explain away the observed deterioration. The temperature-shift route needs its own data or fits. Replacing an eighth-order derivative by a lower-order input does not on its own establish a speedup.

## Reconciling different convergence claims

[The independent comparison using HotQCD data, Secs. 4–6](https://arxiv.org/pdf/2303.12063#page=9) uses physical $2+1$ HISQ, $32^3\times8$ and 500 Gaussian volume sources per field for the derivatives through six. It uses exponential couplings through four and the linear prescription above. At 135, 157 and 176 MeV the resummed estimates from order four were consistent with the Taylor estimates for sixth and eighth **baryon cumulants**. They reported a discrepancy in the eighth isospin cumulant, reduced at order six. Agreement of a few coefficients generated around zero can coexist with a poor finite-$z$ function. This is a different test from comparing direct pressure and density, on a different box, prescription and action.

[A functional renormalization group comparison](https://arxiv.org/abs/2403.06770) found little improvement of the temperature-shift or Padé series over Taylor in the expansion orders of its low-energy model. This is another reason to specify the test. The analytic structure of that model, the adopted transformation and a requirement to match a direct curve at finite order need not reproduce the ordering in the lattice comparison.

The log of a field determinant has singularities at that field's zeros. The log of the averaged partition function can have zeros of the average in quite different places. A minimal example takes two positive real-axis weight ratios $1+p(\cosh z-1)$ and $1+q(\cosh z-1)$ with $0<p<q<1/2$. Their equal mixture has the same form with $(p+q)/2$. Each log first encounters a zero with $\cosh z=1-1/p$, $1-1/q$ or $1-2/(p+q)$, respectively. The three distances differ. This illustrates a possible limitation of per-field expansion, not a diagnosis of the numerical threshold above. [The direct study's outlook](https://arxiv.org/pdf/2208.05398#page=5) frames determinant zeros as a possible explanation.

## What happens at lower temperature?

[The study of the rooted light density, Figs. 2–6](https://arxiv.org/pdf/2308.06105) adds several discriminating observations. [The Lattice 2023 presentation](https://inspirehep.net/files/28943ae362858347c36d9e35e99a102b) is a companion account.

1. At 130 MeV on $16^3\times8$ with 2stout, continuing the rooted determinant along the real direction gives a rapid increase of light density around $\mu_q=m_\pi/2$. The phase-quenched pion threshold is a separate physical effect. Similar curves alone do not identify the singularity.
2. With four degenerate flavors at $m_\pi=260$ MeV, 100 MeV and $12^3\times8$, the authors used reduced spectra from about 900,000 configurations. Giving all four the same chemical potential avoids rooting and Taylor agrees with reweighting within growing errors. Turning it on for two flavors requires rooting and restores the sharp discrepancy. The charge assignment also changes, and the four-flavor signal deteriorates near the interesting region.
3. On the **same** $12^3\times8$ 2stout ensemble at 130 MeV in Fig. 6, geometrically matching eigenvalues removes the rapid rise and improves agreement of order-eight Taylor with full reweighting. This changes the definition at finite spacing. It does not just speed up the same estimator.
4. With physical masses, $LT=2$, 130 MeV and 4HEX at $N_t=6,8,10$, the discrepancy decreases on finer lattices. At $N_t=8$ it is smaller with 4HEX than with 2stout. The authors report difficulty fitting a controlled continuum extrapolation. These observations support a taste-related artifact without determining a common continuum limit.

The analysis includes pressure derivatives through twelfth order. It presents evidence for a nonanalytic term at zero, including a proposed essential-singularity form. [The qualifications in Sec. V](https://arxiv.org/pdf/2308.06105#page=7) are important. A finite sample has individual determinant branch points. The proposed accumulation concerns an infinite-statistics limit. Numerical agreement with a particular form does not establish it uniquely. A function such as $\exp(-b/z^2)$ for $b>0$, extended by zero at real $z=0$, illustrates why all real derivatives there can miss a term. The Taylor series of the smooth part can have positive radius and still fail to represent the full function. This distinction is independent of precision on GPUs.

The [matching construction and its execution cost](root-matching.md) and [which flavor symmetry can remove polynomial coefficients](light-triality.md) should be specified separately before comparing zeros across methods.
