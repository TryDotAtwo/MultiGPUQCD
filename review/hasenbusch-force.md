# A force changes sign when accumulated across three ratios

[Review index](README.md) · [History and timing](twisted-ratios.md) · [Force-gradient implementations](force-gradient-paths.md)

This is an analytic check of the multi-Hasenbusch monomial in Chroma master at 91c587d8. It uses the operator, lattice, masses, smearing and boundaries of a public test, with explicitly chosen links and fields. It does not assume those fields occurred in a production trajectory. No run is reported.

## Where the chain rule belongs

For $M=T_\mu$, $N=T_\nu$, fixed pseudofermion $\phi$ and invertible factors, set

$$
 b=N^\dagger\phi,\qquad X=(M^\dagger M)^{-1}b,\qquad Y=MX,\qquad S=\phi^\dagger NX.
$$

The [action](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L61-L103) has differential $2\operatorname{Re}(\phi^\dagger dN\,X-Y^\dagger dM\,X)$. The [four derivative calls](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L139-L176) form the two terms and their adjoints. Denote the resulting raw link covector of ratio $i$ by $f_i$. Use the same overall sign convention for all terms. Write $J_U$ for the real-linear map from a raw covector at the fermion links to the momentum convention at the input links. At fixed gauge field this map is **common to the ratios**.

* Even the [default map](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/state.h#L36-L55) multiplies by $U$ on the left because $\dot U=HU$.
* [The stout path](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/fermstates/stout_fermstate_w.h#L74-L126) handles the boundary condition, propagates the derivative backwards through the smearing levels and applies that final multiplication. Compare [Morningstar and Peardon, §IV](https://arxiv.org/pdf/hep-lat/0311018#page=5) and the [linear and adjoint-dependent pieces](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/util/gauge/stout_utils.cc#L186-L245) of the recursion.
* In [the pinned loop](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L142-L193), the statements adding the next raw term and applying the map **both occur inside the loop**. Thus, with terms numbered from 1, the arrays obey

$$
 F_0=0,\qquad F_i=J_U(F_{i-1}+f_i),\qquad
 F_n=\sum_{i=1}^{n}J_U^{\,n-i+1}f_i .
$$

The powers describe repeated operations on arrays. Geometrically the output of the first application already lives in the momentum convention. The differential of a sum needs $J_U\sum_i f_i$. The difference need not vanish under the final traceless anti-Hermitian projection. [The momentum update](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/integrator/lcm_integrator_leaps.cc#L39-L74) adds returned arrays and projects. [Monitoring](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/force_monitors.cc#L35-L63) projects a copy, and the [individual monitors](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L179-L193) receive the raw terms.

## A nonzero projected discrepancy at the test parameters

The [test](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/tests/hmc/hmc.seoprec_clover_multihasenbusch.ini.xml#L49-L127) takes $4^4$, antiperiodic time and periodic space, symmetric clover, two spatial stout levels, $\rho=0.14$, and three ratios with consecutive twists $0,0.001,0.002,0.003$. The [registry](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/update/molecdyn/monomial/seoprec_constdet_two_flavor_ratio_conv_conv_multihasen_monomial_w.cc#L15-L39) selects the symmetric log-determinant operator for this monomial. The [Hamiltonian and integrator](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/tests/hmc/hmc.seoprec_clover_multihasenbusch.ini.xml#L216-L241) also contain separate diagonal, terminal and gauge terms. We differentiate the ratio monomial with respect to one uniform link variation, holding all pseudofermions fixed.

Set all links to the identity except every link in spatial direction 1, where

$$
 U_1(t)=e^{tH} Z,\qquad H=i\,\mathrm{diag}(1,-1,0),\qquad Z=\mathrm{diag}(-1,-1,1).
$$

These are periodic $SU(3)$ links. At zero the configuration is even pure gauge via $g(x)=Z^{x_1}$. For all $t$ every plaquette is the identity. Each weighted staple is a real multiple of the straight link after summation, so [the stout generator](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/util/gauge/stout_utils.cc#L116-L178) vanishes along this entire curve. The spatial boundary factor is one. Thus the derivative of the final fermion links in direction 1 is $HZ=-H$ at zero and it vanishes in other directions. This also follows by differentiating the [forward construction](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/fermstates/stout_fermstate_w.h#L147-L175).

For any input array $B$ let $C(B)=\sum_x\operatorname{Re}\operatorname{tr}(H B_1(x))$. The defining adjoint identity gives

$$
 C(J_U B)=\sum_x\operatorname{Re}\operatorname{tr}(HZ B_1(x))=-C(B).
$$

This probes only the traceless anti-Hermitian part. It is exact for the usual stout differential, including for an array accidentally supplied a second time. Consequently the first and last terms have the correct contraction and the middle one has the **opposite** contraction. To finish the check one must show that the middle contribution can be nonzero for actual fermion fields.

Use a normalized odd-site plane wave of colour 1 with momentum $(-\pi/2,0,0,\pi/4)$ and any constant unit spinor for the middle pseudofermion. The effective first component is $p=\pi/2+t$ due to the link phase. The remaining fields may be arbitrary. Define

$$
 w=1.265/4.3,\quad a=1+3w-0.064,\quad
 c=w(2+\cos p)+1/\sqrt 2,\quad s^2=w^2\sin^2 p+1/2 .
$$

Here $aI$ is the [flat clover block](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/clover_term_qdp_w.h#L264-L283), and $w$ follows from the [anisotropy coefficients](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/io/aniso_io.cc#L63-L79). In the [Wilson stencil](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/lwldslash_w.h#L228-L267) the hopping matrix divided by two is $B=cI-i\gamma\cdot s$ with real components of $s$ and Euclidean gamma matrices. The [untwisted symmetric Schur operator](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/seoprec_clover_linop_w.cc#L145-L172) is $R=I-B^2/a^2$. Hence $R^\dagger R=RR^\dagger=L I$ with

$$
 L=\left(1+\frac{c^2+s^2}{a^2}\right)^2-\frac{4c^2}{a^2},\qquad
 L'(0)=\frac{-4wc}{a^4}(c^2+s^2-a^2)\ne 0 .
$$

Indeed $c^2+s^2=1+2\sqrt 2 w+5w^2<2.27$ at zero and $a^2>3.30$. The [ratio wrapper](https://github.com/JeffersonLab/chroma/blob/91c587d8bf8110d8c93bc0f7c55f549a822fc1b8/lib/actions/ferm/linop/shifted_linop_w.h#L36-L52) adds $i\mu\gamma_5 a$, and $R^\dagger=\gamma_5 R\gamma_5$ here. For the middle pair $(\mu,\nu)=(0.001,0.002)$,

$$
 S_2(t)=\frac{L(t)+a^2\nu^2}{L(t)+a^2\mu^2},\qquad
 S'_2(0)=\frac{a^2(\mu^2-\nu^2)L'(0)}{(L(0)+a^2\mu^2)^2}\ne0.
$$

Thus even granting exact solves, correct raw derivatives and a correct individual stout pullback, the returned contraction differs from the intended sum by **minus twice the middle contribution**. The effect persists in a neighbourhood by continuity. A global force sign convention changes both sides together. Arbitrary single-source tests miss the error.

## What this distinguishes

The [feature version in Chroma #49](https://github.com/sunwayihep/chroma/blob/976452932ed900a02af40f5037bbdac01a5469aa/lib/update/molecdyn/monomial/two_flavor_ratio_conv_conv_multihasen_monomial_w.h#L181-L215) first sums the terms, then converts once. That is the chain-rule order. It can also avoid repeated reverse staple work and associated communication. It does not require a block solver or storing every raw force. Streaming raw additions into one accumulator suffices when the state is shared. Different link maps must be handled separately. Comparing entire branches would conflate this change with operator, solver and input changes.

A deterministic momentum translation by a function of links is volume preserving and inverted by changing the sign of its step, even when the function differs from the action gradient. A reversible composition with the correct Metropolis endpoints can still sample correctly. Reversibility alone therefore cannot validate this derivative. The issue concerns proposal quality, covariance and integration error. Claims about a particular accepted ensemble, finite solve tolerances or realized speed require separate evidence. The [512-GPU measurements](twisted-ratios.md) are not attributed to this revision.
