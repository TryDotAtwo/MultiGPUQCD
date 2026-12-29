# Traceless moments with noncommuting lattice shifts

[Review index](README.md) · [Contraction plans](contraction-planning.md) · [Fermion flow](fermion-flow.md)

[Francis et al., Sec. IV B, Eqs. 14–26, Table II and Fig. 1](https://arxiv.org/pdf/2510.26738v1#page=6) reduce the number of contractions for connected pion matrix elements and reuse shifted fields in depth-first order. Here we independently reconstruct the symmetric coefficient table, give a generating function for the time shifts and derive a smaller set of intermediate fields with an exact dimension bound. These are algebraic results for the specified observable. No code or timing for this alternative is attributed to the authors.

## Which tensor is required?

Use rank $n\ge1$ for moment $\langle x^{n-1}\rangle$. There is one gamma index and $m=n-1$ symmetrized covariant derivatives. Write $r^2=x_1^2+x_2^2+x_3^2$ in auxiliary commuting variables. The coefficient tensor for the temporal, symmetric traceless channel is invariant under spatial rotations and harmonic in four variables. Set the coefficient of the all-temporal word to one, as in the table. For

$$
 H_n(x)=\sum_{j=0}^{\lfloor n/2\rfloor} b_j x_4^{n-2j}r^{2j}
$$

the condition $\Delta H_n=0$ gives

$$
 b_0=1,\qquad b_{j+1}=-\frac{(n-2j)(n-2j-1)}{(2j+2)(2j+3)} b_j,\qquad
 b_j=\frac{(-1)^j}{2j+1}\binom{n}{2j}.
$$

This is the continuum tensor used to define a combination of lattice components. The lattice ensemble need not have continuous rotation symmetry. Preserve the kinematic normalization used to convert this convention to a reduced matrix element. In particular the all-4 component of the *orthogonally projected* tensor has another overall normalization. Acting with the traceless projector on $x_4^n$ gives $(n+1)H_n/2^n$, as can be checked by evaluating at $r^2=-x_4^2$ where trace terms vanish.

The coefficient of the **normalized sum over permutations** for multiplicities $\alpha=(2a,2b,2c,n-2j)$ is $b_j j!/(a!b!c!)$ for $a+b+c=j$. Divide by $n!/\prod_i\alpha_i!$ for a **single ordered word**, treating the gamma slot as one of the $n$ slots. For rank six this gives the radial coefficients $1,-5,3,-1/7$. The last term contains

$$
 -\tfrac17\left[\sum_i x_i^6+3\sum_{i\ne j}x_i^4x_j^2+
 6x_1^2x_2^2x_3^2\right]
$$

with spatial indices only. The restriction $j>i$ printed for the $iiiijj$ sum in [Table II of v1](https://arxiv.org/pdf/2510.26738v1#page=7), if taken literally with just the displayed monomial, loses one assignment of the powers in each pair. Permuting positions within a word cannot interchange the multiplicities. The missing terms have a nonzero Laplacian. Either sum over ordered unequal pairs or include both assignments inside each unordered pair.

An independent count follows by projecting each spatial multiplicity to even parity. The number of surviving ordered index words is

$$
 N_n=\frac{1}{8}\sum_{\epsilon_i=\pm1}(1+\epsilon_1+\epsilon_2+\epsilon_3)^n
 =\frac{4^n+3\cdot2^n+(-2)^n}{8},\qquad n\ge1.
$$

This gives exactly the paper's 4, 10, 40, 136, 544 for rank 2 through 6. Dropping the three assignments would remove $3\binom64=45$ words. The reported 544 supports the symmetric interpretation. This discrepancy in notation does not establish an error in the measured data.

## Time shifts act on the final correlator

Let $T_\mu^+$ transport a field at $x+\hat\mu$ to $x$ and $T_\mu^-$ do the reverse using the adjoint link, **without** a minus sign. Use lattice units, a fixed flow time, zero spatial momentum transfer and spatial sums with cancelling boundary phases. Let $z^d C(\tau)=C(\tau+d)$ shift the **insertion** time, holding the source and sink fixed. Until the contraction is finished, $z$ is a commuting formal variable. In lattice units define

$$
 A_i=(T_i^+-T_i^-)/2,\qquad
 A_4(z)=\tfrac14[(1+z^{-1})T_4^+-(1+z)T_4^-].
$$

One right difference supplies the unshifted terms with the $1/4$ from two half factors in Eqs. 14–16. For the left difference, reindex the summed position so the left field is again at the insertion. Its negative backward term gives a positive forward link on the right at time $\tau-1$ for a temporal hop. Its negative forward term gives a negative backward link at $\tau+1$. Spatial shifts of the summed insertion cost no phase here. With a string of left operators, each such move prepends a new operator to the right string. Sorting the resulting right string by axis would in general be wrong.

For $p$ forward hops among $h$ temporal derivatives the product of the temporal factors has the time polynomial $4^{-h}z^{-p}(1+z)^h$, times the sign $(-1)^{h-p}$. This reproduces the time weights of [Eq. 22](https://arxiv.org/html/2510.26738v1#S4.E22). Spatial signs are combined into differences **before** the trace by linearity. A forward spatial link and a backward spatial link acting on the same propagator need not have equal contractions. In physical units Eqs. 14–16 require $a^{-m}$ for $m$ differences in addition to the common measure. Eq. 22 as displayed has explicit inverse powers of $a$ only for time, with pure hops in Eqs. 24–25. Restore the spatial units if they have not been absorbed elsewhere.

## The order of transfer matters even in the traceless channel

Here is a distinction between two definitions that coincide in some useful limits. Introduce a commuting auxiliary direction $v$, and define

$$
 R=\sum_{i=1}^3 v_i A_i+\frac{v_4}2(T_4^+-T_4^-),\qquad
 B=\sum_{i=1}^3 v_i A_i+\frac{v_4}2(z^{-1}T_4^+-zT_4^-).
$$

1. **Independent shifts of the finished path**, the prescription of Eqs. 22–26 in lattice units, generate
   $P_m=2^{-m}(B+R)^m$.
2. **Ordinary left and right actions on separate fields**, with the difference of the two as in Eq. 14 raised to the $m$th power, give after transfer
   $Q_m=2^{-m}\sum_{j=0}^m\binom mj B^jR^{m-j}$.

For the second formula, before transfer the two actions commute because each acts on its own field. At fixed $v$ a term with $j$ derivatives on the left therefore has multiplicity $\binom mj$. Reindex its left path to the location of the left field. The links now transport in the opposite direction, the order is reversed and each step picks up its time shift. These $j$ links are all on the **left** of the original right path, giving the displayed product. Equivalently one may contract the two differentiated fields directly. The first formula instead sums all interleavings of the two matrices after transfer. Binomial multiplicities alone do not justify this step.

For $m=1$ the results agree. Already $Q_2-P_2=[B,R]/4$. To see why the trace projection need not kill it, let $\omega$ be a unit vector with uniform area measure on the two-sphere and set $v=(i\omega,1)$. Then

$$
 H_n(x)=\int (v\cdot x)^n\,\frac{d\Omega}{4\pi},
$$

since the even moments of one coordinate of $\omega$ are $1/(2j+1)$ and the odd ones vanish. Thus multiplying by $\gamma(v)=\sum v_\mu\gamma_\mu$ and averaging implements exactly the desired coefficient tensor for either construction. This averaging is an algebraic identity.

**An explicit counterexample for the time series.** Take spatially uniform periodic fields and long enough time extent to avoid wrapping between the slices used below. Set all links to the identity except the 1-links on slice 1, which equal $\mathrm{diag}(i,-i,1)\in SU(3)$. In colour one, $A_1$ acts on uniform fields by $i$ at time 1 and by zero at time 0. Choose a right field supported at time 1 and a left test row supported at time 0, both in colour one. At insertion time 0 only the unshifted scalar coefficient of the contracted polynomial survives. Then $[T_4^+,A_1]$ has matrix element $i$ per spatial point and the reverse temporal hop gives zero. Pure temporal hops commute. The coefficient of $v_4 v_1$ in $[B,R]/4$ between the test fields is $-i/8$. Since $\int v_4 v_1^2\,d\Omega/(4\pi)=-1/3$, the projected difference is $i\gamma_1/24$ before the common spin factors and trace. A spin row and column with a nonzero matrix element exist. This disproves a general equality on arbitrary input fields even after full symmetrization and trace subtraction. It does not model the pion ensemble or estimate a statistical bias.

**When is the difference invisible?** If the shifted and unshifted differences commute, or at $z=1$, the two agree for every rank. This includes a complete periodic sum over insertion times with the same weights, and also an exactly time-independent signal for every contributing contracted string over the shifts in use. Indeed the difference is divisible by $z-1$ as a Laurent polynomial. This explains why an equal-energy, isolated forward matrix element can be insensitive to the distinction while a time-dependent excited-state fit, a cut on insertion times or a contact term can still be affected. A flat average of the *combined* signal alone does not prove that each required string is constant. At nonzero transfer or with open boundaries the reindexing also needs phases or surface terms. Reuse of flowed propagators does not alter this algebra.

The [paper's text and table](https://arxiv.org/html/2510.26738v1#S4.SS2) are sufficient to specify the independent-shift algorithm. They do not establish the exact ordering in the code that generated the data. The meaningful reference for an implementation is the chosen finite-spacing operator, including its treatment of left derivatives, normalization and any time cuts. The [next analysis](moment-transport.md) gives exact recurrences for both interpretations with different memory requirements.
