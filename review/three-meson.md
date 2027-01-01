# Three-meson scattering at maximal isospin

[Two-meson workloads](pion-scattering.md) · [Quantization software](quantization-software.md) · [Contraction optimizer in source](two-baryon-machines.md) · [Many-pion charge sectors](many-pions.md)

Three different published endpoints are a spectrum, a fitted short-distance kernel and an infinite-volume amplitude. A useful comparison follows the dependence between them. The finite-volume spectrum reflects repeated pair scattering even in a theory with zero intrinsic three-particle kernel. A kernel consistent with zero therefore permits a strongly structured three-particle amplitude.

## How the definitions became connected

* [Hansen and Sharpe, 2014](https://arxiv.org/abs/1408.5933) obtained a determinant condition involving two-body information and a divergence-free three-body K matrix. The original setting has identical scalar particles, a symmetry forbidding odd vertices and restrictions on two-body phase shifts. The authors explicitly left the amplitude relation open. [The next paper](https://arxiv.org/abs/1504.04248) supplies that relation through integral equations.
* [Hammer, Pang and Rusetsky](https://arxiv.org/abs/1707.02176) develop a nonrelativistic effective field theory treatment using a particle and a dimer, including extraction from data and a threshold expansion. [Müller et al.](https://arxiv.org/abs/2110.09351) give a relativistically invariant formulation. [Mai and Döring](https://arxiv.org/abs/1709.08222) start from unitarity with an interacting pair and a spectator.
* [Jackura et al.](https://arxiv.org/abs/1905.12007) connect the infinite-volume representations. [Blanton and Sharpe](https://arxiv.org/abs/2007.16190) establish equivalence of the relativistic and finite-volume unitarity quantization conditions for identical particles. [Jackura](https://arxiv.org/abs/2208.10587) derives the scattering equations from unitarity and recovers the quantization conditions for three identical particles. The relations involve changes of representation. A finite partial-wave or threshold truncation imposed independently on both sides need not be mapped exactly.
* [Sharpe's LATTICE2025 review, §§2–3](https://arxiv.org/pdf/2601.04147#page=6) connects these lines of work. In the relativistic formulation $\mathcal M_3=\mathcal D(\mathcal K_2)+\mathcal M_{\mathrm{df},3}(\mathcal K_2,\mathcal K_{\mathrm{df},3})$. The first term includes the singular exchange processes. The second dresses the short-distance kernel. The subthreshold cutoff enters intermediate quantities and cancels in physical predictions in the full formalism. Its dependence can matter when comparing fitted coefficients across studies.

## Earlier tests ask different questions

[Hansen et al., Figs. 1–3](https://arxiv.org/abs/2009.04931) go through all three steps for $3\pi^+$ at $m_\pi\simeq391$ MeV, using anisotropic $20^3\times256$ and $24^3\times128$ lattices with 256 and 512 configurations. They display the dependence on two-pion invariant masses, with pair scattering alone already accounting for much of the structure. The paper names Chroma and QUDA. It does not give a distributed scaling comparison for the integral equations.

[Culver et al.](https://arxiv.org/abs/1911.09047) report agreement of levels below the inelastic threshold with predictions on several geometries. [Brett et al.](https://arxiv.org/abs/2101.06144) fit two-flavour GWUQCD spectra at about 315 and 220 MeV with a unitarity-based condition. A near-zero constant contact is compatible at the heavier mass. At the lighter one they detect energy dependence, with slope opposite to their leading chiral prediction. Their preferred analysis constrains two-body parameters using distributions from a separate cross-channel fit. Agreement of individual levels with a prediction and a multi-level constraint on a slope are compatible outcomes.

[Fischer et al., Table I and discussion](https://arxiv.org/abs/2008.03035) include a two-flavour 134 MeV point on $48^3\times96$, 1,604 configurations, and heavier points at 242 and 340 MeV, all at one spacing. Leading chiral theory describes the threshold term more successfully than the energy dependence. The two studies support caution about slopes, while their short-distance functions have distinct conventions.

## From stochastic LapH to a three-body fit

[Blanton et al., §§2.2–2.3](https://arxiv.org/pdf/2106.05590#page=5) use the first three CLS ensembles below. In their description a naive contraction already dominates the three-meson calculation. Common-subexpression elimination enables up to 20,000 correlators per configuration and source time, covering up to a billion diagrams by their counting. The nearly three-order speedup mentioned there belongs to a **different, two-baryon** application. The cited [public program](https://github.com/laphnn/contraction_optimizer/blob/d9f0ebccaa7ab2ccdc36031dd8c222d97e11860c/contraction_optimizer.cc#L27-L95) constructs a contraction sequence. The work acknowledges HIMster II and Mogon II.

| Sample | $m_\pi$ (MeV) | Geometry and temporal boundary | Configurations | Source times, rank, interlace |
|---|---:|---|---:|---|
| N203 | 340 | $48^3\times128$ open | 771 | 2, 192, 12 |
| N200 | 280 | $48^3\times128$ open | 1,712 | 2, 192, 12 |
| D200 | 200 | $64^3\times128$ open | 2,000 | 2, 448, 16 |
| E250 | 130 | $96^3\times192$ periodic | 505 | 4, 1,536, 16 |

[Dawid et al., Table I](https://arxiv.org/pdf/2502.17976#page=3) give the combined record, with full spin dilution, six light and three strange noises. They add E250 at the same approximate spacing of 0.063 fm, using randomly shifted evenly spaced sources and both propagation directions. Binning tests through size ten on selected energies support their unbinned E250 treatment for those observables. [The machine record](https://arxiv.org/pdf/2502.17976#page=36) assigns propagators to Frontera and Hawk and meson functions and contractions to Mogon II. This is a multi-machine workflow. Simultaneous node or GPU participation per solve is unspecified. The E250 and D200 sample counts differ from the isovector two-pion studies, even at equal Laplacian rank.

[The earlier identical-particle fits](https://arxiv.org/pdf/2106.05590#page=40) favour inclusion of an Adler zero in the two-pion parameterization and require d waves for acceptable descriptions in the cases studied. Three-particle levels can probe subthreshold pair dynamics. Nontrivial irreps help distinguish angular terms. [Draper et al., Table 7](https://arxiv.org/pdf/2302.13587#page=27) add nondegenerate mesons on D200 and N203. On D200 the compared $\pi\pi+\pi K+\pi\pi K$ fits use 22, 26 and 21 levels. Fitting laboratory energy shifts reduces common fluctuations compared with fitting boosted energies. A joint fit retains correlations that sequential fits can lose. Their quoted departure from zero of the three-body kernel changes from 3.4 standard deviations in the joint fit to 2.4 chained and 2.8 with the two-body result supplied as a prior. The joint fit itself gives $\chi^2=129$ for 60 degrees of freedom. The other two objectives and degrees of freedom differ. This tests particular summaries of correlated data and does not establish a generic weakness of Bayesian inference. [The authors report HDF5 jackknife samples as ancillary material](https://arxiv.org/pdf/2302.13587#page=48).

## Significance and fit quality on E250

The rows below connect the last columns of [Tables III–VI](https://arxiv.org/pdf/2502.17976#page=18) with [Tables IX–X](https://arxiv.org/pdf/2502.17976#page=23) in Dawid et al. Counts are pair levels followed by three-body levels. The last two columns are the authors' equivalent one-dimensional Gaussian significances for the joint null on the full fitted $\mathcal K_{\mathrm{df},3}$ and on its isotropic part within that fit. They are conditional on the model and estimated covariance. The fit $p$ value tests a different question.

| System, wave content as labelled | Levels | $\chi^2$/dof | Fit $p$ | Full $\sigma_{\rm eff}$ | Isotropic $\sigma_{\rm eff}$ |
|---|---|---:|---:|---:|---:|
| $3\pi$, s+d | 34 + 32 | 68.60/60 | 0.21 | 0.4 | 0.7 |
| $3K$, s+d | 40 + 53 | 129.57/87 | 0.002 | 11.4 | 7.7 |
| $\pi\pi K$, s+p | 25 + 24 + 23 | 77.53/63 | 0.103 | 0.2 | 0.4 |
| $KK\pi$, s+p+d | 25 + 40 + 50 | 204.42/105 | $2.2\times10^{-8}$ | 2.5 | 0.8 |

The $3K$ fit has strong internal evidence for a nonzero kernel but a low goodness of fit. Its cuts lie slightly above the nominal inelastic thresholds. For $KK\pi$ even the largest reported $p$ among the three displayed fits is $2\times10^{-7}$. [The discussion on p. 17](https://arxiv.org/pdf/2502.17976#page=17) attributes stress to small kaon energy errors and limited flexibility with stable fits. The 2.8-standard-deviation isotropic effect discussed there uses the **first**, s-only column of Table VI, with a different set of levels and strong anticorrelation of two parameters. Using that significance with the 115-level row would be a mismatch. The d wave in the extended fits is included selectively in the $KK$ pair. The authors explicitly qualify this truncation in footnote 6.

## From fit output to an amplitude

[Appendix C](https://arxiv.org/pdf/2502.17976#page=44) revisits earlier kaon spectra using the laboratory shift, changing the lower pair-energy support to $2\sqrt{M_K^2-M_\pi^2}$ to avoid the two-pion-exchange left-hand cut, and allowing additional d waves. Reanalysis does not add new configurations. [The discussion of cutoff dependence](https://arxiv.org/pdf/2502.17976#page=21) points out the weak-interaction leading chiral term is scheme independent, with dependence entering at the next order.

[Appendix D](https://arxiv.org/pdf/2502.17976#page=53) then solves integral equations using Nyström discretization. Their real smooth cutoff lacks an analytic continuation in complex momentum. They keep real integration intervals, shift singularities by $i\epsilon$ and subdivide at exchange cuts. In the equilateral example identical particles use three subintervals, whereas unequal masses can require six or seven pieces on each of two intervals. The order of limits is resolution to infinity, then $\epsilon$ to zero. Reported sub-percent convergence near $N\simeq100$, $\epsilon\simeq10^{-4}$ concerns that numerical step in the paper's units.

The resulting near-physical amplitudes in $J^P=0^-,1^+,2^-$ extend well beyond a threshold constant. [The conclusions](https://arxiv.org/pdf/2502.17976#page=35) distinguish improved statistical precision from residual finite-volume, chiral, mass-tuning, isospin and single-spacing systematics. Integral-equation convergence cannot absorb an inadequate spectrum fit or those systematics.
