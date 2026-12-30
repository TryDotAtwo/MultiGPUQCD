# Electric charge fluctuations and the price of a continuum point

[Review](README.md) · [Portable kernels](opencl-fermions.md) · [Derivative paths](taylor-paths.md) · [Trace estimates](trace-estimation.md)

A change of action can move the relevant machine problem by almost an order of magnitude in sites. It also changes the extrapolation. Three records from the same research programme constrain different parts of this comparison.

## What was computed

[Electric charge fluctuations from lattice QCD in the continuum limit, pp. 1–3 and Fig. 2](https://arxiv.org/pdf/2606.14491#page=2) studies second and fourth electric charge susceptibilities and their ratio. The main calculation uses physical $2+1$ rooted staggered quarks, four levels of HEX smearing, DBW2 gauge action, $LT=4$, $N_\tau=8,10,12,16$, and 120–165 MeV on the $f_\pi$ scale. The analysis varies the scale, functional form and fit range. At 130 MeV the $80^3\times20$ comparison on the $f_\pi$ scale is outside the fit. Smaller aspect ratios test finite volume.

The authors report roughly 500 deflation vectors, a hopping expansion, 2,048 noise sources for the truncated solver used only for the first derivative, plus 2,048 for higher derivatives. They describe noise-bias cancellation for disconnected products and a check using complete light and strange reduced-matrix spectra on $16^3\times8$. The two groups of sources have different jobs. A product of two estimates made with shared noise can contain a conditional covariance even if both factors are unbiased. Batching changes must preserve the subtractions, source identities, corrections and normalization. A complete spectrum on the small lattice gives an independent check there. It does not fix solver residuals or the cost on the largest volume.

[Supplement, Tables I and II](https://arxiv.org/pdf/2606.14491) gives the following numbers of configurations at 130 MeV.

| Role | Lattice | Configurations |
|---|---|---:|
| Main | $32^3\times8$ | 16,891 |
| Main | $40^3\times10$ | 21,595 |
| Main | $48^3\times12$ | 13,815 |
| Main | $64^3\times16$ | 11,368 |
| Smaller volume, one of several | $16^3\times8$ | 2,132,329 |
| Finer check | $80^3\times20$ | 10,209 |

The last row has about 209 times fewer configurations than the preceding row. At one common sweep per configuration it still has **1.50 times as many site visits**, since the four-volume ratio is 312.5. The comparison isolates an accounting error that would arise from counting files. It is conditional on equal sweep counts. Complete spectra, stochastic measurements, update work, correlations, deflation and iteration counts can change the ranking. A very large independent queue and a single field that needs decomposition present different opportunities for multiple GPUs.

## What changes a decision

At 130 MeV the authors compare similar cutoff errors in $\chi^Q_2$ at $N_\tau=12$ with 4HEX and 20 with 4stout. At fixed aspect ratio, the ratio of sites is $(20/12)^4=625/81$. Let $c$ include per-site work per measured configuration, generation at the relevant save interval, solves and contractions. Let $n$ count configurations needed for a given statistical error including autocorrelation. For these two points with linear volume accounting, the smaller geometry wins when

$$
\frac{n_{\rm HEX}\,c_{\rm HEX}}{n_{\rm stout}\,c_{\rm stout}} < \frac{625}{81}.
$$

For a full decision add non-extensive setup, storage, communication and the other points needed in each fit. The paper supplies the cutoff comparison for **one** observable and temperature. It supplies neither a 7.7-fold speed measurement nor the same relation for $\chi^Q_4$. An existing ensemble can make the marginal decision different from a new campaign.

For $R=\chi_4/\chi_2$ the leading statistical variance is
$(\Sigma_{44}-2R\Sigma_{42}+R^2\Sigma_{22})/\chi_2^2$, with $\Sigma$ the joint covariance of the estimates including correlations. Paired resampling through the fits can retain information lost in two marginal errors. Extra sources help only the reducible noise part. They cannot independently redraw the gauge fields or settle extrapolation bias.

The physical conclusions also constrain reuse. [The discussion of earlier 4stout analysis, p. 3](https://arxiv.org/pdf/2606.14491#page=3) identifies a previously imposed smooth match to the hadron resonance gas at low temperature. This study relaxes that condition. The finite-volume effect has the wrong direction to explain the discrepancy. Adding light meson interactions in the S-matrix treatment improves fourth-order agreement while worsening second-order agreement. Matching a single susceptibility can conceal a failure in the other.

## Which machine evidence transfers

* [The GCS project account, p. 1](https://www.gauss-centre.eu/fileadmin/research_projects/2023/EPP/Borsanyi_hwu34/chwu34_Borsanyi.pdf#page=1) records 13.8 million **core hours** on JUWELS/Booster and describes results presented at Quark Matter 2022. The [later paper, acknowledgments](https://arxiv.org/pdf/2606.14491#page=6) also names Booster among other resources. That overlap provides no conversion to GPU-hours per continuum point of the later paper.
* [Kumar et al., Lattice 2024, §5](https://arxiv.org/pdf/2502.03249#page=7) report a single-GPU OpenCL production use for the density-of-states equation of state, with distributed support under development. [The backend measurements](opencl-fermions.md) distinguish a CG update, solver and multiple-vector kernel. None identifies the executable, device grid or solver throughput of these charge ensembles.

The evidence supports comparing changes in discretization, estimator and scheduling together for a **common continuum target**. It leaves the fastest device plan unresolved. If the action and ensembles are fixed, the admissible comparison narrows to estimators and execution plans for those inputs.
