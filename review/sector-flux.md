# Relative topological weights from reflected chains or virtual moves

[Review index](README.md) · [Dynamical crossings](overlap-crossings.md) · [Rare sectors](rare-sectors.md) · [Finite-temperature topology](thermal-topology.md)

Suppose two adjacent overlap-index sectors have positive restricted weights $Z_i,Z_j$. In each one we can sample the target measure conditioned on that sector. These assumptions exclude a signed probability distribution unless one introduces and propagates a separate sign correction. They also exclude simply substituting a different topology-fixing determinant without accounting for its effect.

## The measured approach

[Egri, Fodor, Katz and Szabó, Eqs. (2.6)–(2.7), (3.1)–(3.13) and Figs. 1–3](https://arxiv.org/pdf/hep-lat/0510117) proposed always reflecting and matching expectation values on a common boundary. Let $\pi_i,\pi_j$ denote unnormalized gauge densities, including their one-sided determinant limits. The exact jump can be evaluated cheaply relative to a full determinant by the low-rank change at a simple crossing. Choose $F_i,F_j$ with $\pi_i F_i=\pi_j F_j$ on the wall. For example, Metropolis weights give the common minimum. A ratio of the two matched wall integrals yields $Z_j/Z_i$ after their respective normalizations.

They compare with standard pseudofermion HMC on $6^4$, then use sectors 0 to 3, charge symmetry and around 1000 unit-length trajectories per mass on $8^4$, with about 1.5 boundary hits per trajectory. They used a modified MILC code with SSE. Scale setting on $8^3\times16$ brought additional uncertainty excluded from the physical-unit error bars of Fig. 3. The authors point out finite-step effects on measurements **along** the trajectory and the need for a step-size extrapolation. A final Metropolis decision on a proposal endpoint cannot by itself correct every intermediate measurement.

## Hit weighting and a distinct source of large variance

The following deductions assume exact stationary reflected Hamiltonian flow, Gaussian momenta, an isolated regular surface $\lambda(U)=0$ and the same kinetic law and gauge measure on both sides. They also require sampling all relevant components. The surface indicator $\delta(\lambda)$ integrated in MD time gives a hit contribution proportional to $1/|\dot\lambda|$, as in Eq. (3.13). Near the boundary let $v>0$ be the incoming unit-normal speed in unit-mass coordinates and $g=\|\nabla\lambda\|>0$. Then $|\dot\lambda|=gv$. In a short interval $dt$, incident states at speed $v$ come from a layer of thickness $v\,dt$. The incoming flux density is therefore proportional to

$$Z_i^{-1}\pi_i(U)\,d\sigma(U)\,v e^{-v^2/2}\,dv,\quad v>0.$$

Compare [van Erp, §2](https://arxiv.org/pdf/1101.0927) on reactive flux and [restricted-domain Monte Carlo, Eqs. (4)–(5)](https://arxiv.org/pdf/1701.04244) for related boundary balance. These are mathematical analogies, not QCD measurements.

On any regular patch with a nonzero bounded position-only weight and bounded positive $g$, the incident-speed contribution to the first moment of $F_i/(gv)$ is finite near zero, while the second contains $\int_0^\epsilon dv/v$. Thus the idealized **single-hit second moment diverges**, even with bounded Metropolis factors. Positive hit contributions do not cancel this divergence by summation within a trajectory. A discrete integrator or a detector that misses grazing events can alter this tail. That would require a bias analysis. The argument does not infer the observed errors of a finite set of published runs.

**Change the matched measure when only the ratio matters.** Sum $F_i(U)$ itself on every incoming hit, once per encounter, normalized by total observation time in sector $i$, including trajectories without hits. Do the same for $j$. The mean rate is $Z_i^{-1}\int \pi_i F_i\,d\sigma$ times a common velocity constant, so the ratio is still $Z_j/Z_i$. This uses the surface-area measure on both sides rather than the $\delta(\lambda)$ measure. It would be wrong to drop the velocity factor when a particular delta-function expectation is itself the target. With position-dependent kinetics the integrated flux factor must be included or demonstrated to match. A singular crossing, nonergodic restricted chain, asymmetric detection or vanishing common density invalidates the shortcut. Bounded weights control the contribution per hit, without guaranteeing a well-behaved number of hits per unit time.

An illustration of a trade-off comes from **independent Poisson** hit measures with known intensities $T_i\pi_i/Z_i$, $T_j\pi_j/Z_j$ on a common surface, in time units absorbing the velocity constant. Writing $h=\pi_iF_i=\pi_jF_j$, the leading variance of the log ratio is

$$\frac{\int h^2[Z_i/(T_i\pi_i)+Z_j/(T_j\pi_j)]\,d\sigma}{(\int h\,d\sigma)^2}.$$

Cauchy–Schwarz gives the inverse bracket as the optimal common density up to scale, when the integrals exist. This model shows why a universal cut on the jump is hard to justify. Real hits cluster, $Z_j/Z_i$ is unknown, and a chain can miss a connected component. Retain covariance of time blocks and the cost of locating and resolving hits before applying such a design.

## A finite-step alternative from detailed balance

[Wang and Swendsen, §2.3, Eq. (13)](https://arxiv.org/pdf/cond-mat/0104418) sum microscopic balance over sets. [Shell, Debenedetti and Panagiotopoulos, §II](https://arxiv.org/pdf/cond-mat/0305210) use proposal statistics to estimate density of states under microcanonical assumptions. For QCD use the **target-weighted** version. Let $K$ be any globally reversible transition for the desired measure, even if the restricted chains never actually execute $K$. Integrating detailed balance on $i\times j$ gives

$$Z_i R_{ij}=Z_j R_{ji},\qquad R_{ij}=\mathbb E_{x\mid i}\,K(x,j).$$

For an off-diagonal Metropolis–Hastings proposal $y$ this can be measured by $\mathbf1_{y\in j}\alpha(x,y)$ on every trial, including zeros. One may use a fresh probe from a stationary conditional sample, or use proposed exits rejected solely to keep the chain in sector. In the latter case retaining the self-loop preserves conditional detailed balance. Omitting the acceptance factor is generally wrong. Recording only attempted exits and dividing by how many exits occurred also loses the proposal frequency.

A volume-preserving reversible HMC proposal with momentum reversal and correct endpoint Hamiltonians is one candidate. Include auxiliary fields in the joint state and refresh from the correct conditional law. If the proposal changes measure, include its Jacobian and proposal ratio. An always-reflecting kernel on its own gives zero in both directions. One needs a different probe with cross-sector support. For example, a fixed drift $U\mapsto \exp(\ell p)U$ with Gaussian momentum followed by $p\mapsto-p$ is an involution preserving product Haar and momentum volume. A Metropolis factor using the desired joint endpoint densities makes it reversible for any fixed $\ell$. This is an existence example. A global drift can have prohibitively small overlap in large volume. Local proposals, permissible biased ensembles with explicit correction and matched collective updates have different costs.

The finite-step identity does not require the probe path to have stationary interiors. It trades wall localization for correct endpoint weights and non-negligible two-way proposal flux. A conditional expectation of acceptance removes the extra Bernoulli draw at fixed proposal, but small common flux can still dominate the variance. A ratio of sample means has finite-sample bias and can be undefined if the denominator is unobserved.

## What would distinguish the routes?

Recover encounter times, incidence angles, exact jumps, rejected proposals, endpoint sectors and MD work if already available. With no such information one cannot turn counts of topological changes into precision per device-hour. Weigh extra eigenmode solves and accurate surface displacements against extra endpoint actions, thermalization in multiple sectors, transfers and the sampling of suppressed sectors. Compare with [integration of fixed-sector derivatives](https://arxiv.org/pdf/1711.03911#page=5), which needs a normalization from an accessible point, and with [reweighted windows](rare-sectors.md). Do not combine ratios measured with incompatible actions or mass trajectories.

When reconstructing $\chi=\sum_i p_i Q_i^2/V$ at zero mean charge, $p_i\propto Z_i$. For ordered sectors and adjacent log ratios $r_j=\log(Z_{j+1}/Z_j)$,

$$\frac{\partial\chi}{\partial r_j}=\frac1V\sum_{i>j}p_i(Q_i^2-\langle Q^2\rangle).$$

This follows by differentiating the normalized product of ratios. Propagate their full covariance since a sector can supply both neighbouring estimates. Account separately for omitted sectors. The largest raw relative error need not be the largest contribution to the final uncertainty. The flux and virtual-transition calculations here are proposals for comparing existing ideas. An end-to-end multi-GPU test on matched dynamical overlap fields was not identified.
