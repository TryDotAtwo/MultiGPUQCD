# When the spectrum does not settle the type of scalar pole

[Near-threshold ππ](pion-threshold.md) · [Vector poles](vector-poles.md) · [Subthreshold two-baryon amplitudes](two-baryon-spectrum.md)

A subthreshold pole on the physical sheet describes a bound state. A real subthreshold pole on the adjoining unphysical sheet is a virtual state. A complex resonance pole can also have a real part below threshold. The distinction requires the sheet and analytic structure of the amplitude in addition to its fit quality on the real axis. The light scalars give two different tests of how far this distinction can be resolved using existing lattice data.

## The σ across pion masses

[Briceño et al., Fig. 5](https://arxiv.org/pdf/1607.05900#page=4) include the disconnected contributions in $I=0$ $\pi\pi$ scattering. At $m_\pi\simeq391$ MeV they find a bound-state mass of $758(4)$ MeV across successful fits. At the lighter mass, labelled 236 MeV there, fits agree on a broad resonance but give widely scattered complex positions. The pole lies far from the real energies constrained by the spectrum.

[Rodas, Dudek and Edwards, Table I](https://arxiv.org/pdf/2303.10701#page=3) fill in two intermediate masses and analyze $I=0,1,2$ together in the sense of using common ensembles. The amplitude fits at this stage are partial-wave specific.

| Approximate $m_\pi$ | Spatial lattice, $T/a_t=256$ | Configurations | Distillation vectors | Result in the isoscalar S wave |
|---|---|---:|---:|---|
| 330 MeV | $24^3$ | 473 | 160 | Bound by roughly 3 MeV |
| 283 MeV | $24^3$, $32^3$ | 393, 475 | 160, 256 | Virtual state or subthreshold resonance, dependent on the acceptable fit |

The [discussion and computing record](https://arxiv.org/pdf/2303.10701#page=15) give a useful control. The isovector P wave yields an isolated narrow resonance with a much more stable pole trajectory. The study traces contractions to Jefferson Lab and ensemble generation to Oak Ridge and NERSC. It names Chroma, QUDA, QUDA-MG, QPhiX and QOPQDP without assigning the whole calculation to one backend. The number of accurately measured levels and the distance of the pole from them are distinct issues.

### Where the other isospins enter

[Rodas et al., dispersive analysis, Eqs. 3–7](https://arxiv.org/pdf/2304.03762#page=4) feed the imaginary parts of the partial waves into dispersion relations. Crossing relates contributions from other channels to the left-hand cut. The subtraction terms also couple the scattering lengths. An elastic unitary fit to each wave separately need not satisfy these constraints. The study applies this test at about 239 and 283 MeV, using the mass labels of that paper.

Two checks have different roles. One compares dispersed and input amplitudes with propagated errors. Broad errors can make that test insensitive, so the authors also compare the dispersed values with the lattice information. They retain combinations with $d^2/N_{\rm smpl}<1$ and $\widetilde\chi^2/N_{\rm lat}<2$ in each of S0, P1 and S2, holding P1 fixed after finding little effect from changing its parameterization. [Appendix B](https://arxiv.org/pdf/2304.03762#page=13) checks looser cuts at the lighter mass. These are analysis selections with a reported sensitivity test. They have no interpretation as universal confidence thresholds. [Appendix C](https://arxiv.org/pdf/2304.03762#page=15) discusses how fewer subtractions increase sensitivity to the weakly constrained high-energy input.

* At 239 MeV the admissible broad-pole region contracts sharply. [Figs. 8–9 and discussion](https://arxiv.org/pdf/2304.03762#page=8) show a residual ambiguity at 283 MeV. Some very uncertain positions are omitted from the plot. Near coalescence of a conjugate pair, a double root generically splits with the square root of a perturbation. Indeed, for an analytic inverse amplitude with local form $A(s-s_0)^2+B\epsilon$ and nonzero $A,B$, the leading displacements are $\pm\sqrt{-B\epsilon/A}$. Thus small parameter errors can change the pole classification even with a reduced spread among parameterizations.
* At 391 MeV a physical-sheet pole requires a different representation. The crossed bound-state exchange generates a cut upon projection. [Cao et al., Eq. 14 and §VI](https://arxiv.org/pdf/2303.02596#page=10) put the bound pole into extended Roy equations, using higher-energy lattice input, D waves and Regge contributions. Their $759^{+7}_{-16}$ MeV agrees with the earlier bound-state result. They also discuss additional singularities and possible interpretations on the second sheet. Agreement on the bound state alone does not validate every such interpretation.

## The κ at the same heavy pion mass

The strange scalar $\kappa$ or $K_0^*(700)$ is distinct from the vector $K^*(892)$. The change of analytic treatment here alters the preferred classification even at fixed nominal $m_\pi\simeq391$ MeV.

1. [Wilson et al., coupled πK and ηK spectra](https://arxiv.org/pdf/1411.2004#page=24) found a virtual state in every successful description they considered. Its position varied with the parameterization. [The paper](https://arxiv.org/abs/1411.2004) records Chroma and QUDA use at Jefferson Lab and separately lists the generation resources. In a later [four-mass elastic study](https://arxiv.org/abs/1904.03188) the collaboration explicitly limits what conventional continuation from real-energy data can establish in the S wave. The P-wave pole has a clearer evolution.
2. [Cao et al., Eq. 4](https://arxiv.org/pdf/2412.03374#page=4) use inelastic $\pi K$ input, crossed $\pi\pi\to K\bar K$ amplitudes, bound-state information and Regge contributions. The Roy–Steiner analysis gives a broad pole at $\sqrt{s_\kappa}=966^{+41}_{-24}-i\,198^{+38}_{-17}$ MeV. The [extended treatment, §VII, Eq. 114 and Appendix B](https://arxiv.org/pdf/2506.10619#page=44) develops the domain of continuation and other singularities. The identical central result in these papers is one line of evidence.
3. The shorter paper also reports a particularly discriminating change. Omitting both crossed pole terms and the other non-Cauchy off-diagonal contributions from the $I=1/2$ S-wave equation gives virtual poles at 312 and 910 MeV. This is a qualitative return to virtual-state structure. It does not reproduce the earlier pole locations or isolate the contribution of one exchange. The authors place a branch point from the crossed scalar near 491 MeV, significant relative to an earlier 600–750 MeV virtual-pole range and a roughly 940 MeV $\pi K$ threshold.

The dispersive solution uses extra input and analytic constraints. The removal comparison supports a mechanism for the discrepancy while changing several terms at once. The evidence weighs against treating success across a family of real-axis fits that share an omitted cut as robustness to that cut. None of these heavy-pion poles is a direct physical-mass determination.
