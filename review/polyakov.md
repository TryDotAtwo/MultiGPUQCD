# A traced winding line does not need all origins

[Review index](README.md) · [Flow in Hadrons](hadrons-flow.md) · [Halo bytes](halo-bytes.md)

For an ordinary periodic gauge field, let $N$ denote the extent of the winding direction, $A=V/N$ the number of transverse lines, and $U_j(y)$ the ordered links on line $y$. A common observable is

$$
P=\frac{1}{N_c A}\sum_y \mathrm{tr}\left(U_0(y)\cdots U_{N-1}(y)\right).
$$

Cyclic permutations keep a trace invariant. Arbitrary permutations do not. The untraced transporter at a specified origin, a line with insertions, and a gauge-fixed two-line correlation need separate contracts. A centre sector and the complex phase may be physical information. Changing the placement of an absolute value, thermal boundary phase or ensemble average can change the result.

## What libraries actually compute

| Path | Origins and decomposition | Value at identity, three colours |
|---|---|---:|
| [Grid](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/utils/WilsonLoops.h#L182-L210), [earlier Hadrons](https://github.com/mbr-phys/Hadrons/blob/579427b57d45b6658e7f84c828d303dafe95ba02/Hadrons/Modules/MGradientFlow/Utils.hpp#L123-L136), [HQE Hadrons](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/Utils.hpp#L328-L341) | All sites are origins. Start at the link, apply $N-1$ full-field forward covariant shifts, then sum traces over the four-volume. The [periodic primitive](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/utils/CovariantCshift.h#L39-L55) multiplies the link by the positively shifted field. | 1 |
| [SIMULATeQCD scalar loop](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/polyakovLoop.cpp#L12-L29) | One local time product per spatial site, colour and spatial normalization. [Both scalar and untraced routines reject time splitting](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/polyakovLoop.cpp#L52-L76) here. | 1 for the scalar |
| [MILC CPU](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic/ploop3.c#L35-L78) | Pair successive temporal links on the even sublattice, then gather pairs by even offsets. For even temporal extent keep even origins in the first two time slices, one per spatial line. BPCORR can require retaining their values. | 3 |
| [HILA measure_polyakov](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/gauge/polyakov.h#L16-L44) | Moves from the last plane towards zero with an explicit suffix product, averages [ordinary traces](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/datatypes/matrix.h#L1195-L1202) on plane zero. [A pure-gauge application](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/applications/suN_gauge/src/suN_gauge.cpp#L49-L60) calls it. | 3 with ordinary SU(3) trace |
| [QUDA observable](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_observable.cpp#L36-L40) | Temporal only. When split, form one product per local time segment in double accumulation, circulate segments, put them at the corresponding time indices on each rank, then multiply and trace. | 3 |

QUDA [promotes each link before multiplication](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_polyakov_loop.cuh#L76-L101) and returns the real and imaginary parts of the [trace](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_polyakov_loop.cuh#L209-L235), [a sum of diagonal entries](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/quda_matrix.h#L387-L391). Its [normalizer](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_polyakov_loop.cu#L246-L255) divides by the global spatial volume times the number of time ranks. This compensates for replicated complete lines. There is no division by three at this interface. The [public wrapper](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L5196-L5208) also handles staggered phase removal. Comparing a low-level return to a differently normalized application result is unsafe.

A similar-looking HILA helper has different algebra. In [polyakov_loop in the HMC header](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/hmc/gauge_field.h#L94-L118) each site starts at identity, is updated exactly once and multiplies its **own** accumulator by the previous site's link. As written, plane zero retains only the last link. With periodic length at least two, gauge-transform an identity field with $\Omega=\mathrm{diag}(-1,-1,1)$ on the last plane only. The two affected links per line cancel in the true product. The normalized real trace of the last link alone is $-1/3$ instead of one. This concerns that recurrence in isolation. No active caller of this second helper was established. The application linked in the table uses the other recurrence.

## Distinguish communication volume from critical path

Let $p$ ranks share each line in contiguous segments. Count aggregate logical matrices sent across process boundaries for this direction, holding the decomposition in other directions fixed. Count each send once, exclude scalar reductions, and assume a direct one-plane exchange per unit shift on a full field. For $p=1$ all these boundary counts are zero.

1. **All-origin shifts.** For $p>1$ each of $N-1$ steps crosses $p$ boundaries per line. This gives $Ap(N-1)$ sends of matrix values and $AN(N-1)$ site matrix multiplications. The [older Grid plane path](https://github.com/paboyle/Grid/blob/5a4f9bf2e35787e39e4f87c37d8acd0c56fa49c9/Grid/cshift/Cshift_mpi.h#L138-L177) distinguishes copies from gather, send/receive and scatter. [Grid dispatch](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/cshift/Cshift_mpi.h#L50-L84) also has local, full-block and SIMD variants. Packing, staging and intra-node transport can change physical bytes.
2. **Allgather of local segment products.** The [QUDA split path](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_polyakov_loop.cu#L132-L181) allocates a one-slice product and a condensed field with $p$ slices per participating rank. It [uses two pinned host buffers and $p-1$ rounds](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_polyakov_loop.cu#L185-L241). The initial product goes to host once, incoming slices return to device each round and the host buffers swap roles. This sends $Ap(p-1)$ matrices. For a local transverse face of $a$ lines, the byte count per send is the allocated product field's TotalBytes, not automatically $144a$. Keeping all segments permits every rank to form the final result in canonical segment order.
3. **One ordered product per line.** Let each rank multiply its contiguous segment in link order. Merge adjacent segments, left times right, with a single owner per transverse line. This takes $A(p-1)$ matrix transfers and $A(N-1)$ multiplications including local products. The final scalar sum uses each line once. In a model that merges full partial products and never splits a line's state across messages, $p$ isolated components need at least $p-1$ joins. This is no lower bound on arbitrary compressed, replicated or in-network representations.

An ordered tree has $\lceil\log_2 p\rceil$ combine depths if the links permit it. A nearest-neighbour pipeline can exploit placement and distribute root work by transverse tiles. For a traced periodic line one can start each tile at its chosen cyclic origin. An alternative is an ordered reduction with ranks numbered in segment order and a noncommutative operation, optionally scattering disjoint line results. [MPI 5.0 §7.9, Reduce](https://www.mpi-forum.org/docs/mpi-5.0/mpi50-report/node132.htm) permits reassociation, and [§7.10](https://www.mpi-forum.org/docs/mpi-5.0/mpi50-report/node140.htm) defines reduce-scatter. These semantics guarantee neither this communication algorithm nor GPU support for a custom matrix operation. A logical tree edge may cross several physical links. A fixed arithmetic order may require a chained product, or the original calculation for bitwise reproduction of every cyclic copy and its sum.

## Which saving is larger in a concrete application?

Use the [HeavyMesonLifetimes launch template](https://github.com/mbr-phys/HeavyMesonLifetimes/blob/fc0c132c7c3c9d9b2545f84392b9633f15c79d7b/run/RunHadronsFlow.sh#L6-L17), $32^3\times64$ over $1\times1\times2\times4$, as a geometry example. The [paper acknowledges several facilities](https://arxiv.org/pdf/2603.28517#page=25). A script does not establish the machine, placement or run used for a table. Count the split directions of **one** [gauge-status call](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/Utils.hpp#L507-L518), under the full matrix model above.

| Direction | $A$ | $p$ | All-origin shifts | Single owner |
|---|---:|---:|---:|---:|
| $z$ | 65,536 | 2 | 4,063,232 | 65,536 |
| $t$ | 32,768 | 4 | 8,257,536 | 98,304 |
| Total | | | 12,320,768 | 163,840 |

This is a factor **75.2** in logical boundary payload for these lines. It is not a speed ratio. For the temporal direction alone, QUDA's replicated segment design would send 393,216 logical matrices under the same geometry. Its normalization, precision, direction support and holding costs differ.

Now compare eliminating the repeated propagator Laplacian in [the same application](hadrons-flow.md#logical-liveness-and-repeated-stencils). Both signs of each split direction send a face in [the generic shifts](https://github.com/mbr-phys/Hadrons/blob/e53af08cdda9e193658193e6a6860c1823b7700c/Hadrons/Modules/MGradientFlow/Utils.hpp#L445-L465). A dense spin-colour propagator contains 16 times as many complex values as a colour matrix. At equal scalar precision, omitting one Laplacian per step per field saves the equivalent of

$$
2\cdot16(2\cdot65{,}536+4\cdot32{,}768)=8{,}388{,}608
$$

matrix sends. For $b$ fields, $m$ steps and $r$ gauge-status calls, the saved logical payload is larger for Laplacian reuse when

$$
8{,}388{,}608\,bm>12{,}156{,}928\,r.
$$

For $m=50$ and $b=2$ the inequality holds with interval chaining ($r=56$), and reverses with step chaining ($r=101$). These are the [derived counts](hadrons-flow.md#how-much-does-coarser-output-save) before sharing repeated diagnostics. They establish a scheduling interaction even with the identical kernel inventory. A runtime choice needs actual precision, participation, synchronization count, device memory traffic, topology and exposed time. The long sequence of shifts may be latency dominated, the repeated application bandwidth dominated, and a changed product order may require an accuracy check. None of those effects is determined by the payload comparison.
