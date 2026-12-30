# A high global ESS can coexist with arbitrarily slow sector sampling

[Review](README.md) · [Independent proposals](direct-flow.md) · [Rare sectors](rare-sectors.md) · [Thermal topology](thermal-topology.md)

## A precise implication and its limit

Let $p\ll q$ be normalized, $w=dp/dq$ and $e=1/\mathbb E_q w^2$ the **population** weight ESS fraction. For any sector $A$, write $h=p(A)$ and $r=q(A)$. Applying Cauchy–Schwarz to $w-1$ and $\mathbf 1_A-r$ gives the sharp bound

$$
(h-r)^2 \le (1/e-1) r(1-r).
$$

Equality is attained by matching both within-sector conditionals exactly. Thus an externally justified bound on the second moment would constrain absolute missed mass. A finite empirical ESS computed from the same proposals has no such guarantee. With $0<r<h<1$, the probability of no hits in $n$ independent proposals is $(1-r)^n$. In the equality case every weight then looks identical and empirical ESS is one.

The stronger issue survives even with exact knowledge of $e$. In that same two-sector construction,

* Independent self-normalized importance sampling of $\mathbf 1_A$ has asymptotic variance per proposal $h^2(1-h)^2/[r(1-r)]$, by centering the numerator at $h$ times the denominator. Relative to direct iid target draws the variance factor is $h(1-h)/[r(1-r)]$.
* Independence Metropolis moves from outside to inside with probability $r$, and exits with probability $r(1-h)/h$. The stationary acceptance is $1-h+r$. The centered sector indicator has eigenvalue $1-r/h$ and its integrated variance factor $1+2\sum_{t>0}\rho(t)$ is $2h/r-1$.
* Let $h$ tend to zero and choose $r=h^{3/2}$. Both population ESS and mean acceptance tend to one, while **both variance factors diverge**. This family is an exact counterexample to using either aggregate as a performance guarantee. The exponent simply exhibits the nonempty range $h^2\ll r\ll h$.

For a symmetric charge distribution supported on $0,\pm 1$ with $A=\{|Q|=1\}$, the example applies unchanged to $Q^2/V$. At fixed relative precision even the iid target cost grows like $1/h$. The above factors multiply that cost. Splitting a fixed count of independent proposals across workers leaves the miss probability unchanged. Changing sector allocation with the correct relative weights is a different algorithm.

## Why the opposite inference also fails

[Iso and Wang, Proposition 2 and Table I](https://arxiv.org/pdf/2611.11108#page=7) consider a free scalar field with independent modes. A mismatch only in the modes invisible to a given observable can ruin global ESS without shifting its unweighted expectation. Multiplying by their independent normalized weight then inflates that observable's asymptotic variance by the weight's second moment. In an interacting theory, integrating them out requires the actual **marginal** ratio. Merely omitting factors can change the answer.

There is a quantitative discrepancy worth preserving. At $L=64,\xi=4$ the table's true susceptibility is 16. Its two mismatches with $D_2$ near seven give unweighted $9.05(7)$ and $16.07(14)$ (spread of single runs, 40 runs of 20k). The former agrees with $16/1.77$ and the table's roughly $-43\%$. The [abstract](https://arxiv.org/abs/2611.11108) and [conclusion](https://arxiv.org/pdf/2611.11108#page=19) quote 32%. That figure cannot be obtained from this table by rounding. The separation of mechanisms survives. Their interacting scalar example also needs a separately supplied magnetization marginal, with residual error at finite local relaxation.

## What was seen in actual flow tests

[Nicoli et al., Figs. 5–7](https://arxiv.org/pdf/2302.14082#page=9) examined broken-phase scalar theory. At $\kappa=0.5$ on $16\times8$ a reverse-KL fit without the symmetry missed a magnetization mode. On $64\times8$ even the symmetric fit could have poor overlap. Comparing free-energy estimates from the two directions and a reference reveals a problem that within-run uncertainties can miss. Their forward-KL results require target examples. This is evidence about those samplers, not a measurement of sector bias in QCD.

[Abbott et al., Eq. (8) and Fig. 7](https://arxiv.org/pdf/2211.07541#page=11) explain why adding approximately independent subvolumes with the same mismatch multiplies ESS fractions. The Schwinger-model test used $\beta=2$ and transferred models from $L=8$ without retraining. The exponential volume rule is motivated far beyond correlation lengths with a fixed local model. Extrapolating it to fixed physical volume approaching the continuum, changing architecture or modeling only a local defect requires new evidence.

For comparisons keep the measured sector histogram, conditional observable, covariances, normalization and autocorrelations together. A reference frozen in the same sector cannot independently establish coverage. A physically justified bound on omitted contributions or exact finite-volume solution is especially valuable when available.
