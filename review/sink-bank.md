# Eliminating a bank of smeared sink fields

[Heavy-quark evolution and source identity](heavy-evolution.md) · [Plan generation](plan-generation.md) · [Contraction order](contraction-planning.md) · [Library design](library.md)

**Decision.** If every consumer reduces a smeared propagator against known fields, compare contracting *before* applying the bank of sink kernels. This can remove a whole family of spatial intermediates, including their distributed transforms. A request for the fields themselves is different. The following is an algebraic scheduling proposal based on the public source, with no new benchmark.

## Start with an actual consumer

FASTNRQCD at 81eb3fb has [a source-width loop](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/app/propgen_rewrite.F90#L381-396) followed by [a second width loop](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/app/propgen_rewrite.F90#L614-712). For each pair it applies Gaussian or radially excited sink smearing to each of two types of propagated field, then calls scalar and vector contractions. With $m$ widths this part contains $4m^2$ spatial smearings of histories. The [small input](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/parameters.in#L1-6) has $m=2$ and eight walls at eight times, whereas the [other template](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/run/multiRun/fortTemplate_Gen2L/parameters.in#L1-5) has $m=1$. Neither illustrates the nontrivial wall spacing in the [source selection example](heavy-evolution.md). The small cases need not repay a new transform strategy.

Read a scalar component in [the scalar contraction](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/src/cfuns.F90#L30-67). On a time slice, after all prescribed source and momentum operations, it sums real parts of inner products

$$Y_{ij}=\langle a,K_j b_i\rangle.$$

Here $a$ is a reference field, $b_i$ is a field evolved from a particular source, and $K_j$ acts at the sink. The component sums can include signs. The equality

$$Y_{ij}=\langle K_j^\dagger a,b_i\rangle$$

removes the dependence of the *smearing* on $i$. For this family of scalar products one can trade $4m^2$ applications for $2m$ transformed reference fields, followed by dense inner products. A second channel with the same reference and a different spin contraction can reuse that work. If other consumers still need the uncontracted result, recompute the saving on the combined graph.

In [the axial-vector singlet terms](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/src/cfuns.F90#L101-129), let $D$ denote the [centered spatial difference](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/src/cfuns.F90#L185-195). For inverse, periodic shifts, $D^\dagger=-D$. Thus for a fully summed real pairing,

$$\operatorname{Re}\bigl(\langle h,Dv\rangle-\langle v,Dh\rangle\bigr)=2\operatorname{Re}\langle h,Dv\rangle.$$

One derivative may be moved to the common reference. For inserted spin matrices take their adjoints too. For a spatial weight left inside the sum the adjoint acts on the weight. A dropped boundary term or moving through a noncommuting link would invalidate this simplification.

## A transform shared by all channels

Suppose $K_j=F^\dagger\operatorname{diag}(k_j)F$ with a common unitary spatial transform. After folding spin, sign and allowed derivatives into the reference or transformed contraction, form

$$
B_i(q)=\sum_\alpha\overline{(Fa)_\alpha(q)}(Fb_i)_\alpha(q),\qquad
Y_{ij}=\sum_q k_j(q)B_i(q).
$$

Apply any requested real projection at the end. This converts a bank of spatial field calls into a product of a kernel matrix with channel spectra. With $I$ different right fields and $J$ sink filters on one reference, an implementation using separate FFT convolutions and caching the $I$ forward transforms would still produce $IJ$ inverse transforms. The displayed contraction needs **none** of these inverse transforms. It needs a forward transform of the reference if unavailable. A one-dimensional or small-lattice direct application can still win.

For a distributed transform, leave the spectra in the *final* distributed order. Each owner accumulates its columns of the product. Reduce the $I J$ scalar results, once per requested channel and time or in batches. Count normalization, transposes, staging, reductions and peak workspace. If a packed spectrum was going to be gathered for another purpose, this schedule's incremental gain falls. For repeated eigenvalue signatures $(k_1(q),\ldots,k_J(q))$ one can first sum $B$ by signature without assuming a symmetric gauge configuration. One must include every factor that varies within a group.

## Evaluate a continuum of widths from shell sums

For this code the [Gaussian matrices](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/src/sources.f90#L270-341) are circulant, with first column on an axis of length $L$ proportional to $e^{-w r^2}+e^{-w(L-r)^2}$ at integer $0\le r<L$. This prescription includes both images even at zero and at a midpoint tie. Keep it as written. It differs from a minimum-distance Gaussian or an infinite periodization. The [excited implementation](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/src/sources.f90#L100-189) uses the same first columns plus second moments.

For displacement $r$ choose in each direction either $r_d$ or $L_d-r_d$ and let $q$ be the sum of their squares. Count choices with multiplicity. In real arithmetic the two three-dimensional kernels are

$$
G_w(r)=c(w)\sum_{\rm choices} e^{-w q},\qquad
E_w(r)=\frac{c(w)}{\sqrt6}\sum_{\rm choices}(4wq-3)e^{-wq}
=-\frac{4w}{\sqrt6}\partial_w G_w(r),\qquad c(w)=(2w/\pi)^{3/4}.
$$

To verify this, expand the product of the three axial sums. In the excited path take one second-moment column in turn along each of the three axes and subtract $3/\sqrt6$ times the base product. Differentiating also has to act on $c(w)$. The contribution at the origin from the second images must survive.

For fixed $a,b_i$ form once the cross-correlation $R_i(r)=\sum_{y,\alpha}\overline{a_\alpha(y+r)}\,b_{i,\alpha}(y)$. Let $S_{i,q}$ sum $R_i(r)$ over all pairs of displacement and image choice giving $q$. Then the Gaussian contraction at **any** width is

$$Y_i(w)=c(w)\sum_{q=0}^{\sum_d L_d^2} S_{i,q}\, e^{-wq}.$$

The excited contraction follows from the same data by the derivative above. One can form $R_i$ by an FFT correlation and reduce shell sums in the layout that owns each displacement. With $L=32$ in three directions, at most 3,073 complex coefficients replace 32,768 displacements per reference and field. Empty shells can be skipped. This is attractive for deferred analysis or a large filter family. When only a few widths are requested, reducing final scalar products directly in frequency space is likely cheaper. The shell route pays for an additional transform and a larger reduction. If changing the width also changes the **evolved source**, the stored response only answers the sink part. No commutation through a gauge-dependent evolution has been used.

A consequence is an exact representation choice for the *width axis*. For $Q$ distinct retained exponents and $m$ distinct positive widths, the matrix mapping unconstrained shell coefficients to all $m$ Gaussian values and $m$ excited values has rank $\min(Q,2m)$. The two rows at each width are an invertible recombination of evaluation and first derivative of the exponential sum there. A nonzero linear combination of $k$ distinct real exponentials has at most $k-1$ real zeros counted with multiplicity. Divide by the first exponential, differentiate and apply Rolle's theorem inductively. For complex coefficients take a nonzero real component after a constant rotation. Select $\min(Q,2m)$ columns and use the double-zero conditions to prove independence. Actual shell correlations can obey additional constraints. Close widths can also give very poor conditioning. Treat a numerical rank reduction as an approximation with an output error, not an exact deletion.

## What prior work establishes

* [Early NRQCD spectroscopy, Eqs. 16–17](https://arxiv.org/pdf/hep-lat/9406017) explicitly uses Fourier convolution and builds matrices over choices of source and sink. [HPQCD, Eq. 5](https://arxiv.org/pdf/1408.5768#page=5) writes the smeared two-point function with a delta reference and separate source and sink profiles. FFT smearing and its use in a matrix of correlators are established precedents.
* [Free-form smearing, §II](https://arxiv.org/pdf/1505.04410#page=3) distinguishes convolution after gauge fixing from gauge-invariant smearing with transport. Link paths depend on endpoints separately. A fast ordinary convolution needs a demonstrated symmetry of the **actual** map. A spatially varying construction may still allow the adjoint reordering at the beginning.
* In another application, [Nemura on hyperonic forces, §§4–6](https://arxiv.org/pdf/1604.07983#page=4) compares spatial and temporal partitioning and finds no clear general FFT advantage for GPU over CPU in that setup. [The effective blocks](https://arxiv.org/pdf/1604.08346#page=3) change the products before transforming. These studies motivate counting transfers and the whole graph.

The planner should identify the consumer, compute the spectrum or the adjoint action only where it pays, and preserve the exact discrete kernel. The example's fixed scratch extents in [the source constructor](https://gitlab.com/fastsum/NRQCD/-/blob/81eb3fb1da26e0766029a436a9615af2b416065c/src/sources.f90#L90-106) are implementation limits, not limits on the physics. All equivalences here concern exact arithmetic. They do not preserve floating-point ordering automatically. This analysis neither times the alternatives nor claims first use of a transform.
