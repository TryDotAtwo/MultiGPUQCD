# A nonzero gauge mode removed by a Fourier cutoff

[Review](README.md) · [Which observable?](physics.md) · [Numerical tolerances](precision-and-reductions.md)

**For the pinned QUDA Fourier gauge fixer, a nonstationary pure SU(3) gauge field can give an identity update in exact arithmetic.** The functional change vanishes. The divergence can be small and positive while the mean real trace of a long open line differs from the identity representative by at least $5/12$. This is a source-derived example, not a report of a failed ensemble calculation.

## Which modes does the code act on?

The [entry point](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L365-L396) handles Landau and Coulomb fixing on an unpartitioned field. The [quality kernel](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L191-L232) sums incoming minus outgoing links in the selected directions, subtracts the adjoint and [removes the trace](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/quda_matrix.h#L805-L822). Call the result $\Delta(x)$. The [reported norm](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L65-L72) is $\theta=(3V)^{-1}\sum_x\|\Delta(x)\|_F^2$.

The [two pairs of transforms](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L201-L264) and [CUDA plans](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/targets/cuda/FFT_Plans.h#L114-L127) cover four dimensions. The [momentum multiplier](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L114-L145) uses

$$
s(k)=\sum_{\nu=1}^4\sin^2(\pi k_\nu/N_\nu),\qquad
M(k)=\begin{cases}4/(Vs(k))&s(k)>10^{-5},\\0&\text{otherwise}.\end{cases}
$$

The volume compensates for the unnormalized inverse transform. The inequality deletes more than the zero mode as soon as an axis length reaches $\lceil\pi/\arcsin\sqrt{10^{-5}}\rceil=994$ in exact arithmetic. For $N=1024$, $\sin^2(\pi/N)\simeq9.41\times10^{-6}$. A long axis does not require a large four-dimensional volume. Take $1024\times4^3$ with the long axis spatial. The code's rejection of a partitioned communicator is respected.

## A family with no other divergence frequencies

Let $N$ be a multiple of eight at least 1024. On a periodic lattice take $H=\operatorname{diag}(1,1,-2)$, $U_x(j)=\exp(iH\phi_j)$ and all other links identity. Dependence is only on the long coordinate $j$. Define

$$
f(v)=(\sin v+\sin 2v)/3,\qquad
f(\phi_j)=c\sin(2\pi j/N).
$$

Use the inverse on $[-\pi/6,\pi/6]$, where $f$ is odd and strictly increasing. For $0<c\le (2\pi/3)\tan(\pi/N)$ this inverse exists throughout. Opposite half-periods cancel so $\sum_j\phi_j=0$. A periodic diagonal gauge rotation makes every link identity. Every plaquette already equals identity.

The traceless part of $U_x-U_x^\dagger$ equals $2iH f(\phi_j)$. Hence the **exact nonlinear** divergence is

$$
\Delta_j=2iHc[\sin(2\pi(j-1)/N)-\sin(2\pi j/N)],
\qquad \theta=16c^2\sin^2(\pi/N).
$$

Only the two first signed modes occur. Both multipliers vanish. The [transformation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L347-L378) is the reunitarization of identity and [the links](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L398-L424) do not move. The [functional-change branch](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L284-L304) can stop after the first step for every positive tolerance. The norm branch can instead run to its cap if the tolerance is below $\theta$. The step-size adjustment cannot recover a mode multiplied by zero. Finite-precision inputs and FFT roundoff may leak other modes. The claim is about the exact algorithm expressed by these operations.

## A macroscopic discrepancy, including origin averaging

Set $S_x=\sum_{j=x}^{x+N/2-1}\phi_j$ with cyclic indexing. Choose $c$ so $S_0=2\pi/3$. This is possible by continuity and strict monotonicity since $f(v)\le v$ on the positive interval and

$$
S_0\ge c\sum_{j=0}^{N/2-1}\sin(2\pi j/N)=c\cot(\pi/N).
$$

At $N=1024$ this choice gives $\theta<6.3\times10^{-9}$. At the origin the half-length product is a nontrivial center element. Its normalized real trace is $-1/2$ versus 1 after transforming to identity.

For $0\le x\le N/8$, monotonicity on the first quarter gives

$$
\sum_{j=0}^{x-1}\phi_j\le\frac{4x}{N}\sum_{j=0}^{N/4-1}\phi_j
\le\frac{2x}{N}S_0,\qquad
S_x=S_0-2\sum_{j=0}^{x-1}\phi_j\in[\pi/3,2\pi/3].
$$

The reflection $S_{1-x}=S_x$ follows by reversing the half interval about $N/4$. Also $S_{x+N/2}=-S_x$. Thus at least half the origins have $\pi/3\le |S_x|\le2\pi/3$. On this interval $(2\cos S_x+\cos 2S_x)/3\le1/6$. At every other origin it is at most one. The deficit in the origin average is at least $5/12$.

An open line is gauge dependent. Its comparison here deliberately uses two representatives of the same orbit, one of which fails the gauge condition. There is no discrepancy in gauge-invariant Wilson loops and no need for two different stationary Gribov copies.

## A sharp scale in this restricted class

Keep the same diagonal link family, $|\phi_j|\le\pi/6$, $\sum_j\phi_j=0$, now without requiring a sinusoid or a particular solver. Put $d=\min_{|v|\le\pi/6}f'(v)=(1+\sqrt3/2)/3$. Let $D_r$ denote one minus the origin-averaged normalized real trace at separation $r$. Then

$$
D_r\le \frac{\theta\sin^2(\pi r/N)}{32d^2\sin^4(\pi/N)} .
$$

Indeed $1-(2\cos v+\cos2v)/3\le v^2$. The norm controls $8d^2$ times the mean squared first difference of $\phi$. A window of length $r$ divided by a first difference has squared Fourier gain $\sin^2(\pi k r/N)/(4\sin^4(\pi k/N))$ for $k\ne0$. The zero mode is absent. The maximum is attained at $k=1$ and its negative. To see this, restrict to $1\le k\le N/2$, use $|\sin(ku)|\le k|\sin u|$ in the numerator and $\sin^2(k\pi/N)\ge k\sin^2(\pi/N)$ in the denominator. The latter follows from the double-angle identity at $k=2$ and the sine chord on $[0,\pi/2]$ for $k\ge3$. Parseval gives the bound. In the small-amplitude limit $d$ can be replaced asymptotically by 1, and a first harmonic saturates the leading coefficient.

For a half-length line a norm threshold $o(N^{-4})$ suffices for uniformly vanishing discrepancy in this class. The scale is necessary in the worst case. If $N^4$ times the threshold stays above a positive constant along a subsequence, take $c=\lambda/N$ for sufficiently small fixed $\lambda>0$. Then $\theta\le16\pi^2\lambda^2/N^4$ and $S_0\to\lambda/\pi$. The same quarter-interval argument gives a nonvanishing mean deficit. The result concerns a squared norm, fixed fractional separation, zero winding and this field class. It supplies no universal tolerance for interacting ensembles or for a change in the functional.

[Zhang et al., Eqs. 5, 6 and 12](https://arxiv.org/pdf/2405.14097#page=2) distinguish a divergence norm from a functional increment and fit a distance-dependent sensitivity. Their empirical relation is for a specific calculation. This construction shows why identifying those stopping variables without specifying the update can fail. A zero-mode rule based on momentum indices and a separately justified precision policy would avoid this particular deletion. They would not resolve Gribov ambiguity.
