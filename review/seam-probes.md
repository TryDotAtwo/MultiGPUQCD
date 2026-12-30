# Temporary boundary conditions as a coarsening tool

[Review](README.md) · [Physical twist reuse](twist-projection.md) · [Periodic probes](hdcg-phases.md) · [Two-hop recovery](pv-phases.md) · [Orthogonal count](pv-orthogonal.md)

**A full radius-one box can be probed with a scaled unitary transform on every periodic grid, including those that are not three-colorable in each direction, if the temporary fine applications can change a seam phase.** The physical operator remains the target of the reconstruction. This enlarges the allowed information in each application. It therefore does not contradict the obstruction for probes of one fixed operator.

## The precise change of interface

The [standard block Fourier scheme, Eqs. 16–18](https://arxiv.org/pdf/2409.03904#page=12) sends block waves through one fine operator. Use a lifted displacement $\delta$ and $N$ coarse blocks per axis as in the [projection identity](twist-projection.md). For **any** real vector $q$, choose a block wave $e^{iq\cdot a}$ and insert a temporary forward boundary factor $e^{iN_\mu q_\mu}$ on each physical seam, its conjugate on reverse hops. These multiply any required baseline boundary signs. Remove the output phase at block $a$. The weight of the path to block $a'$ with $a+\delta=a'+Nw$ is

$$
e^{-iq\cdot a} e^{i(Nq)\cdot w}e^{iq\cdot a'}=e^{iq\cdot\delta}.
$$

This identity holds across the wrap. An equivalent implementation multiplies each fine hop that crosses **any** coarse block boundary by $e^{\pm iq_\mu}$, including the global wrap, and uses constant block sources. The signed number of crossings per axis telescopes to the lifted displacement, including paths leaving and reentering a block. No enlarged volume is needed.

The factors act on the path, including every constituent of a normal operator. They are temporary tags. A resulting probe field is not a propagator at the physical boundary angle. Decode first and evaluate the desired physical sum. Fix the transfer vectors across all probes. Rebuilding them separately at different twists would generally invalidate the common coefficient model.

## Consequences

* On $\delta_\mu\in[-r_\mu,r_\mu]$ take the product of the $(2r_\mu+1)$-point Fourier grids. Orthogonality follows separately in each coordinate. Writing $s=\prod_\mu(2r_\mu+1)$, the phase matrix obeys $F^\dagger F=sI$. Thus the inverse is $F^\dagger/s$ and its spectral condition number is one. For a full four-dimensional box with radius one, the cost is $81b$ fine input columns for $b$ basis vectors. Normwise projection noise is divided by nine in the Euclidean norm over these 81 samples, before accounting for roundoff in the projections and transform.
* When all $N_\mu\ge3$ this costs the same number of applications as ordinary square recovery of all 81 entries. Only axes with $3\nmid N_\mu$ require a nontrivial extra seam phase. For $k$ such axes there are $3^k$ distinct seam assignments. Grouping equal seams allows common link storage, but can reduce simultaneous batch size.
* With shorter axes and one fixed boundary condition there can be fewer than 81 distinct **periodic** neighbors. Extracting the full lifted stencil then buys the option of changing the twist later. If that option has no value, [the rank of the actual targets](twist-projection.md) can favor a smaller solve.
* For 33 two-hop labels the third-root transform restricted to those labels is no longer unitary. But the parity-modulated angles $q_\mu(u)=(2\pi/3)u_\mu+\pi w(u)$ give [condition number three](pv-phases.md) on **every** grid with the temporary seam factors. Here $w(u)$ counts nonzero coordinates of the probe label. Ignoring seam corrections would require each physical extent in blocks to be a multiple of six.
* For a holey stencil one can take a complete Fourier box and retain the desired coefficients, or select independent rows of the restricted matrix. A square subset can be much worse conditioned. Never replace an omitted coupling by a zero solely because the restricted transform is invertible.

## Cost on several devices

The change is local arithmetic if the directed hopping kernel already exposes which boundary each lane crosses. Only the **global** seam changes in the wave version. A rank boundary in the interior of the torus is not a global seam. The packet size and communication graph can stay unchanged. For split grids the physical coordinates of the subcommunicator determine the wrap. The fine field can be nonuniform and the same decoded formula applies on every block.

[Grid's Wilson implementation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/WilsonImpl.h#L136-L165) stores the two directed boundary phases at gauge import. The [5D import](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/WilsonFermion5DImplementation.h#L144-L175) also constructs the parity stores. [The coarsening loop](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1039-L1071) currently multiplies a basis by a wave and calls the supplied operator. Reimporting all links per probe could dominate a short application. Candidate implementations include per-batch boundary masks and a fused phase on the affected received half-spinors. For a locally wrapped axis there may be no received buffer, so a local contribution still needs the phase. A projection validation must compare against the operator at the **requested** gauge and angle with its normal numerical contract.

For the full box the direct tensor inverse takes $s\sum_\mu(2r_\mu+1)$ scalar multiply-add terms per coefficient array by four successive one-axis transforms, versus $s^2$ for a dense inverse contraction. At radius one this is 972 versus 6561 terms per block and basis pair. Dense accumulation can stream one projection at a time. A staged transform may keep many more projections live. These are arithmetic counts and a storage trade-off. They omit fine applications, synchronization, data motion, setup and the accuracy of the resulting solve. If the existing periodic probes already satisfy the target with the same precision and storage, an improvement in the conditioning alone may be of no practical value.
