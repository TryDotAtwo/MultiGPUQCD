# Mixed trace products need a multiplicity factor

[Review](README.md) · [Which streams coincide?](dense-columns.md) · [Allocation by order](taylor-series.md) · [Trace variance](trace-estimation.md)

**A recurrence, an ordered subset sum and a final normalization in the same appendix implement two different conventions.** The distinction vanishes for powers of one operator. For mixed trace products it can change the expectation by a multinomial coefficient. This is a comparison of printed formulas.

## Which sources say what?

* [Steinbrecher, 2018, Eqs. (2.84)–(2.88)](https://noah.nrw/ubbihs/download/pdf/5137636) uses a multivariate power-sum recurrence with numerator factor $\prod_j\gamma_j!$ and works out $AB^2$. The thesis attributes the estimator to C. Schmidt in Ref. 37. It distinguishes operators sharing a source on the same configuration from flavor estimates made with separate sources.
* [Mitra, Hegde and Schmidt, arXiv v2, PDF Eqs. (A.8)–(A.10)](https://arxiv.org/pdf/2205.08517v2#page=6) and [the corresponding HTML Eqs. (22)–(24)](https://arxiv.org/html/2205.08517) give an increasing-index sum with operator types in fixed order, a power-sum recurrence and the factor $|\gamma|!$. The [version record](https://arxiv.org/abs/2205.08517) says the manuscript was revised to match the journal version. This comparison refers to the displayed arXiv versions.
* The single-operator formulas in that appendix do not have the issue below. The paper reports isospin results at 135 MeV using about 20,000 configurations at $N_t=8$, with a comparison using 500 and 250 sources. It points to [a data record for the figures](https://doi.org/10.4119/unibi/2964834). The actual mixed-product normalization executed for those results has not been established from accessible implementation evidence. This calculation cannot determine the status of the plots.

## A two-operator test

Fix one gauge configuration. Each row $i$ is an independent noise draw. Its estimates $A_i,B_i$ may be correlated with each other. Assume correct first moments $A,B$ and $N\ge2$.

The literal increasing-index sum in (A.8) gives $e_{11}^{\rm ord}=\sum_{i<j}A_iB_j$. With $2/[N(N-1)]$ this estimates $AB$ without bias. But (A.9), starting with $e_0=1$, gives

$$
2e_{11}=p_{10}e_{01}+p_{01}e_{10}-2p_{11}
\quad\Longrightarrow\quad
e_{11}=(\sum_i A_i)(\sum_i B_i)-\sum_i A_iB_i.
$$

It includes **both** orientations. For $A_i=B_i=1$ the first sum is $\binom N2$ and the recurrence gives $N(N-1)$. Inserting the latter into (A.10) gives 2 for a target of 1. A data-dependent example is $(A_1,A_2)=(1,0)$ and $(B_1,B_2)=(0,1)$. The ordered estimate is 1 in this ordering and 0 after reversing the rows. The symmetrized estimate is $1/2$ in either order. Thus even two correctly normalized conventions can differ on exactly the same samples.

## Derivation for general multiplicities

Let $Y_{ij}$ estimate trace $j$ in row $i$, $t^\gamma=\prod_j t_j^{\gamma_j}$, $m=|\gamma|$, $\gamma!=\prod_j\gamma_j!$ and $(N)_m=N(N-1)\cdots(N-m+1)$. For a common set of $N\ge m$ independent rows form

$$
F(t)=\prod_{i=1}^N\left(1+\sum_j t_jY_{ij}\right),\qquad
E_\gamma=[t^\gamma]F,\qquad p_\alpha=\sum_i\prod_j Y_{ij}^{\alpha_j}.
$$

Each row supplies at most one factor. There are $(N)_m/\gamma!$ assignments. Each has the right expectation by independence across rows. Hence

$$
\widehat{\prod_j(\mathbb E Y_{ij})^{\gamma_j}}
=\frac{\gamma!}{(N)_m}\,E_\gamma.
$$

Applying the total degree operator $\sum_j t_j\partial_{t_j}$ to $\log F$ and multiplying back by $F$ gives

$$
m E_\gamma=\sum_{0<|\alpha|,\ \alpha\le\gamma}
(-1)^{|\alpha|-1}\binom{|\alpha|}{\alpha}p_\alpha E_{\gamma-\alpha}.
$$

This is exactly the coefficient convention of the recurrence. The factor $m!$ instead of $\gamma!$ overcounts by $\binom{m}{\gamma}$. For $AB^2$ the proper numerator over $(N)_3$ is $p_{10}(p_{01}^2-p_{02})-2p_{11}p_{01}+2p_{12}$, agreeing with thesis Eq. (2.88). Equivalently average the ordered estimator over row permutations. This yields the symmetric one and cannot increase variance under exchangeability by conditional averaging. It does change exact sample replay.

## Why this matters for distributed analysis

For complete independent rows split among workers, power sums add and truncated polynomials multiply. Both operations give the same exact coefficients. The second representation allows a worker to process one row at a time in descending total degree. The first can use an ordinary sum reduction and cache repeated powers. For one target $\gamma$ the rectangular set requires $\prod_j(\gamma_j+1)-1$ nonconstant power sums, for example 107 for $(2,2,2,1,1)$ as in Table I of the 2022 paper. Different schedules have different cancellation and buffer costs. The ordered convention additionally depends on the global ordering and cannot simply use a symmetric all-reduce.

Spatial ranks contributing to **one** noise field must first assemble its linear traces, or convey equivalent joint information. Multiplying site-local estimates and reducing them loses mixed-rank terms. Treat independently generated rows, noise dilution groups and statistically correlated gauge configurations at their own levels. Removing diagonal noise contractions addresses just the first of these levels.
