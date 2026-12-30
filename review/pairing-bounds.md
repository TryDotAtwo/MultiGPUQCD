# Certifying the critical coupling without a measured spectral gap

[Review](README.md) · [Gap matrix](pairing-kernel.md) · [Sector proof](pairing-positive.md) · [Multiplicity and convergence](pairing-periphery.md) · [Fourier product](pairing-fft.md)

The observable here is the **leading critical inverse coupling** of the one-gluon finite-box calculation in [Yokota et al., §2](https://arxiv.org/pdf/2302.11273v2#page=7). Neither an eigenpair residual nor apparent stability of two power iterates by itself locates the largest physical eigenvalue of an arbitrary nonnormal matrix. For the positive map under the stated assumptions one can enclose that value using the same product already required by the iteration.

## An interval from any strictly positive trial field

Choose $H(p)\succ0$ at every reduced momentum, for example the identity field. Put $W=\mathcal M H$. Define over all representatives

$$\ell=\min_p\lambda_{\min}\!\left(H(p)^{-1/2} W(p) H(p)^{-1/2}\right),\qquad
u=\max_p\lambda_{\max}\!\left(H(p)^{-1/2} W(p) H(p)^{-1/2}\right).$$

Then $\ell H\preceq W\preceq uH$ with $\ell\ge0$. Iterating the order bounds gives $\ell^n H\preceq\mathcal M^n H\preceq u^n H$. The lower bound follows by taking growth rates. The upper bound holds for the whole map since any Hermitian field lies between two multiples of $H$, and complex fields split into two Hermitian ones. By the [leading-sector result](pairing-positive.md),

$$\boxed{\ell\le\beta_c=\rho(\mathcal M)\le u.}$$

This is the finite positive-map form of a [Collatz–Wielandt bound](https://arxiv.org/pdf/1710.07402#page=1). For $b=0$ evaluate the generalized Hermitian eigenvalues of $(W,H)$ in the four-dimensional spin representation. Both the algebra and its inverse representation preserve positive order. No assembly of the full pair matrix or estimate of the next level is necessary.

A positive iterate $W$ is again strictly positive here because every output has an invertible contribution. The same inequalities applied once more give $\ell W\preceq\mathcal M W\preceq uW$. Thus exact bounds from successive positive power iterates, with any positive global renormalization, are nested. [The simple leading mode within the sector](pairing-periphery.md) and its strictly positive limit imply convergence of their endpoints. With a distributed momentum field, local extrema and a global min and max suffice. One collective can carry both by negating the minimum in a max reduction, and can include a normalization maximum. Include the small matrix work and any extra synchronization in the cost.

## What the interval decides

* For classification at a supplied $\beta$, disjointness from the requested region can settle the ordering before an eigenvector is accurate. If a transition bracket or a comparison between two boxes is needed, use **both** endpoints for each box. Overlap leaves the ranking unresolved.
* For an absolute error target on $\beta_c$, the midpoint has error at most $(u-\ell)/2$. For positive $\ell$, the harmonic mean $2\ell u/(\ell+u)$ minimizes worst-case absolute relative error with the true value in the denominator. Equating endpoint relative errors gives $(u-\ell)/(u+\ell)$. Carry inverse-coupling endpoints through any monotone conversion in the correct order.
* The interval alone gives no bound on condensate orientation, a second level, discretization error or the adequacy of the weak-coupling model. Those questions require their own evidence.

## Arithmetic error enters the enclosure

Treat the represented trial $H$ as the exact chosen input after enforcing the required Hermitian and lift symmetries. Suppose there is a certified bound $\|\widetilde W(p)-W(p)\|_2\le e_p$ and a strictly positive verified lower bound $h_p$ on $\lambda_{\min}(H(p))$. Taking the Hermitian part of the computed output does not increase this error. Pad the local lower and upper generalized eigenvalues by $e_p/h_p$ outwards, in addition to errors from the small generalized eigenvalue calculation itself. This follows by a Rayleigh quotient for each vector. Clamp the final lower bound to zero if needed.

An equivalent direct certificate checks $\widetilde W(p)-\ell H(p)\succeq e_p I$ and $u H(p)-\widetilde W(p)\succeq e_p I$ with enclosed arithmetic. This avoids explicitly inverting a nearly singular $H$. A singular trial does not support the general upper argument. One may choose a positive shift of the trial field to recover definiteness, recomputing its image by linearity. Shifting the operator would change the target. If the errors in propagators, coefficients, FFT, reductions or the local checks are unbounded, report a numerical interval estimate. A small change on repeating the calculation in another precision supplies no rigorous bound by itself.

## A scalar reduction at zero chemical potential

For $\mu=0$ the free denominator $D(q)=m^2+\sum_\nu\sin^2 q_\nu$ is positive and $R(q)R(q)^\dagger=I/D(q)$. The identity times a scalar field is closed under the iteration. On reduced momenta define

$$C_{pq}=\frac{N_c+1}{V}\sum_a G(q-p+\pi a)
 \sum_\nu\cos^2\!\left(\frac{p_\nu+q_\nu+\pi a_\nu}{2}\right).$$

$C$ is real symmetric entrywise nonnegative by periodicity and reflection of $G$. The scalar action is $C D^{-1}$, similar to $D^{-1/2} C D^{-1/2}$ with $D$ interpreted as a diagonal matrix. Every $C_{pq}$ is positive by the available aliases. Its leading scalar vector is strictly positive, hence gives equal lower and upper bounds for the **full** operator. An identity trial already gives the extremes of the row sums of $C D^{-1}$. At real nonzero chemical potential the factor $R R^\dagger$ generally has additional matrix components and this scalar closure is lost. The matrix interval above continues to apply.
