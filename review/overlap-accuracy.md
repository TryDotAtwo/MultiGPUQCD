# What does a small overlap residual certify?

[Review index](README.md) · [Solver trade-offs](overlap-solvers.md) · [Implementation and limiting cases](chroma-overlap.md)

There are separate errors in the spectral interval and projections, the sign approximation on the retained interval, its numerical application, the shifted linear solve and reconstruction of a physical propagator. Only some errors appear in a multishift CG residual. This note derives a way to separate them.

## Set the normalization before comparing tolerances

[Neuberger's construction](https://arxiv.org/pdf/hep-lat/9707022) uses the unitary polar factor of a negative-mass Wilson operator. [The subsequent chiral relation](https://arxiv.org/pdf/hep-lat/9801031) and [a sparse sign implementation](https://arxiv.org/pdf/hep-lat/9806025) distinguish the exact action from ways to apply it. For the latter work the numerical demonstration was in three-dimensional SU(2). A separate development, [Hasenfratz, Laliena and Niedermayer](https://arxiv.org/pdf/hep-lat/9801021), connects the index to fixed-point topological charge for the fixed-point operator. Those specific hypotheses matter when translating an index statement.

Take $G=\gamma_5=G^\dagger=G^{-1}$ and a Hermitian kernel $H=G D_W$ with no zero eigenvalues. Write $S=\mathrm{sign}(H)$, so $S=S^\dagger$ and $S^2=I$. In this note $E$ denotes either $S$ or a **fixed Hermitian approximation**. Define

$$V=G E,\qquad D_\mu=\alpha I+\beta V,\qquad
\alpha=(1+\mu)/2,\quad\beta=(1-\mu)/2,\quad 0<\mu<1.$$

$D_0=(I+V)/2$ denotes the massless limit. For $E=S$, $V$ is unitary, $D_\mu$ is normal and all its singular values lie between $\mu$ and one. In this normalization the Ginsparg–Wilson relation has coefficient two. Multiplying the massless operator by two changes that coefficient. The contact-subtracted propagator convention used below is $g=(x-b)/(1-\mu)$ for $D_\mu x=b$.

## What can be bounded inside the sign application?

[Van den Eshof et al., §5.1, Theorem 7 and Eqs. (31)–(32)](https://arxiv.org/pdf/hep-lat/0202025#page=21) split a target $\epsilon$ for a normalized vector between the uniform rational approximation and its partial-fraction evaluation. Under their assumptions, including spectrum in the two specified intervals, nonnegative residues, ordered positive shifts and the multishift residual relation, the evaluation error is at most $(1+\epsilon/2)\|r_1\|_2$ for the smallest shift. Hence $\|r_1\|_2\leq\epsilon/(2+\epsilon)$ suffices **together with** the $\epsilon/2$ uniform approximation. This derivation explains the formula. It does not certify a missed low mode, loss of collinearity, an arbitrary shifted tolerance array or a different right-hand side normalization.

An independently useful identity is obtained by substituting every true shifted residual. If $r_j=b-(H^2+\tau_j I)w_j$ and the rational action is a linear term plus $\sum_j\omega_j H w_j$, the error owing to the shifted solves is bounded by

$$\sum_j |\omega_j|\max_{\lambda\in\mathrm{spec}(H)}
\frac{|\lambda|}{\lambda^2+\tau_j}\|r_j\|_2
\ \le\ \sum_j\frac{|\omega_j|}{2\sqrt{\tau_j}}\|r_j\|_2 .$$

The second bound follows from $(|\lambda|-\sqrt{\tau_j})^2\geq0$. It needs no residual collinearity. With the alternative convention of solving for $Hb$ directly, the resolvent factor in the analogous residual identity is bounded by $1/\tau_j$. The two residuals have different units. A code that only accumulates the weighted sum may lack the separate vectors for this check.

[Frommer et al., Algorithm 3.1 and Figs. 1–2](https://arxiv.org/pdf/1112.3482#page=7) and the [longer analysis](https://arxiv.org/pdf/1204.5052) recover a secondary Lanczos process and use quadrature for lower and upper 2-norm bounds. The upper-bound construction requires suitable spectral information. At $8^4$ with deflated condition number of $H^2$ about $4.5\times10^4$, even the improved $k=10$ bounds were separated by about a factor ten. At $16^4$ the condition number was only 642 and bounds were better. Volume alone is a poor surrogate for this uncertainty.

## The algebraic error hidden by a mass shift

The following identities are derived by expansion. For any such fixed $E$,

$$G D_0+D_0G-2D_0 G D_0=\tfrac12 G(I-E^2).$$

Define two possible systems for the auxiliary vector $y$ used in $x=D_\mu^\dagger y$,

$$B_\mu=(1-\mu^2)D_0^\dagger D_0+\mu^2 I,\qquad
C_\mu=(\alpha^2+\beta^2)I+\alpha\beta(V+V^\dagger).$$

$B_\mu$ is the ordinary shifted normal product. $C_\mu$ commutes with $G$ even for a fixed Hermitian approximation. On a source of chirality $s$, $(V+V^\dagger)y=(G+sI)E y$, permitting one sign application. With exact sign both equal $D_\mu^\dagger D_\mu=D_\mu D_\mu^\dagger$. For approximate sign the order of multiplication matters. Since $V^\dagger V=E^2$ and $V V^\dagger=G E^2 G$,

$$D_\mu^\dagger D_\mu-B_\mu
=\tfrac{\mu(1-\mu)}2(I-E^2),$$

$$D_\mu D_\mu^\dagger-B_\mu
=\beta^2 G(E^2-I)G-\tfrac{1-\mu^2}{4}(E^2-I),\qquad
D_\mu D_\mu^\dagger-C_\mu=\beta^2 G(E^2-I)G.$$

For $A=B_\mu$ or $C_\mu$ let $r_A=b-Ay$. The true residual of the reconstructed solution for the **implemented** $D_\mu$ is

$$b-D_\mu x=r_A-(D_\mu D_\mu^\dagger-A)y.$$

The additional term is bounded in norm by $k_A\|I-E^2\|_2\|y\|_2$, with $k_B=(1-\mu)/2$ and $k_C=\beta^2$. Using the smaller coefficient from $D_\mu^\dagger D_\mu-B_\mu$ for both product orders would require extra commutation. The exact-sign target adds at most $\beta\|S-E\|_2\|x\|_2$. If $\|S-E\|_2\leq\delta$, then $\|I-E^2\|_2\leq2\delta+\delta^2$. For the exact target a residual $r$ implies a solution error at most $\|r\|_2/\mu$ and contact-subtracted error at most $\|r\|_2/[\mu(1-\mu)]$. These are upper bounds, often loose.

### A one-mode stress case

Take $G=1$, $S=-1$, $E=-1+d$ on a common eigenspace and $b=1$. Then $D_\mu=\mu+\beta d$, $B_\mu=\mu^2+(1-\mu^2)d^2/4$ and $C_\mu=\mu^2+(1-\mu^2)d/2$. At $\mu=10^{-3}$ and $d=10^{-5}$ both auxiliary solves can have **zero** residual. Yet $|1-D_\mu^2/B_\mu|\simeq0.00999$ and $|1-D_\mu^2/C_\mu|\simeq0.832$. Against the exact target the first residual is instead $|1-\mu D_\mu/B_\mu|\simeq0.00497$. The example illustrates amplification on an inaccurately treated mode. Exact projection of that mode removes this particular error.

Conversely, flipping the sign assigned to one nonzero kernel eigenvector leaves $E^2=I$. All three products agree and the chiral defect vanishes. But the index in the convention $\mathrm{Tr}\,G(I-D_0)=-\mathrm{Tr}\,E/2$ for $\mathrm{Tr}\,G=0$ changes by one. This proves that a defect test cannot replace checking which sign and which low modes were used.

## Implication for a distributed solver

A fixed rational or polynomial in a Hermitian matrix with real coefficients fits the algebra when evaluated exactly. Residual-based early exit, reduced precision, approximate projectors and varying inner tolerances may instead define a different map on every vector. A single Hermitian error matrix is then an additional assumption. A recomputed unpreconditioned residual for the correct mass, before contact subtraction, with a sufficiently accurate independent sign application or an applicable bound, tests reconstruction directly. For topology and axial observables also retain spectral and chirality evidence. A successful inner residual reduction or a fast Dslash run establishes neither.
