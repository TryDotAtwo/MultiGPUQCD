# The zero-density equation of state and the limits of a cross-check

[Review](README.md) · [Finite-density pressure](langevin-eos.md) · [Fermion flow](fermion-flow.md) · [SIMULATeQCD production](simulate-production.md) · [MILC](milc-campaign.md)

At zero chemical potential the interaction measure is $I=\epsilon-3p$. The integral method uses

$$
\frac{p(T)}{T^4}-\frac{p(T_0)}{T_0^4}=\int_{T_0}^{T}\frac{I(u)}{u^5}\,du,\qquad
\frac{s}{T^3}=\frac{I}{T^4}+4\frac{p}{T^4}.
$$

Thus a systematic shift in $I/T^4$ over adjacent temperatures can affect the pressure cumulatively and also enter the entropy directly. A reference pressure, correlated fit errors and vacuum subtraction are part of the calculation. A GPU count on the hot lattice cannot account for any of these by itself.

## Following a disagreement across actions and years

1. [Borsányi et al., 2013, Figs. 3–5](https://arxiv.org/pdf/1309.5258) used physical-mass $2+1$ stout staggered quarks. Their high-temperature route used matched half-temperature subtractions, including $48^3\times16$, $64^3\times20$ and $64^3\times24$ ensembles. Around 214 MeV they added a fine $N_t=16$ point and checked the continuum interaction measure with an independently tuned four-stout action containing charm. Its effect there was expected to be small. Agreement there does not remove a charm threshold at higher temperature. They report Blue Gene, QPACE and Wuppertal GPU clusters.
2. [HotQCD, 2014, Fig. 6 and conclusions](https://arxiv.org/pdf/1407.6387) give a continuum HISQ/tree comparison over 130–400 MeV. They attribute the earlier large disagreement to cutoff effects with p4 and asqtad and the earlier lack of a continuum extrapolation. The new interaction measures agree within errors, although the central values above the peak are persistently higher with HISQ. At 400 MeV the pressure difference reaches **about 6%**, still within errors. The entropy difference reaches **about 7%, roughly two standard deviations**. The calculations used a mix of Blue Gene machines, clusters including GPUs at LLNL and Bielefeld, and other facilities. These acknowledgments establish use, without per-ensemble timings.
3. [Bazavov, Petreczky and Weber, §§IV–VI](https://arxiv.org/pdf/1710.05024#page=8) extended HISQ with $m_l=m_s/5$ at high temperature. Above 400 MeV the mass effect in their trace anomaly was unresolved at their statistical precision. The continuum pressure at 500 MeV was about $1.5\sigma$ above the 2013 stout result. Their **5–7%** higher estimates farther up refer to [an earlier 2010 comparison](https://arxiv.org/pdf/1007.2580), a different reference. Their multi-spacing pressure analysis used $N_\tau=6,8,10,12$. The reach to **2 GeV** is an estimate using coarser $N_\tau=4,6$ trace-anomaly data and cutoff corrections. The paper names MILC for simulation and R for analysis.

Neither the later HISQ comparison nor the single-temperature four-stout check independently validates every point of the first curve. The remaining dispersion matters when an integrated pressure is reused as an anchor.

## Changing the active flavours

[Borsányi et al., 2016, Supplement S1–S3](https://arxiv.org/pdf/1606.07494#page=9) use physical masses with degenerate light quarks, four stout steps and both $2+1$ and $2+1+1$ sea content. The cosmological curve spans scales far beyond the lattice data up to about 1 GeV. Thermal matching, a perturbative continuation and the treatment of the bottom threshold in S3 are essential to that extension. JUQUEEN, SuperMUC, Hazel Hen, QPACE and Wuppertal GPUs contributed. The high-temperature curve does not represent a dedicated five-flavour lattice run at every temperature.

[The LATTICE 2021 HISQ update, §§2–4 and Fig. 2](https://arxiv.org/pdf/2110.03606) provides a distinct test of sea charm. The authors reuse MILC zero-temperature ensembles at $m_l=m_s/5$ ($m_\pi\simeq300$ MeV). Finite-temperature aspect ratio is four. Although the setup lists $N_\tau=6,8,10,12$, the pressure comparison shown uses 6 and 8. The charm signal grows above 300 MeV in that analysis. Light masses and discretization still differ from a physical-mass continuum comparison. The mass-dependent Naik coefficient enters the charm operator and its thermodynamic derivatives. See [the mass-dependent stencil](naik-mass.md).

## Wilson quarks and a flow-time limit

A second way to discriminate between explanations is to keep configurations fixed. [WHOT-QCD, 2016](https://arxiv.org/pdf/1609.01417) examined the flowed energy-momentum tensor with improved Wilson quarks and Iwasaki gauge action at $a\simeq0.07$ fm, $m_\pi/m_\rho\simeq0.63$ and nearly physical strange mass. In this fixed-scale approach, $N_t=16$ down to 4 covers about 174–697 MeV. Entropy agreed with their temperature-integration analysis up to roughly 280 MeV, while disagreement appeared around 350 MeV and above. At fixed $a$, higher $T$ also means smaller $N_t$.

[The two-loop reanalysis, Fig. 8 and §VI](https://arxiv.org/pdf/2005.00251#page=35) revisited the heavier-light-quark calculation. Entropy agreed with one-loop matching. The trace anomaly differed at small $N_t$. **Varying use of the continuum quark equation of motion already at one loop** reproduced the main discrepancy. The authors attribute it to cutoff effects of order $(aT)^2$, visible for $N_t\lesssim10$ here, rather than a failure of the two-loop coefficients. Their change of renormalization scale widened the usable flow-time window. Neither taking flow time to zero at fixed spacing nor changing the matching order substitutes for a continuum extrapolation. The [physical-mass proceedings](https://arxiv.org/pdf/1910.13036#page=3) separately label their results preliminary and report low statistics in the 122–146 MeV region.

These paths assign very different work to the machines. Vacuum or half-temperature fields enter the integral method. The flowed tensor requires gauge and fermion evolution and operator matching. An identity valid for the target continuum theory can leave a visible difference at the simulated cutoff. That is a documented qualification on comparisons that use an algebraically reduced observable.
