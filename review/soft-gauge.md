# Soft gauge fixing, center tunneling and the baseline trajectory

[Review](README.md) · [Harmonic gauge dynamics](fourier-hmc.md) · [Riemannian HMC](riemannian-hmc.md) · [Gauge fixing along a forest](forest-gauge.md)

For an invariant action and observable, one can multiply the Wilson density by

$$
 \frac{\exp[-S_{\rm GF}(U)]}{Z_{\rm GF}(U)},\qquad
 Z_{\rm GF}(U)=\int dg\,\exp[-S_{\rm GF}(U^g)]
$$

using normalized Haar probability on the allowed gauge transformations. The denominator is constant along each orbit, and the orbit average of the ratio is one. The logarithmic derivative of that denominator is an expectation over transformations. Its accurate evaluation and estimation of a **ratio** of two such normalizations are different statistical problems.

## How the evidence changed

[The 2018 numerical implementation paper, Eqs. (2.10)–(2.13) and conclusion](https://arxiv.org/pdf/1812.05790#page=3) describes Grid code under test, warns that a few exponentials can dominate the endpoint estimate, and leaves the actual overhead and fermionic benefit open. There is a convention hazard in Sec. 3. If the kinetic energy contains $p^T D p/2$, the covariance is $D^{-1}$, so an isotropic standard Gaussian needs $D^{-1/2}$, even though the discussion after Eq. (3.4) refers to multiplication by $\sqrt D$. A trace convention can change an overall constant, not the relative spectrum. The later [Eqs. (4)–(6)](https://inspirehep.net/files/e40dffc47d2a37f9f82978cae11e4c54#page=4) specify the Gaussian through the exponent. The wording does not establish an error in a historical executable.

[Sheta, Zhao and Christ, Tables 3.1–3.2 and Fig. 3.2](https://arxiv.org/pdf/2108.05486#page=5) study periodic $8^4$ pure gauge at $\beta=10$. For length 0.6 and 24 steps, ordinary HMC gives integrated times 4.51(82) for the plaquette and 20.9(5.4) for $E(4)$ in MD time units. Soft gauge-fixed Fourier acceleration (GFFA) at $M=3$ with 200 inner samples gives 1.26(25) and 3.6(1.0). But with 40 inner samples in the phase comparison a center sector is trapped. The authors explicitly question the interpretation of the speedup. Agreement in local observables does not establish correct weights of the three sectors.

[Their fixed-boundary study, Sec. 4](https://arxiv.org/pdf/2108.05486#page=7) changes both the geometry and the statistic. For a $10^4$ cell at the same coupling the fitted single-exponential plaquette time is 0.97(14) for HMC length 0.5, 1.97(30) for HMC length 1, and 0.569(58) for GFFA length 0.7. Plaquette means are 0.783395(13), 0.783415(14), and 0.783101(10), respectively. The shift relative to the first control is 0.000294, less than 0.1% of the mean but much larger than either quoted statistical error. A comparison of bias requires matching the actual frozen links and the conditional target. One should not attribute this difference uniquely to noise, gauge fixing or step size from these tables. The moving checkerboard of cells is a proposal for extending the experiment. The reported one-cell rates establish no global tunneling rate.

## A later comparison changes more than the volume

[Huo, Christ and Urek, PoS LATTICE2024 063, Secs. 2–5](https://inspirehep.net/files/e40dffc47d2a37f9f82978cae11e4c54) use Wilson SU(3) on $16^4$, with unit boundary links or frozen boundary links taken from a periodic equilibrium configuration. They use $M=3$, 200 heatbath sweeps discarding the first 100, MD step 0.0125 and typically 10–20 thousand trajectories per ensemble. They **omit the acceptance step**, choosing the step size for plaquette agreement at the 0.1% level. This is a specific accuracy test. It is not an exact sampler certificate or a systematic error bound on flowed energy or topology.

* [Figs. 1–2](https://inspirehep.net/files/e40dffc47d2a37f9f82978cae11e4c54#page=5) report a reduction of about 3.4(4) in the integrated time of $E(8)$ in the length-one comparison. At length two the HMC/GFFA ratios are 1.7(4) at $\beta=10$ and 1.4(1) at $\beta=7$. Increasing trajectory length helps the HMC reference more.
* [Figs. 3–5](https://inspirehep.net/files/e40dffc47d2a37f9f82978cae11e4c54#page=7) show the benefit disappearing at $\beta=7$ with frozen boundaries at length 0.6, and below the authors' estimated transition in the unit-link length-one scan. The very weak $\beta=100$ case had strong length sensitivity, possibly a resonance.
* The transfer to a fermion-dominated calculation assumes the same expensive fermion work per step. No such timing is supplied by these pure-gauge comparisons. At equal target variance and negligible bias, an integrated-time ratio $R$ in MD units allows a cost ratio **per MD unit** below $R$. This includes the inner sampling, transforms, extra convergence checks and communications. A 1.4 ratio allows much less overhead than 3.4.

The message across these studies is conditional. Weak-coupling mode matching does work in some regimes. Changing the control trajectory, boundary law, integration error and infrared observable can all reverse a favorable conclusion. An exactly normalized change of variables and a fast transition measured at fixed local error solve different parts of the problem.
