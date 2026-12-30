# Which derivative reaches the Grid momentum update?

[Review](README.md) · [HMC force contractions](hasenbusch-force.md) · [The gauge kinetic equation](fourier-kinetic.md)

This is a static analysis of the public **rmhmc_merge2** development revision linked below. [Jung and Christ, p. 8](https://arxiv.org/pdf/2401.13226#page=8) acknowledge an integrator error and say that a corrected subset did not change their qualitative result. Their paper names Grid and CPS but does not identify this revision or this particular defect. No historical or current production binary is inferred from this example.

## Reaching the contraction

The [Möbius driver](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L32-L40) sets DO_IMPLICIT, [selects ImplicitMinimumNorm2](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L200-L209), places the [gauge force on the inner level](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L551-L570), and [passes a rational adjoint-Laplacian metric to the runner](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L601-L631). The [inner step](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/hmc/integrators/Integrator_algorithm.h#L408-L436) calls [the implicit momentum update](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/hmc/integrators/Integrator.h#L255-L303). The [generalized momentum's DerivativeU](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/Metric.h#L188-L197) calls MinvDeriv followed by a common negative [algebra projection](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/action/gauge/GaugeImplTypes.h#L129-L133).

[MinvDeriv](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L315-L319) requests the equal-input case of MDerivInt with Gparam. The energy uses [Minv](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L388-L393), which applies the same rational function **twice**. For one direction write $L=-\Delta_{\rm adj}/16$ in four dimensions, $A_i=a_{0i}+a_{1i}L$, $B_i=b_{0i}+b_{1i}L+b_2L^2$ and

$$
 f(L)=cI+\sum_i A_i B_i^{-1},\qquad
 G=f(L)p,\quad u_i=B_i^{-1}p,\quad w_i=B_i^{-1}G .
$$

See the [polynomial operator](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/algorithms/LinearOperator.h#L464-L491), [square-root application](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L323-L365), [kinetic sum](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/Metric.h#L141-L157) and [sign in the Hamiltonian](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/hmc/integrators/Integrator.h#L601-L610). Up to fixed trace and momentum conventions the scalar differentiated is $\langle p,f(L)^2p\rangle$.

## Scratch versus sum

[The active branch](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L264-L294) zeros DerLink and adds eight weighted contributions for each rational term. The [helper](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L148-L164) **overwrites** tempDerLink for every direction on each call. The final PokeIndex at line 290 reads tempDerLink, bypassing DerLink. Thus the contribution added to the result is just the last **unweighted** contraction of $A_i u_i$ and $w_i$. The disabled branch above it shows the weighted sum in a different representation.

For a common eigenvector of $L$ with eigenvalue $l$, denote the projected elementary contraction on $(p,p)$ by $J$. All response fields are then scalar multiples of $p$. In units of $J$, with [the source coefficient $1/2$](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacianRat.h#L166-L177), the weighted sum is

$$
 C_{\rm sum}=2 f(l)\sum_i
 \left[\frac{a_{1i}}{B_i(l)}
 -\frac{A_i(l)(b_{1i}+2b_2l)}{B_i(l)^2}\right]
 = (f^2)'(l).
$$

The buffer actually emitted gives

$$
 C_{\rm last}=f(l)\sum_i \frac{A_i(l)}{B_i(l)^2}.
$$

Neither an implementation-specific trace normalization nor the subsequent common minus sign turns one into the other.

## A nonzero SU(3) witness using the driver's own coefficients

Set all links to identity on a periodic four-dimensional lattice with first extent divisible by four. Use just one momentum direction with component field

$$
 p(n)=i\sigma_1\cos(\pi n_1/2)+i\sigma_2\sin(\pi n_1/2)
$$

embedded in the upper $2\times2$ block of SU(3). The [forward and backward links](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L100-L108), [leg product](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L222-L230), [local stencil](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L299-L336) and [remote completion](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/Grid/qcd/utils/CovariantLaplacian.h#L363-L403) give $\Delta_{\rm adj}p=-2p$. At $n_1=0$, twice the forward product in the first direction is $2(i\sigma_2)(i\sigma_1)=2i\sigma_3$. It is traceless and anti-Hermitian, so $J\ne0$ even after projection. No cancellation among momentum directions occurs.

With $x=16l=2$ and [the parameters including their rescaling](https://github.com/paboyle/Grid/blob/cfa0576ffd154b07f02df0cd9a9e32411c2de0fa/HMC/Mobius2p1p1fEOFA_4Gev.cc#L570-L599),

$$
 f(l)=1+500\big[(x+0.5)^{-2}-(x+0.6)^{-2}\big]>0.
$$

Consequently $C_{\rm sum}=-64\cdot500 f(l)[(x+0.5)^{-3}-(x+0.6)^{-3}]<0$, whereas $C_{\rm last}=500 f(l)[(x+0.5)^{-4}-(x+0.6)^{-4}]>0$. This is a sign disagreement at the rational function level, with exact solves. Tightening CG does not remove it.

The immediate source correction would be to pack the accumulated DerLink. The [algebraic contraction reduction](metric-contraction.md) provides an independent expression for the equal-input case. This finding identifies a derivative mismatch. A mismatched guiding force alone does not decide whether a full proposal preserves volume, is reversible, or samples a given law after acceptance. Those requirements, the treatment of the group exponential and the implicit stopping rules must be checked separately.
