# 96I on Summit. What changed between the two reports?

[Review](README.md) · [HMC evidence](hmc.md) · [Multisplitting](hisq-domain-wall.md) · [Distributed faces](halo-bytes.md) · [CPS integrator](cps-integrator.md)

## Identify the ensemble and the time of the comparison

[Mawhinney, Lattice 2019, §§3–4](https://arxiv.org/pdf/1912.13150#page=4) reports a 30% reduction in trajectory time when replacing rational HMC (RHMC) for the strange determinant by the exact one-flavor algorithm (EOFA), with other parameters held fixed on a $32^3\times64\times12$ tuning ensemble on **Mira**. At the time of that report the group explicitly had no comparable large-volume RHMC timing on Summit. Its Table 2 for Summit compares **solvers**, including 195.2 versus 159.7 seconds at 1024 nodes.

[Jung, Lattice 2021, §§2–3 and Fig. 2](https://inspirehep.net/files/02cfedc686694e57d8bc9857f291d613#page=3) subsequently gives a large-volume comparison. The [slides, pp. 5–8](https://indico.cern.ch/event/1006302/contributions/4378512/attachments/2289018/3891199/Lat21_Jung.pdf#page=5) make the geometry and machine explicit. The program is CPS with QUDA on Summit, a $2+1$ flavor Möbius domain-wall ensemble with Iwasaki gauge action, $\beta=2.31$, $96^3\times192$, $L_s=12$, $b+c=2$, $am_l=0.00054$, near $a=0.07$ fm. The volume is roughly $(6.9\ {\rm fm})^3$ in space. [The later ensemble inventory, §2.9](https://arxiv.org/pdf/2212.10138#page=12) places this ensemble in the wider physical-mass program.

Read the following **approximately** from the total heights in Fig. 2, using the category names in the [original timing slide](https://indico.cern.ch/event/1006302/contributions/4378512/attachments/2289018/3891199/Lat21_Jung.pdf#page=8). Values are indicative of the evolution work shown. Do not use the last digits to resolve a close ordering.

| Summit nodes | Light solver and strange treatment | Approximate seconds | Approximate node-hours from the bar |
|---:|---|---:|---:|
| 128 | CG and RHMC | 30,000 | 1,070 |
| 128 | CG and EOFA(1) | 18,500 | 660 |
| 128 | CG and EOFA(2) | 19,200 | 680 |
| 128 | MSPCG and EOFA(2) | 17,000 | 600 |
| 1024 | CG and RHMC | 4,650 | 1,320 |
| 1024 | CG and EOFA(2) | 2,800 | 800 |

The last column is nodes times seconds divided by 3600. At equal allocation the change from CG+RHMC to CG+EOFA(2) saves roughly a third to two fifths of wall time in these comparisons. At equal **category** CG+EOFA(2), moving from 128 to 1024 nodes cuts time by about 6.9 for eight times as many nodes. If the work per evolution is identical, the corresponding strong-scaling efficiency is about 86%, and node-hours increase by about 17%. The two allocations favor different goals. There is no matched 1024-node MSPCG+EOFA(2) bar here. Multiplying these totals by the 2019 solver speedup would count some work twice.

A comparison per accepted unit would also need matched trajectory lengths and acceptances. For reference, at equal lengths and with acceptance probabilities $p_A,p_B$, configuration $B$ reduces cost per accepted trajectory precisely if $C_B/C_A<p_B/p_A$. For the two CG+EOFA(2) allocations the larger allocation would need about a 17% relative increase in acceptance to offset the node-hour difference in that model. This is a threshold, not evidence that increasing nodes changes acceptance. An autocorrelated observable requires a different denominator.

The later paper attributes benefits to memory footprint. The slide also identifies expensive fermion forces, mixed precision with Cayley preconditioning and mass splitting. The two accounts are compatible. The figure alone does not isolate memory capacity, measured memory traffic, precision or force count as the sole cause.

## What one inter-node hop would carry

The slides specify $1\times8\times8\times16$ **nodes**, six V100s per node and $16\times12^3$ four-dimensional sites per GPU with the fifth direction local. The first dimension is therefore divided six ways within the node. The product $1024\cdot6\cdot16\cdot12^3=96^3\cdot192$ checks the unit. A node is not the same as a device in the local-volume column.

For an ordinary all-site four-dimensional Dslash at every fifth slice, assume directed projected faces without extra metadata. For $v=16\cdot12^3$ the total number of sent four-dimensional face positions per GPU is $2v(1/16+3/12)=17280$. The off-node part under this placement is $2v(3/12)=13824$. Two spin components times three colors times two reals times 12 fifth slices give 144 reals per position. Thus the off-node send volume for the six GPUs together is $6\cdot13824\cdot144\cdot4=47{,}775{,}744$ bytes for FP32. One-parity input halves that count on these faces. Half-precision packing with norms, full-spin communication, multiple operator applications, local preconditioning and overlap all change the interpretation. This calculation is a geometrical reference, without a claim about actual network counters.

## What the measurements reuse

The 2021 report separates the evolution and measurement programs. QUDA and CPS generate 150 low vectors of a normalized checkerboarded operator. A coarse-grid Lanczos calculation using Grid and GPT gives 5000 single-precision coarse vectors per configuration with $4^4$ blocks. The authors report about 50-fold storage compression and a 20–25-fold reduction of iterations for an exact light inversion with deflation and a half-precision inner solver. These factors have different units. A time model must include building, reading and applying the deflation space.

[Jung, pp. 3–5](https://inspirehep.net/files/02cfedc686694e57d8bc9857f291d613#page=4) gives 12 exact wall-source propagators with light and strange stopping conditions $10^{-8},10^{-12}$, and 48 sloppy ones with $10^{-4},10^{-6}$. The ongoing measurements used configurations separated by 20 MD units with gaps. The reported autocorrelation times for topological charge, $\sqrt{t_0}$ and $w_0$ are 54, 36 and 49 MD units, respectively. Twenty units do not establish independence. None of these three numbers is automatically the autocorrelation time of the hadron correlator. The [earlier report's energy outliers](hmc.md) are a separate diagnostic.

## Reproducing the setup from public files

Table 1 and the ensemble slide quote $am_h=0.02144$. The [2019 force plot](https://arxiv.org/pdf/1912.13150#page=5) and the [public Summit EOFA input](https://github.com/RBC-UKQCD/CPS_public/blob/d3c8dd5e8a3ea6a315fd2fba963bf32585ed6331/cps_pp/production_code/rhmc/dwf/v9_summit/eofa_arg_s.vml#L46-L52) include 0.02132. The later prose names five intermediate light masses. The [public quotient input](https://github.com/RBC-UKQCD/CPS_public/blob/d3c8dd5e8a3ea6a315fd2fba963bf32585ed6331/cps_pp/production_code/rhmc/dwf/v9_summit/quo_arg.vml#L39-L115) also includes 0.108 between 0.045 and 0.25. These are clues to different parameter records. They prevent identifying a production binary or timing bar with that input solely from the ensemble label. The [next note](cps-integrator.md) derives what this particular public input asks CPS to do, including which restart hooks are live.
