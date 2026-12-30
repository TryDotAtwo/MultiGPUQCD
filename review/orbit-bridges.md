# Combining imaginary-chemical-potential ensembles on center orbits

[Review](README.md) · [Conditioning on the orbit](center-orbits.md) · [Reweighting costs](reweight-counts.md) · [Choosing a measurement](decision-value.md)

For the canonical study, the proposed extensions here refer to [arXiv v1](https://arxiv.org/abs/2604.14117v1). See the [version comparison](replica-derivatives.md) before using the journal notation.

[The 4HEX canonical study, conclusions](https://arxiv.org/html/2604.14117v1) identifies combining imaginary-potential ensembles as an extension. Its actual ensembles are at zero chemical potential. The method below specializes existing multiple-ensemble identities to a center-invariant sampling variable. It is a candidate for testing with retained data, without a claim that it was used in that calculation.

## Relevant evidence, including what was sampled

* [De Forcrand and Kratochvila, Secs. 5–6](https://arxiv.org/pdf/hep-lat/0602005#page=9) sample the imaginary angle with a bias, correct the bias and use Ferrenberg–Swendsen reweighting across temperatures. They use four degenerate staggered flavors, $am=0.05$, $N_t=4$, $N_s=4,6,8$ and seven temperatures. They describe noisy low-temperature histograms. An extended ensemble with changing angle and separate fixed-angle chains have different correlation structure.
* [WHOT-QCD, Eqs. (9)–(14) and Figs. 5–6](https://arxiv.org/pdf/1508.01747) pool configurations with a mixture denominator containing the unknown partition functions. Nine points in $(\beta,\kappa)$ on $8^4$ demonstrate smooth motion of the action-derivative histograms across the covered region. This is direct lattice evidence for the combination rule in another parameter space. It does not establish overlap for baryon sectors.
* [Shirts and Chodera](https://arxiv.org/abs/0801.1426) derive multistate Bennett acceptance ratio estimation (MBAR) via bridge sampling. [Li et al.](https://arxiv.org/abs/2203.01227) give correlated-chain asymptotics and decompose error by contributing chain. Their numerical examples are molecular systems. The weighting identities are transferable, the measured autocorrelation times are not.

## Positive sampling, signed target

Let $F_i$ be the unnormalized density of state $i$ with respect to common gauge measure, with positive determinants on the imaginary axis. Include all action differences if other parameters vary. On a free center orbit $o$ use

$$
A_i(o)=\sum_{h\in\mathbb Z_3}F_i(U_h),\qquad
Z_i=\int A_i(o)\,d\nu(o).
$$

Here $\nu$ counts each orbit once, with the common base measure. Orbit measures can equally be defined by pushforward with a compensating common factor. Forgetting the orientation of a state-$i$ draw samples $A_i/Z_i$. A common positive per-row multiplier on all $A_i$ cancels from the equations, so ratios to the same per-field determinant suffice. Permuting the three orientations changes nothing. **Do not** count the three rotations as independent samples.

Given $n_i$ configurations from each sampled state, set $D(o)=\sum_i n_i A_i(o)/Z_i$. Fix the arbitrary scale of the $Z_i$. The pooled estimator equations are

$$
\widehat Z_j=\sum_{r\ \mathrm{pooled}}\frac{A_j(o_r)}{\widehat D(o_r)} .
$$

For fixed true normalizations the expectation of the sum is $\int A_j\,d\nu$ since the pooled intensity is $D$. Solving for normalizations from the same sample introduces statistical dependence and generally finite-sample bias. For one sampled state 0 the estimate of $Z_j/Z_0$ reduces exactly to the all-row mean of $A_j/A_0$.

A new unsampled positive angle need not be a fitted state. For a **signed or complex** canonical coefficient replace the numerator by the Fourier transform of $A_\theta(o_r)$, keeping exactly the same positive denominator and reference normalization. A real logarithm of the signed target is not an MBAR reduced potential. The transform can be applied before or after the weighted sum for fixed weights. Powers of the ensemble mean and logs must be applied after pooling.

Two nominal sampling windows whose quark angles differ only by $2\pi/3$ have identical orbit densities at fixed strangeness angle and common action. They provide more draws, but no new support on the quotient. An independent chain might still help with slow modes. Candidate new windows should change the orbit distribution in a direction that reduces the target uncertainty. For quantities sensitive to center orientation, condition the entire insertion with its density before taking the orbit sum.

## Source trace and a misleading success criterion

In the pinned PyMBAR implementation [the log weights](https://github.com/choderalab/pymbar/blob/ed40ec3bbef03bb08938ad1a74d459b0d1ab81f7/pymbar/mbar_solvers.py#L597-L609) use a weighted log-sum-exp of $f_i-u_i(o)$, with counts $n_i$, $f_i=-\log Z_i$, $u_i=-\log A_i$. [The solver](https://github.com/choderalab/pymbar/blob/ed40ec3bbef03bb08938ad1a74d459b0d1ab81f7/pymbar/mbar_solvers.py#L1182-L1200) removes unsampled states from the solve and evaluates them afterward, shifting the free-energy reference. [The sample convention](https://github.com/choderalab/pymbar/blob/ed40ec3bbef03bb08938ad1a74d459b0d1ab81f7/pymbar/mbar.py#L70-L75) assumes uncorrelated samples. [Subsampling](https://github.com/choderalab/pymbar/blob/ed40ec3bbef03bb08938ad1a74d459b0d1ab81f7/pymbar/timeseries.py#L726-L772) is separate. A common scalar inefficiency estimated for a convenient observable need not describe a rare Fourier mode.

[The overlap matrix](https://github.com/choderalab/pymbar/blob/ed40ec3bbef03bb08938ad1a74d459b0d1ab81f7/pymbar/mbar.py#L564-L617) is $O_{ij}=n_j\sum_r W_{ri}W_{rj}$ with $W_{ri}=A_i(o_r)/(Z_i D(o_r))$. For unsampled states the columns vanish. Ordering sampled states first gives a block matrix with diagonal blocks $O_{\rm sampled}$ and zero. Its nonzero eigenvalues are **independent of how difficult an unsampled target is**. An apparently good gap $1-\lambda_2$ therefore cannot certify reweighting to that target. A disconnected sampled graph makes relative normalizations unidentified, and an empirically connected graph can hide missing tails.

For a fixed positive mixture, even perfect overlap among sampled states does not remove cancellation in a signed coefficient. For independent importance draws with proposal $q$ and scalar real integrand $B$, Cauchy–Schwarz gives

$$
E_q[(B/q)^2]\ \ge\ \left(\int |B|\right)^2 .
$$

If the available proposals included $q\propto |B|$, equality would hold. Thus the minimal single-draw relative variance in this class for a nonzero integral is $(\int |B|/|\int B|)^2-1$. Condition the integrand first, since opposite signs within a known orbit can cancel exactly. The bound is specific to a fixed integrand and ordinary unbiased importance sampling. It is not a lower bound for arbitrary control variates, stratification or a new representation.

## Implication for a many-node calculation

At fixed trial normalizations the denominator belongs to a row. Each worker can stream its local fields and reduce the state sums for the next update. For $K$ sampled states that is $K$ sums per fixed-point step, with extra curvature information if a different solver uses it. Carrying a full field across nodes for every target is unnecessary when the needed determinant tables are already local. The expensive work may be the missing cross-actions, not the collective. Different masses or lattice actions can invalidate reuse of a reduced spectrum.

Retain contiguous stream contributions, propagate the fitted normalizations and the final signed projection together, and evaluate the long-run variance of the actual target. Additional windows are useful only if the improvement over the best current allocation on the remaining work justifies generating them, computing the cross-weights, waiting for equilibration and repeating the joint analysis. Sign cancellation, unobserved tails and slow evolution inside a window are different failure modes. A better sampled-state gap alone resolves none of them.
