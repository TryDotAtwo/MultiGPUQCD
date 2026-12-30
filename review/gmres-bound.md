# What GMRES can bound in a learned propagator comparison

[Review](README.md) · [The training metric in GPT](ptc-code.md) · [Learned preconditioners](learned-preconditioners.md)

[Pfahler et al., Eqs. (4) and (7)–(8)](https://arxiv.org/pdf/2610.06612#page=4) study the Wilson operator $D$ and fixed low-order approximations $M$ using
$$
 \epsilon(M,D)=\frac1n\|MD-I\|_F^2
 =\mathbb E_v\|(MD-I)v\|^2,\quad n=12V
$$
with $v$ uniform on the complex unit sphere. They train at fixed mass on $8^3\times16$ quenched Wilson fields at $\beta=6$, using a Clifford basis for spin maps and nearest-neighbor parallel transports. Tests use four other fields per volume, $8^3\times16$ and $16^3\times32$, with 100 sources per field. [Sections 5.1–5.2](https://arxiv.org/pdf/2610.06612#page=6) report a 43% mass-averaged reduction in the one-layer metric relative to the better of their two baselines, and 65% for the four-layer HC model. The broader path structure is physically interesting. These percentages measure the specified approximation score. They do not measure solve throughput or bias in a hadron observable.

The same section describes GMRES as furnishing a lower bound for any fixed polynomial. **This needs a different right-hand side from the one in the published comparison script.**

## What the script measures

[The baseline](https://github.com/simon-pfahler/low-order-propagators/blob/58ff47ee8ed06d85bc1e8a633959eb5ee4d779c6/scripts/get_approximation_quality.py#L85-L88) solves $Dx=Dv$ from zero with tolerance $10^{-16}$ and iteration limit equal to the layer count. [The evaluation loop](https://github.com/simon-pfahler/low-order-propagators/blob/58ff47ee8ed06d85bc1e8a633959eb5ee4d779c6/scripts/get_approximation_quality.py#L122-L139) records $\|x_k-v\|^2$. GMRES minimizes $\|D(x_k-v)\|$ in its search space. The norm difference matters even for a normal operator. After $k$ steps $x_k=p_{k-1}(D)Dv$ for a polynomial of degree at most $k-1$. [The hopping branch](https://github.com/simon-pfahler/low-order-propagators/blob/58ff47ee8ed06d85bc1e8a633959eb5ee4d779c6/scripts/get_approximation_quality.py#L97-L112) includes the constant and terms through order $k$. Equal step counts need not imply equal degree.

[One plotting script](https://github.com/simon-pfahler/low-order-propagators/blob/58ff47ee8ed06d85bc1e8a633959eb5ee4d779c6/scripts/plot_approximation_quality_vs_layers.py#L55-L116) pools squared errors for GMRES. [The workflow rule](https://github.com/simon-pfahler/low-order-propagators/blob/58ff47ee8ed06d85bc1e8a633959eb5ee4d779c6/Snakefile#L66-L79) for the layers figure uses a different script. Thus the implementation shown here supplies a concrete comparison contract, without identifying every plotted curve with that code.

## Counterexample on a four-dimensional Wilson field

Use $8^3\times16$, identity SU(3) links, periodic boundaries, bare $m=2$ and the normalization of Eq. (4). This is a free background, not one of the reported interacting fields. It suffices to test the asserted mathematical lower bound. In momentum space $D$ is normal with eigenvalues
$$
 \lambda=6-\sum_\mu\cos p_\mu\ \pm i\sqrt{\sum_\mu\sin^2p_\mu}.
$$
In particular $2\le|\lambda|\le10$ by the triangle inequality on the four unitary directional contributions. With $\langle\cdot\rangle$ the normalized spectral average,
$$
 \langle\lambda\rangle=6,\quad
 \langle|\lambda|^2\rangle=40,\quad
 \langle\bar\lambda|\lambda|^2\rangle=264,\quad
 \langle|\lambda|^4\rangle=1894.
$$
For the last two identities use $|\lambda|^2=40-12\sum_\mu \cos p_\mu+2\sum_{\mu<\nu}\cos p_\mu\cos p_\nu$. Each cosine has mean zero, second moment $1/2$, and distinct axes factor.

The fixed degree-zero inverse $M=\alpha I$, $\alpha=6/40$, has mean error $0.1$. Write $b=Dv$, $B=\|b\|^2$, $C=(Db)^\dagger b$ and $F=\|Db\|^2$. One GMRES step gives $x_1=g b$ where $g=C/F$. Put
$$
 s^2=\mathbb E[B|g-\alpha|^2],\qquad
 d^2=\mathbb E[|b^\dagger v-\alpha B|^2/B].
$$
Expansion about $\alpha b$ and Cauchy–Schwarz give
$$
 \mathbb E\|x_1-v\|^2-0.1\ \ge\ s^2-2sd .
$$

First $|\mathbb E(C-\alpha F)|=20.1$. Since $F\le100 B$, another Cauchy–Schwarz application gives
$$
 20.1^2\le s^2\,\mathbb E[F^2/B]\le 100(1894)s^2.
$$
Next $A=D^\dagger-\alpha D^\dagger D$ has trace zero. For a complex unit-sphere draw, $\mathbb E|v^\dagger A v|^2=(\operatorname{tr}A^\dagger A+|\operatorname{tr}A|^2)/[n(n+1)]$. This follows by averaging $(vv^\dagger)^{\otimes2}$, the normalized projector onto the symmetric two-copy space. Here $B\ge4$, and
$$
 \operatorname{tr}(A^\dagger A)/n
 =40-2\alpha(264)+\alpha^2(1894)=3.415,\qquad
 d^2\le\frac{3.415}{4(n+1)} .
$$
With $n=98304$, $20.1^2/(100\cdot1894)>3.415/(n+1)$. Hence $s>2d$. **The one-step GMRES solution has strictly larger mean error than a single fixed scalar polynomial**, even at equal degree. This does not imply a reversal of the reported empirical ordering on the paper's ensembles.

## Two valid comparisons

1. To get a per-vector lower bound for the error of a fixed scalar polynomial $M=p(D)$ of degree at most $k-1$, run unrestarted $k$-step GMRES on $Dz=v$ from zero and score its squared residual. It minimizes $\|Dp(D)v-v\|^2=\|p(D)Dv-v\|^2$ over such polynomials for that vector. Average the minima. A degree-$k$ comparison permits $k+1$ steps. This bound need not apply to independent spin and path coefficients outside the polynomial class.
2. To obtain the optimum **single polynomial** shared by the ensemble, set $B_i=D^{i+1}$, $G_{ij}=\mathbb E_U\operatorname{tr}(B_i^\dagger B_j)/n$, $h_i=\mathbb E_U\operatorname{tr}(B_i^\dagger)/n$ using the target field weights. The minimum is $1-h^\dagger G^+h$. The pseudoinverse handles exact dependence. Solving separately on each test field would give the optimizer information unavailable to a shared model.

The second construction permits analytic comparisons at low order. It is a baseline for a specified loss. It does not by itself justify replacing a full propagator solve, and no wall-time ordering follows from it.
