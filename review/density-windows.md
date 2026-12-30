# Constraining a collective variable at nonzero baryon density

[Review](README.md) · [LLR intervals](llr-windows.md) · [Entropy contours](entropy-contours.md) · [Imaginary chemical potential](imaginary-hisq.md)

A density-of-states calculation exposes a large parallel dimension across values of a collective variable. The physics payoff depends on what is estimated **within** each restricted ensemble and how different parts of the integral cancel each other. A long list of independently accelerated windows can still miss the transition or the correct normalization.

## Different tests of the idea

| Primary evidence | What changed under the constraint | Boundary of the result |
|---|---|---|
| [Fodor, Katz and Schmidt, Secs. 3–5](https://arxiv.org/pdf/hep-lat/0701022) | Small boxes, four degenerate unimproved staggered flavors, plaquette density and phase reweighting. They reported a triple point around quark chemical potential 300 MeV at $N_t=6$, with $T$ at most about 137 MeV. | They stress large cutoff effects and absence of thermodynamic and continuum limits. This is neither a physical-mass critical endpoint nor a baryon chemical potential of 300 MeV. |
| [WHOT-QCD, summary](https://arxiv.org/pdf/1212.0890#page=7) | Two improved Wilson flavors. Histograms of generalized plaquette and log determinant magnitude from the phase-quenched theory, with a cumulant treatment of the phase. | The phase reduces curvature. Curvature compatible with zero near $\mu/T=4$ was reported, without finding a negative region in the scanned parameters. |
| [Garron and Langfeld, conclusions](https://arxiv.org/pdf/1605.02709#page=12) | Heavy-dense approximation, $8^4$. LLR resolves a phase expectation as small as $10^{-6}$ in the intermediate regime. | Near onset the theory is almost real again but the broad distribution with oscillatory slopes makes the Fourier transform difficult. Ordinary reweighting works there. Small phase alone does not rank the methods. |
| [Endrődi et al., Sec. IV](https://arxiv.org/pdf/1807.08326#page=15) | Four staggered flavors. Low pion condensate improves individual reweighting factors, and constraining gauge action can be cheaper. | Both tails still matter in the integral. Cutting to favorable configurations produced no stable plateau. The sign problem became severe around quark $\mu=m_\pi/2$. |
| [Topological charge at high temperature, Sec. 2](https://arxiv.org/pdf/2101.03383) | In pure gauge theory a smooth charge proxy, four stout steps at 0.1 in the typical setup, Gaussian stiffness 1000 and a constraint force every third or fourth step. Adjacent centers exchange by a Metropolis test. | This is a precedent for balancing a stiff force against sector coverage. Their integrated errors retain correlations between centers. Neither the parameter value nor this schedule carries over by dimensional reasoning to another collective variable. |

## A physical-mass study with a different continuation

[Borsányi et al., Eqs. (1)–(11), Figs. 1–4](https://arxiv.org/pdf/2611.37783) measure the real part $\phi$ of a bare 4HEX-smeared Polyakov loop. The constraint contributes a Gaussian factor $\exp[-P(\phi-c)^2/2]$ in sampling, included in the molecular dynamics and acceptance step. At each center $c$ the zero-density calculation supplies $P(\langle\phi\rangle_c-c)=\partial_c\log\rho(c,0)$ and stochastic estimates of the even derivatives of $\log\rho$ through order six. Charge conjugation leaves the constraint invariant. The authors integrate the first quantity and use Bayesian quintic spline fits to carry interpolation uncertainty through the reconstruction.

Write $v=(LT)^3$, $z=\mu_B/T$. The approximated constrained log weight is

$$
\log\rho(c,z)\simeq \log\rho(c,0)+v\sum_{k=1}^K\frac{\chi_{2k}(c)z^{2k}}{(2k)!}.
$$

The order of operations matters. Exponentiating and integrating this expression over $c$ generates contributions of arbitrarily high order to the pressure. It does not measure all those coefficients. The constraint explores configurations rare at zero density. The continuation in $z$ is still required.

The simulations use physical quark masses at a fixed spacing of about 0.2 fm, 36 centers at each temperature and 70,000–100,000 configurations per constraint. These counts establish neither the number of independent samples nor the number of simultaneous devices.

| Temperature | Geometry | Approximate $\mu_B$ in MeV at orders 2, 4, 6 from Fig. 3 | What persists at each order's own transition estimate |
|---|---|---|---|
| 80 MeV | $24^3\times12$ | 2861, 1460, 1251 | Two minima at all three orders |
| 96 MeV | $24^3\times10$ | 2055, 1242, 965 | A broad minimum. Two shallow minima at leading order disappear at higher orders. |
| 120 MeV | $20^3\times8$ | 1184, 840, 685 | One approximately parabolic well |

The order-six values correspond to $z$ around 15.6, 10 and 5.7. [Figure 1](https://arxiv.org/pdf/2611.37783#page=2) uses equal depths at the lowest temperature and minimum curvature at the minimum in the other two cases. These are different diagnostics. A tenfold drop in successive constrained susceptibilities alone cannot control the retained terms. Their absolute ratio also contains $z^2/[(2k+2)(2k+1)]$, and derivatives with respect to $z$ alter that factor. [Figure 4 and discussion](https://arxiv.org/pdf/2611.37783#page=5) explicitly identify an order-six contribution to the baryon density larger than the order-four contribution.

Volume comparisons of the coefficients at 80 MeV do not establish finite-size scaling of the peak weights, barrier or critical exponents. Varying only the explicit factor $v$ in a fitted potential is a model for volume dependence. It does not supply the missing distributions on several physical volumes or the continuum limit. A smooth finite-volume potential can give a very steep crossover upon integration. Apparent jumps in a plot of a finite box require the same qualification.

## Which parts can be reused?

The paper reports agreement with applying the constraint by reweighting at moderate chemical potential. Direct sampling of additional centers addresses insufficient overlap beyond it. A Metropolis correction for the constrained trajectory does not establish exchange between centers. I could not establish a numerical $P$, a stiffness scan, the exact center list or an exchange schedule from the methods description. [The cited archive](https://doi.org/10.5281/zenodo.24595853) is the appropriate place to check for joint resamples, normalization information and coverage. Its file inventory was not established here. No covariance or raw-field availability is inferred from the plotted bands.

At fixed discretization a less expensive diagnostic may precede any new constrained simulation. [Gaussian transport](window-transport.md) describes the exact transformation to a softer constraint when sufficient coverage and derivatives are available. It separates sensitivity to the width of the smoothing from the loss of information due to omitted orders.
