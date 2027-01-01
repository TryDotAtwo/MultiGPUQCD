# Does the same entropy density imply the same jet transport coefficient?

[Review](README.md) · [The GPU and gradient-flow calculation](jet-flow.md) · [Equation of state](thermal-eos.md) · [Shifted boundaries](shifted-eos.md)

Two groups report agreement for the **quenched**, leading-order, leading-twist contribution to transverse broadening per unit length for an asymptotically energetic quark. There is a factor of two between their printed conversions of entropy density to $\hat q$. This is a comparison of equations. The same factor cannot be assigned to the numerical data from that comparison alone.

## Where the four-dimensional calculation enters

[Majumder](https://arxiv.org/pdf/1202.5295) analytically continues an auxiliary amplitude away from the thermal cut and expands in local operators. The [early SU(2) numerical study](https://arxiv.org/pdf/1303.0318) finds the leading contribution larger than the next one in the deep Euclidean region for the temperatures and energies considered. [The pure-glue conference study](https://arxiv.org/pdf/1901.03878) precedes the quenched and dynamical SU(3) treatment. These arguments operate within a factorization of a hard scattering and a thermal matrix element. They do not simulate a finite-energy parton traversing the medium.

[Kumar, Majumder and Weber, §III](https://arxiv.org/pdf/2010.14463v4#page=5) measure clover field strengths and covariant derivatives on $N_s=4N_\tau$, $N_\tau=4,6,8$, with symmetric $N_s^4$ references. They identify MILC and the USQCD stack, Wilson heat bath for pure gauge, RHMC with HISQ and tree-level Symanzik gauge action for $2+1$ flavours, $m_l=m_s/20$ and a continuum pion near 160 MeV. For the leading term the vacuum result vanishes within errors. Vacuum subtraction does not in general remove mixing of higher-twist operators with temperature-dependent lower-dimensional ones.

* [Quenched analysis, Fig. 3 and Eqs. 35–38](https://arxiv.org/pdf/2010.14463v4#page=7). Ward-identity factors normalize the triplet operator. Coarser data are interpolated to the finest temperatures. The two finer spacings give the central linear extrapolation in $1/N_\tau^2$, the spread to a three-spacing quadratic fit contributes to the systematic. The uncertainty of the normalization at strong bare coupling is only indirectly covered.
* [Dynamical estimate, Fig. 5 and §IV](https://arxiv.org/pdf/2010.14463v4#page=8). The gluonic part of the tensor mixes with quark operators. The reported $N_\tau=6$ estimate uses tadpole improvement and assigns a 30% uncertainty for renormalization and cutoff effects. A direct reuse of the pure-gauge parametrization would encounter a pole in the relevant bare coupling range. A full-QCD continuum curve using $s$ alone would lack the required separation of gluon and quark contributions.
* [The follow-up proceedings, §§3–4](https://arxiv.org/pdf/2307.08834#page=4) explicitly discuss the order of limits. At finite parton energy the growing ultraviolet cutoff can invalidate the expansion in momentum over parton energy. They list $N_\tau=10$ in addition for the quenched calculation. This extra size cannot be read back into the published three-spacing extrapolation.

## Three normalizations side by side

Use $\alpha_s=g^2/(4\pi)$, $N_c=3$ and $C_F=4/3$ for the quark comparison. All three use a thermal discontinuity width of approximately $2\sqrt{2}T$ in light-cone coordinates. It is an estimate within the treatment of the cut. The results below retain the assumptions of one-gluon exchange, the medium at rest and infinite quark energy.

| Source | Printed path | Result for $\hat q/s$ in pure SU(3) |
|---|---|---|
| [Phys. Rev. D 106, 034505, Eqs. 8, 16, 18–20](https://link.aps.org/pdf/10.1103/PhysRevD.106.034505#page=4), also [arXiv v4](https://arxiv.org/html/2010.14463v4) | $c_0=16\sqrt{2}\pi\alpha_s C_F/(N_c^2-1)$. Eq. 19 identifies the matrix element in Eq. 18 divided by $T^4$ with $s/(2T^3)$ | $2\pi\alpha_s/3$ |
| [Kumar, Majumder, Soudi and Weber, Eqs. 6, 9–11 and footnote 4](https://arxiv.org/pdf/2307.08834#page=5) | First define broadening for component $j$ with $c_{0R}g^2=\sqrt{2}C_Rg^2$. Include $1/4$ from the colour trace and light-cone conversion with explicit adjoint components. Sum $j=1,2$ in Eq. 11 | $C_Fg^2/8=2\pi\alpha_s/3$ |
| [Shu and Zhang, Eqs. 1 and 3–9](https://arxiv.org/html/2609.25089v1) | $c_0=8\sqrt{2}\pi\alpha_s/N_c$. The traced light-cone matrix element divided by $T^4$ becomes $s/(4T^3)$ | $\pi\alpha_s/3$ |

## What the factor can and cannot explain

This is an algebraic comparison of the conventions in the cited equations.

1. The first and third prefactors $c_0$ coincide for a quark. Dividing by the stated dimensionless width gives $4\pi\alpha_s/N_c$ in both. The difference occurs when relating the leading matrix element to the entropy.
2. With $\operatorname{Tr}(t^at^b)=\delta^{ab}/2$, the renormalized **Cartesian** trace of the magnetic minus Euclidean electric combination in [Eqs. 30 and 34–35 and Fig. 3](https://arxiv.org/pdf/2010.14463v4#page=6) is $sT/2$ in the plasma rest frame. In a convention with the coupling absorbed into the lattice field this trace is divided by $g_0^2$ first. The factor $1/2$ here is the colour trace.
3. Under $F^{+j}=(F^{0j}+F^{3j})/\sqrt{2}$ the **light-cone** product has another $1/2$. The mixed term vanishes in the rest frame and Wick rotation gives the relative minus sign. Thus the traced product in Eq. 16, read literally with this convention, corresponds to $sT/4$. This reproduces [Shu and Zhang's Eq. 9](https://arxiv.org/pdf/2609.25089v1#page=3). The trace is explicit in Eq. 16 of the earlier paper and absent from the notation of Eqs. 18–19. Treating the colour-summed product and the traced product as identical would lose a factor.
4. The proceedings explicitly account for **both** halves. Their starting prefactor $\sqrt{2}C_Fg^2$ is twice $8\sqrt{2}\pi\alpha_s/N_c$ at $N_c=3$. The proceedings therefore cannot be reconciled with the third line solely by inserting a further light-cone conversion. A comparison of the initial scattering normalization is required as well. [Idilbi and Majumder, Eqs. 47–49](https://arxiv.org/pdf/0808.1087#page=13) use a diffusion constant and total two-dimensional broadening per light-cone length in a nuclear medium. Importing that constant also requires tracking $4D$ and the choice of length.

The earlier [results section](https://arxiv.org/pdf/2010.14463v4#page=8) points specifically to Eq. 16 for Fig. 5. Its quenched data and the [later comparison in Fig. 5](https://arxiv.org/pdf/2609.25089v1#page=9) are discussed as numerically compatible. The later [Table III](https://arxiv.org/pdf/2609.25089v1#page=8) gives 1.130 at $1.5T_c$. Keeping that same entropy and running coupling and replacing just the printed coefficient would give 2.260. This last number is a conditional rescaling, **not** a measurement by either group. The production analysis converting each earlier matrix element to a plotted point is not established by these equations. A factor-of-two discrepancy between the plotted measurements, or an error in a particular code, does not follow.

Both calculations concern the medium term within the stated truncation. Even agreement on the thermal tensor cannot settle finite-energy radiation, logarithms from other momentum regions, or the normalization of a jet observable inferred from a collision model.
