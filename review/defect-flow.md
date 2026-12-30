# Opening a defect to move topology, then restoring the target

[Review](README.md) · [Replica methods](topology-and-replicas.md) · [Two implementations](defect-code.md) · [Cost and autocorrelation](defect-cost.md)

[Bonanno et al., v2](https://arxiv.org/abs/2510.25704v2) use out-of-equilibrium transitions from a lattice with a localized opening to **periodic** pure SU(3) Yang–Mills. The input chain can change topological sector near the opening. The desired result is the susceptibility in the periodic theory. Each trajectory gradually changes the corresponding plaquette couplings, optionally inserting deterministic invertible maps. No permanent boundary buffer is excised from the output. This is a third option alongside long periodic chains and parallel tempering in boundary conditions.

## Why the weighted endpoint has the right measure

Let $X_0$ be sampled from $e^{-S_0}/Z_0$. At step $k$, let $Y_k=F_k(X_{k-1})$ and draw $X_k$ with a kernel preserving $e^{-S_k}/Z_k$ started at $Y_k$. Define
$$
w_k=S_k(Y_k)-S_{k-1}(X_{k-1})-\log|J_{F_k}(X_{k-1})|,\qquad W=\sum_k w_k .
$$
Multiplication by $e^{-w_k}$ changes $e^{-S_{k-1}}dX_{k-1}$ into $e^{-S_k}dY_k$ by substitution. The invariant kernel then preserves that unnormalized measure. Induction gives
$$
\mathbb E[e^{-W}O(X_K)]=\frac{Z_K}{Z_0}\langle O\rangle_K.
$$
The identity covers the purely stochastic protocol $F_k=I$ and the stochastic normalizing flow (SNF). An unweighted collection of final fields need not be equilibrated. Dividing the weighted sum by the sample weight sum is generally consistent with finite-sample ratio bias. [Equations (2.4)–(2.14)](https://arxiv.org/pdf/2510.25704#page=7) motivate the work and dissipated-work diagnostics. [The implementation comparison](defect-code.md) shows why a sum of local increments and a global difference minus heat can be the same calculation.

## What is local and what is learned?

[Sections 2.3 and 4](https://arxiv.org/pdf/2510.25704#page=10) modify plaquettes involving temporal links crossing a cubic defect. The update in the scaling study is one Cabibbo–Marinari heat bath and four over-relaxations over the whole lattice. The SNF adds a local stout-like transformation composed of eight masks per step. Its extra work is confined around a three-dimensional object in a four-dimensional lattice. The authors regard that cost as small against the full update. In a decomposition concentrating the defect on a few ranks, a small global fraction does not guarantee a small maximum rank time.

[Training and interpolation](https://arxiv.org/pdf/2510.25704#page=19) use $16^4,\ \beta=6.0$, defect sides 2–6 and short protocols of 8 or 16 steps. Optimizing separate contributions to the generalized dissipated work avoids keeping the full history for backpropagation. The reported 1,000–2,000 Adam iterations lead to a simple transfer rule. Group weights into nine geometric classes (five at side two), average within class, rescale by the total step count and spline-interpolate against fractional progress. This is a learned regularity for these defects. It is not an invariance theorem for a different action, boundary shape or lattice anisotropy. Training is reusable across the long protocols studied.

## How far did scaling reach?

[Tables 2–3 and Figs. 8–9](https://arxiv.org/pdf/2510.25704#page=25) use $30^4$ at $\beta=6.4,\ a=0.0485$ fm and $34^4$ at $\beta=6.5,\ a=0.0426$ fm, holding the side near 1.45 fm. They compare susceptibility from the weighted periodic endpoint with reference results. At a fixed defect size in physical units, their model keeps the fractional weight ESS roughly constant by taking the number of steps proportional to the defect volume $\sim a^{-3}$ and uses an input spacing term $\sim a^{-2}$. These are **full-update counts**, before the cost of enlarging a four-dimensional field or distributing it across devices.

The [early projection in Sec. 5](https://arxiv.org/pdf/2510.25704#page=27) puts a crossover against periodic local updates near $0.03$ fm for one 600-step choice. It projects from a coarser point using a rapidly growing baseline autocorrelation. Their factor of about three compares SNF with the purely stochastic switching protocol at similar weight quality. Neither comparison is a measured threefold advantage over ordinary periodic simulations.

## The later result changes the status

* [The line-defect study](https://arxiv.org/abs/2310.11979) presented the idea on two-dimensional CP$^{N-1}$. [The early SU(3) study](https://arxiv.org/pdf/2411.00620#page=6) used $\beta=6.40$ on $30^4$. [The conference account of defect SNFs](https://arxiv.org/abs/2601.20708) and the detailed study above belong to the same line of work. [Gradual replica exchanges](https://arxiv.org/abs/2611.34367) use nonequilibrium paths differently, to accept exchanges rather than estimate an observable by a weighted ratio.
* [The October 2026 study, Tables I–III](https://arxiv.org/pdf/2610.20747#page=6) reaches $\beta=6.8$ on $50^4$, about $0.03$ fm. Separate training for each coupling and defect size uses $16^4$, a 16-step training protocol and about 1,000–2,000 gradient steps before transfer. The finest ensemble uses a defect of side six, 1,600 switching steps and 340 updates between starts. It yields about 4,300 measurements with fractional weight ESS $0.351(16)$ and $\tau_{\rm int}(Q^2)=3.6(7)$ in measurement units. For $\beta=6.5$ the estimate is $2.1(2)$ at 12,000 samples, versus $0.9(1)$ at 1,020 in the earlier paper with the same listed step counts. They cannot be treated as one precise universal time, nor do the tables establish identical input histories and analysis windows.
* [Section 4B and Fig. 6](https://arxiv.org/pdf/2610.20747#page=8) compare $\chi$ at fixed cooling radius $R_s/\sqrt{8t_0}\simeq0.918$ by interpolation in the cooling count. The finest uncertainty is about 9%. Their comparison to the extrapolation of coarser periodic results is a physics test. The precise continuum number quoted there comes from earlier work. Standard periodic measurements in Table III stop at $\beta=6.6$ with a very uncertain autocorrelation estimate. The new result demonstrates access to fine fields and a susceptibility with an error bar. A matched timing win on that finest lattice remains a separate question.

[Reconstructing the cost comparison](defect-cost.md) shows what the change from a projected $0.03$ fm to a suggested $0.038$ fm crossover means, and which improvements affect the decision.
