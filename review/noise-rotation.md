# Trading contractions for variance at fixed Dirac solves

[Review](README.md) · [Two derivatives of the determinant](determinant-pairs.md) · [Stochastic trace methods](trace-estimation.md)

**For complex Gaussian probes the diagonal covariance and crossed-line estimates of the mixed trace admit the same rotation average.** The average uses no further inversions. The gain can range from zero to a major reduction, at a cost in inner products and communication. Related principles are exchangeability in [XTrace](https://arxiv.org/abs/2301.07825) and averaging over right orthogonal transformations in [Two Variations on the XTrace Algorithm](https://arxiv.org/abs/2512.02316). Here the object is a product of traces together with a trace of a product, on complex noise space.

## The calculation at fixed gauge field

Let $Z$ have $m\ge2$ independent standard complex Gaussian columns. Write $A=Z^\dagger XZ$, $B=Z^\dagger YZ$, $T=\operatorname{tr}A\,\operatorname{tr}B$, $S=\operatorname{tr}(AB)$ and $D=\sum_s A_{ss} B_{ss}$. Matrices $X,Y$ are fixed, potentially non-Hermitian, and need not commute. The two unbiased estimates of $c=\operatorname{Tr}(XY)$ are
$$
C_d=(D-T/m)/(m-1),\qquad C_x=(S-D)/[m(m-1)] .
$$
One estimate of $p=\operatorname{Tr}X\operatorname{Tr}Y$ is $P_d=(T-D)/[m(m-1)]$.

For a Haar unitary $U$ in noise space, $ZU$ has the same law as $Z$, and $A,B$ transform by simultaneous conjugation. The scalars $S,T$ stay fixed. A unit column $u$ of $U$ obeys
$$
\mathbb E(uu^\dagger)^{\otimes2}=(I+\mathrm{Swap})/[m(m+1)].
$$
Unitary invariance makes the expectation scalar on the symmetric subspace, its entire support, and its trace is one. Thus the average of $D$ over rotations is $(T+S)/(m+1)$. Substitution gives
$$
C_*=\frac{S-T/m}{m^2-1},\qquad
P_*=\frac{T-S/m}{m^2-1}.
$$
The first is the rotation average of **both** $C_d$ and $C_x$, the second that of $P_d$. No rotations have to be generated.

Use $C_*(B_i,B_j)$ for the crossed trace in the [adjoint estimator](determinant-pairs.md) and $P_*(B_i+B_i^\dagger,B_j+B_j^\dagger)$ for the product of two real first derivatives. The argument names here are the two **small matrices**. The linear trace terms are already rotation invariant. By conditional Jensen, averaging the whole vector of channels this way cannot increase the variance of **any fixed linear combination**, provided all channels use the same rotation and all terms are included. Indeed the covariance difference is the expected conditional covariance over rotations. It can vanish when the quantity is already invariant. Nonlinear fits require their own analysis. The proof needs isotropic Gaussian probes, an operator fixed independently of them, and linear solutions. Discrete noise and residual-dependent inexact solves need their own error analysis.

## Intermediate layouts and an exact example

Let $Q_1,\ldots,Q_d$ be a fixed orthonormal set of traceless Hermitian $m\times m$ matrices, with $\operatorname{tr}(Q_a Q_b)=\delta_{ab}$. Wick contraction gives
$$
\mathbb E[\operatorname{tr}(Q_a A)\operatorname{tr}(Q_b B)]
=\delta_{ab}\operatorname{Tr}(XY).
$$
Hence the average of the $d$ matched products estimates $c$ and $T/m^2$ minus that average divided by $m$ estimates $p$. The diagonal traceless basis gives $C_d$. The off-diagonal Hermitian basis (real symmetric and imaginary antisymmetric directions) gives $C_x$. Together they give $C_*$. One may keep the diagonal directions and add both off-diagonal directions only within device-local noise groups of sizes $g_j$. This gives $d=m-1+\sum_j g_j(g_j-1)$. The choice may depend on layout and independent prior information. Using the same noise outcomes to choose favorable products can bias the mean.

For orthogonal projectors $X,Y$ of ranks $p_x,p_y$ onto disjoint subspaces, $A$ and $B$ are independent. The real coefficients $\operatorname{tr}(Q_a A)$ have mean zero and covariance $p_x I_d$, and those of $B$ have covariance $p_y I_d$. Therefore
$$
\operatorname{Var}(\widehat c_d)=\frac{p_x p_y}{d}.
$$
Relative to the diagonal estimate, the full rotation average divides this component of variance by $m+1$. Relative to the crossed estimate, the improvement is only $(m+1)/m$. The large factor is specific to this component and example. General operators need not give monotone variance in a sequence of arbitrary partial bases.

## A monotone option for nested hardware groups

For arbitrary fixed $X,Y$ there is a different weighting with a guarantee. Partition the columns into device groups and average the **original diagonal estimator** over independent Haar rotations inside each group. Replace $D$ by
$$
D_{\mathcal G}=\sum_{G\in\mathcal G}
\frac{\operatorname{tr}A_{GG}\operatorname{tr}B_{GG}+
\operatorname{tr}(A_{GG}B_{GG})}{|G|+1}
$$
in $C_d,P_d$, keeping the global $T$ unchanged. Singletons reproduce the diagonal estimator and one group gives the full average. If groups are successively merged from devices to hosts to nodes, the old rotation group is a subgroup of the new one. Averaging first over the smaller and then the larger gives exactly the larger average by Haar invariance. Jensen therefore gives monotone covariance reduction for the consistently averaged estimator at every merge. This is different from uniformly weighting an arbitrary partial basis.

A merge needs previously absent cross-group contractions, or the solution and probe data to construct them. The old within-group sums can be reused. For spatial domain decomposition inner products have to be globally reduced before their multiplication. For independent noise groups with full fields available within a device, the partial average needs only small summaries across groups. Retain a merge only if the prospective reduction in uncertainty on the remaining workload pays for those transfers, contractions and live storage. The monotonicity result is statistical and supplies no lower bound on the size of that reduction.

## A directly observable value of a merge

For a fixed real projection let $F$ and $G$ denote the results before and after a merge on the same probes. The larger group leaves $G$ fixed and averages $F$ to $G$. Consequently $\mathbb E[(F-G)G\mid U_{\rm gauge}]=0$ and
$$
\operatorname{Var}(F)-\operatorname{Var}(G)=\mathbb E[(F-G)^2].
$$
The matrix analogue uses the outer product of the paired difference. Already computed merged contractions can thus estimate the gain directly without subtracting two large variance estimates. With fresh independent probes at each field and gauge evolution independent of the measurements, all nonzero Markov-lag covariances are unchanged by the merge, so the identity also gives the change in long-run variance. Reused noise across configurations or adaptation from the same observations needs a new argument.

For equal independent units let $V$ be the old total variance, $c$ the old time per unit including acquisition, $\delta$ the extra recurring time and $g$ the variance saving. At fixed target squared error $\epsilon^2$ the large-sample time saving before one-off costs is $[(c+\delta)g-\delta V]/\epsilon^2$. If units are already measured, count only the actual remaining work, including which fine estimates can be reused, and compare with doing nothing. This is a [decision variable for further probes](decision-value.md), not a requirement to pay for every potential merge.
