# Where the GPUs enter finite-density spectral reweighting

[Review](README.md) · [Fugacity phase](fugacity-phase.md) · [Center sectors](center-orbits.md) · [Stochastic derivatives](taylor-series.md) · [Campaign scheduling](campaign-groups.md)

For the canonical study, the reference numbering and bibliography here refer to [arXiv v1](https://arxiv.org/abs/2604.14117v1). See the [version comparison](replica-derivatives.md) before using the journal notation.

The dominant operation in a published high-statistics campaign is a dense **nonsymmetric eigenvalue problem**. Its natural parallel units include a matrix panel, a whole mass, a gauge field and a simulation stream. A sparse Dirac solver benchmark does not describe this stage.

## Evidence at three scales

* [Giordano et al., Sec. III](https://arxiv.org/pdf/1911.00043) use $N_t=4$, $N_s=6,8,10,12$, roughly 20,000 configurations per point separated by ten HMC trajectories, $\mu_u=\mu_d=\mu_B/3$, $\mu_s=0$. They explicitly identify full GPU MAGMA diagonalization as the expensive step. Geometric matching, arbitrary-precision polynomial coefficients, symmetry constraints and an arbitrary-precision Aberth root calculation follow. The reported ninth power is in **linear** spatial extent.
* [The follow-up with varying stout smearing, Table I and Fig. 3](https://arxiv.org/pdf/2003.04355#page=4) compares the earlier fixed-step R algorithm and about 3,000 configurations with RHMC and GPU MAGMA. On $12^3\times4$ there are 49,020 unsmeared and 56,107 at smearing parameter 0.03, ten trajectories apart. At comparable counts finite smearing produces much larger errors at density. The authors decline to locate an endpoint there. Overlap and the phase fluctuations change with the action. A larger determinant sample is not a controlled estimate of improved physics precision across actions.
* [The 4HEX canonical calculation, Table I, Sec. III and conclusions](https://arxiv.org/html/2604.14117v1) uses physical masses on $16^3\times8$, $LT=2$, with 317,898 to 4,002,298 configurations per temperature. It forms a reduced matrix of order 24,576 for **each** of two masses per field, reduces to upper Hessenberg form and applies QR. Most resources are reported in MAGMA. At $\varphi_S=0$ the strange quark here shares the light imaginary angle. This differs from the earlier $\mu_s=0$ setup. The reported cluster acknowledgments do not specify the number of GPUs per matrix or timing of each stage.

There is a bibliographic trap. [Reference 55](https://arxiv.org/pdf/2604.14117v1#page=22) is Bosma, Cannon and Playoust on the [Magma computer algebra system](https://magma.maths.usyd.edu.au/magma/faq/citing). The numerical method described in the text, and the explicit GPU statement in its Ref. 56, point to [the dense linear algebra project MAGMA](https://icl.utk.edu/magma/). The code below shows plausible current paths. It cannot establish the driver, release or device assignment of those runs.

## What the public implementation distributes

Read the eigenvalues-only branch of the complex double driver. Computing the full spectrum does not require accumulating both sets of eigenvectors.

| Path | Reduction | QR on the Hessenberg matrix |
|---|---|---|
| [magma_zgeev](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev.cpp#L17-L22) | [host balancing and magma_zgehrd](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev.cpp#L248-L274), [device work and unblocked tail](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgehrd.cpp#L210-L294) | [LAPACK zhseqr with eigenvalues only](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev.cpp#L355-L370) |
| [magma_zgeev_m](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev_m.cpp#L17-L22) | [host balancing and magma_zgehrd_m](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev_m.cpp#L251-L280), [block-cyclic columns across local devices and tail](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgehrd_m.cpp#L209-L304) | [LAPACK zhseqr again](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev_m.cpp#L351-L361) |

The multi-GPU driver still has a full host matrix and [host workspace and block factors](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/src/zgeev_m.cpp#L165-L224). For panel size $b$ the multi-device reduction allocates per participating device a term $n_{\rm local}\,ldda$ and workspace $b(ldv+ldvd+2\,ldda)+b^2$ in complex elements in the blocked path. The one-device code has its own padded leading dimension and workspace. The reduction can fall through to unblocked host work when blocking is inapplicable. [Device count selection](https://github.com/icl-utk-edu/magma/blob/51f009d20ccff7f0ab379cc93d3bbb280045af76/control/auxiliary.cpp#L35-L68) defaults to one and limits the requested count by visible devices and a compiled maximum. This is local distribution. No MPI decomposition of the QR iteration follows from the suffix of the driver.

On this path, the CPU eigensolver can remain expensive as GPUs are added. An allocation decision therefore needs the **joint** rates of balancing, panel and trailing updates, host-device transfers, QR, and the rest of the production pipeline. QR iteration counts and deflation behavior can depend on the matrices. A GEMM peak or an equal share of the dense array cannot supply them.

## Capacity and a choice of parallel axis

For the cited staggered formulation $n=6N_s^3$. A single unpadded complex binary64 array takes $16n^2$ bytes. These are derived sizes for one array, **not** measured peak memory or a statement of the production precision.

| $N_s$ | $n$ | GiB for one array |
|---:|---:|---:|
| 16 | 24,576 | 9 |
| 20 | 48,000 | 34.33 |
| 24 | 82,944 | 102.52 |
| 32 | 196,608 | 576 |

At fixed $LT=2$, increasing $N_t$ from 8 to 12 multiplies the array by $(3/2)^6$ and nominal cubic work by $(3/2)^9$. At fixed $N_s$, varying $N_t$ alone does **not** change $n$ by this law. It changes the formation and conditioning of the reduced product. The authors explicitly leave stability at $N_t=12$ uncertain. Doubling physical volume at fixed spacing also pushes the required canonical order up at fixed density. They estimate a change in signal from about $10^{-7}$ to $10^{-14}$ for five versus ten net baryons. Capacity, conditioning and statistical reach are different constraints.

For $G$ local devices, a homogeneous grouping of $p$ devices per matrix permits at most $\lfloor G/p\rfloor$ groups. If the observed time per matrix under exactly that concurrent load is $t_p$, the saturated rate is $\lfloor G/p\rfloor/t_p$ when there is enough work and host memory. If one device fits and groups are identical, a larger group improves that rate only if $t_p/t_1<\lfloor G/p\rfloor/G$. Include CPU sharing and bandwidth contention in **both** times. A serial tail alone tends to favor independent fields. A capacity limit, measured superlinear effect, limited CPU slots, a short queue or a deadline on one configuration can reverse this choice. Across nodes, independent fields avoid distributed QR traffic. The remaining cross-node work includes assignment, moving fields or spectra and combining correlated data.

At $N_s=16$ two binary64 complex spectra occupy 768 KiB per field. The 384 binary64 real numbers of Eqs. (33)–(34) occupy 3 KiB, a factor 256 smaller. Per-field tables preserve reblocking and center rotations on the specified angles. The spectra permit new grids and some new observables. Neither retains eigenvectors or the original field for unrelated insertions. Averaging the tables early can destroy information about joint fluctuations and alternate estimators. Storage should follow the intended reanalysis.

## What neighboring public codes establish

In muRHMC, [the exact measurement](https://github.com/lkeegan/muRHMC/blob/1d4b4b5ec0e61828e99176255c2dc54b6496a381/measure_exact.cpp#L46-L58) accumulates eigenvalue phases. [The Dirac path](https://github.com/lkeegan/muRHMC/blob/1d4b4b5ec0e61828e99176255c2dc54b6496a381/src/dirac_op.cpp#L111-L118) builds a full matrix for Eigen's complex eigensolver. This is a useful small-system comparison with a different matrix and solver. In the Hubbard-model package isle, [the measurement](https://github.com/evanberkowitz/isle/blob/41557db1965bf3801bfadf9ece39ec1dab9b7660/src/isle/meas/logdet.py#L29-L41) dispatches between a specialized log determinant and a dense signed log determinant. [The exponential fermion matrix](https://github.com/evanberkowitz/isle/blob/41557db1965bf3801bfadf9ece39ec1dab9b7660/src/isle/cpp/hubbardFermiMatrixExp.cpp#L574-L622) forms a time-ordered product with a spatial determinant and a correction for the inverse convention. This illustrates reduction of the time dimension. Neither path establishes a distributed production driver for the staggered calculation above.

The implementation question that survives is whether splitting a reduced problem beats concurrent complete fields **for a specified estimator and error goal**, including memory failures and the host stage. A stochastic trace route changes both the work and the uncertainty. It requires a comparison at the same physical endpoint.
