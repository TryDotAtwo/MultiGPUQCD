# When independent probes look like a spin-color propagator

[Review](README.md) · [LQCDMaster](lqcdmaster.md) · [Trace estimation](trace-estimation.md) · [Shared-noise covariance](one-end-covariance.md) · [Open color](open-color.md)

**After correcting the overall normalization, two stochastic loop formulas in released baryon workflows still cost at least 144 and 16 times the conditional variance of a matched column contraction using the very same solves.** These factors apply to the isolated loop under independent dense fourth-root noise, in complex mean square. They are analytical results. Neither is an empirical ratio of baryon errors or GPU time. For the connected reference, the extra loops should simply be omitted.

## Which columns were inverted?

The [PyQUDA accessors](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda_comm/field.py#L1219-L1224) and [propagator inversion](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/core.py#L136-L155) select a spin and color **column** and apply the Dirac inverse on the site and remaining spin and color. Thus an array $X_{ijab}(x)$ is a matrix with row $(x,i,a)$ and column $(j,b)$, not a collection of rows acted on from the right. There are $h=4\cdot3=12$ columns. The implementation shown defaults to one right-hand side per batch. The algebra only needs column-wise application, including when batched.

The [task 1 array](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_1/executor_v1/main.py#L148-L165) and [task 3 array](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_3/executor_v1/main.py#L136-L154) are filled across **all** entries. The [corrected-shape task 4 array](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_4/executor_v2/main.py#L117-L140) uses rotated fourth roots, also filling every entry. An initial allocation as a volume source does not imply spin-color dilution after overwriting the full array. The noise counts are [eight](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_1/executor_v1/main.py#L29-L34), [four](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_3/executor_v1/main.py#L34-L39) and [four](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_4/executor_v2/main.py#L32-L36), respectively. These loops request 96, 48 and 48 additional column solves per configuration before any reuse or implementation-specific batching.

Fix the gauge field and time $t$. Let $R=P_t\Gamma S$, with $S$ the inverse, $\Gamma$ the current, and $P_t$ retaining output sites on the chosen slice. Consider $Y=RX$ with full-volume independent centered unit fourth roots in $X$, or a common rotation of them. The target here is $L=\mathrm{Tr}\,R$, stripping any physical closed-loop sign, charge or external normalization. Use exact linear solves for this comparison.

| Contraction summed over site, spin and color | Multiplicity $r$ in its expectation $rL$ | Divisor per hit in the path | Expected result per hit |
|---|---:|---:|---:|
| Matched columns $\overline{X_{ijab}}Y_{ijab}$ | 12 | 12 | $L$ |
| [Task 1](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_1/executor_v1/main.py#L157-L165), $\overline{X_{ijba}}Y_{jiab}$ | 1 | 12 | $L/12$ |
| [Task 3](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_3/executor_v1/main.py#L147-L154) and [task 4](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/experiments/LQCD_Master_GPT_5.4/3pt_baryon/task_4/executor_v2/main.py#L128-L140), $\overline{X_{ijab}}Y_{jiab}$ | 3 | 1 | $3L$ |

For example in the last row the contraction of the random variables forces the source-spin label $i$ of $Y$ to coincide with $j$ in $X$. Its column color $b$ is unrestricted, giving three copies. In the middle row equality also requires $a=b$, leaving only one copy. Repeating the familiar deterministic trace pattern with a conjugated noise field is unsafe. A Hermitian transpose of a point-to-all propagator and a componentwise conjugate of independent probe columns carry different indices.

## Variance at equal work

Let $A=\|R\|_F^2$ and $D=\sum_i |R_{ii}|^2$, now with a combined physical index. Write $Q_r$ for each raw row of the table **before** division. Vectorizing $X$, the quadratic form for $Q_r$ has matrix $M_r$ obtained by a row permutation of $I_h\otimes R$. The permutation exchanges the physical and column spin indices and, in the middle row, also colors. The first row uses the identity. All have squared Frobenius norm $hA$. On the diagonal only fixed spin-color pairs survive, so $\sum_i|(M_r)_{ii}|^2=rD$.

For independent fourth roots the complex variance of $z^\dagger Mz$ is $\sum_{i\ne j}|M_{ij}|^2$, including for non-Hermitian $M$. Expand the centered products, using unit modulus and zero second moment. Thus the **unbiased** versions satisfy
$$
\mathrm{Var}(Q_r/r)=\frac{h A-rD}{r^2},\qquad
\mathrm{Var}(Q_h/h)=\frac{A-D}{h}.
$$
If $A>D$, the ratio is at least $(h/r)^2$. Equality holds for zero diagonal. For a nonzero diagonal matrix the matched estimate has zero noise and both exchanged versions still fluctuate. Independent repetition divides each variance by the number of hits.

The excess is not even a useful control variate in this model. The cross-covariance of $Q_r/r$ with $Q_h/h$ equals $(A-D)/h$, so their difference is orthogonal to the matched estimator. To verify this, $M_r$ and $M_h$ agree on the $r$ matched columns and have disjoint input-column supports in each remaining row. Their Frobenius inner product is $rA$, with diagonal contribution $rD$.

## A structural repair

Permute the probe columns uniformly and give each column an independent common fourth-root phase, applying the **same** changes to $X$ and $Y$. The joint law is unchanged under the stated model. For fixed $X,Y$, averaging over the added phases kills the terms whose column labels disagree. The permutation distributes the surviving contributions uniformly over all $h$ columns. The conditional average of $Q_r/r$ is exactly $Q_h/h$. This derivation gives the direct contraction without drawing extra noise or rerunning a solve.

A distributed implementation can contract each local row against its **own** column, sum spatially and gather the time indices as in the [public gather path](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/core.py#L345-L384). There is no reason here to exchange probe labels across ranks. A change in physical dilution, probing masks, cross-rank seeds, nonunit noise, solve bias or a nonlinear right-hand-side-dependent approximation would require revisiting the moments. In particular the calculation does not establish independence of any particular pseudorandom streams. Errors of a full measurement also involve gauge variance and correlations with the other terms.

For these benchmark tasks the prior decision is whether the disconnected term belongs at all. The [connected reference](https://github.com/sjtu-sai-agents/LQCD_Master/blob/32ad34ec019ed63f44563d63a56f7f1e3c4523ac/benchmark/3pt_baryon/standard/benchmark.py#L403-L428) contains no such term. A precise estimate of the extra trace would still measure a different sum. The [component comparison](lqcdmaster.md) shows this distinction on actual saved values.
