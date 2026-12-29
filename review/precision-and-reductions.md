# Accuracy at the point where the answer is used

A storage type does not specify the arithmetic, the stopping rule or the error in the observable. This matters both for short recurrences and for methods that use larger local bases to avoid synchronizations.

## Four different checks

For an invertible $D$, source $b$, exact solution $x$ and computed $\hat x$, recompute $r=b-D\hat x$ in the target operator and precision. In any consistent induced norm,

$$
\|x-\hat x\|\leq\|D^{-1}\|\|r\|,\qquad
\frac{\|x-\hat x\|}{\|x\|}\leq\kappa(D)\frac{\|r\|}{\|b\|}.
$$

The second bound needs nonzero $b$. It can be weak near criticality. For a linear measurement $c^\dagger x$ the error is exactly $z^\dagger r$ if $D^\dagger z=c$. A known dual vector can sharpen the bound. Computing one just to check every solve may cost another inversion. A quadratic correlator has cross terms and a quadratic error term. Neither a recursive residual nor the residual of $D^\dagger D$ transfers automatically to a relative bound on a small long-distance signal. For a full-column-rank operator the condition number of the normal matrix in the two-norm is $\kappa_2(D)^2$.

**Global and local tests.** Write the norm of a site spinor as $\|v_s\|_2$. The lattice two-norm lies between $\max_s\|v_s\|_2$ and $\sqrt{V}\max_s\|v_s\|_2$, where $V$ counts the sites in the field. With a spatially spread source a concentrated error can therefore satisfy a global relative criterion yet exceed the corresponding uniform criterion by a factor approaching $\sqrt V$. [Francis et al., §5 and Appendix B](https://arxiv.org/pdf/1911.04533#page=12) discuss this possibility and the uniform norm. It is a worst-case statement, not a measured frequency. [Master-field simulations, §2.1](https://arxiv.org/pdf/2111.11544#page=3) used a uniform criterion for pseudofermion generation and forces and a two-norm for actions. Their $10^{-12}$ for actions and pseudofermion generation, $10^{-11}$ for light forces and $10^{-10}$ for strange forces are choices in that algorithm.

**Heavy quarks.** In the inspected QUDA implementation, the reported heavy-quark quantity for three colours is

$$
h = \sqrt{\frac{1}{V}\sum_s h_s},\qquad
h_s=\frac{\|r_s\|_2^2}{\|\hat x_s\|_2^2}
$$

for positive denominators. The [site kernel](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/reduce_core.cuh#L560-L608) contributes 1 in the zero-denominator branch and has a separate high-accuracy division for a pair-of-floats type. The [wrapper](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/reduce_quda.hpp#L342-L356) uses local field volume times communicator size and only enters this reduction for three colours. For other colour counts the initialized return vector in that helper is zero. This is no certificate for a coarse operator. The [CG epilogue](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_cg_quda.cpp#L415-L424) takes the square root. This site average differs from a maximum and from the ratio of global norms.

**Time dependence.** [Distance preconditioning, Figs. 2–3 and Eqs. 8–10](https://arxiv.org/pdf/1006.4028#page=3) and [the subsequent CLS charm calculation, Figs. 3–4](https://arxiv.org/pdf/1701.05502#page=7) illustrate an error visible in the effective mass even when a global solve has stopped. In the latter example unmodified CGNE at $10^{-6}$ becomes irregular around time slice 26. A time-dependent diagonal transformation can compensate the falling signal. In the convention $x=W y$, solve $W^{-1}DW y=W^{-1}b$, then undo the transformation, including its effect on the correlator. Large weights can introduce a new dynamic-range problem. In [QUDA distanceReweight](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/solve.cpp#L102-L125), the implementation takes the absolute coefficient, checks source time, supports Wilson and Wilson-clover, rejects the MG solver type there and warns about lower precision. The fast kernel and a valid answer at large separation are separate observations.

**Block and batch stopping.** A Frobenius residual can hide one poor column. [The general convergence check](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/solver.cpp#L403-L425) and [the L2 check](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/solver.cpp#L443-L456) loop over system entries for enabled criteria. In contrast, [the pipelined estimate and breakdown branch](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_cg_quda.cpp#L244-L274) and [the reliable-update trigger](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_cg_quda.cpp#L296-L305) use the first system for some decisions. [The update and possible early break](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_cg_quda.cpp#L344-L377) also consult it. This gives a reason to preserve column order and individual true residuals in a benchmark with unequal difficulty. It is a source-level dependency, not an observed wrong solution. The [maximum-iteration warning and conditional true-residual calculation](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_cg_quda.cpp#L405-L424) also explain why a returned vector alone is insufficient evidence.

## Where to spend the bits

| Evidence | Numerical change | What the result bounds |
|---|---|---|
| [Clark et al., Tables 4–5](https://arxiv.org/pdf/0911.3191#page=22) | On $24^3\times64$ Wilson, target $10^{-12}$, the half inner BiCGStab defect-correction cases at $m=-0.4180$ failed. The half reliable-update cases converged. | Updating the high-precision solution and residual without discarding as much recurrence information can change feasibility. Retaining those fields costs memory. |
| [Clark et al., Figs. 2–4 and Tables 2–3](https://arxiv.org/pdf/2302.09224#page=8) | On one $36^3\times72$ HISQ configuration at $m=0.001$, BiCGStab(4) went from 67,552 iterations and 247 s for double-half to 29,336 and 106 s for double-int20. Double-single used 27,308 and 159 s. The int20 variant shares an exponent over spinor components and uses 16-bit links and FP32 computation. | Stabilizing the vector arithmetic can help even if the operator error barely changes. Gauge storage remains a limiter. Their separate multi-shift table gives 13,019 versus 11,365 total iterations with changed initial and refinement formats. That is an iteration comparison. |
| [Kanamori et al., §§5–7 and Table 2](https://arxiv.org/pdf/2602.14450#page=8) | On 16 Fugaku nodes and 64 MPI processes, $32^3\times64$ Wilson at $\kappa=0.13$, a periodically repeated $4^3\times8$ test field and unit source, direct FP16 substitution suffered underflow. Rescaling outer refinement and inner BiCGStab gave 0.46 s versus 0.92 s for mixed FP32 at the same inner squared target $10^{-4}$. Final squared target $10^{-26}$. | The device is A64FX and the field has artificial periodicity. This establishes a mechanism and a result on that field. Clover, domain wall and GPU tensor implementations remain separate questions. |

In the 20-bit example storage, multiplication and accumulation have to be reported separately. The same paper's 30-bit fermion option needed FP64 computation to improve significantly over FP32. Its Dslash throughput example is a **different** $32^4$ test on a Quadro GV100. The portable quantity is bytes transferred for the useful result, including packing and any extra steps.

There are several routes even within a nominal double interface. [QUDA reduction dispatch](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/reduce_store.hpp#L53-L84) can instantiate a pair of floats for native CUDA fields under a build flag, while host or non-native storage takes a different path. [The selected accuracy and equal byte size](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/targets/cuda/floatfloat.h#L196-L210) establish neither identical rounding nor an IEEE binary64 exponent range. [An analysis proposing FP8-based emulation, case (e)](https://arxiv.org/pdf/2606.06510#page=66) discusses Dirac inversion by extrapolating an arithmetic model. That passage is a prediction. It provides no matched test of these QUDA paths, a physical ensemble or an accepted HMC trajectory.

## Reducing waits can increase time

Synchronization can be **combined** by fusing independent products, **hidden** by posting a collective ahead of independent work, or **avoided for several iterations** by forming a local basis. These mechanisms use different algebra. An adjacent example of deeper reduction pipelining is [Cools et al.](https://arxiv.org/pdf/1905.06850). A schedule with no independent work or no asynchronous progress has little to hide. Fewer collective calls can still move more data.

[Espinoza-Valverde et al., Tables 3–4](https://arxiv.org/pdf/2205.09104#page=19) provide a quantitative negative result on JUWELS. For D450r010n1, $64^3\times128$, $m_0=-0.355937$, coarse GCRO-DR with a degree-four polynomial and recycling dimension 25, consider 1,024 MPI processes, ten threads each.

| Time reported in seconds | Plain | Pipelined |
|---|---:|---:|
| Global reduction wait | 0.330 | 0.0896 |
| Matrix-vector part including communication | 0.606 | 1.050 |
| Wait within that part | 0.144 | 0.468 |
| **Whole solve** | **2.00** | **2.18** |

The wait row is nested. Adding it to the matrix-vector row would double count. The authors infer network contention between halos and reductions. The measured inversion of the ranking stands even if another progress mechanism contributed. Section 4.1.4 also reports little whole-solver gain from the coarse changes at the easier ensemble mass. Conversely [§4.2 and Fig. 6](https://arxiv.org/pdf/2205.09104#page=24) report **2.6× solve-phase** improvement at 128 nodes for the twisted-mass configuration cB211.072.64, $\mu=0.00072$. The new preconditioned and recycled solve restores the uninflated coarse mass, the old uses eight times the mass, and pipelining is off. This cannot be attributed to a faster collective.

In [heterogeneous DDαAMG, §2.1 and Table 2](https://arxiv.org/pdf/2407.08092#page=8), ORISE used host staging between GPUs. Four nodes and four ranks per node, one GPU and four OpenMP threads per rank gave 0.33, 0.45 and 0.36 s per smoother call for SAP(3,4), GMRES(3,4) and Richardson respectively. CPU reference times were 4.39, 5.66 and 4.80 s. The simpler Richardson is competitive by this measure. The experiment does not imply a thirteenfold end-to-end improvement in a hybrid solver with CPU coarse work.

## What the communication-avoiding path actually computes

In [QUDA CA-GCR](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_ca_gcr.cpp#L287-L305) the block of directions $P$ is built with the lower-precision matrix. For $Q=AP$ the least-squares update solves a reduced system $(Q^\dagger Q)y=Q^\dagger r$. [The active branch](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/inv_ca_gcr.cpp#L74-L113) combines the dense products in one block dot call, followed by LDLT. The alternative in the source uses two calls with Hermitian structure. The solve helper is called **per RHS** in the displayed path. One block dot call is not a count of all physical network operations in a complete solve.

The eigenvalues of $Q^\dagger Q$ are the squared singular values of $Q$. Thus even for independent columns its two-norm conditioning is squared. A long power basis can be close to rank deficient. Rescaling or using a polynomial basis, controlling orthogonality and replacing a residual all introduce costs that must be compared to saved synchronizations. They also do not remove nearest-neighbour exchanges unless the implementation changes the stencil schedule.

[Bernaschi et al.](https://arxiv.org/pdf/2501.03743) demonstrate aggregated preconditioned s-step CG and communication overlap on multi-GPU **Poisson** tests. [The later Chebyshev-basis/iterated Gram work](https://arxiv.org/pdf/2603.09790) examines stability under explicit SPD assumptions. Transfer is plausible to a suitable positive-definite formulation with a compatible preconditioner. An indefinite Hermitian operator, a non-Hermitian Wilson system and a varying multigrid cycle cannot inherit a PCG convergence claim on that basis. Preserve the [physical operator](physics.md), include any normal-equation products, and compare against the [actual alternatives for many sources](krylov-and-eigenvectors.md).
