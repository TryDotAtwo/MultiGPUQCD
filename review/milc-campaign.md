# A MILC target from build identity to a placement reversal

[Review index](README.md) · [Scaling units](scaling-units.md) · [Rank mapping](placement.md) · [Rational evolution](hmc.md)

The two public OLCF-6 descriptions make a useful controlled case. The same nominal problem appears under different reporting rules. The largest input is **one** $192^3\times384$ lattice. A larger number of rated trajectories on another geometry need not buy the physics of this one.

## Identity and timing

1. [The short MILC description, §§1–4](https://www.olcf.ornl.gov/wp-content/uploads/OLCF-6_MILC_description.pdf) assigns 13ffa851 to MILC and 35b57df9f to QUDA. These resolve to [MILC](https://github.com/milc-qcd/milc_qcd/commit/13ffa8517862278d7b1132f941b25477c821404d) and [QUDA](https://github.com/lattice/quda/commit/35b57df9f7c085a48b81f4ba9212c652ad214c5e), respectively. The document requests wall time and illustrates total and I/O reporting.
2. [The extended description, §§1–4](https://www.olcf.ornl.gov/wp-content/uploads/OLCF-6_MILC_description-1.pdf) instead associates 35b57df9f with MILC in §3. Looking up that prefix in milc-qcd/milc_qcd returned **no commit** (HTTP 422). Its stated two timing patches are a further difference from a plain checkout. Use the package contents to identify any exact build. The pair above explains a likely transposition. It does not prove which files were in a timed tarball.
3. Both adapt the [NERSC-10 workflow](https://gitlab.com/NERSC/N10-benchmarks/lattice-qcd-workflow), explicitly dropping the separate spectroscopy job. At the resolved MILC source, [the two HISQ targets](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/ks_imp_rhmc/Make_template#L201-L225) differ by the HMC definition. The named su3_rhmd_hisq target lacks it, so the [Metropolis accept/restore branch](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/ks_imp_rhmc/update_rhmc.c#L723-L741) of this update routine is excluded under these flags. A rate of RHMD trajectories does not measure accepted RHMC trajectories. Finite step-size effects require separate control.
4. [Initialization and warmup](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/ks_imp_rhmc/control.c#L48-L70), [an update followed by optional measurements](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/ks_imp_rhmc/control.c#L88-L101) and [the printed elapsed time before the requested save](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/ks_imp_rhmc/control.c#L139-L169) have distinct boundaries. Resetting starttime before saving can charge that save to a later input set. The timer around update also depends on build macros. None of these readings by itself identifies a patched validation script's result.

The extended document uses a second trajectory extrapolated to **80 steps**. Its rate per replica $q(n)$ on $n$ nodes is multiplied by $\lfloor N/n\rfloor$ for $N$ available nodes. Using the displayed rates on the stated 9472-node system gives

| Problem | Nodes and GCDs per replica | Concurrent replicas by floor | $q(n)$, trajectories/h | Product, trajectories/h |
|---|---|---:|---:|---:|
| $144^3\times288$ | 64, 512 | 148 | 1.34 | 198.32 |
| $192^3\times384$ | 144, 1152 | 65 | 0.829 | 53.885 |

The last figure is 53.88 in the source. Retain its rounding. The projection uses no measured contention factor for 65 simultaneous jobs. If the displayed step times 264.32 and 430.22 s were literal mean times of **one** of 80 steps, $3600/(80t)$ would give about 0.170 and 0.105 trajectories/h. Those are incompatible with the printed rates. The exact timed unit, fixed costs and script scaling must be recovered before using the step column. The public description suffices for the replica arithmetic. No validator or tarball was executed here.

## A provable surface optimum that need not win

[Section 6 of the extended document](https://www.olcf.ornl.gov/wp-content/uploads/OLCF-6_MILC_description-1.pdf) gives the target process grid $(1,4,12,24)$ with 1152 ranks. Assume equal regular bricks, one rank per GCD, periodic faces, communication only along partitioned dimensions, a fixed bytes-per-face-site convention, equal depth $h$ in all four directions and no padding. This covers a useful straight-stencil component. The full force and I/O have other traffic.

For global lengths $L_i$, process counts $p_i$, local extents $l_i=L_i/p_i$, volume $v=\prod l_i$, the outgoing face count is $2hvS$ in full-field site units, where $S=\sum_{p_i>1}1/l_i$. A balanced parity multiplies by one half. Under the document's even local extents and minimum $4\times2\times2\times2$,

| Process grid | Local brick | $S$ | Oriented faces |
|---|---|---:|---:|
| $(1,4,12,24)$ | $(192,48,16,16)$ | $7/48$ | 6 |
| $(4,6,6,8)$ | $(48,32,32,48)$ | $5/48$ | 8 |

The reduction is **2/7**. For $h=3$ the geometrically interior fractions are $(1-6/48)(1-6/16)^2\simeq0.342$ and $(1-6/48)^2(1-6/32)^2\simeq0.505$. This describes the set of sites available for an interior-only kernel. A program can also compute partial local terms at the boundary.

**Proof of optimality for S.** Here $v=32^2 48^2=2{,}359{,}296$. If all four axes are split, no allowed divisor of 192 or 384 lies strictly between 32 and 48. For $x_i=\log l_i$, the convex function $\exp(-x)$ lies on or above the extension of its chord between $\log32$ and $\log48$ outside that open interval. Summing the affine lower bound at fixed $\sum x_i=2\log32+2\log48$ gives $S\ge2/32+2/48=5/48$. The second row attains it. If one axis is unsplit, the remaining product is at most $v/192=12288$, so AM–GM gives $S\ge3/12288^{1/3}>5/48$. Two unsplit axes give $S\ge2/\sqrt{64}=1/4$. Three are impossible. The proof uses the input divisors. The general technique is to bound the discrete feasible log-extents and include every active-axis set.

**Counterexample to optimizing S alone.** Group ranks into rectangular node tiles of lengths $a_i$ dividing $p_i$, with $\prod a_i=8$. Uniformly over ranks, one face in every $a_i$ along a split node direction leaves the node. If $a_i=p_i$ the whole periodic axis is local. Thus the mean off-node coefficient is

$$
S_{\rm off}=\sum_{p_i>a_i}\frac1{a_i l_i}.
$$

| Process grid | Tile within one node | $192 S_{\rm off}$ |
|---|---|---:|
| Document example | $(1,1,2,4)$ | 13 |
| Surface minimum | $(4,1,1,2)$ | 14 |
| Same surface minimum | $(1,2,2,2)$ | 12 |

These are feasible logical placements, **not** observations of the Frontier launcher. The smaller total halo can send more off-node or less, according to rank order. Even the off-node total alone misses contention, the slowest rank, synchronization, extra message starts and the effective overlap window. All traffic formulas count outgoing data once.

## What to retain when choosing a campaign

[MILC checks count and divisibility](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/generic/layout_hyper_prime.c#L247-L271). [Job or allocated QMP geometry](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/generic/layout_hyper_prime.c#L332-L375) and [non-QMP command-line geometry](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/generic/layout_hyper_prime.c#L392-L410) may supersede an input-file plan. [I/O partition counts](https://github.com/milc-qcd/milc_qcd/blob/13ffa8517862278d7b1132f941b25477c821404d/generic/layout_hyper_prime.c#L295-L315) must divide process counts. Keeping an old I/O layout after changing the brick can therefore make a candidate invalid. §6.3 gives an example in which one root services eight ranks. The benchmark's exclusion of I/O from the main concern does not make it free for the consuming workflow.

For quick repeated measurements at the **same** target, compare the product of replica rate and feasible replica count, including any measured contention. A finite campaign also caps independent streams by equilibration work, storage, assigned sources and required chain length. Under a single sequential dependency the individual trajectory time can dominate. For physics use the error and autocorrelation of the chosen [observable](statistics-and-master-fields.md) and include the omitted analysis. Changing the lattice to improve this projected rate changes the question.
