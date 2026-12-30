# An exact reduced Fourier product for the staggered gap equation

[Review](README.md) · [Original matrix and conditions](pairing-kernel.md) · [Leading sector](pairing-positive.md) · [Eigenvalue bounds](pairing-bounds.md)

The calculation in [Yokota et al., Appendix A](https://arxiv.org/pdf/2302.11273v2#page=23) avoids storing a dense matrix. The following additional reduction concerns **arithmetic and communication**. It works separately for every sector $b$. Use just $b=0$ for the leading value under the [proved hypotheses](pairing-positive.md). Keep the required other sectors for spectral or condensate questions. These are derived algorithms without timing evidence for this problem.

## The non-convolution factor has three harmonics

Use $P,K,V,R,G,\bar p$ as in the [kernel derivation](pairing-kernel.md) and write $F_b=S_b Z$ with $Z(q)=\sum_d f_{b,d}(q) B_d$. The local step $Y=R F_b R^\dagger$ reduces to

$$ Y(q)=S_b\underbrace{R(q+\pi b)Z(q)R(q)^\dagger}_{\sum_d y_{b,d}(q)B_d}.$$

Indeed $R(q)S_b=S_b R(q+\pi b)$. All three factors after $S_b$ belong to the same 16-dimensional Clifford algebra. Four-dimensional spin matrices suffice for the product in any sector. The two propagators here agree before taking the adjoint for $b=0$. Using the same momentum for both irrespective of $b$ would generally be wrong.

The remaining spin action is diagonal in these coordinates,

$$\gamma_\nu B_{b,d}\gamma_\nu^T=\chi_\nu(b,d)B_{b,d},\qquad
\chi_\nu(b,d)=(-1)^{b_\nu+|d|-d_\nu}.$$

With $\mu_\nu=\mu\delta_{\nu4}$, the pair of staggered vertices contributes

$$|\cos(p_\nu+k_\nu/2-i\mu_\nu)|^2
=\sum_{s=-1}^{1} a_{\nu s}e^{is(2p_\nu+k_\nu)},\qquad
a_{\nu 0}=\tfrac12\cosh(2\mu_\nu),\quad a_{\nu,\pm1}=\tfrac14.$$

Setting the temporal constant to $1/2$ at nonzero chemical potential would change the operator. The cosine is the vertex of A.15 and Fig. 14. It also follows from expanding the opposite links in the action. The derivative of the inverse link at the identity supplies a second minus on the backward term, so the two first-order hops **add**. This convention matters if starting at the intermediate position-space formula A.13.

## A transform and a short stencil

Suppress the fixed $b$. Extend $y_d$ by the signed rule $y_d(q+\pi a)=(-1)^{a\cdot d}y_d(q)$. Use the unnormalized transforms

$$ \widehat y_d(r)=\sum_{q\in P}e^{-iq\cdot r}y_d(q),\qquad
 g(r)=\sum_{k\in K}G(k)e^{ik\cdot r}.$$

$g$ is real and periodic, with $G(0)=0$ imposed **before** transforming. The fermion transform is periodic in space and antiperiodic when $r_4$ is increased by $L_4$. Summing the 16 lift phases kills every $r$ except $r\equiv d\bmod 2$ componentwise. On this sublattice

$$\widehat y_d(2x+d)=16\sum_{q\in P_{\rm red}}e^{-2iq\cdot x}\,e^{-iq\cdot d}\,y_d(q).$$

This is one FFT on lengths $L_\nu/2$ per $d$, with phases for $d$, the representative origin and the temporal half-frequency. For $q=p+k$ the phase identity is

$$e^{-ip\cdot r}e^{is(2p_\nu+k_\nu)}
=e^{-iq\cdot(r-2s e_\nu)} e^{ik\cdot(r-s e_\nu)}.$$

It gives, for the output coefficients $z_d=(\mathcal M f)_{b,d}$,

$$\boxed{\displaystyle
\widehat z_d(r)=\frac{N_c+1}{V}
\sum_{\nu=1}^4\chi_\nu(b,d)\sum_{s=-1}^{1}a_{\nu s}
 g(r-s e_\nu)\widehat y_d(r-2s e_\nu).}$$

The shift in $g$ is **one** fine site. The shift in the fermion field is **two**, preserving $d$. At a temporal wrap only the latter picks up the antiperiodic sign. On a short axis two neighbor addresses may coincide, so both weighted terms and their wrap signs must be retained. Invert using $z_d(p)=V^{-1}\sum_{r\equiv d\ (2)} e^{ip\cdot r}\widehat z_d(r)$. The factor 16 in the forward expression and the $1/V$ in this inverse together give the normal reduced-grid normalization. The separate $1/V$ inside the boxed equation comes from the physical kernel.

For a fixed sector this takes two batches of 16 transforms of size $V/16$ and linear local work. Total arithmetic is $O(V\log V)$ for FFT-compatible factorizations, including the one-time construction of $g$. Storage scales as $O(V)$ including linear transform workspace. A direct loop over all momenta has quadratic pair count. No frequency truncation, interpolation or screening term entered the reduction.

## Which dimension to distribute?

* **Whole boxes or parameters.** At $8^3\times128$ the reduced box is $4^3\times64$. A single complex FP64 field for the leading sector has 65,536 entries, 1 MiB. The unreduced set of sectors takes 16 MiB per field. Live memory must also cover iterations in flight, coefficients, the gluon table, FFT workspace, buffers and any retained vectors. A sweep over masses or chemical potentials at fixed geometry can share $g$. Whole independent instances avoid iterative network transposes.
* **Component ownership.** Start with all $d$ of each local $q$ for the propagator step. Transpose to full reduced grids owned by component, do both transforms and the intervening stencil locally, then transpose back. If $P_r$ ranks split both $q$ and $d$ equally, $P_r$ divides 16 and the reduced volume, and each entry has $w$ bytes, total off-rank send payload over both transposes is $2wV(1-1/P_r)$ per application. This counts one send per transferred entry, excluding transport overhead and separate reductions. Replicating $g$ costs a full scalar table per rank. Uneven ownership requires summing bytes over actual owner changes.
* **Distributed grids.** Keep a reduced grid spread over multiple ranks if grids cannot fit or complete-grid parallelism is insufficient. Count transform redistributions for the selected decomposition. The middle step needs one layer along split reduced axes if the corresponding neighbors are remote. Halo traffic alone misses the transforms. Reductions for normalization, bounds and deflation depend on the eigensolver.

These options optimize different quantities. Choose with the remaining number of products, number of independent physical points, available memory and measured end-to-end costs including setup and final convergence. When all instances fit individually, spreading each across devices can still help a latency target, but has to beat the whole-instance schedule for the intended objective. The direct product remains a reference where it is affordable.

## Adjacent implementations and what transfers

[Wang et al., Phys. Rev. B 102, 134503, Eqs. 6 and 8 and Fig. 2](https://arxiv.org/pdf/2004.08591#page=4) use a momentum FFT in linearized Eliashberg iteration. For Nb at 19.7 K with $36^3$ electron and $9^3$ phonon grids, their roughly 20-fold gain for one convolution compares a sparse intermediate representation at $\Lambda=10^5$ with a 4096-frequency FFT. It concerns frequency representation under their interaction approximations. It supplies no speed ratio for the lattice product above.

[TRIQS/TPRF 3.3](https://triqs.github.io/tprf/3.3.x/cpp2rst_generated/triqs_tprf/eliashberg_product_fft.html) forms $G\Delta G^T(-k)$ locally and uses an interaction depending on transfer, separating the static part at zero imaginary time. The [driver](https://triqs.github.io/tprf/3.3.x/_modules/triqs_tprf/eliashberg.html) also exposes direct summation. Its [attractive Hubbard example](https://triqs.github.io/tprf/3.3.x/user_guide/Linearized%20Eliashberg%20equation%20on%20the%20attractive%20Hubbard%20model.html) obtains an eigenvalue near 0.99997 for a constant vertex. In the QCD kernel, dependence on the **sum** of external momenta survives alongside the transfer. The finite harmonics above account for it. Neither example establishes multi-GPU scaling for this operator.
