# Tracking after checkerboarding

[Review index](README.md) · [Refresh timings](quda-tracking.md) · [Block residuals](block-metric.md) · [Wilson MG](wilson-multigrid.md)

**Result derived here.** Even exact full-field orthonormality is insufficient for a particular projected Rayleigh–Ritz and absorption procedure in [QUDA PR 1627](https://github.com/lattice/quda/pull/1627). There is a periodic free Wilson example in which the procedure accepts a redundant direction in exact arithmetic. This tests an algebraic interface, without claiming that the published gauge field or the setup solver produced this basis. A second issue concerns the extension back to both parities.

## Identify the inner product after restriction

The intended invariant is an [orthonormal ordered pool](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/include/eigen_tracker.h#L22-L34). The setup can [orthonormalize whole vectors](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/multigrid.cpp#L1419-L1431). The HMC seed path [copies even components](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/hmc.cpp#L157-L177), then [initializes and compresses](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_tracking_state.cpp#L144-L156). Let $B^\dagger B=I$, let $E$ extract even sites, $W=EB$, and write $A=\widehat M^\dagger\widehat M$ for the even Schur normal operator. The restricted Gram matrix $G=W^\dagger W$ satisfies $0\preceq G\preceq I$. Even its rank can drop.

The stationary values of the Rayleigh quotient on the range are obtained from

$$
 H c = \lambda Gc,\qquad H=W^\dagger A W,
$$

after removing the kernel of $G$. This follows by substituting $x=Wc$ in $x^\dagger A x/x^\dagger x$. [Initialization and compression](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_tracker.cpp#L31-L79) instead solve an ordinary Hermitian problem for $H$ via the images $\widehat M W$. The code then [rotates and normalizes each column](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_tracker.cpp#L96-L122). Distinct norms are corrected, mutual overlaps need not vanish. A unitary $U$ diagonalizing $H$ also diagonalizes $G$ only under additional conditions. If $[H,G]\ne0$ no such simultaneous diagonalization exists.

## A redundant vector can pass all projection attempts

On a periodic, even, four-dimensional lattice with identity links, use fixed colour and spin and the normalized even components of plane waves with momenta $0$ and $(\pi,\pi,0,0)$. They are orthogonal on the even sublattice. Each direction contributes $2\cos p_\mu$ to the hopping symbol here because all sines vanish. The [Wilson Schur operator](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/dirac_wilson.cpp#L114-L127) is $I-\kappa^2 D_{eo}D_{oe}$. For $\kappa^2=1/96$ the two hopping products are 64 and 0, so $A$ on this plane is $\operatorname{diag}(1/9,1)$.

Take two even columns in these coordinates,

$$
 W=\tfrac12\begin{pmatrix}1&1\\0&1\end{pmatrix},
 \qquad 4G=\begin{pmatrix}1&1\\1&2\end{pmatrix},
 \qquad 36H=\begin{pmatrix}1&1\\1&10\end{pmatrix}.
$$

The odd components can have Gram $I-G$ because it is positive definite. Thus the original two columns can be exactly orthonormal on the full lattice. The construction embeds in a larger pool by adjoining orthogonal modes in independent colour or spin sectors with distinct projected values away from this pair. Scaling their even parts and completing them on odd sites is sufficient.

Take the two-column case with capacity at least three. In the eigenbasis of $36H$, the off-diagonal magnitude of $4G$ is $8/\sqrt{85}$. Indeed the eigenvalue gap is $\sqrt{85}$, and the commutator of the displayed real matrices has off-diagonal magnitude 8, preserved by a real orthogonal change of basis. Since $\det(4G)=1$, the product of the rotated diagonal entries is $1+64/85$. After normalizing both rotated columns, their overlap magnitude is therefore

$$
 \eta=\frac{8}{\sqrt{149}}.
$$

Call the resulting matrix $Q$. On its two-dimensional range $QQ^\dagger$ has eigenvalues $1\pm\eta$. Every [block projection attempt](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_tracker.cpp#L141-L189) implements $v\gets(I-QQ^\dagger)v$. For **any** unit $v$ already in this plane the residual norm after $j$ attempts is $\eta^j$. There are at most four attempts and the rejection test is norm below 0.1. Even the smallest possible norm here is

$$
 \eta^4=\frac{4096}{22201}>0.1.
$$

Thus the procedure appends a normalized in-span vector. These constants describe the inspected implementation. They are unnecessary for the exact algebraic criterion. Three columns spanning two dimensions give a singular projected normal matrix, so the [next ordinary eigensolve](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_tracker.cpp#L221-L261) can order a spurious zero first although $A$ on this plane has minimum eigenvalue $1/9$. In contrast, a true orthogonal projection would have annihilated the candidate on the first attempt. The implication concerns the preconditioner construction. It does not imply any particular error in a converged outer solve.

A stable independent basis of $W$ before solving the small problem, or a rank-aware generalized solve followed by orthonormalization within the actual span, addresses the issue. In floating point an admissible rank decision needs the accuracy of the incoming vectors, the conditioning and the required downstream residual. In a distributed implementation the Gram of the restricted fields can share a reduction with the image Gram if available at that stage. Forming a Gram squares the condition number, so a rank-revealing QR route remains relevant. Local block orthogonalization when [building transfer](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/transfer.cpp#L152-L172) occurs too late to certify the earlier global selection.

## Which odd extension is being supplied?

For ordinary Wilson units with [$M=I-\kappa D$](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/dirac_wilson.cpp#L21-L57), lifting $x_e$ so the odd homogeneous equation holds gives $x_o=+\kappa D_{oe}x_e$, consistent with [reconstruction](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/dirac_wilson.cpp#L158-L167) at zero odd source. [Pool-to-MG seeding](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/interface_quda.cpp#L5505-L5521) uses the opposite sign. With $a=\kappa D_{oe}x_e$, the two full images are

$$
 M\binom{x_e}{a}=\binom{\widehat M x_e}{0},\qquad
 M\binom{x_e}{-a}=\binom{(I+\kappa^2 D_{eo}D_{oe})x_e}{-2a}.
$$

For the periodic constant mode at $\kappa=1/8$, the former is null and the latter is the alternating eigenmode of eigenvalue two. Arbitrarily close nonsingular examples follow by approaching this $\kappa$ from below. The seed is free to be a heuristic and subsequent relaxation can change it. This calculation rules out interpreting the raw assignment as exact near-null reconstruction. Clover and twisted diagonal blocks require their own odd equation and preconditioning convention.

## What can a pool rotation predict?

[Before a trajectory](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_tracking_state.cpp#L242-L258) a [Hermitian-generator forecast](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_forecast.cpp#L86-L127) rotates **the entire pool** and its image. This cannot change its span. If the basis is orthonormal, absorption projects exactly, the accepted additional directions are fixed and the next full projected solve has a gap at the selection boundary, a unitary change $Q\to QR$ preserves $QQ^\dagger$ and conjugates the small matrix by $R$. It therefore leaves the selected physical Ritz subspace unchanged, even with the appended directions by using $\operatorname{diag}(R,I)$. The [driver selects after re-diagonalization](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/interface_quda.cpp#L5474-L5499). Pool enrichment can add a missing direction. Pure rotation cannot. Effects through rounding, stopping tests on individual coefficients, unresolved ties, individual-vector smoothing or another consumer of a prefix require separate evidence.

Two details matter for an ablation. [Changing pool size clears history](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_forecast.cpp#L26-L40). At sizes 25, 27, 29 on consecutive updates the extrapolator cannot accumulate a three-point history. And order zero [means constant](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/tests/utils/command_line_params.cpp#L1328-L1329) and reuses the last generator if present, despite the [wiki description](https://github.com/lattice/quda/wiki/Eigenspace-Tracking) of a disabled forecast. There is even a degeneracy in [recovering the generator](https://github.com/lattice/quda/blob/f479433a1d63ce2e2dd2857dfe0f5ee8d87af5ed/lib/eigen_forecast.cpp#L42-L74). For the unitary swap of two basis vectors the sine part vanishes. Choosing the coordinate basis in that degenerate eigenspace gives projected diagonal entries zero and undefined phases, while the swap has eigenvalues $+1,-1$. Conditioning a basis forecast on phase conventions, near-degenerate clusters and a common frame is essential if a future consumer actually uses the rotated directions.
