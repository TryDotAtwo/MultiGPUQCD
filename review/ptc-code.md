# From a parallel-transport layer to the stopping decision

[Review](README.md) · [Conventional multigrid](wilson-multigrid.md) · [GPU tuning in GPT](gpt-cache.md)

[Lehner and Wettig](https://arxiv.org/abs/2302.05419) use parallel-transport convolutions (PTC) to build learned Wilson–clover preconditioners. Two different public records clarify what an implementation can measure. GPT contains the building blocks. A [separate thesis repository](https://github.com/Cynog/masterthesis_code/blob/ea6043d82c90d4e066c3a12ff0cc962545613a3d/README.md#L1-L7) contains a concrete training and solver pipeline. It is not identified here with the scripts or the binary used for the paper.

## What actually executes

* [GPT's layer](https://github.com/lehner/gpt/blob/1580c575230343d6bdcb40c1d29e25b16db7d99f/lib/gpt/ml/layer/parallel_transport_convolution.py#L27-L134) transports features along specified paths, constructs reverse paths for backpropagation and sums contributions to shared weight gradients over the lattice. Parallel transport in the name describes a gauge operation. The number and placement of devices require separate evidence.
* [The thesis model](https://github.com/Cynog/masterthesis_code/blob/ea6043d82c90d4e066c3a12ff0cc962545613a3d/lib/gpt_models.py#L12-L34) uses one-hop layers in both signs of all directions. [Its training path](https://github.com/Cynog/masterthesis_code/blob/ea6043d82c90d4e066c3a12ff0cc962545613a3d/src/wc/ptc1hxl/train.py#L38-L81) builds Wilson–clover $D$ and trains on complex Gaussian $v$ with input $Dv/\|Dv\|$ and target $v/\|Dv\|$. The output includes weights and a loss record on rank zero.
* [The iteration driver](https://github.com/Cynog/masterthesis_code/blob/ea6043d82c90d4e066c3a12ff0cc962545613a3d/src/wc/ptc1hxl/calculate_iter.py#L28-L68) loads those weights, wraps the model as an FGMRES preconditioner and solves for random sources. It stores histories and iteration counts. At a history length equal to the iteration limit it records a negative limit and ends the series. [The workflow](https://github.com/Cynog/masterthesis_code/blob/ea6043d82c90d4e066c3a12ff0cc962545613a3d/src/wc/Snakefile#L177-L194) sets a tolerance of $10^{-8}$, restart 30, and a cap of 50,000 or 10,000 for the deeper case starting at four layers.
* [GPT FGMRES](https://github.com/lehner/gpt/blob/1580c575230343d6bdcb40c1d29e25b16db7d99f/lib/gpt/algorithms/inverter/fgmres.py#L123-L184) applies a right preconditioner before $D$. In this revision the residual estimate determines convergence. The optional explicit residual under the checkres flag is reported after that decision. [The thesis job environment](https://github.com/Cynog/masterthesis_code/blob/ea6043d82c90d4e066c3a12ff0cc962545613a3d/src/jobscript.sh#L5-L17) references modules including gpt/2023-12-11 and gpt-hpd. Equivalence to this GPT revision is unestablished.

## Three interpretations to avoid

The objective for a linear model $M$ in this path involves
$$
\frac{\|(MD-I)v\|^2}{\|Dv\|^2}.
$$
It trains a **left** inverse residual on random solution vectors. FGMRES actually applies $DM$ to residual-space vectors. For invertible $D$, $DM-I=D(MD-I)D^{-1}$. The spectra agree, yet the norm can change by the conditioning of $D$. For example take $D=\operatorname{diag}(1,\epsilon)$ and $MD-I=\delta e_1e_2^T$. Then $\|DM-I\|=|\delta|/\epsilon$. This also shows why a better training loss need not predict a better restarted Krylov history. It does not prove poor performance of this network.

A negative count is a sentinel. Replacing it by its magnitude as a successful time, dropping failures or comparing only completed later sources induces different selection effects. The caps differ by depth and a source can be absent because an earlier one hit its cap. Compare matched right-hand sides, report convergence at the physically relevant true residual, and charge the work before any fallback. A solution exactly at the cap requires status information beyond the history-length test.

Finally, one application of a path layer can include transport, mixing of channels, temporary fields and halo traffic. A shared gradient sum has its own reduction path. The visible code establishes neither the MPI decomposition in the training run nor a measured speedup on multiple GPUs. A timing comparison must include the retained basis, network weights, setup and any communication beyond the preconditioner such as FGMRES orthogonalization.
