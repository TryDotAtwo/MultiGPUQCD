# A color transpose changes the gauge average of a baryon correlator

[Review](README.md) · [LQCDMaster comparison](lqcdmaster.md) · [Contraction planning](contraction-planning.md) · [Nuclear contractions](nuclear-contractions.md)

**For the released $\Lambda_b\to\Lambda_c$ vector script, the gauge-orbit average of the exact contraction equals $-1/3$ of the connected reference.** Its orbit variance is strictly positive whenever that reference is nonzero. This distinguishes a color-order error from a convention phase. The statement compares the two public contraction formulas with identical, exactly gauge-covariant propagators. It is not a fit to stored output or a claim about an unreleased run.

## From array indices to the two observables

[LQCDMaster §2.4](https://arxiv.org/pdf/2607.15001#page=9) identifies this transition among four unresolved baryon cases. The [task](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/task/task_8.txt#L1-L9) uses two light spectators, a $b\to c$ current $\bar c\gamma_x b$, $T=(I+\gamma_t)/2$, source at 0 and sink time 8. The [reference task](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/standard/benchmark.py#L114-L120) uses the same flavors. The [generated forward paths](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_8/executor_v1/main.py#L39-L52) invert light and bottom, and the [sequential path](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_8/executor_v1/main.py#L84-L98) inverts charm.

In PyQUDA the last four propagator axes are sink spin, source spin, sink color, source color. See [field access](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda_comm/field.py#L1219-L1224), [column solves](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/core.py#L136-L155) and [time restriction](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/source.py#L537-L543). These links pin a public PyQUDA implementation to explain the interface. They do not identify the exact library build used by the authors.

Let $S_{HA}^{ad}(y)$ be the light propagator from source spin and color $A,d$ to sink $H,a$. Set $J=C\gamma_5$, $C=\gamma_2\gamma_4$. The [gamma adapter](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/gamma.py#L66-L68) and [explicit basis](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/gamma.py#L17-L73) give $J^\top=-J$. Suppress the site and define
$$
F_{cf}=\epsilon_{abc}\epsilon_{def}\, J_{AB}J_{GH}\,
S_{HA}^{ad} S_{GB}^{be}.
$$
The free indices are **sink color $c$ and source color $f$**. This $F$ is a color matrix at a sink site. The spin indices of the open baryon line belong to $T$.

Compare blocks **entering** the first common map $B\mapsto\gamma_5 B^\dagger\gamma_5$, absorbing any external real signs first.

| Path | Effective block in the stored color axes |
|---|---|
| [Reference Lambda block](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/standard/benchmark.py#L292-L302) followed by the [extra minus and two daggers](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/standard/benchmark.py#L403-L419) | $-T\otimes F^\top$ |
| [Task 8 generated block and first dagger](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_8/executor_v1/main.py#L54-L82) | $T\otimes F$ |
| [Task 3 connected block](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_3/executor_v1/main.py#L84-L99) with the same spectators | $-T\otimes F^\top$ |

To check the first row, the two explicit minus signs cancel. In the reference expression interchange the first and last source color labels so $f$ is free. This gives one minus from the source epsilon. Rename the spin indices so the two propagators have the order in $F$. Both $J$ matrices are transposed, giving two more minus signs. The output color order is $f,c$. In the third row interchange the two contracted sink colors in its epsilon and relabel the other dummy indices. The second row instead outputs $c,f$ and has no compensating sign. No spin transpose of $T$ is called for. A transpose of the **two open color axes** and a minus before the first dagger recover the reference block.

## Follow the error through the solve

Squaring a sign in this example would be incorrect. The source is conjugated once before a linear solve and once afterwards. With $x$ at insertion time $t$ and $y$ at sink time 8 the active product is
$$
K_y(t)=\sum_{\mathbf x}\gamma_5 S_c(x,y)^\dagger\gamma_5\,
\gamma_x S_b(x,0).
$$
Let $H_y$ be the color matrix obtained by tracing $T K_y(t)$ over spin. The final sum in the two programs, apart from common external conventions, is thus
$$
C_{\rm ref}=-\sum_y\mathrm{tr}(F_y^\top H_y),\qquad
C_{\rm gen}=\sum_y\mathrm{tr}(F_y H_y).
$$
This follows directly by substituting the sequential solve into the second dagger. It does not require fitting any matrix element.

Hold the source gauge frame fixed. Rotate the color frame at each sink site by $R_y\in SU(3)$. The two spectator lines carry the same left rotation. Invariance of the epsilon tensor gives $F_y\mapsto\overline{R_y}F_y$. The two rotations at the current insertion cancel, giving $H_y\mapsto R_y H_y$. The reference is invariant since $R_y^\dagger R_y=I$. The generated expression contains $\overline{R_y}F_yR_y$.

Under normalized Haar measure,
$$
\mathbb E[\overline R_{ij}R_{kl}]=\delta_{ik}\delta_{jl}/3,
\qquad
\mathbb E[\overline R F R]=F^\top/3 .
$$
Hence $\mathbb E_R C_{\rm gen}=-C_{\rm ref}/3$ **for every input field** under the given assumptions. This is an average over equivalent gauge representatives at fixed field orbit. An unfixed ensemble with gauge-invariant measure inherits the same relation in expectation. A fixed gauge need not.

For a finite algebraic check use the nine matrices $X^aZ^b$, $a,b=0,1,2$, where $X$ cyclically shifts three colors and $Z=\mathrm{diag}(1,\omega,\omega^2)$, $\omega=e^{2\pi i/3}$. These are special unitary. Their flattened columns as vectors of length nine are orthogonal with squared norm three, giving the same first mixed moment with equal weights. A common choice across the sink slice suffices for the **mean** by linearity. Fewer matrices cannot reproduce that full-rank nine-dimensional moment by a weighted sum of rank-one outer products. The analytic identity avoids repeating a solve.

## The remaining fluctuations are not a normalization

Let $n=3$, $P=I-ee^\dagger$, $e=\mathrm{vec}(I_n)/\sqrt n$ using index pairs, and
$$
M_{(j,l),(i,k)}=F_{jk}H_{li}.
$$
For independent Haar rotations at the sink sites,
$$
\boxed{\displaystyle
\mathbb E_R\left|C_{\rm gen}+\tfrac1n C_{\rm ref}\right|^2
=\sum_y\frac{\|P M_y P\|_F^2}{n^2-1}.}
$$
Indeed a single term is $\mathrm{tr}[(\bar R\otimes R)M]$. The representation on scalar matrices is trivial and the traceless subspace is the irreducible adjoint. Orthogonality of matrix coefficients gives the displayed variance. Equivalently use the second balanced unitary integral, for which the overall Abelian phase cancels. See [SU(N) polynomial integrals](https://arxiv.org/pdf/1812.06069) and [The Weingarten Calculus, §4](https://arxiv.org/pdf/2109.14890#page=6).

Expanding the projections gives
$$
\|PMP\|_F^2
=\|F\|_F^2\|H\|_F^2
-\frac{\|FH^\top\|_F^2+\|F^\top H\|_F^2}{n}
+\frac{|\mathrm{tr}(F^\top H)|^2}{n^2}.
$$
Each subtracted squared norm is at most the product of squared norms. That product is at least $|\mathrm{tr}(F^\top H)|^2$. Thus for $n=3$ each site's variance is at least $|\mathrm{tr}(F^\top H)|^2/18$. If there are $V$ sink sites, Cauchy–Schwarz gives the full lower bound $|C_{\rm ref}|^2/(18V)$. No configuration-independent upper bound in terms of the reference alone follows, especially with cancellations between sites. Multiplying the generated scalar by $-3$ would fix the orbit mean but leave an extra fluctuating contribution.

## What the stored files can and cannot show

At insertion time one, [the reference](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/standard/benchmark_data/task_08_lambdab_to_lambdac_b_to_c_vector_cfg10000.txt#L2-L3) starts near $(1.477+5.014i)10^{-10}$ and [the generated file](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_8/executor_v1/c3_lambda_b_to_lambda_c_vec_gx_cfg10000_tseq8.txt#L1-L2) near $(-0.381-1.722i)10^{-10}$. The predicted orbit mean for matched propagators would be about $(-0.492-1.671i)10^{-10}$ for that reference value. A single representative is not the orbit average. Solver tolerances also differ between the [reference](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/standard/benchmark.py#L31-L36) and [generated](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_8/executor_v1/main.py#L21-L27) versions. Neither proximity nor disagreement of these numbers proves the identity. The index calculation does.

A planner that checks only shape, dtype, time extent, FLOPs or even projected parity can accept both blocks. A structural distinction is to track, for each open color axis, its site and whether it transforms by the fundamental or conjugate representation. A movement of a buffer between devices keeps those labels. Closing a line needs a valid intertwiner at each site. If the stored input is the open block, the repair is local and exact. If only the final scalar was retained, its missing color information cannot in general be reconstructed by a phase.
