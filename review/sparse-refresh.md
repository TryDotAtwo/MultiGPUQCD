# A Fourier refresh with one reduction over exceptional modes

[Review](README.md) · [Distributed Qlat refresh](qlat-refresh.md) · [Refresh frames](refresh-frame.md) · [Time slabs](temporal-fft.md)

The [Qlat kernel](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L1059-L1104) mixes momentum and an independent noise field locally for a constant weight. Otherwise it transforms both inputs, exposes host arrays, mixes, synchronizes the output and transforms back. A [shell event](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L774-L846) can affect very few modes or leave very few unchanged. This suggests an exact alternative to distributing **both** full fields. The following is an algorithmic deduction, without a throughput measurement.

## Split off the most common scalar pair

Use a real orthonormal Fourier basis on $V$ sites and a fixed real component of a Lie algebra momentum. Let $(a_j,c_j)=(\sqrt{1-c_j^2},c_j)$ be the retention and noise coefficients for basis vector $j$. A conjugate pair contributes two real columns and a self-conjugate mode one. Choose any scalar baseline $(a_*,c_*)$. Put the $m$ columns for which the pair differs into $S$, and let $D_a,D_c$ contain the corresponding differences from the baseline. For rank $r$, with local rows $S_r$, the output is

$$
 z=\sum_r \left[D_a S_r^T p_r + D_c S_r^T \xi_r\right],\qquad
 p'_r=a_*p_r+c_*\xi_r+S_r z .
$$

This follows by inserting the Fourier resolution of the identity twice. Multiplication by differences **before** the global sum reduces both inputs to one vector of $m$ real numbers. The formula uses the original noise in position space, including its correlations with the local baseline term. Independent resampling of $z$ generally changes the joint transition.

Among scalar baselines, the most frequent exact pair minimizes $m$, including multiplicities and the actual zero-mode rule. A tie has the same algebraic cost but may change rounding. No small nonzero coefficient is dropped. For a binary mask one can work with the smaller of the fired and unfired sets. In the case of refreshing only the uniform mode, every site receives the same shift $(\sum_x \xi_x-\sum_x p_x)/V$. If all coefficients vanish, bypass even the noise draw as in the reference.

## What crosses the cut?

For $b$ independent real direction and color coordinates per site, the reduction has $bm$ real entries. In four-dimensional SU(3), $b=4(3^2-1)=32$ in a generator representation. The uniform-only example needs 32 real numbers, or 256 payload bytes at eight bytes per number. This is the logical vector size, not the total traffic of an all-reduce. Keeping full complex $3\times3$ matrices changes the actual payload and arithmetic.

For a cut into nonempty sets $A,B$, the off-cut map from $(p_B,\xi_B)$ to the $A$ result is

$$
 S_A [D_a S_B^T\ \ D_c S_B^T].
$$

If $S_A,S_B$ both have column rank $m$, the bracket has row rank $m$ because each row has at least one nonzero multiplier and $S_B^T$ is onto. Left multiplication is injective. Thus $bm$ real scalars per direction of this cut are necessary for exact linear communication with privately held arbitrary inputs and output on the original owners. The two-rank exchange attains the rank bound. When the noise is globally reproducible, the same rank argument uses just $D_a$ if the baseline is one actual pair and $c\in[0,1]$, since different noise weights then have different retention. If either restriction loses rank, use the actual product rank. The result says nothing about latency, compression to tolerance, or general network optimality.

## Applying the comparison

The direct implementation costs $O(bm V_r)$ operations for local volume $V_r$. Generate phases by tiles or exploit shell structure to avoid storing $m V_r$ entries. Include reductions, phase generation, memory for both input fields and live output, and any generator conversion in the comparison. The [whole-field shuffle route](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/lib/field-fft.cpp#L985-L1059) may assign transforms to a subset of ranks. An FFT with a different data decomposition is another genuine competitor. Dense, irregular profiles have no general reason to favor direct sums.

The kinetic increments are [globally reduced at each active refresh](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L1100-L1104), but the [driver only accumulates them for the final decision](https://github.com/jinluchang/Qlattice/blob/e943075cf0369398bbe910eb557b29651e530f34/qlat/qlat/cgfhmc.py#L1193-L1225). When only that sum is consumed, accumulate local increments and reduce together with the final local energy difference, retaining separate entries for diagnostics. This changes floating-point summation order. A contract requiring identical accept decisions under a fixed random stream must address the effect near the acceptance threshold. Keeping a particular diagnostic at each step may rule out this deferral.

All variants must choose paths collectively, preserve the mode normalization and implement the same admissible frame and protocol. Compare total cost through an independent estimate of the target observable. Replacing a single FFT can be irrelevant when repeated Landau sweeps, fermion forces or slow sector changes dominate.
