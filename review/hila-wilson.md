# HILA and the support of a projected Wilson hop

Two opposite half spinors have the same type and size. A correct schedule for their exchange can still evaluate the wrong operator. Here is a source-level example with an analytic witness. It is narrowly about the expressions in the linked headers. No executable, published fermion ensemble or benchmark is inferred to have used them.

## What changed

The [two-direction refactoring](https://github.com/CFT-HY/HILA/commit/6d9c0436c9c5c0585e12117187fbe8b89219ccd5) changed the old backward read of a pre-multiplied half spinor at X−dir while introducing separate buffers. The following can be checked together at revision aca7687.

* The [direction loop](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/plumbing/coordinates.h#L49-L58) covers each positive axis once. Negation selects a distinct buffer in the second half of the direction range.
* The [accumulating hop](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/dirac/wilson.h#L24-L52) writes $U_\mu^\dagger(y)P_{-s}\psi(y)$ to the negative slot, and $P_s\psi(y)$ to the positive slot. Both fetches are requested. Here $P_s$ denotes the **two-row** map and $E_s$ its expansion, with $E_s P_s=1+s\gamma_\mu$ in this convention.
* Both terms read the positive slot at $x+\hat\mu$. The sign on the second expansion changes but the projected data do not. The [overwrite form](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/dirac/wilson.h#L58-L100) does the same for the first and remaining axes. The [diagonal](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/dirac/wilson.h#L103-L119) is identity. Compare [full apply and dagger](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/dirac/wilson.h#L202-L213) and the [two-hop even operator](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/dirac/wilson.h#L294-L310).
* The same indices are present at revision 56e850c in [accumulate](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/dirac/wilson.h#L20-L45) and [overwrite](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/dirac/wilson.h#L54-L85), including the separate first-direction loop. See [direction semantics](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/plumbing/coordinates.h#L78-L98), [full](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/dirac/wilson.h#L171-L181) and [even–odd](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/dirac/wilson.h#L260-L277) call sites. For comparison the [staggered expression](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/dirac/staggered.h#L46-L64) reads its pre-multiplied field at X−dir.

For a positive axis, the intended contribution inside the $-\kappa$ factor is

$$
U_\mu(x)E_sP_s\psi(x+\hat\mu)
+E_{-s}U_\mu^\dagger(x-\hat\mu)P_{-s}\psi(x-\hat\mu).
$$

The second summand as written is $E_{-s}P_s\psi(x+\hat\mu)$. The backward operand demanded by these producers is **vtemp[−dir][X−dir]**, with the negative-sign expansion. This specifies the data dependency. Restoring an entire working application would also require checking boundary handling, types, generated code and its consumers.

## Three discriminating deductions

Use four dimensions, even periodic lengths at least six, identity gauge links, real $\kappa\ne0$ and sites away from a wrap. These conditions just isolate paths. For unit colour $c$ put $e=(c,0,0,0)^T$. In the x direction see the actual [projection](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/datatypes/wilson_vector.h#L350-L364) and [expansion](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/libraries/datatypes/wilson_vector.h#L408-L423) at the earlier revision.

1. With $\psi=\delta_{x-\hat x}e$ and $s=+1$, the intended result at $x$ is $-\kappa(c,0,0,ic)^T$. The displayed implementation gives zero. Moving that neighbour across a rank boundary changes no part of the proof.
2. With $a=\delta_x e$ and $b=\delta_{x+\hat x} e$, each expansion of the forward projection contributes $c$ to the top spin. Thus the literal $\langle a,D b\rangle=-2\kappa$, whereas $\langle D_{\rm dagger}a,b\rangle=0$ because reversing the sign does not reverse any shift. The two expressions also have different gauge transformation laws. The second reads a colour at $x+\hat x$ without a transporter, so a gauge transformation there with $G(x)=1$ changes the result for generic $c$.
3. Put $x$ even and the source at $x-2\hat x$. In $1-\kappa^2H_{eo}H_{oe}$ there is one shortest path and its spin factor is $(1-\gamma_x)^2=2(1-\gamma_x)$. The literal two forward reads have no such path. Restriction to one parity does not repair the support.

Even an internally tiny [solver residual](precision-and-reductions.md) can be measured against the same incorrect expression. An adjoint identity detects this particular mismatch, though mutually adjoint wrong operators can pass it. A point source also tests the displacement and coefficient. HILA already contains a randomized adjoint assertion in the [earlier](https://github.com/CFT-HY/HILA/blob/aca7687251c2329f933aa1f20183b52ff7cef358/applications/test_cases/test_CG.cpp#L151-L178) and [later](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/applications/test_cases/test_CG.cpp#L135-L155) trees. Its presence alone says nothing about whether it was built, enabled or passed.

## Limits of attribution

At the later revision compare [underscored names in the hop](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/dirac/wilson.h#L11-L20) with [CamelCase aliases](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/datatypes/wilson_vector.h#L248-L253) and a [class with the half-vector alias name](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/libraries/datatypes/wilson_vector.h#L425-L435). There are separate source compatibility questions. The numerical witness uses the explicit earlier spin maps and the written spatial indices. It does not depend on assuming a successful recent build.

A [two-colour example](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/applications/Wilson/Wilson.h#L16-L32) connects an [adjoint even–odd Wilson operator to two Hasenbusch terms](https://github.com/CFT-HY/HILA/blob/56e850c85db94fc13565af4f30e2613cef0c2b2e/applications/Wilson/Wilson.cpp#L25-L46). This is a possible consumer at the source level. In contrast, the [finite-temperature SU(N) study, Sec. II and footnote 1](https://arxiv.org/pdf/2506.15509#page=2) uses HILA for a pure-gauge update, one heat bath and four overrelaxation sweeps through SU(2) subgroups. The authors saw little benefit from full SU(N) overrelaxation and found the $N_t=5$ cutoff effects too large for their continuum extrapolation. Neither observation tests this Wilson path. See also the [archived software](https://zenodo.org/records/17557835) and the [separate transport study](hila-communication.md).
