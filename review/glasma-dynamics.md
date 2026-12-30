# Which real-time gauge evolution can exhibit sphaleron diffusion?

[Review](README.md) · [Euclidean rate estimates](sphaleron-rate.md) · [Effective classical dynamics](classical-rate.md)

Dimensional reduction can remove the mechanism being studied. A working real-time GPU implementation can therefore be a useful implementation reference while being unsuitable for a particular observable.

## Strict boost invariance

[The analysis of anomalous chirality fluctuations, Secs. 3–5](https://arxiv.org/pdf/hep-ph/0109253#page=5) explains the issue. In a strictly boost-invariant setting a gauge transformation independent of the rapidity coordinate has no three-dimensional winding density. In the winding form $\operatorname{tr}[(g^{-1}dg)^3]$ only two independent spatial differentials remain, so the three-form vanishes. In the reduced description the Chern–Simons quantity per unit rapidity can fluctuate continuously without equivalent vacua separated by integer translations. [The calculated variance](https://arxiv.org/pdf/hep-ph/0109253#page=9) approaches a constant. An event can have local topological charge fluctuations. Increasing the transverse area or the number of such events cannot restore the missing winding direction.

## An actual GPU path

[Ipp, Müller and Schuh](https://arxiv.org/pdf/2001.10001#page=14) study transverse momentum broadening of probes moving through a boost-invariant Glasma. Their weak-field comparison uses $1024^2$ transverse sites, proper-time step $a_T/16$, 50 color sheets per nucleus and 20 events, with SU(2) and SU(3) comparisons to semianalytic results. The [dense-field study](https://arxiv.org/pdf/2001.10001#page=18) also uses $1024^2$ and $a_T/16$. [Titan V hardware is acknowledged](https://arxiv.org/pdf/2001.10001#page=22). Agreement on broadening tests the evolution and probe in that regime. It gives no measured multi-node efficiency or validation of a diffusion coefficient.

The paper points to the GitLab curraun project. The public GitHub tree below establishes a separate inspectable implementation at a fixed revision. Equivalence of revisions with the paper's runs is unverified.

* [Group selection](https://github.com/avramescudana/curraun/blob/faf474941ba902b97f09799956d34b2762c02a6e/curraun/su.py#L6-L18) and [time advance](https://github.com/avramescudana/curraun/blob/faf474941ba902b97f09799956d34b2762c02a6e/curraun/core.py#L120-L129) lead to [a leapfrog update](https://github.com/avramescudana/curraun/blob/faf474941ba902b97f09799956d34b2762c02a6e/curraun/leapfrog.py#L7-L74) over $n^2$ sites with transverse links, $A_\eta$ and staggered momentum and coordinate times. $A_\eta$ is a field on those sites, not a set of independently varying rapidity slices.
* [The Numba CUDA dispatch](https://github.com/avramescudana/curraun/blob/faf474941ba902b97f09799956d34b2762c02a6e/curraun/numba_target.py#L72-L112) uses a one-dimensional site index with 256 threads per block in this path. [The transport driver](https://github.com/avramescudana/curraun/blob/faf474941ba902b97f09799956d34b2762c02a6e/scripts/transport_cmd.py#L158-L230) iterates events, transfers fields and measures components for the kappa and qhat probes. Independent events could be distributed with a later statistical reduction. This driver does not establish domain decomposition of one event across GPUs.
* [The benchmark](https://github.com/avramescudana/curraun/blob/faf474941ba902b97f09799956d34b2762c02a6e/scripts/benchmark.py#L19-L84) uses zero fields and forces a minimum number of terms in the SU(3) exponential. Such a kernel test does not price field initialization, representative field-dependent work and probe extraction on a physical event.


## Restoring a spatial direction changes both dependencies and physics

[Müller's 3+1D study, Sec. 3.5, Fig. 3.8](https://arxiv.org/pdf/1904.04267#page=78) reports OpenMP in Cython and C++ versions. At the time described only the Cython version supported the stated MPI scheme. Nodes own longitudinal subvolumes, synchronize transverse boundaries and migrate planes of moving charges. Footnote 4 limits simple transfer to nearest-grid-point interpolation. A particle shape reaching across the boundary can require contributions in both subvolumes. The field halo alone cannot determine the ownership and lifetime of the deposited current. This is evidence for a distributed algorithm in that study, with no basis for combining its MPI support and curraun's GPU dispatch into a measured distributed GPU implementation.

A separate [classical SU(2) calculation, Figs. 14–15](https://arxiv.org/pdf/1601.07342#page=15), studies a **non-expanding** Glasma with three spatial dimensions. For reference time $Q_s t=50$ it finds initially growing mean-square Chern–Simons increments, then oscillations, including decreases with time separation. The behavior survives increased cooling depth and volume changes in the tests. The [late-time diffusion definition is reconsidered](https://arxiv.org/pdf/1601.07342#page=16) in that work. An expanding collision with dynamical longitudinal dependence and an isotropic overoccupied box are different systems.

### What the decreasing variance rules out

Write $X=N(t_1)-N(t_0)$ and $Y=N(t_2)-N(t_1)$ for $t_0<t_1<t_2$. A drop of the measured second moment by $D>0$ implies exactly
$$
\mathbb E[XY]=-\tfrac12(D+\mathbb E[Y^2]).
$$
Thus independent centered increments, or more generally a martingale with square-integrable increments, cannot give this behavior. Even a time-dependent independent random-walk rate remains insufficient. This observation alone does not exclude every Markov description. A scalar Markov process with restoring drift can have anticorrelated increments and a larger state containing fields and momenta can retain the relevant information. For example after a random kick, deterministic exponential decay from the kicked state is Markov and the displacement variance relative to a pre-kick zero decreases.

Consequently summing variances independently within time chunks can change the observable. Retaining the signed increments and their time labels permits recombination with the cross term. If only squared increments or counts of unsigned crossings survive, that information is missing. Distributing independent events avoids a cut through the dynamical path, provided each event fits and the ensemble and event weights are preserved.
