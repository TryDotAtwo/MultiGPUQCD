# When transformed replica exchange buys swaps but little new topology

[Review](README.md) · [PTBC and metadynamics](topology-and-replicas.md) · [Weighted paths from a defect](defect-flow.md) · [Direct proposals](direct-flow.md)

## Separate transport from renewal

For neighboring target densities $p_0,p_1$ and a bijection $f$ of their fields, the proposal
$$
 (x,y)\longmapsto(f^{-1}(y),f(x))
$$
is an involution. Its acceptance ratio before clipping is
$$
 \frac{p_0(f^{-1}y)p_1(fx)}{p_0(x)p_1(y)}
 J_{f^{-1}}(y)J_f(x),
$$
where the Jacobians refer to the relevant volume measures. An exact transport sets this ratio to one. This proves a statement about exchanges. If a label $h_i$ obeys $h_1(fx)=h_0(x)$, the swap preserves the multiset of those labels. Changing it needs a different move.

This distinction predates learned flows. [The 1999 tempered Wilson-HMC report](https://arxiv.org/pdf/hep-lat/9908022#page=2) used charge histories, histograms and mobility to argue for improvement. [Ilgenfritz et al., revised quantitative analysis](https://arxiv.org/pdf/hep-lat/0111038#page=3) explain why increased transitions seen with multiple hopping parameters on $8^4$ did not yield a clear computational advantage in their $10^4$ and $12^4$ comparisons. They include temporal cross-correlations of subensembles, and observe little change of the ordinary autocorrelation scale with $\kappa$ over the relevant interval. A bridge to another slow chain can be a poor use of resources even if states cross it easily.

## Two concrete SU(3) experiments

[Abbott et al., Sec. 2](https://arxiv.org/pdf/2404.11674#page=3) use pure Wilson gauge theory, clover charge $Q$ at Wilson flow time $t/a^2=2$ and invertible learned coupling layers. The figures estimate $\tau_{\rm int}(Q)$ with the independent-draw convention $1/2$. Susceptibility at zero angle involves $Q^2$, which has its own integrated correlation.

| Test | Change in exchange | Work comparison in the paper |
|---|---|---|
| [T-REX, Figs. 1–2](https://arxiv.org/pdf/2404.11674#page=5), $12^4$, $\beta=5.95,6,6.05$, training at $4^4$ | At most $10^{-4}$ on both pairs without transformation, about 15% and 20% with it. Five heatbath hits and two overrelaxation hits per step, swaps every five steps. Estimates from 32 streams of 10k steps and 40 of 4500 respectively. | All three histories mix faster. If all ensembles are needed this helps at fixed heatbath and overrelaxation work when map costs are negligible. Charging all three streams to $\beta=6.05$ alone brings the reported cost back to rough parity. |
| [DR-REX, Figs. 3–5](https://arxiv.org/pdf/2404.11674#page=7), $16^4$, $\beta=6.3$, defect $2^3$, couplings $0,3,6.3$ | Two repair maps act on $8^4$, trained on $10^4$ then $12^4$. No accepted ordinary swaps in $10^5$ attempts on this ladder, versus 23% and 28%. One heatbath and five overrelaxation hits per step, swaps every ten steps. Fig. 5 uses 24 streams of 29k steps. | Seven to eight untransformed replicas can give comparable acceptance. At three replicas the observed target charge mixing again roughly breaks even after charging all updates and **before** paying for the maps. This small defect barely changes intrinsic tunneling. |

Zero observed events do not establish a zero exchange probability. Nor is a ratio to that sparse count a speedup at fixed accuracy. The [later PTBC control](https://arxiv.org/abs/2612.29591) also obtains 23–25% acceptance with a different action-update schedule, 14 replicas, different defect and a cooled $Q^2$ measurement. On the finest reported lattice its cost ratio is $0.84(12)$. Comparing acceptance percentages across these tests would discard the observable, lattice spacing and renewal mechanism.

## An exact diagnostic example

Take $R$ independent equilibrium labels of common variance $\sigma^2$ and mean zero. Each step replaces one uniformly chosen label by an independent draw with probability $a$, then uniformly permutes all labels. Even this ideal permutation cannot improve the rate at which new labels are made. The replica average is an eigenfunction with eigenvalue $\lambda=1-a/R$. The conditional expectation of the next value in any slot is $\lambda$ times the previous average. For a fixed slot the lag-$t$ correlation is therefore $\lambda^t/R$ at $t\ge1$, and
$$
 2\tau_{\rm int}=1+2/a-2/R\qquad(a>0).
$$
With $a=0$ the correlation stays at $1/R$ for every positive lag. An apparently mobile slot can have an infinite integrated time. This is an illustrative exact model, not a fitted description of any of the simulations.

For disjoint replica groups measure the slowest update block plus map, collective, synchronization and nonoverlapped transfer costs. Exact label swaps may exchange metadata if the action and all dependent state follow the placement. A transformed swap still has to materialize the changed fields and handle rejected proposals. For a combination of ensembles with coefficients $b$, use $b^T(\sum_{t=-\infty}^{\infty}\Gamma(t))b$ with the cross-replica covariance matrices. Keeping discarded auxiliary streams in the expense and useful correlated ensembles in the variance can reverse the ranking for the same execution.
