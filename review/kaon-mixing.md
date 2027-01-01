# Why the neutral-kaon bag parameters split into groups

[Review](README.md) · [Off-shell kinematics](npr-bilinears.md) · [Four-quark vertex code](npr-code.md) · [Kaon decays](kaon-campaign.md) · [Bilocal amplitudes](rare-weak.md)

A neutral-kaon mixing matrix element divided by the corresponding reference matrix element gives a bag parameter. The Standard Model left-left operator gives $B_1=B_K$. The additional local $\Delta S=2$ operators mix in pairs in a chirally symmetric scheme. They have different normalizations from $B_K$, including a dependence on pseudoscalar renormalization. A single value for the scale, operator basis and final scheme can conceal very different ways of reaching it.

## The comparison that changes the interpretation

The following central values and errors refer to the SUSY basis in $\overline{\rm MS}$ at 3 GeV. Error conventions differ between rows. [RBC/UKQCD 2016, Tables V–VI](https://arxiv.org/pdf/1609.03334#page=24) and [the 2024 update, Table I](https://arxiv.org/pdf/2404.02297#page=3) place the historical results on common axes.

| Study and sea flavours | Intermediate route | $B_4$ | $B_5$ |
|---|---|---:|---:|
| [ETM 2015](https://arxiv.org/pdf/1505.06639#page=3), $2+1+1$ | Exceptional MOM | 0.78(4)(3) | 0.49(4)(1) |
| [SWME 2015](https://arxiv.org/pdf/1509.00592), $2+1$ | One-loop lattice matching | 0.981(3)(62) | 0.751(7)(68) |
| RBC/UKQCD 2016, $2+1$ | Exceptional MOM, illustrative | 0.745(9)(28) | 0.555(6)(53) |
| RBC/UKQCD 2016, $2+1$ | SMOM with $\gamma_\mu$ projectors | 0.920(12)(16) | 0.707(8)(44) |
| RBC/UKQCD 2024, $2+1$ | Mean after two SMOM conversions | 0.897(02)(10) | 0.6882(78)(94) |

The two 2016 rows use the same underlying hadronic calculation. Changing the intermediate prescription moves the result between the groups seen across collaborations. This is stronger evidence than comparing staggered, twisted-mass and domain-wall calculations at different sea content alone. The authors explicitly omit the perturbative error estimate on their illustrative MOM route. Dividing the paired differences by a quadrature sum of the displayed errors would ignore both shared data and missing uncertainty.

## Three sources of the difference

1. **Goldstone poles.** [ETM, Appendix B, Figs. 13–16](https://arxiv.org/pdf/1505.06639#page=25) see a negligible double-pole term for the 11 element and evidence of a nonzero term for several other entries. They retain single and double poles for the latter. [RBC/UKQCD's companion calculation](https://arxiv.org/pdf/1708.03552#page=28) finds changes up to 5% across pole-subtraction strategies, imperfect recovery of the expected chiral pattern and much milder mass dependence at nonexceptional momenta. Their 5% allowance still leaves a discrepancy. They keep open a combination of infrared effects and missing matching terms. The companion study reports DiRAC Blue Gene/Q resources.
2. **Running and the denominator.** [SWME, discussion of the revised results](https://arxiv.org/pdf/1509.00592#page=15) correct an erroneous two-loop contribution to the pseudoscalar anomalous dimension. This reduces the BSM bag parameters by about 5%. They also add ensembles and change the continuum and chiral fits. The combined reductions relative to their [earlier work](https://arxiv.org/pdf/1309.2040) are about 5%, 3%, 5% and 12% for $B_2,B_3,B_4,B_5$. The revised numbers replace the old ones. The authors report some calculations on the DAVID GPU clusters at Seoul National University, without a device count for each stage.
3. **Limits and conversion.** The [2024 analysis, Tables II, VIII–IX and Appendix C](https://arxiv.org/pdf/2404.02297#page=13) adds a third lattice spacing and two physical-pion points. It works in isospin-symmetric $2+1$ QCD. The hadronic data include $48^3\times96$ with $90\times48$ configurations times sources and $64^3\times128$ with $82\times64$ at 139 MeV. These counts do not specify the momentum-source job. In the NPR calculation the two expensive physical ensembles use only $am_s^{\rm sea}/2$ for the valence mass. Other ensembles constrain the mass extrapolation. Fourier and partially twisted momenta cover 2–3 GeV.

The last analysis takes the chiral and continuum fit at 2 GeV and uses a continuum step-scaling matrix to reach 3 GeV. In its $\gamma_\mu$ prescription, direct renormalization at 3 GeV moves $B_3$ by 1.51% and $B_4$ by 0.02% relative to that choice. Varying the intermediate steps tests another part of the analysis. The effect is strongly operator dependent.

[Tables IX and XXI](https://arxiv.org/pdf/2404.02297#page=15) give the two one-loop conversions. For $B_4$ they yield 0.8862 and 0.9070. Their mean is 0.8966 and half the separation is 0.0104. The latter gives the quoted 1.16% matching estimate. The lattice contribution uses the relative error of the $\gamma_\mu$ route. The displayed 0.32% corresponds to about 0.0029 on that mean, whereas the summary prints 0.897(02)(10). The table above retains the printed summary. The percentages and rounded absolute first error do not coincide under ordinary nearest rounding. This small reporting difference leaves the dominance of the matching estimate intact.

The [methods and acknowledgements](https://arxiv.org/pdf/2404.02297#page=17) identify Grid and Hadrons for much of the data, work on porting NPR to GPUs, and DiRAC Blue Gene/Q and Extreme Scaling resources. They do not assign a GPU count, throughput or network topology to the two intermediate prescriptions.

## Which later results bear on the disagreement?

[FLAG 2024, §6.4, Table 27 and Eqs. 121–123](https://arxiv.org/pdf/2411.04268#page=100) reports tensions of 2.6 and 4.5 standard deviations for $B_4$ and $B_5$ in the scheme comparison it discusses. Its $2+1$ estimates of 0.903(14) and 0.691(14) include SWME and the two RBC/UKQCD analyses. FLAG treats the latter as fully correlated because some gauge ensembles coincide, applies observable-dependent cutoff criteria and keeps the other sea contents separate. The correlation prescription is an averaging assumption. FLAG cautions against reading the split as a sea-flavour effect.

Two more recent calculations with “two-loop” in the title answer different questions.

* [The local $B_K$ conversion, §5 and Eqs. 5.8–5.12](https://arxiv.org/pdf/2411.19861) updates the left-left operator. The combined three-active-flavour RGI result using three- and four-flavour inputs is 0.7627(60). The authors estimate correlation between two RBC/UKQCD conversions, drop a superseded result and neglect correlations between distinct lattice inputs. Both conversion order and combination procedure matter in comparing averages.
* [Lundstrum, §4 and conclusions](https://arxiv.org/pdf/2610.06734v2) treats the **bilocal** product of two $\Delta S=1$ operators entering long-distance $\epsilon_K$. The two-loop term is of order $\alpha_s$ here. The reported −13% to +17% range at equal scales in Landau gauge concerns matching factors contracted with Wilson coefficients, before assembly of the physical amplitude.

Neither supplies the full two-loop conversion of the additional local mixing blocks used in the $B_4,B_5$ comparison. The studies traced here leave the quantitative division of the historical split between infrared subtraction and perturbative matching unresolved.
