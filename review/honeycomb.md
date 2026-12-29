# The 16-cell honeycomb as a competing route to continuum accuracy

[Review index](README.md) · [Free spectrum derived here](honeycomb-spectrum.md) · [Decomposition and traffic](honeycomb-cut.md) · [Flow measurements](flow-observables.md)

The relevant choice sometimes precedes the choice of a solver. Changing the spacetime lattice changes the action, symmetries, admissible measurements and generation of configurations. It is available when the target allows a different regularization with a controlled continuum limit. It cannot replace a calculation on specified fields or with a specified finite-spacing action.

## A historical disagreement with different endpoints

The names body-centred hypercubic, body-centred tesseract, BCH, $D_4$ and $F_4$ occur in different parts of the literature. Equivalence of scaled or rotated infinite lattices does not specify a finite torus or the orientation of a thermal direction.

* [Celmaster and Krausz, 1983](https://doi.org/10.1103/PhysRevD.28.1527) found a problem with the unwanted species of a chiral discretization. The excitations did not all admit the same Lorentz-invariant continuum interpretation. In the [later explicit dispersion classification](https://arxiv.org/pdf/2611.40592#page=3) 44 out of 71 doublers are anisotropic. Introducing a Wilson term lifts the unwanted species at the price of explicit chiral breaking. This explains why the earlier difficulty and the new free Wilson dispersion can both hold.
* [Celmaster, 1984](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.52.403) saw favourable scaling of a particular Wilson-loop ratio on $6^4$ in $SU(2)$. A [1985 computational paper](https://doi.org/10.1016/0010-4655(85)90069-4) documents the Monte Carlo line of work. The program text was not verified here.
* [Celmaster et al., 1986](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.33.3022) subsequently reported departures of the deconfinement temperature from perturbative scaling. [Celmaster and Moriarty, 1986](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.33.3718) used $14^4$ Wilson loops. The extracted string tension also failed the asymptotic curve while comparison with deconfinement supported relative scaling. [Their 1987 study](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.36.1947) compared a simplicial alternative via Wilson loop ratios. Much of this early evidence is at publisher-abstract level. It neither settles the continuum behaviour of three-colour QCD with sea quarks nor supplies a device benchmark.

## What was measured on a GPU cluster?

[Katz and Nogradi, 2025 preprint, published in 2026](https://arxiv.org/pdf/2512.10604) identify the GPU cluster at Eötvös University. They use an orthogonal torus with two sites per ordinary cubic cell and 24 nearest neighbours per site. The gauge action sums 32 elementary triangles per site with prefactor $\beta/2$ after counting multiplicities. Their clover-like field strength combines 16 hexagons, each assembled from six triangles. Flow and improvement must use the specified geometry.

**Pure gauge.** Local heat bath and overrelaxation at six sizes give about 50,000 reported independent configurations per lattice. Volume is held near $L/\sqrt{8t_0}=3$, using $\sqrt{8t_0}=0.47$ fm as a convention. From [Table I and Fig. 2](https://arxiv.org/pdf/2512.10604#page=3) the flowed susceptibility at $t=t_0$ changes as follows.

| $L/a$ | 6 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|
| $t_0/a^2$ | 0.5005(2) | 0.8901(2) | 1.1260(5) | 1.3899(4) | 1.6845(4) | 2.0022(8) |
| $10^4 t_0^2\chi$ | 4.43(3) | 6.01(3) | 6.32(4) | 6.49(3) | 6.55(3) | 6.63(4) |

The combined $a^2,a^4$ fit and the $a^4$ fit alone have reported $\chi^2/{\rm dof}$ of 0.34 and 0.30. The $a^2$ coefficient is compatible with zero. The point at the coarsest spacing is still about one third below the reference continuum value. Being usable in an extrapolation differs from achieving a small cutoff error at that spacing.

The cubic comparison in that figure traces to [Cè et al., Tables 1 and 4, Eq. 5.4](https://arxiv.org/pdf/1506.06052#page=14). The D series has lengths 14, 17, 19 and 21, with the physical size kept at least about 1.4 fm. In the same $10^4$ units the all-point linear fit gives 6.75(4), the quadratic fit 6.49(18) and their preferred linear fit through the three finer points 6.67(7). These are distinct analyses, not paired measurements of the two actions on the same hardware. The different fit choices are consequential at percent precision.

**Quenched valence.** [Figs. 5–8](https://arxiv.org/pdf/2512.10604#page=5) use tree-level clover and six stout steps with parameter 0.05 on both discretizations. At approximately 0.12 fm the authors compute the lowest 300 Wilson eigenvalues on 1,215 configurations per discretization on $12^4$ cells. They report a roughly threefold decrease in both the mean and width of the real part of the lowest eigenvalue. The finer cubic $24^4$ spectrum around 0.06 fm is a **single** configuration with 100 eigenvalues. The topology comparison counts chiralities of low real modes, varying the cut from 10 to 30 around 20, against a flow definition. Compare the different assumptions of [Hernández's index work](https://arxiv.org/pdf/hep-lat/9801035), including an improved operator, geometric charge and tests in the Schwinger model. Agreement of two numerical definitions on most fields does not establish exact equality on all fields.

**Free pressure.** For $(p(T)-p(0))/T^4$ in infinite spatial volume the reported relative corrections at $N_t=4,6$ are about 7% and 1% on the honeycomb versus 283% and 110% on the cubic lattice. [Eqs. 5–6](https://arxiv.org/pdf/2512.10604#page=4) connect the missing $1/N_t^2$ term to rotational invariance of the first dispersion correction. The [operator expansion](honeycomb-spectrum.md) clarifies which coefficient depends on the Wilson term. These large changes are specific to the free thermodynamic observable.

## Changing how much physics has to be calculated

The point groups have orders 384 and 1152. [Katz and Nogradi, Secs. 7.1–7.3](https://arxiv.org/pdf/2611.21543#page=20) decompose the symmetric traceless tensors and the possible counterterms. For **on-shell forward, flavour non-singlet, unpolarized** bilinears the following choices show why the irrep matters just as much as the lattice.

| Moment | Honeycomb channel in their notation | What follows |
|---|---|---|
| $\langle x\rangle$ | $\varrho^{(9)}_1$ | One copy in the relevant dimension, usable at rest. |
| $\langle x^2\rangle$ | $\varrho^{(8)}_1,\varrho^{(8)}_3$ | Both have the continuum pattern. Only the latter can give a signal at rest. |
| $\langle x^3\rangle$ | $\varrho^{(2)}_1,\varrho^{(2)}_3$ | Same distinction. The latter permits zero spatial momentum. |
| Same third moment | $\varrho^{(9)}_1,\varrho^{(12)}_1$ | The first permits $1/a^2$ and $1/a$ divergences and a four-dimensional logarithmic mixing problem. The second has three-dimensional logarithmic mixing. |

Even moments in the rank convention $n$ can require singlet–gluon mixing. The authors separately treat polarized, twist-three, four-fermion and off-forward cases. [Sec. 11](https://arxiv.org/pdf/2611.21543#page=40) distinguishes this classification from a determination of the off-shell RI-MOM or SMOM factors. Permission to work at rest can remove a major statistical cost. No ratio of errors or device hours follows from representation multiplicities alone. A competing route keeps the cubic lattice and changes the definition and matching of the operator, as in [Francis et al.](https://arxiv.org/abs/2510.26738).

A related example is the **traceless** energy-momentum tensor. [Nogradi](https://arxiv.org/pdf/2611.40592#page=4) points out that on the honeycomb one nonet replaces separate diagonal triplet and off-diagonal sextet channels. This reduces the number of independent fermion and gluon coefficients for the conserved combination from four to two. The physical singlet mixing remains. The scalar trace is outside this argument.

There is a useful cost control for this prediction. Following [the shifted boundary and imaginary chemical potential method](https://arxiv.org/abs/2002.06897), [Bresciani et al.](https://arxiv.org/pdf/2606.28035) report all four cubic coefficients for $N_f=3$, Wilson plaquette and improved Wilson fermions, to a few percent for $g_0^2\le0.96$. [Secs. 3–4](https://arxiv.org/pdf/2606.28035#page=10) use boundary phases 0 and $3\pi/10$ and propagate errors with the Gamma method. One term alone requires three integration nodes and two shifts per node on $L/a=144$, hence six independent simulations. Some inputs feed several coefficients. Counting the coefficients twice would double count shared work. A comparison must derive which Ward identities, ensembles and measurements can actually be removed.

## A quantitative condition for a large saving

The [2025 paper's conclusion](https://arxiv.org/pdf/2512.10604#page=6) suggests the possibility of twice the lattice spacing and up to an order of magnitude total saving. Here are tests of that projection. Hold physical extents fixed, write $s=a_{\rm honeycomb}/a_{\rm cubic}$ and ignore integer rounding. Each ratio is honeycomb over cubic, with a separate denominator.

| Item | Ratio | At $s=2$ |
|---|---:|---:|
| Sites or equal-size per-site fields | $2/s^4$ | $1/8$ |
| Directed nearest-neighbour contributions or independent thin links | $6/s^4$ | $3/8$ |
| Elementary loops in the two gauge actions | $64/(6s^4)$ | $2/3$ |
| Generic minimum spin data at a flat cut, equal physical partition, Wilson $r=1$ | $3/s^3$ | $3/8$ |

The second line uses 24 versus 8 directions and the last uses the [rank calculation](honeycomb-cut.md). The elementary loops have different lengths. These quantities are **not additive** times. In particular the hop-count advantage begins only at $s>6^{1/4}$. In a workload dominated by identical numbers of full nearest-neighbour applications, $s=2$ would buy a count factor $8/3$. To reach tenfold in that component, the product of the ratios of applications required and time per directed contribution would have to be at most $4/15$. Equivalently this is the condition on all remaining factors if total time is normalized by one lattice-wide hop count. It does not assume an identical even–odd solver exists. [The four-colouring result](honeycomb-cut.md) illustrates why it may not.

For an actual decision, cost all spacings in the continuum analysis at the same error on the same observable, including tuning masses, autocorrelation, renormalization, fit instability, the loss or reuse of existing ensembles, setup and I/O. In particular a coarser point is valuable only if the admissible fit or target error allows it. The free pressure, quenched valence and pure-gauge results support investigating that possibility. They leave open the cost of dynamical evolution at matched light masses. The GPU acknowledgement does not specify the process grid, simultaneous device participation, interconnect, memory footprint or scaling curve for any one solve. Neither an audited production source implementing this entire path nor a matched multi-node dynamical comparison was established in these sources.
