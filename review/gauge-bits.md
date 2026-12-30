# How many bits as the requested gauge accuracy increases?

[Review](README.md) · [Planar cut, coordinates and assumptions](gauge-cut.md) · [Raw link sets](rectangle-support.md) · [Precision](precision-and-reductions.md)

**At fixed finite geometry the real-coordinate counts of the plane-cut problem are also the leading coefficients of deterministic bit complexity.** The conclusion survives interactive compression, discontinuous quantization and a fixed nonzero worst-input success guarantee with a hard bit cap. This is a derivation about a limit. It does not identify a practical precision or the cheaper GPU implementation at a specified residual.

## Statement

Use the [same cut](gauge-cut.md), fresh inputs, full set of independent link variables and output choices. Let the gauge action be a finite smooth sum of loop terms as there. Use its transported representation and the nonsingular mixed derivative on a product neighborhood. Put $m=K(d-1)A(n^2-1)$, with transverse area $A$, group SU($n$) and range $K$. For full-action rows retain the independently variable internal contributions on the required sides.

Let $q$ be the following number.

| Output contract | $q$ |
|---|---:|
| Crossing action at one owner | $m$ |
| Full action at one owner | $m+1$ |
| Full action at both owners | $m+2$ |
| Local forces on both sides | $2m$ |
| Local forces and full action on both sides | $2m+2$ |

Require joint absolute error at most $\varepsilon$ in all specified outputs, in fixed units and any fixed norm. Allow arbitrary local arithmetic and measurable binary protocols with all input-dependent control information charged. For fixed coins the protocol is a binary tree. Its leaves are transcripts, each side's output a function of that transcript and its own input. Coins, public or private, are independent of inputs. The protocol must succeed on **every** input with probability at least $p>0$ fixed as $\varepsilon\downarrow0$. Deterministic correctness is included at $p=1$.

Then the optimal worst-case cap in bits is

$$
B_{\max}(\varepsilon,p)=q\log_2(1/\varepsilon)+O(1).
$$

For the different objective of minimizing the worst-input **expected** length with arbitrary failures allowed outside that probability guarantee,

$$
B_{\mathrm{mean}}(\varepsilon,p)=p\,q\log_2(1/\varepsilon)+O(1).
$$

The latter model lets a protocol decline to deliver information on a fraction of attempts. It would be inappropriate to count such omissions as successful trajectories or unbiased measurements. These statements place no prior on lattice inputs. Constants may depend on the whole fixed problem, norm, couplings and $p$. No estimate uniform in volume or in a vanishing rectangle coefficient is implied.

## Why the upper bounds are global

Use the common-frame links in [the construction](gauge-cut.md). A compact smooth $m$-dimensional bundle admits a finite atlas of coordinate patches with bounded chart derivatives on smaller closed pieces covering it. A mesh of spacing $O(\varepsilon)$ on each uses at most $C\varepsilon^{-m}$ points. Encode the index including the patch. This is a finite cover, so it does not require a continuous single-chart representation of every link. Smooth loop sums and the local force pullbacks have bounded derivatives on the compact input space. Choose the mesh from these bounds for the prescribed error. Each extra internal scalar or returned energy is bounded and needs $\log_2(1/\varepsilon)+O(1)$ bits. The same argument applies on a fixed compact patch if only local smoothness is available.

This gives the cap even at $p=1$. A shared Bernoulli choice to run that protocol with probability $p$ and otherwise emit a fixed guess gives the expected-length upper bound. A single control bit suffices if the choice is private.

## Lower-bound strategy

The mixed-Hessian obstruction for smooth real messages does not constrain arbitrary discontinuous digit encodings. Instead combine the **rectangle property** of bit protocols with the nondegenerate oscillatory integral estimate. For background see [Orlitsky and El Gamal, §§II–III](https://isl.stanford.edu/groups/elgamal/abbas_publications/J025.pdf) on deterministic and randomized protocols and [Wolff's lectures, Theorem A after Eq. 92](https://personal.math.ubc.ca/~ilaba/wolff/notes_march2002.pdf#page=51) on Hörmander's estimate. The argument below gives the reduction for this application.

Restrict to a small product of boxes in the $m$ left and $m$ right transverse coordinates $x,y$ of the cut proof, keeping temporal links fixed. Use normalized uniform volume there purely as a lower-bound test. The phase $F(x,y)$ is the crossing action with nonsingular $F_{xy}$. For the full scalar at the left, allow the right interior action $t$ to vary independently over an interval, holding the other strip data fixed. Use the analogous left scalar $s$ as well when both sides need the total. Local changes of variables realizing these coordinates exist where the internal derivatives are nonzero. The scalar is then $F(x,y)+s+t$ up to terms depending only on the side holding them. A known left contribution can always be subtracted from a left output. Absent scalar coordinates below can be treated as singletons of unit measure.

Fix the coins. Every leaf restricts the input to $X\times Y$, since after a fixed prefix the next bit imposes a condition on just one side. With $\ell$ the number of charged bits, let $h_k$ be the test volume on which **both** success and $\ell\le k$ occur. At most $2^k$ leaves enter. We show, uniformly in the fixed coins and in $k$,

$$
h_k\ \le\ C(2^k\varepsilon^q)^\eta
$$

for some $\eta>0$. It is important to bound the volume of successful *short* transcripts even when a leaf includes errors.

### Force outputs

Fix the left input. The selected components of the left force are a locally invertible function of $y$ by the mixed block. Shrink the box so the inverse Lipschitz bound is uniform in left input. For example, precondition the derivative by its inverse at the center and keep its deviation from identity smaller than one throughout the convex box. Thus the set of right inputs within tolerance of a fixed left output has volume at most $C\varepsilon^m$. If the energy is also requested, for each such $y$ the allowed $t$ interval is $O(\varepsilon)$ as well. Reverse the sides for the right force.

For $r=m$ or $m+1$ respectively the successful volume in a rectangle is at most

$$
C\varepsilon^r\min(|X|,|Y|)\le C\varepsilon^r\sqrt{|X||Y|}.
$$

Sum by Cauchy–Schwarz, using disjoint leaves and total volume one. This gives the claim with $q=2r$ and $\eta=1/2$.

### Scalar outputs

Write $q=m+e$ with $e=0,1,2$ independent extra internal scalars. Use the left output throughout, plus the right accuracy requirement when $e=2$. Let $h=h_k>0$.

**Control the scalar fibers.** If a $Y$ fiber at a given $y$ has normalized $t$ length greater than $L\varepsilon$, discard the whole fiber. At any fixed left input the estimate is fixed, so at most $C_0\varepsilon$ of that length can satisfy the scalar tolerance. Thus the total successful mass removed is at most $C_0/L$. With both outputs apply the same step to $X$ and $s$. Choose $L$ proportional to $1/h$ large enough that at least $3h/4$ successful mass remains. This trimming preserves a product at each leaf. $C_0$ just converts the absolute interval width $2\varepsilon$ to normalized volume. No trimming is needed for $e=0$.

**Extract a correlation without assumptions on the failures.** Use a trigonometric polynomial with zero constant term,

$$
P_J(u)=\frac{|\sum_{j=0}^{J-1}e^{iju}|^2-J}{J(J-1)}
=\sum_{j=1}^{J-1}\frac{2(J-j)}{J(J-1)}\cos(ju).
$$

It is bounded below by $-1/(J-1)$ everywhere, and at least $\cos(1)>1/2$ when $|u|\le1/J$ since the weights sum to one. Take $J=1+\lceil 8/h\rceil$ and $\lambda=1/(J\varepsilon)$. Integrate $P_J(\lambda(\text{true}-\text{left estimate}))$ over all retained short leaves. The result is at least $3h/8-h/8=h/4$. This choice makes the contribution of arbitrary wrong estimates too small to cancel the correct ones.

**Bound the same correlation from above.** On one retained leaf, each harmonic is the real part of

$$
\int e^{ij\lambda F(x,y)}\,u_j(x)v_j(y)\,dx\,dy.
$$

The left factor integrates over its $s$ fiber the phase containing $s$ and the left estimate, including the indicator of $X$. The right factor integrates the phase for $t$ over its $Y$ fiber. With no corresponding scalar the factor is simply a phase times an indicator. The fiber bound and Cauchy–Schwarz give

$$
\|u_j\|_2\|v_j\|_2
\ \le\ (L\varepsilon)^{e/2}\sqrt{|X||Y|}.
$$

Insert a smooth compact cutoff equal to one on the box and supported where the mixed matrix stays nonsingular. Hörmander's $L^2$ operator bound gives a further factor $C(j\lambda)^{-m/2}$. On a sufficiently small box this follows by forming the operator times its adjoint. In the resulting kernel, the $y$ gradient of $F(x,y)-F(x',y)$ has norm bounded below by a positive constant times $|x-x'|$. Repeated integration by parts in the integration variable gives decay faster than $(1+j\lambda |x-x'|)^{-m}$, and the integral bound for the kernel gives the stated square-root estimate. The test functions themselves need no derivatives.

Summing the harmonic weights and the leaves,

$$
h/4\le C\,2^{k/2}(J\varepsilon)^{m/2}(L\varepsilon)^{e/2}
\le C'\,(2^k\varepsilon^q)^{1/2}h^{-q/2}.
$$

Hence $\eta=1/(q+2)$ suffices. A diagonal packing using only continuity would miss this full bit coefficient for the scalar problem.

### Return to randomized protocols

Average the short-success bound over the coins. A cap $k$ must allow at least $p$ success on the test volume, proving the worst-case bound. For variable length put $k_0=\lfloor q\log_2(1/\varepsilon)\rfloor$. Then

$$
\mathbb E\ell\ \ge\ \sum_{k=0}^{k_0-1}\Pr(\text{success},\ell>k)
\ \ge\ p k_0-\sum_{k=0}^{k_0-1} C\,2^{-\eta(k_0-k)}
\ \ge\ p k_0-O(1).
$$

At least one input costs that much in expectation. The uniform box served only to find this worst-case obstruction.

## What the bound leaves open

This comparison holds at fixed finite volume as $\varepsilon$ tends to zero for exact input links. It does not bound entropy under an equilibrium ensemble, benefits of correlated successive updates, error cancellation in a difference of actions, stochastic estimators or the cost of a single accept/reject bit. Fixed finite input alphabets eventually saturate. Converting the result to a device format requires stability, error propagation, packing cost, message latency and the existing resident state. A low-rank approximation at a usable precision may still win even when the exact rank is full.
