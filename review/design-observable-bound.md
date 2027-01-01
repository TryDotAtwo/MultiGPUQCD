# When can a final contraction actually remove solves?

[Earlier query model](observable-queries.md) · [Distributed perambulators](distillation-code.md) · [Initial priorities](programme.md)

The initial programme compares two orientations of a projected inverse. This omits a third option, mixed forward and adjoint queries, and an obstruction. A single real number can require as many exact columns as a full matrix even when queries depend on previous answers. Conversely, returning a large list need not require a large number of solves.

## A lower bound that survives adaptive choices

Consider a projected propagator $X$ in a relatively open set of Hermitian matrices, after any allowed transport of the adjoint relation. A query returns $Xu$ for one freely selected vector. Suppose the requested outputs, possibly together with already known linear information, determine

$$
f(X)=\sum_i w_i\|A_i X B_i-C_i\|_F^2+\ell(X),\qquad w_i>0,
$$

where $\ell$ is real affine and all maps are fixed. This includes a positive weighted sum of requested squared block norms. It requires actual positivity after accounting for all signs, projections and shared variables.

Fix an execution and let $R$ project onto the orthogonal complement of the span of **all** queries on that execution, including available exact columns. For every Hermitian $H=RHR$, inputs $X+tH$ with sufficiently small real $t$ give identical answers. Induction over the transcript keeps even an adaptive stopping decision unchanged. Exact recovery forces the coefficient of $t^2$ to vanish, hence

$$
A_i H B_i=0\quad\text{for every }i\text{ and every such }H.
$$

Taking $H=vv^\dagger$ in the unseen space shows that every such $v$ lies in the kernel of $A_i$ or of $B_i^\dagger$. A vector space cannot be a union of two proper linear subspaces. Thus **for each term** either $A_i R=0$ or $R B_i=0$. Conversely either condition gives its entire matrix from the queries by Hermiticity. This suffices for the quadratic terms, with the affine remainder still to be recovered.

For a sum alone with zero affine remainder the exact count is therefore the minimum dimension of the span obtained by selecting one of $\mathrm{ran}(A_i^\dagger)$ and $\mathrm{ran}(B_i)$ for every term. With known columns minimize the additional dimension modulo their span. Orthogonal time subspaces reduce this to weighted vertex cover. Overlapping subspaces require the dimension of their union's span, so adding endpoint weights can overcharge. The same proof for rectangular forward and adjoint oracles uses hidden perturbations $uv^\dagger$ with independently invisible left and right vectors.

This sharpens the [fixed-query polynomial argument](observable-queries.md) for this class. It does not extend automatically to signed interference, arbitrary polynomials, statistical estimates or an explicit sparse inverse whose entries obey additional identities. The assumption of relative openness is material. No claim of novelty is needed.

## Consequences for the actual work

[Peardon et al., Eq. 13](https://arxiv.org/pdf/0905.2160#page=4) define the projected propagator. When the adjoint relation closes on the chosen flavor and spin space, consider the following distinct contracts for equal mode dimension $m$ per time after spin extension.

* A positive sum including the squared Frobenius norm of every same-time block requires all $mT$ directions in the model. Returning just that sum can remove output traffic and storage but cannot remove exact column queries.
* Only the nearest-neighbor cyclic pairs at even $T$ need $mT/2$ directions. The same count applies to the positive sum over those pairs. A consumer requiring the diagonal at every time destroys that saving.
* A common reference time paired with all other times needs just $m$ directions. A high-rank positive sum is therefore compatible with either extreme. The requested maps decide which applies.

These are conditional statements about the actual contractions. An ensemble label or the word “spectroscopy” cannot identify the required graph. A stochastic estimator with accepted variance and bias constraints has a different information model. Compare [dilution](loop-queries.md) and [correlated noise](one-end-covariance.md) before interpreting an exact count as a lower bound on physical cost.

## What the implementation would have to change

In the examined QUDA-LapH revision the [source loop](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L690-L762) checks existing output across sink times and spins. The [batch path](https://github.com/cosmon-collaboration/quda_laph/blob/e74c74b776126237c37c7fe70879b0552ea61114/source/perambulator_handler.cc#L764-L845) compacts, projects and writes. A downstream request for a scalar arrives too late to save a solve if the upstream contract is already a complete reusable archive. A stored projected entry also need not supply the full queried vector assumed by the proof. The [acceptance logic and J250 inputs](distillation-code.md) distinguish residual reporting, iteration success, restart keys and mode counts.

For an approximate block $\hat Z$ with certified $\|\hat Z-Z\|_F\le e$, the squared-norm error is bounded by $2\|\hat Z\|_F e+e^2$. Obtaining $e$ from a solve residual requires a projected inverse bound or equivalent evidence. Retain each contribution's weight, basis, scaling and residual provenance. Changing orientation can change this cost even at equal query count.

**Decision.** Retain consumer information before allocating solves, but withdraw any default preference for changing orientation. For a saturated request the relevant competition shifts to the best existing block solver, basis reuse and streaming projection. For a sparse request compare the least expensive existing one-sided batch plan and the mixed cover including setup, partial batches, projection, reductions, reconstruction and lost archive reuse. The most informative future comparison holds the gauge fields, mode basis, requested outputs and certified errors fixed while varying whether later consumers need the archive. If measured savings from omitted batches do not exceed those additional costs over the remaining requests, the algebraic saving does not justify a different execution path.
