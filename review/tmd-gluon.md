# What cost more than ten times as much in the gluon kernel study?

[Gluon distributions](gluon-distributions.md) · [Parton measurements on shared machines](parton-machines.md) · [Gauge fixing](gauge-fixing.md)

[Avkhadiev et al., July 2026, discussion below Eq. (18)](https://arxiv.org/pdf/2607.24587#page=5) report statistical precision comparable to an early quark Collins–Soper kernel calculation at **over an order of magnitude greater computational cost**. Their reference 40 is [Shanahan, Wagman and Zhao (2021)](https://arxiv.org/pdf/2107.11930). References 41 and 42 are the later quark wave-function determinations, mentioned as harder targets. This matters because both the operator and the source budget changed.

## Reconstructing the two workloads

| Feature | Quark reference, 2021 | Gluon determination, 2026 |
|---|---|---|
| Gauge fields | MILC $48^3\times64$, $a\simeq0.12$ fm, $2+1+1$ HISQ sea, clover valence pion mass 538(1) MeV | MILC $32^3\times48$, $a\simeq0.15$ fm, $2+1+1$ HISQ sea, clover valence pion mass 172(3) MeV |
| Momentum and source sample | [Table I](https://arxiv.org/pdf/2107.11930#page=4) lists $(P^z,\eta/a,N_{\rm src},N_{\rm cfg})$. At 0.65 GeV it uses 4 sources on 96 configurations for lengths 12 and 14, and 16 on 100 for length 23. At 1.1 and 1.5 GeV it uses 4 on 449 and 16 on 596 for lengths 12 and 14. | [Setup and Eqs. (10)–(13)](https://arxiv.org/pdf/2607.24587#page=3) use 1,105 configurations and boosts from 1.03 to 2.05 GeV. The [supplement, §A and footnote 1](https://arxiv.org/pdf/2607.24587#page=10) counts **6,459,392 two-point measurements** across three streams with 3,584, 6,656 and 7,168 sources per configuration respectively. |
| Matrix element | Quasi-beam function of the pion with a quark bilinear and a staple. The paper also uses separate off-shell renormalization measurements. | A gluonic operator built with adjoint transport. The three-point function correlates pion two-point measurements with operator measurements on the same field, subtracting the factorized vacuum contribution. |
| Transverse information | Reported range $0.4<q_T<1.7$ GeV | $b_T/a=1,2,3,4$, i.e. 0.15–0.60 fm. Quoted scales $q_T$ about 0.30–1.3 GeV. |
| Computing attribution | Chroma, QLua, QUDA, QDP-JIT and QPhiX | QLua, QUDA and QDP-JIT. NERSC, Bridges-2 and USQCD facilities are credited. |

The 2026 coarse setup resembles the coarsest ensemble in [the 2024 quark analysis, Table I](https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.132.231901#page=3), including the number 1,105 and valence pion mass. That coincidence cannot substitute the 2024 calculation for the earlier reference in the cost statement or establish identical source data.

## Which combinations count as new observations?

The gluon calculation uses 16 source times on each field. Their regular spacing is $3a$ with an offset drawn from three choices. Spatial sources are randomized, with eight distinct longitudinal planes per source time. The two-point functions use gauge flow time $t_f/a^2=1$, the gluon operators and Wilson loops use 2. Opposite spatial orientations and forward and backward propagation are averaged. The source averages remain paired with the corresponding gauge-field operators. Breaking this pairing would change the connected statistical correlation needed for the matrix element.

Millions of source measurements are neither millions of independent gauge fields nor a count of independent solves for each momentum, direction and Wilson-line length. The [supplement](https://arxiv.org/pdf/2607.24587#page=10) uses Lanczos extraction with correlated nested bootstrap samples. Omitting additional short times by changing the cut from 4 to 6 gives compatible but less precise results. The main text reports agreement with fits to two-point functions and ratios across several time windows.

The analysis also reduces the raw geometric range. [Eq. (14) and the following discussion](https://arxiv.org/pdf/2607.24587#page=4) use a constant fit in staple length from 8 to 16 lattice units. At longitudinal separations of 15 and 16 fewer than three lengths remain. [Eqs. (16)–(18)](https://arxiv.org/pdf/2607.24587#page=5) select a connected interval in momentum fraction around the minimum mean fit statistic with a relative allowance of 0.5. The extraction weights by a fit probability divided by bootstrap variance. This is an analysis prescription for correlated inputs. The weight is not a posterior probability of the correct interval.

## Interpretation of the reported cost

The authors associate the larger cost and faster loss of signal with the effective doubling of the Wilson-line length in the adjoint construction. That interpretation is physically plausible. The comparison also changes the valence mass, geometry, source statistics, discretization and analysis. It does not isolate a representation-dependent runtime multiplier at fixed precision, and the cited comparison supplies no per-stage GPU counts, elapsed times or measured parallel efficiency.

The single spacing leaves cutoff uncertainty and power corrections at $b_T\lesssim0.30$ fm important. The difference between the unexpanded and conventional matching treatments can be comparable to the apparent departure from the perturbative color-factor relation $(C_A/C_F)\gamma_q$. The paper therefore constrains the gluon kernel without establishing a violation of Casimir scaling. The [quark calculation without a long staple](https://arxiv.org/pdf/2403.00664) provides evidence about quark signal quality. The projected benefit for this gluon observable remains a separate question.
