# What survives link compression in complex Langevin?

[Review](README.md) · [Complex dynamics](complex-langevin.md) · [Machine evidence](langevin-machines.md) · [Accuracy and bit counts](gauge-bits.md)

## A different group and a different inverse

[Clark et al., Appendix](https://arxiv.org/pdf/0911.3191#page=26) reconstruct an SU(3) third row by conjugating the cross product of the first two, and discuss stability of an eight-real representation. [Sexty, Eqs. 3 and 10–13](https://arxiv.org/pdf/1307.7748#page=2) evolves complexified links with a backward **inverse**. On $\mathrm{SL}(3,\mathbb C)$ that inverse is generally different from the adjoint. For $U=\operatorname{diag}(t,1,t^{-1})$ with real positive $t\ne1$, the first diagonal entries of the two backward matrices are $1/t$ and $t$. In addition, adding an arbitrary complex combination of the first two rows to the third leaves the determinant unchanged. Even two **exact** rows therefore fail to determine a general complexified link. Reunitarizing after receipt changes the stochastic dynamics.

The [one-link reduction in 0+1 dimensional QCD](https://arxiv.org/pdf/1701.08959#page=3) exploits the special gauge-invariant integration problem. It does not supply coordinates for independent links in a four-dimensional hopping operator. The [P100 offload report, slide 25](https://hpc-phys.kek.jp/workshop/workshop180822/matsufuru_180822.pdf#page=25) quotes solver throughput without specifying link storage. I found no measurement of the determinant chart below in those sources or a matching published distributed implementation in the code surveyed. This is a limit on the evidence for a performance claim.

## A determinant chart and its sensitivity

For a single exact link, $9$ complex entries subject to $\det U=1$ have real dimension $16$. The determinant differential is nonzero on this group. By invariance of domain a continuous, one-to-one encoding on an open chart needs at least 16 real coordinates. This statement assumes independent raw links and continuous local coordinates. It gives no bound on the bytes needed for approximate observables or a particular face operator.

Choose an entry $x=U_{ij}$ whose cofactor has maximum absolute value. With the other entries held fixed write

$$\det U=a x+b,\qquad a=C_{ij},\qquad b=\det(U\text{ with }U_{ij}=0).$$

Transmit the other eight complex entries and the position. Recover $x=(1-b)/a$. Since the cofactor matrix $C=U^{-T}$ has determinant one, Hadamard's inequality gives $1\le(\sqrt3\max_{ij}|C_{ij}|)^3$. Thus $|a|\ge1/\sqrt3$ in exact arithmetic. When choosing the omission for all nine positions, four bits suffice for a fixed-length index. The cofactor maximum also controls the initial derivative along the constraint,

$$dx=-\sum_{(k,l)\ne(i,j)} \frac{C_{kl}}{C_{ij}}\,dU_{kl},\qquad
|dx|\le\sqrt 8\,\|dU_{\rm sent}\|_F.$$

This local absolute sensitivity does not bound relative error at a tiny missing entry or cancellation in evaluating determinants. If the original represented determinant equals $1+\Delta$, and $a,b$ change by $\delta a,\delta b$, then the receiver reconstructing to determinant one has

$$|\widetilde x-x|\le
\frac{|\Delta|+|\delta b|+|x|\,|\delta a|}{|a|-|\delta a|},
\qquad |\delta a|<|a|,$$

before final division rounding. Consequently even a numerically safe pivot can change the represented source matrix. If the contract requires exact replay of all nine floating entries, the missing value is not generally recoverable. Full storage is the baseline and fallback. A format change also needs a consistent rule for what the local owner uses.

## Why link error can affect adaptive time

For any invertible $U$ and $\widetilde U=U+E$ with $\|U^{-1}E\|<1$,

$$\|\widetilde U^{-1}-U^{-1}\|
\le\frac{\|U^{-1}\|^2\|E\|}{1-\|U^{-1}E\|}.$$

The per-link determinant does not bound either inverse norm. For a **fixed** Dirac matrix $M$ and noise draw $\eta$ in Sexty's estimator, write $r=\eta-M^\dagger\widetilde\psi$. The error in the fermionic bilinear, before its flavor factor, is exactly

$$\widetilde\psi^\dagger(D_a M)\eta-\eta^\dagger M^{-1}(D_a M)\eta
=-r^\dagger M^{-1}(D_a M)\eta.$$

Its magnitude is at most $\|r\|_2\|(D_a M)\eta\|_2/\sigma_{\min}(M)$. This residual controls the solve with the matrix actually used. A different link representation can also change $M$ and its derivative. The resolvent identity and a separate derivative difference are needed for that error. For a nonnormal matrix the smallest eigenvalue modulus need not control $\sigma_{\min}$. The upper triangular matrix with diagonal entries one and off-diagonal entry $t$ already shows this as $|t|$ grows.

A drift maximum can move to another link after a perturbation. The absolute change of a maximum is nevertheless bounded by the largest absolute change in the quantities being maximized. Carry that bound through the actual step rule. Near a branch boundary there may be no guarantee of an identical adaptive trajectory. This is separate from the physical validity checks on the drift distribution and measured observables.

## Potential gain

The raw best-case saving is two reals from 18 per independently sent link, before the index, padding, fallback, packing and extra arithmetic. If the only affected critical-path cost is proportional to those link bytes and has measured fraction $f$ of total time, an optimistic speedup bound under that model is $1/(1-f/9)$. A field that moves from out-of-core to resident can break that model. If the dominant transfers are spinors or reductions and the field already fits, this chart has little support as a first optimization. The representation decision depends on live memory, access to the inverse, and the numerical contract along with payload.
