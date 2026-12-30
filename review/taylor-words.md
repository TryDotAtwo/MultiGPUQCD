# Preserving the sixth-order MILC samples with fifteen solved fields

[Review](README.md) · [Source path and count of 105 calls](taylor-paths.md) · [Seven-solve alternative with different samples](taylor-series.md)

**There is a 15-application linear schedule for the 105-call straight-line calculation in the reviewed MILC source.** It preserves the six log samples for each fixed noise vector and the full inverse-derivative vectors through order six in exact arithmetic. Fifteen is sharp in the forward model defined below. It is neither a timing nor a lower bound for arbitrary QCD implementations. In particular, finite-tolerance CG is generally nonlinear in its input.

## Specify the outputs before optimizing

Use $R=M(0)^{-1}$ and $A_j=M^{(j)}(0)/j!$. Letters $a,b,c,d,e,f$ denote orders $1,\ldots,6$ with these **factorial-scaled** insertions. Words read in application order. Extend the following maps linearly:

$$
V(1)=\eta,\qquad W(p)=R V(p),\qquad
V(p\,j)=A_j W(p).
$$

Here $1$ is the empty word. For instance $V(ba)=A_1R A_2R\eta$. Write $P_0=1$ and $P_k=-\sum_{j=1}^k P_{k-j}\,j$ where the last $j$ denotes appending a letter. Thus $P_2=aa-b$ and $P_3=-aaa+ba+ab-c$. The required inverse vectors are $k!W(P_k)$. Every composition of $k$ occurs once with sign $(-1)^{\text{length}}$. This follows by removing its last part.

For comparison with the hand expansion, the order-six words generating the inverse terms in the four blocks are below. Lower orders in the same source use intermediate results. In the unscaled matrix-derivative notation the signed weight is $(-1)^r k!/\prod_i j_i!$ for a word of length $r$.

| MILC block | Order-six words, in execution order |
|---|---|
| [Initial branches](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L319-L788) | aaaaaa, baaaa, bbaa, bbb, baba, caaa, cba, cc, cab, daa, db, ea, f |
| [Additional branches](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L792-L1030) | abaaa, aabaa, acaa, ada, bca, abba, aaca, aaaba |
| [Saved field replaced by the a branch](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L1034-L1162) | ae, aad, abc, acb, aaac, aabb, abab, aaaab |
| [Rebuilt root, then b branch](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L1165-L1212) | bd, bac, baab |

The 32 entries are the $2^5$ compositions of six. For the log samples **only the first block** controls the chosen cyclic representatives. Read the assignments to both components in [the first two chains](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L319-L452), [repeated and alternating b](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L455-L556), [c branches](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L561-L688) and [the remaining branches](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L693-L788). Dividing by $k!$ and absorbing the factorials in the letters gives the following polynomials. The corresponding printed derivatives before formatting are $k!\eta^\dagger V(L_k)/V_4$.

$$
\begin{aligned}
L_1&=a,\\
L_2&=b-aa/2,\\
L_3&=c-ba+aaa/3,\\
L_4&=d-ca-bb/2+baa-aaaa/4,\\
L_5&=e-da-cb+caa+bba-baaa+aaaaa/5,\\
L_6&=f-ea-db-cc/2+daa+cba+cab+bbb/3\\
   &\quad-caaa-bbaa-baba/2+baaaa-aaaaaa/6.
\end{aligned}
$$

One check is the alternating word. The four cyclic shifts of $baba$ give only two distinct strings. The fourth power in the log series contributes $-2/4$ to their combined representative, hence $-6!/(2\cdot2!\cdot2!)=-90$ for the unscaled word in [the code](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L525-L549). Replacing that word by an average over shifts would retain the trace but lose the specified sample.

## A general construction and lower bound

The allowed forward calculation starts from $\eta$, takes scalar linear combinations with data-independent coefficients, applies $R$ to form a new solved field, and uses the $A_j$ on solved fields. Outputs are linear combinations of solved fields or of insertions applied to them with final noise contractions. No transpose solves, intermediate bilinear factorizations, trace rotations or extra operator identities are assumed. Count one application of $R$ per input vector, even if several are batched.

For a polynomial $p$ write $p/u$ for deleting a specified **suffix** $u$ and discarding all monomials that do not end in it. In this notation $p/a$ in the next table denotes suffix removal, whereas division by an integer always scales a coefficient.

Take the span of these polynomials:

* $P_k/u$ for all $0\le k\le6$, including empty $u$.
* $L_k/u$ for $1\le k\le6$ and nonempty $u$.

This is a version of the coefficient matrix indexed by prefixes and suffixes in [Berstel and Reutenauer, Theorem 1.6 on Hankel rank](https://www-igm.univ-mlv.fr/~perrin/Livres/RationalSeries9April2010.pdf#page=29). The distinction between a solved output and a terminal insertion is crucial. The following direct argument counts solves here.

**Necessity.** With formal independent words, the span of polynomials represented by actual solved fields must contain every $P_k$. A terminal insertion of type $j$ on those fields can supply the terms ending in $j$ of $L_k$ only if $L_k/j$ lies in the span. For each solve, the polynomial of its input is a constant plus a sum of earlier solved polynomials with one letter appended. Deleting that letter therefore yields an earlier linear combination. Repeating proves the claimed span is necessary.

**Sufficiency.** Choose a homogeneous basis in order of increasing total derivative weight. For each basis element $p$ form

$$
W(p)=R\left(p_{\emptyset}\eta+\sum_j A_j W(p/j)\right).
$$

Every nonzero child has smaller weight and is in the span by construction. Recover $W(P_k)$ by linear combinations and $V(L_k)$ by the same formula without the last solve. This specifies a constructive schedule using one solve per basis element. The argument also works for other polynomial output sets by taking the corresponding suffix spans. A filtration by maximum weight suffices when the basis is inhomogeneous.

## The rank calculation

| Weight | One basis for solved polynomials | Dimension |
|---:|---|---:|
| 0 | $P_0$ | 1 |
| 1 | $a$ | 1 |
| 2 | $P_2,b$ | 2 |
| 3 | $P_3,c,ba,aaa$ | 4 |
| 4 | $P_4,aaaa,-d+ca+bb-baa,-d+ca+bb/3$ | 4 |
| 5 | $P_5,L_6/a$ | 2 |
| 6 | $P_6$ | 1 |

Deleting a final letter of weight $j$ from $P_k$ gives $-P_{k-j}$. For the log terms, $L_4/b$ supplies $-b/2$ and $L_5/b$ supplies $-c$. At weight three, $L_4/a=-c+ba-aaa/4$ and $L_5/(aa)=c-ba+aaa/5$ separate $ba$ and $aaa$. The remaining independent word $ab$ enters via $P_3$.

At weight four, the only possible nonzero log contributions are $L_5/a,L_6/(aa),L_6/b$. The first two sum to $aaaa/30$. Removing that direction leaves $-d+ca+bb-baa$ and $-d+ca+bb/3$. The monomial $aba$ distinguishes $P_4$. At weight five, $P_5$ contains $ad$ while $L_6/a$ does not. This proves the dimensions, giving $1+1+2+4+4+2+1=15$.

The [two-distance temporal identity](taylor-paths.md) further gives $e=c/2-3a/40$ and $f=d/3-b/40$. The schedule remains valid by substitution. These two relations alone do not reduce the bound in a free model for $a,b,c,d$. The leading-weight parts of the same witnesses remain independent after deleting $e,f$ from the leading parts. In particular the weight-five pair remains separated by $ad$, and $P_6$ still contains $a^6$. Terms introduced by substitution have lower weight.

## What a distributed implementation would still have to decide

The table gives widths $1,1,2,4,4,2,1$ of independent solves with a seven-solve dependency chain. Stacking across sources is another option. Increasing width may raise memory pressure or prolong a block solve. Inverse-derivative fields needed by [mixed observables](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/mu_fast.c#L1226-L1325) can be consumed when formed if the remaining dependencies are retained. Linear contractions may be accumulated locally before global reduction, changing summation order.

A count reduction by a factor of seven sets no time ratio. Recombined sources have different spectra, scales and cancellation. With relative residual stops, reusing an approximate solution in a new combination changes its error. The [residual propagation test](taylor-series.md) and a comparison on matched noise at the requested observable precision are needed before substitution. Record the original order and keep the original route for strict arithmetic replay. The lower bound here does not exclude better algorithms using adjoints, known lattice symmetries, stochastic equivalence or a different output contract.
