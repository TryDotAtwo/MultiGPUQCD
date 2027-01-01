# Multigrid can win at lower efficiency and lose on the same field

[Wilson multigrid](wilson-multigrid.md) · [QPACE](qpace.md) · [Fugaku](fugaku.md) · [Precision and reductions](precision-and-reductions.md) · [Dynamical reuse](openqcd-and-tuning.md)

Three published comparisons often grouped under “faster multigrid” change different parts of the work. They include a mass change at fixed gauge field, an implementation change at fixed algorithm family and two different meanings of multiple right-hand sides.

## Fixed field, changing the valence equation

[Ishikawa and Kanamori, §§2–5, Figs. 2–3 and footnote 1](https://arxiv.org/pdf/1811.00355) use one PACS $96^4$ field at $m_\pi\simeq146$ MeV, 1,024 K computer nodes and local $12^3\times24$. The baseline is mixed nested BiCGStab with blocked SSOR inside domain decomposition, $12^4$ blocks and five SAP iterations. Two-level DD-αAMG uses $4^4$ blocks, four SAP iterations, four setup iterations and 16 test vectors. The coarse volume per rank is $3^3\times6$ with 32 components per site. Fig. 3 specifies relative residual $10^{-14}$ for the light case.

| Comparison | Reported result |
|---|---|
| Untuned DD-αAMG versus baseline for the light quark | The twelve solves alone were close. Adding the setup made multigrid slower. |
| Tuned DD-αAMG versus baseline for the light quark | About 2.5 times faster in the solve comparison, about twice the throughput **including setup for twelve solves**. Reported efficiencies were 5.3% and about 22% respectively. |
| Strange quark on the same gauge field | The light-quark vectors were reused. Reconstructing the coarse operator at the new hopping parameter still cost time. The tuned method lost for this workload. |

Fig. 3 explains why the first two observations can coexist. The theoretical counts for a light solve are about 42 versus 4.3 million floating-point operations per site, with 6.7 million more per site to set up multigrid. For twelve applications these imply 504 versus 58.3 **million** per site including setup. The baseline parenthesis in the prose drops the mega prefix. The factor of about ten refers to solve arithmetic alone. The hardware-counter efficiencies also include meson contractions and I/O in the measured run, so dividing the two operation counts by those percentages cannot exactly reconstruct a timer.

### What the linked port contains

The article names a public K branch. Its [build flags](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/Makefile#L33-L45) select K intrinsics and its [precision-dependent source rules](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/Makefile#L112-L129) generate float and double files. The [driver](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/src/main.c#L93-L114) runs setup and update before the solve driver.

* The [even–odd setup](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/src/oddeven_generic.c#L335-L381) allocates a vectorized K clover buffer with $2\times36$ real slots per inner site, compared with $2\times2\times36$ in the adjacent SSE path. Odd sites have an explicit inversion for this buffer. The [two-spin routine](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/src/K_dirac.h#L53-L110) expands real diagonal entries and uses the stored off-diagonal pairs. The same setup also calls a decomposition routine for the ordinary storage. Halving one buffer therefore does not imply halving live memory.
* The [coarse routine](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/src/K_coarse_operator.h#L233-L252) has block size four and uses an integer number of blocks. Its [vectorized call](https://github.com/i-kanamori/DDalphaAMG/blob/65793cdc455fa05afe1a57437fb7f37d64bce700/src/K_coarse_operator.h#L415-L430) passes the number of components per site. In the paper this dimension is twice the number of test vectors. The resulting even-vector restriction belongs to this implementation. It is not a mathematical condition on multigrid.

The [Fugaku study with Bridge++ and QWS](fugaku.md) independently reports a light-mass advantage with several solves and the opposite outcome for a heavier test. Neither paper establishes a transferable break-even pion mass. K used a new hopping parameter on one field. The Fugaku comparison changes ensembles and software.

## A later paper cites the port but compares different machines

[Richtmann et al., §§3–4, Figs. 1–4, Tables 1–2 and refs. 16–18](https://arxiv.org/pdf/1904.08678) cite both [QPACE](qpace.md) and K. Two separate experiments explain a seeming reversal.

1. In a three-level Grid setup on one Xeon Phi 7210 and $16^4$, fine sites contributed to a shared coarse site in a critical region. Assigning coarse sites to threads with a lookup table removed that critical region. The reported gain of 15 times for restriction gave about two times for the entire setup. A linearized lookup benchmark helped identify the remaining cost of irregular reads.
2. The cross-library table is for an **eight-core Broadwell**, $16^4$, $4^4$ blocks, mass $-0.25$, 20 basis vectors and GMRES smoothing in both codes. DDalphaAMG used SSE and even–odd preconditioning. Grid used AVX2 and lacked that preconditioning. Grid also had extra setup work from chiral doubling and constructing nine rather than five stencil points. This is a comparison of implementations with a common smoother, not an isolated measurement of vector width.

With five setup iterations the conference snapshot gives initial setup, iterative setup, solve and total of 5.60, 30.1, 6.77 and 42.5 for DDalphaAMG versus 16.5, 65.6, 3.96 and 86.1 for Grid in the same table units. A smaller solve time coexists with a larger total. The authors say **in the same publication** that after the changes the Grid total on the same lattice was about 60% of DDalphaAMG's. Table 2 is expressly the earlier snapshot. The later statement does not replace the table with a measured breakdown at every setup count.

## Two different populations of right-hand sides

| Primary experiment | What is grouped | What is included |
|---|---|---|
| [Richtmann, Heybrock and Wettig, §§3–8 and Fig. 2](https://arxiv.org/pdf/1601.03184) | Test vectors in iterative **setup**, 64 KNCs on QPACE 2, CLS C101, $48^3\times96$, $m_\pi=220$ MeV, 16 vectors, $4^4$ domains, relative coarse tolerance 0.05 | Held other parameters at the single-RHS choice. Global sums improved 10.3 times and halo exchange 4.7 times. Coarse-grid work improved 2.9 times and complete setup 1.4 times. Temporary copies became prominent. |
| [Meyer et al., §§7–8, Fig. 7 and ref. 7](https://arxiv.org/pdf/2211.13719) | Multiple **solves**, Grid, two-level multigrid preconditioning FGMRES, 16 A100s on JUWELS Booster, CLS U101, $24^3\times128$, $m_\pi=280$ MeV | About ten times lower time per RHS near 30 simultaneous RHS against sequential solves. Preconditioning occupied more than 93% of solve time and the coarse level dominated. The study cites the earlier setup work. |

The first paper also reports setup storage changing from 17 fine and 32 coarse vectors to 32 fine and 512 coarse vectors. A coarse vector cost about 1% of a fine one there, yielding the authors' roughly 2.2-fold **setup** memory increase. Additional resident propagators dilute the relative increase in the whole job while still consuming capacity. Neither the old storage ratio nor the newer solve speedup applies unchanged to the other experiment.

[Heterogeneous DD-αAMG, Table 2](https://arxiv.org/pdf/2407.08092#page=8) is a third unit of comparison. It averages one smoother call across solves with GPU fine work and CPU coarse work. [The times for SAP, GMRES and Richardson](precision-and-reductions.md) therefore cannot be multiplied into either of the improvements above. Across these studies a fall in floating-point efficiency, a reduction in setup and an increase in solve throughput each tell only part of the story.
