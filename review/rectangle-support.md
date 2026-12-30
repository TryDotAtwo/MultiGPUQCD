# A one-layer rectangle and a two-layer failure

[Review](README.md) · [Staple support](staple-support.md) · [Rank decisions](rank-acceptance.md) · [Halo accounting](halo-bytes.md)

**A $1\times2$ rectangle can require two layers in one representation and exactly the Wilson staple halo in another.** This is an exact statement for a translated sum of real traces on periodic links. A force anchored on an individual link, a field of unshifted matrices and the sum of the traces have different freedoms. The difference is observable even before timing communication.

## The path consumer

In Lyncs-QUDA e29e727 the [rectangle constructor](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L881-L897) uses directions $a,b$ with $a\ne b$ and the word $(a,b,b,-a,-b,-b)$. [Grouping](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L676-L691) removes the first step and [the call](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L791-L827) requests a one-site extension regardless of the remaining prefixes. [extended_field](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L329-L369) uses it only on split dimensions. [The build](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/CMakeLists.txt#L9-L15) requests QUDA 9a3dbf1 plus local patches. The [device extension](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/lib/gauge_field.cpp#L368-L395) pads both sides by the specified radii. The [summed path dispatch](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/lib/gauge_force.cu#L62-L73) and [kernel](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/include/kernels/gauge_force.cuh#L55-L95) supply the removed link, initially increment its axis, and use the [extended lengths](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/include/kernels/gauge_force.cuh#L32-L43) for the remaining product. [Shifted indexing](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/include/index_helper.cuh#L14-L21) wraps modulo those lengths.

**Version qualification.** The [accompanying helper patch](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/patches/gauge_paths.patch#L73-L116) also changes a return by value to a reference to a local matrix. [The insertion form](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/patches/gauge_paths.patch#L136-L147) similarly [returns a local pair by reference](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/patches/gauge_paths.patch#L194-L199). Accessing such an object after return is outside its [automatic lifetime](https://eel.is/c++draft/basic.stc.auto) under the [C++ lifetime rules](https://eel.is/c++draft/basic.life). The geometric argument below is about the advertised operations and addresses, assuming valid value returns as in the [underlying implementation](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/include/gauge_path_helper.cuh#L86-L117). It does not predict how a compiler handles that patch. Current QUDA also has a distinct [per-path trace reduction](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_loop_trace.cuh#L63-L87). The one-layer choice here belongs to the wrapper.

For a step $\sigma_i e_{a_i}$ let $p_i$ be the vertex **before** the step. The stored positive link has offset

$$
r_i=p_i-[\sigma_i=-1]e_{a_i}.
$$

Use the minimum and maximum of these offsets on every split axis, retaining the link label $a_i$. Positive hops fetch before incrementing and negative hops decrement first. A diagonal offset requires edge data or forwarding even when each coordinate lies within its separate width. For the rectangle above the fourth fetch is the dagger of the $a$ link at $x+2b$.

### A change in the global average

Split only time $t$ into $P\ge2$ equal slabs of even length $\ell\ge4$ and spatial area $A$. Use identity links except for **all** spatial $x$ links on the time plane $s=\ell+1$, set to $Z=\mathrm{diag}(-1,-1,1)$. Consider the $(x,t,t,-x,-t,-t)$ term. For each spatial site the true rectangle has real trace $-1$ for starts $s-2$ and $s$, and 3 otherwise. The first is at the last local time of rank zero. In a one-layer extension the local padded coordinate there is $\ell$. Adding two wraps $\ell+2$ to zero, which contains the lower ghost at global time $-1$, not $s$. No analogous wrap elsewhere lands on $s$, which is an interior plane. Only the start at $s$ survives.

Other directions cannot compensate. Spatial loops are flat. The rectangle with the long side along $x$ has $Z^2=I$ and temporal depth one. Thus the wrong address alone **increases** the properly normalized four-dimensional average over twelve rectangles by

$$
\frac{4A}{3\cdot 12\cdot P\ell A}=\frac{1}{9P\ell}.
$$

This excludes a possible explanation in terms of a mere translation of the measurement density.

### Another, independent normalization

The [wrapper field mean](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L436-L446) divides the local mean trace by the number of colors and sends the result to [an MPI sum](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/lattice_field.py#L454-L460). [The partitioner](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/lattice_field.py#L135-L159) uses equal volumes. On $P$ ranks even **correct** local means therefore sum to $P$ times the global mean. At unity the [default coefficient](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L764-L771) for the [twelve plaquette paths](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L863-L879) is $1/3$ with three contributions per direction. Under the intended matrix operations each local mean is 1. The plural path gives $P$ while the [singular plaquette call](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/lyncs_quda/gauge_field.py#L554-L571) uses a [QUDA denominator including communicator size](https://github.com/lattice/quda/blob/9a3dbf1ad9e2a1ec77ef7db5c5686f573bfb9921/lib/gauge_plaq.cu#L22-L43). For nonuniform domains reduce the trace sum and its weight. The action's explicit sum mode is a different operation.

The [unit field assertions](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/test/test_gauge_field.py#L89-L103) include the plural methods. The [parallel unity example](https://github.com/Lyncs-API/lyncs.quda/blob/e29e72744a58c643eede43a642bccbf646549a76/test/parallel_test/test_gauge.py#L18-L39) checks the singular method. Unity would in any case mask the shifted-address error. The two failures need different discriminators.

## Exact reorientation

Write $U_j(x)$ for the positive link and suppress unit vectors in shifts. Define the two ordinary three-link staples from $x$ to $x+a$,

$$
S_+=U_b(x)U_a(x+b)U_b^\dagger(x+a),\qquad
S_-=U_b^\dagger(x-b)U_a(x-b)U_b(x-b+a).
$$

Then $\operatorname{ReTr}(S_+S_-^\dagger)$ traces the rectangle starting at the middle of its long side. The word is $(b,a,-b,-b,-a,b)$. Translation of the base, cyclicity and taking the real part of the reversed loop give exactly the original periodic sum. Both staples can also form the plaquette terms with $U_a(x)^\dagger$. The Frobenius inner product of the staples avoids forming the final full matrix if only the trace is needed.

* Positive $a$ links are read at $\pm b$.
* Positive $b$ links are read at $0,+a,-b,+a-b$.

Union over ordered $a,b$. This is **the same set of direction-labelled ghost links** as in the [Wilson staple construction](staple-support.md). With all links current, adding all these rectangle sums to that staple pass needs zero additional distinct input links. The staples must be available separately before summation. Storing them, reloading them or increasing register pressure can erase an arithmetic saving. No throughput claim follows.

## Is a smaller direct, one-layer halo possible?

Assume a periodic $d$-dimensional lattice, $d\ge2$, local sides at least two, all ordered $1\times2$ rectangles and one output per local base per word before the final sum. Use a fixed vertex of each word as base, optionally reversing orientation. Read full links directly from owners, with at most one ghost layer in each split direction, no remote partial products, prior cache or cross-rank work migration. Count distinct incoming **link matrices** per rank. Write $F_i=V/\ell_i$ on split axes and zero otherwise, $E_{ij}=V/(\ell_i\ell_j)$ for distinct split axes and zero otherwise, $F=\sum_i F_i$, $E=\sum_{i<j}E_{ij}$. The minimum in this class is

$$
B=(2d-1)F+2E.
$$

The positive choice above attains it. Here is a lower bound allowing every orientation independently.

For each split long axis $b$, the two transverse links are separated by two, so the one-layer rule forces a midpoint base. Reverse the loop if needed to start along positive $b$. The short step may have sign $\sigma_{a,b}=\pm1$. For $+$ the offsets are as above. For $-$ the short links are at $\pm b-a$ and the long links at $0,-a,-b,-a-b$.

Fix the stored link direction $k$. If split, its own complete lower face is compulsory from the $-k$ offset with $k$ long. For any other split $j$, consider the two pure $j$ faces of $k$ links and their corners displaced also by $-k$.

* If $k$ is unsplit, the short links with $j$ long fill both faces since $k$ shifts wrap within the rank.
* If both are split and $\sigma_{k,j}=+$, both faces are full. The rectangle with $k$ long additionally requires one of the corners $-k\pm j$. This costs at least $2F_j+E_{kj}$.
* If both are split and $\sigma_{k,j}=-$, both corners are compulsory. Each pure face has at least $F_j-E_{kj}$ entries, and the rectangle with $k$ long fills one of those faces completely. The same lower bound follows.

All counted regions are disjoint for this $k$. Sum over $k$. An $8^4$ local volume split on all axes gives $F=2048,E=384$, hence **15,104** matrices. This is a fresh input set, not a packet count. It coincides with the full-sweep count in the earlier calculation for a different scheduling reason.

## What must change for a force?

The derivative of the translated scalar is unchanged. The site that computes a particular derivative need not be its owner. A direct gather for the force on a **short** link can depend on the parallel link two steps away. At identity except for a generic diagonal phase there, a diagonal variation of the short link has a nonzero derivative. The one-layer scalar construction alone cannot supply that anchored gather. A valid alternative evaluates the centered loops, differentiates all six incidences and reduces remote contributions back to owners, with Lie-algebra conventions preserved. It pays reverse traffic and accumulation costs.

A real alternative is visible in the [bundled CPU openQCD 2.4.2](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/README.md#L19-L22) implementation. [Action](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/forces/force0.c#L727-L751) and [force](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/forces/force0.c#L557-L601) check whether boundary links and, for improved terms, boundary staples are up to date. [Three transverse products per boundary site](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/uflds/bstap.c#L225-L275) are transferred using [persistent MPI requests](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/uflds/bstap.c#L166-L187) with [explicit starts and waits](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/uflds/bstap.c#L278-L324). From [the half-face size](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/uflds/bstap.c#L75-L85), the request count is $108(F_i/2)$ doubles per enabled face, or $3F_i$ full SU(3) matrices. This excludes the prior link exchange and subsequent boundary force accumulation. [Local and boundary selection](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/forces/force0.c#L109-L161) and [time-boundary weights](https://github.com/openQCDonGPU/openQCD-gpu/blob/1d8a957b9718792c1db1a0c3a9f74b5db7ef2340/openQCD-2.4.2/modules/forces/force0.c#L619-L651) also illustrate why translating a path through open or Schrödinger functional boundaries without its domain and weights is invalid.

A planner can enumerate legal cyclic starts and orientations, form the signed union of labelled offsets, then compare exposed communication, storage and arithmetic with partial products and reverse accumulation. For a complex trace reversal must track conjugation. A site-dependent observable or weight must move with its site, and changing a summation order does not promise bitwise replay. For generic paths the original anchored calculation with **sufficient** halo or explicit gathers remains the reference.
