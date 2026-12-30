# A staggered multigrid crossover and the scope of a production HVP comparison

[Review](README.md) · [HISQ preconditioning](hisq-domain-wall.md) · [Current matrices](hvp-meson-fields.md) · [Corrected estimates](corrected-measurements.md)

## Two comparisons in the solver paper

[Ayyar et al., §§3.1–3.2, Table 1 and Fig. 3](https://arxiv.org/pdf/2212.12559#page=7) use QUDA on a physical-pion-mass $2+1+1$ HISQ configuration, $144^3\times288$, $a\simeq0.04$ fm. A single distributed solve covers 864 GPUs on either 144 Summit or 108 Selene nodes. The grid $6\times3\times6\times8$ has local volume $24\times48\times24\times36$, with different rank order on the machines. Their lightest mass $am=0.000569$ gives over tenfold solve acceleration on Summit. The target is a relative residual of $10^{-10}$ for the full system. For the reduced CG problem the paper calls for $m\,10^{-10}$. This is a material difference when comparing stopping criteria. Explicitly storing the brute-force operator would have at least doubled the node requirement in their study.

[Section 3.3 and Table 2](https://arxiv.org/pdf/2212.12559#page=9) ask a different question about ten masses. The authors reuse the lightest hierarchy on a subset of three and apply multishift CG to the remaining seven. They describe the partition as empirical. A propagator uses three RHS for MG and six for CG across the two parities. Truncation omits Naik in the pseudo-fine preconditioner. The target operator is preserved.

### Read the intercepts as well as the slopes

Here are the printed entries in the columns labelled node-hours. $n$ denotes the paper's ten-mass propagator units sharing one setup.

| Route on Summit | Nodes listed | Affine cost from the table |
|---|---:|---:|
| Multishift CG | 72 | $98{,}700n$ |
| Full MG plus CG | 144 | $228{,}000+33{,}400n$ |
| Truncated MG plus CG | 144 | $189{,}000+33{,}700n$ |

* Against CG the two intersections are 3.49 and 2.91. The first strictly cheaper integer workloads are four and three. Only the latter is a switch of the lower envelope at small $n$.
* **Between MG variants** the full construction pays 39,000 more up front and saves only 300 per propagator. Its nominal crossover is 130. At 100 the advantage of truncation is just 9,000 on 3,568,000 for full MG. At 144 the ordering reverses by only 4,200. Even under a hypothetical nearest-last-digit rounding model the setup difference can range from 38,000 to 40,000 and the slope difference from 200 to 400. The crossover could then fall anywhere from 95 to 200 before timing noise. This interval measures sensitivity to reporting precision. It is not a confidence interval.
* A different objective can change even the small-$n$ switch. If all listed work occupied the listed node counts throughout, a solitary job with 144 nodes available and no alternative use for idle nodes would compare the MG curves with $2\cdot98{,}700n$ in common wall-time units. The crossings become 1.39 and 1.15. Two concurrent independent 72-node CG jobs can instead exploit both halves. The paper does not specify sufficient phase scheduling, co-residency or contention to turn that illustration into a wall-time prediction.

[The conference slides, p. 10](https://indico.hiskp.uni-bonn.de/event/40/contributions/692/attachments/399/798/ayyar_11_8_lattice2022.pdf#page=10) show a separate normalization to 144 nodes with $1573+329n$ versus $768n$, without a time unit in the displayed table. At 100 the totals 34,473 and 76,800 are explicitly projections. Their ratio of slopes differs from either proceedings ratio. One common unit conversion cannot match all the entries. Use the dimensionless intersections within their respective sources. Absolute machine-hour forecasts require clarification of the timing units and cases.

## A real calculation with the same volume and light mass

[Fermilab Lattice, HPQCD and MILC, Table I](https://arxiv.org/pdf/2411.09656#page=10) includes $144^3\times288$ with $am_l=0.000569$, $am_s=0.01555$ and $am_c=0.1827$. For the connected light contribution to the hadronic vacuum polarization, [Table IV](https://arxiv.org/pdf/2411.09656#page=21) reports 313 configurations for the local current and 256 for the one-link current, 144 wall sources and 2,000 eigenvector **pairs** per configuration at that spacing. [Their acknowledgments](https://arxiv.org/pdf/2411.09656#page=57) include Summit. Neither the process count of these measurements nor an identity of individual gauge configurations follows.

[The estimator, Eqs. (2.21)–(2.23)](https://arxiv.org/pdf/2411.09656#page=13) gives the low subspace three functions. It supplies the exact low-low all-to-all term, accelerates CG for color-diagonal random walls, and produces the wall estimate of that low-low piece for subtraction. Schematically the measured combination is
$C_{\rm wall}-C_{\rm wall,LL}+C_{\rm all,LL}$ with the appropriate current, averages and rooting. Dropping deflation and replacing it by a fast preconditioner would leave the last two estimator tasks unresolved. Conversely a pre-existing subspace can change both the baseline and the marginal cost of MG.

One capacity calculation illustrates the scale. If a staggered pair is represented by a single checkerboard three-color vector, with the partner obtainable from the operator for nonzero modes, 2,000 such representatives in complex FP32 occupy

$$
144^3\,288\,\frac{3}{2}\,8\,2000
=20{,}639{,}121{,}408{,}000\ \mathrm{bytes}.
$$

Spread evenly over a hypothetical 864 GPUs this alone is about 23.9 GB each, before links, other parity, temporary vectors, halos, contractions or a second hierarchy. This is a representation scenario, not a measured allocation. Streaming, compression, zero-mode handling, loss of orthogonality and the price of reconstructing missing components belong in the comparison.

The numerical coincidence between **144 wall sources** and a number near the **130-propagator** crossover has no predictive force. A useful decision compares the remaining wall solves at their actual masses and accuracy against a deflated baseline, includes the low-mode contractions for each current, and accounts for any shared time or memory. If the hierarchy is already paid for, its past setup disappears from the decision. If marginal solver savings cannot cover its future costs, the free choice is to retain the existing estimator and solver.
