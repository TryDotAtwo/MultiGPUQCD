# When the mean plaquette misses the integration error

[Review](README.md) · [RHMD evidence and call counts](rhmd.md) · [Gauge observables](flow-observables.md) · [Force gradients](force-gradient-paths.md)

**For the kick timings of MILC 3G1F, the stationary variance error of a harmonic mode can change sign as the same force is split between levels.** On the whole nonzero transverse spectrum of a free Wilson gauge field there is a positive local splitting for which the leading shift of the mean plaquette vanishes while the temporal and spatial parts shift oppositely. Even an exact match of the aggregate can be arranged at sufficiently small fixed step. This is a mathematical counterexample to an inference from a single diagnostic. It is **not** a model of the size or sign of the bias on a particular HISQ ensemble.

## What is held fixed

Use exact arithmetic, a quadratic action, unit kinetic mass, fresh independent standard normal momenta per trajectory, no Metropolis step and a positive integer number of identical cycles between refreshments. [MILC's 3G1F description](https://arxiv.org/pdf/0903.0874#page=4) counts one step per slow force. In [the code](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/ks_imp_rhmc/update_rhmc.c#L210-L220) $\alpha=\beta=0.1$. Read the [first](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/ks_imp_rhmc/update_rhmc.c#L381-L398) and [last](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/ks_imp_rhmc/update_rhmc.c#L473-L486) increments of a cycle of length $h=2\epsilon$. In units of that interval the two kick families are

| Family | Times $\tau$ | Kick length divided by $h$ |
|---|---|---|
| F | $1/5,4/5$ | $1/2$ each |
| G | $1/15,4/15,6/15,9/15,11/15,14/15$ | $1/6$ each |

For the derivation F and G are labels for the two schedules. The actual code puts the fermion force on F and gauge force on G. Below we vary the decomposition of a *pure quadratic gauge* force, preserving these timings. Nonlinear reunitarization, pseudofermion noise, force filtering, residuals and rounding are absent.

Related diagnostics have different hypotheses. [Clark & Kennedy](https://arxiv.org/pdf/0705.2014) analyze asymptotic invariant-measure errors. [Robnik, Cohn-Gordon & Seljak, §4, Eq. 10](https://arxiv.org/pdf/2412.08876#page=5) give a Gaussian covariance and energy-error relation for velocity Verlet. [Numerical stability of force-gradient integrators](https://arxiv.org/pdf/2506.08813) uses a harmonic test equation to study stability. Stability alone leaves a variance to compute, and changing the integrator or splitting changes that variance.

## One commuting mode

Write the mode energy as $(p^2+\omega^2 q^2)/2$, $x=\omega q$, $z=h\omega$, and assign fractions $f,1-f$ of its stiffness to F,G. The elementary maps are drift $x\leftarrow x+z\,\Delta\tau\, p$ and kick $p\leftarrow p-z w_i x$, with $w_i=f/2$ or $(1-f)/6$. Each has determinant one. Palindromic order makes the diagonal entries of the cycle equal:
$$
M=\begin{pmatrix}A&B\\ C&A\end{pmatrix},\qquad A^2-BC=1.
$$
For $L$ cycles the off-diagonals are both multiplied by $U_{L-1}(A)$ from the Cayley–Hamilton recurrence. If $|A|<1$ and the trajectory is nonresonant, $|A_L|<1$, the refreshed position chain is a stable autoregression. Its unique stationary variance is
$$
V=\frac{B_L^2}{1-A_L^2}=-\frac{B}{C}.
$$
Thus a longer nonresonant trajectory need not reduce this error. It can change the correlation time strongly. In stationarity the normalized correlation of $x^2$ at lag $j$ is $A_L^{2j}$ by the Gaussian fourth moment. Its variance inflation factor is $(1+A_L^2)/(1-A_L^2)$. At exact resonance this chain does not mix the squared mode.

Expanding the product by selecting one kick between two drifts for $B$, or two kicks separated by a drift for $C$, gives
$$
B=z-z^3Y+O(z^5),\quad C=-z+z^3 Z+O(z^5),
$$
$$
Y=\sum_i w_i\tau_i(1-\tau_i),\qquad
Z=\sum_{i<j} w_i w_j(\tau_j-\tau_i).
$$
Here $Y_F=4/25,\ Y_G=112/675$, mixed linearly. The coefficients of $f^2,f(1-f),(1-f)^2$ in $Z$ are $3/20,31/90,89/540$. In particular the middle one is the average distance between an F time and a G time. Subtracting $Y$,
$$
V-1=z^2\,D(f)+O(z^4),\qquad
D(f)=\frac{-27 f^2+50 f(1-f)-3(1-f)^2}{2700}
=\frac{-80 f^2+56f-3}{2700}.
$$

Both pure assignments have negative coefficient, but $D(1/4)=1/450$ and $D(3/4)=-1/450$. The mixed term cannot be recovered by averaging the two separate errors. Two equal-frequency modes with these fractions already hide the quadratic term from their sum. The next construction uses the whole lattice and a local split.

## A hypercubic lattice example

Work at finite periodic $N^4$, $N\ge2$, with zero momentum and gauge directions removed. Take the quadratic expansion of the isotropic Wilson plaquette action, accounting equally for all colors and independent real components. In midpoint Fourier coordinates let $d_\mu=2\sin(p_\mu/2)$ and $d=(d_0,\mathbf d)$. Absorb the common positive stiffness into $\omega^2\propto |d|^2$. For one color the action per mode is proportional to
$$
\sum_{\mu<\nu}|d_\mu a_\nu-d_\nu a_\mu|^2
=|d|^2|a|^2-|d\cdot a|^2 .
$$
The total stiffness is scalar on $d^\perp$. The fraction $r$ of stiffness from the temporal plaquettes $E$ has eigenvalues
$$
1,\quad t,\quad t,\qquad t=d_0^2/|d|^2.
$$
Indeed the two spatial polarizations perpendicular to $\mathbf d$ give $t$, and the remaining transverse vector has spatial part parallel to $\mathbf d$ so its magnetic contribution is zero. Pure temporal momentum gives three ones. This simultaneously diagonalizes any constant linear combinations of temporal and spatial plaquette actions.

Use angle brackets in the next formulas for the finite average over polarizations, colors and nonzero modes **weighted by $\omega^2$**. This weight follows from the variance expansion and the energy of a normalized oscillator. Hypercubic symmetry gives $\langle t\rangle=1/4$, hence $\langle r\rangle=1/2$. Write $y=r-1/2$ and $v=\langle y^2\rangle$. There are both purely spatial and purely temporal momenta, so $0<v\le1/4$.

Denote the spatial plaquette action by $M_s$. Split the original action $E+M_s$ as
$$
S_F=(a+1/4)E+(a-1/4)M_s,\qquad S_G=E+M_s-S_F .
$$
Thus $f=a+y/2$. The condition for cancellation in the total is
$$
2700\langle D(f)\rangle=34/5-80(a-7/20)^2-20v=0 .
$$
Use the upper root $a=7/20+\sqrt{(34/5-20v)/80}$. It lies between $1/2$ and $0.65$, so all four local coefficients are strictly positive. This choice constructs a witness, not a parameter recommendation.

The equilibrium shift in the total quadratic action is $\tfrac12 h^2\sum\omega^2\langle D\rangle+O(h^4)$ with the sum over modes. The temporal contribution has $rD$ in place of $D$. Its leading coefficient is nonzero, since
$$
2700\langle rD(f)\rangle
=\tfrac12(56-160a)v-20\langle y^3\rangle
\le -12v+10v<0.
$$
The spatial coefficient has the opposite sign. This statement uses **action deficits** $1-\mathrm{Re\,Tr}U_p/N_c$. For normalized plaquette traces the signs reverse.

At fixed finite lattice and fixed positive cycle count, all modes are stable and nonresonant for sufficiently small positive $h$. The exact total shift divided by $h^2$ extends analytically in $h^2$ to zero by the cycle formula. Its derivative in $a$ at the root is proportional to $56-160a\ne0$. The implicit function theorem gives $a(h)=a+O(h^2)$ keeping the total shift **exactly zero** in this quadratic model, with the same nonzero leading temporal error. No change of target measure was required.

## Interpretation for an observable

The [MILC comparison](rhmd.md) uses the plaquette as a scale proxy and checks additional quantities directly. The example explains the value of those independent observables. A small shift in one scalar constrains only that linear combination of response coefficients. Even the same integral, total gauge action, discretization order, force counts and step size permit different bias directions. A change in the distribution of force work across compute levels can also change correlations through $A_L$. For a pressure subtraction, anisotropy or a flow scale, evaluate the relevant combination and its uncertainty. The construction gives no evidence of cancellation in interacting production data.
