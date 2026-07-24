# BenchCPU

Multi-language CPU benchmarking suite for reproducible, parameterized performance evaluation across Python, C, C++, Go, and Java — with an open configuration space and statistically rigorous ranking methodology.

---

## Rules & Methodology

### Part 1: Configuration Space & Statistical Methods

#### 1.1 From Static Configuration to Open Configuration Space

The purpose of BenchCPU is to further the cause of fair, objective, and statistically rigorous CPU benchmarking. Traditional CPU benchmarks have relied on a static workload configurations paradigm — binding representative workloads to fixed datasets and specific concurrency levels to report a single aggregate score. In the era of heterogeneous multi-core architectures and rapidly evolving applications, CPU performance is profoundly sensitive to evaluation configurations: fixed configurations mask an average of 20% performance gap, and frequently produce statistically biased evaluation results that deviate starkly from a CPU's true performance distribution.

BenchCPU addresses these limitations by decoupling benchmarks into multiple orthogonal, extensible dimensions, constructing an open configuration space, and characterizing CPU performance as a complete *distribution* through statistically disciplined sampling. The core idea: instead of using a single configuration to proxy CPU performance, transform benchmarking into distribution-aware statistics over an open configuration space.

BenchCPU's configuration space is open and explicit: all selectable parameters in every dimension come from pre-defined sets. Testers may freely use any combination of parameters within these sets — there are no forbidden compiler flags, no prohibited dataset sizes, no restricted concurrency levels.

Traditional Benchmarks vs BenchCPU:

| | Traditional CPU Benchmarks | BenchCPU |
|---|---|---|
| Evaluation Method | A few predefined static configurations | Statistical sampling across an open configuration space |
| Result Format | Single aggregate score | Performance distribution (μ, σ, CI) |
| Configuration Constraints | Extensive prohibited flags and options | Free combination of any parameters within the defined sets |
| Reproducibility | Exact numerical reproduction | Statistical distribution reproduction (exact with fixed seed) |
| Anti-overfitting | Relies on rule-based constraints | Naturally suppressed by configuration space breadth |

#### 1.2 Configuration Space: W × D × T × C

The BenchCPU configuration space consists of four orthogonal dimensions, yielding billions of theoretical configurations. Each month, fixed-seed stratified random sampling draws representative configuration samples. Each round independently samples from each dimension.

| Dimension | Symbol | Meaning | Sampling Method | Scope |
|---|---|---|---|---|
| Workload | W | The benchmark program itself | All 54 workloads executed per round; no sampling | All |
| Data Scale | D | Input data size parameter | 100 evenly-spaced discrete points in [base, base×2); 1 randomly selected per round | All 54 |
| Threads | T | Number of parallel execution threads | Independent random integer from [1, 128] + {200, 256, 300} per workload per round | All 54 |
| Compiler | C₁ | Compiler choice | Random choice of clang or gcc per round | C/C++ only |
| Optimization | C₂ | Compiler optimization level | Random choice of -O1, -O2, -O3 per round | C/C++ only |

One round = all 54 workloads each executed once with their independently sampled (d, t, c₁, c₂) parameters. All four dimension parameters are independently randomly sampled per workload, and each round is fully independent. Because a fixed random seed is used, all sampling results are deterministic and reproducible.

> Openness: All parameters in the configuration space come from pre-defined, explicitly enumerated sets. This design ensures comprehensive evaluation: a CPU must perform well across all possible configurations, not merely in a handful of safe ones.

##### Workload Dimension (W)

BenchCPU includes 54 workloads, listed in Appendix A. Workloads are organized into Basic Workloads (42, fixed across major releases) and Emerging Workloads (12, updated annually). Testers must declare which tier(s) are evaluated. Selecting a subset of workloads is not permitted unless a workload cannot run due to a justifiable platform compatibility issue.

##### Data Dimension (D)

Each workload has a base data scale. For each round, 100 evenly-spaced discrete points are generated within [base, base×2), and one is randomly selected. This varies the data scale from ~1× to ~2× the base value, covering the continuum from cache-friendly small datasets to memory-intensive large datasets.

##### Thread / Concurrency Dimension (T)

Each workload independently samples a random integer from [1, 128] plus three additional values {200, 256, 300} as its thread count per round. All 54 workloads sample independently of each other, and rounds are also independent. This design ensures thorough coverage across the full concurrency spectrum.

##### Compiler Dimension (C)

Applies only to C/C++ workloads. Python, Java, and Go workloads are not affected. Two sub-dimensions are independently sampled each round: Compiler Selection (clang or gcc) and Optimization Level (-O1, -O2, -O3). All C/C++ workloads share the same compiler selection and optimization level within a round.

#### 1.3 Statistical Inference & Distribution Awareness

A BenchCPU result is not a single score but a statistical characterization of the CPU's performance distribution over the open configuration space. The methodology is grounded in the Central Limit Theorem (CLT): for a sufficiently large sample size n drawn from the configuration space, the sample mean is approximately normally distributed: μ̂ ~ N(μ, σ²/n).

A compliant BenchCPU run produces the following statistics:

- Mean (μ) — Arithmetic mean performance across all sampled configurations.
- Standard deviation (σ) — Characterizing cross-configuration performance variation.
- 99% Confidence Interval — [μ − t<sub>0.005,n-1</sub>·σ/√n, μ + t<sub>0.005,n-1</sub>·σ/√n], a range that contains the true mean with 99% confidence.
- Coefficient of Variation (CV = σ/μ) — Relative dispersion metric.
- Min / Max — Observed performance extremes.

#### 1.4 Basic Space and Emerging Space

> Basic Space: Composed of a stable set of anchored workloads and their configuration dimensions, held fixed for a decade to ensure long-term continuity in cross-generational CPU performance comparisons. The Basic Space is reconstructed every ten years.

> Emerging Space: Composed of a dynamically evolving set of workloads and their configuration dimensions, reconstructed annually to track cutting-edge application demands (e.g., AI inference, graph analytics, serverless computing). Configurations are constrained to applications newly released in the preceding year.

Results must clearly identify which spaces were evaluated. Basic-only is the minimum for publication; Basic+Emerging is recommended for comprehensive evaluation.

#### 1.5 Momentum-Based Filtering & Cross-Version Stability

To maintain cross-version stability, BenchCPU applies a momentum-based filtering mechanism with a hyperparameter α = 0.8. Each month, a fixed number of evaluation configurations are randomly sampled from both configuration spaces and screened through the momentum filter. The final version's result is a linear combination: BenchCPU(α) = α · basic + (1−α) · emerging, ensuring smooth transition of the sample mean distribution while suppressing the distributional drift caused by workload rotation. This results in the release of 12 BenchCPU versions annually.

> BenchCPU uses a fixed random seed to draw a deterministic set of configuration samples. Given the same configuration space definition, the same random seed, and the same system configuration, results are exactly reproducible. Results use a cumulative submission model. When relative error ≤ 10% the result earns a "Statistically Sufficient" badge.

---

### Part 2: Leaderboard Rules

#### 2.1 Evaluation Execution Workflow

1. Configuration Sample Generation: The BenchCPU Committee pre-generates multiple rounds of configuration sample sets using a fixed random seed each release cycle and publishes them openly.
2. User Evaluation: Users download one round's configuration sample set and run the BenchCPU toolchain on their CPU platform. The toolchain automatically builds and executes all 54 workloads under each configuration, collecting execution times and system information.
3. Result Submission: After evaluation, the toolchain automatically packages the collected timing data and system information and submits them to the BenchCPU server.
4. Cumulative Statistics: The server accumulates multiple submissions from the same CPU platform. Let X<sub>i</sub> be the 54-workload average execution time of round i. Compute over n rounds: mean μ = (1/n)·ΣX<sub>i</sub>, 99% CI = [μ−t<sub>0.005,n-1</sub>·σ/√n, μ+t<sub>0.005,n-1</sub>·σ/√n]. Ranking is based on the mean, and the confidence interval is reported.
5. Ranking Update: Rankings and statistics automatically update with each new submission.

Relative Error vs Accumulated Rounds: Relative Error = (99% CI half-width) / mean. Relative Error ≤ 10% means the 99% CI half-width is within ±10% of the sample mean.

> Ranking Qualification: To be ranked, two conditions must be met simultaneously: (1) cumulative rounds n ≥ 4; (2) relative error (RE) ≤ 10%. The result receives a "Statistically Sufficient" mark.

Current Leaderboard (16 Rounds, n=16, ranked by mean):

| Rank | CPU | 16-Round Mean | Std Dev | 99% CI | Relative Error |
|------|-----|---------------|---------|--------|----------------|
| 1 | AMD EPYC 7543 | 510.77s | 43.55 | [478.69, 542.85] | 6.28% |
| 2 | Intel Xeon Gold 5120T | 1369.98s | 119.80 | [1281.72, 1458.24] | 6.44% |
| 3 | Kunpeng 920 | 1903.56s | 160.02 | [1785.67, 2021.46] | 6.19% |

All three platforms meet the ranking qualification (n ≥ 4, RE ≤ 10%).

#### 2.2 Submission & Ranking Mechanism

- Fixed-Seed Reproducibility: Given the same configuration space definition and fixed random seed, any tester can exactly reproduce the same configuration sample sets.
- Incremental Update: As submissions accumulate, relative error progressively decreases, confidence intervals narrow, and rankings stabilize.
- Multi-User Contribution: Multiple submissions for the same CPU model can come from different users. The server merges all submissions for community collaboration.

#### 2.3 Results Disclosure Requirements

| Category | Required Disclosure Items |
|---|---|
| Evaluation Identity | BenchCPU suite version, configuration space definition version, random seed value, cumulative round count |
| CPU Information | Vendor, model, nominal/max frequency, chip count, cores per chip, threads per core, cache hierarchy and sizes |
| Memory & Storage | Total capacity, type, DIMM configuration, frequency, file system type |
| Software Environment | OS name and version, kernel version, compiler name/version/category, key runtime library versions |
| Firmware | BIOS/UEFI version and release date, microcode version |
| Power Management | Frequency governor, C-states/P-states configuration |
| Statistics | Mean μ, std dev σ, 99% CI, RSE, min/max, effective sample count n, Basic Space mean, Emerging Space mean |

---

### Part 3: Workload List (54 Total)


| # | Name | Language | Tier | Parallel | Source | Description |
|---|---|---|---|---|---|---|
| 1 | numpy/matmul | Python | Emerging | multiprocessing.Pool | [GitHub](https://github.com/numpy/numpy) | Dense matrix multiplication via NumPy/BLAS |
| 2 | numpy/svd | Python | Basic | multiprocessing.Pool | [GitHub](https://github.com/numpy/numpy) | Full SVD via LAPACK dgesdd |
| 3 | numpy/fft | Python | Basic | multiprocessing.Pool | [GitHub](https://github.com/numpy/numpy) | 1D FFT via FFTW/NumPy |
| 4 | tuf/metadata | Python | Basic | multiprocessing.Pool | [GitHub](https://github.com/theupdateframework/python-tuf) | SHA-256 hashing on metadata blocks |
| 5 | requests/json | Python | Basic | multiprocessing.Pool | [GitHub](https://github.com/psf/requests) | JSON deserialization via json.loads |
| 6 | raytrace | Python | Basic | multiprocessing.Pool | [LangBench](https://github.com/python/pyperformance) | Ray tracing with reflection/refraction |
| 7 | chaos_fractal | Python | Basic | multiprocessing.Pool | [LangBench](https://github.com/python/pyperformance) | Sierpinski fractal via chaos game |
| 8 | deltablue | Python | Basic | multiprocessing.Pool | [LangBench](https://github.com/python/pyperformance) | DeltaBlue incremental constraint solver |
| 9 | pyflate | Python | Basic | multiprocessing.Pool | [LangBench](https://github.com/python/pyperformance) | bzip2 decompression (BWT + Huffman) |
| 10 | go_board_game | Python | Basic | multiprocessing.Pool | [LangBench](https://github.com/python/pyperformance) | Go AI via Monte Carlo Tree Search |
| 11 | resnet50/inference | Python | Basic | PyTorch/OpenMP | [GitHub](https://github.com/pytorch/vision) | ResNet-50 inference (ImageNet-1K) |
| 12 | resnet50/training | Python | Emerging | PyTorch/OpenMP | [GitHub](https://github.com/pytorch/vision) | ResNet-50 training with SGD |
| 13 | bert/eval | Python | Emerging | PyTorch/OpenMP | [GitHub](https://github.com/huggingface/transformers) | BERT-base MLM inference |
| 14 | transformer_inference | Python | Emerging | PyTorch/OpenMP | [GitHub](https://github.com/pytorch/pytorch) | Transformer Encoder-Decoder inference |
| 15 | transformer_train | Python | Basic | PyTorch/OpenMP | [GitHub](https://github.com/pytorch/pytorch) | Transformer NMT training with Adam |
| 16 | ffmpeg | C/C++ | Basic | multiprocessing+taskset | [GitHub](https://github.com/FFmpeg/FFmpeg) | Video scaling, Gaussian blur, sharpen |
| 17 | redis | C/C++ | Emerging | pthread | [GitHub](https://github.com/redis/redis) | Redis SET/GET stress with RESP protocol |
| 18 | openssl | C/C++ | Basic | pthread | [GitHub](https://github.com/openssl/openssl) | AES-256-CBC + SHA-256 + SHA-512 |
| 19 | zstd | C/C++ | Emerging | pthread | [GitHub](https://github.com/facebook/zstd) | Zstd level-19 compress/decompress |
| 20 | gcc_compile | C/C++ | Basic | make -j | [GCC](https://gcc.gnu.org) | GCC compilation of synthetic C sources |
| 21 | clang_compile | C/C++ | Basic | make -j | [Clang](https://clang.llvm.org) | Clang/LLVM compilation pipeline |
| 22 | lapack/solve | C/C++ | Basic | OpenBLAS pthread | [GitHub](https://github.com/OpenMathLib/OpenBLAS) | Dense linear solver via LAPACK dgesv |
| 23 | lapack/eigen | C/C++ | Basic | OpenBLAS pthread | [GitHub](https://github.com/OpenMathLib/OpenBLAS) | Symmetric eigenvalue via LAPACK dsyev |
| 24 | lapack/svd | C/C++ | Basic | OpenBLAS pthread | [GitHub](https://github.com/OpenMathLib/OpenBLAS) | Full SVD via LAPACK dgesvd |
| 25 | rocksdb | C/C++ | Emerging | pthread | [GitHub](https://github.com/facebook/rocksdb) | RocksDB write+read KV workload |
| 26 | opencv/fft_batch | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | Batch 1D complex DFT (cv::dft) |
| 27 | opencv/conv_heavy | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | 31x31 Gaussian separable convolution |
| 28 | opencv/mandelbrot | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | Mandelbrot escape-time fractal |
| 29 | opencv/jacobi | C/C++ | Emerging | std::thread | [GitHub](https://github.com/opencv/opencv) | 2D Poisson red-black Jacobi solver |
| 30 | opencv/canny | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | Canny edge detection pipeline |
| 31 | opencv/optical_flow | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | Farneback dense optical flow |
| 32 | opencv/motion_blur | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | Motion blur via cv::filter2D |
| 33 | opencv/background_sub | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | Background subtraction via MOG2 |
| 34 | opencv/color_tracking | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | HSV color tracking with morphology |
| 35 | opencv/feature_match | C/C++ | Basic | std::thread | [GitHub](https://github.com/opencv/opencv) | ORB feature matching + RANSAC |
| 36 | guava/event | Java | Basic | JVM ExecutorService | [LangBench](https://github.com/google/guava) | Event aggregation via Guava Multimap |
| 37 | guava/cache | Java | Basic | JVM ExecutorService | [LangBench](https://github.com/google/guava) | LRU cache with hot/cold key mix |
| 38 | guava/graph | Java | Basic | JVM ExecutorService | [LangBench](https://github.com/google/guava) | BFS, topological sort, cycle detection |
| 39 | guava/bloom | Java | Basic | JVM ExecutorService | [LangBench](https://github.com/google/guava) | Guava BloomFilter (SHA-256 + Murmur3) |
| 40 | guava/immutable | Java | Basic | JVM ExecutorService | [LangBench](https://github.com/google/guava) | ImmutableList/Set/Map snapshot + set ops |
| 41 | cassandra | Java | Basic | JVM ForkJoinPool | [GitHub](https://github.com/apache/cassandra) | Cassandra random primary-key reads |
| 42 | kafka | Java | Basic | JVM ForkJoinPool | [GitHub](https://github.com/apache/kafka) | Kafka producer async send with snappy |
| 43 | biogo/igor | Go | Basic | goroutine | [LangBench](https://github.com/golang/benchmarks) | GFF3 genome annotation clustering |
| 44 | bleve/index | Go | Basic | goroutine | [GitHub](https://github.com/blevesearch/bleve) | Full-text indexing with Bleve engine |
| 45 | cockroachdb/kv | Go | Emerging | goroutine | [GitHub](https://github.com/cockroachdb/cockroach) | CockroachDB KV read/write transactions |
| 46 | cockroachdb/tpcc | Go | Emerging | goroutine | [GitHub](https://github.com/cockroachdb/cockroach) | TPC-C OLTP mixed transactions |
| 47 | esbuild/ThreeJS | Go | Basic | goroutine | [GitHub](https://github.com/evanw/esbuild) | esbuild JS bundling + tree shaking |
| 48 | esbuild/RomeTS | Go | Emerging | goroutine | [GitHub](https://github.com/evanw/esbuild) | esbuild TS compilation + downlevel |
| 49 | gc_garbage | Go | Basic | goroutine | [LangBench](https://github.com/golang/benchmarks) | Go GC stress via AST parsing |
| 50 | go_compiler | Go | Emerging | go build -j | [Go](https://go.dev) | Go package compilation pipeline |
| 51 | gopher_lua | Go | Basic | goroutine | [LangBench](https://github.com/golang/benchmarks) | k-nucleotide in Go Lua VM |
| 52 | go_json | Go | Basic | goroutine | [LangBench](https://github.com/golang/benchmarks) | encoding/json marshal + unmarshal |
| 53 | go_markdown | Go | Basic | goroutine | [LangBench](https://github.com/golang/benchmarks) | Markdown to HTML rendering |
| 54 | tile38/kdtree | Go | Basic | goroutine | [GitHub](https://github.com/tidwall/tile38) | Geospatial KD-Tree KNN + range query |


## SPEC CPU2017 Dataset Generators

The [SPEC CPU2017 dataset generators](SPECCPU2017_dataset/SPECCPU2017_dataset/README.md) are tools to reverse-engineer and extend SPEC's official dataset generation paradigms. They were used in the BenchCPU paper to "unbox" static SPEC configurations, generating over 30 valid high-fidelity datasets of continuously varying sizes for each of the 43 SPEC workloads. This enabled the configuration space exploration experiments that revealed the 20%+ performance gap and evaluation overfitting crises motivating BenchCPU. The repository includes generation scripts for all 43 workloads with documented parameter sampling bounds.

## Getting Started

BenchCPU is a multi-language CPU benchmarking suite supporting Python, C, C++, Go, and Java with configurable data scales, thread counts, and compiler choices.

```bash
# Setup and run a pair of workloads with parameter overrides
python3 scripts/run_cpu.py --workloads numpy_benchmark.matmul ffmpeg_benchmark.ffmpeg \
  --setup-env --set-param numpy_benchmark.matmul.workload.size=2048 --verbose

# Run the full BenchCPU preset suite (v0.0.1)
python3 run_v_0_0_1.py
```

## Documentation

- [Installation Guide](docs/INSTALL.md) — Prerequisites, environment setup, and system info capture
- [Usage Guide](docs/USAGE.md) — Running workloads, parameter overrides, perf collection, preset runner, and cleaning
- [Adding New Benchmarks](docs/ADD_BENCHMARK.md) — Metadata schema, step-by-step guide, and examples
- [SPEC CPU2017 Dataset Generators](SPECCPU2017_dataset/SPECCPU2017_dataset/README.md) — Tools to generate custom/extended datasets for all 43 SPEC CPU2017 workloads, supporting the experimental motivation in Section 3 of the BenchCPU paper
