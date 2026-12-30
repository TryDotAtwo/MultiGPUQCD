# Can one keep the configurations outside the dominant center sector?

[Review](README.md) · [Autocorrelation and effective statistics](statistics-and-master-fields.md) · [Rare sectors](rare-sectors.md) · [Noise and reweighting](noise-exponential.md)

For the canonical study, the numerical entries in Table I here refer to [arXiv v1](https://arxiv.org/abs/2604.14117v1). See the [version comparison](replica-derivatives.md) before using the journal notation.

A useful test case is [the physical-mass canonical study, Sec. III, Fig. 3 and Table I](https://arxiv.org/html/2604.14117v1). It starts with zero-density grand canonical RHMC streams on $16^3\times8$ with the 4HEX staggered action at 110–200 MeV. It solves both reduced eigenproblems for each configuration. The published sector restriction in Eqs. (46)–(47) has a precise advantage. Once the determinant tables exist there is also a way to use **every** row, with no additional eigenproblems. The comparison below is a derivation, without a new simulation or a claim of priority.

## Which weight rotates?

Let $\theta=\varphi_B/3$ and fix the imaginary strangeness angle $\psi=\varphi_S$. Let $F_{\theta,\psi}$ contain the positive rooted light and strange determinants at quark angles $\theta$ and $\theta-\psi$. In particular $\psi=0$ gives all three quarks the same angle. Write $F_h=F_{h,0}$ and $D_{\theta,\psi}=F_{\theta,\psi}/F_0$. In the notation of Eqs. (32)–(34) one needs

$$
D_{\theta,\psi}=D_q(\theta)\,D_s(\theta-\psi)/D_s(\theta).
$$

The strange factor at the common angle is already in $D_q$. Choose the sign of the center transformation $U_h$ so that $F_{\theta,\psi}(U_h)=F_{\theta+h,\psi}(U)$ for $h\in\{0,\pm2\pi/3\}$. Multiplying temporal links on one time slice leaves the gauge action and Haar measure invariant. For a ratio normalized separately on each field, the transformation includes the denominator $F_h(U)$. Forgetting this changes the sampling measure.

Condition on the unordered orbit $\mathcal O$ of a zero-density draw. Relative to any base point on it the orientation probabilities are $p_h=F_h/\sum_k F_k$. Hence

$$
g_{\theta,\psi}(\mathcal O)=
\sum_h p_h \frac{F_{\theta+h,\psi}}{F_h}
=\frac{\sum_h D_{\theta+h,\psi}}{\sum_h D_{h,0}}
=E_0[D_{\theta,\psi}\mid\mathcal O].
$$

Average the individual ratios $g$ over **all** draws with equal sample weights. Each row has the desired baryon periodicity and $g_{0,0}=1$. For stationary samples this mean is unbiased even at finite length. That statement concerns the normalized partition function and its linear Fourier coefficients. It does not extend to log pressure, free-energy differences or fitted zeros. The improvement removes orientation noise. A rare orbit can still carry a large fraction of the answer.

[De Forcrand and Kratochvila, Secs. 2–3](https://arxiv.org/pdf/hep-lat/0602005#page=4) explain the triality projection and why a center-sensitive Polyakov loop requires separate treatment. [The one-dimensional subset method, Eqs. (3.3)–(3.5)](https://arxiv.org/pdf/1307.1416#page=6) already uses normalized determinant-weighted measurements on center triples. The present application inherits the orbit law by forgetting the orientation of a zero-density draw. No subset chain is needed. [Random-matrix subsets](https://arxiv.org/abs/1211.3990) project zero quark charge in a model whose partition function is independent of chemical potential. [Bloch and Bruckmann](https://arxiv.org/abs/1508.03522) independently rotate temporal links and prove positivity under restricted assumptions including two time slices without the gauge action. Global center averaging at imaginary chemical potential gives no general positivity theorem at real density.

## What is optimal about retaining one sector?

Take one representative per orbit, with a consistent tie rule. Let $p_*$ be its conditional probability and $I_*$ the indicator of observing that representative. Put $W=I_*/p_*$. Equation (46) is the ratio $\sum_i W_i g_i / \sum_i W_i$ with the largest $p_*$ selected. Indeed $1/p_*=\sum_h D_{h,0}$ on retained rows. This is a ratio of sums over a restricted sample. Moving the normalization inside the sum **while keeping only that sample** changes the answer.

For independent draws and finite second moments let $\mu=E_0 g$, $r=g-\mu$, treating all angles as a vector. The per-draw influence of the restricted ratio is $Wr$ since $E[W\mid\mathcal O]=1$. Its asymptotic covariance relative to the all-row mean obeys

$$
\Sigma_{\rm sector}-\Sigma_g=E[(1/p_*-1)rr^\dagger],\qquad
\Sigma_g\preceq\Sigma_{\rm sector}\preceq 3\Sigma_g .
$$

The upper bound uses $p_*\ge1/3$ for the most probable representative. Pointwise maximization minimizes the covariance in this class of single-representative estimators. The raw unconditioned mean also has covariance at least $\Sigma_g$ by total covariance. These comparisons survive any fixed linear projection. For a differentiable function of the means they apply locally via its derivative when the usual limit exists. No ordering between the raw and the one-sector mean follows.

At 110 MeV the paper retains 87.7%, at 160 MeV 99.9%. A small discarded fraction alone gives no small **relative** gain bound if large residuals concentrate on ambiguous orbits. With a known projected bound $|r|\le B$, the absolute gap is at most $3B^2 E(1-p_*)$. The 155 MeV row in [Table I](https://arxiv.org/pdf/2604.14117v1) prints 99.8, 0.93 and 0.94 percent. Those numbers cannot be a partition at the stated precision. Do not infer corrected counts from a guessed decimal point.

## A reversible chain can reverse the comparison

For a chain, zero-lag covariance misses the cross terms between the conditional mean and the discarded fluctuation at other lags. If the transition operator commutes with conditional expectation onto orbits, those terms vanish at every lag and the long-run ordering in favor of $g$ follows whenever the variances exist. Reversibility alone is insufficient.

Consider two equally likely orbit labels $s=\pm1$ with orientation probabilities $(1/2,1/4,1/4)$. Take $g=1+\delta s$, $0<\delta<1$, and retain orientation 0. Write $H=s$ outside orientation 0 and $H=0$ inside it. At each step redraw from stationarity with probability $1-\rho$ and otherwise redraw from stationarity conditional on the current $H$, with $0<\rho<1$. This is a reversible, ergodic kernel with nonnegative spectrum. On centered functions its $k$-th power is $\rho^k E[\,\cdot\mid H]$ for $k\ge1$.

The all-row influence $\delta s$ has conditional mean $\delta H$ with variance $\delta^2/2$. The sector influence $2I_0\delta s$ has zero conditional mean and marginal variance $2\delta^2$. Summing both lag tails gives long-run variances $\delta^2/(1-\rho)$ and $2\delta^2$, respectively. The all-row mean loses for $\rho>1/2$. This finite model is a counterexample to a statistical inference, not evidence of that dynamics in RHMC. [Delmas and Jourdain](https://arxiv.org/abs/math/0611949) give a related warning for recycling proposals in a different Markov estimator.

## Where to spend computation

On a uniform 192-angle quark table the rotations are index shifts by 64 and the strange displacement is three indices per step of the 64-point strangeness grid. Log sums can be centered by a common maximum per sum. Retain the denominator of the sector ratio, both angular numerators and their common stream order. One can Fourier-project per row or per contiguous block before combining streams. Preserve correlations between angles, observables and estimators.

If both tables exist in stream order, the decisive comparison is the joint long-run covariance for the target coefficient or derived observable times full cost per original draw. The extra table processing of discarded rows competes with any gain. A linear combination can exploit the covariance, with the coefficient chosen on independent information or accounted for in uncertainty estimation. If only sector means survived, neither this comparison nor the alternative mean can be reconstructed. Fig. 4 already shows order-one relative errors from baryon number six at 140 MeV despite over four million configurations. Center projection alone does not settle that limitation.
