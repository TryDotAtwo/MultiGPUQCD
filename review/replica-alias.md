# A fixed Fourier grid and the canonical replica limit do not commute

[Review](README.md) · [Replica derivatives](replica-derivatives.md) · [Center projection](center-orbits.md) · [The reduced phase](fugacity-phase.md)

For the canonical study, the integer total charge convention here refers to [arXiv v1](https://arxiv.org/abs/2604.14117v1). See the [version comparison](replica-derivatives.md) before using the journal notation.

[Adam et al., Eqs. (49)–(54)](https://arxiv.org/html/2604.14117v1) take larger integer charges $N$ at a fixed density $n$ by choosing $\alpha=N/(nV)$. The angle mesh, the number of statistically resolved charges and the precision of cancellation impose separate conditions. The following bounds concern discretizing the Fourier integral. They do not diagnose a bias in the published finite fit range.

## The limit at fixed mesh

Let $R$ be the normalized **ensemble** partition ratio in the baryon angle. Write $C_j$ for the continuous Fourier coefficient of $R^\alpha$, with the convention $e^{-ij\varphi}$. The uniform zero-offset $M$-point rule gives, for absolutely summable Fourier coefficients,

$$
C_N^{[M]}=\sum_{k\in\mathbb Z} C_{N+kM}.
$$

For $R(0)=1$ and $|R(2\pi j/M)|\le r<1$ for all other nodes, direct summation gives

$$
\left|C_N^{[M]}-\frac1M\right|\le \frac{M-1}{M}r^\alpha .
$$

This is uniform in the integer $N$, including $N=\alpha nV$. Thus at fixed $M$ every discrete coefficient tends to $1/M$. The chemical potential estimated as $T\log(C_{N-1}^{[M]}/C_N^{[M]})$ tends to zero even at a nonzero density. Other maxima on the grid can instead leave a pattern of residue classes. Increasing arithmetic precision cannot recover a mode that the sampling rule has already identified with another mode.

For a symmetric nonnegative distribution, $M=2N$ puts the equal coefficient $C_{-N}$ in the very same bin, at least doubling its value for $N>0$ and $C_N>0$. If the coefficients are also nonincreasing in $|j|$ through $N$, any $0<M\le2N$ has a contaminant at least as large. The inequality $M>2N$ by itself gives no upper bound on the rest of the aliases. A half-range calculation with exact charge conjugation must be interpreted using its full periodic grid. The reported 33 baryon nodes including both endpoints correspond to 64 such nodes under uniform reflection. The actual final fits only use small $N$ and the authors report no noticeable change on refinement. The fixed-grid limit above is a constraint on extensions.

## A bound that charges for the observable

Assume now that $R$ is the characteristic function of a symmetric, nonnegative integer charge law $p$, $\alpha$ is an integer, and $C_j$ is its $\alpha$-fold convolution. For any $t>0$ with finite generating function $e^{K(t)}=\sum_j p_j e^{tj}$ define the tilted law

$$
q_j=C_j e^{tj-\alpha K(t)},\qquad B=\sup_j q_j/q_N,\qquad q_N>0.
$$

For $M>2N\ge0$ the aliases at $N+kM$ have ratios at most $B e^{-tkM}$ for $k\ge1$. By reflection those at $N-kM$ have ratios at most $B e^{-t(kM-2N)}$. Summing the two series gives

$$
0\le \frac{C_N^{[M]}-C_N}{C_N}
\le B\,\frac{e^{-tM}+e^{-t(M-2N)}}{1-e^{-tM}} .
$$

If $N$ is a mode of the tilted law then $B=1$. In general tilting to the mean, $K'(t)=N/\alpha$, does not prove this. An aperiodic tilted law with finite, positive variance and a local central limit theorem gives $B\to1$ at its integer mean for fixed tilt as $\alpha$ grows. A finite-sample certificate needs an actual upper bound on $B$. At zero density the mean tilt is zero and this particular geometric estimate at that tilt is unusable.

With $e_j$ the resulting relative upper bounds, the magnitude of the alias error in the backward $\mu_B$ is bounded by $T\max_{j=N-1,N}\log(1+e_j)$ since the two log shifts are nonnegative. The symmetric inverse susceptibility carries a multiplier $VT^3\alpha$ on the log curvature. An admissible mesh for the first observable can be too small for the second. There is no need to choose a universal number of angles or a universal error cutoff.

## Fractional powers and signed coefficients

Pointwise positivity alone does not make $R^\alpha$ a characteristic function for every positive $\alpha$. For example, normalize

$$
R(\varphi)\propto 1+\epsilon\cos\varphi+
\epsilon^4(\cos2\varphi+\cos3\varphi+\cos4\varphi)
$$

to $R(0)=1$. It is positive for sufficiently small positive $\epsilon$, with nonnegative Fourier coefficients. For $\alpha=2/3$ its charge-two coefficient after taking the power is $\alpha(\alpha-1)\epsilon^2/8+O(\epsilon^3)<0$. The corresponding $N/\alpha=3$ is inside the original charge range. This counterexample concerns an abstract distribution. It shows why a real logarithm of a projected coefficient requires a separate check even with noiseless positive input. It makes no sign prediction for a specific QCD ensemble.

A different bound works if the powered function $H=R^\alpha$ extends periodically and analytically through a closed strip $|\operatorname{Im}\varphi|\le a$ with $|H|\le L$ there. A consistent branch is required. Shifting the Fourier contour gives $|C_j|\le L e^{-a|j|}$. For $|N|<M$,

$$
|C_N^{[M]}-C_N|\le L\frac{e^{-a(M-|N|)}+e^{-a(M+|N|)}}{1-e^{-aM}} .
$$

This is absolute. A relative guarantee needs a lower bound on $|C_N|$. A near zero may limit the strip, and $L$ may grow with $\alpha$. A finite table alone provides neither constant. Agreement under one doubling also does not rule out modes at multiples of both meshes. Carry mesh uncertainty separately from Monte Carlo errors, cancellation and extrapolation.
