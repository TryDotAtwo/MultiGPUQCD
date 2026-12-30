# Partial momentum refresh, Kramers dynamics and a disagreement resolved

[Review](README.md) · [Trajectory length](trajectory-length.md) · [Fourier refresh](refresh-frame.md) · [Other stochastic dynamics](diffusion-cost.md)

The [1996 review of fermion simulations](https://arxiv.org/pdf/hep-lat/9607051#page=1) reports comparable Kramers and HMC performance with Wilson fermions but a less favorable picture for staggered fermions. Following the citations changes the interpretation. Refresh angle, number of MD steps between refreshments, rejection handling, cost unit and observable are all relevant.

## The Wilson comparison

[Jansen and Liu, Table 4](https://arxiv.org/pdf/hep-lat/9506020#page=13) use two dynamical Wilson flavors in **SU(2)** at $\beta=2.12,\kappa=0.15$, $m_\pi/m_\rho\simeq0.9$, preconditioning and Sexton–Weingarten integration. Cost below is the plaquette integrated time times mean CG count, in thousands of iterations.

| Lattice | Kramers | HMC |
|---|---:|---:|
| $6^3\times12$ | 10.5(1.9) | 12.6(1.6) |
| $12^4$ | 14.1(5.3) at $\gamma=0.5$, 6.6(2.2) at $\gamma=2$ | 7.0(1.1) |
| $16^4$ | 13.2(5.7) | No paired run |

On $12^4$ at $\gamma=2$ the corresponding plaquette times are 30(9) versus 6(1) trajectories. Cheaper updates compensate for more of them. The [error discussion](https://arxiv.org/pdf/hep-lat/9506020#page=11) uses eight independent small-volume replicas and time series partitions on the larger lattices. Differences of the size of the tabulated errors do not establish a robust ranking.

[Jansen, Jegerlehner and Liu](https://arxiv.org/pdf/hep-lat/9512018#page=9) subsequently compare to **multiboson**. The Kramers entries in Table 4 are 480(100), 979(300) and 540(230) seconds for $6^3\times12$, $8^3\times12$ and $16^4$. The first two used eight Q1 nodes, the last 256 QH2 nodes. [A later conference table](https://arxiv.org/pdf/hep-lat/9604016#page=3) repeats the figures. This is one data lineage, with changed machines and volumes. [The earlier footnote on p. 7](https://arxiv.org/pdf/hep-lat/9512018#page=7) also reports that at $m_\pi/m_\rho\simeq0.5$ on $16^4$ the autocorrelation became too long for a reliable estimate.

## Negative and ambiguous results

* [The CRAY T3D comparison, Secs. 4–5](https://arxiv.org/pdf/hep-lat/9608120#page=2) uses four dynamical staggered flavors in SU(2). At mass 0.1 it varies the step between 0.03 and 0.12 and $k=4,8,12$, studying plaquette, Polyakov loop and chiral order parameter. A slow second decay appears, and the authors report no competitive parameter set. The near-expected hardware scaling reported for HMC on $16^4$ with 4–128 processors is a separate result.
* [The two-dimensional Gross–Neveu study, Table 1 and discussion](https://arxiv.org/pdf/hep-lat/9801001) uses Kogut–Susskind fermions. On $16^2$ at coupling 0.5 the authors estimate that HMC is about 9.5 times as efficient for the scalar mean and 7.5 times for the propagator, accounting for overhead. They flag the large errors and possible underestimation of long times in shorter runs on $32^2$. This is evidence about sensitivity to the dynamics and observable, outside four-dimensional gauge theory.

There is no controlled isolation of the fermion discretization across these experiments. In particular the Wilson case with a heavy mass and a local observable cannot settle the cost of changing topology at light masses in SU(3).

## A different placement of the stochastic steps

[Riou-Durand and Vogrinc, Algorithm 2 and Proposition 2](https://arxiv.org/pdf/2202.13230#page=7) construct Metropolis-adjusted Langevin trajectories (MALT) with a fresh full momentum at each trajectory start, internal stochastic steps and one path-level correction. The energy-error computation reuses gradients. Persistent momentum across rejected proposals, as in a generalized HMC scheme, has a different flip rule. This distinction matters when transferring a reported acceptance optimum.

[The adaptive MALT study, Secs. 3.3–3.4](https://arxiv.org/pdf/2210.12200#page=5) targets acceptance for the time step and uses a squared projection on an estimated principal component for integration time. This avoids scoring antithetic behavior solely through a mean. It still uses a first-correlation heuristic and counts gradients. Applying it to gauge fields would require an appropriate gauge-invariant observable and measured cost for distributed gradients and online reductions. A slow direction with little total variance need not be the leading principal component. Neither paper establishes a QCD efficiency gain.
