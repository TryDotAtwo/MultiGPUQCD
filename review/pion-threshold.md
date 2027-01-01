# Two pions at physical masses and the cost of controlling contamination

[Two-meson methods](pion-scattering.md) · [G-parity and kaon decay](kaon-campaign.md) · [Correction estimators](corrected-measurements.md) · [Smearing code](gpt-96i.md)

Three RBC/UKQCD analyses study related isospin-zero and isospin-two observables. They choose different spatial boundary conditions, subsets of precise solves, operators and target levels. These differences affect even the meaning of an error per configuration.

## Is the desired energy a ground state?

With spatial G-parity boundaries the pion carries nonzero momentum. The kaon-decay kinematics can be approached with the ground state of the two-pion system. [Blum et al., 2021, discussion of the rest-frame fits and conclusion](https://arxiv.org/pdf/2103.15131#page=82) describe how adding a higher-momentum pion pair and a scalar interpolator helped separate excited states. The revised $I=0$ phase shift at 471 MeV is $32.3(1.0)(1.4)^\circ$. The earlier three-standard-deviation discrepancy with a dispersive prediction was resolved. Statistics also increased. The change in fit content is essential to their interpretation.

[Blum et al., 2023, §V](https://arxiv.org/pdf/2301.09286#page=18) compare that ground state with the **first excited state** for periodic boundaries at $L/a=32$. The incoming pion momenta have magnitudes $\sqrt{3}/2$ and 1 in units of $2\pi/L$ respectively. This is a near-kinematic comparison. The energies themselves should differ.

* The G-parity calculation has 741 configurations, 900 exact low modes and 1,536 high-mode sources. The periodic calculation uses 2,000 approximate coarse low modes and 768 high-mode sources. The comparison uses 107 periodic measurements in the $I=2$ estimate. Connected-diagram source counts also differ. A roughly doubled G-parity cost is a conditional estimate based on operator size assuming similar solver performance.
* For $I=2$, the reported errors on $aE$ are 0.00046 and 0.00160. Allowing for statistics and the energy difference, the authors find comparable efficiency. For $I=0$ they compare errors 0.0011 and 0.016. Even after the authors' factor of about 3.5 for the mismatch, the periodic error is about four times larger. There are 64 versus 36 momentum combinations, with correlations that limit a simple counting argument. The coarser periodic volume gives a different comparison. There is no common wall-time measurement here.
* [Their all-to-all correction, Eq. 32](https://arxiv.org/pdf/2301.09286#page=8), uses paired precise and approximate measurements on a subset of **configurations**. For the 24 and 32 lattices they report 400 and 330 CG steps for the approximate high modes, respectively, and residual $10^{-8}$ on 14 and 17 configurations for the precise solves. The coarse approximate solve also halves the fifth dimension with zMöbius.

## When does a time origin support a correction?

[Bruno et al., Table I and Eqs. 54–56](https://arxiv.org/pdf/2304.03313v1#page=9) instead distribute precision over **time origins** on periodic fields with matched sea and light valence mass. The 24ID and 48I samples have 33 and 27 configurations with 120 and 60 spatial Laplacian vectors respectively. The full-precision solves start on slices 0–15. Approximate solves cover all 64 or 96 slices.

For a one-pion two-point function only the origin must belong to the precise set to form the paired difference. A three-point function also needs its insertion there. For the two-pion operators in this study both ends need solves. Requiring all the matrices for the generalized eigenvalue problem further restricts separations. Beyond the correction range the authors use the approximate data to illustrate trends and check consistency. An all-time approximate solve count overstates the support of the corrected estimator.

## Two subtractions on the same fields

In the rest frame the leading one-pion wraparound term is constant in time. The vacuum term in $I=0$ also has this property. A difference $C(t)-C(t+\Delta)$ removes constants. For a forward exponential it multiplies the overlap by $1-e^{-E\Delta}$, increasing the relative weight of higher energies. For a moving pair with unequal energies a thermal term proportional to $e^{-E_1t-E_2(T-t)}$ survives. The alternative uses additional one-, two- and three-point measurements to estimate the unwanted terms. [Bruno et al., discussion of Table VIII](https://arxiv.org/abs/2304.03313) report a zero-momentum example at $t/a=10$ with a 3.2% thermal correction after correlated vacuum subtraction and an uncertainty of 0.8%. Smallness before subtraction is insufficient to judge its impact.

| $M_\pi a_0^I$ from the ground state | Matrix-element subtraction | Time difference |
|---|---:|---:|
| 24ID, $I=0$ | $0.184\pm0.047$ | $0.214\pm0.035$ |
| 48I, $I=0$ | $0.218\pm0.034$ | $0.125\pm0.079$ |
| 24ID, $I=2$ | $-0.0500\pm0.0022$ | $-0.0519\pm0.0041$ |
| 48I, $I=2$ | $-0.0477\pm0.0048$ | $-0.0450\pm0.0071$ |

[Tables XII–XIII](https://arxiv.org/pdf/2304.03313v1#page=21) give these **total** errors. For $I=0$ the ordering reverses between ensembles. The discussion below the tables calls a low 48I value a matrix-subtraction result but then describes the enhancement by time differencing. The small central value and large time-choice errors are in the time-series row of Table XII. The table labels are used here. The two analyses share measurements, preventing an independent-error significance test of the shifts. The ensembles also use different gauge actions, Iwasaki with and without DSDR, precluding a simple common two-point continuum extrapolation.

## What earlier extrapolations actually used

* [Liu et al., 2017, Table IV](https://arxiv.org/abs/1612.02061) include a physical sea mass with a roughly 250 MeV Osterwalder–Seiler valence pion. Their $0.198(9)(6)$ in $I=0$ relies on a chiral fit to the lightest point and a variation including the second. Mixed-action unitarity effects at one spacing remain uncontrolled. The [conference report, §§4–6](https://arxiv.org/pdf/1701.08961#page=5) also discusses $2+1+1$ data for $k\cot\delta$. Those data do not enlarge the quoted scattering-length extrapolation.
* [Fu and Chen, Eq. 38](https://arxiv.org/abs/1712.02219) obtain $0.217(9)(5)$ using MILC Asqtad fields, moving wall sources, a rest frame and four moving frames at pion masses around 247–314 MeV. They fit effective-range information and vary the mass subset for the chiral extrapolation. The periodic distillation study above [declines an effective-range determination](https://arxiv.org/pdf/2304.03313v1#page=22) because the two accessible low levels do not establish the threshold slope in the presence of curvature. A well-determined intercept does not by itself fix that slope.

Together these comparisons identify separate limitations from phase-shift kinematics, the support of corrected measurements, and the continuation in mass or momentum. No method in the table is demonstrated to minimize the machine cost of a target scattering-length precision across all four rows.
