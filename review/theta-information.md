# How much of the θ curve is an independent test?

[Review index](README.md) · [Rare sectors](rare-sectors.md) · [Which eigenmodes count?](mode-windows.md)

At high temperature the cost of measuring susceptibility and the cost of testing the shape of the free energy can separate parametrically. In particular an entire family of very smooth curves reconstructed at many θ values can contain just **one** measured number. The distinction affects how to spend parallel work on volume, independent fields, biasing, reweighting and measurements.

## Three different claims in the literature

* [Bonati et al. (2016), Figs. 5, 9 and Eqs. 3.9–3.10](https://arxiv.org/pdf/1512.06746) separate the temperature dependence of $\chi$ from the shape at fixed temperature, using powers of $\sin^2(\theta/2)$ in the **free energy**. They report deviations of $b_2$ from the dilute instanton gas approximation (DIGA) near $1.3T_c$ and on the finest lattice even to around $2.5T_c$. They stress a different sign from the pure gauge case. A measurement at a particular lattice spacing does not settle the continuum shape.
* [Bonati et al. (2018), §§3.1–3.2, Figs. 8–13](https://arxiv.org/pdf/1807.07954) reached much smaller spacings using biased sampling. At about 430 MeV, $-12b_2=1.0006(10)$ for a fit allowing $a^2$ effects, or $0.9997(3)$ for a constant. The authors **already point out** that a tiny $Z_1/Z_0$ and dominance of sectors 0 and ±1 make the agreement weak evidence. More discriminating evidence comes from $Z_2/Z_0$ scaling like $V_4^2$ in their range and the reported behaviour for charge three. Even with this information, $\chi$ changes by about a factor 40 from 0.0576 to 0.0286 fm, with very uncertain continuum limits. This motivates the [later spectral measurements](spectral-cadence.md).
* [Kotov, Lombardo and Trunin (2025), §§2.2, 5–6, Figs. 14–19](https://arxiv.org/pdf/2502.15407) use physical-pion twisted mass ensembles at three spacings, two volumes at the coarsest, saving every fourth trajectory, roughly 500–1000 fields per ensemble and temperature. They report a rapid approach to dilute behaviour around 300 MeV. Their fermionic susceptibility, gluonic $b_2$ at two flow times and reconstruction from the charge histogram are different sources of information with shared data. They explicitly lack a controlled continuum extrapolation for $b_2$ and qualify the interpretation of small $Z(\pi)$. A temperature exponent, shape at fixed volume and microscopic origin are distinct tests. In particular [Kanazawa and Yamamoto, Eqs. 4–8 and §IV](https://arxiv.org/pdf/1410.3614) obtain the leading cosine term for two light flavours from restored non-singlet chiral symmetry and analyticity in the masses, allowing dressed objects in a strongly interacting system. This does not predict the dilute semiclassical normalization.

## Which histogram?

The [published Eqs. 3.10–3.11](https://link.springer.com/content/pdf/10.1007/JHEP09%282025%29045.pdf#page=8) and [preprint §3.3, displayed rounding functional](https://arxiv.org/html/2502.15407v2) use $Q_r=[\alpha q]$ with brackets denoting nearest integer and print $F=\sum(q-[\alpha q])^2$ for the measured real charge $q$. If 1 is admissible, **$\alpha=1$ minimizes every term simultaneously**. Including a common scale cannot improve this objective. Apart from exact half-integer ties, every global minimizer gives exactly the ordinarily rounded data. The stated intention of fitting displaced peaks needs care.

[Del Debbio, Panagopoulos and Vicari](https://arxiv.org/pdf/hep-th/0204125) estimate a peak spacing and divide by it. [Bonati et al., Eq. 2.5](https://arxiv.org/pdf/1512.06746#page=8) explicitly minimize the squared distance of the **scaled** charge to its nearest integer. That form needs a physically selected scale range near the expected peaks, since unrestricted scaling to zero also gives zero loss. These are different specifications. The printed equation establishes no error in the executed measurement. A reproducible comparison needs the actual scale procedure and raw or paired sector counts, including any bin changes near half-integers. Fitting on the sample induces common uncertainty across bins.

## A simultaneous bound for every real θ

The following is a derivation for a CP-symmetric integer sector law at $\theta=0$, fixed volume $V_4$, with nonnegative normalized weights, $0<\mu=\mathbb E Q^2=V_4\chi$ and finite fourth moment. It applies also to the real part of an empirical characteristic function with nonnegative normalized weights. Such a statement about a histogram gives **no confidence guarantee** for unobserved sectors. An unrounded gluonic charge, a signed estimator or a fermionic susceptibility from another discretization cannot be substituted into the proof.

$$
\begin{aligned}
\phi(\theta)&=Z(\theta)/Z(0)=\mathbb E\cos(Q\theta),\qquad y=1-\cos\theta,\\
b_2&=-\frac{\mathbb E Q^4-3\mu^2}{12\mu},\\
D&=\mathbb E[Q^2(Q^2-1)]=3\mu^2-\mu(12b_2+1)\ge0,\\
1-\mu y&\ \le\ \phi(\theta)\ \le\ 1-\mu y+D y^2/6.
\end{aligned}
$$

To see both signs, for $n=|Q|\ge1$ set $S_n=\sum_{r=0}^{n-1}\exp(ir\theta)$. Then $1-\cos(n\theta)=y|S_n|^2$ and $|S_n|\le n$. Applying this last inequality to every shorter sum gives

$$
0\le n^2-|S_n|^2
=2\sum_{r=1}^{n-1}(n-r)[1-\cos(r\theta)]
\le 2y\sum_{r=1}^{n-1}(n-r)r^2
=\frac{n^2(n^2-1)y}{6}.
$$

Average after multiplying by $y$. The case $n=0$ contributes zero to the gap. Cap the upper bound by 1. Where the lower bound is positive, apply $-\log(\cdot)/V_4$ in **reverse order** to enclose the free energy. No such finite upper bound follows from a nonpositive lower endpoint.

For $0<\mu\le1$ and $0\le D\le3\mu$ the displayed polynomial bounds are sharp simultaneously over the class of symmetric integer laws. Put mass on magnitudes $0,1,N$ for any integer $N\ge2$, splitting nonzero mass equally between signs,

$$
p_N=\frac{D}{N^2(N^2-1)},\qquad
p_1=\mu-\frac{D}{N^2-1},\qquad
p_0=1-\mu+\frac{D}{N^2}.
$$

These are probabilities with exactly the two prescribed moments. $N=2$ gives the upper curve identically. As $N$ grows the curves approach the lower bound uniformly since the residual is at most $2D/(N^2-1)$. With a strict finite cutoff on charge this last limit need not be admissible. For $\mu<1/2$ **every curve in the construction is positive**. Even with exact DIGA $b_2=-1/12$, hence $D=3\mu^2$, choosing $N=2$ or 3 gives a difference of $4\mu^2/3$ at $\pi$. These are moment witnesses, with no assertion that either law is generated by a specified QCD action.

If all sampled charges have magnitude at most one, $\hat D=0$, $\hat\phi=1-\hat\mu y$ and $\hat b_2=-1/12+\hat\mu/4$ for $\hat\mu>0$. Thus the usual plug-in shape and cumulant contain no additional information beyond the measured second moment in this case. A completely frozen zero sample has undefined $b_2$. Distinguish the identity from a statement that any particular published sample was so restricted.

## What would change the allocation?

1. **Resolve the tail.** The residual $\cos(Q\theta)-1+Q^2y$ is exactly zero on $|Q|\le1$. Also $P(|Q|\ge2)\le D/12$. In a dilute gas $\phi=e^{-\mu y}$, so the probability is $\mu^2/4+O(\mu^3)$ from two objects with equal sign. For the central $\mu=2.1(7)\,10^{-4}$ on $48^3\times16$ in [the 2018 study](https://arxiv.org/pdf/1807.07954#page=14), this model would require about **91 million independent ordinary fields per expected occurrence** of $|Q|\ge2$, versus about 4,800 for $|Q|\ge1$. These are conditional scale estimates, unrelated to the event rate under their biased simulation. They explain how a job good for $\chi$ can fail a test of shape. Prefer existing reweighted sector ratios, including normalization, correlations and effective support, before increasing the number of θ values or reducing rounding error in a Fourier sum.
2. **Account for the shared fields.** For a draw from the target law, the covariance of two cosine measurements is $[\phi(\theta+\psi)+\phi(\theta-\psi)]/2-\phi(\theta)\phi(\psi)$. With $K$ observed magnitudes, normalized cosine curves lie in an affine space of dimension at most $K-1$. A fine θ grid does not raise that dimension. For correlated streams use time-lag covariances. For importance weights $w$ use the influence variable $w[\cos(Q\theta)-\phi(\theta)]/\mathbb E w$ and retain any common calibration uncertainty.
3. **Check cancellation at the other extreme.** At $\pi$ the estimator is parity, with variance $1-\phi(\pi)^2$. Even in the dilute model the squared relative error of the ordinary mean of $M$ independent samples is $(e^{4\mu}-1)/M$. A small value compatible with zero can occur with no real zero at any finite volume. The log becomes unstable, and rejecting negative estimates distorts the sample. Increasing volume can help populate higher sectors while hurting direct reconstruction at $\pi$.
4. **Choose the physical question first.** To distinguish interactions, look for departures in the volume dependence and relative normalization of higher sectors at matched temperature and spacing. To measure a prescribed finite-volume free energy, use the bounds with joint uncertainty on the moments where justified. To locate a singularity, control finite-size scaling and the noise of the analytic continuation. These choices lead to different distributions of work between larger distributed fields, independent streams, biased ensembles and postprocessing. No one device count follows from the θ grid.
