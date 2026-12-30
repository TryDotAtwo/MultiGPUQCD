# Sharing a noise vector across masses changes the stochastic estimator

[Review](README.md) · [Physical basis and sign](one-end-sign.md) · [Shift selection and measured costs](trace-estimation.md) · [Source and gauge noise](statistics-and-master-fields.md)

**Question.** In a twisted-mass calculation of disconnected hadronic vacuum polarization (HVP), does splitting a light–strange vector loop at more masses reduce noise if neighboring solves share their sources? The answer depends on what is shared. For the explicitly specified estimator below, splitting into independent intervals always reduces or preserves conditional covariance at equal sample count per interval. Sharing one Gaussian vector across all intervals also bounds the covariance by that of the unsplit estimator. Further refinement of a shared partition can **increase** it. These statements extend to an unbiased quadratic correlator in the sense given below. They compare samples, not seconds.

## The empirical question

[Giusti et al., §§5–6](https://arxiv.org/pdf/1903.10447#page=11) analyze split-even estimators with Gaussian noise. [Whyte et al., §§3–4](https://arxiv.org/pdf/2212.04430#page=11) use measured and interpolated shift costs, including displacement and probing choices. [Harris, §3](https://arxiv.org/pdf/2605.00643#page=12) distinguishes suppression of the variance of a difference from savings in the complete trace at a specified variance.

[Alexandrou et al. v2, Table III, (53)–(58) and Fig. 4](https://arxiv.org/pdf/2610.22224v2#page=14) give a distinct physical use case. It is the octet disconnected current of isospin-symmetric QCD with twisted-mass fermions. The spatial vector sum at fixed time is explicit and noise samples the other insertion. The authors use three intermediate masses, $2,3,5$ times the light mass, with equal source **counts** per term. On B64, $m_s/m_\ell=25.4$, the table reports 773 configurations and 100 volume sources. The earlier naive comparison uses about 3,000 effective sources. The paper reports about sevenfold improvement in statistical uncertainty relative to the earlier determination, finds gauge noise dominant with the adopted estimator and explicitly disclaims equal-cost comparison across subdivisions. Equal counts do not specify the joint distribution of source vectors between intervals. The calculations below neither assume nor infer the production seed policy.

## A one-orientation estimator requiring only forward solves

Use the [physical-basis action](one-end-sign.md) at fixed gauge field with $S_m=(m+iH)^{-1}$, $H=H^\dagger$ independent of the positive mass. For a Hermitian insertion $J$ that anticommutes with $\gamma_5$, the real coefficient of the Wilson-sign-averaged imaginary vector-loop difference at $m<n$ is

$$
\ell_{mn}(J)=\operatorname{Im}\operatorname{Tr}J(S_m-S_n)
=(m+n)\operatorname{Im}\operatorname{Tr}(S_n^\dagger J S_m).
$$

Either orientation of the physical identity suffices in expectation. Fix the second form above. With $E\eta\eta^\dagger=I$, compute $x_a=S_a\eta$ and return $(m+n)\operatorname{Im}(x_n^\dagger J x_m)$. All time slices and current components can use the same two solution fields. This is a specified choice, not an assertion that a published implementation uses just one orientation. Replacing the imaginary part of a quadratic form by the corresponding Hermitian matrix gives

$$
\begin{aligned}
K_{mn}(J)&=\frac{m+n}{2i}(S_n^\dagger J S_m-S_m^\dagger J S_n)
=-F_{mn}^\dagger C_J F_{mn},\\
C_J&=(HJ+JH)/2,\qquad F_{mn}=\sqrt{n^2-m^2}\ S_m S_n.
\end{aligned}
$$

To verify the factorization, remove $(S_m S_n)^\dagger$ on the left and $S_m S_n$ on the right inside the difference. The remaining numerator is
$(m-iH)J(n+iH)-(n-iH)J(m+iH)=i(m-n)(HJ+JH)$.
This is a proof device. It does not require applying an extra inverse or constructing $C_J$ on a GPU.

## Two covariance laws

Let $m=m_0<\ldots<m_k=n$. For real eigenvalue $x$ of $H$ set

$$
f_j(x)=\frac{\sqrt{m_{j+1}^2-m_j^2}}{(m_j+ix)(m_{j+1}+ix)},\qquad
w_j(x)=|f_j(x)|^2=\frac{1}{m_j^2+x^2}-\frac{1}{m_{j+1}^2+x^2}.
$$

Write $W(x)=\sum_j w_j(x)$, fixed by the endpoints. Assume standard circular complex Gaussian vector noise, independent replicates and exact solves. For a Hermitian $K$ the fourth-moment identity gives $\operatorname{Var}(\eta^\dagger K\eta)=\operatorname{Tr}K^2$. In the eigenbasis of $H$, each ordered spectral pair $x,y$ contributes $|(C_J)_{xy}|^2$ times the following factor to the variance of one replicate, with degeneracies counted separately.

| Coupling of the interval estimates | Factor |
|---|---|
| Single interval $[m,n]$ | $W(x)W(y)$ |
| Independent Gaussian vector for each interval | $\sum_j w_j(x)w_j(y)$ |
| Same Gaussian vector throughout | $\left|\sum_j f_j(x)^* f_j(y)\right|^2$ |

For independent intervals the lost cross terms are nonnegative under every subdivision. For common noise Cauchy–Schwarz gives the single-interval bound, with equality whenever $x=y$. The derivation applies to **every real linear combination** of the insertions. Hence these are matrix inequalities in the positive semidefinite order on the joint conditional covariance of all time slices and spatial currents, even when they are strongly correlated.

With $k$ intervals one common source allows $k+1$ distinct mass solutions. Independent intervals require $2k$ solution fields per replicate before other reuse. For the four intervals in the cited example the counts would be five versus eight. These are field counts for this estimator. A multishift method, batching or separate preconditioners change the time, memory and collective traffic per field. If consecutive solutions use the same source, they can also be streamed in pairs when the solver and subsequent contractions allow it.

## An exact bound for one shared intermediate mass

Add $u$ with $m<u<n$. Divide the shared factor by $W(x)W(y)$. The two-dimensional Gram determinant gives

$$
R_u(x,y)=1-
 \frac{(u^2-m^2)(n^2-u^2)}{(n+m)^2}
 \frac{(x-y)^2}{(u^2+x^2)(u^2+y^2)} .
$$

Indeed the subtracted numerator before normalization is
$|f_0(x)f_1(y)-f_1(x)f_0(y)|^2$.
The identity
$(u^2+x^2)(u^2+y^2)-u^2(x-y)^2=(u^2+xy)^2$
bounds the last fraction by $1/u^2$. The remaining product divided by $u^2$ equals $m^2+n^2-u^2-m^2n^2/u^2$, maximized at $u^2=mn$. Consequently

$$\frac{4mn}{(m+n)^2}\ \le R_u(x,y)\le 1.$$

The geometric mean maximizes the **largest possible** reduction over spectral pairs. It does not generally minimize a weighted ensemble variance. Equality on the left requires $xy=-mn$ as well as $u^2=mn$. Equal-eigenvalue pairs receive no reduction for any $u$. This already excludes some expensive changes. For independent replicates of a linear loop in a purely source-noise-limited, linear-cost regime, if the time per replicate increases by at least $(m+n)^2/(4mn)$, one common split cannot lower time at fixed variance. Setup, gauge noise and nonlinear fitting need their own accounting.

## A further shared split can increase variance on an SU(3) lattice

Take periodic $1^3\times2$ with temporal links identity. Use constant spatial links with diagonals $(-1,-1,1)$, $(-1,1,-1)$ and $(1,-1,-1)$ in the three directions. These commute, all plaquettes are identity, the symmetric spatial derivatives vanish, and every color has spatial Wilson term four for the standard Wilson coefficient and zero critical shift. Temporal momenta $0,\pi$ have vanishing derivative too. Thus $H$ has blocks $-4r\gamma_5,-6r\gamma_5$. Take $J=(-1)^t\gamma_1$, a real combination of time slices. It connects opposite chiralities and opposite temporal momenta. Every nonzero pair has $xy=-24$ and $x+y\ne0$, so $C_J$ is nonzero on those pairs. This finite-volume construction tests the estimator, without claiming a physical thermal ensemble or an even-odd solver layout.

Choose $u=\sqrt{24},\ m=\epsilon u,\ n=u/\epsilon$ with $0<\epsilon<1$. The two-interval ratio equals $4\epsilon^2/(1+\epsilon^2)^2$ and tends to zero. The single-interval factor tends to $1/(x^2y^2)>0$. Now insert any fixed $0<v<u$ in the first interval once $m<v$. For $A_s=(s-ix)(s+iy)$ the old pair amplitude minus the new pair amplitude is exactly

$$
\frac{u^2-m^2}{A_m A_u}
-\frac{v^2-m^2}{A_m A_v}
-\frac{u^2-v^2}{A_v A_u}
=\frac{i(y-x)(v-m)(u-v)(u-m)}{A_m A_v A_u}.
$$

This follows by collecting constant, linear and quadratic powers of the mass. The right side has a nonzero limit because $xy\ne0$. The total old amplitude tended to zero. The refined amplitude therefore stays away from zero for sufficiently small positive $\epsilon$. Its variance is strictly larger. On the same example the independent-interval variance decreases at the refinement. Neither source policy uniformly dominates the other. If $[H,C_J]=0$ and $C_J\ne0$, common noise preserves the entire variance and independent splitting strictly reduces it. This occurs in the [flat-field example with a uniform spatial vector insertion](one-end-sign.md), since $C_J$ is a scalar in each momentum and color block. Conversely, on the alternating example the independent two-interval variance has a strictly positive limit as $\epsilon\to0$ while the common one tends to zero.

The alternating signal on this field has zero trace, but the inequality persists for nonzero signals. Fix a finite $\epsilon$ giving strict increase. Add a small constant component $c\gamma_1$ to $J$ and multiply the first link in space at both times by $\operatorname{diag}(e^{i\theta},1,e^{-i\theta})$. The first and third colors now have identical nonzero derivative sine $-\sin\theta$ in direction one, the second has zero. The constant component thus gives nonzero trace for small nonzero $c,\theta$, by the spin trace in the [sign calculation](one-end-sign.md), while time translation still kills the alternating mean. Continuity at positive masses preserves the strict inequality. This supplies no estimate for typical spectra.

## From loops to a disconnected product

Let $X_s$ be an independent replicate of the full vector of real loop coefficients, with conditional mean $\mu$ and covariance $C$. For a real symmetric weight $A$ and $N\ge2$, use the distinct-pair estimator

$$
U=\frac{\sum_{s\ne t} X_s^T A X_t}{N(N-1)}
=\frac{(\sum_s X_s)^T A(\sum_s X_s)-\sum_s X_s^T A X_s}{N(N-1)}.
$$

It estimates $\mu^T A\mu$. Squaring the sample mean instead would add $\operatorname{Tr}(AC)/N$. Expand $X_s=\mu+e_s$. Terms linear in the centered noise are uncorrelated with the distinct-pair quadratic terms. In the quadratic variance only identical or reversed pairs survive independence, giving

$$
\operatorname{Var}(U\mid \text{field})=
\frac4N\mu^T A C A\mu+
\frac{2}{N(N-1)}\operatorname{Tr}(A C A C).
$$

No Gaussian fourth-moment assumption is needed for this last identity. Both terms are monotone in positive semidefinite order on $C$, even if $A$ is indefinite. In the second term the directional derivative for $C\mapsto C+tD$ at zero is $2\operatorname{Tr}[(A C A)D]\ge0$ for $D\succeq0$. Thus the unsplit covariance bound also applies to this unbiased product at equal $N$. For a single shared split the linear term retains at least the factor $4mn/(m+n)^2$ and the quadratic term at least its square.

The pair formula permits streaming sufficient sums, but the loops must first refer to the **global** volume. Squaring node-local partial loops and summing drops cross-node pairs. A time or momentum decomposition must retain the matching products too. The subtraction must use the actual replicate labels, including any sharing across masses.

## Selection limits

The Gaussian argument uses unitary invariance. For independent complex unit phases in a fixed coordinate basis the variance instead subtracts the squared diagonal in that basis. Dilution, correlated probes, averaging two orientations with the same noise, biased stopping and changing a noncommuting mass term require a new covariance calculation. The sign relation does not remove those restrictions.

For a target error on a linear combination or quadratic functional, add gauge variance including autocorrelation to the conditional noise contribution with the actual number of fields and sources. Compare the minimum feasible **whole** time for the joint choice of masses, coupling, dilution, solver and layout. Include multishift eligibility, shift-dependent convergence, retained vectors, source construction, pair formation, reductions and correction work. The spectral bound can eliminate an unaffordable trial, but a small conditional variance alone cannot establish a gain. If the available measurements already put the target below the gauge floor, no source policy on the fixed fields can attain it. If they place the choice near a crossover, the useful observation is the paired change in target uncertainty and time over the remaining fields, including the option of doing no new selection.
