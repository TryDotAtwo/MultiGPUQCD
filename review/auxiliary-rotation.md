# An auxiliary rotation that respects color transformations

[Review](README.md) · [Nambu simulations](nambu-hmc.md) · [Gauge frames](refresh-frame.md)

A question left by [Lundstrum, Eqs. (19), (22) and (30)](https://arxiv.org/pdf/2409.18958#page=4) is how to retain an auxiliary observable without assigning a separate auxiliary variable to every color component. [Magnetic HMC](https://arxiv.org/pdf/1607.02738#page=5) also uses momentum rotations, with a different reversal rule. Below is a direct construction for group links using a scalar auxiliary momentum per block. It is a proposal with a balance argument. Its performance has not been measured here.

## Dynamics

Take a fixed partition of the momentum coordinates into blocks $b$ and one independent unit normal $r_b$ for each. With a generator normalization giving the Euclidean kinetic norm, use

$$
 H=S(U)+\tfrac12\|p\|^2+\tfrac12\sum_b r_b^2.
$$

Write $s$ for the link gradient of $S$ in the same frame as $\dot U_\ell=p_\ell U_\ell$. Let $F(U)$ be a fixed deterministic vector field of the same type. Consider

$$
 \dot p_b=-s_b+F_b r_b,\qquad
 \dot r_b=-\langle F_b,p_b\rangle .
$$

The two cross terms cancel in $\dot H$. If $F$ is the gradient of $\Phi$, $\Phi(U)+\sum_b r_b$ is also constant in continuous time. With singleton blocks the coupling is the componentwise form induced by the linear auxiliary term in Eq. (30), in a consistent generator convention. Grouping the components changes the dynamics.

If each block contains whole link algebras and $F$ transforms covariantly, adjoint gauge rotations are orthogonal within each block and $r_b$ is a scalar. All three evolution equations then commute with gauge transformations. In particular the gradient of a gauge-invariant loop function works. A singleton color component would generally rotate into other blocks.

## Exact momentum step

Freeze $U$ for a time $h$. For one block write $a=\|F\|$, $e=F/a$, $u=e^Tp$, $v=e^Ts$, $\theta=ha$, $c=\cos\theta$, $d=\sin\theta$. Resolve the vectors into the $e$ component and its orthogonal complement. Solving the forced two-dimensional rotation gives

$$
 \begin{aligned}
 u'&=cu+dr-h\,\frac{\sin\theta}{\theta}v,\\
 r'&=-du+cr+h\,\frac{1-\cos\theta}{\theta}v,\\
 p_\perp'&=p_\perp-hs_\perp,\qquad p'=p_\perp'+e u'.
 \end{aligned}
$$

Use the continuous limits, with $p'=p-hs$ and $r'=r$ when $F=0$. The second quotient can be evaluated as $(\theta/2)\operatorname{sinc}^2(\theta/2)$ with $\operatorname{sinc}(x)=\sin(x)/x$. The step is an affine map with unit determinant at each fixed $U$. Dependence of $F$ on $U$ does not affect that determinant.

For the complementary drift freeze both momenta and left-multiply every link by $\exp(hp_\ell)$. This preserves product Haar volume. The flip $(U,p,r)\mapsto(U,-p,r)$ conjugates each substep to its inverse. A palindromic composition, that flip, a full endpoint Metropolis test using $H$, and fresh initial $(p,r)$ therefore preserve the link marginal. No extra value of $\Phi$ enters the acceptance energy. The force field must be reproducible conditional on the held state. Hidden adaptive choices, momentum-dependent surrogates or a changed source from one side of the step to the other are not covered.

## What changing the block buys

One block per link in SU(3) stores one real $r$ in place of eight. The block rotation is local once the two gradients are available. A block spanning a process group needs only three sums, $\|F\|^2$, $F^T p$, and $F^T s$, for the rotation. They can share a reduction. The auxiliary scalar must have one common value. Computing a nonlocal $F$ still needs its own halo, line products or differentiated flow. Neither a small auxiliary field nor a single reduction removes those costs.

Larger blocks couple widely separated momenta through a low-rank update. They also reduce the dimension acted on by the rotation to one direction per block at fixed links. A global scalar can have negligible projection onto a particular slow mode. The exact block step avoids a splitting error between $p$ and $r$ updates, but the split between links and momenta remains. Measure any gain against the same target observable, the additional force and communication, and a comparably tuned ordinary trajectory. Zero coupling recovers the ordinary kick and drift.
