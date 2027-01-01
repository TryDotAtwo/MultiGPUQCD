# What Fugaku usage records establish for inclusive decays

[Four-point observables and data](inclusive-charm.md) · [Fugaku solver measurements](fugaku.md) · [Resource attribution](resources-and-use.md)

The HPCI reports follow a sequence from repeated sequential solves to a study of finite-volume effects in inclusive charm decay. All resource figures below are **project-wide Fugaku node-hours**. They include neither a decomposition by correlator nor an equivalence to accelerator hours.

| Project and calculation | Allocated | Used | Provenance |
|---|---:|---:|---|
| [hp220056, FY2022 A](https://www.hpci-office.jp/output/hp220056/resume_e.pdf?1757228554=) | 17,666,666 | 17,640,351 | [RIKEN annual table, row hp220056](https://www.r-ccs.riken.jp/fugaku/fugaku-annual-reports/assets/img/2022/8-2/1.pdf). The project summary reports 400 samples and preliminary evidence for excited states in a four-point function with a $D_s$ source and sink. |
| [hp230245, FY2023 B](https://www.hpci-office.jp/output/hp230245/resume_e.pdf?1757426577=) | 14,000,000 | 10,384,414 | [RIKEN annual table, FY2023 B section](https://www.r-ccs.riken.jp/fugaku/fugaku-annual-reports/assets/img/2024/10-2/1.pdf#page=1). All vector and axial components, four momenta, finite-time truncation and two-body modeling. |
| [hp240259, October 2024 to September 2025](https://www.hpci-office.jp/output/hp240259/outcome.pdf?1775804519=) | 15,000,000 | 14,700,931 | HPCI outcome, cover and §§2–5. The [English summary](https://www.hpci-office.jp/output/hp240259/resume_e.pdf?ver=2512200445) describes adding data near 0.08 fm to those near 0.06 fm and comparing spatial sizes near 2.5 and 3.8 fm. |

The [continuum and chiral analysis, Table I and acknowledgments](https://arxiv.org/pdf/2604.22201) explicitly identifies **hp220056** and KEK SX-Aurora TSUBASA. Grid and Hadrons were used for the correlators. The number 400 in the first project summary could match more than one product of configuration and source counts in Table I. The summary does not identify it as 400 independent gauge fields, or assign all project use to that sample. Shared investigators and similar volumes in later projects do not transfer a timing to the article.

## Process placement is available for the third project

[hp240259, §§3–4](https://www.hpci-office.jp/output/hp240259/outcome.pdf?1775804519=#page=3) describes pre-existing JLQCD domain-wall ensembles with fifth extent 12 or 8, repeated sequential solves and the following layout.

| Four-dimensional size as given in §4 | MPI grid | Processes | Nodes | Local four-dimensional shape if ordered as printed |
|---|---|---:|---:|---|
| $32^3\times48$ | $2\times4\times4\times4$ | 128 | 32 | $16\times8\times8\times12$ |
| $48^3\times96$ | $4\times2\times3\times24$ | 576 | 144 | $12\times24\times16\times4$ |

Three issues limit interpretation.

1. Section 3 instead calls the smaller lattice $32^3\times64$. At fixed rank grid that implies a local time extent of 16. The $32^3\times64$ rows of the separate paper do not resolve which temporal extent was used for this project's performance test.
2. Both rows report four processes per node and 16 threads per process. This gives 64 nominal threads on an A64FX node whose [RIKEN description](https://www.r-ccs.riken.jp/fugaku/docs/workshop/2025/en/seminar_for_fugaku_users_beginner_course_en_202511.pdf#page=127) lists four core memory groups with 12 compute cores each. The report supplies no binding map or trace to distinguish a reporting error, a different meaning of thread count or oversubscription. The process totals are internally consistent.
3. The reported strong-scaling efficiency of approximately 86% lacks baseline and endpoint times in §4. The two printed rows change the physical workload. A strong-scaling ratio $T(P_0)P_0/[T(P)P]$ requires the same global task. It cannot be reconstructed from these two rows.

The project attributes part of the time dependence to a superposition of two-kaon states. The [subsequent physics analysis, Eqs. (18)–(20) and note 36](https://arxiv.org/pdf/2604.22201#page=11) describes a model including these states. It is evidence about the spectrum contributing to the error estimate. It does not turn node-hours into a measured cost per reconstructed state.
