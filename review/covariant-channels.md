# Exact channel counts for a covariant feature exchange

[Review](README.md) · [The FP action and its implementation](fixed-point-action.md) · [Linear cuts](halo-rank.md) · [Gauge-action cuts](gauge-cut.md)

[Wenger's L-Conv and L-Bilin equations](https://arxiv.org/pdf/2604.12416#page=10) and [the public layer code](https://gitlab.com/dmueller/lge-cnn/-/blob/57813067af34e1b3c10335bb4b8d00a1aeb31005/lge_cnn/nn/layers.py#L180-235) motivate a distributed design question. Can a sender combine channels before shipping them when the receiver will still multiply by unknown local matrices? The following result is for one specified bilinear layer with frozen weights. It is a design bound, without a claim about achieved compression in the released weights.

## Restricted contract

At one remote site let $W_j$ be arbitrary complex $N\times N$ features, $N\ge2$. The receiver knows a common unitary transport $U$ and has arbitrary independent matrices $L_i$. For each output channel it needs
$$
Y_o=\sum_{ij}\left(A_{oij}L_i U W_j U^\dagger+
B_{oij}U W_j U^\dagger L_i\right).
$$
The coefficients are fixed complex scalars. Flatten $(o,i)$ into rows and $j$ into columns in $A,B$. Use one message from the sender, independent of $L$. The minimum number of complex scalars for an exact **complex-linear** message is
$$
\boxed{\quad r_s+(N^2-1)r_t,\qquad
r_s=\operatorname{rank}(A+B),\quad
r_t=\operatorname{rank}\begin{pmatrix}A\\B\end{pmatrix}.\quad}
$$
The result also bounds the number of real coordinates for a continuous encoder by twice this number. For a final consumer taking just the **complex trace** of every $Y_o$, the corresponding complex count is $N^2 r_s$.

## Why the scalar part sees a different rank

Split $W_j=w_j I+V_j$ with $w_j=\operatorname{tr}W_j/N$ and $\operatorname{tr}V_j=0$. The scalar part commutes with transport and either multiplication order, so send a row basis of $A+B$ applied to $w$. On the traceless part send a row basis of the vertical stack applied to $V$, using $N^2-1$ complex entries per matrix. Linear combinations commute with conjugation by the common transporter. The receiver can reconstruct all required contracted coefficients.

For necessity compare two remote feature tuples giving the same message. Absorb transport into their differences, which is invertible and preserves both subspaces. For every row set $P=\sum_j A_{oij}\Delta W_j$ and $Q=\sum_j B_{oij}\Delta W_j$. Varying just $L_i$ shows that
$$
LP+QL=0\qquad\text{for every }L.
$$
Setting $L=I$ gives $Q=-P$. Commuting with every matrix forces $P$ to be scalar, as can be checked on matrix units. This leaves exactly the kernel of $A+B$ on the scalar coefficients and the intersection of the two kernels on each traceless component. The codimension is the count above. On a real linear complement of this common kernel any continuous encoder must be injective. Invariance of domain gives the same lower bound in real dimension, by padding a putative smaller output space with zeros. See [the cut discussion](gauge-cut.md) for the communication assumptions.

With a trace consumer, cyclicity leaves only $\operatorname{tr}(L(P+Q))$, so the kernel is that of $A+B$ on **all** components by nondegeneracy of the trace pairing. For example a pure commutator contributes no trace, yet its full matrix can contain all eight complex traceless components for SU(3) transport. Exchanging complete matrices for every use can miss this distinction. Dropping commutators before a later bilinear layer can give a wrong action.

## Reverse communication for a force

For fixed weights write the input summary as $z=RW$ and the local reconstruction as $Y=K(U,L)z$. Under the real Frobenius pairing the remote adjoint is $R^\dagger K^\dagger\bar Y$. The receiver can return just $K^\dagger\bar Y$ in the same number of coefficients. This is an upper bound on the reverse payload. Transport derivatives are additional. For a left tangent $\delta U=T U$, $T^\dagger=-T$, the variation of $U V U^\dagger$ is $[T,U V U^\dagger]$. Scalar channels contribute zero to this variation. A transporter assembled from links on several ranks requires its own ordered derivative contributions. Any dependence of the remote features on those links must flow through the feature adjoint as well.

### Applying the count

1. Determine which partial matrices survive to an actual matrix, trace or projected consumer. For a single remote tuple used with several transports of the stated form, stacking all required summary rows is sufficient. It may overcount if the receivers can exploit exact relations between the outputs.
2. Derive rank and a stable basis from exact identities or a declared numerical error contract. Rounded singular values and empirical covariance do not imply an exact nullspace. Use complete features when no admissible saving is established. A basis optimal in dimension can increase arithmetic, register use and conditioning costs.
3. With Hermitian or anti-Hermitian channels, explicit daggers, real projections or shared local factors, recompute the observable map on independent **real** coordinates. The universal lower bound above applies to freely variable complex matrices under the specified rules. Loop features on a gauge field may be constrained. If the local matrices are not arbitrary, construct the kernel against the span of the allowed tests.
4. During training, rank can change with the weights. Even an exact compression for the present forward pass need not preserve gradients with respect to arbitrary coefficient perturbations. Include the tested tangent directions before reducing the basis. With frozen weights in HMC, account for roundoff in the action and force and for reversibility of the resulting integration.

The selection question is whether the remaining applications amortize basis construction and whether **non-overlapped** communication falls after packing, reconstruction, adjoint propagation and changes in live temporaries. The linear dimension alone cannot answer it.
