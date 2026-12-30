# Energy per trajectory, stencil and node allocation

[Review](README.md) · [Machine crosswalk](machine-crosswalk.md) · [CL2QCD](cl2qcd.md) · [Thermalization and uncertainty](statistics-and-master-fields.md) · [Scheduling](campaign-groups.md)

An energy measurement requires both a physical work unit and a meter boundary. A lower power limit may improve joules per matrix application and still increase time to a fixed error. Conversely adding a second GPU can raise node power while reducing energy per trajectory.

## Independent HMC copies on one node

[Bach et al., Lattice 2013, pp. 5–6 and Fig. 4](https://inspirehep.net/files/a93a539183605d6114d15307c370ba18#page=5) use a $32^3\times12$ two-flavor twisted-mass Wilson configuration at $m_\pi\simeq270$ MeV. They measure the whole system with an LMG95 over application runtime and average over ten seeds. Figures below use their rounded rates. The final two columns are derived.

| Program and node | Average W | Trajectories per kWh | kWh per trajectory | Implied aggregate trajectories per hour |
|---|---:|---:|---:|---:|
| tmLQCD, two Opteron 6220 | 343 | 0.63 | 1.59 | 0.216 |
| CL2QCD, two Opteron 6172 and one Radeon HD 7970 | 348 | 2.85 | 0.351 | 0.992 |
| Same host type and two HD 7970, **two independent HMC instances** | about 583 | 3.30 | 0.303 | 1.92 |

The last power estimate adds the reported increment of about 235 W to the one-GPU case. Throughput is the product of kW and trajectories per kWh, subject to rounding and averaging conventions. Relative to one GPU, two copies provide about 1.94 times aggregate throughput and 1.16 times trajectories per kWh. The individual trajectory latency does not halve. The CPU comparison also changes software and host processors. None of these data give an integrated autocorrelation time or a time to equilibrate each chain.

## A distributed DWF kernel and a GPU-only comparison

[Portelli, Lattice 2023, slides 8–16](https://indico.fnal.gov/event/57249/contributions/270784/attachments/169836/228111/portelli.pdf#page=8) studies two Tursa racks, 48 nodes and 192 A100 GPUs, with simultaneous jobs of 16, 16, 8 and 8 nodes. The Grid FP32 DWF benchmark applies a sparse matrix. The frequency cap is varied. Approximate readings from the relative energy versus performance plot give the following pairs at low-energy points.

| Scope | Energy fraction at fixed work | Relative performance |
|---|---:|---:|
| Distributed Grid, local $32^4$ | about 0.76 | about 0.96 |
| Distributed Grid, local $24^3\times12$ | about 0.83 | about 0.91–0.92 |
| One-node GPU-only QUDA comparison, $32^4$ | about 0.68 | about 0.88–0.90 |
| One-node GPU-only Grid comparison, $32^4$ | about 0.69–0.70 | about 0.90–0.93 |

The last two rows refer to [slides 18–22](https://indico.fnal.gov/event/57249/contributions/270784/attachments/169836/228111/portelli.pdf#page=18), with a QUDA benchmark matched in operation count and sizes to Grid. The measurements cover **GPU energy** and use their respective reference settings. These fractions do not rank the absolute energy of Grid and QUDA. The separate monitoring result after setting Tursa to 1050 MHz, about 11% lower consumption across the machine, includes its workload mix. It does not isolate DWF savings. The [conference description](https://indico.fnal.gov/event/57249/contributions/270784/) identifies the broader study.

The [12-node MILC procurement point](machine-crosswalk.md) measures 0.56 kWh over 178 s. That supplies an integrated performance point at another scope. Without the matched alternate setting it cannot estimate the response of MILC to the same frequency change.

## When a GPU energy result transfers to the whole allocation

Let $s$ be useful work per second relative to baseline, $e$ the measured GPU energy ratio at fixed useful work, and $f$ the fraction of baseline allocation energy spent on those GPUs in the affected interval. If all other devices consume constant power over the interval, which stretches by $1/s$, the total energy ratio is

$$E'/E=f e+(1-f)/s.$$

For $s<1$ and $e<1$, energy falls exactly when

$$f>\frac{1/s-1}{(1-e)+(1/s-1)}.$$

As an illustration only, at $e=0.68,\ s=0.89$ the threshold is about 0.28. A phase with unchanged work and duration outside this interval dilutes the size of savings. An overlapping phase with a changing critical path requires the actual joint duration and powers. At an unchanged rate per allocated hour the slower isolated interval costs $1/s$ times as much time and rental, regardless of its energy saving. A time limit can therefore exclude an energy minimum. No particular cap follows across machines.

For an equilibrated chain with equal sampling interval, variance of a mean behaves as $\sigma_O^2\,2\tau_{\rm int,O}/N$. The corresponding large-sample energy target scales with energy per recorded measurement times $\sigma_O^2\,2\tau_{\rm int,O}$ for fixed error. Include evolution between measurements, rejected trajectories and the separate initial and final costs of each chain. At equal transition law and recording rule the statistical factors can cancel. Changes in precision, acceptance, trajectory length, measurement cadence or the use of multiple unequilibrated streams require their own evidence. Optimize against the stated resource or report the nondominated time and energy choices where its exchange rate is unknown.
