# Does taking one logarithm invert the MAALA proposal?

[Review](README.md) · [Independent proposals](direct-flow.md) · [Terminal correction](diffusion-cost.md)

The question concerns the mathematical transition in [Eqs. (9), (19)–(21)](https://arxiv.org/pdf/2601.19552#page=9) and its [U(2) source](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_diffusion_model.py#L177-L216). There are three separate issues. Is the stated Metropolis ratio exact? Can one make it exact without evaluating a sum over group logarithms? Could the difference explain the observed error? The answers at the **analytic Wilson stage** are no, yes and quantitatively implausible under the Gaussian model below.

The [longer paper, Sec. V](https://arxiv.org/pdf/2611.03530#page=13), already identifies the principal-branch approximation. [Appendix E, Eqs. (E5)–(E6)](https://arxiv.org/pdf/2611.03530#page=26) supplies the exact auxiliary-variable method. Below it is written in increment coordinates. We derive an explicit field pair distinguishing the ratios and a bound on the practical importance of winding.

## Algebra variables

Write $h$ for the Langevin step. At each link, with Hermitian generators normalized by $\operatorname{Tr} T_a T_b=\delta_{ab}/2$, the proposal is

$$
 D=hS(U)+\sqrt{2h}\sum_{a=1}^4 \xi_a T_a,\quad
 V=e^{iD}U,\quad \xi_a\sim N(0,1).
$$

The full increment has density $g_U(D)\propto\exp[-\sum_\ell\operatorname{Tr}(D_\ell-hS_\ell(U))^2/(2h)]$ against flat algebra measure. See the [generators and update](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_diffusion_model.py#L26-L73), [two endpoint drifts](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_diffusion_model.py#L278-L295) and [matrix logarithm](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_functions.py#L81-L102). Assume exact exponentiation, the principal logarithm away from its cut, Hermitian drift at a fixed schedule index and exact arithmetic. This isolates the probability law from separate numerical issues.

## Use the increment that was drawn

With target density $\pi$ against product Haar measure, the joint proposal map

$$
 (U,D)\longmapsto(e^{iD}U,-D)
$$

is an involution preserving Haar times flat measure. For fixed $D$ it left-translates the links, then it reflects $D$. Accept with probability

$$
 \min\left(1,\frac{\pi(V)g_V(-D)}{\pi(U)g_U(D)}\right).
$$

The accepted joint densities in the two directions are the same minimum. Marginalizing gives detailed balance. This is an application of [the general involution construction](https://arxiv.org/pdf/2012.14881#page=9), valid also for non-gradient learned drifts. No choice of logarithm or density of the exponential map is needed. The same drift prescription, time and parameters apply at both ends. An adaptive rule conditioned on the proposed field needs its own derivation.

By contrast the group-space proposal density sums over **all** regular preimages $D$ of $VU^\dagger$ with reciprocal exponential Jacobians, as in [Falorsi et al., Theorem 3.1](https://arxiv.org/pdf/1903.02958#page=5). A principal-logarithm ratio drops the other branches. The Jacobian of a given branch cancels against its reflected partner. This cancellation does not remove the other pairs in the two sums.

## A Wilson-field counterexample to equality of the ratios

This construction uses the analytic last stage on an even two-dimensional periodic lattice. Let the old field be all identities. With $r_x=(-1)^{x_1+x_2}$ set $r_{x,1}=r_x,\ r_{x,2}=-r_x$. Define the new field link by link as

$$
 V_\ell=\exp\{i(r_\ell u I+v\sigma_3)\},
 \qquad 0<u<\pi/4,\qquad 0<v<\pi-u.
$$

The traceless part cancels around every plaquette. The plaquette phase is $4r_x u$. Both plaquettes incident on a link, oriented to start along that link, have phase $4r_\ell u$. Therefore the [staples and analytic drift](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_functions.py#L201-L234) give $S_\ell(U)=0$ and $S_\ell(V)=-r_\ell a I$, where $a=(\beta/2)\sin(4u)$. The eigenvalues of each relative link are distinct and away from the cut.

For a link with principal angles $m\pm v$ and drift $sI$, write $z=m-hs$. All Hermitian logarithms have these same eigenspaces and eigenvalues $m\pm v+2\pi n_{1,2}$. The reciprocal volume factor relative to the principal branch is $(1+\pi(n_1-n_2)/v)^2$. Indeed conjugation at fixed eigenvalues gives the squared gap of the algebra eigenvalues in flat measure and the squared gap of the unitary eigenvalues in Haar measure. The latter is unchanged by winding. Equivalently, the two off-diagonal real directions in the exponential Jacobian give $(\sin v/v)^2$.

The full proposal density divided by its principal contribution is thus

$$
 R_v(z)=\sum_{n\in\mathbb Z^2}
 \left(1+\frac{\pi(n_1-n_2)}v\right)^2
 \exp\left[-\frac{2\pi^2(n_1^2+n_2^2)+2\pi v(n_1-n_2)+2\pi z(n_1+n_2)}{h}\right].
$$

Pair $n$ with $(-n_2,-n_1)$. Each pair contributes a positive multiple of a hyperbolic cosine or a constant. The sum is even and strictly increasing in $|z|$, since some $n_1+n_2$ are nonzero. Interchanging eigenvalue labels gives $R_{-v}=R_v$.

Forward each factor is $R_v(u)$. Reverse it is $R_v(u-ha)$. For $0<h\beta\le1$, $0<ha<2u$, hence each reverse factor is strictly smaller. The exact marginal Metropolis ratio contains their reverse-to-forward product. The principal ratio omits it. All inequalities persist on open neighborhoods by continuity at regular relative links, so this is a detailed-balance discrepancy on positive measure. A failure of reversibility alone does not prove absence of an invariant law or quantify an observable bias.

## A finite-work bound that goes the other way

Couple the principal and extended algorithms at equal states using the same proposal noise and accept uniform. They coincide until an eigenangle of a drawn $D_\ell$ leaves $(-\pi,\pi)$. If $h\|S_\ell\|_{\rm op}\le b<\pi$ before a draw, such an event implies

$$
 \sqrt{h}\|\xi\|_2=\|D_\ell-hS_\ell\|_F\ \ge\ \pi-b.
$$

The exact four-dimensional Gaussian radial tail gives

$$
 p_{\rm exit}\le(1+A)e^{-A},\qquad A=\frac{(\pi-b)^2}{2h}.
$$

For the analytic two-dimensional Wilson stage each of the two attached staples is unitary, giving $\|S_\ell\|_{\rm op}\le\beta/2$ directly from [the force](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_functions.py#L230-L234). At $h=0.005$, $\beta\le18$, take $b=0.045$ and $A>950$. Even for $2(64)^2$ links and 2,500 such steps the union bound for a single configuration is below $e^{-900}$. This deliberately combines limiting dimensions and lengths from the [first study](https://arxiv.org/pdf/2601.19552#page=9) into an envelope. A union bound needs no independence across steps. For a bounded terminal observable the expectation difference is at most its range times the path disagreement bound.

The bound concerns winding only. It does not cover learned drifts without a corresponding bound, lack of mixing, roundoff, or the numerical routines. For example the [matrix exponential](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_functions.py#L44-L67) adds a small real constant to the matrix entries, [the log path](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_functions.py#L69-L102) computes eigenvalues in complex single precision and treats close eigenvalues together, and [projection](https://github.com/DM-QFT/dm_u2_lgt/blob/deca3a0b4ffdf0217a2402a325ecf225ef22df1a/u2_functions.py#L396-L413) follows the accept decision. No measured size for those effects is inferred here.

## Distributed implication

The extended correction can regenerate the exact forward noise by logical link and draw, or retain it until the reverse drift is known. The reverse noise is $-\xi-\sqrt{h/2}(S(U)+S(V))$ in generator coordinates. This avoids two numerical logarithms per link. It still requires the reverse score, old and trial fields or a reproducible reconstruction, the action difference, a sum of log ratios across all shards of **one** configuration and one shared decision. Independent accept decisions per shard would generally change the kernel. No measured performance gain follows from saving the logarithms.
