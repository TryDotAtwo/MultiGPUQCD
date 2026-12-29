# TWQCD and DWFQCD, from a local CG kernel to many simulation streams

[Review index](README.md) · [Fifth-dimension design](fifth-dimension.md) · [Statistics](statistics-and-master-fields.md) · [Replica exchange](topology-and-replicas.md)

The same collaboration used multiple GPUs for three different reasons. They made one lattice fit, evolved many independent random streams, and explored bare parameters on smaller lattices. Only the first necessarily involves communication between devices on every iteration.

## The single-GPU starting point

[Chiu, Lattice 2009, §§4–5](https://arxiv.org/pdf/0911.5029#page=5) gives an unusually useful sequence on a GTX 280. A literal port attained 15 GFLOP/s, constant/texture storage 30, short-loop unrolling 50, coalesced layout 80, fewer local variables 100, and temporal-neighbour reuse 120. These are cumulative stages. Their order can affect each increment. The 4 GB T10 accommodated up to $24^3\times48\times16$ in that design. At publication, the MPI and OpenMP extension was in progress. [The GPU cluster poster](https://www.nvidia.com/content/GTC/posters/43_Chiu_Simulation_of_Lattice_QCD.pdf) describes 64 S1070 GPUs and 56 GTX 285s, with a sustained aggregate figure. It supplies no strong-scaling curve for one trajectory across 120 devices.

[Chiu et al., Lattice 2010, §§2–4 and Table 1](https://arxiv.org/pdf/1101.0423#page=5) describe the mixed-precision CG in detail.

* On the host a spin-colour real component varies fastest, then $s$. In the GPU layout four single-precision components are contiguous, then the fifth coordinate, then the remaining groups of four. Double precision uses pairs. Layout conversion enters transfers.
* Threads differing in $s$ share links, which have no fifth index. A temporal loop exploits repeated neighbours. Spin projection precedes colour transport. The chiral $M_5$ blocks have $2N_s^2$ real coefficients independent of site and colour. The implementation uses shared source data and register-held coefficients, along with generated kernels and reduction work fused into earlier operations.
* They implemented reliable updates and switched automatically to defect correction on failure. This is an early example of an algorithm fallback. It does not establish a specific failure probability or tuning policy.
* At $16^3\times32\times16$ the GTX 285 and 480 gave 181 and 233 GFLOP/s for mixed CG. Single-precision Wilson improved from 177 to 248 while single-precision $M_5$ fell from 346 to 331. The whole solver gained despite a component regression. At larger $N_s$ the quadratic coefficient count makes register capacity a different question.

[Chiu, 2013, §3](https://arxiv.org/pdf/1302.6918#page=6) describes moving gauge force and gauge updates to the GPU as well, and adding mass preconditioning. [The full 2022 paper, §II](https://arxiv.org/pdf/2204.01556#page=11) names the HMC program **DWFQCD**, states that it runs the entire trajectory on GPUs, and assigns the two one-flavour forces to different time scales. The implementation evidence for this specific program here is from the authors' descriptions. The code paths in [Grid and QUDA](fifth-dimension.md) belong to different programs.

## What was distributed?

| Study and target | Devices cooperating per stream | Work across streams and what was measured |
|---|---|---|
| [Two flavours, topological susceptibility](https://arxiv.org/pdf/1105.4414#page=5), $16^3\times32\times16$, $\beta=5.95$ | One | 30 GPUs independently generated 400 trajectories each per sea mass. After discarding 300 per stream, 3000 remained. Sampling every ten gave 300 fields per mass. Eight masses could run concurrently on a 250-GPU cluster. The authors report about five months. |
| [Reflection-symmetric DWF](https://arxiv.org/pdf/1503.01750#page=11), $24^3\times48\times16$, $2+1$ | Two Titans during the initial run, one per subsequent stream | 400 initial trajectories, first 240 discarded, 32 starts spaced by five. About 3300 subsequent trajectories, 330 fields. The two valence weight sets probe residual mass. |
| [Strange and charmed spectroscopy](https://arxiv.org/pdf/1701.02581#page=5), $32^3\times64\times16$, $2+1+1$, $m_\pi\simeq280$ MeV | Two Titans in a node, at least 6 GB each | 460 initial trajectories, 300 discarded, 32 starts spaced by five. 32 two-GPU nodes then generated about 2000 trajectories across streams, yielding 400 fields. The plaquette clover charge used for the history is described as qualitative. |
| [Physical-point preliminary report](https://arxiv.org/pdf/1811.08095#page=3), $64^4\times16$, $2+1+1$ | Eight 16 GB V100s in one DGX-1 | OpenMP mapping places P2P neighbours in a ring on NVLink and assigns four devices to each CPU. About 10 sustained TFLOP/s and a day per trajectory. About 50 post-thermalization trajectories, ten sampled fields. |
| [Follow-up at the physical point](https://arxiv.org/pdf/2002.06126#page=2) | Eight V100s per server | One server thermalized for about eight months. 10–16 servers each evolved a stream for about 6–10 months. About 2050 trajectories and 400 fields. This extends the previous effort. |
| [Beauty mesons](https://arxiv.org/pdf/2004.02142#page=13), $40^3\times64\times16$, $2+1+1+1$, $m_\pi\sim700$ MeV | Two 12 GB Titan X GPUs with PCIe P2P per stream. [The authors estimate](https://arxiv.org/pdf/2004.02142#page=2) a single device would need at least 19 GB | 257 initial trajectories, 187 discarded. 14 starts led to 14 two-GPU streams, 535 subsequent trajectories and 103 sampled fields. Table I's 76,349(146) s per trajectory, 173/257 accepted and $\langle e^{-\Delta H}\rangle=1.026(66)$ describe the **initial** run. |
| [Thermal study](https://arxiv.org/pdf/2112.02266#page=4) and [expanded analysis](https://arxiv.org/pdf/2204.01556#page=11), physical $u/d,s,c$ | 1–8 GPUs within one node, NVLink and/or PCIe | After thermalization, 8–16 units per ensemble, one stream each. The campaign used 10–20 DGX-V100 systems and other cards. Smaller $64^3\times(6,8,12)$ cases required a reported 8–22 GB. Fifteen hot ensembles at three spacings covered 155–516 MeV. |

The heavy-quark paper also describes [about a year of parameter searches](https://arxiv.org/pdf/2004.02142#page=12) with 200 heterogeneous GPUs. All could run the smaller lattices. Only 32 could be paired for 16 simultaneous full-size streams. That feasible capacity and the 14 streams actually used for the reported measurements answer different questions.

At the physical point one full complex 12-component spinor over $64^4\times16$ occupies $64^4\cdot16\cdot24\cdot4=24$ GiB in single precision. One parity is 12 GiB. Eight-way even distribution gives 3 or 1.5 GiB per GPU before halos, padding, gauge links, other fields and work arrays. The difference between keeping one and several vectors per rational pole is consequently a feasibility issue. EOFA changes the live set. This arithmetic is a lower-level storage count, not an allocation trace. A claim of nearly perfect scaling in the early report lacks the time-by-count data required to calculate efficiency here.

## An observable changes the rest of the job

In the [two-flavour calculation](https://arxiv.org/pdf/1105.4414#page=5), each retained field led to 240 low modes of $H_W^2$, a 64-pole sign approximation with the lower end tied to the projected spectrum, then zero modes and 80 conjugate pairs of overlap modes. The authors specify eigenmode residuals below $10^{-12}$ and a sign error below $10^{-14}$. They use the index for $\chi_t$ and $c_4$ and retain the modes. Their single lattice spacing limits discretization claims.

In the [larger physical-point study](https://arxiv.org/pdf/2002.06126#page=3), the authors deemed projection on $64^4$ too expensive. They used clover charge in Wilson flow from 0 to 256 with step 0.01, fitting a plateau and varying the fit range and rounding. This changes the measurement algorithm. Agreement of ensemble moments and agreement of individual configurations must be tested separately. The preliminary $am_{\rm res}=3.61(22)\times10^{-5}$ for the light quark became $5.77(17)\times10^{-5}$ in the 400-field report. The latter's stated inverse spacing 3.188 GeV and dimensionless central value give about 0.184 MeV, compared with 0.178 MeV printed in Table 1. The dimensionless ratio to the input mass 0.00125 is about 4.6% either way. Retain the scale determination together with each conversion.

## How much independence does branching buy?

The [2013 description](https://arxiv.org/pdf/1302.6918#page=7) and the [subsequent decay-constant analysis](https://arxiv.org/pdf/1404.3648#page=6) start child streams from configurations separated by five parent trajectories. They report a characteristic autocorrelation around ten trajectories from plaquette binning and topology. This does not determine the error for another observable, nor does it prove a bias. Independent random numbers after the split provide **conditional** independence.

Here is a covariance identity for a specific schedule. Let the parent be a stationary reversible Markov chain with transition $P$ and invariant law $\pi$. Take deterministic parent times $t_i$. Each child uses the same transition, with independent future random numbers independent of the parent given its start. Let $f$ be real, square-integrable and centered, and $\Gamma(k)=\langle f,P^k f\rangle_\pi$. For distinct children and depths $r,s\geq0$,

$$\mathrm{Cov}\big(f(X_{i,r}),f(X_{j,s})\big)=\Gamma(r+|t_i-t_j|+s).$$

Indeed, condition on the parent. The child means are $P^r f$ and $P^s f$ at their respective starts. For $t_i\leq t_j$ the inner product becomes $\langle P^r f,P^{t_j-t_i+s}f\rangle_\pi$. Reversibility moves the first power to the right. Within one child the covariance is instead $\Gamma(|r-s|)$. Shared starts, nearby starts and independent starts are distinct cases. With nonreversible kernels keep the adjoint, and with nonstationary starts keep the initial law. Adaptive start selection, shared random streams and subsequent swaps require other conditioning.

For $M$ streams, the same $n$ retained depths $r_a$ per stream, the omitted variance term in a calculation treating different streams as independent is

$$\frac{2}{M^2 n^2}\sum_{i<j}\sum_{a,b=1}^n
\Gamma(r_a+r_b+|t_i-t_j|).$$

For an eigenobservable with eigenvalue $0<\lambda<1$, each cross-stream term normalized by $\Gamma(0)$ averages to $\lambda^{|t_i-t_j|}(n^{-1}\sum_a\lambda^{r_a})^2$. Slow modes can survive many apparently independent starts. The sign and magnitude for a general observable need data. [Margossian et al. on nested convergence diagnostics](https://arxiv.org/pdf/2110.13017#page=4) use groups with exactly shared initial states to separate initialization effects. Applying that diagnostic to correlated but distinct starts without adapting its assumptions would change the design.

**A second distinction.** The [2009 proceedings](https://arxiv.org/pdf/0911.5029#page=5) use the phrase “accepted trajectories” for thinning. If one literally kept only changes of state, the resulting jump chain would have invariant density proportional to $\pi(x)\alpha(x)$, with $\alpha(x)$ the probability of leaving $x$. See [Rosenthal et al., Proposition 5 and Theorem 13](https://arxiv.org/pdf/1910.13316#page=11). Recording holding multiplicities recovers the original time average. The wording alone cannot determine the implementation. Keep attempted trajectory indices, rejected repetitions or their counts, parent links, independent random streams and measurement locations. These records make it possible to compare more GPUs per chain against more streams at a fixed uncertainty.
