# The linearized pairing problem in a finite box

[Review](README.md) · [Joint computing reports](langevin-machines.md) · [Leading sector](pairing-positive.md) · [Fast application](pairing-fft.md)

## What the original calculation does

[Yokota et al., Lattice 2021](https://arxiv.org/pdf/2111.14578#page=3) and the [full JHEP study, Eqs. 2.10–2.13](https://arxiv.org/pdf/2302.11273v2#page=7) investigate the onset of color superconductivity in **weak-coupling lattice perturbation theory**. In the attractive color-antisymmetric channel the linearized gap equation is $M X=\beta X$. The largest physical eigenvalue gives the predicted critical inverse coupling within that approximation. The corresponding space of eigenvectors carries information about the condensate. A change of the maximum over discrete levels is not a nonperturbative proof of a bulk phase.

The [HPCI report, §§4–5](https://www.hpci-office.jp/output/hp210078/outcome.pdf?ver=2507170652#page=3) documents a parallel matrix-vector product for power iteration. [Appendix A.3](https://arxiv.org/pdf/2302.11273v2#page=25) specifies two important choices.

* The zero-transfer gluon contribution is **omitted**. Giving it a screening mass would define a different kernel.
* Matrix elements are generated from pieces that each use at most linear memory. With $V=\prod_\nu L_\nu$ fine sites, staggered fields have $V/16$ momenta and $16^2$ ordered pair components at each momentum. The unrestricted matrix has $256V^2$ complex entries. For $8^3\times128$ this is $2^{40}$ entries, 16 TiB in complex double, about 17.6 decimal TB. A dense vector is only 16 MiB. Generating entries as required solves the capacity problem. It does not by itself imply subquadratic arithmetic.

The [power iteration in Appendix B](https://arxiv.org/pdf/2302.11273v2#page=25) imposes $X(p)=X(-p)^T$ for the staggered pair after color antisymmetry. For Wilson quarks, flavor antisymmetry permits additional spin-momentum symmetry classes when there are multiple flavors. The paper uses a pseudo-Hermitian relation and checks a nonzero metric norm for the deflated modes. A Euclidean projection cannot be substituted by default. A complex matrix can have an eigenvalue of largest modulus which does not answer a question about the largest real eigenvalue. The [positive-map argument](pairing-positive.md) settles this issue for the leading value of the stated staggered kernel, without resolving its full eigenspace.

## Rewriting the printed staggered kernel

The remainder is a derivation from [Eqs. A.7–A.18](https://arxiv.org/pdf/2302.11273v2#page=21) and [Eqs. A.19–A.23](https://arxiv.org/pdf/2302.11273v2#page=23). Assume even lengths, real common mass and chemical potential, finite inverses at the sampled momenta, the supplied one-gluon term and Feynman gauge. All equalities here concern exact arithmetic. The staggered sign is $\eta_\nu(\rho)=(-1)^{\sum_{j<\nu}\rho_j}$ for a bit vector $\rho\in\{0,1\}^4$. Define

$$E(p)_{\rho\rho}=e^{ip\cdot\rho},\qquad
(\gamma_\nu f)_\rho=\eta_\nu(\rho)f_{\rho\oplus e_\nu}.$$

These are constant real symmetric Clifford matrices of size 16. Eq. A.12 reads $\Gamma_\nu(2p)=E(p)\gamma_\nu E(-p)$. With $\bar p_\nu=p_\nu-i\mu\delta_{\nu4}$, define

$$R(p)=\left[mI+i\sum_\nu\gamma_\nu\sin\bar p_\nu\right]^{-1},\qquad
F(p)=E(-p)X(p)E(p).$$

Then $\widetilde D^{-1}(p)=E(p)R(p)E(-p)$ and $R(-p)=\overline{R(p)}$, where the overline on a matrix denotes entrywise complex conjugation. The momentum variable in $E$ is real. Real spatial phases and half-integer temporal frequencies follow the original periodic and antiperiodic boundaries.

Write $K$ for the full periodic momentum grid with steps $2\pi/L_\nu$ and $P=K+(0,0,0,\pi/L_4)$ for the fermion grid. The independent momenta are representatives of $P$ modulo shifts by $\pi$ on each axis. Although $X$ is $\pi$-periodic, $F$ extends to $P$ by

$$F(p+\pi a)=S_a F(p) S_a,\qquad (S_a)_{\rho\rho}=(-1)^{a\cdot\rho}.$$

$R$ transforms by the same conjugation since $S_a\gamma_\nu S_a=(-1)^{a_\nu}\gamma_\nu$. For fixed $p$ the reduced $q$ and 16 transfer choices in A.21 enumerate every $k\in K$ exactly once. Folding $p+k$ without the signs above would lose information.

Put $G(0)=0$ and $G(k)=[4\sum_\nu \sin^2(k_\nu/2)]^{-1}$ otherwise. The first vertex in A.15 contains $E(-k)\Gamma_\nu(2(p+k))=E(p)\gamma_\nu E(-p-k)$ and the scalar $v_\nu(p,k)=\cos(\bar p_\nu+k_\nu/2)$. The second vertex and propagator have reversed momenta. They are the entrywise conjugates of the first ones. Their **transpose** in the pair contraction therefore produces a Hermitian conjugate. This is specific to the paired momenta, real parameters and degenerate action. It is unrelated to positivity of the full finite-density path-integral measure.

Consequently, with $Y(q)=R(q)F(q)R(q)^\dagger$, the rephased action of the matrix is

$$\boxed{\displaystyle
(\mathcal M F)(p)=\frac{N_c+1}{V}
\sum_{k\in K}G(k)\sum_\nu |v_\nu(p,k)|^2\,
\gamma_\nu Y(p+k)\gamma_\nu^T .}$$

Replacing a representative of $k$ by $k+2\pi a$ changes a half-angle sign in an individual vertex but leaves the product unchanged. At a fixed reduced $q=p$ only the $k=0$ term is deleted. The nonzero folded transfers remain. This distinction matters for both the cone proof and the stencil after Fourier transformation.

## Evidence boundary

The source reports the power method and storage reduction. The sector and FFT constructions linked above are algebraic consequences derived here. No author implementation of those particular constructions, measured iteration times or multi-GPU scaling for this matrix multiplication were established in the sources examined. The parallel efficiency in the [later HPCI report](langevin-machines.md) belongs to Langevin evolution.
