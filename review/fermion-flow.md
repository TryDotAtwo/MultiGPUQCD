# Where to put the noise in a flowed correlator

[Review index](README.md) · [Discrete adjoints](discrete-adjoint.md) · [Replay counts](adjoint-replay.md) · [Trace estimators](trace-estimation.md) · [Stochastic LapH](distillation.md)

An operator containing a conjugated quark-flow kernel does not always require running an adjoint solver. Which vectors have to be available exactly, how many flow times are requested, and where extra noise is affordable can reverse the choice. Here a quark flow $K_t$ is a linear map at fixed gauge history. The gauge dynamics and quark action are held fixed.

## From a one-point measurement to connected lines

* [Itou et al., Lattice 2015, §3](https://arxiv.org/pdf/1511.03009) give an early adjoint example on eleven $32^3\times8$ fields at $\beta=1.973$. [Taniguchi et al., Appendices A–B](https://arxiv.org/pdf/1609.01417) give the sources $\eta$ and $\gamma_\mu D_\nu\eta$ at positive flow time, flow to zero and invert there. They spell out spin-colour dilution. A spin-independent Laplacian allows reuse across spin labels. The backward spinor recursion requires access to earlier gauge stages.
* [WHOT-QCD, Eqs. 12–16](https://arxiv.org/pdf/1711.02262) use zero-time noise for the one-point contribution but a positive-time **point** source and adjoint for the connected quark propagator. This is an Iwasaki and improved Wilson study near 232 MeV, with heavy light quarks. The line is $K_t(S_f-c_{\rm fl} I)K_t^\dagger$ in their conventions, with $c_{\rm fl}=1/2$ at tree level. Keeping the improvement term matters even at separated endpoints because of smearing. The separated and near-source behaviour of their conservation check in Fig. 1 differs.
* [WHOT-QCD, §III and Appendix C](https://arxiv.org/pdf/2005.00251) place the noise at zero and flow both $\eta$ and $S_f\eta$ forward. They used 20 noise vectors per spin and colour component, found agreement for bilinears within stochastic errors and observed **stronger correlations across flow times**. The same study measured gauge and fermion observables on different trajectory cadences. For an extrapolation with local influence coefficients $w$, compare $w^\dagger\Sigma w$, with gauge, noise and subtraction covariances. A positive covariance reduces variance in a difference and raises it in a sum.
* [The quark chromoelectric dipole study](https://arxiv.org/pdf/2106.07633#page=14) puts the flowed field at the sink, reusing a solve across flow times. [Heavy-meson bag parameters, Figs. 4–5](https://arxiv.org/pdf/2603.28517#page=11) use flowed propagators and a **four-quark operator** in a three-point function. The number of quark fields at a vertex and the number of flowed insertion points are distinct.
* In [charmonium EMT three-point functions, Eq. 23](https://arxiv.org/pdf/2601.13070) a flowed current sits between unflowed endpoints. The authors build it by convolving unflowed propagators, avoiding extra flowed inversions. [Pion moments](https://arxiv.org/pdf/2510.26738) propagate errors by a joint bootstrap over moments, sink and insertion times and flow times. The time grid creates correlated information. Counting output points as independent measurements would misprice both methods.

## An inversion of the cost ranking from reported components

[Itou, §4.2, Table 1 and Eqs. 4.4–4.5](https://arxiv.org/pdf/1701.08983) report a HITACHI SR16000 run with 32 MPI processes, Iwasaki gauge and $2+1$ improved Wilson fermions on $32^3\times8$ at $\beta=1.900$. The earlier same-size pilot had different parameters. The RK3 step is 0.01, one tabulated flow interval is 0.1 in lattice units. The propagator solves are compared on the same field at the same convergence precision.

| Operation | Reported seconds per item |
|---|---:|
| Ad-1, store gauge history per interval | 14 |
| Ad-2, reverse one interval | 846 |
| Ad-3, propagator and measurement | 456 |
| Po-1, initial propagator | 323 |
| Po-2, forward evolution per interval | 1,022 |

Let $J$ be the desired positive endpoint indices, $M=\max J$, with two distinct masses. Extending those components **linearly**, sharing gauge history, restarting the adjoint independently per endpoint and using the paper's flavour accounting gives

$$
C_A=14M+846\sum_{j\in J}j+912\lvert J\rvert,\qquad C_P=646+1022M .
$$

For all twenty points through 2.0 this reproduces 196,180 s for the adjoint. The forward sum gives 21,086 s versus the stated 21,104 s. The 18 s difference is unresolved by the printed table. The authors also flag I/O savings from continuous evolution. For **only** the last point the same model gives 18,112 s for the adjoint. Asking additionally for index two adds 2,604 s, keeping that model below either forward figure. Index three instead adds 3,450 s, reversing the order. These are conditional estimates. Shared backward sweeps, changed I/O, differing source variances, solver behaviour or a new machine can move the boundary. The endpoint list matters even at fixed final time and step size.

[Catumba et al., Lattice 2024, §§3.2–3.4](https://pos.sissa.it/466/281/pdf) give a different GPU strategy in LatticeGPU.jl. They first establish an adaptive grid, save selected intermediate fields in **CPU** memory and reconstruct from saved states for RK3 backflow. Their $L/a=32$ comparison reports 92.7 and 46.9 s for backflow from $t/a^2=10$ on A100 and H100, respectively. Gauge-only integration with step 0.01 to 10 took 80.0 and 37.2 s. These are separate device comparisons. They do not determine multi-GPU efficiency, replay count at a specified storage limit, or the shape of a bandwidth and memory trade. [Thermal supersymmetric Yang–Mills, §4.2](https://arxiv.org/pdf/1902.08469) gives another adjacent case retaining intermediate gauge fields. Its fermion representation differs from QCD.

## Higher points and the meaning of necessity

The [QUDA wiki](https://github.com/lattice/quda/wiki/Fermionic-Flow) cautions about stochastic precision and states a categorical restriction at four points and above. The natural difficulty is real if the task fixes a sequential source at positive flow time and a small number of solves. It does **not** follow from the number of insertions alone.

Consider an ordinary Wick contraction at fixed gauge. Absorb fixed insertions, endpoint restrictions, displacements and sums into multilinear tensors. Write each line as $G_{ij}=K_i B K_j^\dagger$ with $B$ the unflowed propagator, including any required linear contact correction. Use the identity for an unflowed endpoint. For an independent zero-time noise with $\mathbb E(\eta\eta^\dagger)=I$,

$$
a=K_i B\eta,\qquad b=K_j\eta,\qquad \mathbb E(ab^\dagger)=G_{ij}.
$$

Both flow actions are forward. The adjoint in the algebra is carried by conjugating a computed vector. For four lines in a loop replace $G_\ell$ by $a_\ell b_\ell^\dagger$. The trace of $\prod_{\ell=1}^4 \Gamma_\ell a_\ell b_\ell^\dagger$ is the cyclic product of $b_\ell^\dagger\Gamma_{\ell+1}a_{\ell+1}$. Independence across line occurrences gives the requested trace in expectation, including when several lines have the same flavour. The argument extends to any finite multilinear contraction. A complete orthonormal basis with a sum in place of the expectation gives a deterministic version at potentially prohibitive cost. This is the outer-product logic of [stochastic LapH, §§II–III](https://arxiv.org/pdf/1104.3870) applied to a different kernel. No spectral projection is required.

For a shared pool of independent samples, averaging assignments with **distinct** indices across the occurrences is also unbiased under those assumptions. Reusing one uncorrected outer product on every line generally is not. Projection, dilution or a low-rank approximation must resolve the required identity in expectation, exactly, or with a controlled correction. This construction preserves a specified contraction in expectation. It does not return the same sample for fixed noise, implement a prescribed adjoint vector action at the same cost, remove the need for physical improvement terms, or make nonlinear functions of noisy contractions unbiased.

## How severe can the noise penalty be?

A transparent stress case is $p$ identity lines and identity insertions on dimension $D$, with independent complex fourth-root noise. This is an algebraic limit, not a model of a QCD variance. Put $X=\eta\eta^\dagger$. Repeating one draw gives $\mathrm{tr}(X^p)=D^p$ instead of $D$. Independent draws restore the mean. For their product the second absolute moment is $\mathrm{tr}(M^p)$, where $M=\mathbb E(X\otimes\overline X)$. Fourth-root pairing gives an all-ones block on diagonal pairs and identity on off-diagonal pairs. Its eigenvalues are $D$ once, zero $D-1$ times and one $D(D-1)$ times. Thus

$$
\mathrm{Var}\!\left(\mathrm{tr}\prod_{\ell=1}^{p} X_\ell\right)=D^p-D .
$$

More generally use the mean of $n_\ell$ independent draws on each line, with distinct pools. The doubled operator becomes $I+(M-I)/n_\ell$ since distinct draws contribute identity. All these operators commute. Subtracting $D^2$ gives the variance

$$
\prod_\ell\left(1+\frac{D-1}{n_\ell}\right)
+(D-1)\prod_\ell\left(1-\frac{1}{n_\ell}\right)-D .
$$

Even a legal all-forward estimator can therefore be an extremely poor choice. There is no universal variance ordering even at one point. For $B=I$ compare fourth-root traces of $K^\dagger K$ and $KK^\dagger$. Let $K=AB$ with $A=\mathrm{diag}(1,u)$ and $B$ symmetric with diagonal $a$ and off-diagonal $b$, $0<u<1$ and $0<b<a,\ a+b\le1$. Both factors are positive contractions. Their two products in the traces have off-diagonals $(1+u^2)ab$ and $2uab$, respectively. Reversing the factor order reverses the inequality. For each matrix the trace variance is twice its squared off-diagonal. This is a counterexample to ranking by cyclicity alone, without asserting that this pair is a particular lattice flow.

A useful planner exposes the exact endpoint action, complete basis sums, spin sharing, forward-noise and mixed representations, each with its covariance and memory consequences. Price solves, gauge history, extra endpoint vectors, batched spinor halos, contraction reductions and fit sensitivity together. If the requested product is the adjoint vector itself or precision rules exclude estimator changes, stay within the valid replay family.
