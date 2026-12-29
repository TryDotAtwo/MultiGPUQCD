# Four byte counts for one lattice update

[Review index](README.md) · [Execution paths](execution-paths.md) · [Scaling units](scaling-units.md)

Count stencil operands, off-device field payload, transport lengths, and memory-system transactions separately. Their ratios depend on the operation. The distinction matters even before assigning speeds to GPUs or networks. The following are analytical counts and source observations, with no new throughput measurements.

## Spinor exchange

Let a rank own a rectangular 4-D brick with lengths $\ell_\mu$, volume $V$, and face area $A_\mu=V/\ell_\mu$. Assume periodic nondegenerate decomposition, evenly divisible checkerboards when used, a straight stencil reaching depth $h_\mu$ no farther than one adjacent brick, and one packed copy per required spinor per oriented face. Let $D$ contain the split axes, $s$ be bytes per packed spinor, $M$ be the number of simultaneous spinors per site (including a local fifth dimension when appropriate), and $f$ be 1 for a full field or $1/2$ for one balanced parity. Then a two-sided exchange **sends** per rank

$$Q_{\rm out}=2 f M s \sum_{\mu\in D} h_\mu A_\mu.$$

A matching receive doubles endpoint traffic. It does not double injected bytes in a system-wide sum of sends. For a process-grid extent two, the two directions can share a neighbor. Deduplication requires identical needed data and semantics. Opposite Wilson projectors in general select different components. A one-rank direction may still incur a local copy. With odd extents count actual parity sites on each slice. With larger reach, open boundaries, nonuniform bricks, split fifth dimensions, diagonal stencils or repeated shifts, build the dependency set first.

| Stencil, three colors | $h$ | Values in a packed spinor | FP32 bytes sent per full output site per vector on a fully split $\ell^4$ |
|---|---:|---:|---:|
| Spin-projected Wilson hop, also the 4-D part of DWF | 1 | 2 spin × 3 complex | $384/\ell$ |
| One-link staggered | 1 | 3 complex | $192/\ell$ |
| Improved staggered with a three-hop Naik term | 3 | 3 complex | $576/\ell$ |

The improved stencil uses the union of the one- and three-hop face data. A three-hop term on the three boundary layers already needs all three remote layers. The one-hop term uses the first again. Gauge traffic, norms, protocol metadata, multiple operator applications, reductions and temporaries are separate. An even-to-odd application reduces both total work and payload relative to a full application. It does not halve traffic per evaluated output site.

The [Snowmass computational review, Table 1 and Eq. 3](https://arxiv.org/pdf/2204.00039#page=6) gives useful scaling estimates. Under its uncompressed FP32 operand convention with gauges read once per bundle, no spinor reuse and one output write, the finite-$M$ counts per output per vector are

* Wilson hopping $8(24)(4)+24(4)+8(18)(4)/M = 864+576/M$ bytes for 1320 nominal flops.
* Improved staggered $16(6)(4)+6(4)+16(18)(4)/M = 408+1152/M$ bytes for 1146 nominal flops. This also reproduces the [SIMULATeQCD intensity model](scaling-units.md).

The multi-vector table entries retaining just 864 and 408 are large-bundle limits for this accounting. At 16 vectors the counts are 900 and 480. The staggered gauge term includes **two** link sets. Cache hits can reduce measured HBM traffic while separate exterior updates, packing or spills can increase it.

### Normalizing the bandwidth target

For an achieved rate $P$ in these flops per second, $F$ flops per site per vector, symmetric endpoints and a phase lasting exactly the local compute time, the required combined send-plus-receive rate is

$$B_{\rm ep}= \frac{4sP}{F}\sum_{\mu\in D}\frac{h_\mu}{\ell_\mu}.$$

Use the brick of the entity whose boundary is being counted. For a node, sum only off-node faces across its ranks. For an ideal contiguous node brick internal faces cancel. Multiplying all GPU faces by a node count would include intra-node transfers. This is a throughput requirement, not a sufficiency theorem about overlap.

At the white paper's illustrative 10 TFLOP/s and $32^4$ node brick, projected FP32 DWF hops give $10^{13}(768)/(1320\cdot32)\simeq182$ GB/s aggregate bidirectional traffic. The paper estimates about 200 GB/s from $6500/32$ and reports about 180 GB/s delivered. The direct count excludes the output store from the set of operands that can originate remotely. The agreement in scale cannot by itself validate the overlap schedule. For the improved staggered operator use $1152/(\ell\,1146)$ endpoint bytes per flop. A halo three layers deep is shared across the two hop lengths. Applying a geometric factor to **every** operand without reconciling its denominator can double count those layers.

### Concrete packing rules in QUDA

* [Wilson projection](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_wilson.cuh#L18-L25) and [half-vector reception](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_wilson.cuh#L146-L158) contrast with [unprojected staggered data](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/dslash_staggered.cuh#L34-L48) and the [three-face improved caller](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_improved_staggered.hpp#L151-L162). [Batched fields](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/color_spinor_field.cpp#L834-L859) fold vector count into the fifth extent. The [ghost size calculation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/color_spinor_field.cpp#L316-L354) includes just the partitioned directions, a parity correction, the fifth extent and the ghost precision. Per direction the shown face alignment is one byte. Native total storage can be rounded separately.
* In this route a fixed-point ghost has **one extra FP32 norm per packed site**. Projected Wilson payloads for 4-, 2- and 1-byte components are 48, 28 and 16 bytes. Three-color staggered payloads are 24, 16 and 10. Therefore quarter relative to single gives factors 3 and 2.4 even with ideal packing. Wire latency, conversion and iteration count can erode these factors. These numbers describe this representation, not IEEE half fields in other codes.
* [The improved kernel's byte counter](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dslash_improved_staggered.hpp#L101-L142) includes separate fat and long link widths. Its exterior accounting contains three long-link uses, one short-link use and accumulator traffic. Its policy count models logical site accesses. It is not an MPI byte counter. In particular a repeated boundary read on the GPU need not cross the network twice.

## Extended gauge exchange includes edges and corners

A concrete case distinguishes packing work from transfer length even in the **same function**. For a 4-D gauge brick define $E_i=\ell_i+2r_i$ with a symmetric radius $r_i$ for each split direction and zero elsewhere. Assume complete extended-box filling, vector geometry and no link reconstruction for the numerical example. In order $i=0,1,2,3$, a staged implementation includes already filled axes in the transverse area. The useful outgoing volume in site records is

$$S=\sum_i 2r_i\prod_{j<i} E_j\prod_{j>i}\ell_j
=\prod_i E_i-\prod_i\ell_i.$$

This follows by telescoping successive box volumes. It includes edge and corner forwarding. It is not necessarily the minimum data required by a *specific* loop observable.

1. QUDA [extends the stored dimensions](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_field.cpp#L1309-L1332). [The lattice field](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/lattice_field.cpp#L164-L179) keeps two areas, one from full stored dimensions and one from interior dimensions. The [extraction ranges](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/extract_gauge_ghost_extended.cuh#L33-L69) use the staged products in $S$. The [thread mapping](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/extract_gauge_ghost_extended.cuh#L143-L170) visits both directions and selects one active parity for each coordinate.
2. [The default bidirectional path](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/gauge_field.h#L310-L325) and [ghost sizes](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_field.cpp#L364-L390) instead use **all** extended transverse dimensions for the message allocation. The [exchange](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_field.cpp#L728-L792) clears oversized send buffers, packs, sends and injects separately in each dimension. [Regular and RDMA message handles](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/lattice_field.cpp#L412-L428) take the full face byte count. [Peer copies](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_field.cpp#L446-L470) also pass that count. Thus the lengths requested by this path correspond to

$$Q=\sum_i 2r_i\prod_{j\ne i} E_j.$$

3. The excess has a useful exact expression. Expand the extended product in subsets $J$ of axes with thickness terms $2r_j$. Each nonempty term appears once in $S$ and $|J|$ times in $Q$. Hence $Q/S$ is the volume-weighted mean codimension of shell cells for $S>0$. The counts agree for a single split axis. For multiple positive radii the gap grows as the local brick shrinks. In four dimensions $1\le Q/S\le4$.

For $\ell_i=8,\ r_i=2$ in every direction, faces alone give 8192 site records, the staged shell has $12^4-8^4=16640$, and the declared lengths total $8\cdot2\cdot12^3=27648$. With four full SU(3) matrices per site in FP32 this is 4,792,320 versus 7,962,624 outgoing bytes per exchange. Compacting **only** these lengths could remove at most $11008/27648\simeq39.8\%$ of this payload if the same staged shell is retained. Changing layouts may raise packing cost. [Extended strides and destination indices](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/extract_gauge_ghost_extended.cuh#L71-L107) show why just shortening messages can truncate valid data. Compression, transport headers and physical link counters are outside this count. The example is a geometric diagnostic, not evidence of a speedup or a production lattice choice.

A further accounting caution concerns [the pack driver's reported bytes](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/extract_gauge_ghost_extended.cu#L19-L58). For even size $n=$ threads.x it evaluates $2\cdot2(n/2)$ link records. In the shown kernel, two directions times **two parity lanes** with exactly one active per coordinate yield $2n$ active copies. [Each copy](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/extract_gauge_ghost_extended.cuh#L91-L131) logically reads and writes a link. With full equal-width links this gives $4n$ records for read plus write, twice the driver's formula if interpreted as total useful kernel traffic. Neither of these is physical DRAM or NIC traffic. No conclusion about the numerical output follows from a counter.

### When this distinction can matter

In the [Wilson/Symanzik flow step](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_wilson_flow.cpp#L22-L64) the third-order path calls extended exchange three times, the fourth-order path six times and then assigns the result. Compare work per **target flow time at controlled integration error**, including the number of steps and observable measurements. Even a perfect pack change saves no wall time when these messages are fully hidden. If removing padding saves an exposed time $\Delta t$ per exchange before extra pack cost $c$, a one-time change costing $K$ can only pay for $N$ such exchanges if $N(\Delta t-c)>K$. Use actual split axes, field formats and exposed communication on the critical path to decide whether this candidate warrants attention. It has no implied benefit for the straight spinor stencil above.
