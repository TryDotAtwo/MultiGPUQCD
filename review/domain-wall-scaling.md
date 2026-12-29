# Can one scale the auxiliary domain-wall columns independently?

[Review index](README.md) · [Fifth-dimensional physics](fifth-dimension.md) · [Bridge++ trajectories](bridge-trajectories.md) · [Solver stopping rules](overlap-accuracy.md)

There are two different uses of $\alpha$ here. Scaling the argument in a finite sign approximation can change the four-dimensional operator. **Neff's change of variables** fixes that approximation, including its coefficients and length. It can still change the work of solving for the same propagator. One normalization cancels it completely. In another, the condition-number problem has useful structure even if every auxiliary column is allowed its own scale.

## What has been tried

* [Neff, 2015, Eqs. 9–11, Fig. 1 and table](https://arxiv.org/pdf/1501.04950#page=3) used three $16^3\times32$ MILC fields, colour and spin sources and CG on normal equations. The tabulated improvements of 17–25% are based on iteration counts relative to $\alpha=1$ with optima in 0.4–0.6 in those cases. The paper revises the earlier conclusion about Zolotarev coefficients after changing the Schur normalization. It reports sensitivity to their order, with the smaller values on the walls. The much larger prospective combined acceleration is a projection.
* [Chen, Kanamori, Matsufuru and Neff, 2026, §§3.1–4, Figs. 1–6](https://arxiv.org/pdf/2602.14454#page=8) studied quenched plaquette fields at $\beta=6.0$ on $16^4,32^4$ and 5.7 on $16^4$. The scans include $(b,c)=(1.5,0.5),(1,1)$, $L_s=8,16$ and bare masses 0.001–0.01. Fig. 5 uses only $L_s=8$. At 6.0 link smearing **and** $M_0$ differ between the unsmeared (1.8) and three-step stout (1.0) cases. A comparison at fixed lattice mass across couplings also changes physical mass. The report gives about 20–40% improvement in convergence for the lightest mass and stronger mass dependence on the larger lattice at 6.0. Finite volume is one candidate explanation.
* There was one process on one Pegasus H100, with OpenACC Bridge++. The single-precision CGNR study specifies $|r|^2<10^{-14}$. Figs. 3–4 use double-precision restarted Lanczos on the normal matrix at mass 0.001. Normalizing by the corresponding result at unit scale reduces the apparent configuration spread for the three fields shown. There is no measurement here of time to an accepted mixed-precision solve across nodes.
* [Neff's May follow-up, p. 6 and refs. 1–2](https://arxiv.org/pdf/2605.29377#page=6) cites both papers, works the $L_s=4$ relation through the overlap map and **already proposes separate column scales**. Equal scales worked best in the reported tests. The note gives no exhaustive optimality claim or detailed search over unequal scales.
* The [Bridge++ 2.1.0 release notes](https://bridge.kek.jp/Lattice-code/source.html) list the improved operator in corelib and Accel. A public HMC source snapshot has [a unit default](https://github.com/i-kanamori/LQCD-DWF-HMC/blob/8a9a0235a3a61a48f348df0fff025df57a332c6a/src/lib_alt_Accel/Fopr/afopr_Domainwall_5din_eo-tmpl.h#L294-L305), [scale-dependent fifth-axis factors](https://github.com/i-kanamori/LQCD-DWF-HMC/blob/8a9a0235a3a61a48f348df0fff025df57a332c6a/src/lib_alt_Accel/Fopr/afopr_Domainwall_5din_eo-tmpl.h#L438-L475), [scaled bulk and separate chiral wall terms](https://github.com/i-kanamori/LQCD-DWF-HMC/blob/8a9a0235a3a61a48f348df0fff025df57a332c6a/src/lib_alt_Accel/BridgeOpenACC/src/mult_Domainwall_5din_eo_openacc-inc.h#L157-L218) and [a left-normalized operator](https://github.com/i-kanamori/LQCD-DWF-HMC/blob/8a9a0235a3a61a48f348df0fff025df57a332c6a/src/lib_alt_Accel/Fopr/afopr_Domainwall_5din_eo-tmpl.h#L792-L802). A [four-node sample log](https://github.com/i-kanamori/LQCD-DWF-HMC/blob/8a9a0235a3a61a48f348df0fff025df57a332c6a/submit_miyabi/submit_4node.sh.o1137366#L149-L184) actually uses one. Support, a preferred default and use in a run are separate observations.

## Which transformations survive elimination?

Write $P$ for the unitary chiral permutation and $\Pi_j=P E_j P^\dagger$ for the orthogonal projectors onto its column groups. Index the physical group by 0. With finite real $t_j$, $t_0=0$, set

$$T(t)=\sum_j e^{t_j}\Pi_j,\qquad D_t=D T(t).$$

For a common positive scale set $t_{j>0}=\log\alpha$. This follows directly from [Chen et al., Eqs. 13–17](https://arxiv.org/pdf/2602.14454#page=6), $D_\alpha P=D P A$, $A=\mathrm{diag}(1,\alpha,\ldots,\alpha)$. The text after Eq. 22 prints $P A^{-1} P^\dagger$ on the right of $D$. That reciprocal disagrees with Eqs. 13–17 and with the bulk multiplier in the source. The cancellation discussed there works with either convention.

For a fixed physical embedding $b_5$, $D_t z=b_5$ gives $x=Tz$, so $(P^\dagger x)_0=(P^\dagger z)_0$. Other fields, including mid-plane quantities and sources defined in terms of the matrix itself, need their own maps. For a fixed common $T$, its determinant cancels between physical and Pauli–Villars determinants. This fact alone says nothing about a force implementation, a rational approximation interval or a fixed pseudofermion's energy.

Take **four-dimensional** parity, invertible diagonal blocks and a nonsingular system. $T$ preserves parity and $D_{ij,t}=D_{ij}T_j$ where the subscripts $i,j=e,o$ here denote parity restrictions. Substitution gives

$$S=I-D_{ee}^{-1}D_{eo}D_{oo}^{-1}D_{oe},\quad
u=D_{ee}^{-1}(b_e-D_{eo}D_{oo}^{-1}b_o),\quad
S_t=T_e^{-1} S T_e,\quad u_t=T_e^{-1}u.$$

For $I-D_{eo}D_{oo}^{-1}D_{oe}D_{ee}^{-1}$ both the operator and reduced RHS are **identical** after cancellation. If the implementation eliminates those factors and the rest of its path is unchanged, there is zero information to gain by scanning the scales. The left-normalized $S_t$ keeps the eigenvalues of $S$ but can change singular values. CG on normal equations sees $\kappa_2(S_t)^2$.

For an iterate $z_e$, the original Schur residual is $T_e(u_t-S_t z_e)$. Its relative norm can be amplified by up to $\kappa_2(T_e)$ relative to the transformed relative residual. A normal-equation residual also involves a singular-value factor. Reconstruct the odd sites and check the requested system in its own norm before crediting an improvement.

## A test for untying the scales

The following is a derivation for this review. Related matrix-scaling work predates these QCD studies. [Balakrishnan and Boyd, §1 and refs. 12–13](https://stanford.edu/~boyd/papers/pdf/snorm.pdf) study the largest singular value under diagonal similarity, including existence issues. Here the blocks are prescribed by the physical map and **both** extreme singular values matter. Suppress the parity subscript on $T$.

1. $f(t)=\log\kappa_2(S_t)$ is convex jointly in the log scales. For any real direction $h$, put $H=\sum h_j\Pi_j$. For fixed unit $u,v$, $u^\dagger e^{-zH}S_t e^{zH}v$ is analytic and bounded on the unit strip $0\le\Re z\le1$. The imaginary factors are unitary. The boundary bounds are $\|S_t\|_2,\|S_{t+h}\|_2$. Hadamard's three-lines inequality and a supremum over $u,v$ give log convexity of the norm. Apply the same argument to $S^{-1}$ and add.
2. For a normalized simple singular pair $S_t v=\sigma u$, the derivative of $\log\sigma$ in coordinate $j$ is $\Re[u^\dagger(S_t\Pi_j-\Pi_j S_t)v]/\sigma=\|\Pi_j v\|^2-\|\Pi_j u\|^2$. Thus the gradient of $f$ has entries
$$g_j=\|\Pi_j v_{\max}\|^2-\|\Pi_j u_{\max}\|^2-\|\Pi_j v_{\min}\|^2+\|\Pi_j u_{\min}\|^2.$$
3. At an interior optimum with one shared auxiliary scale, only $\sum_{j>0}g_j=0$ is required. If the **vector** on the free coordinates vanishes, that point is globally optimal for this metric even among independent scales. If it does not, the negative free gradient gives strict descent for a sufficiently small step. For linear ties use the projection onto feasible directions. At multiplicities the directional derivative is the maximum of the corresponding pair differences over normalized matched singular pairs in the two extreme spaces. Indeed the derivative of the top singular value is the top eigenvalue of the compressed Hermitian first variation of the singular-value dilation, and the bottom positive one takes the minimum. Equivalently test inclusion of zero in the projected convex hull. A single arbitrary vector in a repeated space cannot certify descent.

A useful distinction already occurs for a three-group linear map $S e_0=e_1$, $S e_1=M e_2$, $S e_2=e_0$ with $M>1$. For $T=\mathrm{diag}(1,a,b)$ the singular values are $1/a,Ma/b,b$. With $a=b$ their best ratio is $M$, attained at one. With $a=M^{-1/3}, b=M^{1/3}$ the ratio is one. This counterexample only excludes a proof based on the similarity form alone. It does not exhibit such a QCD field.

## When is there a finite search region?

A bound for **conditioning** can be derived without a universal interval. Let $K$ be a certified upper bound from a feasible incumbent and $B$ any upper bound on the smallest absolute eigenvalue of $S$ (even an upper bound on $\|S\|_2$ suffices). If $\kappa_2(S_t)\le K$, then $\|S_t\|_2\le K B$ since $\sigma_{\min}(S_t)\le\min_i|\lambda_i(S)|$. On each nonzero block choose any certified $0<c_{ij}\le\|\Pi_i S\Pi_j\|_2$. One nonzero action on a unit input in group $j$ projected to group $i$ suffices in exact arithmetic. Therefore

$$c_{ij}\exp(t_j-t_i)\le K B,\qquad t_j-t_i\le\log(KB/c_{ij}).$$

Draw a directed edge $i\to j$ for each such bound. Paths out of group 0 give upper bounds, paths back give lower bounds. Strong connectivity makes the sublevel bounded after fixing $t_0$. Closedness then gives attainment. Missing paths in a partial graph give no corresponding bound. If one knows the **full** graph is reducible, simultaneously order its strongly connected components to make $S$ block upper triangular. Its inverse has inverse diagonal blocks. The norm of each full matrix bounds all its diagonal compressions. Componentwise scalar shifts decreasing along the upper triangular edges can drive every off-component block of both matrices to zero without changing the diagonal blocks. A global shift restores $t_0=0$. The infimum is consequently that of the block-diagonal problem, which can require a limiting sequence in the full problem. This reduction assumes independent log scales, without range or tying constraints.

## Consequence for a distributed solver

Right singular vectors may already be present from a normal-operator spectral study. Their left partners follow from $S_t v/\sigma$. All layer weights can share a packed reduction across the participating ranks. This still costs field reads, any missing applications and temporary storage. Ritz estimates are evidence with errors, not certificates of extremality. For near multiplicities, uncertain gaps or a small projected gradient, the sign can be unresolved.

The theorem gives a way to interpret existing spectra. It gives **no convexity of iterations, wall time or observable error**. Eigenvalue clustering, source overlaps, extra precision corrections, kernel fusion and interconnect latency can overturn that ranking. Keep the unscaled route and the best compatible measured plan. A new spectral calculation solely for tuning needs enough remaining solves and enough chance of changing that plan to repay it. No test in the cited sources settles that trade for unequal scales on distributed dynamical ensembles.
