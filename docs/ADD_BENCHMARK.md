# Adding a New Benchmark

## Benchmark Metadata Schema

Each benchmark has a `metadata.yaml` defining setup and workloads.

Key fields:
- `name`, `type`, `language`, `domain[]`
- `setup.command` + optional `setup.parameters`
- `workloads[]`: each workload may have:
  - `name`, `description`
  - `data.command` + `data.parameters` (optional pre-run generation)
  - `command` (main workload)
  - `parameters` (runtime options)
- `characteristics`: e.g. `cpu_bound`, `memory_intensive`
- `tags`: free-form grouping labels
- `dependencies`: e.g. `python>=3.8`, `torch>=2.0`

Parameter semantics:
- Scalars → `--param value`
- Boolean defaults → flag style (`--param`) when true
- Explicit boolean override: `...param=true|false` (only `true` emits flag)
- Unknown override keys are ignored with warning

## Steps

1. Create `src/languages/<lang>/<benchmark_name>/` + `metadata.yaml`.
2. Register in `configs/benchmarks_index.yaml`.
3. Ensure workload prints result line.
4. (Optional) Add to a preset set in `run_v_0_0_1.py`.

## Minimal Template

```yaml
name: my_benchmark
language: C
setup:
  command: ./build.sh
workloads:
  - name: main
    command: ./run.sh
    parameters:
      size: { default: 1024, description: problem size }
characteristics:
  cpu_bound: true
tags: [numeric]
dependencies:
  gcc: ">=11"
```

## Required Output Format

Your workload must emit exactly one parseable line:

```text
[RESULT] Total elapsed time: <seconds> s
```

The runner extracts `<seconds>` as a float; absence triggers an error.

## Example: Transformer Inference

Location: `src/languages/python/transformer_inference/metadata.yaml`

Setup:
```yaml
setup:
  command: python3 setup.py
```

Data generation & workload:
```yaml
workloads:
  - name: transformer_inference
    data:
      command: python3 generate_data.py
      parameters:
        num_batches: { default: 50 }
        batch_size:  { default: 8 }
        seq_len:     { default: 256 }
        vocab_size:  { default: 10000 }
    command: python3 run_benchmark.py
    parameters:
      threads:           { default: 1 }
      num_encoder_layers:{ default: 24 }
      compile:           { default: false }
```

Run sequence:
```bash
# Setup
python3 scripts/setup_env.py --benches transformer_inference --verbose

# Data + workload with overrides
python3 scripts/run_cpu.py --workloads transformer_inference.transformer_inference \
  --set-param transformer_inference.transformer_inference.data.num_batches=10 \
  --set-param transformer_inference.transformer_inference.workload.threads=8 \
  --set-param transformer_inference.transformer_inference.workload.compile=true \
  --verbose
```
