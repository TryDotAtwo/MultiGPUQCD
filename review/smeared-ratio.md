# What do the lattice comparisons with the inclusive hadronic cross section resolve?

[Review](README.md) · [Spectral functionals](spectral-span.md) · [Noise and resolution](spectral-noise.md) · [HVP tails](hvp-tail-record.md)

Two groups compared a Gaussian average of the hadronic $R$ ratio with the KNT19 compilation. One found a local discrepancy around the $\rho$, the other agreement there. The width, flavour content, omitted contractions, cutoff treatment and reconstruction differ. This is a useful case where **even the same experimental reference and nearly the same nominal resolution do not give a comparison of methods at fixed input**.

## The observable and the data already on hand

For the electromagnetic current and the zero-temperature normalization of [Alexandrou et al., Eqs. 1–3](https://arxiv.org/pdf/2212.08467v2#page=2),

$$
V(t)=\frac{1}{12\pi^2}\int_0^\infty d\omega\,\omega^2 R(\omega)e^{-\omega t},
\qquad
R_\sigma(E)=\int_0^\infty d\omega\,G_\sigma(E-\omega)R(\omega).
$$

Here $R$ divides the inclusive hadronic annihilation cross section by the pointlike massless muon-pair cross section. The Gaussian is normalized on the real line. Its standard deviation is $\sigma$. A Gaussian centred on the resonance collects strength well outside it.

* [Hansen, Lupo and Tantalo](https://arxiv.org/pdf/1903.06476) fix the desired smearing first. A weighted sum of Euclidean data approximates the corresponding kernel, with a penalty for large propagated uncertainty. At fixed target it is meaningful to compare different volumes. Narrowing the kernel at fixed volume eventually probes a discrete set of levels. [Hashimoto, §§4–6](https://arxiv.org/pdf/2609.02239#page=8) discusses the very different consequences of this limitation for integrals and for narrow structures.
* [The ETMC materials section and Table I](https://arxiv.org/pdf/2212.08467v2#page=3) identify **the same correlators** as in [the short and intermediate time-window calculation](https://arxiv.org/pdf/2206.15084). This is another use of existing gauge fields and propagator information. It changes the weighting and the numerical difficulty. It does not yield a statistically independent confirmation of those windows. The ensembles are B64, B96, C80 and D96, with three spacings and two spatial volumes at the coarsest. The twisted-mass and Osterwalder–Seiler regularizations have a common continuum target.
* KNT19 supplied data and a covariance matrix. A multivariate bootstrap was integrated against the same family of Gaussians. Overlapping bins share the experimental input and the lattice correlators. Pointwise pulls cannot be added as independent pieces of evidence.

## Four stages of the comparison

| Source | Quantity and treatment | What the result supports |
|---|---|---|
| [ETMC, 2023, Figs. 4–6](https://arxiv.org/pdf/2212.08467v2#page=5) | Isosymmetric four-flavour calculation including connected and disconnected terms. Widths 0.44, 0.53 and 0.63 GeV. The budget separates reconstruction plus statistics, cutoff and volume effects. | About 2.5% excess, roughly three standard deviations, near $E=0.8$ GeV for $\sigma=0.63$ GeV. The authors discuss the size of a correction needed to account for it. They did not compute QED and strong isospin breaking for this bin. |
| [Margari et al., LATTICE2025, §§3–5](https://arxiv.org/pdf/2603.19070#page=4) | Blinded **light connected** component. Four spacings including the additional E112, more statistics and low-mode averaging. $E=0.3$–1.2 GeV and widths 0.4, 0.3 and 0.2 GeV. B64 and B96 check volume dependence. | [The quoted uncertainty of about 1%](https://arxiv.org/pdf/2603.19070#page=8) is at 0.77 GeV for width **0.4** GeV. The peak remains visible at **0.2** GeV. These statements refer to different widths. The full result including strange, charm and disconnected pieces was still planned. |
| [Saccardi et al., LATTICE2026](https://indico.global/event/16565/contributions/161687/) | Fermilab Lattice and MILC, $2+1+1$ HISQ programme. Mock isovector correlators include taste breaking and finite volume, with reconstruction adapted for staggered oscillations. | The conference abstract describes closure on mock input. This tests how well a known target is recovered and leaves the physical discrepancy undecided. |
| [Wang et al., χQCD, November 2026, Table I and Fig. 7](https://arxiv.org/pdf/2611.27586v1#page=5) | Overlap valence on five RBC/UKQCD domain-wall ensembles. Connected light and strange, omitting charm and quark-line disconnected terms. Bayesian spectral reconstruction followed by Gaussian smearing. | At width 0.6 GeV they find agreement below 1.2 GeV and above 2 GeV up through 2.5 GeV. They see higher lattice values between these regions. Their suggested explanation involving disconnected terms remains conditional. The appendix also shows 0.5 and 0.7 GeV. |

A small discrepancy in the ensemble record matters for reuse. [Table 1 of the proceedings](https://arxiv.org/pdf/2603.19070#page=4) prints $96^3\times196$ for B96. Both [the earlier Table I](https://arxiv.org/pdf/2212.08467v2#page=3) and [the later ETMC HVP tables](https://arxiv.org/pdf/2610.22224#page=7) give temporal extent 192. The printed 196 alone is weak evidence for another ensemble.

## Why the two published comparisons can look different

**The kernel convention matters near threshold.** For the real-line Gaussian in ETMC Eq. 1 the integral over positive output energies at a fixed input $\omega$ is $\Phi(\omega/\sigma)$, where $\Phi$ is the standard normal cumulative distribution. [Wang et al., Eqs. 7–9](https://arxiv.org/pdf/2611.27586v1#page=2) require unit area on the positive output domain in the peak-area argument. [Their appendix](https://arxiv.org/pdf/2611.27586v1#page=7) also requires negligible leakage for a local integral. The width by itself does not specify the boundary convention. This observation does **not** establish a normalization error or quantify its effect on Fig. 7. Both studies describe applying the same kernel within their own lattice and experimental comparison.

**The estimator changes.** χQCD uses a maximum of a posterior density for the spectrum with the full correlator covariance. The input starts at $t/a=1$ and ends around 1.5–2.3 fm. [Numerical details](https://arxiv.org/pdf/2611.27586v1#page=3) give 4,000 energy points over $[-10,25]$ GeV, the negative region for numerical stability. For $R_\sigma$, [Fig. 5](https://arxiv.org/pdf/2611.27586v1#page=5) explores constant default models from 0.6 to 20. The assigned variation is half the difference between 0.6 and 6 with central model 2. The observed stability below about 1.8 GeV is specific to this family. The reconstruction already has a finite intrinsic width before Gaussian smearing. Uniqueness of a regularized estimate supplies no uniqueness theorem for the underlying spectrum.

**Volume and spacing are separate tests.** The χQCD volume series has $a\simeq0.194$ fm, spatial lengths 4.656, 6.208 and 9.312 fm, with 232, 134 and 47 configurations respectively. Their cutoff comparison uses 48I and 64I at about 0.114 and 0.084 fm. Below 1.52 GeV the central estimate uses a two-spacing linear extrapolation in $a^2$. Above it they use 64I. The absolute spacing difference enters the systematic throughout. This explains the change in the error band at 1.52 GeV. They resolve no volume effect on the smeared result at this precision. For a different observable, the [integrated peak estimate](https://arxiv.org/pdf/2611.27586v1#page=4) gives $f_\rho=0.1433(13)(57)$ GeV, with the larger error from volume. The approximately 1% statistical precision of that integral carries no implication of 1% resolution of the line shape.

**A different inverse question.** [Davier et al.](https://arxiv.org/pdf/2308.04221) asked which modifications to a data-driven spectrum could reconcile the full leading HVP, an intermediate time window and running between spacelike virtualities 1 and 10 $\mathrm{GeV}^2$. The lattice running was preliminary. A common increase around 5% in the peak contributions could achieve agreement in their model. This conditional adjustment and a roughly 2.5% excess in a broad Gaussian integral have different denominators. Neither identifies a detector bias.

## Computing record

[ETMC's acknowledgments](https://arxiv.org/pdf/2212.08467v2#page=6) explicitly credit QUDA and resources including JUWELS Booster, JURECA, SuperMUC and Piz Daint. [χQCD](https://arxiv.org/pdf/2611.27586v1#page=6) credits the Southern Nuclear Science Computing Center and the shared RBC/UKQCD fields. Neither attribution partitions costs among generation, propagators and subsequent inference. The narrower ETMC resolution is a result about the observable, with changed statistics and low-mode treatment. It supplies no matched measurement of multi-GPU scaling.
