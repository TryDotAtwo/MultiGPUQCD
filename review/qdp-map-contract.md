# Which destination masks and permutations are safe to reuse?

[Review index](README.md) · [Shift path and its costs](qdp-shifts.md) · [Chroma](qdp-jit.md)

The [general map interface](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/docs/usr/functions.dox#L519-L573) describes site permutations and destination subsets. The [layout guide](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/docs/mkdocs/docs/layouts.md#L276-L309) requires custom maps and sets to be built for the current layout. Two additional conditions arise when following the implementation through its distributed tables. The examples below are deductions from the pinned sources. They are not measurements of an MPI run or evidence of bias in a published physics calculation.

## An equal-size message can have the wrong sites

Let $F(y)$ be the source site required at destination $y$. For rank $d$ let $y_d(i)$ be its site with local index $i$ and $m_d(i)$ the Boolean membership of that **destination** in the requested subset. The correct send list from rank $s$ to $d$, in destination index order, is

$$
L_{s\to d}=\left[\operatorname{local}(F(y_d(i)))\ \big|\ m_d(i)=1,\ \operatorname{owner}(F(y_d(i)))=s\right].
$$

The list must match both the length and the ordering assumed by the receive offsets. With a bijection and distinct source values, selecting a different set of indices is observable.

* [Set construction](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_scalarsite_specific.cc#L129-L190) evaluates the colouring at coordinates of **this** rank and stores a local membership table. [The membership query](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_subset.h#L33-L43) takes a layout and index, with no remote rank argument.
* [Map construction](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_specific.cc#L98-L111) evaluates $F(y_d(i))$ for the remote destination, correctly using its coordinates. [Local receive indexing](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_specific.cc#L158-L178) assigns successive buffer slots to remote sources in the local destination subset.
* [Lazy offset construction](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_specific.cc#L188-L234) increments both counts from local incoming needs. In the send loop the coordinates come from that destination-specific array but the predicate is still local. The effective send predicate is $m_s(i)$. [The gather](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_kernel_gather.h#L18-L46) reads the resulting send offsets. [The consumer](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_map.h#L392-L417) uses a negative table entry to load the receive slot.

For this implementation a sufficient condition is identical masks on the relevant corresponding indices, equal local incoming and outgoing sizes, and matched order. With a bijection, mask equality on the exported indices is also necessary for correctness for **every** field in this construction. Full-lattice translations on equal regular blocks meet it. Ordinary red-black masks on equal blocks with even coordinate offsets and nondegenerate balanced faces can meet it as well.

### Two temporal slabs and a scalar sign

Choose two ranks in time, even extents in all directions, local temporal extent $L$ even, periodic time and an unsplit even $x$ direction. This is compatible with the [lexicographic and two-colour layout choices](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/CMakeLists.txt#L82-L85). On the [lexicographic layout](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_layout.cc#L431-L473) corresponding indices on the slabs differ just by $L$ in time. The same holds in [two-colour order](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_layout.cc#L492-L560) since the time offset is even. Use the destination colour

$$ C(x,y,z,t)=(x+\lfloor t/L\rfloor)\bmod 2 $$

and select colour zero on both ranks. This is one globally defined colouring. Take the field $b(x,y,z,t)=(-1)^x$ and apply the [forward unit time shift](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_map.cc#L22-L49) into a different field.

On the last local time plane of slab zero, the destination needs the values at **even** $x$ on the first plane of slab one. All are $+1$. The send loop on slab one tests its own membership at the corresponding destination indices, which admits **odd** $x$. All packed values are $-1$. Each list has exactly half a spatial slice, so both size checks can pass. The reverse boundary exchanges the roles of the signs. Interior sites use local source indices and do not exhibit this error. A sum of the two signed discrepancies could cancel. A pointwise check on the selected boundary or a norm of the difference distinguishes the case.

This example needs neither an empty rank nor unequal messages. More generally, [returning early on an empty local destination set](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_kernel_eval.h#L71-L81) also needs a guarantee that no neighbour requires a send. An individual global time slice on a temporally split lattice need not have that property.

## The lifetime of a persistent communication handle

Independently, [the map constructor](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_specific.cc#L28-L104) allows at most one distinct remote source and destination per rank, with both present for off-node work. The [permutation functor](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_map.h#L19-L39) supplies forward and inverse mappings. The [resource wrapper](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_map.cc#L6-L17) gets both peers. Yet the [resource matrix](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_mapresource.cc#L19-L36) groups reusable slots by send byte count and destination only. [A wrapper](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_mapresource.h#L39-L61) releases its active slot count on destruction. New slots are set up with both peers and lengths. Existing free slots do not undergo that setup. The [QMP pair](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_mapresource.cc#L31-L65) has a specified source, and the [MPI backend](https://github.com/usqcd-software/qmp/blob/3010fef5b5784b3e6eeec9fff38cb9954a28ad42/lib/mpi/QMP_mem_mpi.c#L111-L153) binds that source in a persistent receive. [Starting it](https://github.com/usqcd-software/qmp/blob/3010fef5b5784b3e6eeec9fff38cb9954a28ad42/lib/mpi/QMP_comm_mpi.c#L10-L22) does not change the source.

For a periodic rank translation the inverse peer is determined from the destination and local rank by the process-group operation, $s=2i-d$ in Cartesian coordinates modulo the process grid. For the full subset with equal blocks the sizes match. Hence omitting these quantities from the key need not change those requests. A general bijection does not carry that implication.

### Two maps, each with only one peer each way

On four equal rank slabs take two consecutive full-field assignments with a separate temporary map expression each. Permute slabs as units while preserving the within-slab index. Write the cycles as **destination to source**, $F=(0\ 1\ 2\ 3)$ and $G=(0\ 2\ 1\ 3)$. Both are bijections with one off-rank supplier and consumer everywhere. With equal element types every rank sends and receives the same size in both assignments.

| Rank | Receive from, first | Send to, first | Receive from, second | Send to, second |
|---:|---:|---:|---:|---:|
| 0 | 1 | 3 | 2 | 3 |
| 1 | 2 | 0 | 3 | 2 |
| 2 | 3 | 1 | 1 | 0 |
| 3 | 0 | 2 | 0 | 1 |

Assume an initially empty resource class, no interleaved users, destruction of the first expression, and no cleanup between the two assignments. At rank zero the second request has the same cache key and reuses the first free slot. It still expects source 1 while rank 2 is now the supplier. This demonstrates a mismatch of contracts even with correct site membership. The example predicts an unmatched request for the stated control path. It does not require a claim about a particular MPI progress engine or failure symptom. The [shutdown cleanup](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_parscalar_init.cc#L786-L796) is outside such a pair of assignments.

## Consequences for a general planner

The two cases are independent. The first needs no reuse. The second uses the full subset. Distinguishing the peers in a cache cannot reconstruct a missing mask, and exchanging the correct mask cannot retarget a previously bound receive.

1. Derive outgoing requests from destination coordinates and destination membership. If the membership function is no longer available, exchange the ordered source indices requested by receivers when building the table, or use an already valid full-field permutation followed by local restriction. Include ranks with zero destinations but nonzero exports. A fast path can specialize when the relevant mask and count identities are established.
2. Bind reusable transport to its full persistent request semantics. Verify communicator, peers, lengths, datatype, message matching, buffer ownership, address space and lifetime as applicable. A smaller key is valid only for quantities invariant within the pool or recoverable from the key. Distinguish simultaneous users from sequential reuse.
3. Preserve a general route for maps spanning multiple neighbours and for nested or aliased expressions that need temporaries. Any extra setup and indexing must be amortized over the period of unchanged layout, subset, mapping and communication context. [Subset generations](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/include/qdp_map.h#L203-L215) and [invalidation of site tables](https://github.com/JeffersonLab/qdp-jit/blob/db98a49cd72d9afcbff15864211f126ea2f6c277/lib/qdp_mastermap.cc#L52-L67) address different reuse questions from the one about persistent handles.

These are correctness preconditions for exploiting structure. No claim is made that all uses of the API, the standard Wilson terms, other branches of QDP++, or QUDA's internal communications share these cases.
