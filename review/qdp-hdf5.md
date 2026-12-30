# Losing time slices in a distributed QDP++ HDF5 write

[Review](README.md) · [Execution paths](execution-paths.md) · [QDP-JIT](qdp-jit.md) · [Physical comparison](physics.md)

**The inspected QDP++ writer can select only two thirds of a gauge configuration on a regular four-dimensional process decomposition.** The data it selects can also come from the wrong sites. An independent coordinate-order issue can change a plaquette even for a very small dataset. Both results are deductions from source and exact geometry. They are not reports of damaged production files or a fault in HDF5 itself.

## The units at the caller and the callee

[Kurth et al., §3](https://arxiv.org/pdf/1501.06992#page=3) describe reordering a configuration to group link directions at each site. In the [double-precision configuration specialization](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L2555-L2591), [one complex number](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L306-L317) occupies two real words and the [color matrix datatype](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L352-L359) is an array of $3\times3$ such numbers. [The caller](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L2593-L2615) packs the array of links by [site and then direction](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/include/qdp_hdf5.h#L118-L125) and passes the number of directions, four, as the object count.

The [lattice writer](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L2155-L2195) reverses the four spatial and temporal axes, so its leading dimension is time. The object axis is innermost. It places a rank's hyperslab at its process coordinate times its local shape. The [collective transfer loop](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L2200-L2225) starts with

$$
B=\operatorname{H5Tget\_size}(\text{datatype})\cdot n_{\rm obj}\cdot V_{\rm local}.
$$

[HDF5's datatype specification](https://support.hdfgroup.org/documentation/hdf5/latest/group___h5_t.html) defines this size in bytes for the fixed-size types here. Thus $B$ is already in bytes. The code tests $B\,\operatorname{sizeof}(\mathrm{REAL})$ against $2^{31}$ and halves both the byte count and the leading dimension with integer shifts until the test passes. The extra factor can trigger splitting well below the nominal byte limit. The limit is a source policy. It has not been established as a universal constraint on all MPI or HDF5 versions.

## Exact coverage law

Let $T$ be the initial local leading dimension, $S$ the packed bytes per leading plane, and $k$ the resulting power-of-two number of blocks. Each selection has length $d=\lfloor T/k\rfloor$ and starts at local coordinate $id$. The host pointer advances by $i\lfloor TS/k\rfloor$ bytes for $0\le i<k$. When $d>0$ and the API calls succeed,

$$
T_{\rm covered}=k\lfloor T/k\rfloor,\qquad
T_{\rm omitted}=T\bmod k,\qquad
\Delta_{\rm bytes}(i)=i\lfloor (T\bmod k)S/k\rfloor .
$$

The last quantity is the positive drift of the source pointer relative to the start of the selected plane. Even if every HDF5 call returns success, complete coverage requires $k\mid T$. If $k>T$, the computed leading count falls to zero. Extra I/O throughput obtained by transferring less data would not be a valid performance result.

## An SU(3) witness on eight ranks

Use $64^3\times96$, process grid $(1,1,1,8)$ in $(x,y,z,t)$ order, four full double-precision color matrices per site, an eight-byte build REAL and the [ordinary x-fastest enumeration](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_layout.cc#L122-L146). All local dimensions are even. For the trace take a fresh file, conventional packed representation and no dataset chunking.

* $T=12$, $S=64^3\cdot4\cdot9\cdot16=144$ MiB and $B=1,728$ MiB.
* The tested quantity starts at 13,824 MiB. Three halvings bring it below 2 GiB, giving $k=8$. The leading count goes from 12 to 6 to 3 to 1.
* The writer selects local planes 0 through 7. The four omitted planes per rank total 32 global planes or 4.5 GiB. The byte stride is 216 MiB, one and a half planes. Changing the split to $(8,1,1,1)$ at the same local volume leaves $k$ unchanged but makes $T=96$ divisible by it.

To see an effect **within written data**, take $U_x(t)=\operatorname{diag}(i^t,i^{-t},1)$ and the other three links equal to the identity. Every original $xz$ plaquette has normalized real trace one. On rank zero, output plane 1 is assembled from the second half of input plane 1 and the first half of input plane 2. Because $x$ is fastest, the separation is at $z=32$. Across $z=31\to32$ the written $xz$ plaquette has normalized real trace $(1+2\cos(\pi/2))/3=1/3$. Each individual link is still exactly unitary. The example does not depend on the fill policy for the unwritten planes.

The [corresponding reader](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L1281-L1297) passes a count of base real words. Its [split test](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L844-L889) multiplies by the file's base precision once, so it would not split the 1,728 MiB example. It also halves the leading dimension without a remainder in cases where it does split. In such a case its copy length is based on the halved word count even when the selected hyperslab holds fewer words. A symmetric-looking write/read pair is not evidence of a lossless conversion.

## A separate ordering issue below any split threshold

The [coordinate prefetch](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_hdf5.cc#L278-L297) enumerates global linear positions with the build's Cartesian decomposition routine, filters them by owner and records the corresponding in-memory indices. The [three-dimensional checkerboard branch](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_layout.cc#L69-L95) makes the last coordinate fastest, followed by $x,y,z$. This is a valid internal layout. The [parallel scalar mapping](https://github.com/usqcd-software/qdpxx/blob/d82326162166849cf208b6d82338a549fff0a194/lib/qdp_parscalar_layout.cc#L546-L589) computes the checkerboard in the spatial directions. The file's axes in the generic writer still correspond to $x$ fastest.

Take one rank, a $4^4$ field and the same links as above. At flat site index $j$, the checkerboard prefetch gives coordinates in increasing significance $(t,x,y,z)$, while a conventional reader interprets the digits as $(x,y,z,t)$. Link labels have not been permuted. The $x$ link that depended only on time now depends only on $x$. The original $xt$ plaquette has normalized trace $1/3$ and the conventional interpretation gives one everywhere. This is conditional on that compile-time branch and the packing path. Using the inverse of the same permutation on read could hide it in a round trip.

## Implications for a portable path

Construct the file-coordinate map from the declared file order independently of in-memory checkerboarding. The current prefetch visits the global volume on every rank. For a rectangular piece one can instead enumerate the local box in file order, add the global origin and query the layout only for its addresses. The index work then scales with local volume, assuming constant-time layout queries.

Express transfer limits in bytes once. If a plane fits and $L_{\rm byte}$ is a justified maximum, take $h=\min(T,\lfloor L_{\rm byte}/S\rfloor)$ and select $[j,\min(j+h,T))$ at byte offset $jS$ for $j=0,h,\ldots$. Use exactly the selected word count for the last read. If a plane is too large, tile inner axes too. Keep collective calls coordinated across ranks, including empty selections if local shapes differ. These rules derive offsets from the actual selection, preserve all sites and avoid adding a divisibility constraint to the process-grid search.

The historical [QIO/HDF5 comparison, Figs. 1–3](https://arxiv.org/pdf/1501.06992#page=5) does not establish which revision, conditional path or per-rank byte count was active for every data point. The witness qualifies what should be checked for a new comparison. It does not invalidate those published measurements.
