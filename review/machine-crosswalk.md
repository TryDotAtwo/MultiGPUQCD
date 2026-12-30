# Following a machine overview back to its workloads

[Review](README.md) · [Scaling units](scaling-units.md) · [Production tmLQCD](openqcd-and-tuning.md) · [Kokkos miniapplications](portable-kernels.md) · [Aurora](aurora-grid.md)

[Krieg et al., LATTICE 2025, §§4–6](https://juser.fz-juelich.de/record/1061092/files/LATTICE2025_017.pdf#page=6) and the [conference slides, pp. 26–29](https://juser.fz-juelich.de/record/1048565/files/Machines_Exascale_Krieg.pdf#page=26) bring several machines into one narrative. Following their references reveals four different units of work. This makes the review useful for finding examples and makes a ranking from its headline results unsafe.

## LUMI-G and JUWELS. Do more nodes help or did more code move to the GPU?

[ETMC's Lattice 2024 poster](https://conference.ippp.dur.ac.uk/event/1265/contributions/7655/attachments/5599/7311/Poster_Garofalo_Kostrzewa_Lattice_2024_ETMC_simstatus.pdf) shows **separate** experiments at the physical pion mass.

* The $112^3\times224$ strong-scaling panel goes from 28 to 56 to 112 LUMI-G **nodes**. Taking the review's roughly twofold speedup over the full range gives about 50% efficiency. The node-hours for a fixed trajectory double while the wall time halves. This can be worthwhile for a sequential chain on a deadline. It can be a poor choice for independent chains if thermalization and other overheads permit running concurrently.
* The offload comparison instead holds **28 nodes with 112 MI250** fixed for the GPU bars. [Alexandrou et al., Fig. 3 and §3](https://inspirehep.net/files/1cd4fcf666b19695a288be0ce112780a#page=4) show roughly 3.8, 3.3 and 2.2 hours per unit-length trajectory as solves, light forces and more fermion-force work move to the GPU. The last step alone saves roughly one third of the preceding time. The separate CPU bar uses Frontera and another solver stack. The $64^3\times128$ panel uses eight JUWELS Booster nodes and 32 A100s for its GPU bars. Its CPU comparator is SuperMUC. The [earlier partial-offload comparison](openqcd-and-tuning.md) uses yet another CPU baseline.

The physical workflow uses several determinants. The poster distinguishes mixed-precision CG for a two-flavor term, MG-preconditioned GCR or mixed CG for ratios, and single-precision multi-shift CG plus individual refinement for the non-degenerate sector. The authors report utilization dependent on CPU cores available per GPU. A single inverter speed cannot stand in for these changes. Neither panel fixes time to a given error in a long autocorrelated observable. In particular the same global dimensions alone do not identify the spacing or action parameters, as the [ensemble list in Table 1](https://inspirehep.net/files/1cd4fcf666b19695a288be0ce112780a#page=2) illustrates.

## Perlmutter. Which interval is nearly linear?

[SIMULATeQCD, Fig. 7 and Table 2](https://arxiv.org/pdf/2306.01098#page=14) report **single-RHS FP32 HISQ Dslash**. The published table has no two-GPU point. Its weak series starts at one GPU, its strong series at four. For aggregate rate $R$, efficiency over the interval $a\to b$ is $R_b a/(R_a b)$ with the appropriate fixed global or local work.

| Case | Interval in GPUs | TFLOP/s, aggregate | Efficiency |
|---|---:|---:|---:|
| Weak, local $32^4$ | 1 to 128 | 1.36 to 63.48 | 36% |
| Weak, same table | 4 to 128 | 4.54 to 63.48 | 44% |
| Weak, same table | 64 to 128 | 33.06 to 63.48 | 96% |
| Strong, global $96^4$ | 4 to 128 | 5.07 to 47.62 | 29% |
| Strong, same table | 64 to 128 | 35.02 to 47.62 | 68% |
| Strong, same table | 128 to 256 | 47.62 to 96.47 | 101% |

Thus a nearly ideal **increment** can occur far below ideal scaling from a small base. A last doubling slightly above linear in the table does not establish a reproducible superlinear regime. Machine geometry, execution noise and local shape remain confounded. The table alone cannot reproduce a near-ideal two-to-128 comparison. The [Frontier comparison](scaling-units.md) further changes the unit from a GPU to a graphics compute die.

## JUWELS Booster. A solve is distinct from a stencil

The [PUNCH4NFDI plot](https://results.punch4nfdi.de/docs/Compute/Benchmarks/lqcd-benchmarks/Grid/Grid.Test_dwf_mixedcg_prec.JUWELS-Booster.pdf#page=1) labels a mixed-CG preconditioned domain-wall test, $L_s=16$. The strong $64\times32^3$ curve is approximately 5.3, 3.0 and 2.0 seconds at 8, 16 and 32 GPUs. This gives about 2.65-fold speedup at four times the GPU count, or 66% efficiency. Weak time rises from roughly 4.0 s at one GPU to 6.5 s at 32, about 62% retained. These are readings from a figure, with no solver histories or job manifest attached to those points.

It is tempting to fill in the missing conditions from the same test name in Grid. In the inspected source [the fifth extent is 12](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/tests/solver/Test_dwf_mixedcg_prec.cc#L35-L68), the configuration is hot and the mass and height are 0.1 and 1.8. [The mixed and ordinary solves](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/tests/solver/Test_dwf_mixedcg_prec.cc#L79-L117) use the odd checkerboard and the program prints a solution difference. The mismatch in $L_s$ rules out importing these settings by name. Even within Grid, the [Aurora reproduction script](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/systems/Aurora/tests/reproN.pbs#L52-L81) loops over individual nodes and launches a separate twelve-rank program on each. An allocation of many nodes there cannot be interpreted as one coupled solve of that size.

## Leonardo. What can energy-to-solution establish?

[Turisini, Cestari and Amati, Appendix A.3, Table 6](https://jlsrf.org/index.php/lsf/article/download/186/345/918#page=14) give the procurement MILC benchmark on 12 nodes, 178 seconds and 0.56 kWh. These imply about $0.56\times3600/178=11.3$ kW averaged over the measured scope, or roughly 0.94 kW per allocated node by division. This is an integral check, not a reading of power for an individual GPU. The table supplies no matched CPU variant, other node count, lattice geometry, detailed solver accuracy or independent statistical error. It supports a point on that workload, with no basis for a scaling exponent or a comparison to a physical HMC campaign.

## Portability and the outer task

The [staggered Kokkos comparison](portable-kernels.md) cited in the overview measures an eight-neighbor one-link miniapplication. HISQ adds different paths and communication. The roughly 240-fold best node-hour comparison for [batched nuclear calculations, Fig. 5](https://arxiv.org/pdf/2510.26313#page=7) combines hardware and workflow changes on one source time out of 192. The earlier Frontera job and the batched Alps, JUPITER and Perlmutter jobs use different resources. El Capitan's strong-scaling and work-queue evidence in that paper answer different questions. These distinctions preserve useful findings about algorithmic restructuring without attributing the whole ratio to a device generation.
