# From a generated trajectory to a reusable ensemble

A generation report, a catalog entry, an accessible replica and a measurement sample are different records. Three comparisons make the distinction concrete. The access statements below describe the cited documents. No configuration download was needed to read the metadata.

## How the service changed

* The [Lattice 2022 survey](https://arxiv.org/abs/2212.10138) summarizes twelve contributions. In [Di Renzo et al., §2.4](https://arxiv.org/pdf/2401.14752#page=6), schema revisions, client tools and authentication are still work in progress.
* The [Lattice 2024 survey, §§2–3 and Table 1](https://arxiv.org/pdf/2502.08303#page=11) collects voluntary reports. It says 16 collaborations reported at the session. Its numbered profiles run from 2.1 through 2.15. The estimate exceeding 10 PB combines expected storage needs. Its table distinguishes public availability, post-embargo plans, interest in ILDG and actual ILDG use. Adding these rows does not measure bytes already served by ILDG.
* [Schmidt, §§2–4, April 2026](https://arxiv.org/pdf/2604.16018#page=4) describes operational ILDG 2.0 services. A metadata catalog holds ensemble and configuration descriptions. A file catalog resolves logical identifiers to one or more replicas. HTTP/REST, WebDAV and token-based access connect clients and storage. Six storage elements support at least token-based reading, four in LDG, one at Tsukuba and one at Swansea. About 400 ensembles and 350,000 configurations are stored, mostly inherited from ILDG 1.0. These are inventory counts, without a measure of migration throughput or independent samples.
* The same report documents metadata tools and a workshop, while identifying end-to-end write automation, service monitoring, further formats including HDF5 and standard DOI workflows as continuing work. An HDF5 application benchmark therefore does not imply a corresponding ILDG publication route. [Bali and Pederiva, Lattice 2026 contribution 188](https://indico.global/event/16565/sessions/23995/) announce an operational experience report and demonstration. The announcement alone cannot document the outcome of the live demonstration.

QCDml 2.0 extends the description to open boundaries, additional groups and actions including QCD+QED, licensing and embargo information. It is distinct from the [binary format and LIME message structure](ildg-messages.md). Even the [JLDG markup tool, version 0.9.6](https://www.jldg.org/QCDml/), explicitly documents partial schema validation and relaxed restrictions. Successful form generation is weaker evidence than a complete and usable scientific record.

## Three archive records with physical consequences

### A Markov chain, its weights and its boundaries

In [the CLS H107r004 metadata](https://www-zeuthen.desy.de/ape-cgi-bin/ildg-mdc.cgi?action=show&collection=ensemble&fmt=3&grid=ldg&id=mc%3A%2F%2Fldg%2Fcls%2Fnf21%2FH107r004), the 2+1-flavor 32³ × 96 ensemble has β = 3.4, open temporal boundaries, a named predecessor, simulation input and a reweighting description. The latter specifies separate light twisted-mass and strange rational-approximation factors. The record also carries a CC BY 4.0 URI and citation information. [A separate N203 example](wilson-reweighting.md) follows actual per-configuration factors and sign conventions. Equal geometry and a successful binary checksum do not identify these corrections.

[CLS in the 2024 report, §2.14](https://arxiv.org/pdf/2502.08303#page=10) counts 149,766 configurations and 1.384 PB on tape in native openQCD format. The first batch had been uploaded, with XML generated from the provenance database and signed weights included at configuration level. The entire tape inventory cannot be inferred to be online from the first upload.

### A fifth direction that does not multiply the gauge archive

The [JLDG JLQCD record](https://www.jldg.org/ildg-data/JLQCD_SymMDW_NF2%2B1config.html) names a 2+1-flavor Möbius domain-wall ensemble at β = 4.17, light and strange masses 0.007 and 0.03, three stout steps, and 32³ × 64 × 12. The published volume per configuration is **1.125 GiB**. This equals 32³ × 64 × 576 bytes for a four-dimensional full double-precision SU(3) gauge field, using the [link payload convention](io-layout.md). The fifth extent is essential to the fermion formulation and does not multiply the archived four-dimensional links. The size match alone cannot validate the file contents.

The list states a trajectory range from 1010 through 16910 at intervals of 100, with 2010–4910 and 7010–9910 missing. That leaves 100 listed configurations totaling 112.5 GiB. [Colquhoun et al., Table I](https://arxiv.org/pdf/2203.04938#page=6) give the same geometry, masses, coupling and count for C-ud3-sb. They use four source times at heavy mass 0.44037 and one at 0.68808. A common configuration count is compatible with different measurement work even in this one paper. The matching parameters do not prove identity of every trajectory. The catalog title says |Vud|, whereas the linked [B → π paper](https://doi.org/10.1103/PhysRevD.106.054502) determines |Vub|.

### Two streams and a later generation

The [PACS 96⁴ entry](https://www.jldg.org/ildg-data/PACSconfig.html) specifies Iwasaki gauge action, nonperturbatively improved clover quarks, six stout steps, domain-decomposed light HMC and strange UV-filtered polynomial HMC. Series h and i contribute 110 and 90 configurations saved every ten trajectories. The two trajectory ranges overlap numerically. The configuration name includes a series label as well as a trajectory number. Each record is listed at 48.922 GB, with 9.784 TB total. These are decimal units, unlike the JLQCD row.

The [2024 PACS report, §2.15](https://arxiv.org/pdf/2502.08303#page=10) separately discusses 128⁴, 160⁴ and 256⁴ PACS10 sets, new 2+1+1-flavor work and a plan to share about 200 TB after an embargo. The existing 96⁴ entry does not demonstrate release of those later volumes. The [JLDG index](https://www.jldg.org/ildg-data/index.html) specifies access for ILDG/JLDG virtual-organization members.

## Why the inventories differ

| Source | Reported practice | What the count leaves open |
| --- | --- | --- |
| [HotQCD, §2.3](https://arxiv.org/pdf/2502.08303#page=4) | SIMULATeQCD RHMC, thermal HISQ/tree, including high-statistics pressure derivatives and separate transport and chiral ensembles. Compressed FP32 storage of 1,500 TB. | The ILDG upload depended on capacity. The summary does not give row count and precision tests for each data set. |
| [FASTSUM and TELOS, §§2.4–2.5](https://arxiv.org/pdf/2502.08303#page=5) | FASTSUM reports two separated copies and metadata for runs on different machines. Generation 2 used Chroma, 2L used modified openQCD. TELOS reports discarding certain pure-gauge Sp(2N) ensembles because transfer and storage cost more than regeneration. | The FASTSUM [Generation 2 reference](https://doi.org/10.5281/zenodo.8403827) is a specific release. The Sp(2N) decision does not transfer to dynamical physical-point QCD. |
| [OpenLat and ETMC, §§2.9–2.11](https://arxiv.org/pdf/2502.08303#page=7) | OpenLat associates release with publication stages. ETMC distinguishes older hosted ensembles, requests for current ensembles and projected 3 PB needs. | Storing an ILDG-format file is distinct from catalog publication or expiration of an embargo. |
| [MILC sharing page](https://github.com/milc-qcd/sharing/wiki/LatticeSharing) and [§2.13](https://arxiv.org/pdf/2502.08303#page=9) | The HISQ policy, list of unrestricted lattices and citation instructions are separate. The report describes requests for unlisted material. | Use in a published calculation alone does not classify a particular ensemble as unrestricted. |
| [USQCD data management plan, §§3–4](https://www.usqcd.org/lqcd/reviews/May2021Review/documents/Data_Management_Plan.pdf#page=3) | Short-term movement between disk and tape during a campaign has a different retention policy from expensive shared fields and essential provenance. | This is a policy document. It gives no achieved application I/O bandwidth. |

For performance comparisons the [timed I/O operations](io-layout.md), [representations and accuracy tests](field-compression.md), [number of statistically useful samples](statistics-and-master-fields.md) and [work completed by a campaign](task-states.md) supply different denominators.
