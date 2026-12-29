# How often is a costly spectral measurement worth doing?

[Review index](README.md) · [Rare sectors](rare-sectors.md) · [Autocorrelations](statistics-and-master-fields.md) · [Projector traces](trace-estimation.md)

**Decision.** Before assigning the next device to a faster eigensolver, recover the separation between measurements, what the eigenpairs actually replace and the time correlation of their contribution to the final estimate. A separate analysis of the published spectral-projector example below gives a limit on what can be gained even without knowing that correlation.

## Physics that makes a second eigensystem necessary

[Athenodorou et al., §§2.2–2.3, §3.2 and Figs. 6–10](https://arxiv.org/pdf/2208.08921) study physical $2+1$ flavour finite-temperature QCD. They combine multicanonical sampling with two definitions of susceptibility on the resulting ensembles. Suppressing discretization effects is a reason to spend more per field. At about 430 MeV the reported leading slope ratios relative to the gluonic determination are roughly 0.05 and 0.1 for two choices of spectral threshold $M/m_s=0.3$ and 0.5. The continuum results agree within errors. The paper varies the threshold for controlling the continuum fit. A smaller threshold is not just a numerical performance setting.

In Eqs. 2.10–2.14 the spectral projector is onto modes with $|\lambda|\le M$. The authors compute 200 low eigenpairs of the staggered operator on twice-stout links using PARPACK. One sufficiently complete basis can serve several thresholds. It must extend past the largest required cutoff, including any near-degeneracy. A fixed count copied to another volume gives no such guarantee. A second boundary condition also matters.

* The **bare charge** uses antiperiodic temporal boundary conditions.
* The **renormalization traces** at finite temperature use periodic temporal boundary conditions. Fig. 8 compares normalization using the thermal and corresponding zero-temperature ensembles. A shared gauge field is insufficient to make the two operator spectra interchangeable.

In simplified notation take $A=\mathrm{Tr} P_{\rm P}$, $B=\mathrm{Tr}(\Gamma_5 P_{\rm P}\Gamma_5 P_{\rm P})$ and $C=(\mathrm{Tr}\,\Gamma_5 P_{\rm AP})^2$. Up to known factors, Eq. 2.14 is $\bar A\bar C/\bar B$ in the target measure. On a common biased chain with inverse-bias weights $w$ its log has leading centred contribution

$$
g_i=\frac{w_i A_i}{E[wA]}+\frac{w_i C_i}{E[wC]}
-\frac{w_i B_i}{E[wB]}-\frac{w_i}{E[w]} .
$$

Thus the lag covariance of **this combination** matters. The two spectra can have different optimal measurement schedules. If the normalization is estimated independently or more sparsely, use the actual covariance of the contributing sample means. Log propagation requires nonzero, sufficiently well determined means. It fails as a small-error approximation with unresolved rare sectors.

## A bound for changing the stride

[Owen, §§2–3](https://arxiv.org/pdf/1510.07727) analyzes the choice to evaluate a costly function only after every $k$ updates. Let one step cost one unit and each selected evaluation cost $\theta$. For a fixed stationary scalar contribution with absolutely summable autocovariance $\gamma$, write $L_k=\sum_{j\in\mathbb Z}\gamma(jk)$. Its leading variance at large additive work budget $B_0$ is

$$
\operatorname{Var}(\bar g_k)\simeq (k+\theta)L_k/B_0.
$$

For a **nested** schedule, an upper bound needs no positive-correlation or single-exponential assumption. Split $mn$ measurements at stride $k$ into $m$ interleaved subsequences of length $n$, each at stride $mk$. The full mean averages their means. Convexity of squared error and stationarity bound its variance by the variance of one subsequence. Multiplying by $mn$ and taking the long-chain limit gives $L_k\le m L_{mk}$. For positive long-run variances, the efficiency gain from changing to $mk$ obeys

$$
\frac{(k+\theta)L_k}{(mk+\theta)L_{mk}}\le
\frac{m(k+\theta)}{mk+\theta}\le 1+\frac{\theta}{k}.
$$

The finite-sample comparison used the **same chain span**. The efficiency statement adjusts for different spans at fixed work asymptotically. This argument also applies to a common influence function of a regular estimator. It gives no bound of that form for arbitrary non-nested schedules, adaptive selection based on field values, or changing the estimator. If configurations are already available, charging their generation as new work is wrong. Concurrent generation and measurement may instead be limited by the slower stage, queue depth, storage or device contention.

### Applying the bound without treating different lattices as matched runs

After Eq. 2.14 the authors give a cost near **20 RHMC steps** for the 200-mode calculation on larger lattices. Fig. 6 shows 227 configurations at stride 30 on $36^3\times12$ and 184 at stride 1200 on $48^3\times16$. These are the samples plotted. The paper does not establish a common per-field cost of exactly 20 for both shapes, both boundary conditions together and all outputs. Treat 20 as a one-solve sensitivity case, with the cost unit matched to the step being charged.

| Hypothetical schedule | Share of serial work in one such solve | Ceiling on speedup by removing its cost | Ceiling on efficiency gain from any further integer thinning |
|---|---:|---:|---:|
| $k=30,\theta=20$ | 40% | 1.667 | 1.667 |
| $k=1200,\theta=20$ | 1.64% | 1.017 | 1.017 |

On a *single* problem the ratio $L_{30}/L_{1200}$ would have to exceed $1220/50=24.4$ for the sparser schedule to win. It cannot exceed 40 by the bound, so the largest possible gain for that switch is $40/24.4\simeq1.64$. If both spectra cost 20 and are always measured together, replace 20 by 40. The break-even ratio then drops to $1240/70\simeq17.7$. This is a sensitivity calculation, not evidence for two equal solve times.

A conditional example shows why selecting between just the two observed strides can miss a better action. Under one positive exponential $\gamma(t)=\gamma(0)\exp(-|t|/\tau)$, $L_k=\gamma(0)\coth(k/(2\tau))$. Doubling the stride improves efficiency exactly when

$$
\tanh^2(k/(2\tau))<\frac{\theta}{2k+\theta}.
$$

This follows by the double-angle identity. With $\theta=20$ and $\tau=400$ update units, 60 beats 30 and 600 beats 1200. The illustrative time constant is near the crossing of the two reported schedule lengths, where $\coth(15/\tau)\tanh(600/\tau)=24.4$ (between 400 and 410). This is not an estimate of the chain's autocorrelation. It demonstrates the danger of fixing the candidate set by historical use.

## What the subsequent evidence changes

[Table 3 in the spectral study](https://arxiv.org/pdf/2208.08921) gives $\chi^{1/4}$ at 570 MeV of 8(6) MeV spectrally and 6(6) MeV gluonically. [Bonanno et al., Tables 4–5 and Fig. 6](https://arxiv.org/pdf/2404.14151) addressed the sampling side with tempering and a multicanonical potential, reaching $a\simeq0.0215$ fm. Their gluonic continuum result is 6.2(1.2) MeV, or 6.0(1.5) without the coarsest point. That coarsest point came from the earlier study. They flag a further scale-setting uncertainty on the finest ensemble. The factor five in quoted errors cannot be squared and called a 25-fold speedup. The data, fit, estimator and resource use changed.

At 300 and 365 MeV the earlier spectral comparison to [Borsányi et al.](https://arxiv.org/pdf/1606.07494) reports tensions around 2.5–3 standard deviations after removing the isospin correction. Its comparison to [Petreczky et al.](https://arxiv.org/pdf/1606.03145) additionally rescales a different pion mass using a dilute-gas assumption. A better high-temperature point does not resolve those differences. For choosing a campaign, first ask which uncertainty dominates at the requested temperature. If it is the continuum fit or sampling of entire sectors, even an ideal solve acceleration at stride 1200 can have little effect. If the application measures many observables on pre-existing fields, a reusable eigenspace can be the largest opportunity instead.
