# Doubly charmed tetraquark spectroscopy and the left-hand cut

[Three-particle analysis](three-resonances.md) · [Distillation and local operators](distillation.md) · [QUDA-LapH in source](distillation-code.md) · [TwoHadronsInBox](quantization-software.md) · [Potential and spectrum approaches](two-baryon-spectrum.md)

In the isoscalar $J^P=1^+$ channel the question is where the $T_{cc}^+$ pole lies relative to $DD^*$ and on which sheet of the amplitude. At several simulated masses the $D^*$ is stable under strong decay. At the physical point $DD\pi$ is open. A negative real energy relative to $DD^*$ does not distinguish a bound pole, a virtual pole and a complex pole below threshold.

[Du et al.](https://arxiv.org/abs/2303.09441) traced a particularly important ambiguity to the logarithmic branch point from partial-wave projection of one-pion exchange. A Taylor expansion of $p\cot\delta$ around threshold can reach a nearby singularity before reaching the inferred pole. In addition, using the ordinary two-body finite-volume relation at the cut is problematic. A higher-order polynomial in the final continuation would address neither the missing branch cut nor the finite-volume step. [Sharpe's review, §3.3](https://arxiv.org/abs/2601.04147) discusses the distinction.

## What changed when existing levels were reanalyzed?

**CLS, about 280 MeV.** [Padmanath and Prelovšek, Eq. (5)](https://arxiv.org/pdf/2202.10110) used 255 configurations at spatial size 24 and 492 at 32, with 60 and 90 distillation vectors and two charm masses. They assign correlator work to Athene2 in Regensburg and cite TwoHadronsInBox. In the heavier charm case their effective-range analysis gave a virtual pole at $-9.9^{+3.6}_{-7.1}$ MeV relative to threshold.

[Meng et al., Eqs. (7)–(9) and Table I](https://arxiv.org/pdf/2312.01930#page=4) fit finite-volume energies in a plane-wave effective field theory. They include partial-wave mixing without partial-wave truncation of the exchange term. At their reference cutoff of 0.9 GeV, the contact fit yields $-10.6(4.4)$ MeV and $\chi^2=5.52$ for six degrees of freedom. Adding pion exchange yields $-6.6(1.5)-i\,4.0(3.7)$ MeV and $2.95$ for six degrees of freedom. Their uncertainty analysis still permits two virtual poles. The separately fitted exchange and contact problems need not assign an identical analytic structure to a statistically acceptable set of levels.

[Collins et al.](https://arxiv.org/abs/2402.14715) varied the **heavy** mass at fixed pion mass across five charm masses. In their effective description the complex conjugate poles near physical charm become two virtual poles at the largest simulated heavy mass. A bound state at still larger mass is an extrapolation. This path through parameter space differs from decreasing the light-quark mass.

**Hadron Spectrum, about 391 MeV.** [Whyte, Wilson and Thomas, Tables III–IV and conclusions](https://arxiv.org/pdf/2405.15741) studied coupled $DD^*$ and $D^*D^*$ on three anisotropic $N_f=2+1$ volumes. Their original estimate $3834(31)$ MeV for the lower virtual pole is the center and uncertainty of an envelope across parametrizations. It lies about 62 MeV below threshold. The authors explicitly warn that the omitted exchange cut begins about 18 MeV below threshold and that the pole would lie on it.

| Spatial side | Configurations | Time sources at rest / in motion | Distillation vectors |
| ---: | ---: | ---: | ---: |
| 16 | 478 | 8 / 8 | 64 |
| 20 | 288 | 4 / 3 | 128 |
| 24 | 553 | 4 / 3 | 160 |

The original analysis lists Chroma, QUDA, QUDA-MG, QPhiX, MG PROTO, QOPQDP and Redstar. Even the very similar [isotensor three-pion study](three-resonances.md) uses different numbers of configurations or sources on these geometries. Transferring a campaign cost by geometry alone would miss that difference.

[Lachini and Briceño, spectrum analysis and supplement B](https://arxiv.org/html/2607.19009v1) reuse **36 levels below the second threshold**. Their treatment follows [Baião Raposo et al.](https://arxiv.org/abs/2502.19375), isolating short-distance information and restoring the exchange contribution through integral equations. Three comparisons matter.

1. For this spectrum subset, turning off the exchange coupling gives a virtual pole near 3870 MeV, with seven parameters and $\chi^2/N_{\rm dof}=1.68$. This subset result is the closer control for the effect of exchange. The earlier 3834 MeV result also changed the fit domain and analysis.
2. With exchange, three to five parameters give $\chi^2/N_{\rm dof}$ near one. Their preferred fit gives $27.98/31$ with four short-range parameters and $g=12.57(33)$. The Akaike average gives $g=11.8(7)$, including variation over parametrizations. The same symbol in heavy-meson chiral conventions has a different normalization, discussed explicitly in their conclusions.
3. A complex second-sheet pole occurs throughout the tested exchange parametrizations. [Eq. (4) and footnote 5](https://arxiv.org/pdf/2607.19009#page=3) give $3854(15)-i\,55(14)/2$ MeV, while the prose immediately following gives $54(14)$ MeV for the coefficient conventionally called the width. The one MeV difference is internal to v1. The authors warn against interpreting either value as an ordinary on-shell decay width below threshold. Moving the exchanged pion toward 300 MeV while keeping the coupling and short-range parameters fixed gives a conditional trajectory.

This reanalysis adds information without a new set of gauge configurations or Dirac solves. Its energy window also excludes a remeasurement of the second pole near $D^*D^*$.

## Which new measurements bear on the ambiguity?

[Hansen, Romero-López and Sharpe](https://arxiv.org/abs/2401.06609) treat $DD\pi$ explicitly. A bound $D^*$ enters through the $D\pi$ subsystem. [Dawid, Romero-López and Sharpe](https://arxiv.org/abs/2409.17059) solve infinite-volume integral equations and take the $D^*$ pole residues to obtain $DD^*$ amplitudes. They compare to earlier 280 MeV phase-shift information and spectra. The complex pole pair is sensitive to the three-particle K matrix. This example and the effective theory analysis reuse lattice information and cannot be counted as independent ensembles.

[Alharazin et al., Table 1 and §§3–4](https://arxiv.org/pdf/2602.17204#page=4) use new CLS volumes X252 and X253, $36^3\times128$ and $40^3\times128$, $a\simeq0.064$ fm and $M_\pi\simeq280$ MeV. The $O(a)$-improved Wilson calculation uses **QUDA-LapH** with 48 and 64 eigenvectors and [position-space sampling](https://arxiv.org/abs/2510.26459) for tetraquark correlators. The resource statement names UBELIX, Alps, JUWELS and Elysium. No per-inversion decomposition follows from these names.

* In the proceedings X253 enters only $D\pi$. The $D^*$ mass is well constrained but the coupling and its uncertainty essentially reproduce the imposed $0.55(10)$ prior. This is a clear difference between an inferred pole location and an independently constrained residue.
* [Twelve X252 levels, §4.3](https://arxiv.org/pdf/2602.17204#page=7) give $\chi^2\simeq247$ with fixed two-body input and zero three-body kernel, about 104 for 11 degrees of freedom with one free term and 66 for 10 with two. The improvement still leaves a large discrepancy. The paper reserves a simultaneous fit and pole extraction for later work.
* [The Lattice 2026 abstract](https://indico.global/event/16565/contributions/161766/) describes spectra for all three systems on the two ensembles and combined use of quantization conditions. It flags energies below the exchange cut. The abstract supplies no final numerical pole determination. The earlier counts refer only to the earlier fit.

## A near-physical potential calculation

[HAL QCD, Table I and Fig. 3](https://arxiv.org/pdf/2302.04505) used $96^4$, $N_f=2+1$, $a=0.0846$ fm and $m_\pi=146.4$ MeV. Each of 200 configurations supplies 640 measurements from four directions, 80 source positions and two propagation senses. The paper separates PACS generation on the K computer from measurements on Fugaku and HOKUSAI. It reports a domain-decomposed propagator solver, Bridge++ and the unified contraction algorithm. The 640 measurements share a gauge field. They cannot be interpreted as 640 independent samples or devices.

In the time-dependent potential analysis the central pole is virtual, $E_{\rm pole}=-59^{+53+2}_{-99-67}$ keV and $\kappa=-8(8)^{+3}_{-5}$ MeV. A tail compatible with two-pion exchange is observed at 1–2 fm. The authors leave the lack of a visible one-pion contribution open. Replacing the pion mass by 135 MeV in their fitted potential while keeping the other fit parameters fixed and changing the meson masses gives $\kappa=+5(8)$ MeV. Both signs have substantial uncertainty. That last point is a modified-potential estimate. It does not supply a second lattice ensemble or resolve the physical three-body decay.

These studies differ in pion and charm masses, open channels, operators, input spectra, parametrizations and analytic domains. The clearest evidence for the effect of the omitted exchange comes from fitting the same levels with and without it. The near-physical calculation addresses a different part of the mass dependence, with a different route from Euclidean correlators to poles.
