# What did a collapsed spectral interval identify?

[Review](README.md) · [Spectroscopy](spectroscopy.md) · [Matrix bounds](two-time-matrix.md) · [HVP tails](hvp-tail-record.md)

**A spectral functional can be exactly determined despite severe ambiguity in the spectrum.** Before adding inversions, compare the actual kernel with the span of the measured time kernels. This provides a precise interpretation of a recent zero-width example, a worst-case resolution limit, and a way of accounting for noise amplification without choosing an energy grid.

## Read the kernel after all transformations

[DeGrand, Eqs. 55–57](https://arxiv.org/pdf/2612.04614#page=14) starts with a Lorentzian in energy. Set $x=e^{-\omega}$. The calculation truncates a Chebyshev expansion in $x$ and multiplies by $x^{t_{\min}}$. Thus, for a fourth-order polynomial $P_4(x)=\sum_{j=0}^4 b_jx^j$ and exact forward correlator $C(t)=\int x^t d\rho(x)$, the target is
$$
\int x^{t_{\min}} P_4(x)\,d\rho(x)
=\sum_{j=0}^4 b_j C(t_{\min}+j).
$$
This identity needs neither positivity nor discreteness. It even holds for signed integrable spectra. Both signs of the dual inequality can be met with the same coefficients and zero polynomial slack.

* [Fig. 2](https://arxiv.org/pdf/2612.04614#page=16) uses two exponentials and nine consecutive time slices. The rank condition for a finite spectrum also matters here. As noted in footnote 1, $2N+1$ consecutive moments suffice for a positive $N$-atom truth with distinct locations. If $P$ is the monic polynomial with these roots, the data force $\int P^2=0$ under the measure reweighted at the first time. All allowed positive measures then have this support, and a Vandermonde system gives the weights.
* [Fig. 5](https://arxiv.org/pdf/2612.04614#page=19) instead uses a 16-pole model and 13 consecutive times in each window. The calculation of the fourth-order target still needs only five of those times for exact data. This explains collapse even though the preceding $2N+1$ argument is unavailable. Moving the window changes the factor $x^{t_{\min}}$ and hence the target. At positive noise the other eight times can constrain the feasible values of the first five.
* [Figs. 7–10 and closing discussion](https://arxiv.org/pdf/2612.04614#page=22) describe vector-correlator data and difficulties with narrow kernels and robustness of the double-precision implementation. A collapsed interval for the polynomial says nothing by itself about the error of approximating the original Lorentzian.

There is a direct test for **the same 13-moment problem**. Suppose at least 13 distinct interior levels have positive weights. Reweight by $x^{t_{\min}}$. Choose 13 such nodes $x_i$ with cardinal Lagrange polynomials $L_i$ of degree 12. Add weight $\epsilon$ at a new $y$ and subtract $\epsilon L_i(y)$ at each chosen node. All 13 moments remain identical. For sufficiently small positive $\epsilon$ all weights remain nonnegative. The change for a continuous target $f$ is
$$
\epsilon\left[f(y)-\sum_i L_i(y)f(x_i)\right].
$$
For the **weighted Lorentzian before polynomial truncation**, $f(x)=\Delta/[\pi((\Omega+\log x)^2+\Delta^2)]$ with $f(0)=0$. It is not a polynomial, so some interior $y$ changes the answer. Both spectra are discrete. Even if no new support were allowed, adjusting 16 positive weights under 13 constraints leaves a null space. Whether a particular output can see that smaller space depends on its values on the nodes.

Removing the time factor is a larger change. For the **unweighted Lorentzian**, the target relative to the reweighted measure is $x^{-t_{\min}}f(x)$. For $t_{\min}>0$ it diverges at zero. The Lagrange coefficients stay bounded as $y\downarrow0$, so a common small positive $\epsilon$ works and the target has **no finite upper bound** under these moment constraints alone. Each added level has finite energy. A known ultraviolet tail, norm constraint, spectral cutoff or earlier time can change this conclusion. Arbitrary compatible positive measures need not be spectra of a particular microscopic QCD action.

## How large can the ambiguity be?

Normalize the anchor measure to a probability and assume moments through degree $d$ on $[0,1]$. The greatest possible difference in a continuous target $f$ between two distributions with identical moments is
$$
2\min_{\deg P\le d}\|f-P\|_\infty .
$$
This is classical moment-matching duality, see [Wu and Yang, §2.2, Eq. 2.9](https://arxiv.org/pdf/2104.07317#page=15). It is a worst case over possible common data. At a particular measured sequence the range can be smaller. Subtracting $P$ immediately gives the upper bound. For the converse take $d+2$ ordered alternation points of a best approximant and weights proportional to $1/\prod_{j\ne i}(x_i-x_j)$. The leading coefficient of Lagrange interpolation shows their signed sum against any degree-$d$ polynomial is zero. The signs alternate. Normalizing the positive and negative parts separately produces the extremizing distributions.

For example, the **next** unmeasured moment $x^{d+1}$ has worst-case full width $2^{-2d}$, since the monic error polynomial is $2^{-2d-1}T_{d+1}(2x-1)$. With 13 exact normalized inputs this is $2^{-24}$. The number refers to the next moment in absolute units of the anchor. A small absolute width can still be large relative to a very small signal.

For noisy data, let $\phi=(x,\ldots,x^d)$ and suppose a common observation can differ from the true moments by any vector in a symmetric compact convex set $U$. The worst possible full width over observations is
$$
2\inf_{a,b}\left[
\|f-b-a^\top\phi\|_\infty+h_U(a)
\right],\qquad h_U(a)=\max_{u\in U}a^\top u.
$$
Indeed two measures can yield one observation exactly when their moment difference belongs to $2U$. Introduce a multiplier $a$ for equality to a vector in $2U$. The support functions of the two probability measures then give the range of $f-a^\top\phi$, twice the best centered uniform norm. Interchanging maximum and infimum follows from the affine minimax theorem on the compact convex hull of $(\phi(x),f(x))$ and the compact error set, with unrestricted linear multipliers. The formula is an infimum even at a degenerate uncertainty set. For $U=\{Lz:\|z\|_2\le r\}$ the penalty is $r\|L^\top a\|_2$. A confidence statement requires a justified simultaneous $U$ including any random normalization. The formula itself is deterministic.

## What the numerical literature adds

* [Hansen, Lupo and Tantalo](https://arxiv.org/pdf/1903.06476) explicitly choose the desired smearing before reconstructing it, making common targets across volumes possible. [Hashimoto's review, §§4–5](https://arxiv.org/pdf/2609.02239#page=8) discusses why increasing the precision of a Laplace transform gives limited resolution in energy. A time-domain error bar at one smearing cannot be transferred to a sharper one.
* [Bailas, Hashimoto and Ishikawa, Figs. 5–6](https://arxiv.org/pdf/2001.11779#page=13) used charmonium on $32^3\times64$ with $2+1$ Möbius domain-wall flavors, $m_\pi\simeq309$ MeV, 100 configurations and eight source times. Chebyshev elements were precise through $j=11$ in that setup. They report cancellation over four orders of magnitude at $j=12$ and estimates eventually outside the allowed unit interval. A Chebyshev series can approximate the kernel while conversion to measured powers amplifies correlated errors.
* [Del Debbio et al., §§5–7](https://arxiv.org/pdf/2409.04413#page=16) show how a particular prior on smeared spectra recovers the Backus–Gilbert-type central values at matched regularization. Their covariance-based pseudo-data favored plateau selection over the Bayesian prescriptions tested for controlling regularization bias. The approaches share a matrix inversion. This is evidence about those priors and selection procedures, distinct from deciding whether a new measurement has positive expected value.

The operational consequence is to distinguish a missing kernel component from an imprecise measured component. If the discrepancy is entirely in the first, additional identical gauge samples cannot remove it. If the target is already in the span, the full covariance determines which times or combinations need precision. This can change whether the useful next work is a longer measurement, a different source or a smaller reduction error.
