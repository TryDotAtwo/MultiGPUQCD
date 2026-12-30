# A trace ID, a noise stream and a conserved-charge susceptibility

[Review](README.md) · [MILC and SIMULATeQCD](taylor-paths.md) · [Source counts](taylor-series.md) · [Stochastic centering](photon-centering.md)

**Numerical IDs do not transfer between these two interfaces.** The historical AnalysisToolbox path reads the Dense format attributed to C. Schmidt. [The removal commit](https://github.com/LatticeQCD/AnalysisToolbox/commit/a03186ceb8d2ac9bc353d3e2cca433cff2260c01) matters when looking for the module in a later checkout. The comparison below does not establish that this reader was used with the GPU program.

## From a field to a column

The [Dense reader](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/interfaces/HotQCD.py#L168-L214) takes columns 0, 2, 3, 4 as operator ID, mass, real part and imaginary part. It [classifies light and strange masses and scales by the number of colors](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/interfaces/HotQCD.py#L52-L65). SIMULATeQCD writes [one wide row per mass and noise index with the operator numbers in the header](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/taylorMeasurement.h#L367-L387), or [a summary by ID](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/taylorMeasurement.h#L337-L364) with separate means and errors. The summary loses pairings. For $R=M(0)^{-1}$ the following are matches of **traces**, assuming matched matrices, differentiation and normalization.

| Trace | [Historical Dense ID](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/interfaces/HotQCD.py#L107-L127) | [SIMULATeQCD ID](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/taylorMeasurement.h#L390-L445) |
|---|---:|---:|
| $\operatorname{tr}R$ | 1 | 1 |
| $\operatorname{tr} M_1R$ | 2 | 2 |
| $\operatorname{tr} M_2R$ | 3 | 3 |
| $\operatorname{tr} R^2$ | 6 | 11 |
| $\operatorname{tr} M_1R^2$ | 11 | 12 or 21 |
| $\operatorname{tr}[(M_1R)^2]$ | 12 | 22 |
| $\operatorname{tr}(M_1R M_2R)$ | 13 | 23 or 32 |

The two alternatives in a row need not give equal field-by-field estimates. SIMULATeQCD conjugates the transformed vector in the final dot product. A common reversal of the imaginary parts of both first derivatives cancels in their product. Reversing only one changes a mixed susceptibility's sign.

Higher-order use needs a producer-side check. For instance [the declaration comments](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/interfaces/HotQCD.py#L128-L145) associate 18 with the squared second insertion and 61 with the squared first insertion followed by an extra inverse. [The executable dispatch](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/interfaces/HotQCD.py#L219-L230) routes 18 to the second–first pair and 61 to the squared second insertion. [The fourth-order expression](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/physics/denseObs.py#L151-L154) is marked uncertain in the source and is absent from [the exported columns](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/physics/denseObs.py#L199-L217). These facts constrain reuse. They do not establish an error in any published ensemble calculation.

## The second-order normalization

[The analysis](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/physics/denseObs.py#L75-L109) assumes $2+1$ flavors at $\mu_B=0$ and takes the imaginary part $a_f$ of ID 2 and real parts $b_f,c_f$ of IDs 3 and 12 after the reader scaling. Each includes division by the four-volume $V$. The [diagonal exclusion](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/physics/denseObs.py#L14-L20) for $N>1$ and [observable formulas](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/physics/denseObs.py#L136-L149) give on one configuration

$$
U(a)=\frac{(\sum_i a_i)^2-\sum_i a_i^2}{N(N-1)},\qquad
X_2^f=N_t^2\left[\frac{\bar b_f-\bar c_f}{4}-\frac{V U(a_f)}{16}\right].
$$

The first term is a single trace. Rooting supplies one quarter per log derivative, so the product of two first derivatives carries $1/16$. The minus sign comes from multiplying imaginary parts with their factors of $i$. The factor $V$ restores the second volume division. Converting two derivatives in $a\mu$ to $\mu/T$ in $p/T^4=N_t^4\log Z/V$ leaves $N_t^2$ multiplying the per-site terms. The off-diagonal light–light entry keeps only the product term. Light–strange uses $\bar a_l\bar a_s$ instead of $U(a_l)$. For example the baryon entry is

$$
X_2^B=(2X_2^l+X_2^s+2X_{11}^{ll}+4X_{11}^{ls})/9.
$$

[The historical test](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/tests/physics/test_DenseObs.py#L58-L122) combines files and compares with reference quantities. It cannot determine source correlations for a different producer. Three trace types suffice for the displayed mathematics. The old driver also looks up higher-order arrays before its second-order calculation.

## Does vector zero mean the same noise for two masses?

In this SIMULATeQCD path [one initialization](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/applications/main_taylorMeasurement.cpp#L113-L118) precedes [the mass loop](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/applications/main_taylorMeasurement.cpp#L22-L47). [The measurement object](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/taylorMeasurement.h#L231-L260) copies a [random state object](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/base/math/random.h#L121-L188) containing a pointer. [The memory handle](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/base/memoryManagement.h#L474-L476) retains the same allocation on copy. [Each stack](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/modules/observables/taylorMeasurement.h#L293-L316) passes that pointer to [the Gaussian generator](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/spinor/spinorfield.cpp#L9-L29) and [the generator advances the state in place](https://github.com/LatticeQCD/SIMULATeQCD/blob/f44cbb60e9dde1c6846afff9e453033f0485445e/src/base/math/random.h#L41-L61). Thus successive masses consume successive portions of the stream even though their local row counters restart. Padding the earlier mass to complete a stack can change the starting state for the next one. This establishes the consumption pattern, not a statistical independence theorem. Separate jobs initialized identically can have a different overlap pattern.

For a fixed gauge field let $A_i,B_j$ be unbiased estimates with noise identities in sets $I,J$ and only same-identity correlations. Then

$$
\mathbb E(\bar A\bar B)-\mathbb E A\,\mathbb E B
=\frac{\sum_{i\in I\cap J}\mathbb E[(A_i-\mathbb E A)(B_i-\mathbb E B)]}{|I||J|}.
$$

For a nonempty set of admissible pairs an unbiased replacement is

$$
\frac{(\sum_{i\in I} A_i)(\sum_{j\in J} B_j)-\sum_{i\in I\cap J}A_iB_i}
{|I||J|-|I\cap J|}.
$$

This covers unequal sizes, complete reuse and disjoint streams. Truncating to the shorter length as in [an auxiliary helper](https://github.com/LatticeQCD/AnalysisToolbox/blob/164544f342e17abc9cd92ba713a1bddafa89acd5/latqcdtools/physics/denseObs.py#L22-L30) needlessly throws away admissible pairs and does not by itself exclude shared indices. The actual light–strange path uses the product of means. Preserve identities across shards before accumulating products. If independent units are blocks of diluted or correlated vectors, exclusions must act on those units with the corresponding block estimators. Gauge correlations survive the entire noise correction.
