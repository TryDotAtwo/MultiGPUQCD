# What crosses a rectangular cut of the 16-cell honeycomb?

[Review index](README.md) · [Operator convention and spectrum](honeycomb-spectrum.md) · [Linear communication model](halo-rank.md) · [Brillouin comparison](brillouin-rank.md)

**A geometrical result.** For a Wilson hop with $r=1$, a generic gauge field and a flat interface, the joint transfer from one side to the other needs **six complex spin components per colour per surface cell**, where a cell contains two sites. Sending two independent half spinors supplies only four. Sending half a spinor along every outgoing directed hop would supply twenty. The difference grows from the structure of the spin projectors. Below is an exact extension to rectangular regions with any number of split axes, including exceptional free momenta. These are derived dimensions under fixed ownership and exact linear communication. They do not predict MPI time.

## Choose the cell before counting links

Use the [two-sublattice description of Katz and Nogradi](https://arxiv.org/pdf/2512.10604#page=2). One integer index $x$ owns $A_x=x$ and $B_x=x+(1,1,1,1)/2$. Each sublattice has eight axial neighbours. Cross links run from $B_x$ to $A_{x+\epsilon}$ with $\epsilon\in\{0,1\}^4$, and in reverse. There are $8+16=24$ neighbours per site. There are also same-cell couplings, so a decomposition based only on A versus B is not the usual bipartite Wilson decomposition.

Normalize as in the [spectral note](honeycomb-spectrum.md). Apart from a common nonzero scalar and unitary colour transport, a hop from source to destination in direction $v$ has spin factor $I+\gamma(v)$, $\gamma(v)=\sum_i v_i\gamma_i$. The reverse sign convention just interchanges spin labels. Every direction has length one. Let $P_i=(I+\gamma_i)/2$ and $R_i=I-P_i$. These have rank two. The ranges of projectors for any two distinct unit directions, with sign included in the direction, have zero intersection because $\gamma(v-w)^2=\|v-w\|^2 I$. For a half direction with $v_i=1/2$,

$$
 R_i(I+\gamma(v))R_i=\tfrac12 R_i ,
$$

since the tangential gammas exchange the two eigenspaces. A local mass or clover term has no direct transfer across this cut. Changing the relative hopping coefficient $r$ can change even the single-hop rank.

A cell at a positive $i$ face supplies one axial hop from A, one from B and eight crossings from B to A, one per tangential sign choice. A can send $P_i A$ alone while B can send its entire spinor once to a cooperating exterior. A negative face interchanges A and B and reverses the projectors. At an intersection of two or more faces, send both entire spinors just once. This gives an upper bound even with gauge fields. The exterior must already have any link information needed there. Multiple independent receivers and physical routes are a separate problem.

## Rank formula

Take a rectangular set of cells on a four-torus. For axes in a nonempty split set $J$ the owned length is $\ell_i\ge2$ and its complement has length at least two. Each other axis is a whole circle of length $L_j$ with scalar boundary phase $\omega_j$. Put $d=|J|$, $N=\prod_{j\notin J}L_j$. In **split coordinates only** define

$$
 b_1=2\sum_{i\in J}\prod_{k\in J\setminus\{i\}}(\ell_k-2),\qquad
 b_*=\prod_{i\in J}\ell_i-\prod_{i\in J}(\ell_i-2)-b_1 .
$$

These count cells on exactly one and on at least two faces, respectively. Empty products are one. With independent $SU(N_c)$ links for $N_c\ge2$ on the bonds, the generic complex rank to all exterior outputs is

$$
 N_c N(6b_1+8b_*) .
$$

For **free links** define

$$
 N_0=\prod_{j\notin J}\left(L_j-\mathbf1_{\omega_j=(-1)^{L_j}}\right).
$$

Then the exact rank is

$$
 N_c\left[N_0(6b_1+8b_*)+
 (N-N_0)\big(4b_1+8b_*+4\mathbf1_{d=3,\ b_1>0}\big)\right].
$$

A transverse phase admits momentum $\pi$ precisely when $(-1)^{L_j}=\omega_j$. Thus $N_0$ counts the transverse modes with **no** such coordinate. This includes arbitrary unit phases. The split-axis phases can be placed away from this local calculation by rephasing rows and columns. For very short whole circles count each displaced contribution with its own phase even when wrapped endpoints coincide.

## Proof for ordinary transverse modes

Fourier transform the unsplit directions for free links, separately in each of A and B. Fix one transverse mode and one colour. Consider the null space of the complete boundary map. For output positions one step beyond a positive $i$ face with tangential split indices still inside the block, the B outputs give $P_i B=0$ on that face. The A outputs contain $2P_i A$ plus the incoming B data from that face, shifted by zero or one in every other split direction. No other source plane can contribute.

Apply $R_i$ to the A outputs. The remaining B inputs are in the range of $R_i$. By the half-direction identity the result is a scalar convolution there. Each unsplit direction supplies a factor $1+z_j$ for $z_j=e^{\pm i p_j}$ up to phase convention. In every other split direction there is identity plus a strictly lower one-step shift, with zero extension beyond the face. Thus the projected map is triangular with nonzero diagonal when no $z_j=-1$. This forces $B=0$, then $P_i A=0$. At a negative face the same reasoning gives $A=0$, $R_i B=0$.

These are exactly the upper-bound data on a single face. At an intersection the conditions force both A and B to vanish, including two faces of the same sign by independence of the two projector ranges. The rank is $6b_1+8b_*$.

For generic links use a flat diagonal witness on the actual finite torus. For colour $c$ multiply transport over displacement $v$ by $\exp(\mathrm i\alpha_c\cdot v)$ with $\sum_c\alpha_c=0$. The free convolution factors now have shifted momenta. Choose the vectors to avoid the finitely many forbidden phases on all whole axes and colours, possible for $N_c\ge2$. This realizes the upper bound. A corresponding minor is real analytic and nonzero somewhere on the connected product of link groups, hence nonzero on an open dense set. No assumption about a physical probability distribution is needed. A constrained link parametrization or a particular configuration requires its own argument.

## Exceptional modes and the corner correction

For at least two unsplit coordinates at $\pi$, every cross-link term sums to zero. Each summand in the spin matrix is constant or linear in one sign, leaving at least one vanishing factor $1+z_j$. The two independent cubic sublattices then give $4b_1+8b_*$ by their axial projectors.

With **exactly one** such coordinate $k$ the only surviving cross term is a nonzero scalar times $\gamma_k$, independent of the signs on split axes. Write $a=A$ and $b=\gamma_k B$ in this proof, suppressing the cell index. Perform the same rotation on B outputs. For a positive face $i+$ and a negative face $j-$, respectively, the null equations on their tangential boxes have the form

$$
\begin{array}{lll}
 i+ & R_i b=0, & 2P_i a+\alpha\sum b(x-\epsilon)=0,\\
 j- & R_j a=0, & 2P_j b+\beta\sum a(x+\epsilon)=0 .
\end{array}
$$

Each sum runs over binary shifts in the other split coordinates only, with zero extension. The normal shift has already been applied. The constants satisfy $\alpha\ne0$ and $\beta=-\bar\alpha$ by reversal of the half directions. Along a lone positive face the sum is in the range of $P_i$, so the second equation determines just two components of $a$ given $b$. The analogous fact holds at a lone negative face. On two positive faces $b=0$, on two negative faces $a=0$. Exterior outputs beyond two or more axes add no further conditions, since they can only receive cross terms from these same-sign intersections. A displacement crossing both an upper and a lower face at once is absent.

There can be at most three split axes. The following checks the intersections explicitly.

1. **One split axis.** Each face has four free null components, giving rank four per cell on that face.
2. **Two split axes.** At a mixed corner $i+,j-$ we have $b=P_i b$, $a=P_j a$. The two sums there contain only the current entry. Thus $2P_i a+\alpha b=0$, $2P_j b-\bar\alpha a=0$. Since $P_j P_i P_j=P_j/2$, both entries vanish. At a double positive corner the two projections of $a$ determine it uniquely from the incoming $b$ of the two faces. The map $a\mapsto(P_i a,P_j a)$ onto the two ranges is bijective. At a double negative corner the roles interchange. The single-face equations now contain only free data or determined entries, leaving four free components per single-face cell.
3. **Three split axes.** On a mixed edge $i+,j-$ let $t=0,\ldots,h$ run along the remaining split axis. At $t=0$ two negative faces meet, so $a(0)=0$. The positive equation forces $b(0)=0$. Along the whole edge the equations include
   $$2P_i a(t)+\alpha[b(t)+b(t-1)]=0,\qquad
     2P_j b(t)+\beta[a(t)+a(t+1)]=0.$$
   With zero extension they force both fields to vanish successively along the edge. This settles all mixed edges and mixed triple corners. Equations of the remaining sign at a mixed triple corner involve only these vanishing mixed entries. On the interior of a double positive edge the two projections of $a$ still determine it uniquely, since all incoming $b$ values are zero or single-face data. Likewise for a double negative edge.

At the all-positive triple corner there are three prescribed projections of one $a$. The only potentially nonzero term for the $i$th prescription is $b$ one step inward from **both** other high faces, since $b$ on a double positive edge vanishes. This is an independent two-component datum when both other lengths exceed two, and zero otherwise by the mixed-edge result. Three projections have target dimension six and joint rank four. If at least one prescription has free data, the compatibility condition has rank two on these data, since the other two projections alone already determine $a$. If none has free data all prescriptions vanish. The first case occurs precisely when $b_1>0$ for $d=3$. The all-negative corner independently removes two more free components in the same case. No unknowns remain on intersections. This gives rank $4b_1+8b_*+4\mathbf1_{d=3,\ b_1>0}$ for the exceptional mode. Adding colours and modes proves the formula.

## Other constraints on the schedule

For site-wise graph colouring there is a sharp distinction between even and odd lengths. Consider the periodic nearest-neighbour graph with all lengths at least three. The sites $A_0,A_{e_1},B_0,B_{-e_2}$ form a clique of size four, so there is no two-colour checkerboard. Four colours suffice on an all-even torus by using separate pairs of parity colours for A and B. In fact a four-colouring requires every length even.

To see necessity, each axial A edge has eight common B neighbours on a three-dimensional cube. The endpoints already use two colours, so these B neighbours must use exactly the complementary pair. Two perpendicular axial A edges at a common endpoint have a square of common B neighbours, forcing the same B pair for both. Opposite axial edges are connected through a perpendicular one. Connectivity now fixes one pair for all B sites and its complement for A, which is impossible on any odd axial cycle. On mixed or odd lengths a six-colour upper bound follows by colouring each circle properly with three colours and adding its colour indices modulo three across axes, with disjoint palettes for A and B. This is an upper bound, with no assertion that five always fails. Phases on existing nonzero links do not remove graph edges.

Thus a solver cannot inherit the ordinary even–odd, site-local diagonal inverse by calling the two sublattices even and odd. Each diagonal block then contains a full axial stencil. Colour-ordered elimination, a block solve, a different representation and a general unsplit solver are separate options. Graph colouring alone does not bound every possible spin decomposition.

For a flat surface with three macroscopic tangential dimensions and no corner charges the generic count compared with a cubic Wilson surface is $6/2=3$ per index at equal spacing. If spacing grows by a factor $s$ at the same physical dimensions, the logical surface ratio becomes $3/s^3$, whereas the neighbour-count volume ratio is $6/s^4$. This assumes unchanged decomposition in physical units and admissible rounding of sizes. Computing, storing and exchanging links, multiple independent destination ranks, solver reductions and the number of iterations still have to be costed. No gain may be inferred from a free exceptional rank when the actual links lift its null space.
