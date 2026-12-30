# Ten solves for a two-sided trace construction

[Review](README.md) · [Action and samples](taylor-series.md) · [Prescribed MILC words](taylor-words.md) · [GPU program](taylor-paths.md)

[Schmidt's ORNL presentation, slides 13–15](https://www.olcf.ornl.gov/wp-content/uploads/2013/02/Schmidt_C_LQCD1.pdf#page=15) reports 33 traces obtained recursively with ten CG calls per source. The next slide describes HISQ, $m_l=m_s/20$, temporal extents 6, 8, 12 and 1500 sources, with Titan discussed as a possibility. The slides do not specify the complete word list and schedule. Here is an independent construction explaining how a ten-solve count can arise. It gives one estimate for each of 31 cyclic classes through order six plus two inverse observables. **This is a compatibility result, not a reconstruction of that implementation.**

## Which task?

Use a nonsingular matrix $M$, $R=M^{-1}$ and letters $a,\dots,f$ for its first through sixth derivatives $M_j$ at the expansion point. The word $ij$ means applying $M_iR$ then $M_jR$ to the source. Expansion of $\operatorname{tr}\log(I+(M(z)-M(0))R)$ gives compositions of the derivative order, identified up to cyclic rotation. Determinants justify this trace expansion locally even when the matrices do not commute. The following list takes one representative per class:

| Weight | Representatives |
|---:|---|
| 1 | a |
| 2 | aa, b |
| 3 | aaa, ab, c |
| 4 | aaaa, aab, bb, ac, d |
| 5 | aaaaa, aaab, bba, aac, bc, ad, e |
| 6 | aaaaaa, aabaa, aabb, abab, bbb, aaac, abc, acb, cc, aad, bd, ae, f |

For a check on completeness, encode a composition of $k$ on a circle by the gaps between successive marked sites of a length-$k$ binary necklace with at least one mark. Rotation averaging counts $\frac1k\sum_{d\mid k}\varphi(d)2^{k/d}-1$ classes, giving $1,2,3,5,7,13$. In particular $abc$ and $acb$ differ and $aabb$ and $abab$ differ. Specific symmetries or linear identities among insertions may reduce the mathematical data needed for a narrower observable.

## Cutting a word at a central insertion

Compute right fields and left fields by prefix, with $\emptyset$ the empty word:

$$
W_\emptyset=R\eta,\quad W_{pj}=R M_j W_p,\qquad
U_\emptyset=\eta,\quad U_{qj}=R^\dagger M_j^\dagger U_q.
$$

The scalar $U_q^\dagger M_j W_p$ gives **exactly the sample of the word** $p\,j\,\mathrm{reverse}(q)$. Expand the adjoint to verify the order. This works for arbitrary complex matrices. The only use of trace cyclicity is in selecting the representatives before evaluating samples.

Choose the prefix-closed sets

$$
P=\{\emptyset,a,aa,aaa,b,c,ab\},\qquad
Q=\{\emptyset,a,aa,b\}.
$$

There are seven solves on the right and three adjoint solves on the left. The zero-length left field costs nothing. All the table entries admit the indicated split. For the easiest ones take $q=\emptyset$. For the longer ones the following table gives the right prefix, center and left prefix:

| Word | $p$ | $j$ | $q$ |
|---|---|---|---|
| aaaaa | aa | a | aa |
| bba | b | b | a |
| aaaaaa | aaa | a | aa |
| aabaa | aa | b | aa |
| aabb | aa | b | b |
| abab | ab | a | b |
| bbb | b | b | b |
| acb | a | c | b |

The additional samples $\eta^\dagger W_\emptyset$ and $\eta^\dagger W_a$ give traces of $R$ and $RM_1R$. They illustrate that 33 contractions fit. Neither the membership of these two in the historical list nor the precise meaning of its CG call is established. If $M^\dagger=S M S$ for a Hermitian involution $S$, an adjoint solve is $SRS$ and can reuse the forward operator with transformed inputs. This needs the actual action and boundary conditions. Otherwise include the cost and setup of a separate adjoint path.

## Exact count in a restricted model

Consider pure word trees with one central insertion and one left–right contraction per requested representative. Prefixes cost one inverse each, apart from the empty left field. There are no superpositions of words in a solve and no extra matrix identities. The output is all the cyclic classes, allowing the choice of representative.

* $a^6$ alone needs six solves along its two branches including the right root. $b^3$ adds two nonempty pure-$b$ prefixes, and $c^2$ adds a pure-$c$ prefix. This forces nine.
* Every cut of $abab$ leaves at least two consecutive letters on one side. They alternate, so at least one extra mixed prefix is necessary. The construction attains ten.
* With forward solves alone ($Q=\{\emptyset\}$) the same pure words require nine nodes. The two orientations of $abc$ require two different length-two mixed prefixes, since their sets of oriented adjacent pairs are disjoint. The words $abab$ and $aabb$ require two distinct mixed length-three prefixes. Thus at least 13 solves are needed. The set $\{\emptyset,a,aa,aaa,aaaa,aaaaa,b,bb,c,ab,aba,ba,baa\}$ attains 13 after choosing rotations, for instance $baab$ for $aabb$ and $bac$ for $acb$.

This last comparison permits different orientations, so it is a trace comparison. A strict finite-noise comparison fixes the orientation of each word and recomputes feasibility of the cuts. A prescribed sum of words can be cheaper than its individual constituents. Asking for full inverse derivative vectors adds a different requirement, as in the [15-solve forward calculation](taylor-words.md).

## Implications across devices

The longest dependency in the displayed two-sided plan is four solves on the right. Independent branches can be grouped, while separate ownership of the left and right fields may require transferring whole vectors for the contractions. When domains coincide, contract locally and reduce scalar results. The balance depends on solver throughput in each direction, placement, live fields, memory for modes, the number of sources remaining and whether insertions can be reused. A left and a right solve using the same noise are not independent stochastic samples.

[Steinbrecher, Fig. 2.2 and discussion following Eq. (2.96)](https://noah.nrw/ubbihs/download/pdf/5137636) reports a factor 6–8 in the context of CG iteration counts at residual $10^{-6}$ for a condensate test at three temperatures on $N_t=8$, and separately a change from 35 to nine inversions at pressure order eight with linear coupling. The latter also discusses availability of condensate and disconnected susceptibility terms through order six. Fig. 2.2 does not time eigenvector generation, storage or a full tree. In contrast to [the earlier negative deflation observation](taylor-series.md), an eigenvector starting guess amortized across many sources can help. These results constrain different costs and do not supply a universal mode count. The SIMULATeQCD tree examined here applies the inverse forward. No timing of the constructed two-sided schedule in that library has been established.
