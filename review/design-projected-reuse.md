# Can a saved LapH column replace a reverse solve?

[Adaptive query bound](design-observable-bound.md) · [Source and projection paths](distillation-code.md) · [Reported scattering scopes](scaling-units.md)

A source archive can support the opposite orientation of a projected request. The rule depends on the convention implemented at both ends. There is also a large difference between reconstructing a requested block, avoiding an inversion, and avoiding a whole projection batch.

## Which matrix reaches the file?

Use $V_t$ for the spin-extended orthonormal LapH basis and $X_{ts}=V_t^\dagger D^{-1}V_s$ for the mathematical block, with time embeddings understood. Compare [the original distillation definition, Eq. 13](https://arxiv.org/pdf/0905.2160#page=4) with these two pinned implementations. The revisions describe compatible operations under the conventions below. The exact linked build used in a published run is not identified by this comparison.

1. QUDA-LapH [selects the spin basis](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L257-L269) and [makes the source](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L1020-L1086) with a sign flip on spin indices 3 and 4 in one-based numbering. In this basis write $G=\gamma_4=\mathrm{diag}(1,1,-1,-1)$ extended over modes. This is a **right** multiplication of the projected inverse.
2. [The batch loop](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L734-L778) groups source modes at fixed time and spin. The last-iteration flush lies outside the branch that builds a new source. A skipped final key can therefore still flush earlier work. [Accepted indices](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L782-L820) are compacted before projection. The accepted list, rather than a nominal batch ordinal, identifies columns.
3. The QUDA [colour product](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/evec_project.cuh#L73-L94) takes the one-spin eigenfield first and the solution second. Under the ordinary conjugate-first inner product this is $V_t^\dagger$ on the left. The [host assembly](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L6585-L6622) sums the global time array.
4. The application obtains [a scale and time range](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L697-L705) and [writes scaled coefficients](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L828-L841). At the write interface, with a common nonzero scale $c$, the resulting block is $P_{ts}=cX_{ts}G_s$. Any subsequent reader conversion must be accounted for separately.

## Transport the identity through storage

Assume $D^\dagger=JDJ$ with Hermitian involution $J$ preserving each time subspace and $JV_t=V_tJ_t$. For the usual spin-independent projection and $\gamma_5$-Hermitian operator this is immediate. Then $X_{ts}=J_t X_{st}^\dagger J_s$. Substituting $X_{st}=P_{st}G_t/c$ gives

$$
P_{ts}=\frac{c}{\overline c}J_tG_t P_{st}^\dagger J_sG_s .
$$

The same ordering of $J$ and $G$ appears on **both** sides. Swapping them on just one side changes the sign when the two anticommute. Real common rescaling drops out. The two products are unitary, so for compatible conventions the absolute Frobenius error of the reverse block equals that of the available block. This preserves a block error bound. It does not certify the true residual of an uncomputed full reverse solution.

If the bases have changed to $V'_u=V_u U_u$ within the same subspaces, first undo the storage convention, then transform $X'_{ts}=U_t^\dagger X_{ts} U_s$ and reapply the new convention. An origin phase rule alone cannot align a degenerate eigenspace. If an eigenvalue cutoff changes the spanned subspace, the missing components cannot in general be reconstructed. A flavor-exchanging adjoint requires the partner inverse. If the reader requests unprojected fields, the orthogonal complement is absent.

## Where the saving becomes discontinuous

For one fixed source spin and time take $k$ missing mode columns after checking compatible records, application batch width $b$ and outer solution tile width $p$, both positive. In the absence of failures, write $k=qb+r$, $0\le r<b$. The source path emits $q+[r>0]$ inversion calls. The linked QUDA projection traverses the complete eigenfield list

$$
q\lceil b/p\rceil+\lceil r/p\rceil
$$

times. With $e$ modes, $T$ times and four spins, its assembled reduction payload over these calls is $4Tek$ complex numbers before network protocol overhead. The formula is per spin/time group. With partial failures the projection term instead sums ceilings over accepted batch sizes. These are structural counts, not a latency model.

Consequently removing a column always reduces the projected data in this model but can leave both call counts unchanged. Deleting an entire source group can remove setup and repeated eigenfield loads. Conversely a reverse block used for one sink can save **no** inversion if another consumer still needs that column at an uncovered sink. The existing skip check calls for all sink times and spins. A downstream archive reader alone cannot redirect the upstream work.

**Design consequence.** Keep mathematical demand, stored coefficient convention, available subspaces and physical execution groups distinct. Preserve exact source labels, basis transformations, action and boundary identity, scale, error evidence and which consumers still need complete fields. Compare the existing full archive with reverse reuse and direct computation of only missing groups under the same obligations. A future discriminating observation is the change in actual emitted batches, projection traffic and elapsed time including reconstruction when the consumer union changes. The published [large allocation result](https://arxiv.org/pdf/2510.26313#page=5) supplies no timing for this substitution.
