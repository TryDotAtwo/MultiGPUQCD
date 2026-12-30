# A charm mass does not determine a unique Naik input

[Review](README.md) · [HISQ fusion](hisq-fusion.md) · [Rational endpoints](rhmc-endpoints.md) · [Shifted systems](shifted-columns.md)

**For the $24^3\times64$ sea ensemble with $am_c=0.635$, matching the table and matching the stated bare-mass series give different answers.** The later ensemble paper explains the exception. The active expression in a PyQUDA example reproduces the table to the displayed precision. Substituting the commented expression would change the simulated action. A second issue for acceleration is that a change of coefficient in general destroys even the common Krylov space for a single source.

## Resolve the apparent disagreement

Use lattice units. Write $m$ for the action mass and $E$ for the free rest energy. [Follana et al., arXiv Eqs. 19–21](https://arxiv.org/pdf/hep-lat/0610092#page=5) and [Bazavov et al., 2018, Appendix A](https://arxiv.org/pdf/1712.09262#page=49) use the following rest-mass polynomial through degree eight,

$$
R(z)=-\frac{27}{40}z^2+\frac{327}{1120}z^4
-\frac{5843}{53760}z^6+\frac{153607}{3942400}z^8 .
$$

Here $z=E$. Invert the mass relation or use [Davies et al., Eqs. 6–7](https://arxiv.org/pdf/1008.4018#page=4). Through the required order,
$E=m(1-3m^4/80+23m^6/2240+O(m^8))$.
Re-expanding $R(E)$ gives the polynomial in the **bare** mass,

$$
B(m)=-\frac{27}{40}m^2+\frac{327}{1120}m^4
-\frac{15607}{268800}m^6-\frac{73697}{3942400}m^8 .
$$

This is the expression in [Lattice 2009, Eq. 4.1](https://arxiv.org/pdf/0911.0869#page=6), [the 2010 HISQ paper, Eq. A6](https://arxiv.org/pdf/1004.0342#page=23), and [MILC's auxiliary generator](https://github.com/milc-qcd/milc_qcd/blob/cda70978b154dbf6de2f5997c3deaeec0ac40a8f/ks_imp_rhmc/remez-milc/calc_eps_naik.pl#L1-L20). The valence study [arXiv:1407.3772, p. 9](https://arxiv.org/pdf/1407.3772#page=9) also describes a combined expansion. A valence prescription alone cannot identify a stored sea ensemble.

At fixed numerical input the exact polynomial difference is

$$
B(m)-R(m)=m^6\left(\frac{81}{1600}-\frac{227304}{3942400}m^2\right).
$$

The difference has the same positive sign for all masses in the table below. The table evaluates the two finite polynomials at the **same printed mass**. It does not equate $R(m)$ with $R(E)$.

| $m$ | $R(m)$ | $B(m)$ | [2010 Table I](https://arxiv.org/pdf/1004.0342#page=5) | [Later Table IV](https://arxiv.org/pdf/1212.4768#page=9) |
|---|---:|---:|---:|---:|
| 0.838 | −0.3582 | ≈ −0.3547 | −0.3582 | −0.3582* |
| 0.635 | −0.2308 | ≈ −0.2290 | −0.2308 | −0.2308* |
| 0.440 | ≈ −0.1205 | ≈ −0.1202 | −0.1205 | −0.1204 |
| 0.432 | ≈ −0.1165 | ≈ −0.1162 | — | −0.1162 |

The later authors identify the two starred cases as inserting the bare mass where the tree-level mass would enter, a difference beginning at sixth order. That resolves the first two rows despite the generic wording of the earlier appendix. The $0.440$ row is worth retaining as an unresolved provenance question. The printed numbers differ between papers and a rounded mass or a prescription alone is insufficient to reconstruct the original input deck. For $0.432$ the bare-mass polynomial is compatible with the later table. This is consistency, not proof of which generator ran.

The [PyQUDA example](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/tests/test_field.py#L14-L41) sets $\beta=6.00$, $u_0=0.86372$, $(m_l,m_s,m_c)=(0.0102,0.0509,0.635)$ with the starred geometry. Its active line computes $R(m_c)$, and the preceding comment gives $B(m_c)$. The [smaller example](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/tests/test_hmc_hisq.py#L20-L32) uses $-0.116203$ with $m_c=0.432$. Only the coefficient comparison is warranted. The first example starts from a fresh gauge by default and uses MD degrees 7,6,6,6,5. The 2010 paper reports 9,7,7,7,7 for evolution and 11,9,9,9,9 for refresh and endpoints. The small example uses those degree pairs but [calls the default endpoint](https://github.com/CLQCD/PyQUDA/blob/138d8ad6e4d6e0805ecc7ec0a59a45febe0482ce/tests/test_hmc_hisq.py#L40-L55), a separate [choice of rational function](rhmc-endpoints.md). None of these matches establishes trajectory equivalence.

## Tree-level sensitivity at fixed bare mass

Let $s=\sinh E$, $c=\cosh E$, $F(E)=s-(1+e)s^3/6$ and $e$ denote the Naik correction. The physical rest pole obeys $F(E)=m$ with $F'(E)>0$. The spatial linear term has unit coefficient, so $v^2=\partial E(\mathbf p)^2/\partial|\mathbf p|^2$ at zero momentum is $E/(mF'(E))$. Imposing $v^2=1$ gives the cited exact tree-level relation

$$
e=\frac{4-2\sqrt{1+3E/(sc)}}{s^2}-1,\qquad
m=s\frac{1+\sqrt{1+3E/(sc)}}{3}.
$$

For a change of $e$ at **fixed** $m$, eliminating $e$ on the pole gives $F'=c(3m/s-2)$. Along this branch

$$
\frac{dE}{de}=\frac{s^3}{6F'}>0,\qquad
\frac{d}{dE}\{c(3m/s-2)\}=-3m/s^2-2s<0.
$$

Thus $v^2$ strictly increases with $e$. For $0<1+e\le1$ and the tabulated masses this branch exists throughout the interpolation between the two choices. Indeed the maximum of $F$ on the increasing branch is $(2/3)\sqrt{2/(1+e)}$, larger than every mass here. The sign of the change is determined even without fitting a meson. This argument concerns the free quark. It does not predict the measured interacting $\eta_c$ dispersion, changes in the sea determinant or a continuum shift.

## Can different Naik choices share a multi-shift solve?

For fixed links $D_e=D_0+e\,\Delta D$. The even operator $A_e=-D_{eo,e}D_{oe,e}$ is quadratic in $e$. With one $e$ the masses enter as scalar shifts $4m_i^2$ in the convention of [the QUDA call](hisq-fusion.md). Across different $e$ there is a stronger obstruction than the appearance of extra matrix terms.

**Example for any two distinct $e_1,e_2\ge-1$.** Use a periodic even lattice with constant diagonal SU(3) links. From the flat-field symbol, a direction with $x=\sin^2 q$ contributes $4d_e(x)$, where $d_e(x)=x(1+(1+e)x/6)^2$. Different directions add because the staggered differences anticommute on a flat field. Choose $0<x\le1$ and $y$ with $2d_{e_1}(y)=d_{e_1}(x)$. Strict increase gives $0<y<x$.

Give color one angle $\arcsin\sqrt x$ in one direction and zero elsewhere. Give color two angle $\arcsin\sqrt y$ in two directions and zero elsewhere. In each direction the third angle is minus the sum of the first two. On the constant even modes of the first two colors the eigenvalues of $A_{e_1}$ coincide. Those of $A_{e_2}$ differ because $d_{e_2}(u)/d_{e_1}(u)$ is strictly monotone for $u>0$.

Take the equally weighted unit sum $b$ of these modes. Every polynomial Krylov vector of $A_{e_1}$ from $b$ lies in $\operatorname{span}(b)$, including after any scalar shift. The inverse of $A_{e_2}+\sigma I$ on $b$ is outside that space. If $a_1,a_2$ are the two positive shifted eigenvalues, even the **minimum relative residual** over that first space is

$$
\min_t \sqrt{\tfrac12[(1-ta_1)^2+(1-ta_2)^2]}
=\frac{|a_1-a_2|}{\sqrt{2(a_1^2+a_2^2)}}.
$$

Both matrices commute in this example. Simultaneous diagonalizability does not restore the lost source direction. Sharing work is still plausible at the level of link construction, halo data for a common input, block spaces enlarged with independent directions, or a reusable preconditioner. Cost those against independent groups with true residuals for each target. Preserve the explicit sea and valence coefficients in the workload definition before deciding that two performance records describe the same problem.
