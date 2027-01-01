# Hidden charm near threshold

[Open charm and one-pion exchange](tcc-spectrum.md) · [Operator content and cost](tbb-operators.md) · [Distillation](distillation.md) · [Finite-volume software](quantization-software.md)

Two common observables in this literature are the number of resolved finite-volume levels and the number of poles of a continued amplitude. Neither counts particles without additional information. The distinction also determines which workloads can meaningfully be compared. Isoscalar and isovector correlators at the same volume need different contractions.

## $X(3872)$ and the isoscalar $1^{++}$ spectrum

[Prelovšek and Leskovec](https://arxiv.org/pdf/1307.5172) used a two-flavor Wilson-clover ensemble at $m_\pi=266(4)$ MeV, $16^3\times32$, $L\simeq2$ fm. Their distillation matrices were $13\times13$ for isospin zero and $5\times5$ for isospin one. They found an isoscalar candidate $11\pm7$ MeV below $D\bar D^*$ and no corresponding isovector candidate. They flag the small box for a possibly large state, use degenerate light quarks and omit noisy charm annihilation from the analysis.

[Padmanath, Lang and Prelovšek](https://arxiv.org/abs/1503.03257) expanded the field basis to include color antitriplet and sextet diquark constructions. The candidate appeared with both $\bar c c$ and $D\bar D^*$ fields. Replacing $\bar c c$ by diquark–antidiquark fields did not recover it. They also found no extra hidden-strange candidate below 4.2 GeV in their setup. The work discusses Fierz relations, absent strange sea, annihilation omissions and why a missing extra level is inconclusive. A source with essential overlap in a truncated basis does not by itself measure the state's composition.

[Shi et al., Figs. 8–9](https://arxiv.org/abs/2410.19563) subsequently modeled the earlier energy levels with contact interactions and P-wave charmonium. The inferred large molecular fraction for the lower $1^{++}$ pole and a second charmonium-related pole depend on that description. The higher energies show sensitivity to changing the ultraviolet cutoff from 0.5 to 1 GeV. With momentum dependence included, Fig. 9 has two parameter solutions giving the same levels over part of the coupling range. This illustrates how the calculation can require a $\bar c c$ interpolator while a fitted description of the near-threshold pole attributes substantial weight to a two-meson component.

### A four-mass test with a branch point inside the fit region

[Li et al., Table I and Appendix B](https://arxiv.org/pdf/2402.14541) use four anisotropic $N_f=2$ ensembles at $16^3\times128$, each with 401 configurations, 70 Laplacian modes for light and 120 for charm quarks. They average over source times in a seven-operator matrix, including light annihilation and omitting charm annihilation. The analysis retains the S-wave $D\bar D^*$ and $\chi_{c1}$ sector, neglecting $J/\psi\,\omega$ coupling and higher waves. The authors acknowledge Chroma and QUDA, and name IHEP Beijing, CSNS Dongguan and ORISE. They do not assign a perambulator grid, traffic volume or elapsed time to the individual machines.

[Table II, p. 4](https://arxiv.org/pdf/2402.14541#page=4) identifies a problem that the pole summary alone obscures. Compare the squared momentum at the lower fitted level $E_2$ with the one-pion left-hand branch point estimated by the authors, in $\mathrm{GeV}^2$.

| $m_\pi$ (MeV) | $p^2(E_2)$ | $p^2_{\rm lhc}$ | Position of the input |
| ---: | ---: | ---: | --- |
| 250(3) | −0.050(2) | −0.0135(4) | Below the cut onset |
| 307(2) | −0.049(2) | −0.0210(4) | Below |
| 362(1) | −0.037(1) | −0.0292(3) | Below |
| 417(1) | −0.036(1) | −0.0400(3) | Above |

At 417 MeV the two-point effective-range fit gives $E_B=-1.3^{+0.8}_{-1.0}$ MeV, compared with $-1.7(7)$ MeV from the K matrix using $E_2,E_3,E_4$. At the three lighter masses the paper flags **both** estimates because both depend on $E_2$. The authors discuss a possible smaller binding magnitude by analogy with open charm. This does not replace an explicit exchange treatment. The upper pole near 4 GeV with widths around 40–60 MeV is a tentative result from only three levels per mass.

## $Z_c(3900)$ and the isovector $1^{+-}$ spectrum

**Why a negative result matters.** [Prelovšek et al.](https://arxiv.org/abs/1405.7623) recovered the expected two-meson levels but no extra candidate below 4.2 GeV at $m_\pi=266$ MeV. A possible extra level in a smaller basis failed to survive the addition of two-meson operators near 4.2 GeV. A count of extra levels is sensitive to which expected states the basis resolves.

**Coupled-channel cusp.** [Ikeda et al., Fig. 3](https://arxiv.org/pdf/1602.03465) and [Ikeda's extended analysis, Table 2 and Appendix A](https://arxiv.org/pdf/1706.07300) extract potentials among $\pi J/\psi$, $\rho\eta_c$ and $D\bar D^*$ on PACS-CS $2+1$-flavor ensembles at 411, 570 and 701 MeV with 450, 400 and 399 configurations respectively. The latter paper identifies NEC-SX9 and SR16000. Charm annihilation is omitted and the box and masses allow treating the ρ as stable in this analysis. Suppressing off-diagonal interactions removes the peak. In case I the pole on the sheet denoted [bbb] lies $-167(94)(27)-i\,183(46)(19)$ MeV from threshold. The authors attribute the enhancement to a threshold cusp, finding no nearby pole capable of producing it in their calculation.

**Spectra plus experiment.** [Yan et al.](https://arxiv.org/abs/2307.12283) fitted finite-volume energies together with BESIII distributions in $J/\psi\,\pi$ and $D\bar D^*$ and found poles compatible with the data. [Sadl et al., §§II–III, VII and acknowledgments](https://arxiv.org/html/2406.09842v2) add lattice information at rest and in motion. Their U101 and H105 ensembles at $m_\pi=280(3)$ MeV and $a\simeq0.086$ fm have 255 and 492 configurations, 90 and 100 Laplacian modes respectively, full and stochastic distillation, and up to nine source times. Only light lines running between the two times enter the isovector contractions. They omit charm annihilation. The Chroma calculation assigns correlators to Vega and Athene and cites TwoHadronsInBox. In particular the mode counts differ from [the doubly charmed calculation](tcc-spectrum.md) even when configuration counts agree.

* Their lattice energies stay close to free levels. Treating $D\bar D^*$ as isolated gives a near-threshold virtual pole. The joint two-channel effective fits give two nearby poles, potentially manifestations of the same state, while retaining strong channel coupling. The single spacing, unphysical masses and omitted $\psi(2S)\pi$, $\psi(3770)\pi$ and three-body channels limit the interpretation.
* [Fig. 14 and §VII.6](https://arxiv.org/html/2406.09842v2) expose an important weighting effect. There are many more experimental points. Fit 3 artificially divides the uncertainties of **four high lattice levels by four**. The predicted high levels move closer to the data and the open-charm peak becomes smaller. The two nearby poles persist but shift. This is a sensitivity study with altered weights, with no corresponding gain in lattice precision.

**Testing other explanations.** [Chen, Du and Guo, §§II–III and Table I](https://arxiv.org/pdf/2604.25607) combine several experimental processes, including strange final states, with near-threshold lattice levels for $Z_c$ from Hadron Spectrum, CLQCD and Sadl et al. Fit I gives $\chi^2/{\rm dof}=1.43$. Omitting triangle diagrams gives 1.57 and worsens some spectra. Replacing the scattering T matrix by a constant gives 2.50 and misses prominent peaks. Their preferred $Z_c$ pole mass and **half-width** are $3879.6(4.8)$ and $32.2(4.7)$ MeV. Replacing a function by a constant also removes energy dependence. This discriminates against the tested alternative, without exhausting all pole-free amplitudes. The strange-partner claim uses a joint flavor description, with lattice energies constraining the nonstrange sector.

The common result is sensitivity to the off-diagonal interaction. The published analyses disagree on the role of nearby poles but differ in pion masses, included channels, assumptions on energy dependence and use of experimental constraints. The joint fits reuse lattice spectra. Counting them as new GPU production campaigns would overstate both the volume of computation and the independence of the evidence.
