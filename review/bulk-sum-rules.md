# Why an enhanced Euclidean trace correlator did not settle the bulk viscosity

[Review](README.md) · [Equation of state](thermal-eos.md) · [Shifted boundaries](shifted-eos.md) · [Thermal resolution](thermal-resolution.md) · [Heavy-quark diffusion](heavy-diffusion.md)

At zero spatial momentum the bulk channel involves the trace of the energy-momentum tensor. A static term from fluctuations of the conserved energy, changes of spectral weight near the vacuum mass gap and a transport contribution can all enter the comparison. They have different meanings for a fluid's response to expansion. It matters which part was measured on a lattice, which part was fixed from thermodynamics and what additional assumption turned an integral into a viscosity.

In the conventions of [Ding, Shu and Zhang, Eqs. 1–3](https://arxiv.org/pdf/2601.14967#page=2), the regular low-frequency contributions obey

$$G(\tau)=\int_0^\infty\frac{d\omega}{\pi}\,
\frac{\cosh[\omega(1/(2T)-\tau)]}{\sinh[\omega/(2T)]}\rho(\omega),\qquad
\eta=\lim_{\omega\to0}\frac{\rho_{\rm shear}(\omega)}{\omega},\qquad
\zeta=\frac19\lim_{\omega\to0}\frac{\rho_{\rm bulk}(\omega)}{\omega}.$$

Factors of $\pi$ can instead be absorbed into the spectral density. The thermal kernel behaves as $2T/\omega$ near zero. Over a sufficiently narrow low-frequency region its leading contribution to the correlator measures an area under $\rho/\omega$, nearly independent of $\tau$. Area does not fix the limiting height. [Meyer's review](https://arxiv.org/pdf/1104.3708) discusses the spectral representation and the role of conserved densities. [Moore's comparison, Fig. 7 and discussion](https://arxiv.org/pdf/2010.15704#page=9) illustrates how different real-time behaviours can give very similar imaginary-time data.

## Which early null results are comparable?

* [Karsch and Wyld, 1987, §IV](https://cds.cern.ch/record/172250/files/PhysRevD.35.2518.pdf#page=5) measured pure SU(3) on $8^3\times4$. The largest independent time separation was two lattice units and already difficult to measure. The quoted $\gamma/m<0.05$ and $\eta/T^3<9.5$ near the transition use the chosen analytical form and the short-distance normalization. This is a conditional **shear** estimate.
* [Sakai, Nakamura and Saito, 1998, §2](https://arxiv.org/pdf/hep-lat/9810031#page=2) used the improved Iwasaki action, $16^3\times8$ and $\beta=3.05,3.2,3.3$ above their transition. They describe half a million to a million Monte Carlo data and large errors in the diagonal and off-diagonal correlators. Their three-parameter reconstruction gives bulk viscosity compatible with zero. The heat-current correlator was even noisier.
* [Nakamura and Sakai, Tables I–II](https://arxiv.org/pdf/hep-lat/0406009#page=5) show the cost of that statement. At the midpoint on $16^3\times8$ the errors exceeded the signal even with over a million data. They obtained signals on $24^3\times8$ and still found bulk estimates compatible with zero. In a [subsequent comparison](https://arxiv.org/pdf/hep-lat/0510039#page=4) adding a high-frequency term reduced the fitted shear contribution. One choice alone exceeded the measured correlation at separation one, preventing that fit. Statistics, accessible separations and the spectral decomposition all mattered.

[Meyer, bulk calculation, Eqs. 15–16](https://arxiv.org/pdf/0710.3717#page=4) used two-level sampling with the Wilson action. The $N_\tau=12$ results for $\zeta/s$ at $1.65T_c$ and $1.24T_c$ were 0.008(7) and 0.065(17), with much broader quoted ranges of 0–0.15 and 0.01–0.37. The striking 0.73(3) at $1.02T_c$ came from **$N_\tau=8$, $LT=3$**, with a quoted range of 0.5–2.0. Using the parentheses alone or assigning the finer temporal lattice to the last point would change the claim. An imprecise null result at a different temperature cannot exclude this trend.

## Three distinct objections to extracting the height from a sum rule

[Kharzeev and Tuchin, Eqs. 12–14](https://arxiv.org/pdf/0705.4280#page=5) used an equation of state and a low-frequency ansatz in SU(3) gluodynamics. [Karsch, Kharzeev and Tuchin, Eqs. 20–22](https://arxiv.org/pdf/0711.0914#page=8) extended the argument to light quarks. Their $2+1$ flavour thermal input was at $N_\tau=6$, with heavier than physical light masses. They displayed a range of matching scales from 500 to 1,500 MeV. The Lorentzian ansatz for $\rho/\omega$ makes the sum-rule contribution proportional to $\omega_0\zeta$. The separation of width and height requires an extra input.

| Question | What the later calculation established | What remains conditional |
|---|---|---|
| Which part of the integral is infrared? | [Moore and Saremi, §2](https://arxiv.org/pdf/0805.4201#page=8) exposed a mismatch in naive weak-coupling power counting. The subtracted cut gave order $g^4T^4$, the narrow contribution $g^7T^4$, and the thermodynamic side $g^6T^4$. [Caron-Huot, §IV D](https://arxiv.org/pdf/0903.3958#page=7) found a compensating ultraviolet contribution. A tail of order $g^6T^4$ integrated over a logarithmic interval of order $1/g^2$ cancels the $g^4T^4$ term. | Restoring the sum rule at this order does not justify saturating it with a transport peak. The calculation is asymptotic. |
| Which zero-momentum limit is used? | [Romatschke and Son, Appendix C](https://arxiv.org/pdf/0903.3946#page=18) isolate the sound pole. Integrating at nonzero momentum and taking momentum to zero retains a term of size $(\epsilon+p)(1-3c_s^2)^2/c_s^2$ in their convention. Setting spatial momentum to zero at finite nonzero frequency before integrating omits it. | The corresponding static contribution cannot be interpreted as a regular dissipative slope. This distinction persists with exact Euclidean arithmetic. |
| Does enhancement identify the frequency interval? | [Meyer, 2010, §4 and Figs. 2–3](https://arxiv.org/pdf/1002.3343#page=13) reused the earlier bulk data, removed the static contribution, and constructed a reference thermal correlator from low-temperature information. [The conclusion](https://arxiv.org/pdf/1002.3343#page=20) identifies depletion above the gap and evidence for weight below it. Much of the near-transition enhancement can be explained by the vacuum spectrum. | Smooth reconstructions remained compatible with the earlier smooth estimates. The distribution of weight close to zero remained poorly constrained. This is a reanalysis of shared evidence. |

These objections bear on different operations. In particular, subtracting $\langle E\rangle^2$ from $\langle EE\rangle$ produces a connected correlator. Fluctuations of a conserved charge can remain in it. Subtracting a reconstructed thermal correlator based on a vacuum spectrum is yet another operation. The distinctions are visible in the [modern measurement definition](https://arxiv.org/pdf/2601.14967#page=4) and its [separate treatment of the constant contribution](https://arxiv.org/pdf/2601.14967#page=8).

## What survived a change of reconstruction?

[Astrakhantsev, Braguta and Kotov, 2018, Fig. 4 and discussion](https://arxiv.org/pdf/1804.02382#page=7) compared Backus–Gilbert with Tikhonov regularization. Both suggest a strong rise of $\zeta/s$ as temperature decreases near the transition. They also discuss a rise below it. They report possible finite-volume effects at $T_c$, a resolution width around $3$–$4T_c$ and possible contamination from a scalar glueball below the transition. The entropy density in the denominator falls quickly in pure SU(3), whose first-order transition differs from the physical crossover.

[The later three-spacing scan](https://arxiv.org/pdf/2601.14967#page=11) finds a peak near the transition in $\zeta/T^3$ and a decreasing trend with temperature in $\zeta/s$. The distinction between a trend and strict monotonicity is visible in its Table IV. The central $\zeta/s$ values at $1.9T_c$ and $2.25T_c$ are $0.033^{+0.026}_{-0.018}$ and $0.040^{+0.028}_{-0.020}$. Their uncertainty ranges overlap. There is no measured ordering of those two temperatures at that precision.

The literature supports temperature dependence of the bulk correlator and nontrivial redistribution of spectral weight. The pointwise transport limit near a transition requires additional spectral and thermodynamic information. A table of gauge-field counts or a precise value of the trace anomaly addresses only part of that inference.
