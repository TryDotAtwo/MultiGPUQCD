# When 96 means two volumes and 112 needs fewer stochastic vectors

[Review](README.md) · [Axial charge](axial-charge.md) · [Loop measurements](loop-queries.md) · [Exact and multigrid low modes](corrected-measurements.md) · [Mellin moments](mellin.md) · [tmLQCD production](machine-crosswalk.md)

Two ETMC preprints use a common set of ensemble names and nearly the same measurement tables. A third paper shows a large memory extrapolation at a geometry also present in those tables. Matching only the lattice extents would identify the wrong physical system. Matching only the ensemble name would identify the wrong amount of work.

## Actual disconnected loop statistics

[Alexandrou et al., November 2026, Tables I–III and §II.A](https://arxiv.org/pdf/2611.10816#page=2) measure axial and tensor charges from near-physical $2+1+1$ twisted-mass clover fields. The isovector charge is obtained from the connected contribution. The full flavour analysis also needs disconnected loops and separate singlet and nonsinglet renormalization. For a loop the tabulated vector count per field and flavour is $12N_r N_{\rm Had}$ from spin-colour dilution, stochastic sources and hierarchical probing. A deflated eigenvector is a different object.

| Ensemble | Sites | $a$ in fm | Fields, connected / loops | Light deflated modes | Light vectors | Strange vectors | Charm vectors |
|---|---|---:|---:|---:|---:|---:|---:|
| cB211.072.64 (B64) | $64^3\times128$ | 0.07948(11) | 749 / 749 | 200 | 6,144 | 12,288 | 4,608 |
| cC211.060.80 (C80) | $80^3\times160$ | 0.06819(14) | 400 / 400 | 450 | 6,144 | 24,576 | 6,144 |
| cD211.054.96 (D96) | $96^3\times192$ | 0.056850(90) | 496 / 494 | 0 | 49,152 | 24,576 | 6,144 |
| cE211.044.112 (E112) | $112^3\times224$ | 0.04892(11) | 478 / 450 | 530 | 6,144 | 12,288 | 6,144 |

At D96 the original deflation implementation exceeded the available resources. The light loop instead used eight stochastic sources with 512 Hadamard vectors each. At E112 improved implementation and later hardware enabled 530 deflated modes and **one** stochastic source with the same Hadamard count. [The December helicity analysis, Table III and footnote 1](https://arxiv.org/pdf/2612.46881#page=5) explicitly identifies the earlier memory constraint and repeats the counts. Neither source isolates the effects of hardware and code. The eightfold difference is in light stochastic vectors per configuration, before eigenvector generation, changes in cost per solve, storage and contractions. It is not a measured time ratio.

The numerical factorization matters even within a row. For B64 charm the table gives $12\times32\times12$, whereas C80, D96 and E112 give $12\times512\times1$. A generic prose description of the probing distance alone cannot reconstruct the work. Neither table gives a contemporaneous per-flavour distributed timing. Facilities acknowledged in the charge paper include JUWELS, JUWELS Booster and JUPITER Booster.

## Why the 2,000-mode estimate is consistent with these runs

[Alexandrou et al., June 2026, Tables I and III, §V.E and Fig. 10](https://arxiv.org/pdf/2606.27072) consider low-mode averaging of **meson correlators** on B96. This is a spatial extent of 7.65 fm at about 0.07968 fm. D96 above has **the same site count** but a spatial extent of about 5.46 fm. E112 is about 5.48 fm. The B64 to B96 comparison holds spacing approximately fixed and enlarges the four-volume by $(96/64)^4\simeq5.06$. The D96 to E112 comparison mostly refines the spacing at similar physical size.

* The 400 fine modes of the B64 exact-LMA example required 16 nodes compared with a usual four or eight. Maintaining comparable spectral coverage at B96 was **estimated** to need about 2,000 modes, around 950 devices with 64 GB and at least 256 nodes in that installation. The usual B96 allocation was 32 GPU nodes.
* The reported B96 multigrid calculation used 54 nodes, 490 configurations, 11,200 sources for the improved multigrid estimator and 768 for the full correlator. The roughly twofold error reduction includes both contributions. The larger gain of about three in most residual components assumes more precise estimation of the control mean. The paper notes specific exceptions to uncorrelated noise addition at short times and for the conserved temporal vector current.
* Exact LMA for a bilinear correlator, a coarse approximation with its correction, and exact deflation of selected modes in a stochastic loop do not impose one common count of eigenvectors. Even on B64 the examples use 400 and 200 respectively. The published volume argument assumes preservation of the relevant spectral range. It does not predict the D96 or E112 loop tables.

## The connected work also changed

The charge calculation uses fixed sinks with a separate sequential inversion per separation. The number of source positions rises with separation to maintain statistical quality. [The helicity paper, §§II–III and Table II](https://arxiv.org/pdf/2612.46881#page=4) uses a local **one-derivative** axial operator for second Mellin moments and generalized form factors. It specifies separate sequential work for each sink projector and separation. For E112 both papers list $1,2,4,8,16,32,64,128$ source positions for $t_s/a=8,11,14,17,20,23,26,29$. Their field subsets differ.

| Published E112 coverage | Source-position and separation combinations, derived before projector factors |
|---|---:|
| Charge, 478 fields throughout | $478\times255=121{,}890$ |
| Helicity, 225 below 29 and 501 at 29 | $225\times127+501\times128=92{,}703$ |

Counting all eight separations on 501 fields for helicity would give 127,755. The longer-separation subset alone accounts for 64,128 of the 92,703 entries. The listed numbers of two-point sources per field also differ, 467 versus 311. These products count measurement combinations. Forward lines can be shared, different projector sets change the sequential work, and common fields induce statistical correlations. Matching counts do not prove reuse of the same stored solutions.

## Which uncertainty was averaged?

The charge paper's Fig. 4 uses two-state fits for the connected isovector axial signal. In §IV, the same fixed-sink setup supplies a temporal axial insertion at one unit of momentum. The authors use its sensitivity to pion–nucleon states to constrain the three-point energy gap in a shared fit with the forward signal. The two-point gap is fixed separately. Their statement of no extra cost for this current is conditional on what the existing contractions provide. The authors vary endpoint exclusions and minimum separation, selecting about 0.2 fm and 0.8 fm respectively there. The connected isoscalar axial contribution instead supports plateau fits. Sections on continuum extrapolation and systematics distinguish Akaike-weighted fits in $a^2$, including constant alternatives where dependence was mild, from changes of excited-state treatment assessed by a separate analysis. The quoted isovector and isoscalar axial results are $1.263(34)(26)$ and $0.458(16)(1)$. Treating each repeated source as independent, or transferring one channel's excited-state treatment to every flavour combination, would erase part of this distinction.
