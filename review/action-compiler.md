# Where to differentiate a distributed lattice calculation

[Library design](library.md) · [Schur algebra](qiral.md) · [Gauge halos](staple-support.md) · [Discrete adjoints](discrete-adjoint.md) · [Exponential clover](clover-differential.md)

**Design decision.** Keep the action, the equation being solved and the distributed implementation distinguishable until the derivative and the required accuracy are specified. Retain three routes. Differentiate paths symbolically, differentiate kernels at compiler level, or use a mathematical derivative of a primitive such as a solve. They can coexist in one calculation. A derivative taken after the physical intent is lost can be perfectly accurate for a different function.

## Which programs already derive something?

**From a closed loop to a link derivative.** Gaugefields.jl [builds staples for every direction](https://github.com/akio-tomiya/Gaugefields.jl/blob/05d31cbf669fa063748b018a5d918d9063f5c81f/src/action/GaugeActions.jl#L49-L61) from the loops. Its [raw derivative interface](https://github.com/akio-tomiya/Gaugefields.jl/blob/05d31cbf669fa063748b018a5d918d9063f5c81f/src/action/GaugeActions.jl#L74-L116) leaves link multiplication, normalization and the traceless anti-Hermitian projection to the evolution driver. The [tests](https://github.com/akio-tomiya/Gaugefields.jl/blob/05d31cbf669fa063748b018a5d918d9063f5c81f/test/wilson_path_sums.jl#L79-L120) exercise multiple layouts. A returned array with link indices alone does not say whether it is a derivative with respect to matrix entries or a tangent-space force.

**From paths to forward and adjoint stencils.** The [Grid Python Toolkit presentation](https://indico.cern.ch/event/1006302/contributions/4378494/attachments/2279718/3873268/gpt.pdf#page=2) describes the distributed Grid substrate. Later source at 3a4fb2ef shows what can be inferred above it.

* [Transport paths](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/gpt/core/parallel_transport/matrix.py#L65-L125) become indexed points and ordered products. [The improved gauge action](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/gpt/qcd/gauge/action/staple_stencil.py#L83-L113) can introduce kernel-local staples. In the [reverse transformation](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/gpt/ad/reverse/foundation/stencil.py#L77-L135), differentiating the factor at displacement $p_m$ puts the output cotangent at $-p_m$ and another field at $p_j-p_m$ relative to the new target. The adjointed and unadjointed cases reverse different products and weights. A local temporary on the forward pass can create a second shifted stage on the reverse pass.
* [The dispatcher](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/gpt/core/stencil/matrix.py#L22-L41) selects Cartesian stencils for axis-only points without temporaries. Off-axis points or temporaries require its general full-grid path. Such a choice can rule out a checkerboard layout. A forward fusion decision therefore affects the legal reverse schedules.
* [The general halo description](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/cgpt/lib/foundation/general_stencil.h#L32-L53) derives send and receive sets independently and deduplicates a scalar site per rank pair. That does not imply zero setup traffic. There is an [MPI offset exchange](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/cgpt/lib/foundation/general_stencil.h#L334-L362) and [a separate data exchange with completion and synchronization](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/cgpt/lib/foundation/general_stencil.h#L517-L559). The [test source](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/tests/ad/stencil.py#L377-L411) compares the action and force with a shifted-field graph and includes a gradient test. This establishes the intended comparison, without assigning it a multi-node speedup.

**From optimized instructions to force.** [Nagai, Ohno and Tomiya](https://arxiv.org/pdf/2602.20516#page=4) use LLVM reverse differentiation with Enzyme and JACC.jl. Selected device primitives including matrix multiplication require custom reverse implementations. [Supplement S3, Eqs. S3.12–16](https://arxiv.org/pdf/2602.20516#page=11) is important. The solver produces vectors, then the derivative acts on a bilinear containing $D(U)$. The CG iterations are outside the differentiated code.

| Reported check or timing | Scope |
|---|---|
| Linkwise relative Frobenius differences around $10^{-9}$ | Wilson force, SU(3), $16^4$, Fig. 2. A numerical observation on this case |
| Step size dependence and acceptance | Fig. 3, $8^4$ without stout and $6^4$ with stout and multiple time scales |
| 195.53 s manual vs 162.50 s generated on one CPU thread, 4.61 vs 3.39 s on H100 | [Table I](https://arxiv.org/pdf/2602.20516#page=5), Wilson without smearing, $24^4$, one force computation in the same matrix backend. Approximately 22 GB reported on H100 |

These results make the generated route a serious candidate. They leave the cost against a different production backend, a full trajectory with its acceptance, and distributed acceleration unresolved.

**From domains to messages.** [Bisbas et al., §4](https://arxiv.org/pdf/2404.02218#page=7) represent rectangular exchanges and lower to MPI. See [domain restriction](https://github.com/xdslproject/xdsl/blob/8341747c635ea63c6523bc779e6720259f1c6f32/xdsl/transforms/experimental/dmp/stencil_global_to_local.py#L613-L662) and [MPI and null requests](https://github.com/xdslproject/xdsl/blob/8341747c635ea63c6523bc779e6720259f1c6f32/xdsl/transforms/experimental/dmp/stencil_global_to_local.py#L294-L343) in xDSL. [The PSyclone example](https://arxiv.org/pdf/2404.02218#page=14) reaches 128 ARCHER2 nodes in the study but reports good strong scaling only up to eight for PW advection. The two-dimensional decomposition and problem size matter. That workload is outside QCD. The prototype's rectangular support does not by itself implement spin projection, twisted wraps or parity subsets.

**From messages to adjoint messages.** [Moses et al., SC22, Fig. 5](https://c.wsmoses.com/papers/enzymePar.pdf#page=4) show how the transpose of a nonblocking transfer pairs the reverse of its wait with a new transfer and the reverse of its initiation with completion. [Adjoinable MPI](https://www.mcs.anl.gov/~utke/AdjoinableMPI/AdjoinableMPIDox/UserGuide.html) exposes a related programming interface. Such support is useful when only the implementation is visible. It does not select the best distributed expression before lowering.

## A rule spanning the three levels

For a real scalar loss use $\langle F,Y\rangle=\operatorname{Re}\operatorname{tr}(F^\dagger Y)$. Consider a two-link product $Y_x=U_{x-e}U_x$ on a line in direction $e$, with cotangent $F_x$ at its owner. Using $\delta Y_x=\delta U_{x-e}U_x+U_{x-e}\delta U_x$ gives

$$
G_j=F_{j+e}U_{j+e}^\dagger+U_{j-e}^\dagger F_j.
$$

A compiler has at least two exact distributed choices for this same formula.

* **Gather at the link owner.** Retain the primal left halo. The right neighbour can send the individual $F_{j+e},U_{j+e}$ fields. The owner finishes the product. This can be attractive if those values are already needed by other consumers.
* **Accumulate at the product owner.** Form the first product on the right neighbour and return one contribution. The receiver adds it to its local term. If only the tangent force is needed, the right neighbour already has the central link from the primal halo. With a fixed left- or right-trivialization it can also apply the corresponding linear projection to its contribution. For SU(3), a generic tangent then needs eight real coordinates instead of two dense complex matrices of eighteen reals each. This compares uncompressed direct payloads for this dependency with no other consumers. It assumes matching basis, normalization and orientation. It is neither an execution time nor a bound for a whole trajectory.

More generally a fixed linear halo map $H$ from owned values to replicas gives the reverse accumulation $H^\dagger$. Repeated reads turn into sums at owners. Phases conjugate, permutations invert and a real-linear boundary requires the real adjoint. A fixed factorization $H=LR$ across a cut permits the transpose $R^\dagger L^\dagger$ through the same intermediate dimension. If $L$ or $R$ depends on a field being varied, include its derivative terms and the primal data they need. A nonlinear compression or a precision-changing cast has no automatic exact-transpose guarantee.

For an implicitly defined solve $Mx=b$ and cotangent $f$, solve $M^\dagger z=f$. The contribution is $\operatorname{Re}\,z^\dagger(\delta b-\delta M x)$. This differentiates the exact implicit solution when $M$ is invertible. It does not differentiate a prescribed finite sequence of iterations. Inexact primal and adjoint solves need an error argument. Differentiating the actual steps of a specified discrete evolution is a [different request](discrete-adjoint.md).

## Decision for MultiGPUQCD

Generate the primal and all required reverse or tangent consumers before picking fusion, halo shape, checkpointing or recomputation. Carry the group derivative convention, field version, support, owner, reductions and intermediate lifetimes through transformations. Distinguish local algebraic equalities from the rounding and reproducibility contract. A proposed saving can disappear if the raw matrices are needed elsewhere, the return message adds a dependency, or stored primals constrain the feasible group size. Compare the exposed time of a complete accepted computation before developing another kernel. Existing symbolic, compiler and manual routes can all be candidates under the same contract.
