# Installation Guide

## Prerequisites

Supported OS/Arch: **Linux (x86_64 & ARM64)**.

Minimum versions:

| Tool | Version |
|------|---------|
| Python | >= 3.10 |
| GCC/G++ | >= 11 |
| Clang/Clang++ | >= 14 |
| Java (JDK) | >= 17 |
| Go | >= 1.24.5 |
| (Optional) | `perf` |

> Compiler / interpreter choice is an **evaluation dimension**. Point `PATH` (or system alternatives) so `gcc`, `clang`, `java`, `go`, `python3` resolve to your selected versions.

## Environment Setup

```bash
# Install system dependencies
sudo apt-get update
sudo apt-get install -y python3 python3-venv python3-pip gcc g++ clang openjdk-17-jdk
pip3 install pyyaml

# Go (x86_64) — adapt for ARM64
wget https://go.dev/dl/go1.24.5.linux-amd64.tar.gz -O /tmp/go.tar.gz \
  && sudo tar -C /usr/local -xzf /tmp/go.tar.gz \
  && echo 'export PATH=/usr/local/go/bin:$PATH' | sudo tee /etc/profile.d/go.sh

# perf (optional)
sudo apt-get install -y linux-perf || sudo apt-get install -y perf

# Clone the repository
git clone <repository-url> && cd cpu_bench
```

## Running Setup Only

Setup prepares build environments and dependencies without executing workloads:

```bash
# Specific benchmarks
python3 scripts/setup_env.py --benches <bench1> <bench2> --verbose

# All benchmarks
python3 scripts/setup_env.py --all --verbose

# With compiler overrides (C/C++ benchmarks only)
python3 scripts/setup_env.py --benches ffmpeg_benchmark \
  --set-param ffmpeg_benchmark._.setup.compiler=clang \
  --set-param ffmpeg_benchmark._.setup.opt=-O2 --verbose
```

Output log: `setup_logs_<timestamp>.log` (override with `--out-log`).

## System Info Capture

`run_v_0_0_1.py` writes `res/system_info.json` with:

- CPU (`lscpu`), memory (`/proc/meminfo`), OS (`/etc/os-release`), `uname -a`
- Toolchain versions (gcc, clang, python, java, go)
- Optional DMI (if `dmidecode` present)
