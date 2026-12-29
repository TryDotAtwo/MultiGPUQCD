# How many configurations survive a change of sea action?

[Review index](README.md) · [Spectral cadence](spectral-cadence.md) · [Thermal topology](thermal-topology.md) · [Correlated samples](statistics-and-master-fields.md)

The effective count in a domain-wall to overlap calculation can mean the reciprocal of the largest normalized weight, an inverse quadratic concentration, or the information carried about a specific observable. These can differ enough to change whether generating more gauge fields or doing more work on each field is preferable.

## Why this matters physically

[JLQCD, Phys. Rev. D 103, 074506, §II and Figs. 1–3](https://link.aps.org/pdf/10.1103/PhysRevD.103.074506#page=6) ([preprint](https://arxiv.org/pdf/2011.01499#page=5)) study two-flavour thermal QCD using Möbius domain-wall (MDW) sea quarks. The calculation names IroIro++, Grid and Bridge++. The main lattice spacing is about 0.074 fm, $L_s=16$, with stout links and a scaled Shamir kernel. Their “overlap” (OV) treats kernel modes below 0.24 in absolute lattice units exactly, retaining the finite approximation elsewhere. The 40 low **Dirac** modes stored every 100 trajectories are a different set. At 220 MeV the lowest spectral bin shows a pronounced peak with overlap valence on the uncorrected sea. Reweighting the determinant changes the interpretation. A faster valence solve alone could improve the precision of the wrong comparison. The meson and baryon correlators in this study use MDW without this reweighting.

## Trace the statistic through its citations

* [The journal Eq. 3 and Table I](https://scoap3-prod-backend.s3.cern.ch/media/files/61485/10.1103/PhysRevD.103.074506.pdf#page=4) and [the preprint pp. 6–7](https://arxiv.org/pdf/2011.01499#page=6) print $\langle R\rangle/R_{\max}$. For an arithmetic mean of nonnegative weights on the same sample with positive maximum this is at most one. The table includes $93(2)$ on $32^3\times12$ at mass 0.01 and $2(1)$ on $48^3\times12$ at 0.005. These are different masses and volumes. The statement of more than 20,000 trajectories for each ensemble also has exceptions in the table, including the latter row at 10,900. The paper describes 1,000-trajectory bins.
* Following their earlier study leads to [Tomiya et al., §II C, Eqs. 15–16 and Table I](https://arxiv.org/pdf/1612.01908#page=13). Eq. 15 again prints the mean-like notation. Eq. 16 replaces the denominator by the **weight on the field maximizing the product** of the particular observable and the weight. If the numerator is common, the second ratio is at least the first for each sample with positive denominators. The last row has central values 8(10) and 7(1). The uncertainties are large. A resampling or reporting convention would matter for interpreting such central values. The [publisher's note](https://link.aps.org/pdf/10.1103/PhysRevD.96.079902) corrects a scale-setting equation.
* Ref. 64 there, [Ogawa and Hashimoto, Eq. 4.6 and Fig. 3](https://arxiv.org/pdf/hep-lat/0505017#page=10), uses the **sum** of the weights divided by their maximum and separately plots the result divided by the configuration count. They were reweighting a truncated determinant on quenched fields. This supplies a plausible count convention for the later tables. It does not recover the analysis code, binning level or handling of noise in each entry.

Under the sum interpretation the second ratio can exceed the sample size if the weight selected by the observable is below average. A row of the older study ($32^3\times12$, $\beta=4.23$, $ma=0.0025$) has 195 fields, $16(2)$ and $255(31)$. The latter number is possible for that second definition. It cannot be treated as a count of independent gauge fields.

## Sharp conditional bounds from a single count

Here is what could be inferred if one had an exact unbinned count of the first kind. Set $p_i=R_i/\sum_j R_j$, $k=1/\max p_i$ and $N_2=1/\sum_i p_i^2$ for $N>1$. With $d=\lfloor k\rfloor$,

$$
\frac{k^2}{d+(k-d)^2}\ \le\ N_2\ \le\
\frac{k^2(N-1)}{N-1+(k-1)^2}.
$$

To make the sum of squares largest, transfer weight from smaller positive entries to larger ones up to the cap $1/k$. This fills $d$ entries at the cap and leaves at most one partial entry. To make it smallest, fix one entry at the cap and share the remainder equally by convexity. Both endpoints are attainable with nonnegative weights. For strictly positive weights the packed endpoint may only be approached.

For illustration, take the reported central value **as if** $N=195,k=16$ exactly. Then $16\le N_2\le49664/419\simeq118.5$. This is a conditional range, without propagation of table errors. Holding a second weight fixed could narrow it. It is not an uncertainty interval on the axial susceptibility. For an observable in $[a,b]$, deleting any set of $m$ fields of total weight $q<1$ changes the weighted mean by at most $(b-a)q\le (b-a)\min(1,m/k)$, by writing it as a mixture of the two subset means. A time block can have far more leverage than one configuration. This bound needs a justified range for the observable.

## What to carry into a performance comparison

For the actual ratio $\widehat\theta=\sum_i R_i O_i/\sum_i R_i$, the exact change on deleting a block $B$ is

$$
\widehat\theta_{-B}-\widehat\theta
=-\frac{\sum_{i\in B}p_i(O_i-\widehat\theta)}{1-\sum_{i\in B}p_i}.
$$

Thus even a field with the largest $R_i O_i$ can have zero influence if $O_i=\widehat\theta$. Under stationarity, a joint central limit theorem, finite long-run variance and a positive mean denominator, the asymptotic variance per $N$ samples is

$$
\mathrm{Var}(\widehat\theta)\simeq
\frac{1}{N(E R)^2}\sum_{\ell=-\infty}^{\infty}
\mathrm{Cov}(Y_0,Y_\ell),\qquad Y_i=R_i(O_i-\theta).
$$

Use the measured numerator and denominator jointly, including noise in the estimated weights. If both are stochastic, their product needs the correct conditional expectation. The ratio itself can have finite-sample bias. Neither the maximum weight nor $N_2$ determines the influence series. The 2021 authors explicitly report anticorrelation and errors smaller than the simple count would suggest.

For distributed work retain joint block sums of numerator, denominator and relevant cross-observables in stream order, together with actual costs and measurement cadence. Such summaries suffice for the stated block-deletion calculation at that resolution. They cost far less communication than transporting eigenvectors. They cannot identify slower unobserved modes or repair missing support. Rank configurations by uncertainty of the specified result at fixed total resources only after distinguishing estimator noise from poor overlap of the gauge measures.
