# Nonlocal nucleon structure from the same propagators

[Gluon distributions](gluon-distributions.md) · [Local moments](mellin.md) · [Distillation](distillation.md) · [Disconnected loops](loop-queries.md) · [Corrected measurements](corrected-measurements.md)

For a straight spatial Wilson line the basic quark observable involves a matrix element of $\bar\psi(0)\Gamma W(0,z)\psi(z)$ in a hadron with momentum $P$. The lattice data cover a finite set of momenta, separations and Euclidean times. A count of these data is distinct from the number of solves, and neither count measures the resolution in the momentum fraction $x$.

[Ji's large-momentum construction](https://arxiv.org/pdf/1305.1539) and [Radyushkin's pseudo-distributions](https://arxiv.org/pdf/1705.01488) organize the information differently. The quasi distribution uses a spatial Fourier transform at fixed large momentum with matching to a light-cone distribution. Short-distance factorization of pseudo-distributions organizes matrix elements at spacelike separations in terms of Ioffe time $\nu=P_z z$ up to the sign convention. Boosted hadrons enter both methods. [Constantinou and Cichy](https://arxiv.org/pdf/2608.00251) review their finite-momentum and finite-distance corrections, Wilson-line renormalization, perturbative matching and the inverse problem. The same nonlocal matrix elements can support both analyses.

## When two publications share a measurement

[Alexandrou et al., Eq. 14 and Table II](https://arxiv.org/pdf/1902.00587#page=8) and the [pseudo-distribution analysis by Bhat et al., Table I](https://arxiv.org/pdf/2005.02102#page=5) use a two-flavour maximally twisted clover ensemble at $m_\pi=130.4(4)$ MeV, $a=0.0938(2)(3)$ fm and $48^3\times96$. For the unpolarized $\gamma^0$ insertion the measurement record at source–sink separation $12a$ is as follows.

| Boost, GeV | Configurations | Reported measurements | Relation to the quasi analysis |
|---:|---:|---:|---|
| 0 | 20 | 320 | Additional |
| 0.28 | 19 | 1,824 | Additional |
| 0.55 | 18 | 1,728 | Additional |
| 0.83 | 50 | 4,800 | Reused |
| 1.11 | 425 | 38,250 | Reused |
| 1.38 | 811 | 72,990 | Reused |

The additional low momenta give access to more pairs $(P_z,z)$ and the rest-frame normalization. Their better signal allowed fewer samples at similar reported precision. Treating the two publications as independent high-momentum determinations would count the same observations twice.

The quasi study distinguishes **solver calls used in a correction** from **source positions counted in the measurements**. At the two highest momenta it reports one high-precision and sixteen low-precision solves per configuration in the covariant approximation averaging prescription. The relative residuals were $10^{-10}$ and $2\times10^{-3}$ with adaptive multigrid. The authors report a correlator correlation coefficient of at least 0.999 and compare with fifteen accurate solves. Their measurement count uses fifteen source positions and six orientations, giving $811\times15\times6=72{,}990$ at the highest boost. The coarser solve tolerance is supported by a correction and this particular comparison. It is not an accuracy tolerance on the PDF. The stated excited-state check at $12a$ was at a statistical precision around 10%.

## Momentum coverage depends on how the state is created

* [Joó et al., Table 1 and §3.1](https://arxiv.org/pdf/1908.09771#page=11) used three $2+1$ clover ensembles. The $24^3\times64$ and $32^3\times96$ ensembles at $m_\pi\simeq415$ MeV had 2,147 and 2,560 configurations, the latter from ten streams of 256. The $32^3\times64$ ensemble near 390 MeV had 417. Holding the momentum-smearing parameters fixed let them extract several momenta without additional inversions. This statement depends on the interpolator and momentum range.
* [Egerer et al., §III, Eq. 13 and Table I](https://arxiv.org/pdf/2107.05199#page=5) use 349 configurations, four sources, $32^3\times64$, $a\simeq0.094$ fm and $m_\pi\simeq358$ MeV. Their distillation calculation uses one unphased basis and two oppositely phased bases, each with 64 eigenvectors. Different boosts can share a basis. The [software statement](https://arxiv.org/pdf/2107.05199#page=31) names Chroma, QUDA, QDP-JIT and QPhiX. It does not assign a device count to one matrix element.
* [Reitinger et al., Tables 1–2 and Fig. 5](https://arxiv.org/pdf/2606.02447#page=12) compare three source constructions on open-time-boundary CLS clover ensembles H102, S400 and N203. Respectively the pion masses are 354, 354 and 348 MeV, the boosts 2.7, 2.5 and 2.4 GeV and the boosted measurement counts 800, 800 and 200. They used QUDA through PyQUDA for I/O, smearing and inversions. The authors find a roughly tenfold variance reduction for normalized bare isovector matrix elements with kinematically enhanced interpolators at matched statistics. They check excited states and consistency of the extracted matrix elements. The rest-frame normalization uses only the conventional interpolator.
* In the [same work, §2.2 around Eq. 2.13](https://arxiv.org/pdf/2606.02447), the authors separately explain a factor of two in the number of propagator inversions when **both** kernels select $\gamma^+$. They show a counterexample for the mixed $\gamma_t,\gamma^+$ choice. The reported variance, component count and equivalent statistics describe related parts of one calculation. Multiplying the factors into a multi-GPU speedup would count overlapping benefits and omit the other stages.

## A source-level example of the analysis step

The [PartonKit analysis task](https://github.com/CEgerer93/PartonKit/blob/4e485d827c592b550fcef5b6d71ec04b18c39ac9/src/PartonKit/tasks/form-pITD.py#L33-L54) reads fitted amplitudes in HDF5. It forms one reduced amplitude with its own normalization and another with a different reference amplitude. The [key construction](https://github.com/CEgerer93/PartonKit/blob/4e485d827c592b550fcef5b6d71ec04b18c39ac9/src/PartonKit/util/pitd_util.py#L625-L655) selects a boosted matrix element, a local reference, a zero-momentum reference and the common origin. In the same-amplitude case the structure is

$$
\mathfrak M(P,z) =
\frac{M(P,z)/M(P,0)}{M(0,z)/M(0,0)}.
$$

The [implementation](https://github.com/CEgerer93/PartonKit/blob/4e485d827c592b550fcef5b6d71ec04b18c39ac9/src/PartonKit/util/pitd_util.py#L732-L763) combines complex samples, optionally uses the opposite momentum and displacement with conjugations, and forms the double ratio within each jackknife sample. It [estimates the uncertainty](https://github.com/CEgerer93/PartonKit/blob/4e485d827c592b550fcef5b6d71ec04b18c39ac9/src/PartonKit/util/pitd_util.py#L835-L850) across these ratios and [stores](https://github.com/CEgerer93/PartonKit/blob/4e485d827c592b550fcef5b6d71ec04b18c39ac9/src/PartonKit/tasks/form-pITD.py#L120-L132) both summary values and jackknife data. Index alignment of the four samples therefore matters. This is inspectable analysis code. Its presence does not identify the script or revision used in the ETMC studies.

A second distinction appears in [window observables for PDFs, Figs. 2–4](https://arxiv.org/pdf/2505.22795). The authors first test a reconstruction from synthetic data against a known distribution and then apply it to lattice transversity data at 358 MeV. An integral over a window and a pointwise value constrain different aspects of the distribution. Recovering a weighted integral accurately in the synthetic study cannot establish pointwise precision in the lattice calculation.

The papers document large statistical workloads and specific software use. The matched evidence here ends before a common time per physical PDF uncertainty at a specified $x$, including matching, renormalization and extrapolation across ensembles.