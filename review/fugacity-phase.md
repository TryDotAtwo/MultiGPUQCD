# A unit-circle phase that the production angle grid can hide

[Review](README.md) · [Center sectors](center-orbits.md) · [Taylor paths](taylor-paths.md)

For the canonical study, the printed determinant in Eq. (31) here refers to [arXiv v1](https://arxiv.org/abs/2604.14117v1). See the [version comparison](replica-derivatives.md) before using the journal notation.

[The 4HEX canonical calculation, Eqs. (31)–(34)](https://arxiv.org/html/2604.14117v1) uses the eigenvalues of a reduced staggered matrix to obtain real positive weights at imaginary chemical potentials. There is a transcription issue when using the printed formula as an implementation specification. It is present in the [PDF](https://arxiv.org/pdf/2604.14117v1) as well as the HTML. The following check separates the formula, the mesh, and what one can infer about the numerical results.

## Center the Laurent polynomial before rooting

Set $V_s=N_s^3$, $m=3V_s$, $w=e^{i\theta}$. Denote the right side of Eq. (31) by

$$
P(w)=\prod_{j=1}^{2m}\frac{\xi_j-w}{\xi_j-1}.
$$

The determinant ratio is $w^{-m}P(w)$. The prefactor follows directly from [Eq. (3) of the staggered reweighting study](https://arxiv.org/pdf/2003.04355#page=2) with $N_t a\mu=i\theta$. [Giordano et al.](https://arxiv.org/pdf/1911.00043#page=2) also distinguish the fugacity polynomial and its nonzero prefactor. Zeros away from $w=0$ are unaffected by the factor. Values, Fourier labels and derivatives need it.

There is a check using only the pairing stated next to Eq. (31). At $|w|=1$ each reciprocal-conjugate pair contributes

$$
\frac{(\xi-w)(1/\bar\xi-w)}{(\xi-1)(1/\bar\xi-1)}
=w\frac{|\xi-w|^2}{|\xi-1|^2}.
$$

Thus the printed product has phase $w^m$. The centered ratio is $|P(w)|$, or the product of the positive squared moduli over one member per exact pair. These equalities assume nonzero denominators and the stated pairing. For positive masses at imaginary chemical potential take the positive power of the **centered** determinant for each species. Taking a complex principal fractional power of the uncentered polynomial first can introduce branch jumps. At generic real chemical potential $|w|\ne1$ and replacing a determinant by its modulus changes the theory.

## Why the distinction may be invisible in the reported calculation

The paper gives a $33\times64$ mesh on $[0,\pi]\times[0,2\pi)$ and 192 arguments for each of two per-configuration tables. With uniform endpoint conventions as indicated by those ranges,

$$
\varphi_B=\pi j/32,\qquad \varphi_S=2\pi l/64,\qquad
\theta_{ud}=2\pi j/192,\quad \theta_s=2\pi(j-3l)/192.
$$

At $N_s=16$, $m/192=64$. The omitted phase is exactly one at **every** such angle and after either center shift. The conclusion is conditional on this mesh. No conclusion about an error in the calculated observables follows from the printed omission. The authors also report stability under grid refinement without specifying a code path or the refined mesh.

More generally, a full zero-offset grid of $M$ quark angles hides the factor precisely when $M$ divides $m$. An offset $\theta_0$ also requires $m\theta_0$ to be a multiple of $2\pi$. Doubling 192 at the same size still hides the phase, tripling it does not. An off-grid angle $\theta=\pi/m$ gives the opposite sign for the unrooted polynomial, provided the determinant is nonzero. In a derivative with respect to $\log w$ the correction to $\partial\log P/\partial\log w$ is $-m$ even at $w=1$. A normalization check at zero alone has no power to detect the omission.

## What must be accurate in a distributed implementation?

For a fixed unit-circle point sum $2(\log|\xi-w|-\log|\xi-1|)$ over verified pairs, then apply the physical taste exponents. Alternatively sum the log modulus of the ratio over the complete spectrum. The second approach avoids selecting a representative for each numerical pair. It can hide a symmetry violation, so retain information on departures from reciprocity and the residual phase of the centered product where relevant. This algebra says nothing by itself about the stability of the eigenvalues of a nonnormal product.

For one factor $a(\xi)=(\xi-w)/(\xi-1)$ with $|\Delta\xi|\le\epsilon<|\xi-1|$, direct subtraction gives

$$
\left|\frac{a(\xi+\Delta\xi)}{a(\xi)}-1\right|
\le q=\frac{\epsilon |w-1|}{|\xi-w|(|\xi-1|-\epsilon)}.
$$

For $q<1$ the absolute log-modulus error is at most $-\log(1-q)$. Add the bounds with the same multiplicities and exponents as in the representation. A backward error on the matrix alone is not an eigenvalue displacement bound of this kind. Close approaches to the evaluation angle or to 1 and subsequent cancellation of Fourier modes can overwhelm the accuracy of a small matrix residual. This distinguishes the value of a more stable reduction from the value of higher precision only in the final transform.
