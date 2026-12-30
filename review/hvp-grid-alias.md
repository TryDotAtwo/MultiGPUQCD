# Does a random grid origin suffice for two currents?

[Review](README.md) · [Staggered meson fields](hvp-meson-fields.md) · [Selected propagators](qlat-hvp.md) · [Spatial corrections](corrected-measurements.md)

**One uniform origin suffices for one linear insertion. Two different times need a joint law.** Pairwise independent origins suffice for all distinct-time products, including on a fixed gauge field. Reusing one origin at both ends can change the mean even in a complete low eigenspace of the free staggered operator with antiperiodic quarks. The difference has either sign. This is a test of possible implementations. The proceedings do not specify such reuse.

## Evidence and scope

* [Li et al., Fig. 1, discussion following Eq. 8 and §VI](https://arxiv.org/pdf/2009.01029#page=5) compare sparse regular sampling and random field selection for pion and proton masses and the proton axial charge. A regular grid admixes higher momenta. Random selection instead introduces statistical noise. They found much larger reductions possible for a smeared operator than a point operator at similar error degradation. The specific savings refer to those correlators and source choices.
* [Moningi et al., LATTICE2024 §5](https://arxiv.org/pdf/2602.24200#page=6) and [LATTICE2025 Eqs. 4–5, §5.1](https://arxiv.org/pdf/2602.24190#page=4) keep staggered hypercubes, with a random origin on a time slice. The latter compares spatial factors two and four, temporal factor one. The spatial zero-momentum argument applies directly to the linear meson field. The following calculation addresses the **product**, preserving the sign structure and both orientations of the reported one-hop insertion.

## Conditional criterion

Take spatial lengths divisible by $2s$, group sites into $2^3$ blocks with a fixed even base, and label block classes $h$ modulo $s$ in each direction. Let $M=s^3$ and $A_t(h)$ be the contribution of that class to a matrix current, **multiplied by $M$**. Include both terms anchored at a selected start, even for a link ending outside the selected block. The dense current is $\bar A_t=M^{-1}\sum_h A_t(h)$. Write $F$ for the bilinear contraction, e.g. $\mathrm{Re\,Tr}(W A W B)$, with $W$ fixed given the gauge field and low space.

For uniform marginal origins $O_t,O_u$, the conditional bias of the product is exactly
$$
\sum_{h,k}\left[\Pr(O_t=h,O_u=k)-M^{-2}\right]F(A_t(h),A_u(k)).
$$
Condition throughout on the fields. Thus pairwise independence is necessary and sufficient for universal unbiasedness over arbitrary class arrays with a nonzero bilinear form. Necessity follows by supporting each array on just one class. This necessity proof alone says nothing about which arrays are attainable in QCD. A restricted family can have additional cancellations.

With a shared origin the difference is $M^{-1}\sum_h F(A_t(h)-\bar A_t,A_u(h)-\bar A_u)$. In the discrete Fourier basis it retains every pair of opposite nonzero class frequencies. A random common translation does not remove them. If a nonzero-weight equal-time term is required, one may use independent replicas there or an explicit joint-inclusion correction with support on all required class pairs. Drawing one class twice with perfect correlation gives zero inclusion probability for unequal classes.

## A reachable first alias, including temporal boundary conditions

This calculation uses the actual one-link bilinear, with an overall Wick sign, charges, taste factors and spatial volume factors left outside. Use periodic space of equal length divisible by $4s$, $s\ge2$, even time extent $T\ge4$, identity SU(3) links, mass $m>0$. Let
$$
D=\tfrac12\sum_{\mu}\eta_\mu(T_\mu^+-T_\mu^-),\quad
\theta=\pi/(2s),\quad d=\sin\theta,\quad c=\cos\theta.
$$
Here $\eta_\mu$ are staggered phases, and $T_\mu^\pm$ include the specified boundary conditions. Set $\alpha=\pi/T$ for antiperiodic time or zero for periodic time. Let $W$ equal $(m+D)^{-1}$ on the **whole** spectral subspace
$$
-D^2\le d^2+\sin^2\alpha
$$
and zero on the complement. The selected subspace includes both members of every nonzero pair and any zero modes. Use the Hermitian current $J_{i,t}$ with $-{\eta_i(x)}/{2}$ on both orientations of each spatial link based at $x$ on slice $t$. Define
$$
C_{tu}=\sum_{i=1}^3\mathrm{Re\,Tr}(WJ_{i,t}WJ_{i,u}),\qquad n=u-t.
$$

For origins identical and uniform at both ends, the excess of the sampled mean over dense $C_{tu}$ is
$$
\boxed{\displaystyle
\frac{144 b^2}{T^2(m^2+d^2+\sin^2\alpha)^2}
\begin{cases}
\cos^2(n\alpha)\big[(2+c^2)m^2+(2-3c^2)d^2\big],& n\ {\rm even},\\
\sin^2(n\alpha)\sin^2\alpha\,(2+c^2),& n\ {\rm odd},
\end{cases}}
$$
where $b=4$ for antiperiodic and $b=2$ for periodic time. For a strictly lower cutoff on $-D^2$ the excess is zero. For example $s=2$ gives a positive even-lag bracket at all masses, while $s=4$ gives a negative bracket for $m^2<d^2(3c^2-2)/(2+c^2)$. Both geometries fit the spatial length 144. This is an exactly specified free spectral cutoff, **not** a model of the number of modes or bias on an interacting 144c configuration.

### Derivation

1. **Sampling window.** In normalized spatial plane waves $p,q$ let $k=q-p$ plus the $\pi$ offsets of the staggered sign in the insertion. Summing the sampled starts gives zero unless every $k_\ell$ is a multiple of $\pi/s$. When allowed the window is
   $$
   e^{2i k\cdot O}\prod_{\ell=1}^3(1+e^{i k_\ell})/2 .
   $$
   The dense part is $k=0$ modulo $2\pi$. A component at $\pi$ vanishes. The remaining link factor up to sign is $(e^{i q_i}+e^{-i p_i})/2$.

2. **Why the example is small.** Free $-D^2$ has symbol $\sum_\mu\sin^2 p_\mu$. Each spatial component of a retained mode is within $\theta$ of $\pi\mathbb Z$. The first nonzero difference allowed by the window modulo $\pi$ is $2\theta$. Equality forces both modes to saturate their spatial energy in the same axis $j$ at opposite residual angles $\pm\theta$, with other spatial components at corners $0,\pi$ and time at its minimum. No such pair occurs at a lower cutoff. Different $j$ shells are disjoint. The propagator preserves each shell, since staggered signs can only shift components by $\pi$.

3. **Spatial matrix.** For each shell use staggered order $j$ first and time last. An adjacent exchange of phase order is a diagonal rephasing by $(-1)^{x_a x_b}$, which preserves shells and commutes with the masks. On that shell $D_{\rm sp}$ is diagonal with entries $i\sin p_j$. The difference $R_i$ of sampled and dense spatial currents has two possible $q_j$ for each $p_j\in\{\theta,-\theta,\pi+\theta,\pi-\theta\}$ modulo $2\pi$. Other $q_\ell$ are uniquely determined by cancelling the staggered offset. The squared matrix element is

   | Insertion | $q_j=-p_j$ (opposite sine) | $q_j=\pi-p_j$ (same sine) |
   |---|---:|---:|
   | $i=j$ | $c^2$ | $0$ |
   | each $i\ne j$ | $1-c^2$ | $c^2$ |

   In the first row the second link factor vanishes. In the other rows $\eta_i$ contains the $j$ phase, which exchanges the two window magnitudes. There are $4\cdot2^2$ spatial momenta per axis and three colors. Summing over axes gives $144$ choices before summing the table over insertions.

4. **Time.** Write $E(x)=(-1)^{x_1+x_2+x_3}$. Restricted to the shell the spatial kernel of $W$ between the two times has common prefactor $b/[T(m^2+d^2+\sin^2\alpha)]$. For even $n$ the remaining matrix is $\cos(n\alpha)(m-D_{\rm sp})$. For odd $n$ it is $\sin(n\alpha)\sin\alpha\,E$ up to the orientation sign, which reverses on reversing time. This follows by summing $e^{ip_4 n}(m-D_{\rm sp}-i\sin p_4 E)$ over the minimum temporal momenta, $0,\pi$ or $\pm\alpha,\pi\pm\alpha$. In particular the odd kernel vanishes for periodic time on this shell.

5. **Closing the trace.** The linear terms have zero mean. For even lag the two columns receive $m^2+d^2$ and $m^2-d^2$ from taking the real part. For odd lag the reversed temporal sign is cancelled by $E R_i E=-R_i$. Both columns then enter with equal positive weight. The common origin cancels out of the squared elements. This gives the displayed result.

## Distributed implementation

Time-slab owners can determine the class from a shared random key and the **global** time index, with independent new randomness per required replica. Spatial ranks on the same slice use the same global rule. Independent local origins would define a different sampling design. Pairwise independence controls the mean here, while errors of time averages also involve third and fourth moments.

For scale, 288 distinct slices and $s=4$ admit a pairwise-independent construction using exactly **15 fair bits** per realization. Uniform independent $U\in\mathbb F_2^6$ and $Z\in\mathbb F_{512}$ give $O_t=U+P(a_t Z)$ for distinct $a_t$ and any fixed surjective binary linear map $P$ to six bits. Label the 64 classes bijectively. Each pair difference is uniform because multiplication by $a_t-a_u$ is invertible. The independent pad makes either endpoint uniform conditional on the difference. Conversely the constant and 63 centered orthogonal contrasts per slice are mutually orthogonal in the seed space, requiring at least $1+288\cdot63=18{,}145$ outcomes, more than $2^{14}$. This is a bound on fixed seed length for that joint specification. It gives no reason to sacrifice higher-order independence for a few bytes. A useful cost comparison includes retained modes, neighbor gathers, spatial reductions, noise covariance and final precision.
