# How far can the CG residual move between two checks?

[Review](README.md) · [Staggered stopping and accounting](qlat-shifts.md) · [Shifted columns](shifted-columns.md) · [Sign approximation](kl-scale.md)

**A sharp interval result.** In exact, unpreconditioned conjugate gradients for $A=A^*\succ0$, let the spectrum seen by the initial residual be in $[a,b]$, $0<a<b$. Set

$$
\kappa=b/a,\quad q=\frac{\sqrt\kappa-1}{\sqrt\kappa+1},\quad
B_s(a,b)=\frac{2q^s}{1-q^2}
=\frac{\kappa-1}{2\sqrt\kappa}\,q^{s-1},\quad s\ge1.
$$

For every $i\ge0$ the **Euclidean** residual satisfies

$$
\|r_{i+s}\|_2\ \le\ B_s(a,b)\,\|r_i\|_2.
$$

Use zero residuals after termination. For each fixed $i,s$ the factor is the supremum over inputs with that enclosure. For $i=0$ it is attained in dimension $s+1$. For an interior check the same supremum can be approached with $\|r_i\|/\|r_0\|$ arbitrarily small. This remains true over increasing free even staggered lattices with the matching physical mass and enclosure. None of these worst cases supplies a probability of an excursion.

[Hestenes and Stiefel](https://nvlpubs.nist.gov/nistpubs/jres/049/jresv49n6p409_a1b.pdf) give the orthogonality and energy minimization. [Meurant](https://www.gerard-meurant.fr/CG_2019.pdf) studies prescribed residual norms, including the constraint of prescribing a spectrum. [Liesen and Tichý, Eqs. 1.2–1.3](https://www2.karlin.mff.cuni.cz/~ptichy/download/public/LiTiETNA2005.pdf#page=2) distinguish minimal Euclidean residual from minimal CG energy error. [Walker](https://user-web-p-u02.wpi.edu/~walker/Papers/smoothing-peaks-plateaus.pdf) discusses peaks, plateaus and smoothing. The derivation here keeps CG iterates, an interval and a pair of check times fixed as the objects of comparison. It makes no priority claim.

## Upper bound

Write $j=i+s$, $R=\|r_j\|>0$, $u=r_j/R$. Galerkin orthogonality to $\mathcal K_j(A,r_0)$ gives two facts. First $A^{-1}(r_i-r_j)=x_j-x_i$ lies there. Second $p(A)r_i$ lies there for every polynomial of degree at most $s-1$. Thus with $d=u^*A^{-1}u$,

$$
R d=u^*(A^{-1}-p(A))r_i .
$$

Let $m=(a+b)/2$, $h=(b-a)/2$, $c=m/h=(q+q^{-1})/2$, $t=(\lambda-m)/h$. Use the first-kind Chebyshev polynomial $T_n$, with $T_{-1}=T_1$, and define

$$
P_s(t)=T_s(t)-q^2T_{s-2}(t),\qquad
Q(\lambda)=P_s(t)/P_s(-c),\qquad p(\lambda)=(1-Q(\lambda))/\lambda .
$$

The apparent pole cancels as $Q(0)=1$. For $t=\cos\theta$ the numerator is the real part of $e^{is\theta}(1-q^2 e^{-2i\theta})$. Its modulus is at most $\sqrt{(1+q^2)^2-4q^2t^2}$ and $P_s(-c)=(-1)^s(1-q^4)/(2q^s)$. Consequently

$$
|Q(\lambda)|\le B_s\sqrt{1-(\lambda/m-1)^2},
\quad
\|(A^{-1}-p(A))u\|^2\le B_s^2(2d/m-1/m^2)\le B_s^2d^2 .
$$

The last gap is $B_s^2(d-1/m)^2$. Cauchy–Schwarz in the first identity finishes the proof. This argument uses the actual continued Krylov space. It needs no claim that the state at step $i$ is a fresh CG start.

## Sharpness at a first check

Consider the continuous phase of $e^{is\theta}(1-q^2e^{-2i\theta})$ on $[0,\pi]$. It goes from $0$ to $s\pi$ and its derivative is at least $s-2q^2/(1+q^2)>0$. Each multiple of $\pi$ gives equality in the envelope with alternating signs. Map these $s+1$ points to increasing eigenvalues $\lambda_k$, symmetric about $m$, and put $\Pi(z)=\prod_k(z-\lambda_k)$. Use diagonal $A$ on these points. Choose a unit vector $u$ with positive components and squared weights

$$
u_k^2\ \propto\ \frac{\lambda_k}{|Q(\lambda_k)\Pi'(\lambda_k)|},
\qquad f(\lambda)=Q(\lambda)/\lambda,\quad v=f(A)u.
$$

Symmetry of the denominator gives $d=1/m$. Alternation makes $u_k v_k$ a constant times $1/\Pi'(\lambda_k)$. Lagrange interpolation of each monomial of degree below $s$, taking its degree-$s$ coefficient, gives $u^*A^\ell v=0$ for $0\le\ell<s$. Every component of $v$ is nonzero. Hence $\mathcal K_s(A,v)$ has dimension $s$ and $u$ spans its orthogonal complement.

Start with $r_0=v$. The step-$s$ residual is a multiple of $u$. In the identity above its coefficient is $\|v\|^2/d$, since $A^{-1}-p(A)=f(A)$. All envelope inequalities are equalities, so $\|v\|=B_s d$ and $\|r_s\|/\|v\|=B_s$.

## Move the excursion to a late check

For fixed $i>0$ adjoin $i$ distinct eigenvalues $\xi_\ell$ inside the interval away from the previous nodes. On the added modes take fixed nonzero source components. Set $F(z)=\prod_\ell(1-z/\xi_\ell)$ and place $\varepsilon v_k/F(\lambda_k)$ on the original nodes. Let $\varepsilon$ tend to zero after fixing the spectrum.

The CG residual polynomial of degree $i$ tends to $F$, with coefficient errors $O(\varepsilon^2)$. Its Galerkin equations on the $i$ added nodes form an invertible weighted Vandermonde system at zero secondary weight. For degree $i+s$ the limiting polynomial is $F H_s$, where $H_s$ is the residual polynomial for $v$ on the original nodes. To see this without inverting a singular limiting moment matrix, test orthogonality first against degrees below $i$, then against $F(z)z^k$, $0\le k<s$, dividing the latter equations by $\varepsilon^2$. The first group forces the added roots. In the second, the two factors of $F$ cancel the denominator of the source weights. The remaining system is the nonsingular degree-$s$ problem for $v$, with normalization at zero. The full rescaled linear system has a unique limit and coefficient errors $O(\varepsilon^2)$.

Thus after division by $\varepsilon$ the residuals at $i,i+s$ converge on the original nodes to $v,H_s(A)v$, respectively, and vanish on the added nodes. This proves sharpness even close to convergence.

## Shifts and free lattice realization

With the same initial residual, positive scalar shift $\sigma$, and no premature retirement, write $r_i^\sigma=\zeta_i r_i$. [Jegerlehner, Eq. 2.2](https://arxiv.org/pdf/hep-lat/9612014#page=2) gives the shifted-polynomial construction. In CG the residual polynomial has the roots $\theta_\ell$ of the projected problem on $\mathcal K_i$. Indeed it is orthogonal to lower degrees in the source spectral measure, hence proportional to the characteristic polynomial of the Lanczos compression. Normalization at $-\sigma$ gives

$$
\zeta_i=\prod_{\ell=1}^i\frac{\theta_\ell}{\theta_\ell+\sigma},\qquad
\frac{\|r_{i+s}^{\sigma}\|}{\|r_i\|}
\le \zeta_i B_s(a+\sigma,b+\sigma)
\le \left(\frac{b}{b+\sigma}\right)^i B_s(a+\sigma,b+\sigma).
$$

The interval-only constant is also sharp. Carry out the delayed construction for $A+\sigma I$ on the shifted interval. Its extra eigenvalues can approach $b+\sigma$ while staying distinct. For each fixed choice the initial $i$ seed Ritz values tend to the extra eigenvalues minus $\sigma$ as $\varepsilon\to0$. Take this limit first. The two factors then approach their respective suprema. A singular seed, a preconditioner destroying shift invariance or a different initial residual needs a separate argument.

For ordinary free staggered quarks in the $4m_q^2$ convention the full interval is $[4m_q^2,4m_q^2+16]$ in four dimensions. Even-site restrictions of plane waves have eigenvalues $4m_q^2+4\sum_\mu\sin^2 p_\mu$. Moving all four momenta together from 0 to $\pi/2$ fills this interval continuously. On successively finer momentum grids at fixed lattice mass, approximate any finite distinct node set by distinct such values. The corresponding modes are orthogonal because the even operator is Hermitian and the eigenvalues differ. A fixed antiperiodic temporal phase merely displaces the temporal grid by half a spacing. For each fixed nondegenerate source above, finite-step Galerkin solutions vary continuously with these eigenvalues. This transfers the supremum. Scaling the operator by a positive constant leaves the unshifted ratios invariant. This construction varies volume and source, with no continuum or typical-ensemble assertion.

## Consequences for a distributed stopping policy

* At one step $B_1\le1$ exactly for $\kappa\le3+2\sqrt2$. On the three-mode support $[1,9]$ the sharp factor is $4/3$. The [width-two example](qlat-shifts.md) approaches it. Two steps later the upper factor relative to the same starting check is $2/3$.
* If a norm is known now, a future check $s$ steps away is guaranteed below a relative threshold $\tau$ when $B_s\|r_i\|<\tau\|r_0\|$. A first crossing hidden somewhere within an interval may be only **one** step before the next check. In that case the worst multiplier over positive delays is $B_1$, even for a long interval. A rate over a whole interval cannot be used at every unknown crossing.
* If a seed norm is known at step $i$, the shifted bound supplies a sufficient envelope for still-active stricter targets. A frozen shifted solution retains the residual at its own retirement. Neither a later small seed nor post hoc averaging across shifts certifies it.
* Finite arithmetic breaks the identities used here. Include a controlled residual gap or recompute the true residual on the exported field at the accuracy boundary. The interval argument gives no reason to spend extra global reductions when the per-step norm is already available, and no prediction that deferring checks will pay on a given network.
