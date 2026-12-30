# A low-parameter competitor to learned flow estimators

[Review](README.md) · [Training and application costs](flow-variance.md) · [Support and conditional limits](control-support.md) · [Neighboring links](adjacent-links.md)

[Wang, Gui, Liang and Shi, preprint of 28 December 2026](https://arxiv.org/abs/2612.44863v1), report large reductions from **small groups of local Schwinger–Dyson controls**. They count floating-point operations for the efficiency comparison. The numbers make this a serious candidate for pure gauge theory while leaving GPU elapsed time, scaling and dynamical fermions open.

## Method and tests

On a link $\ell$ let $\nabla^a_\ell$ be an invariant group derivative. For the measure proportional to $e^{-S}dU$,
$$
B_\ell(F)=\sum_a\left[\nabla^a_\ell F^a_\ell-(\nabla^a_\ell S) F^a_\ell\right]
$$
has mean zero even conditional on all other links, by integrating a divergence on the compact group. The identity holds componentwise for matrix outputs. [Eqs. (15)–(26)](https://arxiv.org/pdf/2612.44863#page=4) use multilinearity and support restrictions so that entire improved operators can be multiplied. They also isolate an irreducible conditional mean and appeal to clustering for the approximate product of variance gains. Those are distinct statements.

[Table I](https://arxiv.org/pdf/2612.44863#page=5) uses periodic four-dimensional pure SU(3) Wilson theory. Ensemble C has $\beta=5.8$, $16^3\times32$ and 1,000 configurations. S has $\beta=6.2$ at the same lattice size and count. L has $\beta=6.2$, $32^3\times64$ and 500 configurations. Their scale setting gives $a\simeq0.1364$ and $0.0677$ fm. A cycle consists of a heat bath and five over-relaxations. They discard 1,000 cycles and save every 25. Fits are repeated in jackknife samples with specified coefficient transfers. This addresses coefficient fluctuations in the resampling procedure. The conditional identity itself holds for fixed coefficients. [Training dependence](control-crossfit.md) matters for claims of exact finite-sample unbiasedness.

For scalar glueballs $G(t)$ is the slice average of spatial plaquettes. Controls differentiate spatial links on that slice. At one link the basis uses four spatial and two temporal plaquettes, 60 six-link detours and 1,340 eight-link paths counted with multiplicity. The 60 come from four spatial plaquettes, three other links and five allowed replacement staples. The six groups through length six in [Table II](https://arxiv.org/pdf/2612.44863#page=5) combine path gradients with weights one, the path trace or a temporal plaquette sum. A field-dependent scalar multiplying a gradient is itself differentiated. Group count is not path count. Refining from 6 to 16 groups at fixed path content changes the reported single-operator gain by just 0.6%–1.3%. On L, coefficients from S gave gains within 0.1% of independent fits in the groupings tested.


## Why the cheapest basis can change

[Fig. 2 and the accompanying cost discussion](https://arxiv.org/pdf/2612.44863#page=6) give the following numbers on S, for the tested separations. Four- and six-link choices require at least $2a$ time separation and eight-link choices at least $3a$ to keep the supports admissible.

| Maximum length | Correlator variance factor $R_i$ | Estimated measurement work $c_i$ in GFLOP per field | $251 R_i/(251+c_i)$ |
|---:|---:|---:|---:|
| 4 | 9–11 | 2.8 | 8.9–10.9 |
| 6 | 33–38 | 29 | 29.6–34.1 |
| 8 | 48–57 | 682 | 12.9–15.3 |

The last column reconstructs the operation-count comparison using the paper's approximately 251 GFLOP for matrix operations alone in 25 update cycles. It omits baseline measurement work. Under the same idealization, let $g$ denote all common marginal work per added field. Compare $R_i/(g+c_i)$, with equal independent-field scaling and the same target. A more powerful method $j$ beats $i$ when
$$
g>\frac{c_j R_i-c_i R_j}{R_j-R_i}.
$$
Over the displayed ranges the switch from four to six links is between about 5.3 and 10.3 GFLOP, and the switch from six to eight between about 869 and 2,452 GFLOP. These ranges use the extrema separately and need not be jointly realized at one lag. The nominal 251 is well inside the six-link region. With existing fields, negligible other marginal work and enough fields for all options, four links instead give the largest gain per measurement operation. With limited fields a cheaper estimator may miss the requested error even after using all of them. A fit to several times must use the covariance of the final fit. The extreme gains over lags are not a substitute for that covariance.

Path reuse, reductions, halo thickness, memory bandwidth and GPU occupancy need not scale with this FLOP measure. In elapsed time the same algebra uses measured full costs for the actual execution plan. A common storage read can favor a stronger method, while the extra communication for longer paths can move the switch the other way.


## The link-level example is more favorable

[Sec. III B](https://arxiv.org/pdf/2612.44863#page=7) uses one temporal link at a time. For $R/a=2,3,4,6$ and $T/a=2,\ldots,10$, no plaquette contains two selected temporal links of the same rectangle. The single-link control uses $F^a=\nabla^a U_\ell$. With $L_\ell$ the sum of the six normalized incident plaquettes,
$$
B_1=-C_F U_\ell+\beta\sum_a(\nabla^a L_\ell)\nabla^a U_\ell,\qquad
c_1=\frac1{C_F+\beta\langle P_t\rangle}.
$$
[Eq. (34) and Fig. 4](https://arxiv.org/pdf/2612.44863#page=8) optimize the link in real Frobenius norm, with $R_U=1+C_F/(\beta\langle P_t\rangle)$. This local objective need not minimize a product's variance. For a $6\times10$ loop at one origin and orientation the reported gain on S is 406 versus 407 from multiplying the single-link factors. After origin and orientation averaging it is 318(21), compared with 831(57) on C and 325(28) on L. Those are the same dimensions in lattice units and hence different physical lengths on C and S. The effective-potential error at $R=6a,T=9a$ drops from 0.335 to 0.014. Nonlinear extraction and cross-loop covariance matter.

The same improved links serve all 36 loop sizes. The extra 0.52 GFLOP over 6.84 for original loops, plus generation at 251, gives $318(251+6.84)/(251+6.84+0.52)\simeq317$. On archived fields the measurement-only count would give about 296, still substantial in that model. The paper names computing centers but does not establish those factors as distributed GPU timings. The authors leave the determinant contribution in dynamical QCD as future work. [The adjacent-link calculation](adjacent-links.md) derives what changes for an excluded separation and why the same local shortcut is generally insufficient with dynamical fermions.
