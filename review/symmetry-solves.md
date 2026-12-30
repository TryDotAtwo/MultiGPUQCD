# From a symmetry of the operator to the number of solves

[Library design](library.md) · [Kaon production comparison](kaon-campaign.md) · [Information crossing a cut](halo-rank.md) · [Right hand sides and dense kernels](matrix-engines.md)

**General planning rule derived here.** An antiunitary symmetry can turn a complex solve into smaller real-linear ones, or let one full solve supply two independent answers. For a whole source matrix $B$, compute the dimension of the complex span of $B$ **and its transformed columns**. This counts how much can be recovered using the symmetry. It gives an exact algebraic decision before a single timing, but leaves the choice of representation, loss of precision, data movement and grouping to the planner.

## A precise counting problem

Let $M$ be an invertible complex-linear operator on a finite-dimensional complex inner-product space. Suppose $J$ is antiunitary, $MJ=JM$ and $J^2=\epsilon I$, $\epsilon\in\{+1,-1\}$. Let

$$
W=\operatorname{span}_{\mathbb C}[B,JB],\qquad r=\operatorname{rank}_{\mathbb C} B,\qquad m=\dim_{\mathbb C}W,\quad r\le m\le 2r.
$$

Count right hand sides, including each column in a block solve. Permit freely chosen input columns and recovery of answers by scalar linear combinations and $J$ on solved columns. No other identities of $M^{-1}$ or partial observables are used. Count exact answers, independent of the number of iterations.

| Allowed independent solve | Minimum count |
|---|---:|
| Unrestricted complex input and no symmetry recovery | $r$ |
| Unrestricted complex input and symmetry recovery | $\lceil m/2\rceil$ |
| Input fixed by $J$, with $\epsilon=+1$ | $m$ reduced real solves |
| Input fixed by $J$, with $\epsilon=-1$ | Impossible for nonzero data |

**Lower bound.** Each full query $z$ gives access to solutions on the span of $z,Jz$. This span is $J$-stable. The combined accessible space must contain the columns of $B$ and hence all of $W$, since $M$ is invertible and commutes with $J$. Each full solve contributes at most two complex dimensions, each fixed solve at most one. Without the symmetry only the queried span is available.

**Attainment for $\epsilon=+1$.** Every $w$ splits as

$$
w=a+ib,\qquad a=(w+Jw)/2,\qquad b=(w-Jw)/(2i).
$$

Both components are fixed. Inner products of fixed vectors are real. Orthogonalize a real basis of the fixed components of the source columns to obtain $m$ fixed vectors spanning $W$ over $\mathbb C$. This is exact because the real fixed space intersects its multiple by $i$ only at zero. Solve each in the real representation, or pack successive fixed vectors $u,v$ into $u+iv$. Apply the same split to the complex solution to recover both. One unpaired vector is allowed.

**Attainment for $\epsilon=-1$.** There is no nonzero fixed vector. Antiunitarity gives $\langle u,Ju\rangle=0$ by applying $J$ to the pair and using $J^2=-I$. For any unit $u\in W$, the orthogonal complement in $W$ of $u,Ju$ is again invariant. Recurse. The dimension is even and a full solve on the first of each pair supplies the second. These counts describe a restricted recovery model. Additional symmetries, a known inverse on some subspace, or needing only projections can lower them.

For example, one generic source with $Jb$ independent of $b$ has $m=2$. Two half-sized solves need not save anything. Requesting both $b$ and $Jb$ has the **same** $m$. For a $J$-stable source space $m=r$. It is the whole request that changes the payoff.

## How a library could discover the option

1. Represent conjugation, basis maps and index permutations explicitly. In fixed coordinates write $Jv=U\bar v$. For a proposed index action, solve $M U=U\bar M$ for the unknown intertwining blocks, including boundary crossings. If independent real parameters multiply known tensors, match their coefficients after all declared relations. For arbitrary links represented by a group, impose the group action or a generating set with a justification of completeness. Equality on some measured fields alone is insufficient. For a map between two different fields, the target operator must be transformed too.
2. Check $U^\dagger U=I$ and $U\bar U=\epsilon I$ for the chosen solution. The first equation for $U$ is linear, these last conditions are additional. Combining intertwiners, restricting the allowed permutations or insisting on a local map affects what can be discovered. Failure of one search cannot exclude other symmetries. Keep the full complex route. If $M$ is itself only real linear, first reformulate this test in its actual scalar space.
3. Derive the closure of the source space from its generators. A fixed right rotation making all columns invariant is especially useful. A numerical rank threshold cannot discard a requested direction without an error budget. Forming a global Gram matrix and a dense source transform can cost more than solving a few columns. For an exact symbolic pairing it can be unnecessary.
4. Compare direct full, packed full and reduced real applications. For $Fz=Az+D\bar z$ the adjoint for the real inner product $\operatorname{Re}(y^\dagger z)$ is $F^\sharp y=A^\dagger y+D^T\bar y$. This follows by taking the real part of each bilinear. A complex Krylov recurrence with arbitrary complex coefficients is not automatically valid. A real SPD system on the reduced space can use real CG. Check preconditioners and coarse spaces independently for closure.

## A QCD implementation that makes the distinction observable

For the G-parity doublet, [Kelly, Eqs. 7–15](https://pos.sissa.it/453/335/pdf#page=4) gives a spin-flavour symmetry. With real $X=C\gamma_5$, $X^2=-I$, choose the sign of the antiunitary so

$$
J(p,q)=(X\bar q,-X\bar p),\qquad \iota(z)=(z,-X\bar z),\qquad J^2=I.
$$

Then $M\iota(z)=\iota(M_{11}z-M_{12}X\bar z)$. The reduced operator is real linear. Its conjugate term lives on the boundary. The forward and backward wraps have different signs. The isometric identification uses $\iota/\sqrt{2}$. In the unreduced [Grid implementation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/GparityWilsonImpl.h#L34-L43), [the flavour permutation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/GparityWilsonImpl.h#L117-L174) depends on the global wrap and on the SIMD lane. [Link preparation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/GparityWilsonImpl.h#L228-L282) handles conjugates and boundary signs. Applying the transformation on every MPI face would change the operator.

The author’s public Grid_meas tree contains [single-flavour action construction](https://github.com/giltirn/Grid_meas/blob/527873984963c35ab3ebacaead0782ac896acb1c/common/action.h#L72-L132), [the two-part split of a general field](https://github.com/giltirn/Grid_meas/blob/527873984963c35ab3ebacaead0782ac896acb1c/common/propagator_invert_field_Xconj.h#L12-L69) and [a matrix-source route](https://github.com/giltirn/Grid_meas/blob/527873984963c35ab3ebacaead0782ac896acb1c/common/propagator_invert_Xconj.h#L110-L138) that rotates the columns, checks the relation, solves the upper components and rotates back. [A pion-energy measurement](https://github.com/giltirn/Grid_meas/blob/527873984963c35ab3ebacaead0782ac896acb1c/main/gparity_pion_energy_AMA/main.cc#L294-L345) uses approximate and exact solves. These code paths implement important special cases. The [reported kaon calculation, Eqs. 4–8](https://pos.sissa.it/466/343/pdf#page=6), also changes the stochastic source distribution. A code path for a pion alone is insufficient to identify the executable used for that campaign.

## What can still reverse the cost comparison?

* If $B=QC$ in the chosen basis, an approximate solve $Y$ on $Q$ yields residual $(Q-MY)C$. With approximate factorization add $B-QC$. Recover the requested per-column stopping conditions. The fixed-vector split is an orthogonal real projection and cannot enlarge the absolute norm of a packed residual, yet a small original column can have a large relative error.
* The reduced representation can halve field size in the doublet example. It can also reduce the number of active columns available for a dense operation, change the local partition or require extra conversions. If $J$ moves sites across ranks, price that exchange and any rounding in reconstruction. The count theorem guarantees no particular speed ratio.
* For evolution, reducing the source count says nothing by itself about a determinant root, the force, the Jacobian or a sign. The [production derivation and cost comparison](kaon-campaign.md) use more information than an inverse identity. Stochastic estimators additionally require the right moments and correlations. Replacing a prescribed noise draw by a convenient fixed vector need not preserve them.
