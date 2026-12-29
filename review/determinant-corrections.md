# Three low-mode corrections with different targets

[Review index](README.md) · [Weight concentration](reweight-counts.md) · [Fifth dimension](fifth-dimension.md) · [Block solves](krylov-and-eigenvectors.md) · [Measuring more or less accurately](corrected-measurements.md)

A finite-rank **change of matrix**, a product over the bottom of two **Dirac spectra**, and noise reduction in a **stochastic determinant** are distinct. The first can be exact for the specified finite-spacing theory. The second can alter that theory. The third needs an integral with the right mean and finite sampling error. All can use distributed eigensolvers.

## Read the control experiments together

* [Ishikawa, Lattice 2013, §3 and Fig. 4](https://arxiv.org/pdf/1310.8022#page=5) used ten quenched DBW2 $8^3\times32$ fields at $\beta=0.87$, $m_f=0.02,M=1.8$. A ladder from $N_5=12$ to 32 in increments of two gives a mild last adjacent step. The final change from 32 to the reference operator still fluctuates strongly, especially on fields with small kernel eigenvalues. The example plot has two noise samples per field before averaging. A smooth truncation ladder need not control its endpoint.
* [Fukaya et al., Lattice 2013, Eqs. 2.12–2.13, §3 and ref. 12](https://arxiv.org/pdf/1311.4646#page=4) explicitly distinguish using the same or a different high-mode approximation. Their preliminary IroIro++ study used $16^3\times32$, stout links, $\beta=4.17$, $L_s=12$, $m_{ud}\sim0.7m_s$, and 60–300 Gaussian noises. The strange sea was present but its determinant change was omitted. They compared 100 low Dirac eigenvalues per operator with the total ratio. About 30% of their sample had $R<0.1$ or $R>4$, small weights associated with infrared mismatch and large ones with the remaining modes. Changing the valence high-mode approximation had a reported effect of only about 1%. A finite-rank perturbation of a matrix can move **all** its eigenvalues.
* [Tomiya et al., §II C and Eq. 17](https://arxiv.org/pdf/1612.01908#page=13) report difficulties on coarser, larger $32^3\times8$ fields. They used a ratio of products of 40 squared eigenvalues of the respective Hermitian Dirac operators, ten at one parameter point. They motivate a common continuum limit and compare spectra against full reweighting at smaller $16^3\times8$. This does not establish equality on the larger fields at fixed spacing. Small plaquette changes do not bound the axial signal. The footnote on p. 12 puts a typical overlap eigensystem at 10–30 HMC trajectories and the kernel calculation roughly ten times cheaper, explicitly dependent on temperature and count.
* [The subsequent two-flavour calculation](https://arxiv.org/pdf/2011.01499#page=5) takes a common finite polar approximation outside a kernel subspace. The distinction persists even with an exact inner solver. The later work's stored Dirac eigenmode count is not the rank to use for pricing the following algorithm.

## The exact finite change

Work in lattice units with $0<m\le1$ and $H=\gamma_5D$. For the convention of [Tomiya et al., Eqs. 3–5 and 9](https://arxiv.org/pdf/1612.01908#page=7) write

$$H_0=a\gamma_5+b\,s(K),\qquad
a=(1+m)/2,\quad b=(1-m)/2.$$

Let $V$ contain orthonormal eigenvectors of the **kernel** $K$ on which the sign approximation is replaced. Use a defined sign prescription, including at any crossing. If nothing else changes, $H_1=H_0+VCV^\dagger$ with $C_{jj}=b[\operatorname{sign}(\lambda_j)-s(\lambda_j)]$. For nonsingular operators, Sylvester's determinant identity gives

$$
\frac{\det D_1}{\det D_0}=\det F,\qquad
F=I_r+V^\dagger H_0^{-1}V C .
$$

A two-degenerate-flavour weight uses the squared ratio. A heavy counterfactor uses the inverse change at its **own** mass and normalization. If the high-mode approximation, kernel, smearing or mass also changes, factor those differences separately or keep the full ratio. The formula evaluates the determinant for a specified projector. It cannot certify that an incomplete Ritz set contains every required mode.

This is established algorithmic territory. [Cundy et al., Eqs. 25–27](https://arxiv.org/pdf/0803.0294#page=11) give the small determinant in a dynamical overlap factorization. [Cundy and Lee, Eqs. 15–18](https://arxiv.org/pdf/1110.1948#page=15) explain why they changed the approximation in dynamics following force fluctuations. A discontinuity-crossing algorithm and an offline measurement have different costs and stability requirements. [Hasenfratz, Hoffmann and Schaefer, §II](https://arxiv.org/pdf/0805.2369#page=4) present mass interpolation, low-mode separation and stochastic residual factors for another change of measure.

## A residual bound from the actual block solves

The following derivation supplies a possible numerical contract. Suppose $X$ approximates $H_0^{-1}V$ and $R=V-H_0X$ is its **true** residual. Form $\widehat F=I+V^\dagger X C$. There is a cancellation that avoids multiplying separate worst-case bounds on the base inverse and the little matrix inverse:

$$
F V^\dagger H_1^{-1}=V^\dagger H_0^{-1},\qquad
F^{-1}\widehat F=I-V^\dagger H_1^{-1}R C .
$$

Indeed, expand the first left-hand side and use $VCV^\dagger=H_1-H_0$. The second identity follows by subtracting $F$ from $\widehat F$. For the even-length polar approximation with real kernel spectrum, $|s(\lambda)|\le1$ by its two nonnegative powers, and the replacement also has modulus at most one. Hence $\sigma_{\min}(H_1)\ge a-b=m$ by the reverse triangle inequality. For other approximations use a justified positive bound $\mu\le\sigma_{\min}(H_1)$ or do not use this certificate.

Put $x_j=|C_{jj}|\|R_j\|_2/\mu$, $\eta=(\sum_j x_j^2)^{1/2}$ and $\nu=\sum_j x_j$. The error $E=V^\dagger H_1^{-1}RC$ has operator norm bounded by $\eta$ via Frobenius norm and nuclear norm bounded by $\nu$ via its columns. When $\eta<1$,

$$
\left|\log|\det\widehat F|-\log|\det F|\right|
\le \nu\,\frac{-\log(1-\eta)}{\eta}.
$$

Use the limiting multiplier one at zero. This follows by expanding $\mathrm{tr}\log(I-E)$ and bounding $|\mathrm{tr}(E^q)|\le\nu\eta^{q-1}$. The condition on $\eta$ is sufficient for that series. A failed bound is inconclusive. For a squared weight double the bound, and add absolute log-error bounds over factors. At small mass this can be conservative.

In particular, a column for which $X_j=0$ is priced with $\|R_j\|=1$. A decision to leave a column unresolved can therefore be checked **within a specified numerical error budget**. It is not a blanket license to truncate the determinant. Roundoff in projection, determinant evaluation, inexact eigenvectors, misspecified subspaces and other physics errors require separate accounting. With computed residuals one needs reliable upper enclosures to call the result a certificate.

### Propagate the bound to the quantity being reported

If positive weights are independently enclosed by $l_i\le R_i\le u_i$ with $\sum l_i>0$ (here $R_i$ denotes a scalar weight), the largest possible normalized average of fixed real $O_i$ is the unique zero of

$$
\sum_i [u_i\max(O_i-z,0)+l_i\min(O_i-z,0)]=0 .
$$

For any trial $z$ this expression maximizes $\sum_i R_i(O_i-z)$ term by term. It decreases strictly, and sorting $O_i$ gives its pieces. Exchange the endpoints for the lower extreme. The interval is sharp given only the box and remains conservative if the errors are correlated. For a log-error bound $e_i$, take endpoints $\widehat R_i\exp(\pm e_i)$. A common multiplicative normalization cancels exactly. This controls **numerical** variation on the retained fields, with no claim about gauge sampling or stochastic bias. If the allowed numerical interval is already met, more accuracy in these solves has no decision value for that requirement. Otherwise, uncertainty in a field near the current mean can have far less impact than a smaller weight uncertainty in the tail.

## Noise representation and a reproducibility question

For standard complex Gaussian $\xi$ with density proportional to $\exp(-\xi^\dagger\xi)$, the inverse determinant of a positive Hermitian $A$ is the mean of $w=\exp[-\xi^\dagger(A-I)\xi]$. A two-flavour example for the light ratio above is $A=H_1^{-1}H_0^2 H_1^{-1}$. The order gives a positive congruence. One needs $2A-I>0$ for finite second moment. If that holds,

$$
\frac{\mathrm{Var}(w)}{(Ew)^2}=\frac{\det(A)^2}{\det(2A-I)}-1 .
$$

Gaussian integration gives both formulas. [Finkenrath, Knechtli and Leder, Eqs. 7–11 and App. A](https://arxiv.org/pdf/1306.3962#page=3) handle the more general complex case. It is the Hermitian part that controls absolute convergence. A product of noncommuting positive matrices can have positive eigenvalues and still fail this test.

[The arXiv v3 source rendering of Eqs. 13–14](https://arxiv.org/html/1612.01908v3) ([PDF p. 13](https://arxiv.org/pdf/1612.01908#page=13)) shows a heavy mass $1/(4a)$ in the ratio and accompanying discussion but $1/(2a)$ in the noise formula. It also displays the quadratic forms without the identity subtraction in [the cited stochastic prescription, Eqs. 5–9](https://arxiv.org/pdf/0805.2369#page=3). With standard Gaussian noise, literal evaluation of $\exp(-\xi^\dagger A\xi)$ gives $1/\det(I+A)$ when convergent. For a scalar $A=x>0$ this is $1/(1+x)$ instead of $1/x$. Their ratio varies with $x$, so a common normalization in a weighted average cannot generally cure the difference. The finite-spacing mass, noise measure and implemented multiplication order need an independent implementation record before reproducing the weight. This observation concerns the displayed expressions only.

## Which calculation belongs on which ranks?

For a fixed distributed gauge field, use $r$ base right-hand sides per distinct mass for the exact correction. A block of $p$ columns can share gauge loads and halo work. With $V$ resident and site-decomposed, the contraction for a panel $V^\dagger X_{:,\mathrm{panel}}$ produces $r p$ complex numbers per local partial result. A fused reduction per panel gives $r^2$ complex contributions per rank over all panels before collective algorithm factors. Hermiticity permits one triangle for exact solves. Keep discrepancies visible if using it to assess numerical quality. Dense factorization takes $O(r^3)$ operations and $O(r^2)$ space. The large memory terms include $V$, all live block Krylov vectors, hierarchy data and exchange buffers. Streaming $V$ adds reads. Dividing columns among subcommunicators generally needs replicated fields or additional transfers.

By contrast, a noisy path can distribute independent factors, noise samples and fields, and can reduce the stochastic part of the variance without changing the physical spread of exact weights. Compare **total** cost to the specified error for the remaining fields, including mode finding and reuse, setup, solves, transfers, projected matrices, noise and the gauge variance floor. If exact weights themselves have inadequate support, faster noise generation cannot solve that problem. No measured crossover in distributed time between these alternatives for the cited fields was found here.
