# Changing variables before hybrid Monte Carlo

[Review](README.md) · [Learned molecular dynamics](learned-md.md) · [Field transformation with dynamical quarks](field-transformed-hmc.md) · [Forces and trajectories](hmc.md)

For an invertible differentiable change of variables $U=F(V)$ the new action is
$$
S_{\rm eff}(V)=S(F(V))-\log|\det J_F(V)| .
$$
Use the Haar Jacobian, apply the chain rule **and** differentiate the log Jacobian, run a valid update in the new variables, and measure the original observables on $F(V)$. Momentum refresh in the new coordinates can change the mixing. A smaller force, a larger stable step and a shorter time to a fixed physical uncertainty are three separate claims.

## Three controlled comparisons

* [Engel and Schaefer, Sec. 4.1.3 and Tables 1–3](https://arxiv.org/pdf/1102.1852#page=10) test a leading trivializing map in two-dimensional CP$^9$. Roughly halving the force lets the MD step roughly double. Each transformed leapfrog step costs almost three times as much, leaving the trajectory about 1.5 times as expensive. Autocorrelation improves by about 1.5–1.8 depending on the observable. The authors find roughly comparable total cost. They use the same trajectory length of one and cover correlation lengths about 2.3–16.6.
* [The neural architecture comparison, Eq. (7) and Figs. 2–3](https://arxiv.org/pdf/2511.02018#page=3), is **two-dimensional U(1)**. Training uses $2^{12}$ configurations at $\beta=3$ on $32^2$ with an 80/20 split. Thirty-two epochs at batch 64 cost about 12–20 minutes on one A100. At $\beta=5,6,7$ on $32^2$ through $128^2$, the combined design shows nearly 40% reduction in $\gamma(16)=1/[1-\Gamma_Q(16)]$ in the reported comparison. A single lag cannot determine the sum of all autocorrelations, and the paper leaves step-count tuning open.
* [Jin, Sec. 4 and Fig. 3](https://arxiv.org/pdf/2405.19692#page=6) uses **four-dimensional pure SU(3)** with DBW2. The kernel uses derivatives of 6 plaquettes and 48 chairs per active link. One model uses global coefficients (GC) and 72 direction/parity layers. A network (NN) uses 32 layers with coefficients from local loop information. The comparison changes both the coefficient generator and the number of layers. On held-out streams the test measures $\Delta H$ and a Wilson-flowed energy change after **one** Omelyan 2MN step at several step sizes. Larger motion at matched $\Delta H$ suggests a mechanism. Neither this comparison nor applying the model at a second volume establishes the integrated autocorrelation of a production chain.

### Measured resource difference in the SU(3) case

[Training and force measurements](https://arxiv.org/pdf/2405.19692#page=7) use one 40 GB A100. The small volume is $8^3\times16$ at $\beta=0.7796$. Both models were trained there with target $\beta_T=0.7099$.

| Model | Training fields × epochs | Training time and peak memory | One force and peak memory |
|---|---:|---:|---:|
| Plain DBW2 | — | — | under 0.005 s, 128 MB |
| GC | 64 × 8 | 3 h, 30 GB | 1.6 s, 10 GB |
| NN | 256 × 16 | 11 h, 20 GB | 1.1 s, 8 GB |

For the reported figures the NN force costs over 220 times the untransformed gauge force and GC over 320 times. These lower bounds concern this implementation and pure gauge denominator. At $12^3\times24,\ \beta=0.8895$ the transformed evaluation exceeds the available memory and runs on CPUs. The site count grows by $(3/2)^4$, so even linear scaling of an 8 GB working set would put it near the limit. This is a consistency check, not a measured memory breakdown.

### Which operations appear in the author code?

In **nftqcd/nthmc**, [the Omelyan benchmark](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/bench/omelyan_smearnn.py#L13-L53) and [its network chain](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/bench/omelyan_smearnn.py#L93-L114) operate on directed parity subsets of links. [The stout slice](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/lib/transform.py#L240-L249) accumulates a log Jacobian. [The inverse](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/lib/transform.py#L319-L342) is iterative, so the accuracy of that inverse matters if one starts from or returns to physical coordinates. [The action](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/lib/action.py#L59-L68) includes the Jacobian with the required minus sign. [The Metropolis routine](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/lib/nthmc.py#L20-L40) selects the old or proposed state by a random mask. [A trajectory example](https://github.com/nftqcd/nthmc/blob/ed562c2b4e93f673c832261a5438943ebacc25c1/lib/action.py#L144-L223) uses an identity transform. These pieces and the neural Omelyan test demonstrate different stages. They do not establish a full production chain with the neural SU(3) transform or spatial distribution across GPUs.

## A useful bound before paying to tune

Let $f$ be the old fraction of trajectory time spent in a particular force. Let $r$ be the cost ratio per evaluation of that force and $s$ the old divided by new number of evaluations. If the rest of the trajectory stays fixed, the time ratio is at least $1-f+fr/s$ when all further overhead is nonnegative. For an unchanged equilibrium observable, improvement requires a reduction in integrated autocorrelation in trajectory units by **more** than that factor, plus sufficient reuse to cover setup. Rejections belong in the observable history. With changed trajectory length, measurement frequency or other forces, use the actual work counts and time units.

This explains why a very expensive force can rule out one scheme without excluding the entire strategy. [An O(3) study](trivializing-cost.md) gives both latency and throughput comparisons. [The domain-wall implementation](field-transformed-hmc.md) changes the transformation, the denominator and the hardware execution path.
