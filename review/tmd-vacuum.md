# Does the quark Collins–Soper kernel level off?

[Quark evolution](tmd-evolution.md) · [Joint fits](tmd-joint.md) · [Quark propagators in Coulomb gauge](tmd-coulomb.md) · [Gluon measurements](tmd-gluon.md) · [Machine evidence](parton-machines.md)

Two lattice papers cite the **same** reference in discussing apparently opposite trends. There are three separate issues. A plateau in propagation time is part of extracting a matrix element. A plateau in transverse separation $b$ is a claim about the shape of the extracted evolution kernel. A model for its $b\to\infty$ limit can agree with finite-distance data without that limit having been measured.

## A sequence of changes in the observable

* [Francis et al., LATTICE2023](https://arxiv.org/pdf/2312.04315) represent Wilson lines through auxiliary fields propagating along complex directions. The one-loop Euclidean construction recovers a spacelike regulator. The timelike integral poses a convergence problem in that construction. This stage establishes a perturbative relation with numerical work under way.
* [Morris et al., LATTICE2024, Eq. 13 and Figs. 3–6](https://arxiv.org/pdf/2412.12645) report actual loop distributions. At $\tau/a=b/a=3$, $r_a=r_b=1.01$, increasing the source count from 16,384 to 32,768 narrows the numerator distribution. Relative errors in the oscillatory denominators remain large. A negligible mean imaginary part of the product's square root does not imply a well determined quotient.
* [LATTICE2025, Table 1 and Figs. 3–5](https://arxiv.org/pdf/2603.03814) moves to differences of kernels. The table includes four quenched ensembles, $L/a=24,32,40,48$. Requiring separations above the cutoff region, about $3a$, and within perturbative reach, roughly 0.2 fm, leaves too little information on the two coarsest. Figure 5 shows two preliminary spacings. Its uncertainty prescription varies the matching points and the scale around 2 GeV. The finer $64^3$ data are still in progress there.
* [Francis, Lin, Morris and Zhao, Eqs. 10–17 and Appendix C](https://arxiv.org/pdf/2606.19221) report three fine spacings and a continuum analysis. The original full soft function still has a problem. A complex phase in the rectangular loops varies across sources and gauge fields. APE smearing helps at early times, with noise still prohibitive at moderate and large times. The double ratio uses a different cancellation. The distinction between intrinsic soft information and rapidity evolution also enters [Lin, Wang and Zhao, §3.2](https://arxiv.org/pdf/2610.24785).

At large Euclidean time the ratio at $b,b'$ and fixed direction parameter $r$ cancels logarithmic divergences but retains a power divergence. Dividing again at two values $r,r'$ cancels the latter. Schematically, before the cutoff correction,

$$
\log R_{\rm double}=
[\gamma_q(b,\mu)-\gamma_q(b',\mu)]\,\Delta Y_{\rm ren}(r,r').
$$

All such differences are invariant under adding the same constant to the kernel. The rapidity normalization also matters. Figure 3 finds agreement across direction choices after renormalization and disagreement with bare rapidities. The fit uses perturbation theory at small $b$ to fix the normalization. The reference separation 0.384 fm giving the preferred fit lies **outside** the perturbative interval 0.144–0.24 fm. Treating the reference itself as a short-distance input would misdescribe the fit.

## What the most precise numbers measure

[The 2026 calculation, Table I, Figs. 3–4 and Appendix B](https://arxiv.org/pdf/2606.19221) uses pure Wilson gauge fields at about 2 fm spatial extent. The $40^3\times80$, $48^3\times96$ and $64^3\times128$ lattices at 0.048, 0.041 and 0.030 fm contribute 250, 341 and 200 configurations, respectively, with 2,048 sources per field. The largest separation is about 0.94 fm. The paper credits an Intel KNL cluster. Avoiding boosted external hadrons changes the work. It supplies no matched distributed GPU timing against a hadronic extraction.

* Average relative statistical and perturbative truncation uncertainties are about 0.46% and 0.74%. The latter compares two orders at fixed prescription.
* A correction proportional to $a^2/b^2-a^2/b_{\rm mch}^2$ leaves significant residuals in the correlated fit. Leaving out one lattice at a time gives discretization estimates averaging roughly 4.8–6.5%. Varying the matching scale by a factor of $\sqrt{2}$ gives the dominant systematic and enters only the outer error bars.
* The quoted order 15% quenching estimate comes from a **double ratio** comparison including much coarser dynamical data at about 0.09 fm. It is insufficient to bound the effect of sea quarks on an asymptotic constant or slope.

The authors report leveling off above about 0.5 fm and disagreement there with other lattice extractions. [Bollweg et al., Fig. 4](https://arxiv.org/pdf/2403.00664) see nearly linear behavior out to about 1 fm in the Coulomb-gauge calculation on 64 configurations at one spacing. Their gauge-invariant comparison with common propagators loses precision and stops at $4a$. [Tan et al., Fig. 19](https://arxiv.org/pdf/2511.22547) give a dynamical pointwise continuum extraction extending to about 1 fm. An analytic fit is a different constraint. For example the [Avkhadiev et al. parametrization, Eqs. 6–9](https://arxiv.org/html/2402.06725v1) has a term $b b_*[c_0+c_1\log(b_*/B)]$. As $b_*\to B$, nonzero $c_0$ builds in a linear tail, including when model selection gives $c_1=0$.

## What the common citation says

Follow Ref. 84 in Bollweg et al. and Ref. 85 in Francis et al. to [Collins and Rogers, p. 30, discussion around Eqs. 73–76 and footnote 18](https://arxiv.org/pdf/1412.3820#page=30). The linear behavior in their list applies to the hadron-dependent input $g_{j/H}$ at a starting rapidity scale. The prediction there for $\widetilde K$ is a negative constant at large $b$ at the reference scale. They also discuss a different, linear result from Tafat.

To see the extra assumption, write a large-distance form in one convention as $\log f=\log A(\zeta)-m(\zeta)b+p(\zeta)\log(b/b_0)+o(1)$. If the expansion can be differentiated with control of the remainder, the derivative with respect to $\log\sqrt\zeta$ contains $-m'b+p'\log(b/b_0)$ as well as the derivative of $\log A$. A fixed exponential rate **and** fixed power remove the two growing terms. Seeing an exponential at a single $\zeta$ cannot establish either independence. Collins and Rogers also flag a confinement-related qualification to the spectral argument itself.

| Source | Origin and limits of the large-distance claim |
| --- | --- |
| [Tafat, Eqs. 6.11–6.12](https://arxiv.org/pdf/hep-ph/0102237) | A field-correlator treatment gives a linear $c_0 b$ contribution multiplying the evolution logarithm in the exponent of a nonperturbative Wilson loop. |
| [Vladimirov, Eqs. 21–24](https://arxiv.org/pdf/2003.02288) | A stochastic-vacuum estimate with higher field correlations and link dependence neglected gives a linear contribution. The discussion qualifies the consistency of the model assumptions. |
| [Liu, Zahed and Zhao](https://arxiv.org/pdf/2501.00678) | An instanton liquid yields a logarithmic large-distance trend, joined to short-distance perturbation theory. |
| [Vladimirov, §VII and Fig. 5](https://arxiv.org/pdf/2611.09297v1) | A low-scale chiral description with pion and nucleon operators gives a constant plus power-modulated exponentially small corrections involving $2m_\pi$. It discusses small hadron and isospin dependence. Figure 5 includes interpolation to ART25 between 1 and 3 inverse GeV. Agreement in that interpolation region is not independent evidence. A pion contribution in this description cannot be identified directly with a pure-gauge signal. |

Kernel conventions include $K$ and $-2\mathcal D$. Shapes here refer to growth in magnitude or saturation after allowance for convention and scale. A nearly linear segment and an eventual constant can coexist. That observation leaves the finite-distance disagreement in the overlapping measurement region unresolved. None of these comparisons isolates the effect of gauge fixing, dynamical quarks, perturbative matching or finite volume on its own.
