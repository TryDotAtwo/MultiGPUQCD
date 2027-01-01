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

## Multiple sources and the energy of one solve

[Li, Gruber and Krstić Marinković, PASC26 P01](https://pasc-conference.org/pasc26/full-program/pasc-posters/) report two results for multiple right-hand sides. Their openQxD GCR work uses matrix products and bundles MPI boundary exchanges. They report a factor of four for **Dirac operator applications**. Bundling concerns exchange startups. The abstract supplies no measurement of a constant byte count as the number of right-hand sides increases. The **1.6-fold reduction in energy per solve** is a separate result for GPU MRHS in QUDA. The abstract does not specify a meter boundary, the number of sources, normalization within the batch, lattice, hardware, residual or complete reference configuration. Neither factor converts the other into an energy-to-solution measurement for openQxD.

A related [openQxD/QUDA paper, Table 1, §5.1 and Fig. 2](https://arxiv.org/pdf/2502.02490#page=7) reports weak scaling and elapsed time for **one** solve at relative residual $10^{-12}$ on a fixed background. Its G8 and C380 tests have different volumes ($64^3\times128$ and $48^3\times96$), pion masses (180 and 380 MeV) and spatial boundaries (periodic and $C^\star$). The CPU implementation uses tuned deflated SAP-GCR, the GPU implementation less extensively tuned multigrid GCR. LUMI-G has four MI250s counted as eight devices per node and the Piz Daint hybrid node has one P100. These conditions belong to that study. Assigning them to the MRHS energy factor would conflate two experiments. See also the [HMC source evidence](openqxd-hmc.md).

## When a GPU energy result transfers to the whole allocation

Let $s$ be useful work per second relative to baseline, $e$ the measured GPU energy ratio at fixed useful work, and $f$ the fraction of baseline allocation energy spent on those GPUs in the affected interval. If all other devices consume constant power over the interval, which stretches by $1/s$, the total energy ratio is

$$E'/E=f e+(1-f)/s.$$

For $s<1$ and $e<1$, energy falls exactly when

$$f>\frac{1/s-1}{(1-e)+(1/s-1)}.$$

As an illustration only, at $e=0.68,\ s=0.89$ the threshold is about 0.28. A phase with unchanged work and duration outside this interval dilutes the size of savings. An overlapping phase with a changing critical path requires the actual joint duration and powers. At an unchanged rate per allocated hour the slower isolated interval costs $1/s$ times as much time and rental, regardless of its energy saving. A time limit can therefore exclude an energy minimum. No particular cap follows across machines.

For an equilibrated chain with equal sampling interval, variance of a mean behaves as $\sigma_O^2\,2\tau_{\rm int,O}/N$. The corresponding large-sample energy target scales with energy per recorded measurement times $\sigma_O^2\,2\tau_{\rm int,O}$ for fixed error. Include evolution between measurements, rejected trajectories and the separate initial and final costs of each chain. At equal transition law and recording rule the statistical factors can cancel. Changes in precision, acceptance, trajectory length, measurement cadence or the use of multiple unequilibrated streams require their own evidence. Optimize against the stated resource or report the nondominated time and energy choices where its exchange rate is unknown.
