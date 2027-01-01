# From seven lattice points to a joint fit with Drell–Yan data

[Parton calculations and machines](parton-machines.md) · [Gluon comparison](tmd-gluon.md) · [Shared propagators](nonlocal-partons.md)

An apparent increase in the number of quoted constraints on the quark Collins–Soper kernel need not signify a new set of configurations. This sequence also shows why the stage at which covariance information is available matters.

## What is public and what was reused

[Avkhadiev, Shanahan, Wagman and Zhao, 2023, Tables 1–2](https://arxiv.org/html/2307.12359v2#S3.T2) give seven values at $\mu=2$ GeV, $b_T=0.12,0.24,\ldots,0.84$ fm. The quoted unexpanded NNLL determination at this spacing goes from $0.12(12)$ through $-0.64(15)$ at 0.48 fm to $-1.24(68)$ at 0.84 fm. The table permits comparisons at those points without digitizing a figure. The seven marginal errors alone do not specify the joint likelihood. A public archive with the authors' complete correlator input, bootstrap replicas and analysis settings was not established in this search.

[The 2024 determination, Table I](https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.132.231901#page=3) includes the same 0.12 fm ensemble. Its $N_{\rm cfg}$ sequence 79, 469, 472, 523, 481 at $n^z=0,4,6,8,10$ and the staple extents match the earlier table. The [analysis](https://arxiv.org/html/2402.06725v1) explicitly refers to the earlier work on that ensemble. The other spacings are 0.15 and 0.09 fm. The sea uses $2+1+1$ HISQ flavours. The three valence clover pion masses in descending order of lattice spacing are 172(3), 149(1) and 179(1) MeV. Sources occupy a $2^4$ grid per configuration. The 16 Dirac structures and orientation averages add measurement channels, with mixing under renormalization. They do not give 16 independent samples of the gauge ensemble.

| Spacing | Evidence for transverse coordinates in the analysis | Points in the later finite-spacing fit |
|---|---|---|
| 0.15 fm | [Supplement, Figs. 9–20](https://arxiv.org/html/2402.06725v1) shows $b_T/a=1,\ldots,6$ for each of two axial structures | 6 |
| 0.12 fm | [Earlier numerical table](https://arxiv.org/html/2307.12359v2#S3.T2) has $b_T/a=1,\ldots,7$ | 7 |
| 0.09 fm | [Supplement, Figs. 21–36](https://arxiv.org/html/2402.06725v1) reaches $b_T/a=8$ in Figs. 28 and 36 | 8 |

The 2024 Table I caption states $0\le b_T/a\le 7$ across the ensembles. It cannot reconstruct the last row of this table. The supplement and the later [joint analysis, Table I](https://arxiv.org/pdf/2510.26489#page=3) agree on the count used. This distinguishes the geometries analyzed from all measurements that might have been made.

## Which continuum extrapolation?

The [2024 paper, Eqs. (5)–(9)](https://arxiv.org/html/2402.06725v1) averages the real estimators at bootstrap level over two structures, momentum pairs and $x\in[0.3,0.7]$, with inverse-variance weights. The authors could not resolve momentum-dependent power corrections separately. Transverse distances are not all matched between spacings. They fit the transverse shape and discretization simultaneously. The minimum-AIC model among those tried keeps the nonperturbative shape coefficient $c_0$ and the linear $k_1 a/b_T$ term with $k_1=0.22(8)$, fixing other parameters. The continuum band and the three finite-spacing datasets therefore encode overlapping information.

The paper credits Chroma, QLua, QUDA, QDP-JIT and QPhiX, with computing acknowledgements including Bebop and MIT SuperCloud. The source and momentum counts do not identify per-library times, GPU participation or the number of distinct inversions.

## Reweighting versus a new fit to the same lattice information

[Avkhadiev et al., Eqs. (4)–(14)](https://arxiv.org/pdf/2510.26489) use their own nonperturbative parameter $g_2$. Its normalization belongs to that fit. The following numbers are directly comparable within the paper.

| Input or operation | $g_2$ | Information entering the fit |
|---|---|---|
| Baseline | $0.186\pm0.033$ | Drell–Yan analysis with neural-network distributions |
| Lattice in that parametrization | $0.152\pm0.027$ | Reference extraction using the same shape convention as the new analysis |
| Reweight the baseline with continuum information | $0.164\pm0.020$ | 250 replicas, about 150 effective. The 21 values entered without cross-point correlations in this route. |
| Reweight with finite-spacing data | $0.165\pm0.020$ | Three blocks of 6, 7 and 8 with within-block covariance matrices from the lattice analysis. Cutoff coefficients are sampled. |
| Fit simultaneously | $0.167\pm0.015$ | 482 experimental plus 21 finite-spacing points. The experimental data use a half training and half validation split. All lattice points enter training. |

The last central value is about 10% below the baseline. The quoted standard deviation falls by about 55%, compared with about 39% for either reweighting. These percentages concern $g_2$ itself. The article also discusses uncertainty on the kernel as a function of separation. The six-point coarse block changes from mean $\chi^2=31.13$ to 11.5 under reweighting and 12.56 in the simultaneous fit. For the seven-point block the corresponding values are 6.30, 4.67 and 1.77. Better overall constraints coexist with unequal changes across subsets.

For finite-spacing reweighting the authors sample $k_1$ with mean 0.22 and standard deviation 0.08 from the earlier analysis. The $k_2$ distribution has mean zero and an assigned standard deviation of 0.1 after the earlier model selection omitted that term. The resulting agreement between central values tests sensitivity to these two analysis routes under the adopted assumptions. It does not validate a diagonal treatment of arbitrary continuum data. The $k_1$ information derives from the same underlying lattice study, so counting it as independent external evidence **as well as** a second lattice measurement would overstate replication. Sensitivity to a jointly inferred prior and full continuum covariance is not determined by the table.

The later reweighting and refit demonstrate use of existing measurements in an experimental analysis. They supply no measured reduction in the cost of generating those fields.
