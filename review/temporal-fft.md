# Which Fourier operations cross ranks?

[Review](README.md) · [Gauge fixing](gauge-fixing.md) · [Vanishing updates](fix-cutoff.md) · [Precision](precision-and-reductions.md) · [Tuning](decision-value.md)

**A spatial gauge condition can have a four-dimensional preconditioner.** Two superficially similar calls therefore admit different decompositions over Euclidean time. Even for the same transform, the measured local kernel, the distributed operation and a complete optimization have different costs.

## Evidence for large distributed transforms

* [Accelerating Multi-Process Communication for Parallel 3-D FFT, Figs. 8–10](https://netlib.org/utk/people/JackDongarra/PAPERS/acc-fft-sc21.pdf#page=7) treats a random $1024^3$ complex transform on Summit. The slab/pencil comparison uses cuFFT through heFFTe, six V100s per node and one MPI rank per GPU, with 12–6144 ranks after tuning. The comparison of heFFTe 2.1 communication variants with FFTE 7 uses **four** V100s per node and 4–1024 nodes. The collective path wins there on Spectrum MPI. The 20% figure at 256 nodes with six GPUs per node is relative to the authors' modeled limit. It is not utilization against GPU arithmetic peak.
* The [MILC comparison](https://arxiv.org/pdf/1412.1498#page=4) explicitly left the FFT-based method on one GPU. A distributed implementation in another library is independent evidence. The sources here do not establish a measured multi-node GPU scaling curve for this complete four-dimensional gauge-fixing step.

## Grid from the caller to MPI

[The caller](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/utils/GaugeFix.h#L162-L211) creates the ordinary FFT object and calls a masked transform twice. [The ordinary interface](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L585-L632) visits active axes in increasing order, copies the result into the next input, and creates and destroys a plan on each axis call. There is also a [planned interface](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L636-L704). The [HIP](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L60-L112) and [CUDA](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L115-L137) implementations bind hipFFT and cuFFT. The [old redundant barrel shift](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L236-L252) is disabled.

For one active axis let $P$ be the number of ranks on that row of the process grid, $L$ the local length, $G=LP$, $A$ the product of local transverse extents, and $C$ the number of complex scalars per site object (nine for a densely stored complex $3\times3$ matrix). Define

$$
o=\lceil A/P\rceil,\qquad m=L o C.
$$

* [Three device buffers](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L401-L437) hold $Pm$ complex numbers **each**, excluding source, destination, other fields, plans and library workspace. The number of padded lines is $Po-A$ before counting components. The local transform has $Co$ lines of length $G$.
* [Packing](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L445-L510) sends transverse index $i$ to owner $\lfloor i/o\rfloor$. The owner interleaves the pieces by source coordinate and transforms. [The reverse transpose](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L513-L566) restores the original block layout and applies any inverse normalization.
* [The Cartesian exchange](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/communicator/RingAllReduce.h#L227-L251) copies its own block and issues $P-1$ paired calls. The [MPI implementation](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/communicator/Communicator_mpi3.cc#L378-L398) receives bytes, converting to 32-bit units internally. With the [shift convention](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/communicator/Communicator_mpi3.cc#L88-L92), offset $k$ sends to $x-k$ and receives from $x+k$. Assume representable counts and a valid process grid.

A forward transform, a diagonal spectral multiplication and an inverse transform therefore send **$4(P-1)m$ complex numbers per rank** on this axis and receive as many, with $4(P-1)$ paired calls. Sum over the active axes, using their own geometry. This counts logical traffic, not injected fabric bytes. The [local FFT timer](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L500-L510) encloses only the execution call. It has no visible device fence there. The [phase report](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/FFT.h#L567-L575) covers a wider interval, still inside plan creation and destruction. Confirm stream completion before interpreting either as elapsed GPU work.

Two changes can be considered independently. First, retain the last forward pencil for the spectral product and invert that axis first. This saves two transposes on that axis, provided the kernel uses the pencil's global frequency coordinates. Second, a traceless anti-Hermitian SU(3) matrix has eight real coordinates. For a real, even multiplier the real-space convolution is real. Four complex fields pairing those coordinates suffice, because that convolution acts separately on their real and imaginary parts. This argument fails for a general multiplier with a complex spatial kernel. Include changes in conversion, temporary storage and precision in a comparison.

## Which operation is being accelerated?

Put $\lambda_s=4\sum_{i=1}^3\sin^2(\pi k_i/N_i)$ and $\lambda_t=4\sin^2(\pi k_t/N_t)$. In Coulomb mode the selected divergence has zero spatial sum at each time by telescoping.

| Source path | Transform and effective multiplier on nonzero spatial frequencies | Consequence of a time-only partition |
|---|---|---|
| [Grid with orthogonal direction set to time](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/utils/GaugeFix.h#L177-L211) | Spatial axes, $16/\lambda_s$, special assignment at zero spatial momentum | No time transpose for the FFT. Global diagnostics and temporal-link updates remain. |
| [QUDA spatial divergence](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L191-L232) followed by [paired transforms](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L201-L264) with [CUDA plans](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/targets/cuda/FFT_Plans.h#L114-L127) and [the spectral factor](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L114-L145) | $xy$ then $zt$, $16/(\lambda_s+\lambda_t)$ if the sum exceeds $4\cdot10^{-5}$, zero otherwise, including FFT normalization | Time slices are mixed. [The pinned implementation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L365-L395) rejects a partition. |

A derivative at the identity makes the distinction quantitative. Set $g=e^{i\phi}$ with traceless Hermitian $\phi$ and $U_i(x)=g(x)g(x+\hat i)^\dagger$. Incoming minus outgoing, followed by anti-Hermitian projection without the half, gives $-2i\lambda_s\phi$ to first order. The [stored rotation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L347-L378) starts from $I+\alpha\Delta_{\rm prec}/2$ and is reunitarized. On this tangent its derivative is unchanged. [The link update](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/gauge_fix_fft.cuh#L398-L424) composes that rotation on the left of $g$. Thus on retained modes the linear error multiplier for this convention is

$$
1-16\alpha\,\frac{\lambda_s}{\lambda_s+\lambda_t}.
$$

For even $N_t$ and largest spatial extent $N<994$, the ratio ranges from $r=\sin^2(\pi/N)/(1+\sin^2(\pi/N))$ to one, with both endpoints attained. The smallest worst absolute factor for a **fixed** $\alpha$ occurs when the endpoints are opposite, giving

$$
\alpha_*=\frac{1}{8(1+r)},\qquad \rho_*=\frac{1-r}{1+r}.
$$

The slowest linearized mode then requires order $N^2$ iterations for a fixed fractional reduction as $N$ grows in the uncut model. Replacing the denominator by $\lambda_s$ gives $1-16\alpha$ for every such mode in the same update convention. This is a change of preconditioner, with no guarantee of the same nonlinear path or selected copy. It is not a comparison of the iteration counts of the two packages. The [QUDA adaptation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L284-L304) can reduce $\alpha$ by a factor 0.95 after a functional decrease and checks either functional change or divergence. At still larger extents the [cutoff itself](fix-cutoff.md) can stop a mode moving altogether.

## A second distinction in the reported rate

The [loop](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L224-L265) transforms six complex entries per iteration, independent of the link representation. The [printed work model](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/gauge_fix_fft.cu#L332-L360) uses $r_{\rm link}/2$ for the transform count, where [the storage enum](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/enum_quda.h#L68-L71) gives 18 for full links and 12 for the two-row representation. It also multiplies by the exit value $j$ of the zero-based loop counter. With $k>0$ executed iterations, $j=k$ on exhausting the loop and $j=k-1$ on an early break. Relative to applying the **same** $5V\log_2 V$ model to the transforms actually called, the FFT term has ratio

$$
\frac{r_{\rm link}}{12}\frac{j}{k}.
$$

For a full-length run with 18-real storage it overcounts the FFT term by 50%. A first-step break counts none of that work. Neither ratio is a correction to total elapsed time or to every term of the printed rate. Compare the work model with the executed loop before attributing a rate change to a hardware gain.
