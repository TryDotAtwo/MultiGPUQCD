# When does a magnetic field induce a chiral current?

[Review](README.md) · [Magnetoconductivity](magnetoconductivity.md) · [Electric transport](electric-conductivity.md) · [Axial fluctuations](axial-window.md) · [Field dependence of operators](field-response.md)

Lattice studies report zero, local currents with opposite signs, a response approaching the free value, and suppression below the crossover. Two distinctions resolve much of the apparent conflict. A derivative of a spatially averaged equilibrium current differs from a local measurement or a correlation at a particular Euclidean time. Interchanging the source and the measured current also changes the question.

| Response | Source and observable | What must be specified |
|---|---|---|
| Equilibrium chiral magnetic effect (CME) | Axial source $\mu_5$, vector current parallel to $B$ | Current conservation, contact terms, spatial average and static limit |
| Local CME | Space-dependent field, longitudinal current profile | Field shape and whether the response is integrated |
| Dynamical CME | Axial charge and vector current at separated times | Retarded response or which Euclidean information about it is available |
| Chiral separation effect (CSE) | Vector chemical potential, axial current along $B$ | Flavour assignment, mass, chemical-potential limit, sector and normalization |
| Magnetoresistance | Two vector currents | Frequency resolution and longitudinal versus transverse projection |

## An apparent equilibrium signal and a discriminating comparison

[Yamamoto, Eq. 5](https://arxiv.org/pdf/1105.0385#page=3) measured a longitudinal current proportional to $\mu_5 qB$ with fitted coefficient 0.013(1) after factoring out six equal-charge colour and flavour degrees of freedom. The [conference account, Eq. 3.3](https://arxiv.org/pdf/1108.0937#page=4) notes the renormalization issue for the local vector current. The [longer study, Table II and §V](https://arxiv.org/pdf/1111.4681#page=5) adds quenched Wilson calculations varying mass, lattice spacing, temperature and volume. All of those variations can retain the same operator problem.

[Brandt et al., §§4.1–4.2 and Fig. 6](https://arxiv.org/pdf/2405.09484#page=18) revisit the **quenched** comparison at the earlier parameters using a response at zero axial source. They recover the earlier nonzero signal with a local Wilson vector current. In the comparison with the conserved current the result is consistent with zero. Matching the old signal with the old current and losing it on changing the current is stronger evidence for an operator artifact than agreement among continuum fits with that same local definition.

The [free-fermion tests](https://arxiv.org/pdf/2405.09484#page=15) expose a second way to obtain a spurious signal. In the staggered formulation the current itself depends on the source. Differentiation generates an extra term, often called the tadpole. Omitting it spoils the cancellation even on extrapolation. In their Wilson implementation the longitudinal vector insertion has no such $\mu_5$ dependence. Which derivatives are present depends on both discretization and observable. The two actions cannot be compared by simply matching the number of traces.

[The physical-mass calculation, Fig. 7](https://arxiv.org/pdf/2405.09484#page=19) uses existing $2+1$-flavour staggered configurations in magnetic fields. The thermal geometries are $24^3\times6$, $24^3\times8$, $28^3\times10$ and $36^3\times12$, with $24^3\times32$ and $32^3\times48$ cold references. A joint spline and cutoff analysis over 100–400 MeV finds the global equilibrium coefficient consistent with zero. The result applies to the response defined there, with a conserved vector and anomalous axial current.

## What survives locally?

The [inhomogeneous-field study, Figs. 1–3](https://arxiv.org/pdf/2409.17616#page=3) includes connected and disconnected contributions in physical $2+1$-flavour QCD. For a weak profile of width about 0.6 fm the centre and edges carry oppositely directed currents. The integral vanishes. The [thesis discussion, §6.4](https://arxiv.org/pdf/2509.06712#page=127) explicitly cautions that the numerical slope depends on the profile. It cannot be read as a universal uniform-field transport coefficient.

[Appendix C, Fig. 9](https://arxiv.org/pdf/2409.17616#page=10) compares full, valence-only field and connected-plus-contact estimates. They agree within the sensitivity of this study, including checks out to $eB/T^2\simeq83$ at 113 MeV and 114 at 155 MeV. Two approximations are being tested. One changes the sampling measure and the other changes the contraction content. Neither comparison proves an identity for other observables.

A related [magnetization study, Eq. 2.4](https://arxiv.org/pdf/2405.06557#page=4) has $\mathbf j=\nabla\times\mathbf M$. With $B_z(x)$ this current points in the **y** direction. The localized CME above concerns the **z** component in response to an axial source. A picture of a nonuniform induced current alone does not identify the mechanism.

## A separated-time correlator leaves a real-time question open

[Buividovich, §§V–VI](https://arxiv.org/pdf/2404.14263#page=10) proposed the Euclidean axial-charge–vector correlator in a magnetic field to constrain response to thermal fluctuations. The preliminary two-colour result was close to the free expectation. The paper identifies sea-field dependence, disconnected diagrams, renormalization, volume and continuum control as limitations. The [later finite-density work](https://arxiv.org/pdf/2605.04743v2#page=11) also finds mild density dependence and allows some low-temperature suppression. It uses small quantized fields applied to valence quarks.

[The three-colour Lattice proceedings, §§3–5](https://arxiv.org/pdf/2502.01155#page=7) report pronounced suppression of the midpoint below the respective transitions in quenched Wilson ($m_\pi\simeq750$ MeV, $T_c\simeq270$ MeV) and dynamical staggered calculations (physical point, about 155 MeV). The authors compare to the earlier two-colour finding. Several features changed together. The proceedings omit disconnected terms and show distinct free staggered cutoff behaviour for $N_t\bmod 4=0$ and 2, relevant to comparing 8 with 6 or 10.

Equality between CME and CSE **midpoint correlators** holds at the stated perturbative order. Its extension to interacting QCD is a conjecture there. A value at $\tau=\beta/2$ is one integral of the spectral function. It fixes neither the whole retarded function nor the response of a spatially averaged static current.

## The reversed source and current have their own evidence

[Puhr and Buividovich](https://arxiv.org/pdf/1611.07263#page=2) used quenched fields with massless finite-density overlap valence quarks and a covariant axial current. They separated topological sectors on $6\times18^3$, $14^4$ and $8^4$. Suppression in small topologically nontrivial volumes and little evidence of a correction on larger lattices led them to suggest small or vanishing corrections in the thermodynamic limit. The [conference account](https://arxiv.org/pdf/1712.01579) is part of that line of evidence.

[Brandt et al., §§3.2–3.3](https://arxiv.org/pdf/2312.02945#page=14) instead find strong low-temperature suppression in their quenched comparison as well as in physical-mass $2+1$-flavour data extrapolated to the continuum. They explicitly flag the earlier massless overlap setup. In the quenched theory the Polyakov sector changes the effective vector chemical potential and the fluctuations. They rotate to the real sector. [The summary](https://arxiv.org/pdf/2312.02945#page=17) also records residual dependence on the flavour combination even after the elementary charge and colour factors are removed. Quenching alone cannot explain every difference between the studies. The separate roles of mass, sector selection and limits have not been isolated in this comparison.

The CSE and equilibrium CME physical studies both use existing magnetic ensembles with matching reported geometries. Their agreement on the need for conserved vector insertions is useful across observables. Counting them as independent production campaigns, or inferring distributed solve performance from those geometries, would require further evidence.
