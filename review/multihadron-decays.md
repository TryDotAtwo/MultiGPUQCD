# A current converting one hadron into two

[Timelike production](timelike-forms.md) · [Scattering poles](vector-poles.md) · [Heavy-meson recoil](heavy-recoil.md) · [Unsmeared fields and storage](local-current-fields.md)

[Erben's Lattice review, refs. 80–86](https://arxiv.org/pdf/2501.19302) connects strong spectra to electromagnetic and weak transitions. Three changes matter for comparing calculations. The outgoing state occupies a finite-volume energy level, the current injects its own momentum, and extracting a resonance residue entails continuation in the invariant mass of the outgoing pair.

For the spinless two-body setting of [Briceño, Hansen and Walker-Loud, Eqs. (2), (103)](https://arxiv.org/pdf/1406.5965), in their Fourier and state normalization,

$$
2E_i\,|\langle n,L|\widetilde J|i,L\rangle|^2 =
{\cal A}^\dagger {\cal R}_n {\cal A}.
$$

The residue matrix depends on the strong amplitude, geometry and level. The transition vector lives in channel and partial-wave space. One such scalar constraint generally leaves multiple components undetermined. The relation neglects exponentially small finite-volume corrections and assumes the relevant on-shell channels are covered by the two-body formalism. [Briceño, Dudek and Leskovec](https://arxiv.org/abs/2105.02017) explored coupled-channel identifiability with synthetic data in two resonant models. That study supplies a feasibility test, with no ensemble generation or accelerator scaling measurement.

## Two routes to the pion photocoupling

| Lattice calculation | Actual correlator construction | Scope of the evidence |
|---|---|---|
| [Briceño et al., Table I, Fig. 1 and acknowledgments](https://arxiv.org/pdf/1604.03530) | Anisotropic $20^3\times128$, $m_\pi\simeq400$ MeV, 603 configurations, four source times, 128 distillation modes. Spatial improved current, variationally optimized two-pion states, topology classes A–C. | A function of virtuality and $\pi\pi$ energy continued to the $\rho$ pole. Chroma and QUDA are explicitly credited. |
| [Alexandrou et al., Table I, Fig. 1, Eqs. (43)–(50)](https://arxiv.org/pdf/1807.08357v5) | Clover $32^3\times96$, $m_\pi\simeq320$ MeV, 1041 configurations. Point, sequential and stochastic timeslice propagators. Diagrams (c,d) reuse separately Fourier transformed pieces at several momenta. Diagrams (e,f) use spin dilution and the one-end trick. | Qlua is credited. Two scattering descriptions give similar photocouplings even though the transition amplitudes separate at larger invariant mass. |

Both omit diagrams where the current closes on itself. For a degenerate light and strange triplet the electromagnetic charges sum to zero and such loops cancel. This argument does not bound their size at the simulated nondegenerate masses. An estimate in a different hadron is not a channel-specific uncertainty. These calculations also differ in quark mass, volume, lattice action or anisotropy and current construction. Their configuration counts cannot rank the two estimators by cost at common error.

### Why the publication version matters

The [2022 erratum, E1–E5 and §III](https://link.aps.org/pdf/10.1103/PhysRevD.105.019902) explicitly credits the dispersive follow-up. Three distinct corrections apply to the **original publication**. The linked v5 preprint already incorporates them.

* The charged final state uses $V^{(u)}=V_{I=1}/\sqrt2$. The cross section in the original plot halves.
* The width is $\Gamma=(4/3)\alpha k_\gamma^3 |G_{\rho\pi\gamma}|^2/m_\pi^2$ with $k_\gamma=(m_\rho^2-m_\pi^2)/(2m_\rho)$. The missing factor of two here goes in the opposite direction. The lattice coupling remains $0.0802(32)(20)$. Replacing masses by physical ones while holding this dimensionless coupling fixed gives **168(13)(8) keV**, against the cited experimental 68(7) keV. The latter corresponds to $0.0508(26)$. The estimate lacks a controlled light-mass and continuum extrapolation.
* The resonance location has negative imaginary part in $s$ in this convention. The sign of the imaginary form factor changes, leaving its magnitude intact.

[Niehus, Hoferichter and Kubis, §§4–5 and Eqs. (5.1)–(5.3)](https://arxiv.org/pdf/2110.11372) jointly analyzed the same two lattice data sets, labelled approximately 317 and 391 MeV. Their inverse-amplitude treatment of the phase shift enters the finite-volume factors and the dispersive equations. A pole term in the subtraction functions changes the physical central value of $|g_{\rho\gamma\pi}|$ from 0.51 to 0.66 in inverse GeV. Data alone do not decide between these descriptions. The combined result is $0.60^{+0.12}_{-0.09}(3)(7)$ in inverse GeV, with the final error for the subtraction parametrization. Their convention gives $|G|=m_\pi|g|/2$. Holding $G$ fixed through a large change of pion mass imposes a specific inverse-mass dependence on $|g|$. This difference persists after correcting the width normalization. Two masses from different calculations also confound mass dependence with changes in cutoff and scale setting.

## A partial wave needed for the conversion

[Radhakrishnan, Dudek and Edwards, Table I, Fig. 3, §VIII and Appendix F](https://arxiv.org/pdf/2208.13755) study $\gamma K\to K\pi$ on $24^3\times256$ at $m_\pi=284$ MeV. There are 348 configurations, 160 modes and 128 sampled points in $(Q^2,E_{K\pi})$. These count different things. Generalized perambulators carry a current between unequal or equal endpoint times. Completely disconnected current insertions are omitted. Chroma, QUDA, QUDA-MG, QPhiX, MG PROTO and QOPQDP are credited specifically for propagators.

The moving-frame $A_1$ irreps give broad energy coverage. Even for this P-wave transition the **normalization** in these irreps depends on S-wave scattering. Including it brings matrix elements into agreement with those from irreps insensitive to that wave at similar energies. The paper's two physical-mass estimates of the charged radiative width, 40(6) and 37(5) keV, hold $f_R(0)$ and $f_R(0)/m_K$ fixed respectively. They are conditional translations of a common simulated result. Some of the same current insertions appear in [a later timelike calculation](timelike-forms.md).

## How far did the weak calculations get?

[UKQCD's earlier $B\to\rho$ study](https://arxiv.org/pdf/hep-lat/0402023) used quenched ensembles, two lattice spacings and heavy-mass extrapolation from near charm. Its single-vector final state and partially integrated rate do not resolve a dipion mass distribution. The [preliminary $B\to\pi\pi$ report](https://arxiv.org/pdf/2212.08833), [later determination](https://arxiv.org/pdf/2501.00903) and [supplement, Table III and Figs. 4–5](https://journals.aps.org/prl/supplemental/10.1103/PhysRevLett.134.161901/supplemental_material.pdf) describe the development of a two-hadron treatment.

* On one $2+1$ clover ensemble, $32^3\times96$, $a=0.11403(77)$ fm, $m_\pi\simeq320$ MeV, the supplement lists **1039** configurations. The table in the related electromagnetic work lists 1041. Similar ensemble parameters do not imply exactly the same sample. The bottom uses anisotropic clover. The contractions retain the forward, sequential and stochastic construction with a sequential bottom line to reduce noise.
* Three source–sink separations, 15 finite-volume states, eight irreps and four total momenta give access to high $q^2$ and low dipion mass. The quoted ranges are $5.87<a^2q^2<6.91$ and $0.40<a\sqrt{s}<0.59$. The 64 vector and 183 axial matrix elements enter model averaging of fits to three-point functions and ratios. The axial form factors enter a simultaneous fit with a kinematic constraint.
* The reported order 2% statistical uncertainty concerns resonance form factors **where data exist**. Continuing to the pole retains less information than the full dependence on both $s$ and $q^2$. The calculation does not establish a total uncertainty of 2% in $|V_{ub}|$. Its facility list, from USQCD to OLCF, supplies no rank breakdown or time per form factor.

For $B\to K\pi\ell^+\ell^-$, [Erben et al.](https://arxiv.org/pdf/2603.17900) report the storage-intensive local-current construction and first two-point signals. The [source and storage comparison](local-current-fields.md) separates that stage from an extracted transition. A finite-volume mapping, a measured matrix element, a pole form factor and a physical differential rate are four different levels of evidence.
