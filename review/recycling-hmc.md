# Recycling intermediate gauge fields without changing the chain

[Review](README.md) · [Corrected measurements](corrected-measurements.md) · [Refresh order](refresh-order.md)

[Eichhorn, Lattice 2025, Sec. 3.2](https://arxiv.org/pdf/2604.01287#page=7) cites [Nishimura and Dunson, Algorithm 1 and Theorems 1–3](https://arxiv.org/pdf/1511.06925#page=3) for reusing configurations along a long HMC trajectory. There are two distinct procedures in that chain of references. The lattice work targets rapid construction of an approximate bias potential. It omits the intermediate accept/reject tests in its experiments, citing about 99% acceptance, and reports roughly an order of magnitude faster **buildup** in combination with longer trajectories. The exact sampling argument includes those tests.

## What is an observation?

Start at stationarity with a fresh draw of the extended variables $z_0$, including the momenta and any pseudofermions required by the fixed target. Let $z_j$ be the end of a deterministic prefix which, composed with momentum reversal, is a volume-preserving involution. This is true for repetitions of one symmetric step. With $U_j$ its links, put

$$
 a_j=\min\{1,\exp[H(z_0)-H(z_j)]\},\qquad
 Y_j=g(U_0)+a_j[g(U_j)-g(U_0)].
$$

An accepted prefix contributes the proposed measurement and a rejected one contributes the **original** measurement. $Y_j$ is the conditional mean over its auxiliary acceptance uniform. Every such prefix separately has the target expectation by the usual change of variables. Deterministic weights summing to one preserve that expectation. One can average the interior decisions in this way without using them to advance the actual chain. Draw the ordinary terminal decision to determine the next state.

The [published analysis](https://doi.org/10.1214/19-BA1171) retains repetitions and treats consistency under conditions on the leading chain. For bounded independent identically distributed state-independent lengths, pooling the corresponding observations divides by the total count. With path-dependent eligibility one needs a different construction. [Algorithms 2–3](https://arxiv.org/pdf/1511.06925#page=7) for NUTS use a uniform subset without replacement from the admissible set or average all eligible states **within each iteration** before averaging across iterations. Weighting each iteration by the size of its eligible set generally targets a different law. The reported experiments do not give a universal variance improvement, particularly where ordinary HMC already exploits negative autocorrelations.

A reversible full trajectory does not imply that an arbitrary prefix is reversible. A partial multiple-time-scale block may be missing a closing kick. An interior refresh schedule may lack its [reverse partner](refresh-order.md). A force computed at a loose tolerance does not supply an accurate endpoint action. These cases require a complete proposal and its proper path ratio. During active adaptation of a bias potential there may be no single stationary target to which the above argument applies.

## A trajectory with 100% endpoint acceptance and a biased midpoint

For $H=(q^2+p^2)/2$ the kick-drift-kick leapfrog step with $h=\sqrt2$ is

$$
 M=\begin{pmatrix}0&\sqrt2\\-1/\sqrt2&0\end{pmatrix},\qquad M^2=-I .
$$

Every two-step endpoint is accepted. Starting from independent unit Gaussians, the raw one-step value of $q^2$ has mean 2 instead of 1. This is a one-trajectory equilibrium identity. The deterministic position sign alternation of the full chain is itself unsuitable for estimating an autocorrelation time.

The effect persists at smaller stable steps. For even $n$, choose $h=2\sin(\pi/(2n))$. Then the leapfrog eigenangle is $\pi/n$, $M^n=-I$, and at $n/2$ the position equals $p/\sqrt{1-h^2/4}$. The raw midpoint second moment exceeds one by $h^2/(4-h^2)$ even when the endpoint energy is exact. This example rules out an inference from **endpoint** acceptance alone. It does not estimate the error of any particular gauge simulation.

For a fixed prefix, dropping its own test changes the mean by $\mathbb E[(1-a_j)(g(U_j)-g(U_0))]$. For $g$ with range width $R$ the absolute change is at most $R\,\mathbb E[1-a_j]$. For an unbounded observable use a moment bound or actual joint measurements. A mean acceptance without information on the rare-event observable can be a poor guide.

## Implications for a distributed run

Compute the common initial action once. A prefix measurement may require a high-accuracy shifted solve, a global sum, flow, contractions, or storage of a live field while waiting for another device group. An integrator that already exposes accurately evaluated actions has a different cost profile. Count elapsed time and any extra resident gauge, momentum and pseudofermion fields. The valid statistical unit for a fixed weighted scheme is the combined record per trajectory, with its full autocovariance along the chain. Treating all intermediate measurements as independent multiplies nominal sample size without a corresponding information guarantee.
