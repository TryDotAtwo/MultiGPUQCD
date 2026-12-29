# Thermal topology across ensembles and computing campaigns

[Review index](README.md) · [Thermal charge screening](charge-proxy.md) · [Shape information](theta-information.md) · [TWQCD streams](twqcd.md)

[Bonanno, Fig. 1 and discussion, refs. 19–25 and 30](https://arxiv.org/pdf/2612.10674#page=5) highlights two tensions, between determinations using disconnected chiral susceptibilities above roughly 300 MeV and among domain-wall studies. Following the references back to their estimators changes both comparisons. The counts below also exhibit a cost that a fixed-number-of-trajectories benchmark misses.

## Two fermionic routes and the gluonic cross-check

In the conventions of [Kotov, Lombardo and Trunin, Eqs. 3.12–3.14](https://arxiv.org/pdf/2502.15407#page=8), the index relation gives $\chi=m_\ell^2\chi_{5,\mathrm{disc}}$ with the corresponding chiral normalization. Replacing the pseudoscalar disconnected susceptibility by the scalar one **adds** a symmetry approximation in the restored regime at nonzero mass. A cheaper scalar trace cannot supply sector labels. Check mass scheme, flavour factors, renormalization, restoration and cutoff corrections before pooling values.

| Study | What was actually measured | What limits the comparison |
|---|---|---|
| [Petreczky, Schadler and Sharma, §§2–4 and Fig. 5](https://arxiv.org/pdf/1606.03145) | HotQCD equation-of-state fields, $2+1$ HISQ, $m_\ell=m_s/20$, Goldstone pion 160 MeV, $N_\tau=6,8,10,12$, $N_s=4N_\tau$. About 500 to 13,000 fields depending on parameters, usually ten trajectories apart. Improved clover charge with a stated 20% prescription near the next integer, Symanzik flow and plateau checks. Also $m_\ell^2\chi_{\rm disc}$ from existing data. | Opposite approaches towards the continuum for the two estimators. Abruptly smaller errors at high temperature raise a freezing concern. Exclusions and separate fit intervals matter. Omitting the quartic cutoff term in one gluonic extrapolation raises the continuum estimate by 15–25%. Separate fits agree within errors before the joint treatment. The high-temperature gluonic exponent $1.85(15)$ describes $\chi^{1/4}$, not $\chi$. |
| [Kotov et al., §§2–6 and Fig. 9](https://arxiv.org/pdf/2502.15407) | $2+1+1$ Wilson twisted mass, pion about 135 MeV, fixed scale at each of three spacings, varying even $N_t$. They checked subsets of 24 noise sources and found gauge noise dominant at that count for their chiral measurements. Also an improved gluonic charge at 0.063 and 0.444 fm². | They find smaller values than HotQCD and Wuppertal–Budapest around and above 250 MeV, with much larger errors in their own gluonic cross-check. They report integrated autocorrelations below ten saved configurations and flag a possible size effect at 320 MeV. A change of fit range, pion mass, sea content, aspect ratio and cutoff treatment is entangled. See [rounding and shape](theta-information.md). |
| [Gavai et al., Tables I–II and Figs. 4–6](https://arxiv.org/pdf/2411.10217) | $2+1$ Möbius domain-wall sea, Iwasaki gauge action, $32^3\times8$, 149–186 MeV, pion 129.2(5) MeV. Topology from overlap zero modes, sign/Ginsparg–Wilson precision reported at about $10^{-9}$ or better. The chiral traces instead use 40 noise vectors, CG tolerance $10^{-8}$ and unbiased products. | Roughly a tenth of their generated configurations entered the MDWF comparison of topology with extrapolated HISQ. They find agreement and a steep fourth-root exponent $2.8(1)$ above 160 MeV **in this short range**. This gives no direct conflict with a fit above 240 MeV. Changing Hasenbusch and integration schedules reduced generation time by about 20% with high acceptance. That gain covers neither the zero-mode analysis nor continuum systematics. |

The 2016 high-temperature fit and its normalization relative to the dilute gas address different questions. The chiral response to changing $m_\ell$ can itself depend on temperature. [A derivative at a heavier mass](topology-response.md) helps assess such a change without assuming exact quadratic scaling all the way to the physical point.

## A fixed-temperature comparison with actual counts

[Kanamori et al., §§2 and 4, Figs. 2–5](https://arxiv.org/pdf/2603.23022) used physical $2+1$ Möbius domain-wall fermions, scale factor 2, $L_s=12$, residual mass correction, three stout steps at 0.1 and tree-level Symanzik gauge action. They used **Grid for generation, Grid/Hadrons for chiral measurements and Bridge++ for charge**, on Fugaku. There are nine streams per parameter set and charge every ten trajectories. This is evidence for a mixed-library workflow on CPUs. It does not time HMC in Bridge++ or validate a GPU port.

At 250 MeV, all three rows below have aspect ratio 4, hence the same nominal physical four-volume. The counts come from the red annotations in [Fig. 3](https://arxiv.org/pdf/2603.23022#page=6). The authors round for the **histograms** and explicitly use **unrounded** clover $Q$ for $\chi$. Keep these separate. For $m$ measured fields and $h$ rounded nonzeros, the last column is $N_s^3N_t m/h$ divided by its first-row value.

| Lattice | $h/m$ | Measured fields per hit | $\sqrt{8t}\,T$ at $t/a^2=5$ | Relative sites represented per hit |
|---|---:|---:|---:|---:|
| $40^3\times10$ | 211/2469 | 11.70 | 0.632 | 1 |
| $48^3\times12$ | 176/4689 | 26.64 | 0.527 | 4.72 |
| $64^3\times16$ | 15/1969 | 131.27 | 0.395 | 73.5 |

The ratio factors into $1.6^4$ for the four-dimensional field and about 11.2 for the change in the measured frequency. A common fifth extent or common sampling stride cancels. This is a count of sites in measured fields per observed event, **not a time ratio**. It contains neither iterations, correlations and acceptance nor the cost per site, communication and storage. Hits within a long excursion can be highly redundant. Even if solver time per site were constant, imposing a fixed number of fields would answer the wrong question for a rare-sector target. The data alone cannot attribute the change to tunnelling, the action, or the finite-spacing definition. The authors leave the continuum analysis open and note hints of a volume effect at aspect ratio 3.

At 400 and 500 MeV on $40^3\times10$ the counts are **1/5649 and 0/5109**. The chosen flow time no longer clearly lies on a plateau. An exact zero for the rounded sample at the latter temperature is compatible with a positive unrounded second moment. Their preliminary paper discusses freezing. A tiny equilibrium probability also makes transitions hard to observe.

## Testing an apparent discrepancy against size and smoothing

[TWQCD, Tables III–IV, Eqs. 26–27](https://arxiv.org/pdf/2204.01556#page=16) used physical $2+1+1$ optimal domain-wall quarks, Wilson flow and clover charge at **fixed physical** $t=0.8192$ fm² chosen to reach a plateau. The error includes a comparison with nearest-integer charge. A separate [paired-field analysis](charge-proxy.md) addresses a different flow time and sample.

For aspect ratio $A=N_s/N_t$,

$$
\mu=V_4\chi=A^3\chi/T^4=N_s^3 N_t\,(a\chi^{1/4})^4.
$$

| TWQCD lattice | $T$ (MeV) | $a$ (fm) | $\chi^{1/4}$ (fm$^{-1}$) | $\mu$ from central values | Fields times $\mu$ |
|---|---:|---:|---:|---:|---:|
| $64^3\times6$ | 516 | 0.0636 | 0.202(7) | 0.0428 | ≈130 for 3038 fields |
| $32^3\times6$ | 512 | 0.0641 | 0.207(14) | 0.00610 | ≈6.7 for 1093 fields |

Nearly equal fourth roots do not imply comparable numbers of hits. The last column estimates total squared charge, not an integer count. The two volumes also have slightly different temperature and scale determinations. A fit in $T$ and $a^2$ across ensembles is different from a pointwise continuum extrapolation at 516 MeV.

**Conditional diagnostic.** Transplanting just the dimensionless $\chi/T^4$ of the first row to $A=4$ divides $\mu$ by $(64/24)^3\simeq18.96$. Suppose *additionally* that these moments refer to the same integer law supported on $0,\pm1$ and measurements are independent in equilibrium. Then $\mu\simeq0.00226$ would give about 11.5 expected hits in 5109 draws and a probability of no hits of about $10^{-5}$. At the opposite dependence extreme of a constant draw through each of nine independent equilibrium streams, that probability would be about 0.98. These are sensitivity calculations, **not** an inferred probability of freezing or a significance test between papers. An autocorrelation time for some other observable cannot be used to replace 5109 by a universal effective count. For a broader integer law with known $D=\mathbb E[Q^2(Q^2-1)]$, a direct refinement is $\max(0,\mu-D/4)\le P(Q\ne0)\le\mu$, by checking each integer. No such integer bound transfers automatically to the unrounded charge.

The smoothing prescriptions also differ drastically. At 516 MeV the TWQCD radius in thermal units is $\sqrt{8\times0.8192}\,516/197.33\simeq6.69$. The 2016 study caps its main flow at $t/a^2=2$, giving $4/N_\tau$ and checks longer flow. The Fugaku study uses $\sqrt{40}/N_t$. [Cè et al., Eqs. 2.8–2.13](https://arxiv.org/pdf/1506.06052#page=3) explain the continuum total derivative protecting the **integrated** charge under smooth flow with vanishing boundary term. This does not protect every local correlator or discretized sector assignment. A large thermal radius by itself does not disprove a global charge measurement. Conversely keeping $t/a^2$ fixed drives $t$ to zero in physical units and does not force cutoff terms scaling as $a^2/t$ to vanish.

The most informative existing records would be per-stream unrounded and rounded histories at common and neighbouring flow times, paired index comparisons where available, scale and mass data, and agreement under a stated limiting prescription. Those distinguish estimator changes, insufficient sector visits and cutoff effects more directly than a fresh timing of an inversion. If the bottleneck is support in the target measure, [replica exchange](topology-and-replicas.md), [biased ensembles](rare-sectors.md) or a controlled fixed-sector method change the relevant workload.
