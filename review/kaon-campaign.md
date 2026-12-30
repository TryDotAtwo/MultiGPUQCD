# A boundary can change both the state and the best algorithm

[Review](README.md) · [Library design](library.md) · [Deriving the source count](symmetry-solves.md) · [Boundary placement](cstar-placement.md) · [Grouping sources](campaign-groups.md) · [Bias correction](corrected-measurements.md)

**Two kinds of choice appear in the same kaon calculation.** Going from periodic to G-parity spatial boundaries changes the finite-volume system, its ensemble and the route to on-shell kinematics. Changing the representation of a G-parity operator can leave that problem intact. Only the second is ordinarily a transparent implementation choice. The reported resource saving combines a change of representation, of evolution algorithm and of node count.

## What the physics asks for

For the $I=0$ final state in $K\to\pi\pi$, a pair of nearly physical pions at rest is too light. With G-parity the pion is antiperiodic in each selected direction and isospin is preserved for the degenerate light doublet. The smallest free one-pion momentum magnitude in a cube with three such directions is $\sqrt{3}\pi/L$. Tuning $L$ can bring the **interacting** two-pion ground-state energy near the kaon mass. Energy matching and the finite-volume normalization still have to be established.

* [Christ, Kelly and Zhang, §§III and VI](https://arxiv.org/pdf/1908.08640#page=13) discuss a two-flavour field, doubling a direction with appropriate signs, and shifted wraps for further directions. Naively doubling every direction introduces redundant work. A lone charge-conjugating strange field does not give the required translation-invariant kaon interpolator. They introduce a degenerate partner and [analyze the strange determinant at finite volume](https://arxiv.org/pdf/1908.08640#page=35), with an exponential-suppression argument. The number of stored components does not specify the number of sea flavours.
* [RBC/UKQCD 2020, §§II–III](https://arxiv.org/pdf/2004.09440#page=9) use three spatial G-parity directions, $32^3\times64$, $L_s=12$, $2+1$ Möbius domain-wall fermions, Iwasaki+DSDR, $a^{-1}=1.3784(68)$ GeV and 741 measured configurations. The [quoted $I=0$ amplitude](https://arxiv.org/pdf/2004.09440#page=1) has statistical and systematic errors. Excited-state control still mattered even with the desired state lowest.

## Which improvement was measured?

[Kelly, Lattice 2022, Figs. 3–4](https://inspirehep.net/files/6ff3eb862eca1a50ee431abb51344695#page=8) described the Grid/CPS effort, with a $40^3\times64\times12$ run on 32 Perlmutter nodes (128 A100s). At 83% acceptance, a trajectory took 5.9 h on Slingshot 10 and 4.7 h after the Slingshot 11 upgrade. The finer $48^3$ run had difficulty obtaining good acceptance within job constraints during thermalization. The plotted continuum projections did not constitute measurements at both finer spacings.

For the subsequent **40ID** comparison, use the baseline in [Kelly, Lattice 2023, §6](https://pos.sissa.it/453/335/pdf#page=6). This is a physical-mass run at about $a^{-1}=1.72$ GeV with $b+c=2$ and three G-parity directions.

| Production comparison on Perlmutter | Nodes | Hours per trajectory | Node-hours per trajectory |
|---|---:|---:|---:|
| Original tuned G-parity | 32 | 4.36 | 139.5 |
| X-conjugate | 32 | 1.12 | 35.8 |
| X-conjugate, selected for production | 16 | 1.61 | 25.8 |

The matched allocation gives $4.36/1.12\simeq3.89$ in throughput. The 16-node run gives $4.36/1.61\simeq2.71$ in elapsed-time ratio and $139.5/25.8\simeq5.4$ in resource ratio. If two independent streams are ready, fit and run concurrently without interference, two 16-node groups can complete $2(1.12)/1.61\simeq1.39$ times as many trajectories as one 32-node group. A dependent continuation of one chain cannot exploit that hypothetical schedule. The report describes six streams.

The [change of variables, §§3–5](https://pos.sissa.it/453/335/pdf#page=4) uses the real structure of the Dirac operator, a real pseudofermion integral and a field-independent Jacobian. It permits a single-flavour representation with a conjugating spin transformation at the seam. The light action changes from EOFA to an ordinary squared-operator action, the strange from RHMC to EOFA. Hasenbusch splittings change from 5 to 11 and 1 to 3 respectively. A force-gradient scheme replaces the earlier Omelyan scheme, with reported outer steps 0.125 versus 0.07 MD time units and new acceptance 91%. Thus attributing 5.4 solely to halving local work would be unjustified. [Fig. 2 and §6](https://pos.sissa.it/453/335/pdf#page=7) find comparable integrated times around 15–20 MD units on selected diagnostics, with limited old statistics. These do not determine the autocorrelation of every weak operator.

## The measurement has a different optimum

[Kelly, Lattice 2024, pp. 5–6](https://pos.sissa.it/466/343/pdf#page=5) reports about 9,700 post-thermalization trajectories. A possible 485 measurements at stride 20 is a projection. The work uses 2,000 low modes, stochastic high modes with flavour dilution and split-grid distribution of 1,536 inversions over single-node subdomains. Eigenvector generation and suitable source inversions each benefit from the symmetry. The measurement took 6.2 h on **80 Polaris nodes**, with 111 configurations measured at the time. Preliminary results used 81 U1H measurements without a full systematic error or autocorrelation analysis. The authors discuss separate comparisons with the original sources. Combining the two reported factors of two multiplicatively would confuse distinct work phases. Adding Polaris node-hours to Perlmutter node-hours as a universal time unit would introduce a further ambiguity.

## A competing physical strategy

[Blum et al., 2023, §§II–III](https://arxiv.org/pdf/2306.06781#page=8) used periodic boundaries on $24^3\times64$, $a^{-1}=1.023(2)$ GeV. A variational analysis separates levels including an excited state near the physical energy. Spin, colour and time dilution require 768 inversions for each of light and strange. There are 258 configurations, 14 with the exact all-mode-averaging correction. [The interpolation discussion](https://arxiv.org/pdf/2306.06781#page=52) explains why a further high level can introduce systematics even when available.

[Tomii, Lattice 2024, §§2–3](https://arxiv.org/pdf/2501.18077#page=3) reports roughly doubled coarse statistics and adds $32^3\times64$. On the coarse ensemble the approximation uses shorter fifth extent than the target, on the finer both use $L_s=12$. The authors use different sloppy stopping points and assess the paired correction. The first excited levels are about 6% and 11% above the kaon respectively. [After applying the corresponding Lellouch–Lüscher factors](https://arxiv.org/pdf/2501.18077#page=6), most compared matrix elements agree with the G-parity results, with tension for $Q_7,Q_8$. The [Lattice 2026 abstract](https://indico.global/event/16565/contributions/161809/) specifically addresses interpolation through the on-shell vanishing of the pseudoscalar-density matrix element, subtraction dependence and first $48^3\times96$ results. That abstract alone does not settle the tension.

The periodic approach can reuse ensembles and eigenvectors. It needs appropriate level spacing, operator coverage, a controlled interpolation and its uncertainties. Compare future generation, measurement and analysis cost at a common error on the desired amplitude, allowing for existing data. Neither a fixed trajectory ratio nor the availability of a large periodic box selects the physical strategy. For MultiGPUQCD the transferable opportunity is to recognize which field and source subspaces admit a cheaper representation **inside** either specified calculation, then reconsider the partition and memory footprint.
