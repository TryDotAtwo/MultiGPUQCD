# What does “using several devices” mean in early gauge simulations?

[Review index](README.md) · [Historical development](history.md) · [OpenCL fermions](opencl-fermions.md) · [Support of gauge staples](staple-support.md)

## One lattice, several sublattices, or several independent jobs

[Cardoso and Bicudo, §§4–6 and Figs. 5–11](https://arxiv.org/pdf/1010.4834#page=11) studied quenched SU(2) with a CUDA/OpenMP implementation. A host thread controlled each device. Time slabs carried two ghost slices. Before moving on to the next link direction, boundaries passed through host memory with an OpenMP barrier. The authors proposed asynchronous copies as a later improvement. Their two-GTX-480 figure of about 200× in single precision used **one non-SSE CPU core**. They report about 70 GFLOP/s on one Fermi and 110 on two with their counting convention. The latter two rates are approximate, and their maxima need not occur at matched volumes. The test includes a random start and 100 iterations with one heat-bath try, plaquette and reduction. It excludes random-number generation from the flop count and charges one operation for each listed transcendental or square root. These rates do not predict dynamical QCD inversion.

A reported 1.4× benefit of separate direction arrays was set aside for maintainability. Code generation that preserves the link and index map could remove that engineering trade-off. The paper checks plaquette and Polyakov-loop behaviour and a static potential with and without smearing. These checks address a different question from peak update rate. The texture benefit also changed between the older and Fermi cache hierarchies.

[Demchik and Kolomoyets, §§3–6](https://arxiv.org/pdf/1310.7087#page=6) explicitly separate three mechanisms in QCDGPU.

* Divide a large lattice on a **single** device to fit memory. A part count is not a GPU count.
* Use several devices on one host on a common lattice, possibly with unequal slab widths. The first spatial coordinate is chosen to avoid the short thermal axis. Alternating part updates form a second checkerboard over the checkerboard within a part.
* Assign entire runs to available hosts through a dispatcher using a shared directory. This can improve ensemble throughput without performing a single inter-host stencil exchange.

### Check the comparison behind the prose

[Table 1](https://arxiv.org/pdf/1310.7087#page=7) times working sweeps including measurements. The heterogeneous pair is **O(4)** with 100 hits. The gauge rows use 10 hits and reunitarization. All entries below are seconds per working sweep.

| Volume | Hardware | Parts | Single | Double |
|---|---|---:|---:|---:|
| $32^4$ | GTX 560 Ti | 1 | 0.72 | 0.99 |
| $32^4$ | HD 7970 | 2 | 0.66 | 0.95 |
| $32^4$ | HD 7970 + GTX 560 Ti | 4 | 0.72 | 0.96 |
| $48^4$ | GTX 560 Ti | 4 | 4.64 | 6.10 |
| $48^4$ | HD 7970 + GTX 560 Ti | 8 | 2.97 | 4.10 |

On $32^4$ the pair took about 9.1% and 1.1% longer than the faster listed single device, respectively. Without scatter the latter is a small nominal difference. On $48^4$ it achieved 1.56× and 1.49× over the listed GTX alone. The HD 7970 alone at $48^4$ for O(4) is missing. A row with that hardware and volume under **SU(2)** cannot supply it. The text's improvement over a best device cannot be reconstructed as a general 10–25% from these rows.

For divisible independent work, stable rates and no interference, use $1/(1/t_A+1/t_B)$ as a hypothetical combined time. The $32^4$ single-precision rows give about 0.344 s. The observed 0.72 s exceeds that by about 0.376 s. This is a gap to a model, not a measurement of PCIe time. Different part sizes, replicated work, load imbalance and a change in kernel efficiency can all contribute.

The [GPUHEP proceedings, pp. 163–168, Table 1 and discussion](https://www-library.desy.de/preparch/desy/proc/proc14-05/murks/7.pdf#page=165) give a different experiment. On $32^4$ SU(3) with ten hits and Wilson action measurement the GTX 980 times are 0.13, 0.25 and 0.69 s in single, mixed and double precision. Mixed keeps the calculation in double except for random-number production. This change can matter to the sampling distribution. It is different from reducing precision inside a corrected solver. The authors favour independent jobs where feasible and describe automatic startup tuning as future work.

## Audit of the O(N) part scheduler

The [public tree](https://github.com/vadimdi/QCDGPU/tree/83eb474a221563bce50682b5c5de8ad7125c8682) has separate O(N) and SU(N) programs. In the former, the [entry point](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/QCDGPU.cpp#L206-L234) selects one part and one device, with a second example commented out. [Zero counts](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L97-L117) map to one. The [initialization loop](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L122-L174) assigns contiguous ranges of parts to successive devices. A performance field is present, but the positive-performance branch here is empty. In the separate [SU(N) BIGLAT example](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/SU(N)/QCDGPU.cpp#L113-L158) two spatial widths are 18 and 14 and both displayed assignments use device zero. A balanced assignment cannot be inferred from the widths alone.

**Derived coverage condition.** Let $P$ be the number of parts and $D$ the number of devices, both positive. The [pass counts and indices](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L177-L215) and [update helpers](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L609-L624) use $m=\lfloor P/D\rfloor$, then $\lceil m/2\rceil$ red passes and $\lfloor m/2\rfloor$ green passes. Each pass visits $D$ slots, indexed by $2(d+iD)$ or $2(d+iD)+1$, for $0\le d<D$.

* If $D$ does not divide $P$, there are fewer than $P$ visits.
* With $D\mid P$ and even $m$, the two sets interleave to cover each part exactly once. With odd $m$, the last red index is $P+D-2$, beyond the intended range when $D>1$. For $D=1$ either parity of $P$ covers the index set.
* Thus for $D>1$ this enumeration covers exactly the intended labels iff $2D\mid P$. This is independent of whether the update ordering is physically legal. In particular an odd periodic cycle of three or more mutually adjacent slabs cannot be two-coloured for simultaneous nearest-neighbour updates.

**Coverage still does not imply participation.** With $P=8,D=2$ and four contiguous labels on each device, the first red pass visits 0 and 2, both owned by device zero. The second visits 4 and 6, both owned by device one. Green has the same issue. The code resolves the owner via the part's model index, not the position within the pass. [Per-pass waits](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L251-L278), [boundary copies](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L541-L569), [shadow storage](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/biglattice.cpp#L380-L404) and the [per-model update](https://github.com/vadimdi/QCDGPU/blob/83eb474a221563bce50682b5c5de8ad7125c8682/O(N)/suncl/suncl.cpp#L2228-L2248) make this relevant to concurrency. These source deductions do not identify how the published eight-part run was assigned or whether the same revision produced it.

For a transferable policy, enumerate active parts by their actual dependency graph and owner, then count useful simultaneous device work. Preserve each conditional update, random stream and required ordering. A conflict-free colour alone does not give balanced work or correct data residency. If the lattice fits unpartitioned and independent streams answer the scientific question, measure aggregate **effective samples** including equilibration and autocorrelation before committing to a complex shared-lattice schedule.
