# MultiGPUQCD

An open research project on lattice quantum chromodynamics across GPUs and compute nodes.

## First study

The initial study maps the literature and available software before choosing an implementation. It asks which approaches have been proposed, implemented and measured, which failed or only worked under particular assumptions, and where the available evidence still leaves an open question.

The review covers the physics and numerical assumptions alongside the engineering. A solver, a measurement kernel and a full simulation answer different performance questions. Comparisons should make the observable, precision, lattice size, hardware, communication, memory use and end-to-end cost clear whenever the sources report them.

Research notes and references belong in this repository. Original redistributable data and measurement tables belong in the [companion dataset](https://huggingface.co/datasets/TryDotAtwo/multigpuqcd-results).

[Read the review and source notes](review/README.md)
