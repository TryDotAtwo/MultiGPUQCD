# Which rational function decides acceptance?

[Review](README.md) · [HMC](hmc.md) · [MILC and other trajectory drivers](trajectory-code.md) · [Bilinear normalization](quda-bilinear.md) · [Spectral guard](rational-guard.md)

**Separate the noise refresh, proposal and endpoint.** PyQUDA 138d8ad can use the force coefficients to evaluate both endpoints, or use the squared norm of an inverse rational application paired with the refresh. These are distinct finite-degree acceptance tests. Dropping a constant term during the first calculation is harmless for fixed pseudofermions. Changing the nonconstant part requires an error argument. A high acceptance rate by itself gives no such argument.

## How the distinction arose

[Horváth, Kennedy and Sint](https://arxiv.org/pdf/hep-lat/9809092) combined a rational fermion kernel with a noisy acceptance correction. [Clark, §3 and Eq. 3.1](https://arxiv.org/pdf/hep-lat/0610048#page=5) describes the later route with a very accurate rational kernel squared for the action, its inverse for heatbath and a different simple-pole function for the MD force. A reversible, volume-preserving proposal may exploit the latter without putting it into the endpoint Hamiltonian.

[Clark and Kennedy, Tables I–II](https://arxiv.org/pdf/hep-lat/0608015#page=3) used MD and acceptance degrees 11/15 or 12/16. For the $24^3\times32$ Wilson comparison, MD residual targets ran from $10^{-4}$ for two small shifts through $10^{-5}$ to $10^{-6}$, while heatbath and action used $10^{-10}$ throughout. The comparison with mass preconditioning changed order with $\kappa$ when cost included plaquette autocorrelation. The scale here is matrix operations per decorrelation, without a GPU cost model. [MILC's implementation](trajectory-code.md) also has separate GR, MD and FA sets.

## Reconstruct the PyQUDA contract

The [PyQUDA paper](https://arxiv.org/pdf/2411.08461#page=9) explains a one- and two-flavour clover example. The [later option](https://github.com/CLQCD/PyQUDA/commit/90d772a919a254892769dfd54350d48942aa97f1) must be read in the source. Work with multi-pole inputs, exact solves for now, and the intended current gauge operator $X$. Use $D(x)$ for the desired positive determinant factor per eigenvalue.

| Operation | Source choice |
|---|---|
| [Wilson-type rational generator](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/hmc_param.py#L178-L236) | For the rational branch $D(x)=x^{n_f/2}$. The two-flavour shortcut has its own matrix route. |
| [Staggered factors](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/hmc_param.py#L244-L278) and [generator](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/hmc_param.py#L280-L318) | $D(x)=\prod_i(x+4m_i^2)^{n_i/4}$. Negative exponents implement ratios. The half-power uses $n_i/8$. Rank zero generates or loads coefficients and broadcasts them. |
| [Direct and inverse partial fractions](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/alg_remez.py#L364-L407) | Write $G\approx D$ for the MD rational function and $S\approx\sqrt D$ for the separately generated function. The force table represents $F=1/G$. The sample table represents $S$. The action table interchanges the same roots and poles to represent $1/S$ before conversion to binary floats. |
| [Sample and apply](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/action/abstract.py#L79-L128) | Sample $\phi=S(X)\eta$ with complex Gaussian noise of unit variance. For sample and action applications the constant and pole terms are explicitly summed. |
| [Default endpoint choice](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/hmc.py#L421-L429) | The default use_force_param = True propagates to nested levels. [Combined HISQ](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/action/hisq.py#L219-L233) and [clover](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/action/clover_wilson.py#L75-L91) request the [QUDA pole bilinear](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L3972-L3988) with force parameters. Apart from common terms this gives $\phi^\dagger(F(X)-f_0 I)\phi$, with $f_0$ the constant at infinity. |
| Same option set to False | Apply the action table and evaluate the squared norm, i.e. $\phi^\dagger S(X)^{-2}\phi$ in the exact reciprocal model. [The field norm](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda_comm/field.py#L688-L693) includes a global sum by default. Clover also has its log-determinant term in both branches. |

The [Remez termination condition](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/alg_remez.py#L95-L156) uses the [spread of extremal errors](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/alg_remez.py#L227-L239). A small spread shows how closely their magnitudes agree. It cannot by itself bound the magnitude. The [relative error](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/alg_remez.py#L265-L275) returned by generation and the float coefficients used downstream are different evidence. In the HISQ example $10^{-15}$ is a **lower spectral endpoint**, not a reported achieved relative error. The [cache](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/hmc_param.py#L157-L175) stores coefficients. A prospective accuracy check needs the coefficients actually used, the spectral enclosure and solve errors.

## Exact cancellation criterion

In the idealized refresh, the conditional precision matrix of $\phi$ at gauge $U$ is $H_U=S(X_U)^{-2}$. Integration of the complex Gaussian gives a marginal weight proportional to $\det S(X_U)^2$ times the other factors. Matching this rational target and approximating the intended determinant are separate questions. Define

$$
E(x)=F(x)-S(x)^{-2}.
$$

For fixed $\phi$ the endpoint difference from the refresh-matched Hamiltonian is exactly

$$
\delta\Delta H=\phi^\dagger[E(X_{U'})-E(X_U)]\phi .
$$

The $f_0$ term drops out. The expression vanishes for every $\phi$ on a pair of fields iff the two Hermitian matrices in brackets agree, by polarization. A scalar constant on the spectral domain suffices for all pairs. A nonconstant discrepancy can be invisible for a particular pair or source.

For nonconstant, reduced equal-degree $S$ with nonzero finite leading ratio, $S^{-2}$ has at least one pole of order two or higher at a zero of $S$. A finite sum of simple shifted fractions plus a constant has only simple poles, even after combining duplicate offsets. Hence $E$ **cannot be constant on an open interval** for this class. Equality there would be a rational identity. The statement concerns exact finite-degree functions. It sets no lower bound of practical size on the error of a particular approximation.

## A lattice where the transition ratio can be evaluated without simulation

To distinguish an energy convention from an actual transition-law change, restrict a target to two equally weighted gauge candidates before including the fermion determinant. Use nearest-neighbour staggered hopping on $2^4$, periodic space, antiperiodic time and temporal links $\mathrm{diag}(e^{i\theta},e^{-i\theta},1)$ at every site. Spatial links are unity. All plaquettes are unity. The spatial difference vanishes, the temporal momenta are $\pm\pi/2$, and on the even sublattice $X=-D^2$ has eigenvalue $x=4\cos^2\theta$ on $r=2\cdot 8=16$ complex degrees of freedom. The third color is unchanged. Use an interior positive subinterval without poles. This is an exactly tractable staggered example, distinct from the HISQ test driver.

Propose to swap the two fields, a symmetric involution at fixed $\phi$, after an independent refresh at each step. Order them so $\Delta F=F(x_1)-F(x_0)>0$. Put $s_i=S(x_i)>0$. Then

$$
P_{0\to1}=(1+s_0^2\Delta F)^{-r},\quad P_{1\to0}=1,\quad
\frac{\pi_{\rm refresh}(1)}{\pi_{\rm refresh}(0)}=(s_1/s_0)^{2r}.
$$

The first identity is the Laplace transform of the sum of $r$ independent unit-mean exponential variates multiplied by $s_0^2$. The actual stationary odds divided by the refresh-matched odds are

$$
[1+s_1^2(E(x_1)-E(x_0))]^{-r}.
$$

Thus there are legitimate finite spectra where the discrepancy survives integration over noise, with exact solves and a reversible proposal. One can choose two points where both nonconstant rational functions $F,E$ change, by avoiding the finite level sets. This is a counterexample to automatic cancellation. It is not a measurement of bias in a continuous SU(3) HMC ensemble.

## A usable error and cost comparison

On a common enclosing interval $I$, even without joint diagonalizability of consecutive operators,

$$
|\delta\Delta H|\le(\max_I E-\min_I E)\|\phi\|^2 .
$$

Each Rayleigh quotient lies in the same interval. The same bound controls absolute change in Metropolis probability because $\min(1,e^{-z})$ is 1-Lipschitz. Extrema of a given rounded rational difference can be bounded at interval endpoints and roots of its derivative, after excluding poles. In practice separate the exact inverse of the rounded sampling function from the independently rounded inverse table. For a computed partial fraction applied to $b$, true residuals $r_i=b-(X+\sigma_i)\widehat x_i$ contribute at most $d=\sum_i |c_i|\|r_i\|/(a+\sigma_i)$ in vector norm if $X\succeq aI$ and all denominators are positive. This gives $\|b\|d$ in a bilinear or $2\|\widehat y\|d+d^2$ in a squared norm with computed output $\widehat y$. Include both endpoints, accumulation errors, and the refresh error separately. A nonlinear stopped solve during refresh need not induce the exact Gaussian law assumed above.

The [HISQ example](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/tests/test_hmc_hisq.py#L15-L33) requests grid $1\times1\times1\times2$, lattice $4^3\times12$, one 9/11 and four 7/9 degree pairs. It uses [default calls at both endpoints](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/tests/test_hmc_hisq.py#L40-L58). For full tables that gives five multi-shift calls with **37** pole outputs per endpoint on the default route or **47** on the reciprocal route. The former loops over 37 dot products in the QUDA epilogue. The latter forms five combinations and takes five field norms. These are calls at the source level. Internal solve reductions, correction calls, transfer and vector costs also change. The [per-pole tolerance and precision switch](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/action/abstract.py#L104-L124) depends on residues, the base tolerance and temporal extent. It does not explicitly price $1/(a+\sigma_i)$ or certify an action error. A faster endpoint is comparable only after controlling this difference. The [clover example](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/tests/test_hmc_clover.py#L21-L32) also mixes a shortcut for two flavours with a rational 12/15 one-flavour factor.

**One-pole boundary.** [The short branch](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_core/pyquda/action/abstract.py#L129-L143) selects a direct matrix sample, adjoint solve or ordinary inverse without using a supplied pole position or residue in the solve. It realizes a special factorization, as used by [the two-flavour Wilson generator](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/pyquda_utils/hmc_param.py#L223-L236). An arbitrary one-pole rational input cannot be inferred to follow the multi-pole contract merely by changing the degree. Even two distinct one-pole sample tables lead to the same matrix call when all other arguments agree.

For a decision about an existing run, first recover the actual endpoint choice, tables and interval. If squared-norm and force-table routes are indistinguishable at the required error, compare complete times to a fixed observable precision. Otherwise use the matched endpoint or a justified correction. The algebra above supplies neither run-specific probabilities nor a measured size of the effect.
