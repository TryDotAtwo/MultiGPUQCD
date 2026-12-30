# A short dual stencil for the Wilson gap matrix

[Review](README.md) · [Wilson channel and temporal grid](pairing-wilson.md) · [Staggered transform](pairing-fft.md) · [Face-rank reasoning](halo-rank.md)

The positive representation of [Yokota et al., A.25 and Fig. 15](https://arxiv.org/pdf/2302.11273v2#page=24) also separates the Wilson product into local operations and two batches of transforms. This is a derivation for the finite linearized kernel. It requires neither a positive trial nor a particular flavor count. The correct flavor restriction [still matters](pairing-wilson.md).

## Four terms per direction

Let $r$ denote the Wilson parameter and $x$ the dual site. Set $Y(q)=R(-q)F(q)R(-q)^\dagger$ and $D_{\nu\sigma}=\gamma_\nu-\sigma r I$ for $\sigma=\pm1$. With the vertex angle $t_\nu=-(p_\nu+q_\nu)/2-i\mu_\nu$,

$$V_\nu=\tfrac12\sum_{\sigma=\pm1}D_{\nu\sigma}e^{i\sigma t_\nu}.$$

In $V_\nu Y V_\nu^\dagger$, labels $\sigma,\tau$ give the factor $e^{(\sigma+\tau)\mu_\nu}e^{is(p_\nu+q_\nu)}$ with $s=(\tau-\sigma)/2$. Use $\widehat Y(x)=\sum_{q\in P}e^{-iq\cdot x}Y(q)$ and $g(x)=\sum_{k\in K}G(k)e^{ik\cdot x}$, with the zero gluon mode removed. Here $P$ is the full chosen fermion grid, $K$ the unshifted periodic grid. The [phase identity](pairing-fft.md) with $k=q-p$ gives

$$\widehat{\mathcal W F}(x)=\frac{N_c+1}{4V}
\sum_{\nu,\sigma,\tau}
 e^{(\sigma+\tau)\mu_\nu}
 g(x-s e_\nu)
 D_{\nu\sigma}\widehat Y(x-2s e_\nu)D_{\nu\tau}.$$

The inverse transform has factor $1/V$. No staggered aliases occur. Each of the 16 complex spin entries requires a full-grid transform in each direction of the transform pair. The two $\sigma=\tau$ terms are local at $x$ with opposite temporal weights $e^{\pm2\mu}$ in the time direction. For $\sigma=-\tau$ the exponential is exactly one. These terms need neighbors at displacements $\pm2e_\nu$ with a scalar sampled halfway. Temporal wrapping of $\widehat Y$ uses the chosen fermion boundary sign. The intermediate coordinates of $g$ are periodic. Coincident addresses on short axes may have distinct matrices or wrap factors.

## Spin rank across a cut

For $r=1$ take $Q_{\nu,\pm}$ with two orthonormal columns spanning the $\pm1$ eigenspaces of $\gamma_\nu$. Then $D_{\nu\sigma}=-2\sigma Q_{\nu,-\sigma}Q_{\nu,-\sigma}^\dagger$. A remote contribution with $\tau=-\sigma$ needs only

$$Q_{\nu,-\sigma}^\dagger\,\widehat Y(x-2s e_\nu)\,Q_{\nu,-\tau},$$

a $2\times2$ complex matrix. Its two embeddings and scalar factors are known at the receiver. The complex-linear rank for an independent unrestricted spin input on this edge with nonzero weight is exactly four, since the map onto that block is surjective and the embedding injective. The same rank holds with swapped projectors for $r=-1$. For $r^2\ne1$ both factors have full rank and this individual map has rank 16. These counts address the middle step only. The exchange condition, common sources, multiple directions, known zeros of $g$ and already available data can change the combined information across an actual cut.

For example, on an ordinary split face with local depth at least two, distinct remote layers, area $A$ in dual sites and no other reuse, sending two projected layers at $r=1$ costs $8A$ complex entries per directed face. Sending both full layers costs $32A$. One cannot multiply this ratio into a claimed end-to-end speedup. In particular, Fourier redistribution can dominate either choice.

## Alternative placement without the stencil halo

With even lengths the offset by two leaves every bit of $x\bmod 2$ unchanged. For each parity $d$, a reduced transform follows from grouping the full grid into aliases,

$$\widehat Y(2u+d)=\sum_{q\in P_{\rm red}}e^{-2iq\cdot u}e^{-iq\cdot d}
\sum_{a\in\{0,1\}^4}(-1)^{a\cdot d}Y(q+\pi a).$$

The inner transform is a sign transform over 16 matrices. In contrast to the staggered lift, these **are independent input momenta**. All 16 parities are needed. One can co-own the aliases at each reduced $q$, transform their labels locally, transpose to owners of complete dual parity grids including all spin entries, do the reduced FFTs and stencil there, then return to the original owners and undo the phases and sign transform. The inverse sign transform carries $1/16$. Keeping only one parity here loses physical modes.

Under balanced ownership on $P_r$ ranks dividing both 16 and $V/16$, the two ownership transposes send $2(16V)(1-1/P_r)$ complex entries in total, counting off-rank sends once. This trades a fixed redistribution for the distributed FFTs and stencil halo of another layout. Whole-instance ownership can avoid both for sufficiently small independent problems. Report FFT workspace, scalar replication, collective traffic for the eigensolver and the number of iterations for the **requested** flavor sector. No measured timing for these options has been established here.
