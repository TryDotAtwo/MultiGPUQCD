# From facility allocations to the time for a physics calculation

[Review](README.md) · [Machine comparisons](machine-crosswalk.md) · [Fugaku](fugaku.md) · [Campaign scheduling](campaign-groups.md) · [Statistical units](statistics-and-master-fields.md)

An allocation states what a collaboration could use. A resource statement records what it consumed. A scaling plot compares operating points of one workload. These three records often describe different levels of the same scientific programme. Published examples show how far apart their numbers can be.

## Where the two factors of ten come from

[Aarts et al., European HPC requirements, §2.3 and Fig. 2](https://arxiv.org/pdf/2607.25061#page=6) summarize two order-of-magnitude reductions in the cost per molecular dynamics unit (MDU) for physical light, strange and charm masses. Their references run back to [twisted-mass adaptive multigrid](https://doi.org/10.1103/PhysRevD.94.114509), [the early GPU trajectories](https://arxiv.org/pdf/2212.06635#page=8) and [the later offload campaign](https://doi.org/10.1016/j.procs.2025.08.236). [Finkenrath, Fig. 7 and §3.4](https://arxiv.org/pdf/2402.11704#page=11) specifies a change from JuQueen to Intel Xeon CPUs with multigrid, followed by the use of QUDA. The left plot tracks node-hours. The Chroma comparison on the right uses elapsed time. Hardware, solver and integration history enter the comparison. The two reviews trace related evidence.

There is a useful check in [Kostrzewa et al., Fig. 6](https://arxiv.org/pdf/2212.06635#page=8). For physical-point $64^3\times128$ twisted-mass clover the table actually mixes **CPU node-hours** with **GPU-hours**. Restoring the occupied nodes gives the following comparison per trajectory.

| Partition | Allocation per job | Wall hours | Resource column in the paper | Node-hours derived from wall time | Estimated kWh |
|---|---|---:|---:|---:|---:|
| JUWELS | 64 nodes, 3072 Intel cores | 2.61 | 167 CPU node-hours | 167.04 | ~84 |
| JUWELS Booster | 8 nodes, 32 A100s and 384 AMD cores | 1.58 | 50.6 GPU-hours | 12.64 | ~24 |

The wall-time ratio is **1.65**. The occupied-node ratio is **13.2** because the second partition uses one eighth as many nodes. Dividing 167 by 50.6 gives neither ratio. The rounded energy columns give about 3.5, consistent in scale with the authors' rough power argument. They did not integrate a common facility power trace. The nodes differ in content and price. The trajectory row alone cannot establish an exact ratio per MDU across studies with different trajectory lengths, much less a ratio per independent measurement. See [the offloaded fractions](openqcd-and-tuning.md) and [what changed at fixed node count on LUMI-G](machine-crosswalk.md).

The adjacent European figure covers a **Dirac application**. In [Drach et al., Table 6](https://doi.org/10.1016/j.cpc.2026.110061) the SU(3) fundamental LUMI-G sweep from 16 to 1024 visible devices retains about 95% relative efficiency at fixed local volume and about 25% on a fixed $96^4$ lattice. The latter still yields close to sixteenfold speedup. See [the GCD and byte convention](hirep.md). The apparently different judgements about scaling answer different questions even before the cost of HMC enters.

## What a facility can establish

| Primary record | Work and partition | Reported resources | Scope |
|---|---|---|---|
| [EuroHPC, ETMC generation](https://www.eurohpc-ju.europa.eu/ensemble-generation-very-high-precision-lattice-qcd-simulations-using-nf211-twisted-mass-fermions_en) | MeluXina GPU, continuing a coarse twisted-mass clover ensemble | 100,000 node-hours, March 2024–March 2025 | Award for ensemble production |
| [EuroHPC, nucleon structure](https://www.eurohpc-ju.europa.eu/state-art-lattice-qcd-simulations-precision-nucleon-structure-calculations_en) | MareNostrum5 ACC, two fine ensembles at 0.058 and 0.049 fm plus matrix elements | 576,700 node-hours, May 2024–April 2025 | Combined award. Charges, moments and form factors share fields |
| [EuroHPC, criticality](https://www.eurohpc-ju.europa.eu/criticality-qcd-phase-diagram-lattice-qcd_en) | LUMI-G, zero and imaginary chemical potentials | 1,215,200 node-hours, April 2024–April 2025 | Award for a programme including transition temperatures and fluctuations |
| [ALCF INCITE 2025](https://www.alcf.anl.gov/science/projects/advances-quark-and-lepton-flavor-physics-lattice-qcd-0) and [2026](https://www.alcf.anl.gov/science/projects/advances-quark-and-lepton-flavor-physics-lattice-qcd-1) | Aurora, muon HVP, semileptonic decays and kaon CP violation | 1.5 million Aurora node-hours of 2.5 million total in 2025, 2 million Aurora node-hours in 2026 | Annual awards. Neither the split by observable nor the simultaneous job size follows |
| [HPCI hp240089, resource table and §§2–5](https://www.hpci-office.jp/output/hp240089/outcome.pdf?1762849435=#page=1) | Fugaku, heavy-quark master-field project | 3,625,000 awarded, 720,441 used, node-hours | The solver-focused paragraph reports 98.6% parallel efficiency on 16,384 nodes |
| [HPCI hp240093, resource table and §§3–5](https://www.hpci-office.jp/output/hp240093/outcome.pdf?1758306020=#page=1) | Fugaku, $\Lambda(1405)$, $\bar K N$ correlators | 3,750,000 awarded, 3,693,804 used, node-hours | Estimated efficiency about 68% at 128 nodes including solution **and** contraction |

The Fugaku projects consumed roughly **20% and 98.5%** of similar awards. This says nothing by itself about kernel efficiency, the reasons for consumption or scientific productivity. The first uses mixed BiCGStab with single-precision preconditioning and four MPI ranks of twelve threads per node. The reported 1.0% and 0.5% effects at 0.085 and 0.063 fm concern charmonium hyperfine discretization with conventional clover. The authors report more than a factor of two reduction with the relativistic heavy-quark action. These errors are physically distinct from solver roundoff. The second study uses Bridge++, all-to-all estimates, the one-end trick and all-mode averaging. Its large reduction relative to earlier contraction code concerns one stage. The two short performance sections do not specify a shared reference job or common fixed-volume experiment. Neither CPU result measures GPU scaling.

## Who pays for a shared ensemble in the published accounting?

[Aarts et al., Fig. 1](https://arxiv.org/pdf/2607.25061#page=6) separate OpenLAT generation and observable measurements over 2020–2025. CPU millions of core-hours and GPU thousands of node-hours share a graphical axis. Adding the heights as if they measured the same physical quantity would lose both units and machine history. Reuse spreads generation over several analyses, while their statistical errors can remain correlated. The figure provides no unique cost attributable to any one decay or mass. [Released ensemble records](ensemble-release.md) and [end-to-end campaign examples](four-flavor-dwf.md) document different parts of that history.

Sections 3–4 discuss bandwidth, device capacity for retained propagators, collective latency, high precision in reductions and long trajectories, software portability and sustained staffing. These are requirements expressed by a community. Their empirical support includes the measurements above. Claims about future architectures or verified emulation of high precision would require separate evidence.
