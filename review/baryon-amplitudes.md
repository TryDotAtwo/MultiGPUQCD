# Two separations, three leading structures and several ensemble counts

[Review](README.md) · [Meson amplitudes on accelerators](parton-machines.md) · [Local moments](mellin.md) · [Wilson-line subtraction](flowed-lines.md) · [Baryon contractions](open-color.md)

For a leading-twist three-quark light-cone distribution amplitude (LCDA) the fractions obey $x_1+x_2+x_3=1$. Two independent coordinates remain. With one quark fixed at the spatial origin of the operator, the other two displacements $z_1,z_2$ generate three relevant separations, $|z_1|$, $|z_2|$ and $|z_1-z_2|$. Even for a fixed hadron momentum, equal-time measurements, short-distance normalization, large-distance completion and matching can have different dependences on these distances.

## What the earlier calculations supplied

| Route | Scope of the result |
|---|---|
| [RQCD local operators](https://arxiv.org/pdf/1903.12590) and [updated conversion, Appendix E](https://arxiv.org/pdf/2411.19091#page=12) | Normalizations and first moments for the baryon octet across five lattice spacings. The update changes the conversion and low-energy constants. Near $\mu^2=4$ GeV$^2$ the one- to two-loop changes are about 1.5% for the illustrated multiplet without derivatives and 4.5% for the one-derivative example. A reconstruction from the first moments needs a shape assumption. |
| [Han et al.](https://arxiv.org/pdf/2308.16793) | Equal-time matching and hybrid counterterms for a light baryon. The prescription combines short-distance ratios with self-renormalization at longer distances. |
| [Single-ensemble $\Lambda$ result](https://arxiv.org/pdf/2411.12554#page=7) | One leading structure, a simplified ratio and a simplified large-distance fit. F32P30, $32^3\times96$, $a=0.07746(18)$ fm, $m_\pi=303.2(1.3)$ MeV, 777 configurations with $9\times6$ source positions each and boosts of 2.52, 3.02 and 3.52 GeV. The simulation section resolves the ambiguous singular wording in the conclusion. The authors report Chroma and QUDA through HIP. |
| [Three-spacing hybrid study](https://arxiv.org/html/2508.08971v1) and [Baryons 2025 proceedings](https://arxiv.org/pdf/2606.18777) | Zero-momentum data at about 0.105, 0.077 and 0.052 fm determine the line divergence. The authors show renormalized quasi-amplitudes for $\Lambda$ axial and proton vector and tensor structures near 0.5 and 2 GeV. The paper reports PyQUDA and QUDA through HIP. |
| [Gradient-flow construction](https://arxiv.org/pdf/2510.14325) | A separate one-loop treatment retaining finite flow time for the baryon kernel. Its conclusion leaves lattice results for later work. The word “hybrid” alone cannot identify how the power subtraction was obtained. |

## Why the proton appears in a calculation of the Lambda

[The seven-ensemble methods article, Eqs. 12–14 and Appendix A](https://arxiv.org/pdf/2606.30387v2#page=7), derives the exchange properties of the nonlocal two-point functions. For the $\Lambda$, the axial structure $A$ is symmetric under $z_1\leftrightarrow z_2$ and the vector and tensor structures $V,T$ are antisymmetric. In particular the latter vanish on the diagonal, including the local limit. Both use the local $\Lambda$ axial matrix element for an initial nonzero reference. For the proton the exchange assignments are different.

A **second** reference enters the [coordinate-space renormalization, §IV C](https://arxiv.org/pdf/2606.30387v2#page=15). The zero-momentum reference needs the appropriate symmetric dependence and the perturbative expression for the operator in question.

| Target on the moving $\Lambda$ | Zero-momentum input in the hybrid treatment |
|---|---|
| $A$ | $\Lambda$ axial |
| $V$ | $\Lambda$ axial, sharing its self-renormalization factor |
| $T$ | Proton tensor, with the tensor short-distance expression |

Dividing an antisymmetric function by another antisymmetric function would change the exchange property and encounter zeros on the diagonal. The choice of a proton reference also uses the assumed universality of the relevant ultraviolet factors. That physical input goes beyond the symmetry alone.

## Which data enter which limit?

The [methods paper, Table II](https://arxiv.org/pdf/2606.30387v2#page=9) and the [companion result, Table I](https://arxiv.org/pdf/2606.29597v2#page=4) describe a common campaign on $2+1$ CLQCD stout-smeared clover ensembles with a Symanzik-improved gauge action. They report momentum smearing, HYP spatial links, a kinematically enhanced source and boosted momenta up to about 3 GeV. The papers name the Siyuan-1 cluster, SNSC and Advanced Computing East China Sub-center, and PyQUDA and QUDA through HIP. These are software and facility attributions. Neither table specifies simultaneous GPUs, time per coordinate pair or the division of work between generation and analysis.

| Ensemble | Spacing in fm | Pion mass in MeV | Configurations × sources in the methods article | Statistics in the companion |
|---|---:|---:|---:|---:|
| C24P29 | 0.1052 | 292.3 | $864\times4\times9$ | $864\times36$ |
| C32P23 | 0.1052 | 227.9 | $954\times4\times8$ | $954\times32$ |
| C48P14 | 0.1052 | 136.4 | $302\times4\times16$ | $302\times64$ |
| F32P30 | 0.0775 | 300.4 | $777\times4\times8$ | $777\times32$ |
| F32P21 | 0.0775 | 210.3 | $459\times4\times16$ | $459\times64$ |
| G36P29 | 0.0689 | 297.2 | **$656\times6\times8$** | **$656\times32$** |
| H48P32 | 0.0520 | 316.6 | $550\times6\times9$ | $550\times54$ |

The G36P29 row differs even in the [methods HTML](https://arxiv.org/html/2606.30387v2) and [companion HTML](https://arxiv.org/html/2606.29597v2). The methods table includes zero momentum while the companion lists the boosts. The cited material does not establish whether a subset differs or a table entry needs correction. These products count source measurements under the indicated conventions. They cannot be summed across papers as independent configurations or interpreted as solver calls. The same F32P30 label also appears with different sampling in the earlier calculation and in the [flow study](flowed-lines.md).

The joint fit at each momentum-fraction point includes terms in $1/P_z^2$, $m_\pi^2-m_{\pi,\rm phys}^2$, $a^2$ and $a^2P_z^2$. Only the coarsest spacing includes a physical-pion ensemble. The self-renormalization fit uses four ensembles near 300 MeV across four spacings. A [sequential alternative](https://arxiv.org/pdf/2606.30387v2#page=28) groups the momenta near 2, 2.5 and 3 GeV and omits C32P23 because its boosts do not align with those groups. The [difference used in Eq. 77](https://arxiv.org/pdf/2606.30387v2#page=32) consequently tests a change of fit procedure **and** available data. It cannot isolate the effect of changing just the order of limits.

## What the error budget and form-factor example establish

[Fig. 28](https://arxiv.org/pdf/2606.30387v2#page=32) shows for the $\Lambda$ axial example that finite-momentum, mass and lattice extrapolation and the residual scale dependence are substantial over the displayed range. Large-distance completion matters particularly near endpoints. This diagnostic is for one structure. The [companion article, Fig. 4 and Tables II–III](https://arxiv.org/pdf/2606.29597v2#page=6) gives all three, with a recommended second-order parametrization fitted only where all three fractions are at least 0.1. Its supplement identifies residual normalization uncertainty from finite-momentum effects.

The reported 12.7% and 11.7% changes in the $\Lambda$ electromagnetic form factor at $Q^2=20$ GeV$^2$ compare the fitted and asymptotic shapes in a perturbative hard-scattering calculation at LO and NLO respectively. They measure sensitivity of that application to the input shape. They are neither a direct lattice determination of the form factor at that transfer nor a precision estimate for the distribution at its endpoints.
