# What finer temporal resolution buys in the FASTSUM calculations

[Review](README.md) · [Static screening](static-screening.md) · [Ensemble releases](ensemble-release.md) · [Heavy-quark evolution](heavy-evolution.md) · [Spectroscopy](spectroscopy.md)

FASTSUM uses anisotropic, fixed-scale lattices. Within a generation $T=1/(a_\tau N_\tau)$. The hottest points therefore have the fewest times available to distinguish spectral features. A finer temporal spacing adds samples at a given temperature. Lowering the pion mass, increasing the spatial volume, taking the continuum limit and changing the reconstruction are separate interventions.

## The ensembles are a sequence of different comparisons

[The Generation 3 report, Table 1 and §2](https://arxiv.org/pdf/2510.02954#page=2) gives these parameters for $2+1$ flavours of improved Wilson quarks. The gauge anisotropy was measured from spatial and temporal flow scales, the fermionic one from dispersion relations. The target ratio alone is insufficient to identify the measured temperature.

| Generation | $N_s$ | $a_s$ (fm) | $a_s/a_\tau$ | $1/a_\tau$ (GeV) | $m_\pi$ (MeV) |
|---|---:|---:|---:|---:|---:|
| 2 | 24, 32 | 0.1205(8) | 3.45 | 5.63(4) | 384(4) |
| 2L | 32 | 0.1121(3) | 3.45 | 6.08(1) | 239(1) |
| 3 | 32 | 0.108(1) | 7.0 | 12.82(7) | 378(1) |

Gen2L lowers the pion mass. Gen3 roughly doubles temporal resolution relative to Gen2 with a similar heavy pion. Gen3 and Gen2L do **not** isolate a change in resolution. [Sections 3–4](https://arxiv.org/pdf/2510.02954#page=5) report 14 temperatures from 100 to 530 MeV, about a thousand fields each, spaced by ten molecular-dynamics trajectories, plus a $24^3\times256$ vacuum ensemble. The preliminary condensate and susceptibility estimates of the pseudocritical temperature are about 182 and 178 MeV. The error analysis was still in progress. Gen2P and Gen3L were reported in tuning in that paper.

The version of the scale setting matters. At $N_\tau=36$ the [early Gen2L report, Tables 1–2](https://arxiv.org/pdf/1912.09827#page=3) gives 1,119 fields, 167 MeV and $m_\pi=236(2)$ MeV. The [later ensemble record](https://zenodo.org/records/10636046) gives the same count at 169 MeV and approximately 239 MeV pion mass. The record lists fields from 47 to 760 MeV, beyond the temperature subset in several papers, and describes access by request for non-competing research. An open catalogue entry alone does not imply redistribution of the gauge fields.

On the earlier scale, [Aarts et al., Table IV](https://arxiv.org/pdf/2007.04188) report a change from 181(2) to 164(2) MeV for the renormalized condensate inflection going from heavier to lighter pion. The susceptibility peak changes from 170(3)(2) to 165(2)(2) MeV, while the renormalized Polyakov loop gives central values around 183 MeV in both cases. Quoting a unique transition shift without the observable would conflate these results.

## What executed where

[The 2018 report](https://arxiv.org/pdf/1812.08151#page=2) and [the later technical account](https://arxiv.org/pdf/2007.04188#page=11) explain why generation moved from Chroma to an extended openQCD for lighter quarks. The authors report an order of magnitude against **their earlier Chroma version** and mention solver changes and vectorization. They also describe separate hadronic measurements. That comparison does not isolate any one change or describe present Chroma with a different backend.

* [openQCD-FASTSUM v1.0](https://zenodo.org/records/2216356) extends openQCD 1.6. Its release notes describe anisotropy, stout smearing, explicit AVX-512 and Blue Gene/Q work, shared link communication routines and updates of cached halo phases under periodic boundaries. The [project documentation](https://fastsum.gitlab.io/documentation/project-readme/) restricts anisotropy and stout support to periodic boundaries in this implementation. The number of parallel axes is specified at build time.
* In the [SA2C source](https://github.com/sa2c/OpenQCD-AVX512/blob/8770e571b01199bca333313fa4f301f0728f6406/modules/dirac/Dw.c#L126-L148) the compile-time AVX512 branch routes even/odd hopping through two specialized routines. The [register macros](https://github.com/sa2c/OpenQCD-AVX512/blob/8770e571b01199bca333313fa4f301f0728f6406/include/avx512.h#L50-L118) assemble and permute components. [The enclosing single-precision operator](https://github.com/sa2c/OpenQCD-AVX512/blob/8770e571b01199bca333313fa4f301f0728f6406/modules/dirac/Dw.c#L996-L1086) still exchanges boundary data, applies clover and handles temporal boundary sites. This is a trace of a contributed component. It does not identify the binary of a given thermal ensemble.
* [Rantaharju et al., Tables 2–4](https://arxiv.org/pdf/1806.06043#page=5) isolate AVX-512 versus AVX2. On Marconi KNL the $32^4$ trajectory means are 1590 versus 1860 seconds on one node and 101 versus 112 on 32 nodes. Thus 1.11 at 32 nodes compares instruction paths, while $1590/101\simeq15.7$ compares node counts for the same path. The main comparison used six trajectories starting from a random field. A separate thermalized Skylake $32^3\times24$ test gives 8–10% across one to four nodes. These are CPU measurements. They do not measure Gen3 production throughput.
* The Gen3 acknowledgments include DiRAC and **LUMI-C**. [FASTSUM's static line analysis](https://arxiv.org/pdf/2604.20449#page=5) explicitly uses SIMULATeQCD on Gen2L. The two facts cannot assign a GPU count to a Gen3 HMC trajectory. See the [independent RHMC and Wilson-line accounts](simulate-production.md).

## What the cold correlator controls

A useful within-analysis comparison truncates the cold correlator to the time range available at each temperature and applies the same analysis. This controls for the loss of available separations. The noise, medium and kernel can still differ.

1. **Bottomonium.** [The Gen2L comparison, §§6–7](https://arxiv.org/pdf/2503.17315#page=8) reports a negative $\Upsilon(1S)$ mass shift of order 20–40 MeV near 250 MeV from several correlator and Bayesian analyses. Widths disagree. Some methods lacked the full cold-data control. [The linear reconstruction study](https://arxiv.org/pdf/2502.03060#page=6) shows substantial broadening even on the coldest ensemble. The HLT smearing width is an input and cannot by itself serve as a physical decay width or bound.
2. **A different channel and sea mass.** In [Gen3, Fig. 6](https://arxiv.org/pdf/2510.02954#page=8), exponential fits and Bayesian reconstruction of the pseudoscalar $\eta_b$ give an apparent shift compatible with the restricted cold time range alone. A small thermal shift is still allowed. This result does not directly contradict the Gen2L vector result.
3. **Open beauty.** The [April 2026 proceedings, §4](https://arxiv.org/pdf/2604.20449#page=4) pair forward NRQCD propagation with an antiperiodic relativistic light propagator and restrict the analysis to the first half of the temporal extent. [The September study, Figs. 4–5 and software statement](https://arxiv.org/pdf/2609.14440#page=4) names NRQCD-Fastsum, the openQCD-FASTSUM propagator module, OpenHeavyCorrelators and BR reconstruction. It finds a small negative mass shift below the crossover. The spectral evidence permits milder modification of $B_s$ than $B$, including possible survival up to about $1.3T_c$ for $B_s$. This is a single-spacing study with heavier-than-physical light masses. Neither the disappearance of a reconstructed peak nor a change in its width is an exact state count.

Greater temporal resolution, more fields, new analysis software and a cold control address different errors. The separation matters even when all four initiatives involve the same collaboration and some shared ensembles.
