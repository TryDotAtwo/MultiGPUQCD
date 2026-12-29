# One clover trajectory from Titan to NVL72

[Review index](README.md) · [Scaling units](scaling-units.md) · [Chroma control flow](trajectory-code.md) · [Another Chroma workload](jupiter-hmc.md) · [QDP-JIT](qdp-jit.md)

One often-repeated result has several dates, several denominators and more than one description of the original molecular-dynamics scheme. These distinctions matter when judging what is left to optimize.

## A change of algorithm enabled by a change of solver

[Joó et al., §III-E and Fig. 1](https://arxiv.org/pdf/1904.09725#page=15) describe a single trajectory at $64^3\times128$, $m_\pi\simeq172$ MeV. The [QUDA Chroma ECP description](https://github.com/lattice/quda/wiki/Chroma-ECP) specifies 2+1 stout-improved clover, QUDA solves and QDP-JIT for other lattice operations. The [Lattice 2021 plot](https://indico.cern.ch/event/1006302/contributions/4366873/attachments/2290288/3893893/Lattice2021.pdf#page=28) confirms the size and approximate mass. This is distinct from the [JUPITER 3+1 weak-field test](jupiter-hmc.md), even at identical extents.

* Originally, three determinant ratios and three one-flavour rational terms, two of them for cancellation, with domain-decomposed GCR for the two-flavour work.
* With multigrid (MG), light terms became affordable enough to change the masses and determinant split. The paper describes four ratios, a heavy two-flavour cancellation and a single rational strange term. A common low-mass subspace, force-gradient (FG) integration, chronological guesses and a pipelined solver were part of the change. The same section mentions communication-avoiding GCR as available, explicitly lacking comparative Summit timings at that point.
* The wiki describes single GCR inside double defect correction, largely half-precision MG with integer accumulation for determinism in selected operations, and mixed multishift CG plus individual refinement for the strange term. It describes three Hasenbusch levels. A count of auxiliary masses need not equal the number of ratios in every indexing convention. Neither account uniquely specifies all later input decks.

### An unresolved baseline

The paper identifies the original Titan scheme as fourth-order MN5FV. The wiki footnote says Titan and Summit baselines used **second-order** minimum-norm Omelyan. [Joó's 2019 slides on FG and SummitDev](https://indico.bnl.gov/event/5544/contributions/28021/attachments/22702/32187/USQCDAHM2019-BJoo.pdf) discuss both orders and illustrate why an FG update might help. That discussion alone does not bind an integrator name to the exact 4006-second input.

This is more than nomenclature. The [Chroma registry](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/integrator/integrator_aggregate.cc#L26-L44) contains separate implementations. For $n\ge1$ steps in a single invocation, count calls to the momentum-update operator at that level, merging adjacent end kicks as in the source.

| Implementation at Chroma 91c587d | Momentum updates | Calls to the next integrator |
|---|---:|---:|
| [STS minimum norm 2](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/integrator/lcm_sts_min_norm2_recursive.cc#L125-L153) | $2n+1$ | $2n$ |
| [4MN5FV](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/integrator/lcm_4mn5fv_recursive.cc#L151-L214) | $5n+1$ | $5n$ |
| [STS force gradient](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/integrator/lcm_sts_force_grad_recursive.cc#L154-L187) | $3n+1$ | $2n$ |

The last row expands [the auxiliary update](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/integrator/lcm_sts_force_grad_recursive.cc#L109-L149) into two force calls and includes one extra coordinate drift per step outside the next integrator. With $\lambda=1/6,\xi=1/72$ the temporary kick length is $2h^3\xi/[(1-2\lambda)h]=h^2/24$. The code restores the initial momentum for the displaced force and the original coordinates afterwards. Counts at equal $n$ change differently for the two possible baselines. They do not fix the number of steps at matched acceptance. For nested levels use invocation counts, since merging steps inside one call does not merge across intervening terms. The historical input, solver settings and energy or acceptance records would settle a quantitative ablation.

## Read the time series as related observations

Sources for the first four bars are [Fig. 1 and accompanying text](https://arxiv.org/pdf/1904.09725#page=15) and the [2019 presentation, Summit Gains](https://indico.bnl.gov/event/5544/contributions/28021/attachments/22702/32187/USQCDAHM2019-BJoo.pdf). Later numbers are transcribed from the cited talk labels and project table. Repeated bars are shared history.

| Machine and active GPU count | Seconds | Scope |
|---|---:|---|
| Titan, 1024 K20X | 4006 | Original |
| Summit, 128 V100 | 1878 | Port before the algorithm package |
| Titan, 512 K20X | 974 | Improved, coarsest MG grid limited this problem to 512 devices |
| Summit, 128 V100 | 439 | Improved, late 2018 |
| Summit, 128 V100 | 392.6 | 2019 update including changes to chronological vector precision, shown as 392 on [later slides](https://indico.cern.ch/event/1006302/contributions/4366873/attachments/2290288/3893893/Lattice2021.pdf#page=28) |
| Summit, 128 V100 | 329 | [Project table](https://github.com/lattice/quda/wiki/Chroma-ECP) and [2025 slide 24](https://indico.global/event/14504/contributions/137818/attachments/64184/124028/Lattice2025_Wagner_v3.pdf#page=24) |
| Selene, 128 A100 | 185, 151, 150 | [April 2021](https://indico.cern.ch/event/1006302/contributions/4366873/attachments/2290288/3893893/Lattice2021.pdf#page=28), [September 2021, slide 22](https://indico.cern.ch/event/1194882/contributions/5088864/attachments/2538280/4368932/zurich_qcd.pdf#page=22), project table |
| JUWELS Booster, 128 A100 | 166, 169 | Project table and 2025 talk respectively |
| JEDI, 64 GH200 | 150 | [Wagner, Lattice 2025, slide 24](https://indico.global/event/14504/contributions/137818/attachments/64184/124028/Lattice2025_Wagner_v3.pdf#page=24) |
| NVL72, 32 B200 | 190 | Same slide, using 32 in the plotted run. The earlier preliminary strong-scaling plot is for Wilson Dslash. |

On Summit the 1878 to 439 change at fixed count gives **4.28×**. Relative to Titan's 4006 the wall gain is 9.13× and active GPU-time gain about 73×. The original Summit run used four of six V100s per node on 32 nodes. If all six were occupied by that allocation and otherwise unusable, the same comparison in reserved GPU-seconds gives about 48.7×. Even 4006 to 1878 combines hardware with relief from strong scaling. On Titan the [2019 slides](https://indico.bnl.gov/event/5544/contributions/28021/attachments/22702/32187/USQCDAHM2019-BJoo.pdf) also report **about one hour on 256** against 974 s on 512 after optimization. That would more than recover the doubled allocation in device-time. The speaker suspects QDP-JIT cache traffic. This is a hypothesis without transfer data for that pair.

For a smaller scaling comparison the [QUDA table and credits](https://github.com/lattice/quda/wiki/Chroma-ECP) give 64 to 128 GPU times of 285 to 166 s on JUWELS and 241 to 150 s on Selene, efficiencies 0.86 and 0.80 relative to 64. They list Spock MI100 at 973 to 640 s and Borg at 386 s for 64 MI250 packages (128 GCDs). The credits say the Spock and Borg times were **reconstructed from speedups**. In particular $4006(1024/64)/166\simeq386$ s. That is not an independent second measurement of a 166-fold gain.

### Where a hardware ranking reverses

The 2025 comparison's roughly 672× is the product of rounded 21-fold latency and 32-fold active-count improvements. Directly using the labels gives $4006\times1024/(190\times32)\simeq674.7$. Relative to JEDI the NVL72 point is **26.7% slower** on one trajectory yet uses **36.7% fewer active GPU-seconds** (6080 vs 9600). A cost proportional to active time favours that point only if the relative unit price is below $9600/6080=30/19$. Whole-node billing, shared capacity or a serial dependence within one Markov chain can reverse the decision. Neither result isolates the GPU architecture or guarantees a lower cost per statistically independent sample.

## The programme score also changed

The [earlier ECP report, §3.1.2 and Tables 7–8](https://www.exascaleproject.org/wp-content/uploads/2020/03/ECP_AD_Milestone-Early-Application-Results_v1.0_20200325_FINAL.pdf#page=28) defines geometric aggregation within each discretization and then over the three, reporting 7.45 for the contemporary comparison. It distinguishes the minimum clover lattice from the intended $96^3\times256$ demonstration at 0.06 fm. The [FY20 Q4 report, §3.1.3, Tables 11–12](https://www.exascaleproject.org/wp-content/uploads/2022/02/ECP_AD_Milestone_Map-Applications-to-Target-Exascale-Architecture_v1.0_20210331_FINAL.pdf#page=32) reports an **arithmetic** average. The six displayed component ratios 3.37, 3.15, 12.56, 29.45, 80.35 and 5.65 give 22.42 arithmetically and about 11.0 geometrically. The latter is a counterfactual using the same six values. One cannot attribute the entire change from 7.45 to 22.42 to the definition.

For clover generation the later report's rounded 1.11 and 0.109 hours and the fractions $1024/18688$ and $32/4608$ yield about 80.35. Using active GPU counts instead changes the count ratio from $576/73$ to 8. This reconciles much of the difference with the 2019 device-based statistic. A campaign should retain its actual generation/measurement mix, geometry, usable allocations, autocorrelations, precision and error goal. The programme statistic supplies none of those weights for another calculation.
