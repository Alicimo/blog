+++
title = 'Multiple DVC Pipelines in a (Mono)Repo'
date = 2025-08-23
draft = false
+++

This is both a PSA and a small complaint; the current method is dumb. As to why you would want multiple pipelines, my initial desire was driven by a manual annotation stage after the first pipeline. The second pipeline requires this input. While I'm sure you could combine everything, abstracting the pipeline into pre and post annotation made a lot of sense. Recently, a new project of mine involves various (modelling/analysis) pipelines running against a large dataset. Again, it would be possible to combine, but it is nicer to work with the dedicated (smaller) pipelines.

### Multi-Pipeline Implementation

First, here is how to have more than one pipeline in a single repo.


```text
pipelines/
├── pipeline_A
│   ├── dvc.lock
│   └── dvc.yaml
├── pipeline_B
│   ├── dvc.lock
│   └── dvc.yaml
└── pipeline_C
    ├── dvc.lock
    └── dvc.yaml
```

You can then execute pipelines via:

```bash
dvc repro pipelines/pipeline_A/dvc.yaml
```

### Working Directory Configuration

To handle this structure, I normally specify the working directory within the `dvc.yaml` files, e.g.

```yaml
vars:
  - wdir: ../../

stages:
  analysis:
    cmd: uv run src/analysis.py
    wdir: ${wdir}
```

### Current Limitations

This is not documented and it is clear why. This folder structure is obtuse and driven by the enforcement of the `dvc.yaml` file name. I don't think it would be unreasonable to support an input flag e.g., `dvc repro -i pipelines/pipeline_A.yaml`. Surprisingly, cross-pipeline input/output dependencies work great; clearly an indication that multiple pipelines is supported.
