# Which staggered eigenmodes are being reweighted?

[Review index](README.md) · [Mass derivatives](topology-response.md) · [Measurement cadence](spectral-cadence.md)

Computing more eigenvalues can expose a modelling ambiguity even if every eigensolve is numerically exact. A useful distinction is between a **specified** finite-spacing estimator and the physical interpretation of the modes it selects.

## Follow the index through the determinant

[Borsányi et al.](https://arxiv.org/pdf/1606.07494#page=5) correct the suppression of nonzero topology by restoring continuum mass factors for would-be zero modes. [Kovács](https://arxiv.org/pdf/1711.03911) separates this correction from integration between sectors. In the [conference study, Eq. 5](https://arxiv.org/pdf/2312.14660#page=4) of electromagnetic effects, the explicit product for one staggered operator is over $2|Q|$ conjugate **pairs**. At $n_f$ identical flavours and equal positive mass $m$, a selected pair contributes

$$
r_j(m)=\left(\frac{m^2}{m^2+\lambda_j^2}\right)^{n_f/4}.
$$

There is a counting discrepancy worth resolving before implementing the expression. [Brandt et al., HTML Eq. 6](https://arxiv.org/html/2409.00796v2#S2.SS4) and [JHEP 12 (2024) 228, Eq. 2.6](https://inspirehep.net/files/051bc17cbf0cb9d2b4af38b1e6674110#page=7) write a product over $4|Q|$ indices **and** both signs, followed by a product over $2|Q|$ pairs. With the indicated real magnitudes, taking both signs at each index produces one pair per index, so the two printed products are not generally equal. For $|Q|=1$, one flavour and equal magnitudes $\lambda_j=m$, they give $1/2$ and $1/\sqrt2$, respectively. The required four tastes per unit charge, conjugate pairing, the earlier conference expression and [Ding et al., Appendix C](https://arxiv.org/pdf/2611.09150#page=11) support the **second** convention. Equivalently use four signed modes per charge without another product over signs. The formula discrepancy does not establish how any production code counted them.

For several flavours with different charges in a background magnetic field do not assume identical spectra. Distinguish the explicit mass derivative at fixed field from the derivative of a mass-dependent choice rule. In particular, a stochastic trace, reweighted measure and mass insertion have to refer to the same set of pairs.

## Where selection matters

The [published study, Figs. 4–5 and §3.2](https://inspirehep.net/files/051bc17cbf0cb9d2b4af38b1e6674110#page=11) uses physical-mass stout-improved staggered quarks. At $36^3\times12$ and $eB=0.8\ {\rm GeV}^2$, examples at 112 and 212 MeV show poor and clear separation, respectively, by magnitude and taste-singlet chirality. This is evidence about those examples, not a universal temperature threshold. They draw alternatives from a wider spectral window. At 112 MeV and $eB=0.5\ {\rm GeV}^2$ the absolute susceptibility is sensitive to the window at finite lattice spacing, while the ratio to zero field is much less sensitive within their errors. A cancellation for this ratio need not hold for the absolute susceptibility, its mass derivative or another field.

A constructive illustration uses two identical light flavours so $r_j=m/\sqrt{m^2+\lambda_j^2}$. On a unit-charge configuration, four candidate pairs can have factors $1/2,1/2,3/4,1/3$ at a reference mass. Each corresponds to a positive $\lambda_j=m\sqrt{r_j^{-2}-1}$ held fixed under differentiation. Either the first two or the last two selected pairs give weight $1/4$. Yet the log-mass correction to the score is $\sum(1-r_j^2)$, equal to $3/2$ or $191/144$. Thus a check of the weights alone misses a difference of $25/144$ in the score. With only $Q^2=0,1$ and the same example on every nonzero field, the two estimated susceptibilities agree at that mass but their log derivatives differ by $(1-p)25/144$ for weighted nonzero fraction $p$. This is an algebraic illustration with no strange-sector change.

## Two diagnostics using an existing spectrum

The following are derived options for a specified sensitivity analysis. They do not infer physical probabilities of mode identity.

**Remove auxiliary subset noise when the design is known.** Suppose a diagnostic draws $k$ distinct conjugate pairs uniformly from $K$ candidates, independent of the light mass, and accumulates the weighted numerator and denominator separately. Define $E_{j,l}$ as the mean product for $l$ selected among the first $j$. Then

$$
E_{j,l}=(1-l/j)E_{j-1,l}+(l/j)r_j E_{j-1,l-1}.
$$

Use $E_{j,0}=1$, entries with $l>j$ zero, and update $l$ downwards. Conditioning on the inclusion of item $j$ proves the formula. The result is $e_k(r)/\binom Kk$, with $e_k$ an elementary symmetric polynomial. This is the normalized version of a classical recursion, see [Chen and Liu, §2, method 2](https://www3.stat.sinica.edu.tw/statistica/oldpdf/A7n44.pdf) and the fixed-size subset calculation in [Kulesza and Taskar, §3](https://www.alexkulesza.com/pubs/kdpps_icml11.pdf). All prefix windows can be processed in $O(Kk)$ work and $O(k)$ state, excluding the eigenproblem. Positive terms avoid cancellation, though very small products can still require scaling.

The same recurrence on $r_j^2$ gives the weight's second moment. For the first derivative, propagate $\partial_u E$ with the product rule, $u=\log m$. The average weighted score equals $s_{\rm original}E_{K,k}+\partial_u E_{K,k}$. For a common subset across flavours multiply factors **inside** the recursion. For independent flavour selections factorize the averages. Constrained quartets, nonuniform weighting, a window expressed in signed modes or shared random choices need the actual joint rule. In particular, the paper's statement about random modes does not by itself specify a uniform paired design. Conditioning removes that selection noise for linear sums. A ratio of conditional sums is not the expectation of a finite-sample ratio.

**Bound sensitivity without probabilities.** If every allowed choice on field $i$ has positive weight in $[l_i,h_i]$, the weighted charge mean $\sum w_iY_i/\sum w_i$ obeys sharp bounds under independent per-field choices attaining the extrema. For uniform eligibility over subsets the smallest product uses the $k$ smallest factors and the largest uses the $k$ largest. To test an upper bound $z$, compute

$$
F(z)=\sum_{Y_i>z} h_i(Y_i-z)+\sum_{Y_i\le z} l_i(Y_i-z).
$$

Every attainable mean is at most $z$ exactly when $F(z)\le0$. Indeed, multiply by the positive denominator and maximize each term. The unique root is the upper endpoint. Exchange $l$ and $h$ for the lower endpoint. Sorted sector values and cumulative sums suffice. Shared rules across configurations can tighten these bounds. Signed reweighting invalidates the positivity argument. For two separate ensembles a positive lower bound on the denominator is necessary for a finite upper bound on the ratio. The interval from independently extremizing both ensembles can be conservative for a shared rule.

These calculations use fields and modes **already available** for the window in question. They do not bound the effect of a sector never sampled or of candidates outside the window. If admissible choices change the decision, distinguishing information could come from chirality, finer spacing or a matched alternate discretization. Repeating a well-converged eigensolve with the same operator cannot resolve the interpretation. Conversely a tight sensitivity range for the actual observable can remove a reason to extend a spectral calculation solely to average over more random selections.
