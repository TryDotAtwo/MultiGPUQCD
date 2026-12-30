# Sharing Dirac solves across all deformation pairs

[Review](README.md) · [Source derivatives](mixed-controls.md) · [Finite changes](coupled-weights.md) · [Noise-space averaging](noise-rotation.md)

The two-flavor example in [Abbott et al., Eqs. (16)–(17)](https://arxiv.org/pdf/2606.15986#page=4) uses nearby fields and common pseudofermions. Here are alternatives at **zero** step. They connect that calculation to [independent stochastic quark lines](https://arxiv.org/pdf/1011.0481#page=6) and the [two-propagator trace in QCD+QED, Eq. (21)](https://arxiv.org/pdf/2301.03995#page=7). These derivations compare conditional identities and inversion counts. An experimental ranking for the flow observable remains open.

## The quantity to retain

On a fixed field consider $D(\lambda)=D(f_\lambda(U))$, nonsingular near zero, and
$$
r(\lambda)=\frac{\det[D(\lambda)D(\lambda)^\dagger]}{\det[DD^\dagger]},\quad
X_i=D^{-1}D_i,\quad X_{ij}=D^{-1}D_{ij}
$$
where subscripts on $D$ indicate **total** source derivatives at zero. In particular $D_{ij}$ includes the mixed displacement of a composed map. Differentiating the determinant gives
$$
r_i=2\operatorname{Re}\operatorname{Tr}X_i,\qquad
r_{ij}=r_i r_j+2\operatorname{Re}\operatorname{Tr}(X_{ij}-X_iX_j).
$$
Even when $D_{ij}=0$, the last product need not vanish. If $g$ is the remainder of the weight with $g(0)=1$, the mixed derivative for the joint moment is $g_{ij}+g_i r_j+g_j r_i+r_{ij}$. Apply the [connected subtraction](coupled-weights.md) on the appropriate sampling units afterwards. Other flavors, powers, determinant signs and mass-dependent sources require their actual weights.

## Differentiate the common Gaussian weight

For $\phi\sim{\cal CN}(0,I)$ write $Q=D(\lambda)^{-1}D$. The exponent in the stochastic ratio is $\|\phi\|^2-\|Q\phi\|^2$. At zero, $Q_i=-X_i$ and $Q_{ij}=X_iX_j+X_jX_i-X_{ij}$. With $y=D^{-\dagger}\phi$ and $x_i=D^{-1}D_i\phi$, unbiased conditional estimators are
$$
h_i=2\operatorname{Re}(y^\dagger D_i\phi),\qquad
h_{ij}=h_i h_j-2\operatorname{Re}\left[
 x_i^\dagger x_j+y^\dagger(D_i x_j+D_j x_i-D_{ij}\phi)\right].
$$
This follows directly by differentiating the exponential. The same noise in both factors is essential **for this formula**. For $n$ first derivatives the plan needs one adjoint solve and $n$ forward solves per Gaussian, with no second-order solve. It uses a Gram matrix of $x_i$, selected operator applications and inner products. Those data can be blocked if all the spinors do not fit together. The terms in the bracket remove the unwanted same-source contractions as well as supplying the curvature.

## Use only adjoint solves

Take $m\ge2$ independent noises $z_s$ with $\mathbb E z_s z_s^\dagger=I$ and solve $D^\dagger y_s=z_s$. Define
$$
B_i(s,t)=y_s^\dagger D_i z_t,\qquad a_i(s)=B_i(s,s),\qquad
b_{ij}(s)=y_s^\dagger D_{ij}z_s.
$$
Use a bar for the sample average, $P(u,v)=\sum_{s\ne t}u(s)v(t)/[m(m-1)]$ and $u_i=2\operatorname{Re} a_i$. Then
$$
\widehat r_{ij}=P(u_i,u_j)+2\operatorname{Re}\left[\bar b_{ij}-
\frac{\sum_{s\ne t}B_i(s,t)B_j(t,s)}{m(m-1)}\right]
$$
is unbiased. Integrate the $t$ noise in the crossed product to obtain $z_s^\dagger X_i X_j z_s$ and then integrate $s$. This uses $m$ adjoint solves for **all** pairs. The trade-off is contracting noise pairs and distributing the required solution and noise vectors. The scalar matrices can be accumulated by reductions over the lattice. When insertions are local in time the derivative $D_{ij}$ may have sparse support even though $X_iX_j$ does not.

For independent standard **complex Gaussian** vectors one can also avoid all off-diagonal $B_i(s,t)$. Wick contraction gives
$$
\mathbb E\,a_i(s)a_j(s)=
 \operatorname{Tr}X_i\operatorname{Tr}X_j+\operatorname{Tr}(X_iX_j).
$$
Thus the unconjugated sample covariance
$$
C_{ij}=\frac{\sum_s a_i(s)a_j(s)-m\,\bar a_i\bar a_j}{m-1}
$$
replaces the crossed fraction in the preceding display. Replacing the noise by independent fourth roots of unity **in this last shortcut** drops the diagonal contraction $\sum_k(X_i)_{kk}(X_j)_{kk}$. Both earlier trace identities based on distinct sources only use second moments. Complex conjugation of one factor in $C$ also changes the target.

For periodic translated insertions, the diagonal shortcut needs $m$ scalar sequences and their sums, plus the actual $D_{ij}$ contacts. The sums over time origins of $P$ and $C$ reduce to ordinary cyclic correlations, retaining the correct conjugation convention. Distribution by noise vectors then permits local processing of same-noise products and a reduction of the summed sequences. Distribution by lattice domains requires the additional reductions that form each $a_i(s)$ **before** multiplying. Solver error in $D^\dagger y_s=z_s$ propagates to every channel sharing $y_s$.

The covariance shortcut can introduce large noise even if the target trace is zero. For orthogonal projectors $X_i,X_j$ onto disjoint coordinate blocks of ranks $p,q$, the exact crossed trace is zero but $\operatorname{Var} C_{ij}=pq/(m-1)$, since the projected Gaussian squared norms are independent with variances $p,q$. [Averaging in noise space](noise-rotation.md) shows precisely what additional contractions buy at fixed solves. For real workloads compare the variance of the **complete connected observable** per unit of full cost, including training, gauge autocorrelation, solution storage and the extra contractions. Fewer right-hand sides alone cannot select the method.
