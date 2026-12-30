# Direct ensembles at real chemical potential

[Review](README.md) · [Reduced matrix and MAGMA](magma-reduction.md) · [Constrained ensembles](density-windows.md) · [Canonical phase convention](fugacity-phase.md)

Fix the lattice definition of the determinant including the rooting prescription. Absorb the positive, charge-conjugation invariant gauge weight in the reference measure. Write the remaining complex weight as $w=|w|e^{i\theta}$ and let $C=\cos\theta$. For the partition function on the real chemical-potential axis, pairing charge conjugates permits replacing $w$ with $\operatorname{Re}w$. For an observable the corresponding numerator is $\operatorname{Re}(wO)$, which need not equal $(\operatorname{Re}w)O$.

## What was simulated

* [The sign-reweighting study of Fisher zeros, Secs. 3–4](https://arxiv.org/pdf/2004.10800) uses a plaquette action, $2+1$ unimproved staggered flavors, $N_t=4$ and $N_s=8,10,12$. Masses fixed at the zero-density transition are held in lattice units. The determinant for the light quarks has real quark chemical potential $\mu$, with $\mu_s=0$. At $a\mu\simeq0.2$ the extrapolated imaginary part of the leading zero in **bare coupling** was compatible with zero, at $\mu_B/T\simeq2.4$. The authors state that the power in their volume fit could not be freely determined from those three volumes. No continuum limit was taken. A zero in complex chemical potential at fixed coupling concerns a different section of parameter space.
* [The physical-mass 2stout calculation, Eqs. (1)–(8) and Table I](https://arxiv.org/pdf/2108.09213) uses $16^3\times6$ with $LT=16/6$. At 140 MeV its real scan includes $\mu_B/T=1,1.5,2,2.2,2.5$ with 11,000–15,000 measured configurations per value. At $\mu_B/T=1.5$ the temperature scan runs from 130 to 165 MeV. The light flavors have $\mu_{u,d}=\mu_B/3$ and $\mu_s=0$. This means a strangeness chemical potential $\mu_S=\mu_B/3$ at zero charge potential. It does not impose zero strangeness density. [The conference account](https://arxiv.org/pdf/2201.00887) describes the same strategy and observables.
* [The equation-of-state comparison](https://arxiv.org/pdf/2208.05398) uses a smaller aspect ratio, $16^3\times8$, also at physical masses, with two stout steps and the same flavor path. It samples the phase-quenched ensemble at $(\mu_B/T)^2=1.5,3,4.5,6,7.5,9$ and separately samples at zero. Direct pressure constructions and integration of density agree in the tested region. A sign average on the first geometry cannot price this second calculation.

## What the average sign predicts

Let $P$ sample $|w|$ and $S$ sample $|\operatorname{Re}w|$. Write $a=E_P C$, $b=E_P|C|$. Then $dS=|C|dP/b$ and $E_S\operatorname{sgn} C=a/b$. For a phase approaching the uniform distribution, $b\to 2/\pi$. [Eq. (5) and the supplement](https://arxiv.org/pdf/2108.09213#page=3) obtain the $\pi/2$ improvement in the mean signal and quote a squared factor near 2.5 for statistics. The limit of that ratio of **signals** only needs the uniform phase limit.

To specify the variance comparison, take independent configurations and estimate each ensemble's mean factor to the same relative precision, with small nonzero $a$. The following are squared relative errors times sample count.

| Estimator | Value |
|---|---|
| Complex phase under $P$, mean squared complex deviation | $(1-a^2)/a^2$ |
| Real projection under $P$ | $(E_P C^2-a^2)/a^2$ |
| Sign under $S$ | $(b^2-a^2)/a^2$ |

The asymptotic phase-to-sign sample ratio is $\pi^2/4$ for the complex norm and **$\pi^2/8$** for the real projection, since $E_P C^2\to1/2$. For any distribution of phase, $b^2\le E_P C^2$ by Cauchy–Schwarz. This comparison concerns the precision of the two different mean factors with their own normalizations. It omits different Markov autocorrelations and costs, and says nothing universal about the ratio for a physical observable.

[An earlier random-matrix comparison, pp. 18–20](https://arxiv.org/pdf/1102.3715#page=18) already projected samples onto a real average by including conjugate partners. It distinguishes low cost per quenched draw from the much better overlap of two Metropolis ensembles. It also anticipated the difficulty of implementing an efficient sign measure in QCD. The later lattice work supplies a concrete mechanism for a restricted range of sizes.

## Why generating configurations and measuring them use different algebra

[Supplement B of the 2stout study](https://arxiv.org/pdf/2108.09213#page=8) proposes using ordinary zero-density RHMC with an additional correction ratio. With two degenerate light flavors the ambiguous roots of a complex number $D$ differ by a sign. Consequently

$$
|\operatorname{Re}\sqrt D|=\sqrt{(|D|+\operatorname{Re}D)/2}.
$$

Either sign gives the same acceptance weight. For negative real part, the equivalent $|\operatorname{Im}D|/\sqrt{2(|D|-\operatorname{Re}D)}$ avoids the cancellation in the sum. The zero determinant must be handled separately. In practice determinant magnitudes also need scaling or log representation. The sign ambiguity returns for **measurement**, where a consistent branch is essential. The argument is specific to a square root. Taking an arbitrary fourth root would in general change the absolute real part.

The acceptance step can use determinants at zero and nonzero chemical potential by elimination, while the reduced spectrum supports the sign and observables. For order $6N_s^3$ the paper quotes a ratio of 20 in asymptotic operation count between its Hessenberg reduction and elimination, about **50** in GPU time with MAGMA for this $16^3\times6$ setup. With measurements every 16 updates, measurement work still comprised about **60%** of the total. For that split, a factor $s$ on the entire measurement stage would give $1/(0.4+0.6/s)$ under serial composition. A speedup of 50 for a single subroutine or the same fraction on other lattices is not established.

A plausible distributed design separates an ordered stream of acceptance decisions from a queue of saved-field measurements. The latter must retain the correct configuration identities, rejected-state multiplicities, branch prescription and sampling intervals. With time $G$ between saved fields and service time $M$ per measurement team, $k$ independent teams require $kG\ge M$ just to avoid growing backlog in a deterministic steady stream. Sustained stochastic service needs headroom or bounded backpressure. Extra teams consume resources otherwise available for independent chains. Use measured service and transfer times, end-of-run backlog and precision of the final ratio before assigning devices. The source identifies MAGMA, but a public implementation of the study's branch tracking and accept/reject logic was not identified.

[Variance for the actual observable](sign-observables.md) and [the behavior of different continuation schemes](real-density-tests.md) are separate questions.
