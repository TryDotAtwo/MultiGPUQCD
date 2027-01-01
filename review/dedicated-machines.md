# Dedicated QCD machines and the first production comparisons

[Review index](README.md) · [Assembler generation](bagel.md) · [QPACE](qpace.md) · [Early GPU systems](history.md) · [Statistics and master fields](statistics-and-master-fields.md)

Before commodity accelerators, the APE and Columbia/RBC collaborations already reported geometric parallelism, the cost of global sums, local memory limits and comparisons across levels of a solver. Their results are evidence about particular pieces of a distributed calculation. The percentages have different denominators.

## APE100, APEmille and apeNEXT

[Full QCD on APE100 Machines, §§5–7 and pp. 18–19](https://arxiv.org/pdf/hep-lat/9311002) describes the 128-node $2\times2\times32$ tube with 6.4 GF/s peak. In dynamical Wilson HMC, inversion of $M^\dagger M$ and staple work reached 60% of peak. The reported acceptance on $12^3\times32$ at $\beta=5.3$ was 92%. The frequently more interesting quantity, 5–10 independent fields in eight days, was an estimate. It assumed about 1,000 trajectories after changing 60 steps of 0.01 to 20 of 0.03, motivated by tests on $8^4$, and an allowance for autocorrelation. The larger run did not measure that complete forecast.

[The APEmille account, §4](https://arxiv.org/pdf/hep-lat/0110153) separates over 80% pipeline filling in the principal loop, 380 MF/s per node in clover SU(3) work and 200 MF/s per node in the distributed improved Wilson bi-conjugate gradient inverter at local $6\times3\times3\times64$. The last two rates correspond to about 72% and 38% of the quoted 528 MF/s peak per node. Pipeline filling is a third measure. The local dimensions do not determine the number of nodes.

For apeNEXT, [Wettig's 2005 report, Fig. 9 and surrounding text](https://pos.sissa.it/020/019/pdf#page=14) gives single-node 54% of peak for hand-written Wilson Dslash and 37% for TAO clover CG. The paper expressly lacked large-machine strong-scaling measurements. Its forecast used a small communication cost for Dslash and an estimate of the effect of global reductions. [Pleiter, CHEP 2006, slide 26](https://indico.cern.ch/event/408139/contributions/979823/attachments/815752/1117769/chep06_pleiter_ape.pdf#page=26) gives the Wilson example at $16\times2^3$, with the gauge field locally available, prefetch two sites ahead and 4% stall cycles. Neither observation supplies a trajectory scaling curve.

The later production record distinguishes machines even within one study.

* [Finite-size effects with dynamical Wilson fermions, Table II](https://arxiv.org/pdf/hep-lat/0503016) holds $\beta=5.6$ and $\kappa=0.1575$ fixed. At $12^3\times32$ the GRAL APEmille entry has 8,000 trajectories, 7,300 after thermalization and 243 analyzed configurations. The $16^3\times32$ SESAM entry used APE100, the $14^3\times32$ GRAL entry ALiCE. Their variation in volume was the physics question. The trajectory counts are not measures of machine speed.
* [Four-flavour Wilson improvement, §§3–4](https://arxiv.org/pdf/0911.4043) reports Schrödinger-functional HMC on $16\times8^3$ with periodic space and Dirichlet time, fitting $c_\mathrm{SW}$ from PCAC masses. The authors used 128-processor APEmille machines and for some couplings 256-processor apeNEXT crates. They report about 4,400 unit trajectories per $(\beta,c_\mathrm{SW})$ on average and roughly 90% mean acceptance, without a paired machine comparison.

## QCDSP, from the processor rate to dynamical fermions

[Christ, §2.2](https://arxiv.org/pdf/hep-lat/9912009) gives 15 MF/s on one QCDSP node for Wilson or domain-wall work. The potential aggregate 0.12 and 0.18 TF/s on 8,192 and 12,288 nodes follow from replication. [RBC's two-flavour study, §§II–III and Tables I–II](https://arxiv.org/pdf/hep-lat/0411006#page=44) instead records time and acceptance for actual trajectories.

* In a controlled force comparison on $8^3\times4\times8$, Wilson gauge action, $m_f=0.02$, the same 17 steps at $1/32$ gave 59% versus 79% acceptance for old and new formulations. The corresponding CG iteration counts were 4,310 and 4,179. Sharing the stochastic estimate of fermion and Pauli–Villars contributions allowed their cancellation at each force evaluation. The large change in acceptance came with a small change in iteration count.
* For $16^3\times32$, $L_s=12$, DBW2, 51 steps of 0.01, the $m_\mathrm{sea}=0.02$ result was 0.8784(6) hours per trajectory on 64 motherboards with 77% acceptance. At 0.03 it was 0.8324(4) hours on 32 with 78%. The time included condensate and selected Wilson loops, excluded I/O and was quoted alongside theoretical peaks. **The mass changed.** Treating this as a failed strong-scaling test would be as misleading as claiming good scaling.

## QCDOC, where superlinear scaling was reported

[Cycle-level design estimates, Table 2](https://arxiv.org/pdf/hep-lat/0210034) of 470 and 535 MF/s per node for Wilson $D_{eo}$ at local $2^4$ and $4^4$ were simulations. [BAGEL and Chroma measurements](bagel.md) subsequently document working systems with different operators, local stores and software layers. Comparing a simulated multiply directly with communicating domain-wall CG would not measure the prediction error.

[Wettig, Fig. 13, Table 3 and production discussion](https://pos.sissa.it/020/019/pdf#page=17) distinguishes three observations at 420 MHz.

1. For clover CG on fixed $16^4$, moving the working set from external DDR into on-chip EDRAM produced superlinear scaling followed by an approximately linear regime. At 1,024 nodes the local volume was $2^2\times4^2$. Performance at 16,384 nodes on $32^4$ was an extrapolation.
2. At local $4^4$ and 512 nodes, matrix application and CG were 44% and 39% of peak for Wilson, 54% and 47% for clover. Even the measured ratios between kernel and solver depend on the operator.
3. Three RHMC jobs each used 4,096 nodes, sustaining over 1.1 TF/s per job at roughly 35% of peak. The two-flavour domain-wall inverter reached 40%. The $6^3\times2\times8$ local problem did not fit entirely in EDRAM and multishift vector work used external memory. The reported superlinear improvement from 1,024 to 4,096 nodes involved **partial** migration into EDRAM.

## Which production intervals entered a measurement?

The [RBC/UKQCD $2+1$ domain-wall paper, §§III–IV, Tables I–II and acknowledgments](https://arxiv.org/pdf/0804.0473) explicitly reports QCDOC use in Edinburgh and at BNL. The $24^3\times64$ Iwasaki study changed update algorithms as production progressed. RHMC II used a common noise source for determinant ratios, multiple time scales, Omelyan integration and mass preconditioning. The authors report less time solving the light equation than heavier ones, faster topology change than RHMC I and an integrated autocorrelation time around 10–15 MD units specifically for a pion correlator at separation 12 and $m_l=0.005$. That estimate is not transferable to topological charge.

There is an unresolved detail in [the printed ranges, pp. 93–94](https://arxiv.org/pdf/0804.0473#page=93). The prose assigns earlier variants to equilibration and all measurements to RHMC II. At $m_l=0.02$, Table I starts II at 1885 but measurements at 1800. Table II gives the same starting value of 1800 for both degenerate and unitary data. At 0.01 the II transition is 1455 and the partially quenched and degenerate datasets begin at 1460, but the unitary row starts at 800. The [copy accessible through APS](https://link.aps.org/pdf/10.1103/PhysRevD.78.114509) also carries the arXiv identifier and the same ranges. This does not supply an independent corrected set of trajectory identifiers.

[The continuum follow-up, §II and discussion of Fig. 52](https://arxiv.org/pdf/1011.0892) explicitly describes the first 1,455 configurations at 0.01 as earlier RHMC versions and extends the two lighter $24^3$ ensembles. It reproduces earlier topology data for their initial histories, so agreement there is not an independent replication. The authors also distinguish an apparent autocorrelation plateau near 80 time units on finer ensembles from the large uncertainty in the tail. The later account supports the transition history. It does not tell us which early measurements, if any, entered the previous fits. A numbering convention, a tabulation error or a later selection could matter. Inferring contamination or calculating an exact count of independent RHMC II samples from these tables alone would go beyond the evidence.
