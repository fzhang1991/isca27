# Usage Guide

## Quick Start

```bash
# Setup and run a pair of workloads with parameter overrides
python3 scripts/run_cpu.py --workloads numpy_benchmark.matmul ffmpeg_benchmark.ffmpeg \
  --setup-env --set-param numpy_benchmark.matmul.workload.size=2048 --verbose

# Run the full BenchCPU preset suite (v0.0.1)
python3 run_v_0_0_1.py

# Clean artifacts (preview then execute)
python3 scripts/clean_artifacts.py --all --verbose
```

## Running Workloads

```bash
# Specific workloads
python3 scripts/run_cpu.py --workloads numpy_benchmark.matmul ffmpeg_benchmark.ffmpeg --verbose

# Entire benchmarks (with setup)
python3 scripts/run_cpu.py --benches numpy_benchmark ffmpeg_benchmark --setup-env --verbose
```

CSV output columns: `benchmark_name, workload_name, elapsed_time(s), param_overrides`

## Parameter Override Cheat Sheet

Format patterns:

```text
<benchmark>.<workload>.data.<param>=<value>       # data generation
<benchmark>.<workload>.workload.<param>=<value>   # workload runtime
<benchmark>._.setup.<param>=<value>               # setup phase
<benchmark>.<workload>.workload.<flag>            # boolean flag (default true or explicit true)
```

Examples:

```bash
--set-param numpy_benchmark.matmul.workload.size=4096
--set-param ffmpeg_benchmark._.setup.compiler=clang
--set-param ffmpeg_benchmark._.setup.opt=-O2
--set-param transformer_inference.transformer_inference.workload.compile
```

## Perf Collection

Enable hardware counters by editing the `PERF_CMD_PREFIX` variable in `scripts/run_cpu.py`. Add the microarchitectural events you want to observe (the script contains an example event list for Skylake architecture).

```bash
python3 scripts/run_cpu.py --workloads numpy_benchmark.matmul --use-perf --verbose
```

Behavior:
- Drops caches: `sync; echo 3 > /proc/sys/vm/drop_caches`
- Wraps command with predefined `perf stat` events
- Stores outputs under `perf/` near log file

Requires permission for `/proc/sys/vm/drop_caches` (may need `sudo`).

## Preset Runner

`run_v_0_0_1.py` is the suite orchestrator for version **v0.0.1** — it runs the full benchmark selection by combining curated workload sets with the parameter set `v0.0.1` (data augmentation, compiler/env choices, optimization flags, and threading).

```bash
python3 run_v_0_0_1.py
```

Artifacts:
- Logs → `log/logs_<tag>_<timestamp>.log`
- Results → `res/results_<tag>_<timestamp>.csv`

### Networking Policy

The full run flow is `setup → data → workload`. Only the **setup** phase may access the network (e.g., to download dependencies). The **data** and **workload** phases are designed to run offline.

### Failure Reporting

At the end of a run, the log aggregates all failed workloads with their error reasons under a "[WARNING SUMMARY] Failed workloads" section.

## Cleaning Artifacts

```bash
# Specific benchmarks
python3 scripts/clean_artifacts.py --benches ffmpeg_benchmark opencv_benchmark --verbose

# Preview all (dry run)
python3 scripts/clean_artifacts.py --all --dry-run --verbose

# Clean all
python3 scripts/clean_artifacts.py --all --verbose
```

Targets removed: `data`, `bin`, `.m2`, `build`, `target`, `deps_vendored`, `go.mod`, `go.sum`, `vendor`.

## Notes

- Large workload sizes may stress memory; scale down via overrides for smoke tests.
- Verify `benchmarks_index.yaml` paths before first run.
- Adjust thread counts to explore scaling; record toolchain versions for fairness.
- Perf requires appropriate kernel permissions; consider running as a privileged user if needed.
- Only the setup phase requires network connectivity; subsequent data/workload phases are offline.
- Check the run log for a summary of failed workloads and reasons.
