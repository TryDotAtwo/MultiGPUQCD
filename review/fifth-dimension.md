# Which fifth-dimension choices preserve the problem?

[Review index](README.md) · [Four versus five dimensions](four-or-five.md) · [Domain-wall coarse spaces](hisq-domain-wall.md) · [One-flavour dynamics](hmc.md)

A fast point in a parameter scan can change the action, the preconditioner or just the representation of the same matrix. A program has to know which changes are permissible before doing any timing. Fifth-dimensional fermions make all three cases concrete.

## From an interval to a candidate, without an empirical lookup table

For one Hermitian kernel and the constant-scale polar approximation, write the positive-eigenvalue response

$$S_L(z)=\frac{(1+z)^L-(1-z)^L}{(1+z)^L+(1-z)^L},\qquad z=\alpha\lambda,\quad 0<a\leq\lambda\leq b.$$

For even $L$, the error is $2\rho^L/(1+\rho^L)$ with $\rho=|1-z|/(1+z)$. It grows with $|\log z|$. To minimize the maximum **scalar** error over this fixed interval, center the log interval at zero. This gives

$$\alpha_*=(ab)^{-1/2},\quad \rho_*=\frac{\sqrt{b/a}-1}{\sqrt{b/a}+1}.$$

For $a<b$ and a required uniform error $0<\delta<1$, take the smallest admissible positive even $L$ satisfying $L\geq\log[\delta/(2-\delta)]/\log\rho_*$. If $a=b$, the positive response at $z=1$ is exact. With $a=0$ this argument gives no finite uniform solution across the jump. Negative eigenvalues follow by oddness. This calculation optimizes the restricted constant-scale approximation with a specified gap, independent of device. An eigenvalue outside the interval, a requirement on an ensemble average, a different pole family, transfer singularities, roundoff, memory and cost can all change the decision.

[Brower, Neff and Orginos, §§2–4, Fig. 5 and §6.5](https://arxiv.org/pdf/1206.5214#page=20) study Möbius scaling, including the effect of retuning $\alpha$ with $L_s$. Keeping $b_5-c_5$ fixed and scaling $b_5+c_5$ preserves the limiting sign for positive scaling. It changes the finite-$L_s$ approximation. They describe a pre-gather in the fifth dimension keeping the Wilson application count unchanged and a four-dimensional red-black preconditioner. Their displayed optimization uses 20 quenched Wilson configurations at $\beta=6.0$, with attention to mass matching. They obtain residual masses $6\times10^{-4}$ at 24 and $3\times10^{-5}$ at 32 in their test. The much larger Shamir extents discussed there are estimates. They argue for an eventual power regime even where an exponential appears to fit. Their proxy $L_s$ times iterations excludes extra data motion.

[Chiu's optimal DWF construction](https://arxiv.org/pdf/hep-lat/0209153) allows slice-dependent weights to realize the Zolotarev approximation. For real weights $w_s$ acting on a common kernel, the transfer product has scalar factors $(1-w_s\lambda)/(1+w_s\lambda)$ in one convention. Permuting commuting factors preserves that rational function where defined. It can change the conditioning of intermediate products, the five-dimensional solver, the reflection symmetry and memory locality. A free permutation is therefore valid only with any other required constraints preserved. If the kernel varies by slice, commutation has to be established first.

### A symmetry constraint has a numerical cost

[Chiu, §§III–V](https://arxiv.org/pdf/1503.01750#page=11) derives optimal weights with fifth-coordinate reflection $w_s=w_{L+1-s}$ for an exact one-flavour construction. For even extent the paired real factors make the product nonnegative on the positive interval, so the sign approximation approaches one from one side. The error bound there is $2d_Z$ instead of $d_Z$ for unconstrained minimax weights. A single $2+1$ ensemble, $24^3\times48$, $N_s=16$, $a\simeq0.06$ fm, $m_\pi\simeq260$ MeV, supplied two sets of **valence** propagators. With the symmetric sea and matching symmetric valence weights $am_{\rm res}=0.00024(1)$, with unconstrained valence weights $0.00014(1)$. The ratio 1.71(14) is a measurement, distinct from the worst-case ratio of the scalar bounds.

[Chen and Chiu, Eqs. (45)–(46), (64), (70), (87) and Fig. 2](https://arxiv.org/pdf/1205.6151) derive a residual mass from the axial Ward identity. For 243 two-flavour $16^3\times32$ configurations, $\beta=6.10$, interval $[0.05,6.20]$, the data at 8 and 16 slices lay below the simple in-interval exponential bound. At 32 they exceeded it substantially. A bound incorporating modes below the interval was consistent with their measurements. This is evidence against extrapolating the exponential indefinitely. It is consistent with a theorem requiring spectral coverage.

## Where the representation enters source code

| Path in a pinned revision | What actually happens |
|---|---|
| Grid [Möbius](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/MobiusFermion.h#L53-L70) and [overlap continued fraction](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/OverlapWilsonContfracTanhFermion.h#L55-L69) | Both request a Higham approximation, with different representations and setter calls. |
| Grid [Z-Möbius](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/ZMobiusFermion.h#L45-L68) | Copies a supplied complex coefficient list into the Cayley implementation. [Cloning](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/ZMobiusFermion.h#L85-L103) restores the saved coefficient state. |
| Grid [tanh and Zolotarev entry points](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L431-L455) and [slice coefficients](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/implementation/CayleyFermion5DImplementation.h#L483-L495) | With $\omega_i=\gamma_i z_{\rm hi}$ it forms $b_i+c_i=(b+c)/\omega_i$ and $b_i-c_i=b-c$. The source warns of a reciprocal convention relative to Chroma NEF. Copying an array by the name “omega” can invert its role. |
| QUDA [DiracMobius constructor](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_mobius.cpp#L10-L36) | A nonzero imaginary part or unequal adjacent coefficients sets zMobius. This constructor calls errorQuda for that case even though a [later inverse dispatch](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_mobius.cpp#L176-L197) names a Z-Möbius alternative. |
| QUDA [full application](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_mobius.cpp#L100-L121), [local normal product](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_mobius.cpp#L408-L416) and [EOFA constructor](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/dirac_mobius.cpp#L466-L478) | The full application uses a scalar from the first slice and explicitly warns about the generalization. The local and one-flavour paths also exclude Z-Möbius. Deleting a guard would not implement general coefficients. |

This is a revision-specific capability boundary. A separate implementation, a different revision or a uniform real-coefficient action can have a different result. The Grid coefficient setter by itself gives no guarantee of EOFA support for arbitrary weights.

## A determinant cancellation to verify before optimizing

Let $F_w(m;U)=\det D_w(m;U)/\det D_w(m_{\rm PV};U)$ for a given full operator specification $w$, including weights. Suppress $U$ below. With a **common** specification the $2+1+1$ identity is

$$F_w(l)^2 F_w(s)F_w(c)=F_w(l)^2 F_w(c)^2\frac{F_w(s)}{F_w(c)}.$$

One can also double strange and leave the inverse ratio. [TWQCD, 2017, Eqs. (1)–(3) and §II](https://arxiv.org/pdf/1701.02581#page=4) explains the choice and explicitly gives different weight prescriptions for its two-flavour and one-flavour factors. [The later finite-temperature study, Eqs. (16)–(19)](https://arxiv.org/pdf/2204.01556#page=8) gives in-interval bounds about $1.1944\times10^{-5}$ and $2.3889\times10^{-5}$ respectively at $N_s=16$. [The earlier physical-point conference report](https://arxiv.org/pdf/1811.08095#page=3) describes reflection-symmetric weights. Preserve the actual specifications for each calculation.

**Conditional audit.** If the implemented product is $F_A(l)^2F_A(c)^2 F_B(s)/F_B(c)$ for unconstrained $A$ and symmetric $B$, its ratio to $F_A(l)^2F_A(c)F_B(s)$ is $F_A(c)/F_B(c)$. Relative to a fully $A$ target the ratio is $F_A(c)F_B(s)/[F_A(s)F_B(c)]$. Neither equality to unity follows from the single-letter identity. A gauge-independent normalization cancels in normalized observables. A gauge-dependent factor generally changes the finite-spacing measure. The mixed product can itself be a deliberately specified action. Establishing an actual discrepancy would require the intended target, operator choices in every factor, and any correction used. No size or physical bias is inferred here.

This matters when generating alternative plans. At fixed normalized determinant, collect signed exponents by **operator and mass**, including regulator and any correction. Cancel only identical factors or ones proven equivalent. Then explore legal factorizations into positive pseudofermion actions, force schedules and storage layouts. This algebraic filter does not certify positivity, reversibility, the force derivative or the acceptance procedure.

## Which factor is worth accelerating?

[Chiu, mass preconditioning for EOFA, Eq. (35), Fig. 3 and following table](https://arxiv.org/pdf/1710.09621#page=15) gives twelve possible rewritings for a four-nondegenerate-flavour design. On one GTX 1060, $24^3\times48\times16$, $am_{u,d,s,c}=0.005,0.01,0.04,0.55$, only the $d/c$ one-flavour ratio changed preconditioning. Each scheme ran 44 trajectories from the same initial thermalized field.

| Scheme | Ratio time, s | Total s per trajectory | Acceptance | Total s divided by acceptance, central values |
|---|---:|---:|---:|---:|
| None | 29677(187) | 60720(652) | 0.86(5) | 70605 |
| Old | 26545(254) | 56031(475) | 0.80(6) | 70039 |
| New | 21879(222) | 52658(469) | 0.91(4) | 57866 |

The new versus old speed ratio is 1.21 on that factor, 1.064 on the trajectory and 1.21 per accepted proposal by the central values. The last improvement depends strongly on an acceptance difference estimated from short streams. The point estimates alone cannot settle the gain per statistically useful sample or the best of all twelve factorizations. [Other implementations and observed heat-bath issues](trajectory-code.md) further constrain a comparison.

An independent lesson comes from [IroIro++ on Blue Gene/Q, Tables 2–3](https://arxiv.org/pdf/1311.0084#page=6). On 32 nodes, two scaled-Shamir trajectories on $16^3\times32\times12$ took 255 vs 287 s at 32 vs 64 threads with 202 s of CG in both rows. On 2048 nodes, $32^3\times64$ with $2+1$ flavours, 16, 32 and 64 threads took 109, 123 and 185 s for one RHMC trajectory. CG took 77, 69 and 70 s, while the rational strange-force section took 43.54, 58.52 and 108.67 s. CG is nested in trajectory sections and cannot be added again. Incomplete threading of the force reversed the preferred process/thread split. This is CPU evidence for measuring the whole workflow, with no transfer of the thread counts to GPUs.
