# Trajectory length can reverse a comparison

[Review](README.md) · [HMC and determinant splits](hmc.md) · [Recycled measurements](recycling-hmc.md) · [Gauge-fixed acceleration](soft-gauge.md)

## What survives from the harmonic calculation

With a fresh momentum at each start and an exact oscillator flow, a standardized position evolves as $q'=q\cos(\omega T)+\xi\sin(\omega T)$, with independent unit Gaussian $\xi$. For independent lengths redrawn per trajectory the lag-one eigenvalues of $q$ and $q^2-1$ are $\mathbb E\cos(\omega T)$ and $\mathbb E\cos^2(\omega T)$ respectively. Their correlations at lag $j$ are the corresponding $j$-th powers. A fixed angle near $\pi$ can make a mean look excellent and a second moment mix arbitrarily slowly. At $\pi$ the chain just flips the sign. A spread in lengths can remove that resonance at the price of some well-matched trajectories.

[Kennedy and Pendleton, Secs. 7.1–7.2](https://arxiv.org/pdf/hep-lat/0008020#page=29) treat general refresh angles, exponential and fixed lengths and the free-field cost. Their discussion explicitly warns that optimizing the length below one acceptable step ceases to reduce actual work. The simple calculation above does not transfer their free-field optimum to a fluctuating fermion spectrum.

## Interacting evidence

[Meyer et al., Tables 1, 3 and 4](https://arxiv.org/pdf/hep-lat/0606004#page=7) use Schrödinger-functional boundaries and compare long-distance quantities at fixed intervals of MD time. Selected integrated times in MD units are

| System | Quantity | $T=0.5$ | $T=2$ | $T=4$ |
|---|---|---:|---:|---:|
| Quenched $8^3\times32$, $\beta=6.0$ | Midpoint effective pseudoscalar mass | 25(4) | 13.5(1.6) | 12.1(1.2) |
| Same | Midpoint effective decay constant | 33(6) | 19.0(2.6) | 14.7(1.6) |
| $N_f=2$, $24^3\times32$, $\beta=5.3$, $\kappa=0.1355$ | Midpoint effective mass | 9.5(2.5) | 6.8(1.5) | — |
| Same | Midpoint effective decay constant | 14(4) | 4.2(8) | — |

Acceptance is 98%, 98%, 97% in the first set and 90%, 91% in the second. The latter's primary correlator times have large uncertainties, and the paper reports a large $\delta H$ spike in one short-length replica. The change is useful for some physical quantities but does not give a universal optimum or uniform stability.

[Eichhorn, Figs. 3–4](https://arxiv.org/pdf/2604.01287#page=6) compares $T=1,2,4,8$ in Wilson SU(3) along a line of constant physics, $L/a=12,14,16,18$, with $10^5$ measurements per run at intervals of eight MD units. Energy density and $Q^2$ use ten stout steps at $\rho=0.1$, with Γ-method errors. The comparison includes longer-trajectory overhead. A roughly inverse-square-root dependence on length describes the gain in energy autocorrelation better than in $Q^2$. The data suggest a change in prefactor, with no evidence for a lower critical exponent. The same control helps explain why the [GFFA advantage contracts when both trajectories are lengthened](soft-gauge.md).

## Dynamic stopping is a separate algorithm

A gauge-invariant turning signal is desirable, but invariance under gauge rotations does not guarantee invariance under changing the trajectory's starting point. [Betancourt, Sec. 4 and the subtrajectory example](https://arxiv.org/pdf/1601.00225#page=16) shows how an interior stopping event can make the reverse trajectory inaccessible. Multiplicative expansion can check subtrees with logarithmic live states. Each such state may include full distributed fields. A stop test involving a global inner product or flowed quantity is itself an operation on the critical path. [The admissible-set construction](recycling-hmc.md) matters for any proposed reuse.

Two adjacent experiments help identify what to charge.

* [Neal, Sec. 7, Fig. 2](https://arxiv.org/pdf/hep-lat/9208011#page=11) compares windows on 100–3,200 independent harmonic oscillators with frequencies in 500–1,000, length one and a window of 0.20. At a tuned step, estimated work falls by about a factor of two. The trials use independent equilibrium starts and a gradient/rejection cost criterion. They do not measure the integrated autocorrelation of an evolving lattice chain.
* [The cosmological field inference comparison, Sec. 3.2 and Fig. 5](https://arxiv.org/pdf/2504.20130#page=14) finds fixed HMC slightly better by model evaluations per effective sample than NUTS, which in turn does better than NUTS inside Gibbs. The fixed length uses half the mean length found in an earlier NUTS run. The favorable control therefore had access to calibration data. A fresh campaign must either have those data or pay for their acquisition.

The checked material does not establish a production NUTS, exhaustive or windowed HMC advantage for generating Euclidean QCD ensembles. [The lattice discussion](https://arxiv.org/pdf/2604.01287#page=7) treats a gauge-invariant or collective-variable stop rule as an open direction. This is a boundary of the search, not a claim that none has been attempted.

## The comparison to make

Let $c$ be total elapsed cost per measurement interval, inclusive of all trajectories, rejected steps, communication, measurement and any amortized tuning. For equal stationary variance and bias requirements compare $c\,\tau_{\rm int}$ in units of those intervals. If $\tau$ has already been converted to MD units use cost **per MD unit**. Do not multiply by trajectory length a second time. Include rejected-state repetitions and preserve the physically required observables. A tuned fixed or independently randomized length is a meaningful control for claims about more elaborate, more communicative dynamics.
