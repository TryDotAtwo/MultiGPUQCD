# When the smaller matching correction gives the larger error

[Review](README.md) · [Gauge convergence and copies](npr-gauge.md) · [Axial observables](axial-charge.md) · [Moments](mellin.md) · [Two-current measurements](double-beta.md)

The intermediate renormalization prescription affects both the lattice measurement and the perturbative series. The two effects can favour different prescriptions for the same operator. A direct comparison is possible in the [overlap-valence calculation, Tables VI and VIII](https://arxiv.org/pdf/2204.09246#page=8). The authors use the same 64I ensemble, a $64^3\times128$ domain-wall sea at about 0.084 fm, and quote the following percentage uncertainties for ratios after conversion to $\overline{\rm MS}$.

| Quantity | Intermediate scheme | Statistical | Conversion | Range in $a^2p^2$ | Separate fit-model entry | Total |
|---|---|---:|---:|---:|---:|---:|
| $Z_S/Z_V$ | RI/MOM | 0.08 | 2.29 | 0.03 | — | 2.36 |
| $Z_S/Z_V$ | RI/SMOM | 0.59 | 0.23 | 1.29 | 5.10 | 5.30 |
| $Z_T/Z_V$ | RI/MOM | 0.01 | 0.40 | 0.01 | — | 0.41 |
| $Z_T/Z_V$ | RI/SMOM | 0.23 | 0.81 | 0.36 | 0.46 | 1.03 |

These are selected columns and the reported totals. The dash indicates no separate row in that budget. The smaller scalar conversion uncertainty at the symmetric point coexists with a larger total. The tensor conversion already goes the other way. The authors credit GWU code through HIP and SNSC, OLCF and Stampede resources. They give no per-scheme multi-GPU timing for these errors.

## Which momenta are hard?

[Martinelli et al.](https://arxiv.org/pdf/hep-lat/9411010#page=7) define off-shell renormalization using gauge-fixed Green functions. The scale should be high compared with infrared physics and well below the cutoff. Taking both external virtualities large can leave the insertion momentum small. For example the forward pseudoscalar channel can retain a pion contribution with inverse powers of the quark momentum.

For the chiral-limit **difference of the vector and axial vertices**, [RBC/UKQCD, Fig. 5 and Eqs. 37–38](https://arxiv.org/pdf/0712.1061#page=15), make the distinction quantitative. Weinberg power counting for nonexceptional routing puts six external fermion legs and one current on the hard subgraph, of degree $4-6(3/2)-1=-6$. At zero transfer the large momentum can pass through a subgraph with four fermion legs, of degree $4-4(3/2)=-2$. This allows a $1/p^2$ contamination in place of the expected $1/p^6$ suppression. The counting concerns this symmetry-breaking contribution. It supplies no bound on all terms of a projected Green function.

[Sturm et al., Eq. 29](https://arxiv.org/pdf/0901.2599#page=11) take symmetric kinematics, in Euclidean notation $p_1^2=p_2^2=(p_1-p_2)^2=\mu^2$. For equal spatial extents, integer components $(n,n,0,0)$ and $(0,n,n,0)$ illustrate the geometry. The one-loop Landau-gauge mass conversion to $\overline{\rm MS}$ has coefficient $-0.4841391\ldots$ multiplying $C_F\alpha_s/(4\pi)$ in their RI/SMOM prescription, compared with $-4$ for RI′/MOM. That is one coefficient of one matching factor.

[The IMOM study, Figs. 5–6 and §5](https://arxiv.org/pdf/2112.11140#page=13) actually varies $\omega=(p_1-p_2)^2/p_1^2$ with equal leg virtualities and two projectors. On RBC/UKQCD domain-wall ensembles at inverse spacings about 1.79 and 2.38 GeV, the authors compare quark-mass and field running with perturbation theory. They see less pseudo-Goldstone contamination as transfer grows, good agreement over an intermediate region, and larger systematic effects toward $\omega=4$ or high $\mu$ in their scan. At fixed $\mu$, increasing $\omega$ raises the insertion momentum in lattice units. The [overlap study's appendix](https://arxiv.org/pdf/2204.09246#page=20) also finds sensitivity to $\omega$, diminished on finer lattices. A single label such as “nonexceptional” leaves both the kinematics and the projector ambiguous.

## What changes across ensembles and operators?

* [He and Yang, Lattice 2021, Tables 1 and 3](https://arxiv.org/pdf/2112.03532#page=8) compare overlap valence on $2+1$ domain-wall and $2+1+1$ HISQ sea fields. For the **absolute** tensor factor at 2 GeV in $\overline{\rm MS}$ they report 1.158(3) versus 1.173(18) on 48I and 1.152(2) versus 1.165(20) on 64I, in RI/MOM and RI/SMOM order. Both have sea pion mass near 139 MeV. For 24D, 24DH and 32Dfine the authors judge the spacing too coarse for their SMOM determination. Agreement on the reported pairs leaves a gap on those three sets. This conference account overlaps the later work above.
* [Bi et al., Figs. 5, 7, 9 and conclusions](https://arxiv.org/pdf/2302.01659#page=30) vary zero, one and two levels of HYP smearing in the overlap operator on $32^3\times64$, $a^{-1}=2.383(9)$ GeV. With symmetric kinematics the scalar dependence becomes hard to describe after two levels even with higher lattice powers or inverse terms. The tensor still admits linear fits with changed slopes. The authors also use higher scales and four-loop MOM conversions. They see differences of order 30% in bare quantities reduced to the 3–5% level in the examined renormalized masses and matrix elements. This is a comparison at one lattice spacing.
* [HPQCD, Tables II–IV](https://arxiv.org/pdf/2008.02024#page=4) solve with momentum sources in Landau gauge, vary the valence mass and extrapolate to zero on MILC $2+1+1$ HISQ fields. For the renormalization factors they normally use 20 configurations. On the ultrafine set only six have the stringent fixing and the assigned $Z_T$ uncertainty is doubled. Their [continuum test with the local tensor current](https://arxiv.org/pdf/2008.02024#page=11) fits scale-dependent power corrections. They estimate that omitting them would give 1.5% systematic error with RI-SMOM and 3% with RI′-MOM, alongside a 0.7% determination of the $J/\psi$ tensor decay constant after treatment. These are different actions, errors and observables from the overlap table.

## Scope of the continuum calculation

[Boyle et al., §6](https://arxiv.org/pdf/2606.04729) give a family of Ward-identity-compatible projectors with $Z_V=1$ to all perturbative orders in their continuum QCD setting and relate it to semileptonic operators. The local vector current on a lattice can still require a finite normalization. [Kniehl and Veretin, LL2026](https://arxiv.org/pdf/2607.13750) summarize Landau-gauge three-loop RI′/SMOM conversions for local bilinears and selected twist-two moments and two-loop matching for selected three-quark operators. These results specify the continuation from a defined intermediate scheme. They do not measure the off-shell contamination, lattice fit uncertainty or cost of the momentum-source campaign.
