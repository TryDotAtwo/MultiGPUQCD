# How well does a single Wilson-line subtraction transfer?

[Review](README.md) · [Gauge convergence](npr-gauge.md) · [Parton matrix elements](nonlocal-partons.md) · [Flowed quarks](fermion-flow.md) · [Heavy-quark diffusion](heavy-diffusion.md)

A linearly divergent Wilson-line self energy, the logarithmic conversion of the operator, a finite residual mass and matching to a light-cone observable are distinct. A precise determination of the first leaves the rest of the extraction open.

## Where the perturbative result applies

[Monahan and Orginos, Eq. 3.13](https://arxiv.org/pdf/1612.01584#page=10) discuss smeared quasi-PDFs with a hierarchy $\Lambda_{\rm QCD},M_N\ll P_z\ll\tau^{-1/2}$ and target-mass effects treated. The [one-loop study](https://arxiv.org/pdf/1710.04607) has a [2024 erratum](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.110.059902) that changes the finite-flow result, including a sign in Eq. 22 and the combined Eq. 28. [Brambilla and Wang, Fig. 7](https://arxiv.org/pdf/2312.05032) compare the full one-loop quark correction with its small-flow limit as a function of separation in units of $r_F=\sqrt{8\tau}$. They find small effects in that comparison for separations larger than the radius.

[Wang, §§3–4](https://arxiv.org/pdf/2610.40225#page=14) computes NNLO conversion of **mass-subtracted** Wilson-line operators using local auxiliary-field currents at small flow time. When the endpoints are well separated relative to $r_F$, the matching factors can be products of local coefficients. The paper compares NLO+NLL with NNLO+NNLL relative to the former. At $\tau=0.25\,{\rm GeV}^{-2}$ its examples give about 7% change in the quark-current coefficient, about 17% in the inverse quark matching coefficient and about 33% in the inverse gluon coefficients. These are order comparisons at a specified scale and flow time. They provide neither a determination of the line mass nor universal errors for lattice amplitudes.

## A paired measurement with three routes to the slope

[Bai et al., Tables 1–2 and §§2–3](https://arxiv.org/pdf/2611.41421v2#page=10) use $2+1$ clover ensembles, measuring at multiple radii on the same fields. C24P29 has $24^3\times72$, $a=0.10530(18)$ fm and 961 configurations. F32P30 has $32^3\times96$, $a=0.07746(18)$ fm and 886. The corresponding pion masses are about 292 and 303 MeV. The counts apply to the extended quasi and straight-line samples. The authors report PyQUDA and QUDA, without a per-observable GPU allocation or scaling curve.

At fixed $z,P_z$ a double ratio across radii cancels the common long-distance matrix element and the flow-independent residual mass at leading power. The remaining logarithm has an intercept and a slope in $|z|$ involving the difference of line masses. The authors approximate the coefficient $A_R$ of $|z|/r_F$ as constant over the fitted radii despite possible logarithmic dependence. With their positive convention $\delta m=A/\sqrt{8}$ the [comparison on F32P30](https://arxiv.org/pdf/2611.41421v2#page=20) gives

| Determination | $P_z=0$ | 0.50 GeV | 1.00 GeV |
|---|---:|---:|---:|
| Pion distribution amplitude | 0.1121(27) | 0.1096(27) | 0.1019(78) |
| Pion distribution function | 0.1142(22) | 0.1141(26) | 0.1358(60) |
| Proton distribution function | 0.1175(40) | 0.1241(49) | 0.0886(79) |
| Landau-gauge straight line | 0.116972(21) | — | — |
| Gauge-invariant static potential | 0.143(15) | — | — |

Several differences matter for interpretation.

* On the six hadronic points at zero and 0.50 GeV the central values are within about 6% of the straight-line estimate. At 1 GeV the channels move in different directions. The paper discusses finite-flow momentum terms, lattice artefacts and excited states.
* The static-potential estimate is about 22% higher. AIC averaging of two-state fits over time windows can miss a bias shared by all windows if the large-time signal is poor. The authors explicitly identify this limitation.
* The straight-line value on C24P29 is 0.116463(18). The roughly 0.4% relative difference between the two straight-line central values exceeds their quoted statistical errors. The two spacings and pion masses are different. Small relative variation across them does not establish a common continuum value to the precision of either line measurement.
* For the line itself [Eq. 3.8 and the accompanying test](https://arxiv.org/pdf/2611.41421v2#page=14) use a normalized squared gauge divergence. Tightening $\theta<10^{-14}$ to $10^{-15}$ changes the longest lines by less than $4\times10^{-7}$ at radii 0.12 and 0.20 fm. This tests a specific numerical residual. It cannot account for the systematic uncertainty of the independent static-potential fit.

## A limit that the shortest separations cannot realize

The formal prescription in [Eq. 2.24](https://arxiv.org/pdf/2611.41421v2#page=9) requires $a\ll r_F\ll|z|$ with controlled external scales, a continuum limit at fixed physical radius, and then removal of the flow time at fixed nonzero separation. The [numerical linear fits, Fig. 11 and Eq. 4.4](https://arxiv.org/pdf/2611.41421v2#page=25) instead give finite-spacing intercepts from five radii between 0.12 and 0.20 fm, including $z/a=1$. At that point $|z|=a$, so even the strict inequalities $a<r_F<|z|$ have no solution at any spacing. At fixed physical $z$ the situation can change as $a$ decreases.

The authors acknowledge the short-distance limitation. They fit a finite residual mass to the zero-momentum data over $0.07<|z|<0.32$ fm and implement a [hybrid prescription](https://arxiv.org/pdf/2611.41421v2#page=27), using a zero-momentum ratio at short distances and freezing the denominator near 0.32 fm for the longer lines. Their argument for cancellation concerns common corrections in that ratio. The illustration extends to pion quasi-amplitudes with momenta up to 2.50 GeV. It does not give a controlled continuum extrapolation or establish the same cancellation for every channel in the slope table.
