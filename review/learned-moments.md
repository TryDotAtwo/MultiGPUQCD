# Learning the unnormalized generating functional

[Review](README.md) · [The one-derivative predecessor](flow-variance.md) · [Mixed derivatives](mixed-controls.md) · [Pseudofermion covariance](coupled-weights.md) · [Subtraction and training](control-crossfit.md)

[Abbott et al.](https://arxiv.org/abs/2606.15986) change **what is differentiated**. For $U$ distributed with density $e^{-S}/Z_0$, $V=f_{\boldsymbol\lambda}(U)$ invertible, and source operators $O_i$, write
$$
\widehat W_{\boldsymbol\lambda} =
\exp\left(S(U)-S(V)+\sum_i\lambda_i O_i(V)\right)|\det J_f| .
$$
Its mean equals $Z_{\boldsymbol\lambda}/Z_0$. [Eqs. (6)–(10)](https://arxiv.org/pdf/2606.15986#page=2) take one derivative for **each** insertion. The resulting mixed derivative at zero has mean $\langle\prod_i O_i\rangle$. Normalizing the weight to have unit mean before differentiating would erase this information. In the earlier method one observable was left inside a normalized expectation. Even perfectly transporting the other source could leave fluctuations in that observable's response.

With exact transport of the **joint** source family, the unnormalized weight is constant across input fields for every source value. Then the derivatives are constant too, with the appropriate differentiation regularity. For a single source the relative weight variance is $1/\mathrm{ESS}-1$ in the paper's fractional ESS convention. Near identity, the variance of the derivative is the limit of this quantity divided by $\lambda^2$, assuming mean-square differentiability. High ESS at one small step does not establish a small limit. Separate exact flows for each axis need not transport the joint family perfectly.

[The construction in Eqs. (11)–(14)](https://arxiv.org/pdf/2606.15986#page=3) composes separate source maps. Gauge-equivariant masked layers multiply links by exponentials of algebra fields built from loops. Mask sparsity and the depth of convolutions on frozen links control expressivity and data dependencies. A rotation or translation conjugates a trained flow into another one if it preserves the measure and transforms the source accordingly. [Appendix B](https://arxiv.org/pdf/2606.15986#page=8) checks different plaquette orientations. This reuse is exact for one-point symmetry images. It does not imply equal covariance for every relative orientation or apply across an open temporal boundary.

## What was measured

* The test operator is $G(t)=\sum_{\mathbf x}\operatorname{ReTr}P_{12}(\mathbf x,t)$. [Eq. (15) and Fig. 1](https://arxiv.org/pdf/2606.15986#page=3) use a symmetric first difference with $\lambda=4\times10^{-6}$. Step variation places the quadratic error at least a factor ten below the quoted statistical uncertainty in this test. For the best model, the variance reductions are $54(4)$ at $8^3\times32$ and $53(1)$ at $16^3\times32$. This is evidence for spatial transfer across those two volumes.
* For the connected correlator [Eq. (16) and Fig. 2](https://arxiv.org/pdf/2606.15986#page=4) use
$$
\frac{\langle\widehat W_{0t}\rangle-
\langle\widehat W_0\rangle\langle\widehat W_t\rangle}
{\lambda_0\lambda_t}
=C(t)+O(|\lambda_0|+|\lambda_t|).
$$
Here the subscripts denote the active source locations. Both runs use $16^3\times32$. The pure gauge run at $\beta=6.0$ uses 21,000 fields and shows reductions exceeding $10^3$ at some separations, extending the visible signal by about four slices. The two-flavor run at $\beta=5.6,\ \kappa=0.1577,\ m_\pi\sim600$ MeV uses 1,000 fields, small-volume fine-tuning and the stochastic determinant correction in Eq. (17). Reductions exceed $10^2$. The axis and text give baseline variance divided by improved variance. The caption's verbal ordering is ambiguous.
* The orientation is fixed in this demonstration. Projecting to a definite lattice irrep and extracting a mass requires the cross-covariance of the operators and a fit over separations. The step check for Eq. (15) cannot be copied to the two-source formula. Taking independent noise for each term can destroy cancellation even with individually unbiased determinant ratios.

## What scales with the number of insertions

[Appendix A](https://arxiv.org/pdf/2606.15986#page=7) retains the multilinear source terms. A fully general local expansion of the Lie-algebra exponent uses $2^n-1$ nonempty subset fields. The derivative of the weight sums products of log-weight derivatives over set partitions. The composition ansatz saves training work and fixes some mixed terms implicitly. Dropping those terms from the estimator changes the identity. The [two-source calculation](mixed-controls.md) isolates the terms that can be omitted by support.

For a distributed comparison count training and fine-tuning, distinct evaluations after symmetry reuse, halo exchanges per layer, action and Jacobian reductions, determinant solves and the statistical cost of the connected subtraction. Existing gauge archives change the break-even point. The reported variance factors are not measured speedups on multiple GPUs. No matched author release of these weights and ensembles was identified in the paper or in the code search. [An independent implementation](glueball-controls.md) uses a different derivative and fit.
