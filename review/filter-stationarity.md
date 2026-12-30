# Does the filter obstruction survive the heatbath?

[Review](README.md) · [Reachable Fat7 links and force circulation](hisq-filter-geometry.md) · [MILC and QUDA switch](hisq-filter-path.md) · [Unadjusted ensemble comparisons](rhmd.md)

**Yes for a defined uncorrected staggered chain, even after averaging over momenta and a freshly sampled pseudofermion.** At fixed finite lattice, positive mass and fixed filter $0<\delta<1$, the target gauge marginal below is not stationary for any sufficiently short positive trajectory, uniformly in the number of 3G1F cycles used to integrate it. Stationary marginals, if they exist, stay outside some weak neighborhood of the target for these short trajectories. No numerical size of that neighborhood is inferred. The example concerns an exact-arithmetic unrooted model. It gives no estimate of the error of a particular production ensemble.

The [nonzero circulation](hisq-filter-geometry.md) by itself would not establish this claim. A perturbation to a drift can have zero weighted divergence. It is necessary to find a nonzero expectation against a **gradient**, with the auxiliary fields averaged under the proposed target.

## Chain and target

Use the even periodic hypercube of the linked example, e.g. $8^4$, with SU(3) thin links and the usual product Haar measure. Fix any smooth gauge action $S_g$ and the first Fat7 and second HISQ path tables [here](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/imp_actions/hisq/hisq_u3_action.h#L32-L54) and [here](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/imp_actions/hisq/hisq_u3_action.h#L61-L82), with no tadpole rescaling or mass correction to Naik. After first smearing set $W=P(V)$ by ordinary U(3) polar projection. For derivatives of the downstream action use the **literal** paths with adjoints. Shortening a backtrack by unitarity before taking radial derivatives would be a different extension.

Write $D$ for the staggered difference including one- and three-hop terms, $K=4m^2+D^\dagger D$ on even sites, $m>0$. Take
$$
d\pi(U)\propto e^{-S_g(U)}\det K(W(U))\,dU .
$$
One full determinant of the even normal operator suffices. For each trajectory draw independent standard Lie-algebra momenta in an orthonormal frame and a complex Gaussian pseudofermion $\phi$ with conditional covariance $K$. Use its exact action $\phi^\dagger K^{-1}\phi$ and hold it fixed during MD. This is the usual [pseudofermion construction](https://arxiv.org/pdf/hep-lat/0610047#page=2) with a single inverse. The same proof works for a positive determinant power with corresponding exact matrix function and heatbath, since its conditional mean force multiplies the log-determinant derivative by that power.

Use exact group drifts and the [symmetric 3G1F schedule](rhmd-orientation.md) for the gauge and fermion kicks. Only the pullback through a link $V$ with $\lambda_{\min}(V^\dagger V)<\delta$ uses $DP_\delta$ in place of $DP$, where
$$
P_\delta(V)=V(V^\dagger V+\delta I)^{-1/2}.
$$
All other factors including the forward $W$ stay unmodified. There is **no** acceptance test. The model uses the force-only distinction of [MILC Appendix B](https://arxiv.org/pdf/1004.0342#page=28). Values at singular polar inputs may be completed by bounded choices. The example and its local analysis avoid singular inputs entirely.

## 1. The short-trajectory test

Let $P_{\tau,L}$ be the chain on gauge fields for length $\tau$ in $L\ge1$ cycles. Let $F$ be the conditional mean kick vector, using the force sign $-\nabla S$ and including the gauge force. For a smooth test $b$ supported near regular links, away from switch surfaces in the starting configuration,
$$
\frac{2}{\tau^2}(P_{\tau,L}b-b)\ \longrightarrow\
\Delta b+ F\cdot\nabla b .
$$
Here the Laplacian is the sum of squares of invariant orthonormal derivatives. This is the position-marginal logic behind [Clark & Kennedy, §§III B–IV](https://arxiv.org/pdf/0705.2014#page=5). The following justification matters for a discontinuous filter.

* For fixed random inputs, at order one in $\tau$ the velocity is the initial momentum. Its mean vanishes and its second moment gives the Laplacian. A kick of relative weight $c$ at relative time $u$ changes the final position at order $\tau^2$ by $c(1-u)$ times its force. For each force separately these factors sum to $1/2$ by symmetry and unit total weight, also after repeating cycles.
* For a regular starting point off the switches all visited links converge to it as $\tau\to0$, uniformly in $L$. The sum of absolute drift and kick weights is bounded independently of $L$. The limit holds also along converging starting points with regular limit. First-order products of drifts have the same velocity, so there is no second-order commutator of distinct initial velocities.
* Globally the force at fixed $\phi$ is bounded by $C(1+\|\phi\|^2)$ on this finite lattice. The unfiltered derivative is used only above the threshold, the shifted derivative is bounded, the forward links are unitary, and the mass gives a uniform inverse bound. The conditional Gaussian has uniformly bounded moments. Comparing with a pure drift, the accumulated position discrepancy is at most a constant times $\tau^2(1+\|\phi\|^2)$ in invariant distance. The pure-drift term after centering is bounded by the Hessian times $\tau^2\|p\|^2/2$. This bounds the rescaled expectations uniformly. Outside a neighborhood of the test support the crossing probability decays faster than $\tau^2$ by these moment bounds.

Where the target is smooth, the unfiltered mean force is $F_0=\nabla\log\pi$ in Haar coordinates. Indeed
$\mathbb E[\phi^\dagger K^{-1}(dK)K^{-1}\phi]=\mathrm{Tr}(K^{-1}dK)$.
Integration by parts on the support therefore leaves just
$$
\lim_{\tau\downarrow0}\frac{2}{\tau^2}\int(P_{\tau,L}b-b)\,d\pi
=\int(F-F_0)\cdot\nabla b\,d\pi .
$$
We now exhibit a nonzero right side. Checking only the force at a single exceptional configuration would be insufficient.

## 2. The averaged radial derivative is nonzero

At $W=I$ the downstream differential of $\log\det K$ with respect to an individual $W$ link has the form $c\,\mathrm{Re\,Tr}(dW)$. Global color invariance and complex conjugation give the form. Translations and axis symmetries make $c$ common, with staggered signs compensated by site phases. Equivalently these symmetries apply to the full staggered determinant, equal to the even determinant for the balanced bipartite anti-Hermitian difference with positive mass.

To see $c>0$, put all polar inputs to the second level equal to $rI$ temporarily. For the literal path polynomials the one-hop coefficient is
$$
C(r)= r+\tfrac38r^3-\tfrac38r^5+\tfrac18r^7.
$$
The five-hop coefficient combines the 24 ordinary detours with six Lepage paths. Thus $C(1)=C'(1)=9/8$. The straight three-hop coefficient is $-r^3/24$. At $r=1$ a directional sine symbol and its radial derivative are
$$
F_p=\sin p+\tfrac16\sin^3 p,\qquad
G_p=\tfrac34\sin p+\tfrac12\sin^3 p .
$$
Every eigenvalue $4m^2+4\sum_\mu F_{p_\mu}^2$ has derivative $8\sum_\mu F_{p_\mu}G_{p_\mu}\ge0$, strictly positive for some modes. The derivative of the log determinant is positive and equals the sum of the link derivatives in the common radial direction. This proves the sign **after** the heatbath.

## 3. A ball intersecting many switches

Take the [alternating thin-link family](hisq-filter-geometry.md) at $\lambda=0$ and $a=\sqrt\delta$, and call that point $U_*$. At every $x$ link $V_i=\mathrm{diag}(a,a,1)$. The $y$ links have minimum squared singular value $a^4<\delta$, and $z,t$ links have value one. All projections are regular and $W=I$. Only the $x$ switches touch the point.

Use orthonormal normal coordinates near $U_*$ and write tangent vectors as $z$. Let $H_i(z)$ be the upper two-by-two block of $d(V_i^\dagger V_i)[z]$, and let
$$
u_i\cdot z=\mathrm{Re\,Tr}_{12}(dV_i[z])=\mathrm{Tr}(H_i(z))/(2a).
$$
The third diagonal has zero real derivative. Each path in the normalized first-level sum has third diagonal one at this point and varies through unitary matrices. At a positive scalar $a$ the real radial differential of $P_\delta$ is $\delta/(a^2+\delta)^{3/2}$ and that of $P$ is zero. Taking the real trace picks out precisely these diagonal differentials, including at the repeated singular value, by differentiating at diagonal $V_i$. Thus for almost every $z$ the limiting force discrepancy along $\exp_{U_*}(\rho z)$ as $\rho\downarrow0$ is
$$
v_0+\frac{c\delta}{(a^2+\delta)^{3/2}}
\sum_{i\parallel x}u_i\,{\bf1}\{\lambda_{\min}H_i(z)<0\}.
$$
Here $v_0$ collects the smooth terms. Degenerate first-order perturbation theory gives the indicated switch. The tangent obtained by increasing $a$ in the family makes every $H_i=2aI_2$, so $\det H_i$ is a nonzero polynomial and its zero set has measure zero. Locally the exact switches are also null sets by analyticity of $\det(V_i^\dagger V_i-\delta I)$ and the same variation.

Choose a smooth radial bump $b_\rho(\exp_{U_*}(\rho z))=\psi(|z|^2)$, supported in $|z|<1$, nonincreasing and strictly decreasing on an annulus. Divide the integral of the discrepancy against its gradient by $\rho^{d-1}$, where $d$ is the real dimension of the link manifold. The chart Jacobian and target density tend to positive constants. The constant vector $v_0$ integrates to zero by parity. Up to a common positive factor each switching contribution tends to
$$
\int \psi'(|z|^2)(u_i\cdot z){\bf1}\{\lambda_{\min}H_i(z)<0\}\,dz
=-\int_{H_i(z)\succeq0}\psi'(|z|^2)(u_i\cdot z)\,dz>0.
$$
The equality again uses parity on the full ball. The last integrand before the minus sign is nonpositive by the trace formula and strictly negative on an open cone intersecting the annulus. This deals with all simultaneous switches without an independence assumption. For small **fixed** $\rho$ the desired integral is therefore nonzero. Averaging the bump over gauge transformations gives a gauge-invariant test with the same integrated defect by covariance of the update and invariance of the target.

## 4. What the limit excludes

Suppose stationary measures $\pi_j$ for $\tau_j\to0$, with arbitrary positive cycle counts $L_j$, converged weakly to $\pi$. The rescaled expectations in part 1 are uniformly bounded and converge along any convergent sequence of starting fields except on a $\pi$-null set near the support. Outside that neighborhood the limit is zero. By coupling weak convergence on the compact metric space to almost sure convergence and using bounded convergence, their integrals against $\pi_j$ must tend to the same nonzero defect. Stationarity makes every integral zero. This contradiction gives a weak neighborhood and positive length bound excluding all such stationary measures, by taking a sequence of shrinking neighborhoods otherwise.

The result concerns **short total trajectories**, not just a small integrator step at a fixed arbitrary trajectory length. There is no lower estimate here for the probability of the ball in interacting production, nor a statement that a particular measured hadron mass is detectably biased. The proof uses a fixed nonzero cutoff, ordinary forward links, a specified radial extension and no Metropolis correction. A different consistent forward action, a cutoff going to zero, partial momentum refreshment, a state-dependent step rule or a corrected chain requires a different analysis.
