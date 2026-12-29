# When the previous source changes the next Krylov space

[Review index](README.md) · [QPB v1](qpb-residual.md) · [Right-side polynomial systems](kl-forms.md) · [Reusing Krylov information](krylov-and-eigenvectors.md)

This is a source trace and a two-source counterexample in exact arithmetic for **both** unpreconditioned QPB BiCGStab v2 overlap paths. A nonzero inherited search direction can cause an immediate breakdown for two individually easy right-hand sides. This is a different mechanism from the duplicated update of v1. It concerns the pinned library and its calling convention. It supplies no frequency estimate, benchmark or claim about the executable used in a paper.

## Which state persists?

1. [The driver](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/mainprogs/overlap-kl/invert/main.c#L921-L988) zeros the solutions and calls the appropriate initialization once. It reuses the solver for the loop over sources and finalizes after that loop. [The source loader](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/mainprogs/overlap-kl/invert/main.c#L825-L865) supports multiple point or stochastic sources. Its file option is limited to a single spinor. The freely chosen pair below uses the library interface.
2. The one-level version has [static workspace](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L19-L25) and [zeros it on initialization](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L76-L98). [The solve](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L171-L225) resets the scalars and forms $r_0=r=b/c-Ay_0$, but retains $p$ and $u$ in slots 2 and 3. Here $A=MQ/c$ in the [right-side formulation](kl-forms.md). The two-level version has the same [storage](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L19-L25), [initialization](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L118-L140) and [first update](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L213-L266).
3. On a new solve with nonzero $r$, the initial scalar ratio is $(r_0,r)/\|r\|^2=1$ and the reset $\alpha/\omega=1$. The first direction is therefore
   $$p_{\rm new}=r+p_{\rm old}-u_{\rm old}.$$
   The old vectors vanish on a fresh initialization. In the unpreconditioned path $u_{\rm old}=A p_{\rm old}$ after a completed update. The [one-level exit](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11_mult.c#L234-L282) and [two-level exit](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_bicgstab_kl11kl11_mult.c#L276-L324) reuse the residual workspace for reconstruction while leaving these directions intact.
4. For comparison, [PETSc's BiCGStab solve, lines 63–105](https://petsc.org/main/src/ksp/ksp/impls/bcgs/bcgs.c.html#l00063) sets its direction and image to zero **at the start of the solve**. It tests for a zero projection denominator and separately handles the case when the intermediate vector is already zero. [Barrett et al., §2.3.8 and Fig. 2.10](https://netlib.org/templates/templates.pdf#page=34) discuss the need for the intermediate test.

## A pair with an arbitrarily small stopping tolerance

Take a single rank, periodic free Wilson links on an even lattice, no clover, $\rho=m=1$, no preconditioner and zero initial solutions. Work in the orthonormal constant and single-axis alternating modes. On this span $D=\operatorname{diag}(-1,1)$ and $X^2=I$. Thus $P=Q=4I$ for one KL11 and $P=Q=256I$ for two. Since $c=1/2$ and $d=3$, the nonsingular transformed block in the two cases is

$$A=L\operatorname{diag}(1,2),\qquad L=8\quad\text{or}\quad512.$$

The complete free Wilson problem here is nonsingular as well. A vanishing eigenvalue of $dQ+DP$ would require a real negative free kernel eigenvalue since $P,Q$ are positive and scalar at each momentum. This requires all sines to vanish and the only negative corner is $D=-1$, where $dQ-P=2Q$.

Use the scaled sources $h=b/c$ and any squared relative tolerance $0<\epsilon<1$. Let $h_1=(1,\eta)^T$ with $\eta>0$. On a fresh initialization $p=h_1$ and $u=A h_1$. The first intermediate residual $s=h_1-\alpha u$ and the stabilization coefficient are

$$
 s=\frac{\eta}{1+2\eta^2}(\eta,-1)^T,\qquad
 \omega=\frac{\eta^2+2}{L(\eta^2+4)}.
$$

This follows from $\alpha=(h_1,h_1)/(h_1,A h_1)$ and $\omega=(As,s)/(As,As)$. Both denominators are nonzero. The squared relative residual after this full update is

$$
 F(\eta)=\frac{\|s-\omega As\|^2}{\|h_1\|^2}
 =\frac{\eta^4}{(1+2\eta^2)^2(\eta^2+4)(1+\eta^2)} .
$$

Now take $h_2=(A-I)h_1=(L-1,(2L-1)\eta)^T$. A fresh second solve has squared ratio $F((2L-1)\eta/(L-1))$. Both ratios tend to zero with $\eta$. Take a positive $\eta$ small enough that both pass and an iteration limit allowing the next loop test. Thus both fresh solves terminate after one full update without a zero intermediate residual.

With a shared initialization, the first update of the second solve instead gives

$$
 p_{\rm new}=h_2+h_1-Ah_1=0,\qquad
 (r_0,A p_{\rm new})=0,\qquad (r_0,r)=\|h_2\|^2>0.
$$

The attempted $\alpha$ division has a zero denominator. [The complex division macro](https://github.com/g-koutsou/qpb/blob/92617bf32192edf3f65d4304892530a37fc640f4/lib/qpb_types.h#L167-L179) uses the reciprocal squared modulus. There is no preceding breakdown branch at these call sites. This calculation isolates the effect of direction reuse with the same operator, source and zero guess as the successful fresh solve.

The effect is not limited to the exact equality. Perturb the second scaled source to $h_2+\xi z$, taking fixed real $z\ne0$ in this span with $(h_2,Az)=0$. Then $p_{\rm new}=\xi z$ and the projection denominator is $\xi^2(z,Az)>0$ when $\xi\ne0$. The numerator tends to a positive constant. The first correction and the intermediate residual grow like $1/|\xi|$. By continuity the fresh run still passes if its tolerance inequality was strict. This describes a sensitive set of problems. Floating-point cancellation, input representability and a particular stopping threshold determine how it manifests in an actual run.

## Reuse with a stated contract

Storage can be retained while replacing the first direction by the current residual and skipping all reads of the old direction and image on that step. This saves two field resets and requires no new collective. Intentional recycling requires its own projected initial residual and algorithm. Independently, if $s=0$ after the first part of a step, applying $A$ and dividing by $\|As\|^2$ is invalid even on a fresh solve. In a distributed implementation an existing zero norm can trigger the additional test only on that branch. Accuracy still refers to the reconstructed physical vector. For grouped or split-grid sources the allocation order should not silently change the mathematical initialization.
