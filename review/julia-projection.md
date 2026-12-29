# Projected overlap in JuliaQCD • the cost and the meaning of a dot product

The question is whether one can batch the global dot products in a projected overlap multiply. There are two different mathematical maps for accepted inputs. A small example separates them even with exact eigenpairs and no errors in solving the shifted systems. This is a source analysis and derivation for the linked revision. The size of the effect on production measurements is unknown.

## Which map reaches the communicator?

Use $J=\gamma_5$, $H=JW$ with the normalized Wilson operator, $\rho=-M$, and $E=H R(H^2)$ with a real rational function. For this argument hold the rational operator fixed and solve for every pole exactly. Denote the supplied vectors by the columns of $U$, $G=U^\dagger U$, $P=I-UU^\dagger$ and $S=\operatorname{diag}(\operatorname{sign}\lambda_i)$. The intended Hermitian sign approximation in the [source comment and input loop](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L327-L346) is

$$ F_0=P E P+U S U^\dagger. $$

This expression remains Hermitian when $P$ ceases to be idempotent. The input amplitudes $a=U^\dagger x$ use the original vector throughout. The [output loop](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L349-L382) starts from $w=EPx$ and for each column adds $u_i d_i$ using the dot product with the **current** vector. The [device loops](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/jacc_projection.jl#L47-L84) use the same ordering with [device coefficients](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/jacc_projection.jl#L16-L39). Thus, writing $L=\operatorname{tril}(G,-1)$,

$$
d_i=s_i a_i-u_i^\dagger w-\sum_{j<i} G_{ij}d_j,\qquad
T=(I+L)^{-1},\qquad F x=w+U T(Sa-U^\dagger w).
$$

Consequently

$$ F-F_0=U(T-I)(S U^\dagger-U^\dagger E P). $$

This is exact in real or complex arithmetic. It vanishes for mutually orthogonal columns, in particular for a single column. [Registration](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L253-L281) checks norm, pairwise overlap and absolute residual against a tolerance, by default $10^{-8}$. It copies the modes without changing the basis. For $k$ columns and tolerance $\tau$, $\|L\|_2\le\ell=\tau\sqrt{k(k-1)/2}$ by the Frobenius bound. If $\ell<1$ then $\|T-I\|_2\le\ell/(1-\ell)$. Multiplying by $\|U\|_2^2(1+\|E\|_2\|P\|_2)$ gives a conservative bound on the discrepancy. It gives no assurance that the discrepancy is below an independently set solve tolerance.

## A degenerate free Wilson subspace

Use the [MPI test's cold periodic setup](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/test/overlap_mpi.jl#L65-L94), $M=-1$, and two spatially and temporally constant spinors $e_1,e_2$ of first spin and different colours, orthonormal over the global volume. The [normalization](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L162-L185) gives $\kappa=1/6$. With unit links, the sum of each forward and backward projector pair on constants is $2I$, so $W=1-8\kappa=-1/3$ and $J=-I$ on this plane. Both $H$ eigenvalues are $+1/3$. These statements also follow from the [paired hops](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/jacc_blocked.jl#L154-L191) and [spin convention](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L380-L382).

Supply

$$ u=e_1,\qquad v=c e_1+h e_2,\qquad h=\sqrt{1-c^2},\quad 0<c<\tau. $$

Both norm defects and both eigenpair residuals are zero, and the pair passes registration. Take a rational interval covering the unprojected spectrum, as in the test. On the plane $E=eI$ for some real $e$ and $S=I$. Here $L_{21}=c$ is the only nonzero entry, $T=I-L$ and

$$
F=eI+U\big[(1-e)T+e T L^\dagger\big] U^\dagger,\qquad
F-F^\dagger=c(uv^\dagger-vu^\dagger).
$$

The spectral norm of the skew difference is $c\sqrt{1-c^2}$, **independent of the scalar rational accuracy**. A phase rotation of the second column gives the same norm with $c=|u^\dagger v|$. In particular an overlap of $5\times10^{-9}$ is allowed under the default pair check while the nominal [shifted relative residual target](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/docs/src/overlap.md#L52-L69) is $10^{-12}$. These are different error measures. Tightening the latter cannot remove this term.

For the [mass convention](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/docs/src/overlap.md#L38-L49) $D=a_m I+b_m JF$, $a_m=\rho+m/2$, $b_m=\rho-m/2$, the implemented adjoint uses $a_m I+b_m FJ$. The discrepancy from the mathematical adjoint on this plane has norm $|b_m|ch$. It can also reach the normal product. There the two calls compose to $D^2$ since $J=-I$. By Cayley–Hamilton its skew difference has norm $|\operatorname{tr}D|\,|b_m|ch$ for the real plane, with $\operatorname{tr}D=2m-b_m(e-1)c^2$. This is generally nonzero even for positive mass. At zero mass the last update ensures $v^\dagger(I-F)=0$ on the plane, while the skew difference ensures $I-F\ne 0$. The computed massless block has rank one in this model where the exact sign gives rank zero.

The MPI test registers **one** exact mode and compares products to a path sharing the ordering. It cannot distinguish the two maps. The [internal contour postprocessor](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/overlap.jl#L412-L455) orthogonalizes twice and performs a Hermitian Ritz rotation, which can make this issue much smaller in practice. Externally supplied data need only pass registration. The [two-flavour action](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/action/OverlapFermiAction.jl#L8-L22) explicitly excludes projected modes. No conclusion about incorrect trajectories, a typical contour solve, or a measured loss of accuracy follows from this example. Inexact pole stopping can introduce additional dependence on the input. See also [what a contour residual certifies](julia-contours.md).

## Two distinct ways to use fewer collectives

* **Preserve the ordered map in exact arithmetic.** Form the strictly lower Gram triangle at registration, collect $U^\dagger x$ and later $U^\dagger w$ in two vector sums, and solve the small unit triangular system for $d$. This is the same algebra used to consolidate successive projections in inverse compact WY Gram–Schmidt. Compare [Świrydowicz et al., §§II–III](https://arxiv.org/pdf/1809.05805) and [Thomas et al., pp. 1–2](https://arxiv.org/pdf/2205.07805). Their GMRES convergence claims do not transfer to overlap. The affine right side here also includes the signed amplitudes. This option preserves the discrepancy.
* **Enforce a Hermitian mathematical map.** Evaluate the simultaneous output update for $F_0$. For a true orthogonal split, first construct a numerically independent orthonormal basis and diagonalize the compression of $H$ in that basis. Reassess residuals, distances to zero, coverage of the excluded spectrum and the error in the final observable. A mixture across different sign sectors cannot inherit the old diagonal signs by index. Changing the map for accepted external modes is a numerical contract decision.

Each [distributed device reduction](https://github.com/akio-tomiya/LatticeDiracOperators.jl/blob/a177e298acf240afe8cb3a0093c0036416c55df7/src/OverlapFermion/jacc_shifts.jl#L33-L44) here moves a local scalar to the host, reduces over MPI and stores the result back. With $k>0$ either consolidation would take the projection part from $2k$ such collectives to two, with $k$ scalars in each. The norm and the pole solves remain. Actual savings must exceed block formation, Gram construction if needed, larger messages, extra storage, basis repair and amortized setup before the links or modes change. Neither transformation promises identical floating-point replay. Keep the ordered path for contracts requiring its reduction order. A discriminating accuracy check is the bilinear adjoint identity on the two independent spinors, with an external reference, rather than another same-path residual.
