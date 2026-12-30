# MultiGPUQCD

MultiGPUQCD is a research project to develop a lattice QCD library for multiple GPUs and compute nodes. The proposed library would derive valid computational alternatives from the physical problem and select among them using the data, available hardware and remaining work.

[Read the library design and its evidence](review/library.md) · [Explore the literature and software review](review/README.md)

## First study

The initial study maps the literature and available software before choosing an implementation. It asks which approaches have been proposed, implemented and measured, which failed or only worked under particular assumptions, and where the available evidence still leaves an open question.

The review covers the physics and numerical assumptions alongside the engineering. A solver, a measurement kernel and a full simulation answer different performance questions. Comparisons should make the observable, precision, lattice size, hardware, communication, memory use and end-to-end cost clear whenever the sources report them.

Research notes and references belong in this repository. Original redistributable data and measurement tables belong in the [companion dataset](https://huggingface.co/datasets/TryDotAtwo/multigpuqcd-results).

The design is a research proposal. The linked measurements are from the literature.
