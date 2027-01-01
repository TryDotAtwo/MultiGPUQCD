# Inclusive semileptonic charm decay across two lattice programs

[Exclusive final states](multihadron-decays.md) · [Energy resolution](spectral-noise.md) · [Fugaku hardware](fugaku.md)

A four-point measurement samples a sum over allowed final states. Once external mesons have been isolated, its Euclidean time dependence is a Laplace transform of the hadronic tensor. The target is a phase-space integral of that tensor. Its energy endpoint moves with spatial momentum. The problem changes if the calculation omits a flavor channel, resolves only connected contractions, or returns a smeared integral at fixed lattice size.

## Put the widths on the same scale first

The closest pair below is the **Cabibbo-favored coefficient** of $|V_{cs}|^2$. The uncertainty definitions and diagram coverage still differ.

| Source | Quantity in $10^{-14}$ GeV | Content |
|---|---:|---|
| [De Santis et al., Table VI and App. B](https://arxiv.org/pdf/2504.06063) | $8.53(46)(30)$ | $c\to s$ coefficient. Statistical and systematic errors. |
| [Kellermann et al., Table II and §VI](https://arxiv.org/pdf/2604.22201) | $8.84(47)^{+0.44}_{-0.55}$ | Same flavor transition, connected only. Fit error includes treatments of resolution and volume. The asymmetric error is the spread under continuum and pion-mass fit variations. |
| [De Santis et al., companion letter, Table I and Eq. (7)](https://arxiv.org/pdf/2504.06064) | $12.60(79)(49)$ | $c\to d$ coefficient **before** CKM suppression. |
| [Same letter, Eq. (7)](https://arxiv.org/pdf/2504.06064) | $8.72(47)(31)$ | Sum of the first and third rows weighted by $0.975^2$ and $0.221^2$ respectively. A separately studied strange-spectator channel was judged negligible at that precision. |

The first two central values differ by 0.31 in these units, smaller than either first uncertainty. The weighted $c\to d$ term alone is about 0.62. Equating the second row to the last would conceal a change of observable. The detailed article and letter share data. The [conference overview](https://arxiv.org/pdf/2502.15519) is part of that same research line.

The comparison matters when extracting CKM elements. The letter gets $|V_{cs}|=0.951(35)$ by fixing $|V_{cd}|$ and using a combined experimental width. The separate connected analysis gives $0.967(28)^{+0.024}_{-0.029}$ with BESIII and $0.984(41)^{+0.024}_{-0.032}$ with CLEO, omitting Cabibbo-suppressed channels. The first two normalized lepton-energy moments in the letter agree with experiment, yet the favored contribution alone already agrees within errors. That comparison provides little leverage on $|V_{cd}|^2/|V_{cs}|^2$. The moment numerators in Table I are both divided by the **favored** width, even in the second column. The combined prediction is a ratio of weighted sums.

## Different data behind the integrals

| Study | Ensembles and sampling | How the limits enter |
|---|---|---|
| [Twisted mass, Tables I–III and Figs. 7, 11–12](https://arxiv.org/pdf/2504.06063#page=12) | Four spacings, physical light masses, $2+1+1$ sea. Configuration count × stochastic hits per configuration is B48 $400\times5$, B64 $300\times3$, B96 $300\times2$, C80 $600\times2$, D96 $300\times2$, E112 $300\times2$. Twisted spatial boundary conditions. Source–sink separations 48, 56, 56, 65, 78 and 91 steps respectively. | Hansen–Lupo–Tantalo (HLT) reconstruction at finite smearing. Two endpoint kernel shapes. At the coarsest spacing the spatial sizes are about 3.8, 5.1 and 7.6 fm. The analysis interpolates to a common size near 5.5 fm and uses the difference with B96 in estimating the residual volume uncertainty. Applying this estimate after the continuum extrapolation assumes separation of cutoff and long-distance effects. |
| [Möbius domain wall, Table I and Eqs. (17)–(20)](https://arxiv.org/pdf/2604.22201#page=9) | $2+1$ sea. At $a^{-1}=2.453$ GeV three $32^3\times64\times12$ ensembles with $100\times2$ configurations × source times each and one $48^3\times96\times12$ with $100\times4$. At $3.61$ GeV, $48^3\times96\times8$ with $50\times8$. Pions span 226–499 MeV. Four Fourier momenta, plus three on the larger coarse volume. | A fit isolates a low-lying contribution for direct integration. Chebyshev reconstruction treats the rest. A simultaneous momentum, mass and spacing fit includes momentum-dependent cutoff effects. Two spacings limit that extrapolation. A two-kaon model with a fitted, volume-independent normalization describes finite-size effects. The simulated $\phi$ is stable against $K\bar K$ decay. The authors flag an amplitude correction in note 36 and report no effect on their previous volume corrections. |

Multiplying the configuration and source columns measures neither independent gauge statistics nor inversion count. The first calculation compares two source–sink separations on B64. The 48-step entry at the same cutoff belongs to the smaller B48 volume. The second calculation uses a large and a small coarse volume **at different masses**, so the table alone supplies no matched fixed-mass volume extrapolation.

### How large is a neglected diagram?

In [Figs. 2–5 and 20–22 of the twisted-mass study](https://arxiv.org/pdf/2504.06063), connected currents use the Osterwalder–Seiler prescription. The weak-annihilation term uses a twisted-mass prescription with the vector and axial renormalizations interchanged. It is measured on B64 at two dimensionless momenta, 0.10 and 0.20. For the displayed sigmoid kernel with $\sigma m_{D_s}=140$ MeV the reconstructed contribution is of order $10^{-3}$ of the connected one. Its correlator can still have a statistically resolved signal. Two momenta on one ensemble do not establish a uniform bound through the continuum limit.

A separate disconnected current–current graph is dropped on a spectral-support argument using a partially quenched flavor assignment. Its states are taken to lie above the physical endpoint. A Euclidean correlator can contain such states. The argument concerns the unsmeared decay window. In the domain-wall calculation [note 34 and §VI](https://arxiv.org/pdf/2604.22201) instead explicitly identify a connected $\eta_s$ and discuss the missing physical $\eta,\eta'$ channels. Grouping all these omissions under one percentage would lose the distinction.

### A bound and a probability model for the same missing orders

[Kellermann et al., §§5.4–5.5, Eqs. (5.21)–(5.22)](https://arxiv.org/pdf/2504.03358#page=30) distinguish two estimates. For a normalized positive spectral measure in the mapped interval, a Chebyshev moment $m_j$ obeys $|m_j|\le1$. For a fixed kernel and finite approximation of order $N$, the unknown part above the data-supported cutoff $J$ obeys

$$
\left|\sum_{j=J+1}^{N} c_j m_j\right|\le\sum_{j=J+1}^{N}|c_j|.
$$

Replacing its uncertainty by $\sqrt{\sum_{j>J}^{N}|c_j|^2/3}$ uses uniform marginals on $[-1,1]$ and zero cross-covariances in that variance calculation. Boundedness does not give those covariances. For example, a single spectral line has $m_{2j}=2m_j^2-1$ in ordinary Chebyshev coordinates. High orders can share strong constraints even when the data no longer determine them. The first inequality alone covers neither the residual beyond $N$ nor an extrapolation to zero smearing. A dominant state near the endpoint is the explicit difficult case in the paper. The later analysis uses $\sigma=1/N$ and treats the fitted lowest contribution separately. Its agreement with the HLT result tests an integrated observable under two treatments of the missing information.

## What is available for reanalysis?

[Appendix A, refs. 61–62](https://arxiv.org/pdf/2504.06063#page=33) distinguishes the final bootstrap results in the supplement from the [Bonn data release](https://doi.org/10.60507/FK2/VQFYKW) of intermediate samples at fixed lattice spacing and positive smearing. The [archive description](https://bonndata.uni-bonn.de/api/datasets/export?exporter=html&persistentId=doi%3A10.60507%2FFK2%2FVQFYKW) lists a readme and the sample archive. These permit downstream analysis within the recorded variables. Raw gauge measurements and device traces do not follow from those bootstrap data.

The domain-wall study names Grid and Hadrons for correlators, and lsqfit, corrfitter and gvar for much of the analysis. The [twisted-mass letter](https://arxiv.org/pdf/2504.06064#page=6) credits facilities including JUWELS, SuperMUC-NG, Marvin, TACC, HAWK and LUMI. The acknowledgments supply no common cost per independent measurement or stage-specific GPU count.
