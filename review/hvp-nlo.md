# The same vector correlator can have a different error budget at higher order

[Review](README.md) · [Leading-order combination](hvp-combination.md) · [HVP tail studies](hvp-tail-record.md) · [Wilson reweighting](wilson-reweighting.md) · [Light by light](hlbl.md)

Here the units are $10^{-11}$ throughout. The next-to-leading hadronic vacuum polarization (NLO HVP) is a particularly informative counterexample to inferring the precision of an integral from its noisiest correlator values. Two large terms almost cancel in the long-distance region. A third has two hadronic insertions. All three belong to the same order in the electromagnetic coupling.

## From moments to time kernels

[Chakraborty et al., 2018](https://arxiv.org/pdf/1806.08190) derived representations in terms of the subtracted polarization and Euclidean vector correlator. Their numerical demonstration used previously published Taylor coefficients on four-flavour ensembles at physical light mass and two spacings. They quoted $-93(13)$ in the units of this page. [Section III and Eq. 4.1](https://arxiv.org/pdf/1806.08190#page=7) distinguish quark-connected errors, an estimate of disconnected effects and an important separate uncertainty for omitted squared-logarithm terms in their representation of diagram 2(a). They assessed the size of the latter with experimental spectral data and assigned 10 in these units. Their total precision was limited by more than the lattice moments.

[Beltran et al., full analysis, version 3](https://arxiv.org/pdf/2603.06806v3#page=3) use time kernels and spatially summed vector correlators on 32 CLS ensembles, with $2+1$ improved Wilson flavours, six spacings from 0.039 to 0.097 fm and pion masses including the physical point. Their [LATTICE2025 proceedings](https://arxiv.org/pdf/2604.08351) report the same study. These two documents count once.

* [The simulation section](https://arxiv.org/pdf/2603.06806v3#page=10) specifies light-sector twisted-mass stabilization and reweighting, RHMC for strange, and two mass trajectories. Relative to the earlier work, H650 is new and several ensembles have increased statistics, including disconnected measurements on E300. The data overlap with earlier HVP studies. Equating the full input to an unchanged set of correlators would miss these additions.
* [The tail treatment](https://arxiv.org/pdf/2603.06806v3#page=16) uses spectral information from a generalized eigenvalue analysis on E250 and D200. This is the spectroscopy described in [Mainz's leading-order LD work, Appendix D](https://arxiv.org/pdf/2411.07969). The earlier results include scale and mass derivatives as well as the correlators. [The later paper](https://arxiv.org/pdf/2603.06806v3#page=31) provides derivatives for updating scale inputs without reprocessing the underlying correlators.
* [Figure 1 and §2.1](https://arxiv.org/pdf/2603.06806v3#page=4) place photon lines and muon loops in NLOa, electron and tau loops in NLOb and two QCD insertions in NLOc. The electromagnetic correction inside the hadronic insertion, sometimes denoted NLOd, is already part of the isospin-breaking correction to the leading result in this convention.

## Where the long-distance noise went

For a shared measured correlator $G$ with covariance $C$ and fixed weights $k_a,k_b$, the variance before extrapolation is

$$
\operatorname{var}[(k_a+k_b)^T G]
=k_a^T Ck_a+k_b^T Ck_b+2 k_a^T Ck_b .
$$

[The time kernels in Fig. 2 and §2.4](https://arxiv.org/pdf/2603.06806v3#page=8) have opposite contributions that cancel near 3.6 fm. Their sum downweights precisely the range where statistical noise, scale sensitivity and finite-volume corrections are large. The equation explains how this is possible. It does not predict the covariance of the final extrapolations.

[Table 1 of the proceedings](https://arxiv.org/pdf/2604.08351#page=6) gives the following isosymmetric results with statistical and systematic errors combined.

| Set | Short | Intermediate | Long | Total |
|---|---:|---:|---:|---:|
| a | −34.78(19) | −82.83(30) | −99.68(1.11) | −217.28(1.23) |
| b | 10.72(5) | 36.88(14) | 64.42(83) | 112.02(88) |
| a and b together | −24.05(13) | −45.95(16) | −35.28(31) | −105.29(40) |

The long-window error on the combined estimator is 0.31, compared with 1.11 and 0.83 individually. Adding the separate central estimates gives −35.26. The small difference from −35.28 is consistent with the authors' separate extrapolations. Inverting the variance identity using these three final errors as if they came from one fixed linear estimator would be unjustified. [The error decomposition in Figs. 11–13](https://arxiv.org/pdf/2603.06806v3#page=30) also changes with the combination.

The [continuum isovector correction from the reference volume to infinity, Table 3](https://arxiv.org/pdf/2603.06806v3#page=17), shows the same effect. The LD shifts for a and b are −2.93 and +2.45, versus −0.479 for their sum. This is the second stage of the correction. Individual ensembles first move to a common volume with the Hansen–Patella and Meyer–Lellouch–Lüscher descriptions, followed by the continuum shift from chiral perturbation theory.

## Two insertions and the physical result

[NLOc, §3.2 and Eq. 40](https://arxiv.org/pdf/2603.06806v3#page=18) requires a double time integral bilinear in two correlators. The symmetric kernel allows paired terms. The calculation uses no window subdivision for this smaller contribution and corrects directly to infinite volume. A product $G_1G_2$ receives $\Delta G_1 G_2+G_1\Delta G_2+\Delta G_1\Delta G_2$. The authors retain even the small last term. They find 3.78(9) for the isosymmetric contribution.

[Sections 4.3–4.4](https://arxiv.org/pdf/2603.06806v3#page=25) qualify what is determined directly. The authors estimate electromagnetic and strong isospin breaking using a spacelike representation and phenomenological input. They assign 50% uncertainty to each correction, treat the two sources as uncorrelated within a set and fully correlate the corrections to a+b and c across sets because of shared models. The net shift is 0.06(27). They estimate omitted sea charm and use a short-distance approximation for the small disconnected charm terms. The tau loop is estimated on E250.

[Equations 56–57](https://arxiv.org/pdf/2603.06806v3#page=29) give −105.33(61) for physical a+b, 3.75(10) for c and **−101.57(59)** for the total. The reported components of the total uncertainty are 0.26 statistical, 0.29 model spread, 0.31 scale, 0.27 isospin breaking, 0.18 continuum finite volume and 0.05 charm sea. These are the rounded contributions from the paper.

## Why two quoted significances differ

The same lattice estimate is reported as 1.4 standard deviations below the [WP25 reference](https://muon-gm2-theory.illinois.edu/white-paper-25/) of −99.6(1.3) and 4.6 below KNT19, −98.3(4). WP25 allows for the spread with a variant incorporating CMD-3 in the two-pion channel. The smaller difference and larger uncertainty each reduce the pull. These are comparisons against different data choices.

There is also a revision within the dispersive comparison. [Footnote 2 on p. 29](https://arxiv.org/pdf/2603.06806v3#page=29) explains a correction to NLOc that changes the CMD-3 variant from −100.8(6) to −100.6(6) and the mean from −99.6(1.3) to −99.5(1.2). The authors credit the updated numbers to A. Keshavarzi. The published WP25 summary and the later values are traceable separately.

The [computing acknowledgment](https://arxiv.org/pdf/2603.06806v3#page=32) identifies shared CLS fields, the spectroscopy collaboration, Mainz clusters, JUQUEEN and JUWELS among the resources. No matching device counts and times are given for the different diagram sets. A smaller error on a combined integral has a physical and statistical explanation here. It cannot be read as a measurement of faster hardware or lower cost per gauge field.
