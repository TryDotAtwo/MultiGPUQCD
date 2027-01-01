# Where tensor renormalization uses multiple devices

[Review](README.md) · [Strong-coupling QCD](strong-coupling-tensors.md) · [Contraction planners](contraction-planning.md) · [Scaling units](scaling-units.md)

A hierarchy of papers documents distributed tensor blocking. It matters that the 2026 three-colour QCD study cites a GPU algorithm whose performance plots are for the **four-dimensional Ising model**. There are two different results here, a direct lattice-QCD application and a neighbouring performance study.

## How the work is divided

[Yamashita and Sakurai, §5, Fig. 5.1](https://arxiv.org/pdf/2110.03607#page=27) distribute higher-order tensor renormalization (HOTRG) on **$\chi^2$ CPU nodes** for a retained bond dimension $\chi$. On Oakforest-PACS each node runs one MPI process with 64 OpenMP threads. A blocking step averages 510.76 s at $\chi=13$ and 1,247.65 s at 14, using steps 5 through 24 after the tensor dimensions grow. Both the truncation and node count change, from 169 to 196 nodes. This is a measured cost of increasing the retained dimension under the prescribed distribution.

[Sugimoto and Sasaki, §II.D, Table I and Ref. 69](https://arxiv.org/pdf/2507.21909#page=13) cite the distributed CPU work and describe different participation in successive stages of their GPU implementation.

* In the triad representation, constructing factors and the projectors called squeezers splits complementary groups of tensors over two GPUs. The table assigns bond swapping to the first GPU. The authors discuss further concurrency over directions and say they did not use it for that stage.
* In the expensive contraction, the first indices of tensors $E$ and $H$ are partitioned across the available GPUs. Several other factors appear on each device. An eight-GPU environment therefore says little about the concurrency of one particular SVD or the replication of intermediate data.
* [The cost estimate following Eq. 19](https://arxiv.org/pdf/2507.21909#page=10) changes the four-dimensional contraction from $O(D^9)$ to $O(r^2D^7)$ with overspanning parameter $r$. The quoted seventh power is for fixed $r$. The paper explicitly recovers the ninth power for $r=D$. Device memory limits accessible $D$ and the observed slopes include lower-order work.

## What the clocks and error plots establish

| Experiment | Measurement | Limit of the comparison |
|---|---|---|
| [Figs. 7–8](https://arxiv.org/pdf/2507.21909#page=16) | Ising free energy, volume $1024^4$. One-CPU measurements and separate GPU series on two V100s and eight A100s. At $D=70$, $r=20$, triad-ATRG is more than three times faster than ATRG on the eight A100s. | This compares **algorithms on the same GPU set**. Comparing the two GPU plots changes both device generation and count. |
| [Figs. 9–10](https://arxiv.org/pdf/2507.21909#page=18) | At $D=54$ the free-energy deviation from ATRG is about 0.0013% at $r=7$ and 0.00015% at $r=20$. The authors also plot free energy against elapsed seconds for each platform. | The comparator is itself a truncation. Agreement with it is different from an absolute error against an exact thermodynamic limit. |
| [Figs. 11–12](https://arxiv.org/pdf/2507.21909#page=21) | At the same $D=54$ the transition-temperature differences are about 0.1% and 0.01% respectively. The internal energy uses impurity tensors. | The error bars on the temperature search describe resolution. They cannot be read as all sources of truncation uncertainty. The [earlier presentation](https://akiyama-es.github.io/tn24/slide/sugimoto.pdf#page=1) already qualified convergence of the temperature despite favourable elapsed times. |

The relative sensitivity of transition temperature and free energy is particularly relevant to the [disagreement between critical masses](strong-coupling-tensors.md). The Ising data illustrate why a very small change of the potential between two truncations does not quantify the uncertainty of an inferred transition. They do not predict the size or sign of any QCD bias.

## What is actually a gauge-theory run?

[Akiyama and Kuramashi, §§2–3](https://arxiv.org/pdf/2304.07934#page=4) use parallel ATRG for a finite-density $Z_3$ gauge–Higgs theory in 3+1 dimensions. Their $D=45$ plaquette and susceptibility check compares with a dual simulation and notes a lower susceptibility peak that may reflect forward differencing. Their main results use $D=50$. The reported 0.019% change between 44 and 50 concerns an example **transition location**. They also vary the fits used for the endpoint. The paper credits several machines without giving a timed device scaling series for this problem. A [three-dimensional SU(3) spin model](https://arxiv.org/pdf/2503.05144) is yet another finite-density example, an effective theory with heavy-quark motivation.

The [SU(2)](https://arxiv.org/pdf/2509.23637#page=5) and [SU(3)](https://arxiv.org/pdf/2601.20690#page=3) strong-coupling calculations explicitly state that their Grassmann ATRG uses the multi-GPU strategy. They do not report the Ising algorithm ratio as a QCD measurement.

## Open source at a different level

* [GrassmannTN](https://arxiv.org/pdf/2309.07557) handles fermion signs in tensor operations. The [two-dimensional gauge example](https://github.com/ayosprakob/grassmanntn/blob/789e2ebc6507b579e846d2ca50341e749b9a4f92/example.py#L50-L79) accepts the discrete group order, flavour count, temporal boundary choice and two independent truncations. The [flavour reduction](https://github.com/ayosprakob/grassmanntn/blob/789e2ebc6507b579e846d2ca50341e749b9a4f92/example.py#L134-L162) builds and caps a stack of tensors. The [spatial reduction](https://github.com/ayosprakob/grassmanntn/blob/789e2ebc6507b579e846d2ca50341e749b9a4f92/example.py#L166-L195) uses either TRG or alternating anisotropic contractions and accumulates normalization in the logarithm of the partition function. This example illustrates the multilayer idea in [Yosprakob's conference account](https://arxiv.org/pdf/2501.14293). The extra index being reduced here represents flavours.
* [Akiyama's bond-weighted method](https://arxiv.org/pdf/2311.17691) has a [Fortran example for a two-dimensional Gross–Neveu–Wilson model](https://github.com/akiyama-es/Grassmann-BTRG/blob/c0d6b25e3acd72538b504aec9b7f71221988d999/README.md#L1-L23). The [entry point](https://github.com/akiyama-es/Grassmann-BTRG/blob/c0d6b25e3acd72538b504aec9b7f71221988d999/main.f90#L9-L25) initializes weights and measures before the loop. The code separates [blocked SVD and truncation](https://github.com/akiyama-es/Grassmann-BTRG/blob/c0d6b25e3acd72538b504aec9b7f71221988d999/module_trg.f90#L5-L72), [phase factors](https://github.com/akiyama-es/Grassmann-BTRG/blob/c0d6b25e3acd72538b504aec9b7f71221988d999/module_trg.f90#L431-L475) and [diagonal weights from powers of nonzero singular values](https://github.com/akiyama-es/Grassmann-BTRG/blob/c0d6b25e3acd72538b504aec9b7f71221988d999/module_trg.f90#L665-L688). The [provided build](https://github.com/akiyama-es/Grassmann-BTRG/blob/c0d6b25e3acd72538b504aec9b7f71221988d999/Makefile#L1-L28) uses Intel Fortran and MKL.

These examples document executable Grassmann contractions and exposed truncation choices. Neither inspected entry point establishes which executable ran on SQUID or the measured cost of the multi-GPU three-colour production calculation.
