# From a pipeline schedule to an RHMC trajectory

[Review](README.md) · [Historical GPU paths](history.md) · [QIRAL](qiral.md) · [DWF hierarchies](hisq-domain-wall.md) · [Scaling units](scaling-units.md)

**A generator can expose the memory strategy, spin basis and register-level schedule while leaving two decisive choices outside it.** They are where to enter and leave the specialized layout, and how to divide a node while executing the force and measurements as well as the solve.

## Different levels of evidence for QCDOC

1. [Boyle et al., 2003, Tables I–III](https://arxiv.org/pdf/hep-lat/0306023#page=7) report a cycle-accurate **simulator** at a nominal 500 MHz. The Wilson even-to-odd multiply at local $2^4$ takes about 22 microseconds with 16 communications. The tabulated rates for $2^4$ and $4^4$ are 470 and 535 Mflop/s per node. Optimized assembler, compiler output, full MILC routines and the simulated interconnect have different scopes.
2. [Edwards and Joó, 2004, Fig. 2](https://arxiv.org/pdf/hep-lat/0409003#page=3) measure single precision on four QCDOC nodes, with BAGEL Dslash. Direct calls and norm fusion gain about 2–3 **percentage points of peak** over generic CG in that comparison. Both paths benefit from the same specialization underneath.
3. [Boyle's SC04 presentation, slides 24–27](https://www2.ph.ed.ac.uk/~paboyle/Dr_Peter_Boyle_files/sc04.pdf#page=24) reports under 16 microseconds for a 1024-node global sum. The 12k-node 20–30 microsecond figure is an estimate. At local $4^4$, Wilson on 512 nodes delivers 44% of peak for the sparse matrix and 39% for CG. The corresponding pairs are 46/42 for DWF, 54/47 for clover and 42/40 for Asqtad on **128** nodes.
4. [Wettig, Lattice 2005, slides 44–45](https://www.maths.tcd.ie/lat05/plenary-talks/Wettig.pdf#page=44) reproduces that table and separately reports three 4096-node RHMC jobs. Local $6^3\times2\times8$ makes multi-shift vector operations run from DDR, with 32% sustained reported for the job and 35% for two-flavor DWF CG. The fixed-volume improvement from 1024 to 4096 nodes is reported as superlinear as more of the working set fits in embedded DRAM. A capacity crossing can mask a rising communication fraction. That account does not isolate a change of transport.

## What BAGEL generated

[Boyle, *The BAGEL assembler generation library*, Tables 1–3 and memory strategies](https://www2.ph.ed.ac.uk/~paboyle/bagel/bagel.pdf) distinguishes decisions by the programmer from repeated mechanical work. C++ constructs a sequence of abstract instructions. The programmer budgets registers, selects unrolling and declares access patterns. Streams include strided access and index-driven gathering. A target model supplies issue groups, pipelines, latency and opcode translations. A greedy scheduler moves each instruction to the earliest available legal slot given the already scheduled instructions. It tracks register dependencies in all three directions. Memory dependencies require explicit barriers from the programmer. Thus a valid schedule also depends on the alias and ownership contract of the generated code.

* On QCDOC the streaming Wilson decomposition scatters projected contributions and then gathers them. It limits concurrent sequential read streams to two, taking advantage of the prefetcher and relatively cheap writes.
* The cache alternative stores both link orientations and gathers from neighbors. It trades short reads against reuse of a spinor up to eight times. For the four-dimensional part of DWF, moving the fifth coordinate inside the direction loop lets the code reuse each link from registers across slices. This was designed for a Blue Gene target with room for 32 complex words in registers. The paper describes about a factor two reduction of load/store overhead in that context.
* [The author's release page](https://www2.ph.ed.ac.uk/~paboyle/bagel/) explains the later move to opaque, architecture-dependent storage and complete algorithms with import/export boundaries. It lists both checkerboardings, several overlap formulations, mixed precision and HDCG. [Boyle 2014, Tables V, IX and XIII–XV](https://arxiv.org/pdf/1402.2585) and the [later block implementation](hisq-domain-wall.md) illustrate how deflation changes this boundary again.

The assembler paper's Table 4 gives double/single fractions of peak of 33/40% for QCDOC, 15/25% for BG/L and 15/24% for BG/P for communicating DWF CG with local $4^4\times8$. The caption says per core while the rate column says per node. Use the ratios within each platform and avoid multiplying an ambiguous rate by cores again. Table 5 separately gives 1000 double iterations versus 800 single, 200 single, 100 double on a light-quark example with tolerance $10^{-8}$. If a single step costs $1/r$ double steps and extra conversion and restart cost is $h$ double steps, the restarted plan saves time exactly when

$$
1000/r+100+h<1000.
$$

Even with $h=0$ this requires $r>10/9$. At $r=320/270$ only 56.25 double-step equivalents are left for overhead. At $r=700/420$ the margin is 300. These are sensitivity calculations combining two tables, not measurements of a mixed solve on both machines. A changed iteration count, new reliable-update policy or stricter reconstructed residual changes the inequality.

## Where the preferred thread count switches

[Cossu et al., JLQCD IroIro++, §§2–4](https://arxiv.org/pdf/1311.0084) compare two paths. IBM's BGWilson uses specialized intrinsics, assembly and threaded overlap. Its roughly 65 Gflop/s per node for Wilson BiCG and 25 for 5D DWF do not describe the HMC path. BAGEL/BFM uses an adapter, reported near 1% overhead in their use, and BGNET for communication. BGNET maps onto the system programming interface and remote DMA. The BG/Q hierarchy includes 16 cores, shared L2 and a five-dimensional torus.

| Job and scope | Threads per process | CG s | Total s | Specific cost |
|---|---:|---:|---:|---:|
| 32 nodes, two trajectories | 16 | 231 | 271 | fermion force 224.65 s |
| same | 32 | 202 | 255 | 209.56 s |
| same | 64 | 202 | 287 | 236.90 s |
| 2048 nodes, one trajectory | 16 | 77 | 109 | strange force 43.54 s |
| same | 32 | 69 | 123 | 58.52 s |
| same | 64 | 70 | 185 | 108.67 s |

The first group is Table 2, two scaled-Shamir flavors, $16^3\times32$, $L_s=12$, $am=0.009$, fixed 64 worker contexts per node, eight MD steps per unit trajectory and four times finer gauge integration. The second is Table 3, $32^3\times64$, $2+1$ flavors, masses 0.007 and 0.04 with Hasenbusch mass 0.04. Overall performance at the large partition falls from about 15 to 13 Gflop/s per node when I/O is included. These are different ensembles and work amounts. **They do not constitute a scaling pair.**

The broad textual preference for maximal threading in CG includes a tie in the first group and 70 versus 69 seconds in the second. The total-time preference actually changes. In the second group the 32-thread CG saving is 8 seconds, yet the trajectory costs 14 seconds more. The strange force alone increases by 14.98 seconds. CG overlaps the accounting of several phases. Adding its column to the force times would double count.

For a sensitivity check use only the six phase columns of Table 3. The 16- and 32-thread totals from these columns with the strange phase multiplied by $f$ are $66.01+43.54 f$ and $64.72+58.52 f$ seconds. The crossover is $f=1.29/14.98\approx0.086$. Thus even halving **both** strange times would leave 16 threads ahead under this restricted model. The integer totals have different rounding and give a different small crossover. No timing dispersion or replicated comparison supports choosing between nearly equal values there. A different force algorithm could also change the other phases. The actionable observation is the size of the force penalty at the recorded workload, not a universal thread count.
