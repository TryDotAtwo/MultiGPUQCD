# Subtracting means at sampled photon vertices

[Review](README.md) · [QCD+QED budgets](qed-cost.md) · [Two currents](hvp-grid-alias.md) · [Light-by-light sampling](hlbl.md) · [Selected propagators](qlat-hvp.md)

**An exact null mode can remove the cost of computing a vacuum term yet leave a useful variance reduction at sampled coordinates. Estimating the mean from the same coordinates changes the normalization.** There is also a variance penalty for estimating a mean that was already zero. These statements refer to the estimator below. The publication does not specify every finite-sample convention needed to identify that estimator with its numerical code.

## What the physics sum permits

[Parrino et al., Eqs. 13–15 and §4.2](https://arxiv.org/pdf/2602.24132#page=6) sum one sink spatially, form a two-point field for each source, subtract a gauge average and contract the two factors with a photon kernel for diagram (F). The paper reports a substantial variance reduction from subtraction even for $\mathrm{QED}_L$, where the corresponding vacuum term vanishes after complete summation.

Fix the gauge field, both vertex times, external indices and any other randomness defining the two arrays. For spatial sites $x,y$ on two full slices write the target, normalized as an average, as

$$
T=E_{x,y}[a(x)K(x,y)b(y)],\qquad E_x K(x,y)=E_y K(x,y)=0
$$

with independent uniform sites. The two zero identities follow by summing the plane waves because $\mathbf k=0$ is absent at every temporal momentum. They hold also for [redistributed nonzero shells](photon-paths.md) on the same periodic box. They generally fail for a restricted distance window, an infinite-volume kernel evaluated over a finite set or a different photon box.

Subtracting arbitrary spatial constants $a_0,b_0$ does not change $T$. They may depend on the configuration and on other records. They must be fixed relative to the coordinate average in this argument. In particular, an ensemble vacuum expectation and the average of the active sample on one configuration are distinct objects. When only one zero identity holds, only the subtraction paired with that sum is free.

## Reusing the active coordinates

Draw $X_1,\ldots,X_m$ and $Y_1,\ldots,Y_n$ as two independent uniform samples with replacement. Define

$$
D=\frac1{mn}\sum_{i,j}(a(X_i)-\bar a)K(X_i,Y_j)(b(Y_j)-\bar b)
$$

with the bars taken over the two samples themselves. For fixed $y$ and index $i$, the part of $\bar a$ drawn at $X_i$ contributes $1/m$ of the target single sum. Each other part gives zero by the first null identity. Apply the same argument in $y$. Thus

$$
E[D]=(1-1/m)(1-1/n)T.
$$

For $m,n\ge2$ the unbiased version divides by these two factors. Equivalently replace each mean by the average leaving out its own active index. With uniform sampling **without** replacement on a slice of size $M$, the corresponding attenuation for that leg is $(m-1)M/[m(M-1)]$. Indeed the mean of the other draws given $X_i=x$ is $(M E[a]-a(x))/(M-1)$. This also gives one when the whole population is present.

For two legs from **one** list of independent draws on the same population, an alternative with $m\ge3$ averages over ordered distinct indices $i,j$. Compute both centers from all the remaining indices, excluding both endpoints. Conditional on those remaining draws, $X_i,X_j$ are independent uniform and the null identities apply. The centers may be correlated with each other. Subtracting just the active entries from two precomputed sums implements this version without a cubic loop. Distinct indices can coincide in physical position in this design. A list of distinct **sites** requires separate inclusion probabilities and treatment of contacts.

## A variance cost even after correcting the mean

Take independent lists with replacement. Let $a',b'$ be centered by their true spatial means for this field. Let $R$ be the uncorrected average of $a'_i K_{ij} b'_j$ using those fixed population means, and $H$ the unbiased leave-one-out estimate. Then

$$
\operatorname{Var}H=\operatorname{Var}R+E|H-R|^2.
$$

To see this, expand $H$ in the centered arrays (the sample-centered factors are invariant to a constant shift). Every extra term has either an $a'_k K(X_i,Y_j)$ factor with $k\ne i$, or a $K(X_i,Y_j)b'_\ell$ factor with $\ell\ne j$, or both. In the first case each term of $R$ uses only one $X$ index. At least one of $X_i,X_k$ is absent from it. Integrating that variable kills the cross term, by the column sum or the zero mean. The second case uses the other list. This proves orthogonality also for complex arrays with conjugation in the variance.

The gap can be strict in a photon example. Take even spatial extent in one direction, coincident vertex times, and the real nonconstant character $a=b=(-1)^{x_1}$ on the two lists. The full equal-time $\mathrm{QED}_L$ kernel has this character as an eigenvector with positive eigenvalue. The true spatial means vanish. With positive probability every draw on both lists is at the same site. On that event $H=0$ while $R=K(x,x)>0$. Hence the extra squared norm is strictly positive. Conversely take $a,b$ constant and nonzero. Then $H$ is identically zero while the raw uncentered estimator fluctuates. There is no uniform gain over the uncentered estimator.

## A route to a consistent distributed sum

* Fix the intended row and column measures before sharding. For the independent-list design, per time and current index reduce the sums and counts needed for the means, not a mean of unweighted rank means. Apply the appropriate correction or leave-out rule and process disjoint tiles of the **same global list pair**. If the estimator intentionally averages independent local replicas, derive the normalization per replica and count their covariance separately.
* For data reused across exact, sloppy and low-mode terms, preserve the correlated differences and correct each population on its own support. The [public GPT two-point example](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/applications/stochastic_coordinate_sampling/general-2pt.py#L27-L36) has a distinct sink convention. [A sampled source index](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/applications/stochastic_coordinate_sampling/general-2pt.py#L63-L85) is [zeroed in a copy](https://github.com/lehner/gpt/blob/3a4fb2efa193e043231c86e641f26135301b910d/lib/gpt/qcd/sparse_propagator.py#L165-L181). A statement about indices is weaker than a statement about physical coincidence under the generator. A [Qlattice HLbL path](https://github.com/jinluchang/Qlattice/blob/2d9884f239b48203f79e9216d659af81a3436a64/qlat/qlat/lib/hlbl-contract.cpp#L91-L135) distinguishes equal from unequal points and conditional selection. Neither example establishes the sampling law used in the HVP paper.
* In a general selection with weights $w_{ij}$ on physical pairs check $E[w_{ij}]=1$ for a full sum, including zero weight when a pair is absent. For equality on every array this follows by testing a single supported pair. An observable with an analytically vanishing sector may admit weaker conditions. A local radial truncation needs a remainder or a justified bias allowance.
* If the null identities fail, retain the single sums and the constant term from expanding $(a-a_0)K(b-b_0)$. For a true connected subtraction, the product of ensemble means is itself part of the target. Its finite-sample treatment is a separate issue.

[The linked tail study](https://arxiv.org/pdf/2508.21685#page=7) reports more than a fivefold reduction of the uncertainty for diagram (S) in a partial sum weighted by $t^4$, using a pion–photon contribution and fits incorporating vector-state information. The pion is roughly twice physical and subleading diagrams remain. This exploits long-distance structure in addition to sampling. It is separate from the summand-level cancellation for (F) and does not establish a speedup of the full physical observable.
