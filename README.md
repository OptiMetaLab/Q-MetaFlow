# Q-MetaFlow: A Trace-Driven Proxy Benchmark Construction Toolkit for QoS–QoE-Aware Metaverse Workflow Scheduling

Q-MetaFlow is a trace-driven proxy benchmark construction toolkit for QoS–QoE-aware workflow scheduling in cloud–edge–device metaverse-inspired systems. It is designed to support controlled and reproducible evaluation of joint task offloading and resource allocation under task-role heterogeneity, DAG dependencies, and QoS–QoE constraints.

Q-MetaFlow is constructed from Alibaba Cluster Trace 2018. It preserves trace-observable workflow structures and workload descriptors, derives proxy Scene-like and Avatar-like task roles, and synthesizes QoE-related descriptors such as FPS, jitter, JFR, and capture latency.

> **Important:** Q-MetaFlow is not a native metaverse production trace. It is a trace-driven proxy benchmark for controlled scheduling evaluation. The generated Scene/Avatar labels and QoE descriptors should not be interpreted as ground-truth metaverse semantic labels or native QoE measurements.

---

## Overview

Cloud–edge–device metaverse services usually involve heterogeneous task roles, cross-tier execution paths, strict latency requirements, and user-perceived quality constraints. However, existing workflow benchmarks often provide DAG structures without metaverse-oriented QoE descriptors, while XR/metaverse benchmarks usually report service-level measurements without fine-grained workflow-level DAG dependencies.

Q-MetaFlow addresses this gap by providing a reproducible construction pipeline that combines:

- trace-derived workflow DAGs from Alibaba Cluster Trace 2018;
- task-level workload descriptors, including CPU demand, memory demand, and execution duration;
- proxy Scene-like and Avatar-like task-role annotations;
- QoE-related proxy descriptors, including FPS, jitter, JFR, and capture latency;
- role-specific QoS/QoE constraints for scheduling evaluation;
- a reference implementation interface for TDC-MAPPO.

---

## Repository Structure

```text
Q-MetaFlow/
├── README.md
├── NOTICE.md
├── CITATION.cff
├── requirements.txt
├── .gitignore
├── configs/
│   ├── generation_config.yaml
│   └── tdc_mappo.yaml
├── data/
│   └── README.md
├── docs/
│   ├── construction_pipeline.md
│   ├── dataset_schema.md
│   ├── qoe_annotation.md
│   ├── reproducibility.md
│   └── limitations.md
├── scripts/
│   ├── inspect_batch_task.py
│   ├── build_qmetaflow_from_batch_task.py
│   └── validate_qmetaflow.py
├── experiments/
│   └── tdc_mappo/
│       ├── __init__.py
│       ├── model.py
│       ├── trainer.py
│       ├── buffer.py
│       ├── env_interface.py
│       ├── train_tdcmappo.py
│       └── README.md
└── results/
    ├── figures/
    └── tables/

Data Policy

This repository does not redistribute Alibaba Cluster Trace 2018 or any original Alibaba trace files.

Users should download Alibaba Cluster Trace 2018 from the official Alibaba ClusterData repository and comply with its original terms of use. This repository only provides scripts and configuration files for reconstructing the Q-MetaFlow proxy benchmark locally.

Please do not upload the following files to this repository:
batch_task.csv
batch_task.tar.gz
batch_instance.csv
machine_meta.csv
machine_usage.csv
container_meta.csv
container_usage.csv

The recommended local directory structure is:
Q-MetaFlow/
├── data/
│   ├── raw_alibaba/
│   │   └── batch_task.tar.gz
│   └── qmetaflow_v1/

The data/raw_alibaba/ and generated benchmark directories are ignored by .gitignore.

Installation
1. Clone this repository
git clone https://github.com/OptiMetaLab/Q-MetaFlow.git
cd Q-MetaFlow
2. Create a Python environment
conda create -n qmetaflow python=3.10
conda activate qmetaflow
3. Install dependencies
pip install -r requirements.txt

Inspect Alibaba batch_task.csv

Before constructing Q-MetaFlow, users can inspect the local Alibaba batch_task.csv or batch_task.tar.gz file.

python scripts/inspect_batch_task.py \
  --input data/raw_alibaba/batch_task.tar.gz \
  --nrows 10 \
  --compact

For lightweight chunk-based statistics:

python scripts/inspect_batch_task.py \
  --input data/raw_alibaba/batch_task.tar.gz \
  --summary \
  --chunksize 200000 \
  --max-chunks 5
Build Q-MetaFlow
Debug mode

The debug mode is recommended for checking whether the construction pipeline works correctly.

python scripts/build_qmetaflow_from_batch_task.py \
  --input data/raw_alibaba/batch_task.tar.gz \
  --out_dir data/qmetaflow_debug \
  --config configs/generation_config.yaml \
  --max_rows 200000 \
  --max_workflows 500
Full construction mode

For constructing the full benchmark, use chunk-based reading:

python scripts/build_qmetaflow_from_batch_task.py \
  --input data/raw_alibaba/batch_task.tar.gz \
  --out_dir data/qmetaflow_v1 \
  --config configs/generation_config.yaml \
  --chunksize 200000

The script generates:

data/qmetaflow_v1/
├── workflows.csv
├── tasks.csv
├── edges.csv
├── constraints.csv
├── generation_config.yaml
├── generation_config.original.yaml
└── dataset_summary.json
Validate Generated Files

After construction, run:

python scripts/validate_qmetaflow.py \
  --data_dir data/qmetaflow_v1

For a quick check on large outputs, DAG topology validation can be skipped:

python scripts/validate_qmetaflow.py \
  --data_dir data/qmetaflow_v1 \
  --skip-dag-check

The validator checks:

required files and schemas;
workflow/task/edge references;
task-role labels and role IDs;
QoE proxy descriptors;
JFR consistency;
workflow-level task and edge counts;
DAG acyclicity;
consistency between CSV files and dataset_summary.json.

Reproducibility Notes

For reproducible experiments, please keep the following files:

generation_config.yaml
dataset_summary.json
constraints.csv

The generated generation_config.yaml records the resolved construction parameters. The original user-provided configuration is also copied as:

generation_config.original.yaml

Users are encouraged to report the following information when using Q-MetaFlow:

Alibaba Cluster Trace 2018 version;
Q-MetaFlow generation configuration;
number of generated workflows, tasks, and edges;
role distribution;
SLO thresholds;
random seed;
simulator configuration;
scheduling algorithm configuration.
Limitations

Q-MetaFlow is designed as a controlled proxy benchmark rather than a native metaverse production trace. Its main limitations include:

the original trace is cloud-centric;
edge/device execution dynamics are simulated;
Scene/Avatar roles are proxy labels induced from workload descriptors;
QoE descriptors are synthesized for controlled evaluation;
edge data sizes are synthetic proxy values;
further validation using real metaverse or XR workflow traces is still needed.

These limitations should be considered when interpreting experimental results.

