# Is a filtered HISQ force a gradient?

[Review](README.md) · [Where the filter is set and counted](hisq-filter-path.md) · [RHMD evidence](rhmd.md) · [Naik spectrum](naik-mass.md)

**A force-only change to the derivative of the polar projection need not be the derivative of any single guiding action.** A two-parameter SU(3) field exposes a finite circulation across the filter boundary. For the ordinary path-polynomial extension one can even stay strictly inside the filtered region. This fact is compatible with the use of a Metropolis test. A deterministic momentum kick can be reversible and volume preserving without being a Hamiltonian flow.

## What was tried

* [Early HISQ simulations, §4](https://arxiv.org/pdf/0710.0737#page=5) found the smearing derivatives relatively expensive, the reunitarization derivative relatively cheap and total HISQ force cost about twice ASQ in small scalar-code tests. The paper's suggested transfer to larger volume does not address maximum force tails or inter-rank traffic.
* [The 2009 progress report, Figs. 1–2 and Tables 1–2](https://arxiv.org/pdf/0911.0869#page=3) connects spikes with small determinants after first smearing and discusses an eigenvalue filter. It reports production acceptance 0.74 and 0.77 at about 0.12 and 0.09 fm. Different geometries, masses and integration choices make those rows unsuitable as a controlled on/off comparison. [MILC, Appendices B–C](https://arxiv.org/pdf/1004.0342#page=25) give the derivative chain, cutoff and original endpoint action.
* [DeGrand, Shamir & Svetitsky, Tables I–III and §IV](https://arxiv.org/pdf/1407.4201) study a different route. A repulsive term proportional to traces of inverse smearing matrices suppresses dislocations in the **action**. This is nHYP Wilson-clover in SU(4) with two Dirac sextets, $12^3\times24$, unit trajectories. The $(\gamma,\beta)=(0,9.6)$ and $(0.25,5.6)$ rows use step counts $(16,2,6)$ and $(12,1,5)$ with 86% and 92% acceptance. The large thin-link impulse tail shrinks. The physical matching is approximate, with $r_1/a=3.04(6)$ versus $3.22(5)$ and different masses. More aggressive outer steps in related runs brought long rejection streaks back, now associated with a slow-force instability. The suggested adaptation to HISQ is a proposal there. Changing the gauge action is not a drop-in replacement for a force optimization at fixed ensemble.

## Which mathematical algorithm?

Let $V$ be the first Fat7 link, $Q=V^\dagger V$, and $W=P(V)=VQ^{-1/2}$. Consider a force obtained by first differentiating the remainder of the action at the **ordinary** $W$. For links with $\lambda_{\min}(Q)<\delta$, pull this covector back with the derivative of
$$
P_\delta(V)=V(Q+\delta I)^{-1/2}
$$
in place of $DP$. Use $DP$ elsewhere. The test is per link. Treat all solves as exact. This is the force-only chain suggested by [Eq. B12 and Eqs. C12–23](https://arxiv.org/pdf/1004.0342#page=28). It reflects the distinction in QUDA between [upstream paths built with the supplied $W$](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/lib/interface_quda.cpp#L4753-L4772) and [the shift of the eigenvalues and $Q$](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/unitarize_force.cuh#L241-L278) inside [the pullback on $V$](https://github.com/lattice/quda/blob/406f3e711203d6ee010a9c8f65f485f143c26466/include/kernels/unitarize_force.cuh#L286-L331). The argument is for the specified mathematics. It does not assume all floating-point kernels exactly implement these derivatives.

A fully substituted action using $P_\delta$ **also in the forward evaluation** has a different chain rule. A path-independent correction or an integrable smooth surrogate would require its own derivation.

## Reachable thin links

Use an even periodic lattice, for example $8^4$, with directions $x,y,z,t$. Strip conventional staggered signs when writing the links. Put $D(b)=\mathrm{diag}(e^{ib},e^{-ib},1)$, choose $0<a<1$, $\theta=\arccos a$, and set
$$
U_x(n)=D(\lambda+(-1)^{n_y}\theta),\qquad U_y=U_z=U_t=I .
$$
This is an SU(3) family, not an arbitrary matrix supplied to the middle of the chain.

Use the [first-level path table](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/imp_actions/hisq/hisq_u3_action.h#L23-L54) without extra tadpole rescaling ([coefficient setup](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/ks_action_paths_hisq.c#L98-L145)). After removing the common staggered phase each transverse detour cancels one alternating coefficient sign. For any particular subset of $j$ of the three transverse axes there are $2^j j!$ signed orderings, each with weight $1/(8\cdot2^j j!)$. Thus each subset carries $1/8$. The [nested staple construction](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/fermion_links_fn_load_milc.c#L206-L239) sums the same shapes. The [QUDA link adapter](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/fermion_links_hisq_load_quda.c#L92-L109) passes the first-level coefficients and asks for both $V$ and $W$.

Half the $x$ paths have a $y$ displacement, flipping the alternating phase. Half the $y$ paths have an $x$ detour, giving conjugate phase differences $\pm2\theta$ with equal weight. In the $z,t$ directions the detours retrace in an unchanged background. Hence
$$
V_x=D(\lambda)\,\mathrm{diag}(a,a,1),\qquad
V_y=\mathrm{diag}(a^2,a^2,1),\qquad V_z=V_t=I .
$$
Here $(1+\cos 2\theta)/2=a^2$. All polar factors are nonsingular, $W_x=D(\lambda)$ and all other $W$ are identity, independently of $a$.

At $a=1/128$, $\lambda=0$ the $x$ link realizes the determinant-test example in the [device trace](hisq-filter-path.md). At $a=1/256$ both $x$ and $y$ pass below the filter threshold $\delta=5\,10^{-5}$ in exact arithmetic. This gives two filtered directions per physical site under that rule, while the two counters passed back by the indicated adapter still have no producer. It makes no prediction about the frequency in a Monte Carlo ensemble.

## Circulation across the switch

For a concrete fermion observable in the force, take a normalized constant even-site pseudofermion in color one with a nonconstant rational term $H$ of the positive normal operator. One pole $H(u)=1/(u+\sigma)$ with $\sigma>0$ suffices. Use zero Naik mass correction, positive mass and periodic fermions. The [second-level coefficients](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/generic_ks/imp_actions/hisq/hisq_u3_action.h#L59-L85) at these flat $W$ give a one-hop coefficient $9/8$ and a straight three-hop coefficient $-1/24$. The even-mode eigenvalue in the [MILC normalization](naik-mass.md) and the action term are
$$
u=4m^2+4F(\lambda)^2,\quad
F(\lambda)=\tfrac98\sin\lambda-\tfrac1{24}\sin3\lambda
=\sin\lambda+\tfrac16\sin^3\lambda,\qquad S=H(u).
$$
The transverse differences annihilate the constant mode and the staggered cross terms cancel. A fixed temporal boundary twist can also be accommodated by an opposite color holonomy in that direction, choosing a matching Fourier mode. No boundary change is needed in the periodic example.

Write $\alpha$ for the force covector with the sign convention of $dS$. For a change in $\lambda$ the matrix $Q$ is unchanged and only $V_x$ varies. On the varying colors the filtered differential is the ordinary phase differential times
$$
R(a)=a/\sqrt{a^2+\delta}.
$$
Consequently $\alpha_\lambda=S'(\lambda)$ for $a>\sqrt\delta$ and $R(a)S'(\lambda)$ below. The $y$ link can be filtered on both sides without affecting this tangent. Derivatives along $a$ stay bounded in a neighborhood of the switch for fixed $0<\delta<1$.

Traverse a rectangle along $\lambda_0$ to $\lambda_1$ just above the switch and back just below, closing it in $a$. As the transverse width tends to zero, its circulation tends to
$$
(1-1/\sqrt2)\,[S(\lambda_1)-S(\lambda_0)] .
$$
Choose, for example, $0$ and $\pi/6$ for the one-pole term. The limit is nonzero. Thus even optimal piecewise additive constants cannot turn this prescription into the ordinary differential of a single continuous potential. A discontinuous potential would require accounting for the jump. This argument needs only tangential derivatives and is insensitive to how the remaining action is extended off the unitary manifold.

## A local obstruction inside one branch

For this stronger statement use the usual extension by products of links and adjoints as listed in the path table. Let $S_x,S_y$ denote derivatives of the downstream action with respect to common radial factors on the first two colors of the $x,y$ polar links, evaluated at radii one. For $0<a<\sqrt\delta$ both links are filtered. In the chosen coordinates,
$$
\alpha_\lambda=R(a)S'(\lambda),\qquad
\alpha_a=R'(a)S_x(\lambda)+2aR'(a^2)S_y(\lambda).
$$
The upstream derivatives depend only on $\lambda$. Every one-hop $x$ path contains one $x$ link and the Naik path contains three. Transverse derivatives of the Dirac operator with respect to a uniform radial factor give no additional normal eigenvalue derivative from zero transverse momentum. Thus
$$
S_x=8 H'(u) F(\lambda)
\left[\tfrac98\sin\lambda-\tfrac3{24}\sin3\lambda\right].
$$
The bracket has slope $3/4$ at zero while $F$ has slope one. For the one-pole example,
$$
S'(\lambda)-\partial_\lambda S_x
=-4H'(4m^2)\lambda+O(\lambda^3).
$$
Fix a sufficiently small nonzero $\lambda$. As $a\downarrow0$, $R'(a)\to1/\sqrt\delta$ while $2aR'(a^2)\to0$. The finite path sum and positive mass keep $\partial_\lambda S_y$ bounded. Hence $\partial_a\alpha_\lambda-\partial_\lambda\alpha_a$ is nonzero at strictly positive $a$, without crossing the switch. A different off-unitary extension needs this last calculation redone. The switch argument above survives.

## Consequence for an algorithm comparison

At fixed links a deterministic kick translates the Lie-algebra momenta and preserves their volume. A drift at fixed momenta preserves Haar measure. A symmetric sequence reversed by a momentum flip can therefore support an exact Metropolis correction with the intended Hamiltonian even if the kick is not a gradient. Symplectic shadow-Hamiltonian arguments need stronger hypotheses. Finite precision, solver history, the rational heatbath and endpoint consistency remain separate issues. For uncorrected RHMD the circulation does not quantify a stationary bias, but simply reducing the integration step does not remove this change of force. Its importance requires evidence on the actual fields and target observables.
