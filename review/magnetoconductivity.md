# What a rise in longitudinal conductivity establishes in a magnetic field

[Review](README.md) · [Zero-field conductivity](electric-conductivity.md) · [Spectral resolution](thermal-resolution.md) · [External fields in the operator](field-response.md)

Three claims have different support. The Euclidean correlation of electric currents can change with field. The reconstructed low-frequency conductivity can be anisotropic. Attributing its longitudinal change to a particular relaxation process requires further physics. The strongest-field result illustrates how the last step can fit each lattice well and still have poorly controlled cutoff effects.

## Which measurement changed?

[Buividovich et al., Table I and Figs. 1–3](https://arxiv.org/pdf/1003.2180#page=2) used **quenched SU(2)**, overlap valence quarks, shifted unitary minimal residual solves and maximum entropy. There were 30 configurations per lattice. The deconfined point was $16^3\times6$, $1.12T_c$. They saw little dependence on magnetic field above the transition and inferred longitudinal conduction in a field below it. The low-temperature lattices had $N_t=14$ or 16. Their claim about the confined phase depends on resolving weight near zero.

[Astrakhantsev et al.](https://arxiv.org/pdf/1910.08516#page=2) used **dynamical $2+1$-flavour QCD at physical masses**. The field enters the measure, propagator and point-split current. Most measurements were on $64^3\times16$ at 200 and 250 MeV ($a=0.0618$ and $0.0493$ fm), with $48^3\times10$ at $a=0.0988$ fm for a spacing check and $48^3\times96$ for the vacuum reference. [The appendix](https://arxiv.org/pdf/1910.08516#page=8) reports RHMC and about 100 decorrelated configurations per point.

* Only connected current contractions enter. Combining even and odd staggered densities removes the oscillating partner in the continuum relation. The authors choose Tikhonov regularization over the Backus–Gilbert variant they compared because the resolution function was slightly narrower.
* At $B=0$ ultraviolet weight contributes about 20–30% to their estimator centred at zero. For the field response they reconstruct from $\Delta C=C(B)-C(0)$. They argue for approximate cancellation above about 2 GeV using the field and frequency scales of these runs. This assumption about a finite part of the spectrum is stronger than cancellation of a divergence.
* [Figures 2–4 and discussion](https://arxiv.org/pdf/1910.08516#page=4) show an increase parallel and a decrease transverse to the field up to $eB\simeq2.3$ GeV$^2$. The signal is small near the earlier deconfined maximum of 0.36 GeV$^2$. Field coverage is one possible explanation for the earlier null observation. Gauge group, quenching, temperature and analysis changed too.
* Interpreting the rise through chiral-charge relaxation gives $\tau=0.26(5)$ and $0.24(3)$ fm/$c$ at 200 and 250 MeV. In the confined phase the authors could see changes but could not separate transport from field-dependent two-pion and $\rho$ contributions. This qualifies the earlier low-temperature interpretation.

## Strong fields and separate extrapolations

[Almirante et al., Table I](https://arxiv.org/pdf/2406.18504#page=4) study $eB=4$ and $9$ GeV$^2$ with physical $2+1$ flavours, twice stout-smeared staggered quarks, $m_s/m_l=28.15$ and spatial sizes 48, 32 and 24 at decreasing resolution. They omit disconnected contractions. Their [HLT analysis](https://arxiv.org/pdf/2406.18504#page=6) uses the field difference. In [Figs. 7–8](https://arxiv.org/pdf/2406.18504#page=11) example target widths span 1–3 in units of $T$. Constant and constant-plus-quadratic fits over two ranges address the zero-width extrapolation. The kernel mismatch and regularization uncertainty enter before this step.

The **transverse** change could be extracted reliably only at 4 GeV$^2$ and the finest spacing. The suppression there has no continuum extrapolation. On the other lattices noise prevented reliable inversion even though the same calculation gives a longitudinal signal.

For the **longitudinal** change, [Eqs. 29–32](https://arxiv.org/pdf/2406.18504#page=7) connect a temperature power law to a strong-field noninteracting susceptibility and a relaxation model. With $\tau=C_\tau/T$ the resulting form is

$$
\frac{\Delta\sigma_L}{TC_{\rm em}}=\frac{3eB}{4\pi^2}\frac{C_\tau}{T^2}.
$$

The following are the $T>120$ MeV column of [Table III and the separate extrapolations in Eqs. 33–34](https://arxiv.org/pdf/2406.18504#page=8). The fitted parameter is dimensionless.

| $eB$ (GeV$^2$) | $a=0.0572$ fm | $a=0.0858$ fm | $a=0.1144$ fm | Reported $a\to0$ |
|---|---:|---:|---:|---:|
| 4 | 0.116(8) | 0.114(9) | 0.086(9) | 0.134(17) |
| 9 | 0.125(6) | 0.066(4) | 0.031(2) | 0.142(11) |

At 9 GeV$^2$ the temperature fits are individually good while the slope in $a^2$ is large and the linear continuum fit has $\chi^2/{\rm dof}\simeq4.5/1$. The authors explicitly call cutoff effects uncontrolled there. The closeness of the last two continuum values cannot establish field independence. [Figure 6](https://arxiv.org/pdf/2406.18504#page=9) compares the relaxation time with the earlier fixed-temperature scans. The authors mention both the reach of the large-field approximation and the change in inversion as possible reasons for tension. The comparison does not vary one of them in isolation.

A further comparison in [Fig. 3](https://arxiv.org/pdf/2406.18504#page=7) uses $36^3$ at the coarsest spacing, $N_t=22,24,26,32$, 54–78 MeV at 9 GeV$^2$, around a transition estimated near 75 MeV. The larger-volume data are **unsubtracted**, the smaller-volume points are field differences. The two curves cannot measure a pure volume effect.

## A weak-field test of the interpretation

[The finite-density SU(2) study, version 2, §II](https://arxiv.org/pdf/2605.04743v2#page=3) reuses the setup of the [zero-field density calculation](https://arxiv.org/pdf/2007.05639). It combines staggered sea quarks with HYP-smeared Wilson valence quarks matched in pion mass, conserved vector currents and a point-split axial charge with $Z_A$ set to 1.1. Spatial sizes are 24 and 30 at one spacing. [As explained in §V](https://arxiv.org/pdf/2605.04743v2#page=11), the magnetic field couples only to valence quarks. Including it in the measure together with finite chemical potential would introduce a sign problem in this setup. For fields of order $m_\pi^2$ or smaller the authors compare the axial-charge–vector response and negative magnetoresistance inferred from vector–vector data.

[Equation 5](https://arxiv.org/pdf/2605.04743v2#page=7) estimates a frequency average with characteristic scale $4.4T$ from the midpoint. Regularized Backus–Gilbert gives similar results with larger errors. [The two responses have different dependence on temperature and density](https://arxiv.org/pdf/2605.04743v2#page=11). The longitudinal increase is smaller than the free lowest-Landau-level expectation. There is no statistically significant strong enhancement at the transitions studied, with a milder effect near diquark condensation left open. These observations constrain the use of one signal as a proxy for the other in that theory and field regime. They do not furnish a three-colour strong-field relaxation time.

## Which resources are identified?

The [first dynamical three-colour study](https://arxiv.org/pdf/1910.08516#page=5) credits MARCONI at CINECA, Kurchatov Institute and Govorun at JINR. The [strong-field paper](https://arxiv.org/pdf/2406.18504#page=9) credits MARCONI100 at CINECA. The [two-colour density paper](https://arxiv.org/pdf/2605.04743v2#page=11) names Barkla in Liverpool and the GPU cluster at JLU Giessen. The acknowledgments establish resource use to different degrees. They do not specify the partition of one lattice over devices or total GPU time to a given resolution in frequency.
