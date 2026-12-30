# One projected operator for a family of boundary phases

[Review](README.md) · [Physical and software evidence](twist-reuse.md) · [Phase extraction](hdcg-phases.md) · [Two-hop phases](pv-phases.md)

**A fixed block basis permits exact reuse of projected couplings across arbitrary flat abelian twists, provided terms reaching the same periodic neighbor by different windings are retained separately.** Without such collisions, one ordinary Galerkin matrix suffices. With collisions we can count the required fine input columns exactly in a rowwise model. This is a construction derived here. It does not ascribe a speedup or this implementation to Grid or BFM.

## Setup and identity

Fix the gauge field, masses, discretization, base boundary signs and numerical operator. The varying parameter $\theta$ is an additional angle around each cycle. Suppose the operator is a sum of finite transported terms with twist-independent coefficients in a gauge in which the twist lives at the periodic seams. A path crossing the seam with signed winding $w$ acquires $e^{i\theta\cdot w}$. Use the convention that a forward link at the high face acts on the low-face source with $e^{i\theta_\mu}$. Reverse transport has the conjugate. This matches [Grid's link storage](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/qcd/action/fermion/WilsonImpl.h#L136-L165).

Products, adjoints and sums of such paths are allowed because lifted displacements add and reverse. A Schur pivot inverse local in four dimensions is allowed even when dense in the fifth dimension, which stays inside the block. In particular the usual bounded-range normal Schur and Pauli–Villars products qualify when **every factor** uses the same valence boundary rule. A full inverse, a twist-dependent adaptive basis, noncommuting boundary matrices or an inner iteration treated as an exact local pivot is outside this argument.

Let $N_\mu$ be the numbers of blocks, $h_\mu$ their widths, $L_\mu=h_\mu N_\mu$. Products and quotients of coordinate vectors below are componentwise. Block $a$ holds sites $x=ha+u$. Use block-supported prolongation $P_a$ with $b$ columns, fixed in the seam convention. A lifted displacement $\delta$ from block $a$ lands at

$$
a+\delta=a'+Nw,\qquad 0\le a'_\mu<N_\mu .
$$

Collect the untwisted contributions, projected on their two blocks, into $C_{a,\delta}$. No translation invariance is needed. The exact Galerkin entry is

$$
(P^\dagger A^{\rm seam}_\theta P)_{a,a'}
=\sum_{\delta:\ a+\delta\equiv a'}e^{i\theta\cdot w} C_{a,\delta}.
$$

For uniform fine link phases let $\alpha=\theta/L$. A path from $ha+u$ to $h(a+\delta)+v$ now has factor $e^{i\alpha\cdot(h\delta+v-u)}$. Use $P^\theta_a(u)=e^{-i\alpha\cdot u}P_a(u)$. The two internal phases cancel **exactly** upon projection, leaving $e^{i(\theta/N)\cdot\delta}C_{a,\delta}$. The two coarse conventions differ by a block-diagonal unitary change of basis. One can therefore keep the basis untouched and put phases only on coarse seams if using the corresponding fine convention. Transform physical sources and observables as well when switching conventions.

For any fixed support with displacements distinct modulo $N$, each ordinary untwisted entry corresponds to just one $\delta$. No new fine applications are needed for the projected matrix of another angle. For the radius-one full box, $N_\mu\ge3$ in each varying direction suffices even if unchanged directions have already been summed. The same logic applies at another level if its own basis stays fixed in the seam convention. A coarse inverse, a dense factorization and eigenvectors do **not** acquire the same entrywise transformation.

## Where an existing matrix is insufficient

On a two-block circle, $+1$ and $-1$ hit the same neighbor. At row zero their seam-gauge sum is $C_++e^{-i\theta}C_-$. At zero twist only $C_++C_-$ is stored. Adding any matrix to one term and subtracting it from the other is undetectable there and changes the result at $\pi$. Even for a Hermitian example one can change the reverse entries by the conjugate transposes and add a sufficiently large diagonal to retain positivity. [Grid's single-operator geometry](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/Geometry.h#L159-L180) correctly merges periodic coincidences. An inverse of the resulting extraction cannot recover the missing winding split.

There is a related Fourier ambiguity in [Wannier interpolation of electronic structure](https://arxiv.org/pdf/cond-mat/0608257#page=6). [Pizzi et al., minimal-distance replica selection](https://arxiv.org/pdf/1907.09788#page=11) and the [Wannier90 notes](https://wannier90.readthedocs.io/en/latest/user_guide/wannier90/notes_interpolations/) describe choosing images on a finite sampling mesh using localization. For a two-block gauge-field stencil two distinct paths can both be present with different matrices at equal distance. Selecting a shortest image is insufficient for exact reconstruction. The known finite support supplies more structure.

## The exact column count for specified angles

Let $S$ be a known common lifted stencil, possibly with zero entries in individual rows. Let $\Theta$ be the desired set of twists. Partition $S$ into residue classes $S_r$ modulo $N$. For a nonempty class choose a representative $d_r$ and form

$$
E_r(\theta,\delta)=\exp\big[i\theta\cdot((\delta-d_r)/N)\big],
\qquad \theta\in\Theta,\quad\delta\in S_r,\qquad
R=\sum_r\operatorname{rank}_{\mathbb C} E_r .
$$

For independent unknown row coefficients, no access to individual paths and one projected scalar per output component per input column, the minimum number of fine input columns for **all** requested projected operators is $bR$. The available operations are applications at the requested seams with arbitrary block inputs. Count individual columns inside a batched launch.

**Necessity.** Fix one output component of one row. For each input basis component the targets are linear functionals of its $|S|$ independent entries. Within a class the row-dependent wrap contributes a common unit factor to each target angle. The remaining coefficient matrix is $E_r$. Distinct classes act on disjoint unknowns, giving joint rank $bR$. Fewer observations leave a kernel on which some target changes. This also rules out exact adaptive linear probing by taking the observations on the all-zero row and perturbing within the common kernel. Other rows can be held fixed in this information model.

**Attainment.** At twist $\theta$ take block waves $e^{iq\cdot a}$, where $q=(\theta+2\pi n)/N$ and $n$ runs through the reciprocal grid. After removing the row phase, the weight of each displacement is

$$
e^{iq\cdot(a'-a)}e^{i\theta\cdot w}=e^{iq\cdot\delta}.
$$

The character table over $n$ separates the residues. Within a residue class changing $n$ adds only a common factor. Thus the stack of these rows over $\Theta$ has rank exactly $R$. Take any $R$ independent rows and repeat for each input basis component. Every output block uses the **same** small decoding map. Linear independence proves existence. In finite precision choose a well-conditioned spanning set or oversample if necessary. Near-identical angles can make the rank-revealing combinations ill-conditioned even when exact rank is high.

* One angle costs $b$ times the number of distinct periodic neighbors.
* A continuum of twists on all axes resolves every distinct winding by independence of Fourier characters. It costs $b|S|$. An untwisted build and a build for all twists therefore have the same minimal count when the displacements are already distinct.
* On one two-block axis with the other three extents at least three, the full box has 54 periodic neighbors. Two angles differing nontrivially modulo $2\pi$ on the short axis require $81b$ columns in total, not two sets of $54b$. The extra $27b$ independent rows can extend a retained full-rank first build. At angles 0 and $\pi$ the two winding combinations are a sum and a difference.
* Nonvarying axes need no new distinctions by winding. For a constrained path in angle space, different winding vectors can give identical functions along that path. The rank formula keeps precisely the distinctions required.

## Implementation and utility

Grid has [matrix import/export by stencil point](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L295-L331) and [a block phase, apply, project and decode loop](https://github.com/paboyle/Grid/blob/152570055a423138fdaec11ea2ff94ce29d9d2f9/Grid/algorithms/multigrid/GeneralCoarsenedMatrixMultiRHS.h#L1020-L1075). This establishes where the representation can change. It does not demonstrate per-probe seam control. An implementation could store extra coefficients only at colliding residues. With $V_c$ local coarse blocks and independent dense $b\times b$ complex blocks, storing $R$ linear combinations costs $V_c R b^2$ complex numbers before exploiting symmetry, versus one entry per distinct neighbor. Materializing every target matrix would lose much of this saving. For a noncolliding stencil an on-the-fly scalar phase on the relevant source contribution can replace rewriting each dense block.

Amortization depends on what actually changes. Let $C_{\rm extra}$ include extra probes, storing the channels, device transfers and any loss of batching. For target $j$ let $B_j$ be the avoided projection cost, $U_j$ the rephasing and update cost, and $D_j$ the change in downstream time on all remaining solves, including any extra iterations. Reuse pays when $\sum_j(B_j-U_j-D_j)>C_{\rm extra}$ over the remaining targets. Reuse of an exact projected matrix for a chosen basis does not prove that the basis still captures the new low modes. [The direction-dependent HDCG times](twist-reuse.md) give one reason to keep $D_j$ explicit.
