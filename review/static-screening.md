# Can the same Wilson lines support both screening and its absence?

[Review](README.md) · [Ensembles and machines](simulate-production.md) · [Gauge fixing](gauge-fixing.md) · [Thermal resolution](thermal-resolution.md) · [Winding lines](polyakov.md)

There are at least three distinct quantities in this discussion. They are the free energy inferred from a thermal correlator, the position of a fitted low spectral feature, and the real part of a potential defined by the late-time evolution of a real-time Wilson loop. Even exact knowledge of a Euclidean effective energy over a finite window need not identify the third quantity by a simple peak fit. The literature contains both a within-dataset reversal and an exact model example.

## Following the result forward

| Evidence | What was compared | What it establishes |
|---|---|---|
| [Burnier and Rothkopf, hard thermal loop benchmark, §VII](https://arxiv.org/pdf/1304.4154#page=15) | Full known spectrum versus its reconstruction. A simple Lorentzian, a skewed shape with background, Wilson loop and Coulomb-gauge line correlators. | The simple Lorentzian overestimated the potential at intermediate and large separations. The full spectrum permitted accurate fits with skew and background. The particular maximum entropy reconstruction had difficulty even with ideal Euclidean samples. Knowing the right peak description and recovering it from an inverse problem were separate tests. |
| [Burnier, Kaczmarek and Rothkopf, Table I and Figs. 2–3](https://arxiv.org/pdf/1410.2546) | Bayesian reconstruction on anisotropic quenched $32^3\times N_\tau$ and isotropic $48^3\times12$ asqtad $2+1$ flavour lattices with $m_l=m_s/20$. | The authors inferred screening, pronounced in the dynamical calculation at 286 MeV, and proximity to the singlet free energy in Coulomb gauge. Their imaginary-part evidence was much more limited. |
| [LATTICE 2022 comparison, §4](https://arxiv.org/pdf/2211.12937) | On HISQ, Gaussian and Padé analyses found little movement of the dominant feature, while an HTL-inspired fit indicated screening. On preliminary anisotropic quenched data BR, Padé and the HTL-inspired analysis all indicated screening. | Changing the analysis already changed the inference within a discretization. The two sets of lattices also differed in sea content and sampling. |
| [HotQCD, Figs. 1–2 and Appendices A–C](https://arxiv.org/pdf/2308.16587) | Coulomb-gauge temporal Wilson lines, $2+1$ HISQ, 153–352 MeV, $m_s/m_l=5$ or 20. Remove a high-energy contribution estimated in vacuum. Model the remaining dominant peak and a low-energy contribution important near the far end in Euclidean time. | The fitted real part stays near the vacuum result. A cut Lorentzian and a Gaussian give compatible peak positions. This checks sensitivity to shape **conditional on subtraction**. The authors challenge earlier lower-precision Bayesian results. Their study includes SIMULATeQCD and MILC generation on several systems. The [run table](simulate-production.md) also records varying flow times. |
| [Larsen et al., §§4–5, especially Fig. 26](https://arxiv.org/pdf/2402.10819#page=48) | Reprocess high-resolution isotropic and anisotropic **quenched** data with and without subtraction. | On raw data Bayesian reconstruction (BR), Padé and HTL-inspired fits indicate screening. After subtraction the signal for screening largely disappears in BR and Padé. The fit emphasizing the middle half of Euclidean time is much less affected. The Gaussian fit is only applied to subtracted correlators. Thus subtraction can reverse an inference without changing the ensemble. |
| [FASTSUM, §5 and Fig. 3](https://arxiv.org/pdf/2604.20449#page=5) | Gen2L, anisotropic dynamical Wilson quarks. Coulomb-gauge line correlators measured with SIMULATeQCD. At $N_\tau=24$, about $1.5T_c$, $r/a_s=8$ or about 0.9 fm, compare BR and vacuum subtraction. | BR indicates screening. After subtraction the effective energies deviate from the straight line required by a single Gaussian. Fitting it yields a real part **above** vacuum. Allowing a temperature-dependent first excitation raises that estimate further. The authors report the conflict explicitly. |

The quenched comparison is especially informative because it separates the preprocessing from the choice of inference method. It cannot establish which reconstruction is correct in full QCD. The authors also note short-time thermal differences, a second high-frequency structure and underestimation of the imaginary part in their mock tests around $N_\tau\sim24$ and relative noise $10^{-2}$. The high-frequency structure can affect reconstruction on the original data too. More than one source of bias remains plausible.

## A controlled failure of the inference

[Fukushima, December 2026 preprint, Eqs. 21 and 26, Figs. 2–3 and Table 1](https://arxiv.org/pdf/2612.33335) solves the **massless Schwinger model**, an Abelian theory in two space-time dimensions. The static and late-time energies are screened. The full spectral first moment grows as $g^2r/2$. Subtracting exactly the excited vacuum contribution restores a screened normalized first moment. At fixed $0<\tau<\beta/2$ and large separation the subtraction instead becomes exponentially ineffective for the effective energy. The subtracted spectrum can have negative contributions. A monotone-looking energy in the fitted window does not by itself establish positivity.

For $\beta m_\gamma=2$, the published example uses $\tau=\beta/4$ for the effective energy and a Gaussian fit over $0.5\le \tau m_\gamma\le0.8$. Energies are in units of $m_\gamma$.

| $rm_\gamma$ | Exact static energy | Effective energy after subtraction | Fitted peak |
|---:|---:|---:|---:|
| 6 | 1.567 | 1.468 | 2.09 |
| 10 | 1.571 | 4.697 | 7.97 |
| 20 | 1.571 | 12.59 | 23.22 |

The divergence of the last two columns from the first occurs even with the correct vacuum pole and exact inputs. This rules out a general implication from a rising fitted peak after subtraction to an unscreened real-time potential. Four-dimensional non-Abelian QCD has different overlaps, thermal broadening and interactions. The example supplies no numerical correction for any of the lattice results above.

## Scope of the multi-GPU evidence

The code and machine trail extends through gauge generation, gauge fixing and Wilson-line measurements in different projects. The physics comparison also depends on flow, gauge prescription, separation, vacuum reference, Euclidean extent, choice of fit interval, assumptions on the spectral function and the definition of width. Different GPU implementations can agree pointwise on a correlator and still underlie incompatible published potentials. None of the compared machine timings measures a reduction of that ambiguity.
