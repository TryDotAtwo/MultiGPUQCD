# When can a Fourier momentum refresh be Metropolized?

[Review](README.md) · [MPI branches in Qlat](qlat-refresh.md) · [Other transformed trajectories](field-transformed-hmc.md)

[Qlat's documentation](https://lattice01.phys.uconn.edu/members/luchang/links/Qlattice-docs/qlat/qlat_cgfhmc.html) and the [source caveat](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L85-L112) distinguish a Gaussian-preserving step from an exact composite trajectory. The documentation reports a forward/backward residual on $2^4$ with eight steps of order $10^{-15}$ without the gauge fixing and $10^{-1}$ with it. This compares representatives. It does not by itself test invariance of the gauge-orbit measure.

Here are sufficient conditions, an obstruction to one possible justification of the existing code, and a construction that avoids it. They use exact arithmetic, Haar measure on links, the flat measure on left-trivialized Lie algebra momenta, and a fresh full momentum at the beginning of each trajectory. Numerical group projection, solver errors and MPI behavior are separate questions.

## A conditional refresh has the needed symmetry

In whitened real coordinates let $K(p)=\|p\|^2/2$. At **unchanged** links $U$ choose any real orthogonal basis $B_U$ determined solely by $U$ and the current external protocol. It can combine a site-dependent adjoint rotation with a real Fourier basis. Match the two real coordinates of each conjugate pair for an even scalar multiplier. Set

$$
 p'=B_U^T\big(A B_U p+C\xi\big),\quad
 A=\operatorname{diag}\sqrt{1-c_j^2},\quad C=\operatorname{diag}c_j,
 \qquad \xi\sim N(0,I).
$$

At equilibrium the pair $(B_U p,B_U p')$ is jointly Gaussian with identity diagonal covariance blocks and equal off-diagonal blocks $A$. It is exchangeable and invariant under simultaneous sign reversal. Thus for the kernel $R_U$,

$$
 e^{-K(p)}\,dp\,R_U(p,dp')=e^{-K(p')}\,dp'\,R_U(-p',d(-p)).
$$

This measure identity also covers deterministic frozen coordinates. No density with respect to full-dimensional Lebesgue measure is required. The derivative of $B_U$ with respect to $U$ never enters, since this is a conditional Markov update at fixed $U$.

Between updates use reversible, volume-preserving MD steps. Pair a forward path with its momentum-reversed path and **the reversed sequence of interior refresh kernels**. With equal protocol probabilities, the accepted path ratio is

$$
 \exp\!\left[-(H_f-H_i)+\sum_j(K_j^+-K_j^-)\right].
$$

For each kernel reverse over forward contributes $e^{K_j^+-K_j^-}$. This is a specialization of [Nilmeier et al., Eqs. (6)–(8)](https://arxiv.org/pdf/1105.2278#page=3). Accept with the minimum of one and this ratio, retaining the initial links on rejection. A terminal refresh followed by momentum disposal cancels from the ratio and can be integrated out. The interior sequence must be paired, for example by a palindrome or by drawing one of the two directions with equal probability. [A deterministic asymmetric schedule needs its own argument](refresh-order.md).

## Following the frame through the code

Qlat [finishes a symmetric step, then replaces both $U$ and $p$ with gauge transforms and mixes $p$ in that new frame](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L1156-L1205). It [draws an initial Gaussian and retains the transformed links if accepted](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L1354-L1391). For uniform, time-independent $c$, the adjoint rotations commute with the scalar retention and the isotropic noise law. Provided the MD map is gauge-equivariant and the rotations are exact, one may pull all gauge transformations through the path in law. Link observables constant on gauge orbits then have the same transition as without fixing. The resulting link representatives need not have a Haar distribution along each orbit.

For a nonconstant multiplier, one sufficient replacement for this argument would be a frame unique on every orbit up to transformations commuting with the multipliers. A global color rotation suffices. A small Landau divergence does **not** guarantee that property.

Take an even periodic extent and $g(x)=\operatorname{diag}((-1)^{x_1},(-1)^{x_1},1)$ in SU(3). Let $U=I$ and $V_\mu(x)=g(x)g(x+\hat\mu)^\dagger$. The links in each direction are constant. Both fields have zero gradient by [Eqs. (2)–(5) of the Landau implementation](https://lattice01.phys.uconn.edu/members/luchang/links/Qlattice-docs/qlat/qlat_gauge_fixing.html). Starting at either, a gradient sweep is the identity even though the two representatives have different functional values.

Start both momenta at zero and refresh only $(\pi,0,0,0)$. On the $U$ representative the mean over sites of the refreshed momentum in a fixed direction vanishes exactly. On $V$, rotate back to identity links. The adjoint action multiplies color generators connecting color 3 to 1 or 2 by $(-1)^{x_1}$. On those components the refreshed Nyquist wave becomes constant, so the expected squared norm of the spatial and temporal average is positive. This test is independent of which return to identity is used, since two returns differ only by global conjugation. The two joint states started on the same orbit and their refreshed orbit laws differ.

This disproves representative independence on the full domain. It neither proves a nonzero equilibrium bias of a particular implementation nor measures how often a given chain visits ambiguous regions. A stationary saddle at exactly flat plaquettes need not be reached from typical starts.

## A constructive alternative

Compute a Landau transformation from the current $U$, use it to rotate **only the working momentum**, apply the Fourier mixture, rotate the result back and continue from the original links. This realizes $B_U$ above. The fixing may stop early and need not find a unique or optimal gauge. It must deliver a well-defined orthogonal transformation at the same links in both directions, or be averaged over the same conditional distribution. A hidden warm start depending on incoming momentum or trajectory history needs a separate balance argument. With fixed links even a random mixture of reversible refreshes is reversible when its weights depend only on those links.

This variant pays for a return adjoint rotation and may lose the inexpensive near-fixed start of the next gauge iteration. It avoids assigning a Jacobian to an information-losing projection. Choosing a cheaper frame, keeping an effective warm start, preserving the joint target and actually reducing autocorrelation per wall time are four distinct questions. No efficiency gain is inferred from the proof.
