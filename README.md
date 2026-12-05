# Inferring Workflow QoS Requirements from DAG Structure

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shreyas-reddy896/Final_DAG_QoS/blob/main/Final_DAG_QoS_Project.ipynb)

Final project for **CS-595-01 Scalable Computing for AI**, Illinois Institute of Technology (Fall 2026).
**Author:** Shreyas Harish Babu Reddy  |  **Research Lead:** Keith Bateman

---

## Overview

Scientific workflows are described as directed acyclic graphs (DAGs), but their resource requirements are usually left for the user to specify by hand. This project asks whether **task-level quality-of-service (QoS) requirements** can be inferred from DAG structure combined with the runtime and I/O metadata already present in workflow traces.

The notebook:

1. Parses real **WfCommons / WfInstances** traces and builds each workflow DAG with NetworkX.
2. Derives structural and timing features: fan-in/fan-out, depth, slack, critical path, and storage intensity.
3. Expresses each task's needs as an explicit QoS vector
   **Qᵢ = ⟨CPU demand, storage demand, urgency, criticality, data quality⟩**.
4. Maps that vector to an abstract placement policy (compute tier, storage tier, locality, priority, allowed compression) **before** choosing any physical node.
5. Evaluates the decisions in controlled **two-rack and four-rack** cluster simulations and compares adaptive compression against an explicit **no-compression baseline**.

## Key results

| Experiment | Result |
|---|---|
| Fast-storage placement, storage-heavy tasks (4-rack) | **40.2%** (Montage `mAdd`), **43.5%** (Montage `mImgtbl`), **43.5%** (1000Genome `sifting`) lower latency |
| Same optimization, compute-heavy task | only **4.4%** (1000Genome `individuals`) |
| Workflow-level mean latency vs. centralized storage | Montage **41.1%**, Epigenomics **15.0%**, 1000Genome **5.1%**, Seismology **1.6%** |
| Adding racks without changing placement | **no improvement** |
| Adaptive compression vs. no compression | not selected at 10/5 Gbps; **19.1%**, **38.0%**, **49.3%** lower data-movement cost at 1, 0.5, 0.25 Gbps |

All system-level numbers come from simulation. Runtimes, dependencies, and file sizes come from the real traces.

## Workflows used

| Workflow | Domain | Tasks | Dependencies | Total I/O |
|---|---|---:|---:|---:|
| Montage | Astronomy image mosaic | 4,846 | 12,849 | 75.70 GB |
| 1000Genome | Genomics | 52 | 76 | 19.43 GB |
| Epigenomics | Bioinformatics | 577 | 709 | 18.55 GB |
| Seismology | Seismic processing | 601 | 600 | 0.012 GB |

Traces are downloaded automatically from the [WfInstances](https://github.com/wfcommons/WfInstances) repository when the notebook runs.

## Notebook structure

| Part | Contents |
|---|---|
| **I** | Trace loading, workflow characterization, storage-heavy task selection, 2-rack / 4-rack topology simulation, storage placement comparison (centralized, striped, fast storage) |
| **II** | DAG timing (earliest/latest start, slack, critical path), urgency and combined priority, abstract policy classes |
| **III** | CPU and storage demand inference, joint QoS policy, first compression model |
| **IV** | Final multi-metric compression study: quality constraints (SSIM, PSNR, NRMSE, exactness), slack check, no-compression baseline, bandwidth crossover |

## How to run

**Easiest:** click the **Open in Colab** badge above and choose **Runtime → Run all**. No setup is needed.


An internet connection is required the first time so the traces can be downloaded.

## Requirements

- Python 3.9+
- networkx, pandas, numpy, matplotlib, requests

## Repository contents

```
.
├── DAG_QoS_Inference.ipynb   # full analysis and simulation
└── README.md
```

## Limitations

- Rack topology, bandwidths, CPU speed multipliers, and storage rates are **simulation assumptions**.
- Compression ratios and quality metrics are **modeled profiles**; the traces contain metadata, not the original data files.
- CPU demand is inferred from relative runtime, not hardware counters.

Next steps are running the same policy on a real heterogeneous cluster and measuring real compressors (e.g., LZ4, Zstandard) on actual workflow data.

## References

- T. Coleman et al., "WfCommons: A framework for enabling scientific workflow research and development," *Future Generation Computer Systems*, vol. 128, 2022.
- E. Deelman et al., "Pegasus, a workflow management system for science automation," *Future Generation Computer Systems*, vol. 46, 2015.
- The full reference list is in the project report.
