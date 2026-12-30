# A Coulomb stopping metric under a global color rotation

[Review](README.md) · [Gauge fixing and open lines](fix-cutoff.md) · [Numerical contracts](precision-and-reductions.md)

**In the linked SU(3) path of GLU, a constant change of color basis can multiply the reported squared gradient by seven.** This comparison concerns exactly the same gauge quality as measured by the invariant matrix norm, with or without a color-independent Fourier multiplier. It does not identify the revision used by any particular physics calculation.

## From a paper tolerance to the implementation

[Hudspith, Algorithms 2–3, Fig. 1 and Table I](https://arxiv.org/pdf/1405.5812#page=4) compares Fourier accelerated steepest descent (FASD) with Fourier accelerated nonlinear conjugate gradients (FACG). These trials use 25 random transformations of one thermalized configuration at each volume, Iwasaki domain-wall ensembles at $a^{-1}\simeq1.75$ GeV, double precision on four eight-core Opteron 6128 processors and a reported $\Theta<10^{-14}$. At $48^3\times96$ the Landau times are 12995(857) and 6292(404) seconds respectively, and the Coulomb times 10882(180) and 2629(39). This is time to a condition, not a GPU throughput comparison or 25 independent draws from the gauge distribution. The paper distinguishes changing the search direction by nonlinear CG from using CG in place of an FFT to invert a Laplacian.

A later [proton PDF calculation, §III A and Eq. 17](https://arxiv.org/pdf/2611.12730#page=5) names GLU, a $10^{-14}$ tolerance and the first converged Coulomb copy. [Its Ref. 97](https://arxiv.org/pdf/2611.12730#page=21) points back to Hudspith. The following is a separate code reading, pinned at c159bbf.

* [Initialization](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/Coulomb.c#L48-L82) chooses the spatial transforms and one of two update routines. [The derivative](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L92-L152) forms incoming minus outgoing Hermitian projections of transformed spatial links. [The SU(3) projection](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Matrix_Ops/exactQ.c#L399-L428) gives real diagonal entries in positions 0 and 3, with the third fixed by tracelessness.
* With FFTW, [the acceleration](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L70-L86) and [plans](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Geometry/plan_ffts.c#L145-L151) transform each component, multiply and return to the input array. The multiplier uses [the spatial normalization](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Headers/GLU_definitions.h#L417-L433) and [the lattice momentum](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Geometry/geometry.c#L170-L185), with a special zero-denominator branch. In exact arithmetic the derivative's zero mode cancels by periodicity. Without FFTW this operation is skipped. In either case the two packed real diagonal components undergo the same real linear map.
* [The initial sum](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L165-L200) and [the subsequent Polak–Ribière sum](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L211-L257) use the packed components. [FACG](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L305-L378) computes the scalar before the next gauge update and checks it after the update. It also uses these sums to construct the next direction. [FASD](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L398-L428) has a separate loop. [The outer control](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L478-L526) can continue at the iteration cap, check the solution and restart with a randomized transformation. [A build option](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/CFACG.c#L574-L601) changes boundary-slice tolerances.

## The comparison in the actual coordinates

Write $a,b,-a-b$ for the diagonal of the traceless Hermitian derivative after any acceleration and $h$ for the sum of squared magnitudes of its three upper off-diagonal entries. The four complex FFT fields suffice to carry all eight real coordinates. In particular the first stores $z_0=ia-b$. At each spatial site the code contributes

$$
q_{\rm code}=2\big(|z_0|^2+\Re z_0\Im z_0+h\big)=2(a^2+b^2-ab+h).
$$

For the same matrix the Frobenius norm squared is

$$
q_{\rm inv}=a^2+b^2+(a+b)^2+2h=2(a^2+b^2+ab+h).
$$

Both are positive definite and both are divided after summation by $3V_s$ for a comparison on one spatial slice. In these packed coordinates the invariant metric requires **subtracting** the real-imaginary cross term. The associated bilinear form in the conjugate-direction numerator would need the same convention. Changing only the final printed scalar would leave the search path untouched.

The sharp pointwise inequalities are

$$
\tfrac13 q_{\rm inv}\le q_{\rm code}\le3 q_{\rm inv}.
$$

They follow from $2|ab|\le a^2+b^2$ and are attained with vanishing off-diagonals at $a=b$ and $a=-b$, respectively. They also apply to the summed metric. They compare the same processed field, so there is no universal factor of three connecting these values to a norm **before** Fourier acceleration.

### A physically attainable pair

Take the diagonal spatial links in [the open-line example](fix-cutoff.md) with a nonzero first spatial harmonic, on any compatible periodic grid. No small-frequency deletion is required here. The projected derivative is a nonzero scalar function times $\operatorname{diag}(1,1,-2)$. A spatially constant SU(3) change of basis exchanging colors two and three changes this to $\operatorname{diag}(1,-2,1)$. A diagonal sign makes the permutation matrix have determinant one without changing its conjugation on these links.

For a scalar value $u$, the two invariant squared norms are both $6u^2$. The code gives $2u^2$ and $14u^2$. The ratio seven survives the spatial sum. The gauge functional and its stationary condition are unchanged under this conjugation. By scaling the harmonic continuously one can place any sufficiently small positive threshold strictly between the two computed values. This proves a difference of stopping **predicates on the two states**. It does not prove a particular difference in completed iteration counts or matrix elements, which also depend on the trajectory of the optimizer.

## A second revision boundary

[The paper's line-search discussion](https://arxiv.org/pdf/1405.5812#page=3) describes spline interpolation. The pinned [interpolator](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/line_search.c#L29-L56) instead uses the stationary point of the quadratic through three values, with guards and a fallback. [The Coulomb step](https://github.com/RJHudspith/GLU/blob/c159bbfd92f1d7f42e0c70b3c283b98ace43d12d/src/Gfix/line_search.c#L118-L136) supplies 0, 0.17 and 0.34. The stationary point of a concave quadratic would be a maximum. The displayed expression does not compare the curvature and endpoints in that case. This is another reason to retain an implementation identity and the actual norm on the final field when transferring a tolerance or timing. No assertion about the published run follows from a later snapshot.
