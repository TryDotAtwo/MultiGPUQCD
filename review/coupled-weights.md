# Reusing pseudofermions without reusing a biased product

[Review](README.md) · [Generating functional](learned-moments.md) · [Zero-step alternative](determinant-pairs.md) · [Singular tails](noise-tail.md)

[Abbott et al., Eqs. (16)–(17)](https://arxiv.org/pdf/2606.15986#page=4) require the same pseudofermion samples for the different deformations. The reason is visible in the **joint** moment. This calculation conditions first on the gauge field $U$ and fixed maps. Let
$$
M_a=D(U)^{-1}D(V_a),\qquad A_a=(M_a M_a^\dagger)^{-1},\qquad
w_a(\phi)=\exp[-\phi^\dagger(A_a-I)\phi]
$$
for nonsingular operators and standard circular complex Gaussian $\phi$ with covariance $I$. Write $\widehat W_a=g_a w_a$ where $g_a$ includes all deterministic gauge, source and Jacobian factors. Gaussian integration gives
$$
r_a=\mathbb E_\phi w_a=\det(A_a)^{-1},\qquad
\mathbb E_\phi w_a w_b=
\det(A_a+A_b-I)^{-1}
$$
for a common draw, with the latter equality requiring $A_a+A_b-I\succ0$. Otherwise the positive integral diverges. Finite variance of one branch requires all eigenvalues of $A_a$ above $1/2$. Finite first moments alone say less. Averaging $m$ independent shared draws divides the conditional covariance by $m$. It does nothing to the covariance of the exact conditional means across fields.

Thus a given linear combination of branches can be assessed from the full conditional covariance matrix, including factors $g_a g_b$. This identity explains the mechanism. Materializing determinants of the full Dirac matrices to choose an estimator would usually defeat the purpose. Direct paired observations in the intended combination and independent external estimates of the cost are more useful.

## Cancel before estimating the connected part

For the full weights on a common input define $\Delta_i=\widehat W_i-1$, $\Delta_j=\widehat W_j-1$ and $Q=\widehat W_{ij}-\widehat W_i-\widehat W_j+1$. Exactly,
$$
\mathbb E\widehat W_{ij}-\mathbb E\widehat W_i\,\mathbb E\widehat W_j
=\mathbb E Q-\mathbb E\Delta_i\,\mathbb E\Delta_j.
$$
Assume the joint map restricts to the individual maps on the axes and the common-noise weights have a bounded mixed derivative in mean square near zero. Then $Q=O_{L^2}(\lambda_i\lambda_j)$ by integrating that derivative over the source rectangle. Independent branch noise generally leaves unmatched first derivatives of order $\lambda$ for equal step magnitudes. Its variance **after** dividing by $\lambda^2$ can then grow as $1/\lambda^2$. Independence preserves each population mean but can make the derivative useless.

For positive weights with logs $\ell$ a stable rearrangement is
$$
Q=\operatorname{expm1}(\ell_i)\operatorname{expm1}(\ell_j)
+\exp(\ell_i+\ell_j)\operatorname{expm1}(\ell_{ij}-\ell_i-\ell_j).
$$
It avoids subtracting several near-unit exponentials. The mixed log difference itself must still be accurate at the product scale. An absolute error in either a distributed action sum or a solve that is small for one branch may overwhelm that difference.

For $n>1$ independent gauge draws, use shared noise within a draw, independent noise across draws and estimate the last product by
$$
\frac{\big(\sum_k\Delta_{i,k}\big)\big(\sum_k\Delta_{j,k}\big)
-\sum_k\Delta_{i,k}\Delta_{j,k}}{n(n-1)} .
$$
A plain product of empirical means adds $\operatorname{Cov}(\Delta_i,\Delta_j)/n$ to that product, even with exact determinant ratios. Independent noise alone would leave the gauge contribution. All the sums can be merged across source groups once the per-configuration quantities have been formed. A correlated chain or a model trained on the evaluation data needs a separate [dependence analysis](control-crossfit.md). This construction removes that finite-sample product bias under the stated assumptions. Finite-step truncation and inexact arithmetic remain separate errors.
