# Timelike pion and kaon form factors

[Correlator costs](pion-scattering.md) · [Vector resonance poles](vector-poles.md) · [Vacuum polarization](hvp-tail-record.md) · [Inverse problems](spectral-noise.md)

A vector current producing a pair of hadrons requires the normalized matrix element as well as the finite-volume energies. The same resonance can enter a phase shift, a production form factor and a vacuum polarization integral. A small uncertainty in one of them need not carry over to the others.

## Which data determine the form factor?

In the elastic, center-of-mass P-wave setting and normalization of [Meyer, Eq. (6)](https://arxiv.org/pdf/1105.1892), with relative momentum $k$, $q=kL/(2\pi)$ and two-pion energy $E$,

$$
|F_\pi(E)|^2=\left[q\phi'(q)+k\,\partial_k\delta_1(k)\right]\frac{3\pi E^2}{2k^5}|A_\psi|^2 .
$$

Here $\phi$ is the kinematic finite-volume function and $A_\psi$ the current matrix element in the paper's convention. Two phase-shift curves can agree at the level and differ in slope. This affects the extracted magnitude even with the same matrix element.

[Feng et al., Fig. 13](https://arxiv.org/pdf/1412.6319) studied $2+1$-flavor overlap ensembles at 380 and 290 MeV, in the rest frame and three moving frames. Their Gounaris–Sakurai description supplied the phase derivative in the conversion. The simple form-factor curve fixed by the resonance mass and coupling undershot the lattice results around the resonance. They also discuss sensitivity to excited states in the $2\times2$ correlator. [Andersen et al.](https://arxiv.org/abs/1808.05007) use stochastic LapH on CLS, with different ensemble coverage for phase shifts and current matrix elements. The [workload comparison](pion-scattering.md) details that distinction.

Above a second two-body threshold one level constrains a combination of production amplitudes. [Ortega-Gama, Dudek and Edwards, Eqs. (9)–(10)](https://arxiv.org/pdf/2407.20617#page=4) separate scattering information and smooth functions for $\pi\pi$ and $K\bar K$. Their description couples multiple energies to determine the two functions. The kaon result is the **isovector part**, leaving out the allowed isoscalar current. Only the pion result gives the full electromagnetic form factor in the isospin limit studied.

## Reuse of a current insertion and a mode-count discrepancy

The ensemble is anisotropic $24^3\times256$, $m_\pi=284$ MeV, $m_K=519$ MeV, $a_s/a_t=3.455(6)$. A local current requires unsmeared quark fields at its insertion. Generalized perambulators containing this insertion were already available from a calculation of $\gamma K\to K\pi$. For isovector production only the light subset was required. The spectrum used 400 gauge configurations and production correlators used 348 of them.

| Record | Evidence |
| --- | --- |
| [Earlier elastic $\pi K$ study, Table I](https://arxiv.org/pdf/1904.03188) | The row at 284 MeV lists 400 configurations, four time sources and 162 vectors. |
| [Radiative $K^*$ calculation, Table I and footnote 1](https://scoap3-prod-backend.s3.cern.ch/media/files/74786/10.1103/PhysRevD.106.114513.pdf#page=2) | The authors explicitly correct the earlier 162 to **160** and state that their own 348-configuration calculation used 160 too. |
| [Related $\pi\pi$ spectroscopy, Table I](https://arxiv.org/pdf/2303.10701) | The 283 MeV row specifies 160 and 256 vectors for spatial sides 24 and 32. It reports 393 and 475 configurations. |
| [Timelike form factors, published §IV](https://scoap3-prod-backend.s3.cern.ch/media/files/89671/10.1103/PhysRevD.110.094505.pdf#page=5) | The text reports **162** Laplacian eigenvectors and identifies the reused generalized perambulators in the following paragraph. The same statements are in [the preprint](https://arxiv.org/pdf/2407.20617#page=4). |

The published correction unambiguously applies to the earlier $\pi K$ table. The repeated value in the timelike paper may be another transcription error. The records above leave the relationship between the full basis stated for its spectrum and the reused current data unresolved. A precise inversion count for all stages cannot be inferred by multiplying a single rank by both sample counts.

The [timelike paper's acknowledgments](https://arxiv.org/pdf/2407.20617#page=18) explicitly assign Chroma, QUDA, QUDA-MG, QPhiX, MG PROTO and QOPQDP to quark propagator work. They distinguish facilities used to generate gauge fields from broader access to Jefferson Lab, OLCF, NERSC and TACC. Neither a common solver for all propagators nor a number of simultaneously participating GPUs is specified.

## A robust result can coexist with a poor global fit

* [Appendix A and Fig. 20](https://arxiv.org/pdf/2407.20617#page=21) actually test adding $\pi\omega$-like and $\pi\phi$-like interpolators. Nearly degenerate extra levels appear, yet the identified kaon-pair level changes little. For four pions, small effects in this energy region were **assumed** using phenomenology. The evidence for these exclusions differs.
* [§VIII and Appendix C](https://arxiv.org/abs/2407.20617) identify the finite-volume corrections as a major source of error. They are highly correlated through a small set of fitted scattering parameters. The elastic analysis reconstructs correlations using the distribution of levels, treating four on-resonance points separately. In the coupled fit the authors incorporate uncertainty in the corrections through a covariance contribution.
* [Table I, row c](https://scoap3-prod-backend.s3.cern.ch/media/files/89671/10.1103/PhysRevD.110.094505.pdf#page=16) uses 32 matrix elements and four coefficients. The reference $\chi^2/{\rm dof}$ is $126.9/28=4.53$ [as detailed in Eq. (G2)](https://scoap3-prod-backend.s3.cern.ch/media/files/89671/10.1103/PhysRevD.110.094505.pdf#page=27). The alternative scattering amplitude gives 2.48, attributed to **larger correction uncertainties**. An iterative covariance prescription with the reference amplitude gives 4.92. A lower ratio here is compatible with a less precise conversion.
* [Figs. 17–19 and §XI](https://arxiv.org/abs/2407.20617) show a comparatively stable pion form factor, greater sensitivity for the kaon near threshold, and compatible ρ pole couplings from different fits. Below its threshold the kaon channel has exponentially suppressed sensitivity in the finite-volume matrix elements. At the simulated mass the authors quote $|f_V|=0.224(6)$ and $\Gamma_{\rho\to e^+e^-}=8.9(5)$ keV in their convention. Stability of this residue does not certify the detailed energy dependence of both channels.

## Direct spectral approaches have a different limiting problem

At physical pion mass four pions are already kinematically allowed near the ρ. Extending a two-channel two-body calculation across the kaon threshold on a heavier lattice and treating the physical four-pion region are distinct achievements.

[Bulava and Hansen](https://arxiv.org/abs/1903.11735) derive a route using smeared finite-volume spectral functions, taking infinite volume before removing the regulator and isolating the external-particle poles. [Patella and Tantalo](https://arxiv.org/abs/2407.02069) give a related constructive result for wave-packet scattering using Haag–Ruelle theory and linear combinations of discrete-time Euclidean correlators in infinite volume. Approximation with arbitrarily precise inputs leaves the statistical feasibility of those combinations open.

[Morandi et al., Table 1 and Figs. 2–4](https://arxiv.org/pdf/2603.04094#page=5) report an exploratory calculation on 50 configurations of RBC/UKQCD 48I, $48^3\times96\times24$ with $2+1$-flavor Möbius domain-wall fermions, $m_\pi=139.2(4)$ MeV and $m_\pi L=3.863(6)$. They use a grid of 64 point sources, a sequential inversion at the current, $\gamma_5$ hermiticity, three current times and the first nonzero momentum shell. A seven-operator GEVP provides six low energies for a constrained reconstruction. Three states appear to saturate the plotted smeared result. The paper credits CINECA.

Two choices of external operator give compatible results for smearing width $\sigma/m_\pi\lesssim1$. The required separation $1/L\ll\sigma\ll m_\pi$ is limited on this box. The authors have not taken the infinite-volume limit in that report. [The subsequent Lattice 2026 program, contribution 125](https://indico.global/event/16565/sessions/23988/) announces an inverse-problem determination. The program entry alone does not specify a new sequence of volumes or limiting errors.

Finally [Hansen and Kanwar](https://arxiv.org/abs/2610.03553) study a bilateral Laplace transform in position space. The stated domain for the pion form factor includes $\operatorname{Re} Q^2>-4m_\pi^2$. This provides complex and subthreshold information, without giving the boundary values on the two-pion cut by that inequality. The numerical test is in the two-dimensional $O(3)$ model. Direct truncation had substantial finite-volume effects, and modeling the long-distance tail improved stability. Neither this test nor the single-volume QCD study establishes a precision determination on the physical cut at arbitrary energy.
