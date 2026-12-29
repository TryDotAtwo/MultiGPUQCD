# Determinant sign on Wilson ensembles

[Review index](README.md) · [Strange and light weights](wilson-reweighting.md) · [Rational correction](rational-guard.md) · [Determinant lemmas](determinant-corrections.md)

The sign of a nonsingular, one-flavour, $\gamma_5$-Hermitian Dirac matrix is a separate factor in a signed expectation. A simulation of the magnitude, even with an exact rational correction to the magnitude, still needs it. A second negative real eigenvalue reverses the conclusion reached after finding just one. At a determinant zero the sign-ratio argument below is inapplicable. A complex determinant at generic real chemical potential and a Pfaffian with a square equal to a determinant pose different questions.

## Three competing routes and the evidence that separates them

* [Neff (2001), pp. 1–3](https://arxiv.org/pdf/hep-lat/0110076) maps a spectral wedge through a polynomial. For the even–odd Wilson case the smaller $8^4$ problem took **longer** with the transformation, while $12^3\times24$ gave a factor 1.6 on the systems studied. [Bergner and Wuilloud (2011), §§IV–VII](https://arxiv.org/pdf/1104.1363) use successive polynomial transformations to limit the dense unwanted region and accelerate Arnoldi. Too few iterations can miss modes. They also report comparable outer-region performance with Faber polynomials. Count operator applications, restarts, basis storage and the expensive tail over fields.
* [Mohler and Schaefer (2020), §4 and Fig. 1](https://arxiv.org/pdf/2003.13359) use PRIMME on a Hermitian even–odd problem, change the mass and match branches by eigenvector overlaps. A derivative at one mass can mislead when modes mix. A crossing can be far away even on the first field after a sign change. For $D(m)=D(0)+mI$, a simple eigenvalue of $\gamma_5 D(m)$ has derivative $\langle\gamma_5\rangle$. After Schur elimination differentiate the inverse odd block as well. Mass changes and shifts of the reduced spectrum need separate implementations.
* [Tripathy and Padmanath (2026 preprint), §§II–IV, Apps. B–C](https://arxiv.org/html/2609.28646v1) work at fixed mass, with FEAST, singular-value exclusions and an adapted shifted DFL-SAP-GCR. With even/odd diagonal blocks $R_e,R_o$, their matrix is $A=R_e-D_{eo}R_o^{-1}D_{oe}$. The factor $\det R_o$ was positive on their fields. Check or carry that local sign on other inputs. The cited 2020 sample did not encounter two negative real modes. The 2026 study includes such fields. The samples and the paths through operator space differ.

[Table I, Fig. 1 and Fig. 2](https://arxiv.org/pdf/2609.28646) give a useful controlled comparison within one stream and an exception across streams. The authors used Xeon Platinum 8358 CPUs at IMSc, trial width four and the prescribed boundary conditions on the trial vectors.

| CLS field | Lattice and CPU cores | Negative real modes of $A$ | Left edge | Wall seconds |
|---|---|---|---|---:|
| S400r001 n930 | $128\times32^3$, 128 | none | −0.10 | 167 |
| S400r001 n934 | same | one shallow | −0.10 | 268 |
| S400r001 n938 | same | one deeper | −0.12 | 226 |
| C102r005 n56 | $96\times48^3$, 192 | two, one near −1.74 | −2.20 | 498 |

Their ordinary setting has eight quadrature nodes, two FEAST iterations, aspect ratio 0.2 and shifted-solve tolerance $10^{-3}$. For n56 they report twelve nodes, aspect ratio about 0.01 and $10^{-5}$. The values are empirical. Capturing only the shallow mode would give the opposite sign. Even within S400, the deeper solution took less time than the shallower one. Table I is a selected comparison of signs and configurations. It supplies neither incidence rates nor multi-GPU scaling. The authors' convergence tests give positive evidence on these fields. A general certificate would require more.

## Which count suffices?

Here and below the deductions are finite-matrix analysis. Let $J=J^\dagger=J^{-1}$ and $A^\dagger=JAJ$. Conjugate eigenvalues have equal algebraic multiplicity. Take a conjugation-symmetric region with no spectrum on the boundary, all negative real eigenvalues inside and no nonnegative real eigenvalues inside. Then for its Riesz projector $P$,

$$\operatorname{sign}\det A=(-1)^{\operatorname{rank}P}.$$

Each non-real pair adds two per multiplicity and rank counts the full generalized eigenspaces. This needs no threshold on the imaginary part of a nearly real Ritz value. **There are two traps.**

1. The published ellipse extends to $+10^{-4}$. Using *all* its modes for this parity rule would require excluding or separately counting positive modes there. The paper instead selects negative real solutions. Moving the boundary to zero changes the conditioning of the resolvents.
2. Rank of $PY$ can be smaller than rank of $P$. For instance, take a diagonal matrix with entries $-2,-1,1,2$, a contour around both negative values and three trial columns $e_2,e_3,e_4$. One negative vector has exact zero residual, the trial space is unsaturated, and parity from the returned span is wrong. Generic continuous random trials have better exact-arithmetic properties when wide enough, but finite precision, filtered overlap and the unknown count remain. This example describes an inference failure, not an observed failure on CLS.

A second identity uses $H(t)=J(A-tI)$, Hermitian at real $t$. With $n_-$ the negative inertia,

$$\operatorname{sign}\det(A-tI)=(\det J)(-1)^{n_-(H(t))}.$$

Thus parity of the difference in endpoint inertias suffices for a ratio even if branches meet, turn or cross several times. A left endpoint $t<-\|A\|_2$ has positive determinant. Full sparse indefinite factorization can make this identity impractical. A useful question is how much of the inertia one must actually compute.

## What does the left boundary prove?

For $G=(A+A^\dagger)/2$, $\min\operatorname{Re}\lambda(A)\ge\lambda_{\min}(G)$. At any real $s$,

$$|\lambda(A)-s|\ \ge\ \sigma_{\min}(A-sI)=\min_j|\lambda_j(H(s))|.$$

The inequality follows by applying the shifted matrix to a unit eigenvector. The equality uses unitarity of $J$. Certified lower radii therefore exclude **open** intervals. To discard a closed segment, start at or below a proven left bound and cover it with strictly overlapping intervals, with the endpoints covered too. Touching radii can leave a root at the common endpoint.

The paper explicitly distinguishes estimates from exact singular values. Section III rounds a coarse extremal estimate down to two decimal places. Appendix B uses three probes with a relative buffer 0.15 clipped to [0.02, 0.05]. A minimum Ritz value of $G$ in a subspace is an **upper** bound on the unrestricted minimum. The same direction issue applies when minimizing the residual norm over a restricted sphere to estimate a singular value. Rounding down by a fixed decimal increment cannot close an unknown gap. Even an exact eigenpair need not be the extreme one.

Possible sufficient evidence includes a lower Gershgorin bound on $G$, or for a shift an approximate left inverse $B$ with proven $\|I-B(A-sI)\|_2\le\epsilon<1$, giving radius $(1-\epsilon)/\|B\|_2$ using an upper norm bound. A few probe-vector residuals do not establish this operator inequality. Tight bounds, coverage **inside** the contour and finite-precision validation may cost more than finding candidate modes. Keep a result unresolved if the required assurance cannot be met. No new timings or novelty claim follow from these deductions.
