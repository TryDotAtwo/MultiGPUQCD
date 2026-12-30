# How many solves do density derivatives require?

[Review](README.md) · [The two source paths](taylor-paths.md) · [Trace estimators](trace-estimation.md) · [Contour work](contour-solves.md)

**Eight zero-density solves per noise vector suffice for stochastic estimates of all eight log-determinant derivatives with the exponential prescription.** This is an algebraic result for specified linear combinations. Recovering every trace, matching the noise realization of a particular tree and computing a susceptibility at fixed error are distinct objectives.

## The origins of the counts

[Gavai and Gupta, Sec. III A, Figs. 2–3](https://arxiv.org/pdf/hep-lat/0412035#page=6) group cyclically equivalent trace words. Their directed group Steiner heuristic reaches order eight with 20 inversions and four intermediate storage vectors. The order of traversal matters for storage. Spare branches provide consistency tests. They target separate traces in a binary alphabet of insertions. The Naik stencil can need four independent derivative matrices.

Sec. III B reports a negative result for the deflation strategy considered there. Extra matrix multiplications outweighed the saving. With a volume-based squared residual cutoff the number of CG iterations grew down the tree. A squared residual relative to its starting value kept that number roughly constant. Fig. 5 distinguishes the sensitivity of condensate and pion observables from that of the trace combinations. A stopping rule fitted to the latter cannot be exported to all outputs.

[Gavai and Sharma, introduction and Figs. 4–6](https://arxiv.org/pdf/1112.5428) compare 20 with eight inversions at order eight and estimate about 40 for a conventional tenth order. They change the lattice coupling to **linear** $\mu$. Derivatives above the first of the matrix then vanish. They subtract free zero-temperature contributions at matching spatial volume for orders two and four, and compare higher orders without that subtraction. On $24^3\times6$ the high-temperature second-order results have different cutoff effects. [Later quenched tests, Figs. 3–5](https://arxiv.org/pdf/1411.5449) address continuum behavior after subtraction. Neither comparison makes the finite-spacing operators identical.

[De Forcrand and Jäger, Secs. 2–4](https://arxiv.org/pdf/1812.00869) follow that linear prescription to a complex spectrum. Iterative eigenvalue localization was too expensive. A single contour reuses shifted resolvent traces for multiple moments with few-percent accuracy reported in their study. It needs spectral information to place the contour. Competitive end-to-end cost of a shifted block implementation remained a prospect.

## Same exponential action, a different evaluation

A direct precedent for the triangular recurrence is [Di Renzo and Scorzato, Eqs. (40)–(42)](https://arxiv.org/pdf/hep-lat/0410010#page=21), then [large-order NSPT, Eq. (25)](https://arxiv.org/pdf/1807.09518#page=10). There the expansion is perturbative in the coupling and the reference inverse is free, accessible in Fourier space. [Univariate Taylor propagation on matrices, Sec. 7](https://arxiv.org/pdf/0911.4940#page=7) gives the broader algebra. [A strong-isospin-breaking calculation, Eqs. (12)–(16)](https://arxiv.org/pdf/2603.24420#page=5) uses truncated polynomials for a different parameter. The recurrence transfers to a density expansion. Each solve here still involves the interacting reference matrix.

Use ordinary coefficients $A_j=M^{(j)}(0)/j!$, $R=A_0^{-1}$, a single fixed source $\eta$ drawn with $\mathbb E_\eta[\eta\eta^\dagger]=I$, and nonsingular $A_0$. Matching powers in $M(z)x(z)=\eta$ gives

$$
x_0=R\eta,\qquad x_k=-R\sum_{j=1}^k A_j x_{k-j}.
$$

Contract the coefficients of $M'(z)M(z)^{-1}$ with the same source:

$$
g_k=\eta^\dagger\sum_{j=1}^k j A_j x_{k-j},\qquad
\mathbb E_\eta g_k=k[z^k]\log\det M(z).
$$

The last equality follows from Jacobi's formula. Multiply $g_k$ by $(k-1)!$ for derivative $k$. Inverse trace derivatives use $k!\eta^\dagger x_k$. No inverse of a derivative matrix and no assumption of commutation enter. A formal series suffices. The identities make no assertion about convergence at a desired nonzero density.

| Target through order $n\ge1$ | Solved fields per source | Applications of $R$ |
|---|---|---:|
| Log derivatives, this estimator | $x_0,\ldots,x_{n-1}$ | $n$ |
| Inverse derivatives including order zero, also log derivatives if needed | $x_0,\ldots,x_n$ | $n+1$ |
| Derivatives of $\operatorname{tr}(B(z)M(z)^{-1})$ for known $B$ | Same $x$ through $n$ and a convolution | $n+1$ shared |
| Separate trace words or prescribed noise realizations | The sums need not determine them | Output dependent |

Each solved field can supply all four signed temporal transports. Distribute them to pending vector sums and scalar projections with coefficients $s^j/j!$ for charge $s$. This shares halo data across orders at the expense of live fields and local updates. Each step still depends on the preceding solve. Parallelism over sources, masses with compatible links, configurations and domains can coexist with that dependency. A tree may expose more branches on a short campaign.

## Three checks that change the comparison

**Trace identity is weaker than sample identity.** In application order let $a$ denote $M_1R$ and $b$ denote $M_2R$ here, so $ab\,\eta=M_2R M_1R\eta$. The third derivative above has mixed contribution $-2ab-ba$. [MILC](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L390-L414) uses $-3ba$. Their difference is a commutator with trace zero. Taking $\eta=e_1$, $M_1R=E_{21}$ and $M_2R=E_{12}$ gives different samples. This algebra example rules out deriving replay from cyclicity alone. For proper complex Gaussian noise, the conditional mean-square difference for a change of matrix $C$ of trace zero is $\|C\|_F^2$ by the fourth moment.

**A common residual tolerance need not give a common error.** Define $r_k=\delta_{k0}\eta-\sum_{j=0}^k A_j\tilde x_{k-j}$ using the intended operator and computed fields. The errors $e_k=x_k-\tilde x_k$ obey $e_k=R(r_k-\sum_{j=1}^k A_j e_{k-j})$. Thus a bound on $\|R\|$ and the lower-order errors recursively bound $\|e_k\|$. The induced error in $g_k$ is bounded by $\|\eta\|\sum_{j=1}^k j\|A_j\|\|e_{k-j}\|$ before contraction roundoff. At zero density $M(0)=m_* I+D$ with $D^\dagger=-D$ and real $m_*\ne0$ gives $\|R\|_2\le 1/|m_*|$. The estimate may be very conservative. A preconditioned stopping scalar alone is insufficient.

**The sample budget belongs to the observable.** [HotQCD, p. 7 and Appendix A](https://arxiv.org/pdf/1701.04325#page=7) used 2000 sources for the first trace and 500 for the other operators after examining noise. Sending all 2000 down the deepest branch changes the comparison. For nested source sets of sizes $N_1\ge\cdots\ge N_n$, the log-only schedule uses $\sum_{k=1}^n N_k$ single-RHS solves before stack padding.

### A mixed prescription actually used by HotQCD

The same [p. 7 of the HotQCD study](https://arxiv.org/pdf/1701.04325#page=7) specifies exponential coupling for second and fourth order and linear coupling for sixth order. Its lowest two orders and highest order require different operator sets. The calculation with a single series, $2000+5\cdot500=4500$ solves per mass and configuration in a nested example, does **not** reproduce that full task in general.

For common $R$ and $M_1$ as in the paper, let $a,b,c,d$ now denote $M_jR$ for $j=1,2,3,4$ in application order, without factorial factors. The linear prescription needs $a,\ldots,a^6$. Through exponential order four the additional words, modulo trace cyclicity, are $b,c,d,ab,ac,aab,bb$. Indeed the mixed third-order term can use $-3ab$, and the fourth-order trace is that of $d-4ac-3bb+12aab-6a^4$. All the extra words attach to the linear chain except for the second step of $bb$. This costs **seven** solves per complete source. The remaining first-trace-only sources cost one each. This grouping changes fixed-noise representatives if the original orientations differ.

In the [SIMULATeQCD input convention](taylor-paths.md) one possible complete request consists of the IDs 222222, 3, 4, 5, 23, 24, 223 and 33 with prefix measurements retained. The tree has 14 nodes including the root, seven internal nodes and depth six. For 500 full sources plus 1500 additional independent sources of ID 2 alone the resulting counts are **5000 single-RHS solves** and $2(13\cdot500+1500)/S$ trace reductions for widths dividing both counts. For other widths round each group separately. This is a constructed schedule, conditional on the specified source sharing and matched operators. The study does not report this execution or the independence of two jobs restarted with the same seed. It used four temporal extents for second order and two for the higher orders, regarding the latter continuum extrapolations as estimates.

A log determinant is one ingredient of the pressure. Products require control of repeated noise indices. The ensemble average must precede the logarithm of the partition-function ratio. Sampling error, finite volume and spacing, truncation and overlap remain even with exact solves. The useful cost is time to the stated error including all retained moments, solver work, communication and setup.
