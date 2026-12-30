# Correcting a Wilson loop when the temporal sides share plaquettes

[Review](README.md) · [Measured nonadjacent case](local-controls.md) · [Conditional support](control-support.md) · [Multihit in CUDA](multihit-cuda.md)

The [single-link study, Sec. III B](https://arxiv.org/pdf/2612.44863#page=7) improves the two temporal sides of rectangles at least two spacings apart. At separation one spacing, the two opposite temporal links of each elementary strip occur in a common plaquette. Simply multiplying their individual corrected estimates is no longer justified. Here is an exact joint estimator and a way to apply it without storing an adjoint-by-adjoint matrix. This derivation does not predict a variance gain at that separation.

## Two-block identity

Let $p\propto e^{-S}$ be smooth and positive relative to product Haar measure. At fixed remaining links take disjoint blocks $X,Y$, original outputs $O_X(X)$, $O_Y(Y)$, and vector fields $F_X(X),F_Y(Y)$ taking values in their respective output spaces. They may also depend on the fixed remainder. Write
$$
B_X=p^{-1}\sum_a D_X^a(pF_X^a),\qquad
B_Y=p^{-1}\sum_b D_Y^b(pF_Y^b)
$$
for invariant derivatives, absorbing the control coefficients into $F$. For any fixed real bilinear contraction $\Phi$ of the outputs, replace the raw contraction by
$$
\boxed{\ \Phi(O_X+B_X,O_Y+B_Y)
-\sum_{a,b}(D_X^aD_Y^b S)\,\Phi(F_X^a,F_Y^b)\ } .
$$
The two cross terms with just one $B$ integrate to zero. Integrating $B_X$ by parts in $\Phi(B_X,B_Y)$ leaves $-\sum_a\Phi(F_X^a,D_X^a B_Y)$. The only $X$ dependence in $B_Y$ comes from $-D_Y^b S$, so this has precisely the expectation of the subtracted term. The identity holds conditionally on the rest and permits matrix multiplication in the original order. A field that itself reads the opposite block requires differentiating that dependence too.

Equivalently the correction applies the two operators $O_i+\sum_a D_i^a(F_i^a\,\cdot)$ in succession to the density and divides by $p$. When the log density is additive across the two blocks the cross term vanishes exactly. For more blocks in this restricted setting the product rule gives a sum over set partitions. A singleton contributes $O_i+B_i$, while a nonsingleton block contributes the joint derivative of $\log p=-S+\mathrm{const}$ contracted with the respective $F_i$. This follows inductively by inserting a new block index either as its own factor or by differentiating a preexisting log-density derivative. Under pair interactions only, the surviving partitions are matchings and isolated vertices. For Wilson plaquettes each term contains at most two temporal links.


## An elementary strip in the pure Wilson theory

Take SU($N$), $S=-\beta\sum_P \operatorname{ReTr}P/N$ up to a constant, with no repeated links or short periodic identifications of faces. At time $t$ let $U,V$ be the two **forward** temporal links and $W_t$ the spatial link from the first to the second column. A matrix $M$ carrying the open upper path one slice above is mapped to $U M V^\dagger$. The only part of the action involving both links is
$$
-\frac{\beta}{N}\operatorname{ReTr}(AB),\qquad
A=U W_{t+1}V^\dagger,\qquad B=W_t^\dagger .
$$
Use anti-Hermitian generators with $\operatorname{Tr}(T_aT_b)=-\delta_{ab}/2$, $D^a U=T_aU$ and $D^b V^\dagger=-V^\dagger T_b$. Take $F_X^a=c_x T_aU$, $F_Y^b=-c_y V^\dagger T_b$ with real constants (or functions only of the frozen links). Denote the two individually corrected outputs by $\widetilde U,\widetilde V^\dagger$. The mixed derivative is $+\beta\operatorname{ReTr}(T_a A T_b B)/N$. Thus the **two** minus signs in the subtracted term and the derivative of the dagger yield
$$
K_t(M)=\widetilde U M\widetilde V^\dagger+
\frac{\beta c_x c_y}{N}\sum_{ab}
\operatorname{ReTr}(T_a A T_b B)\,T_a Z T_b,\qquad Z=U M V^\dagger.
$$
Use the original links in $A,B,Z$ and in all forces. Start at $M=W_T$, apply $K_{T-1},\ldots,K_0$ in that order, and take $\operatorname{ReTr}(M W_0^\dagger)/N$. Given all other links, these distinct temporal pairs are independent, because each temporal plaquette belongs to just one time layer. Conditional expectation can therefore replace one map at a time. No step projects a corrected matrix back to SU($N$).

## Removing the color-index double sum

With $J(A,B;Z)=\sum_{ab}\operatorname{Tr}(T_a A T_b B)T_a Z T_b$, completeness gives
$$
J(A,B;Z)=\frac14\left[A\operatorname{Tr}(B Z)
-\frac{ABZ+ZBA}{N}+\frac{Z\operatorname{Tr}(BA)}{N^2}\right].
$$
Indeed $\sum_a\operatorname{Tr}(T_a X)T_a=-(X-I\operatorname{Tr}(X)/N)/2$ contracts the first generator. Applying $\sum_b T_b X T_b=-(I\operatorname{Tr}(X)-X/N)/2$ and the first identity contracts the second. Conjugating **only the trace** in the scalar coefficient gives the required sum as
$$
\tfrac12[J(A,B;Z)+J(B^\dagger,A^\dagger;Z)] .
$$
Taking the real part of the full output matrix would give a different observable.

This representation propagates one full complex $N\times N$ matrix per open path at a time partition. A parallel prefix over independently prepared temporal segments would instead compose linear maps on $N^2$ components, potentially $N^4$ complex entries per segment. Which pays depends on segment reuse, available parallelism across starts and the critical path. Compare with raw loops, independent spatial or temporal source averaging and a **joint** conditional update at the same separation. An improvement in a large-distance loop does not predict a gain here.

Improved actions with longer loops, fields using updated neighbors, determinant forces, smeared temporal paths and repeated windings can all break the two-column factorization. The operative test is the joint support of the observable, fields and action. A failed test leaves the original measurement available. The corrected first moment alone gives no guarantee on the variance or on a ratio of noisy ensemble means.
