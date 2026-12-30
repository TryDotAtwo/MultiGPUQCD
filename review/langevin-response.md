# Which derivative of the pressure is measured?

[Review](README.md) · [Hot equation of state](langevin-eos.md) · [Entropy contours](entropy-contours.md) · [Finite-data ambiguity](finite-angle-information.md)

The [complex Langevin pressure fit, Eqs. 12–13](https://arxiv.org/pdf/2604.19649v2#page=4) gives a convenient test of how a small error in a bulk quantity can affect a response. The following is an analytic sensitivity calculation. It does not claim that the data have the perturbation used below.

## Keep the path fixed

Write $\mu=\mu_B$, $z=\mu/T$, $F=p/T^4$, $D=T\partial_T|_z$. Work at fixed volume or in a thermodynamic regime with negligible volume dependence. Treat the chosen path through the chemical potentials as a one-charge system with conjugate density $n$. [The light-only path](langevin-eos.md) explains when this coincides numerically with the reported baryon density. Thermodynamics gives

$$N=n/T^3=F_z,\qquad S=s/T^3=4F+DF-zF_z,\qquad E=\epsilon/T^4=3F+DF.$$

The heat response at fixed dimensional $\mu$ is

$$C_\mu/T^3=(4+D-z\partial_z)E.$$

This is the operator in [the energy study, Eqs. 9–10](https://arxiv.org/pdf/2610.38466#page=3). Holding $z$ fixed drops the last term. Holding number density fixed requires a different derivative. With subscripts on the **dimensional** pressure indicating fixed other variables, $p_{\mu\mu}\ne0$ and no other independent charge varying,

$$C_n=\left.\partial_T\epsilon\right|_n
=T\left(p_{TT}-\frac{p_{T\mu}^2}{p_{\mu\mu}}\right).$$

Indeed $d\mu/dT|_n=-p_{T\mu}/p_{\mu\mu}$ and $\epsilon=-p+Tp_T+\mu p_\mu$. Even if finite-volume effects vanish, fixed volume alone does not make the three derivatives equal. At fixed lattice aspect ratio the physical volume varies as $T^{-3}$. Any remaining volume dependence contributes an additional $-3V\partial_V$ to a logarithmic temperature derivative along that scan.

For the [sound-speed comparison at fixed entropy per baryon, Eqs. 8–9](https://arxiv.org/pdf/2611.25943#page=5), set $G=S-\sigma N$ at a specified $\sigma=s/n$ with $n\ne0$. A tangent to $G=0$ in $(\log T,z)$ is $(G_z,-DG)$. Hence

$$c_s^2=\frac{G_z(4F+DF)-(DG)F_z}
{G_z(4E+DE)-(DG)E_z}.$$

This form remains usable at a vertical tangent where solving for $dz/dT$ fails, provided the gradient and denominator are nonzero. It does not cure uncertainty near a vanishing denominator. The same covariance matters again when forming the inverse product of sound speed squared and enthalpy in the compressibility.

## A direction inside the published polynomial family

The fit permits terms $T^jz^{2k}$ for $0\le j\le2$ and $1\le k\le3$. Consider a variation

$$\delta F=\eta\, (2x^2-1)(z/10)^6,\qquad x=(T-430\,{\rm MeV})/(170\,{\rm MeV}).$$

This is inside that family, preserves charge-conjugation parity and leaves the zero-density pressure and the second and fourth derivatives at zero unchanged. Its magnitude is at most $|\eta|$ across the published rectangle. At $T=600$ MeV and $z=10$, put $r=600/170$. Then

$$\delta N=0.6\eta,\qquad
\delta E=(3+4r)\eta,\qquad
\delta(C_\mu/T^3)=(-6+8r+4r^2)\eta\simeq72.1\eta.$$

The last equation follows from $(4+D-6)(3+D)=D^2+D-6$ on a $z^6$ term and $D^2(2x^2-1)=4r+4r^2$ at the upper endpoint. The example concerns **absolute normalized errors**, not a factor of 72 in relative uncertainty. It also does not describe the specific fit to $E$ used in the follow-up. It demonstrates why a pressure-value accuracy statement cannot simply be transferred to heat capacity, even with polynomial degree and the zero-density reference held fixed.

## Consequence for more simulations

Retain joint replicas or covariance of the density curves, pressure anchor and continuum fits. If a linearized target has coefficient gradient $g$ and covariance $\Sigma$, its propagated variance is $g^T\Sigma g$. For an independent noisy observation of $a^Tc$ with variance $v$ in a Gaussian linear model, conditioning reduces that variance by

$$\frac{(g^T\Sigma a)^2}{a^T\Sigma a+v}.$$

A noisy point can have zero leverage on a chosen response. An additional precise measurement at $z=0$ alone cannot resolve the variation above. Existing nonzero-density measurements may already constrain it. The variance reduction is a diagnostic for a stated model. An experiment decision additionally needs a loss for the downstream choice, the alternatives, correlations, remaining work and full cost. In the absence of those inputs the expression cannot select a new simulation.
