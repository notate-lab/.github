<p align="center">
  <img src="../assets/notate-lab-simulator.svg" alt="notate-lab — interactive system simulation" width="100%" />
</p>

<p align="center">
  <strong>SIMULATE SYSTEMS. SEE WHAT HAPPENS.</strong><br/>
  Interactive environments for exploring execution, performance, and system behavior.
</p>

<p align="center">
  <a href="#日本語">日本語</a> · <a href="#english">English</a>
</p>

---

# 日本語

## notate-lab — システムの動きを、実験する。

notate-labは、コンピューティングシステムの内部動作をモデル化し、ブラウザー上で条件を変えながら実行特性を観察・比較するためのシミュレーターと関連技術を研究・開発する。

中心にあるのは、**構成やパラメーターを操作し、その変化が処理時間、待ち時間、スループット、リソース利用率などにどう影響するかを確かめられるインタラクティブなシミュレーション環境**である。処理の流れ、実行キュー、並列度、メモリやI/Oの競合、ボトルネックを可視化し、What-if分析を通じて異なる設計や実行方式を比較する。

シミュレーション対象はGPU演算、CPU処理、LLM推論、ストレージI/O、OSカーネルから、今後のネットワーク処理領域へと広げていく。シミュレーションによる推定と実機での計測・ベンチマークは区別し、モデルの前提条件と結果を確認できることを重視する。

### シミュレーションの対象

| 領域 | 観察・検証する要素 |
|---|---|
| **GPU / Parallel Compute** | 並列実行、ワークロード分割、実行効率、処理時間 |
| **LLM Inference** | Prefill / Decode、KV Cache、Token Length、Batching |
| **CPU Execution** | Worker、Task Scheduling、Context Switching、並列度 |
| **Storage I/O** | Queue Depth、Page Cache、I/O Latency、io_uring |
| **OS Kernel** | Scheduler、Zero-Copy、Memory Copy、NUMA、Resource Contention |
| **Networking** | Packet Processing、Queue Management、Throughput、Latency、Jitter（今後の拡張領域） |

### Projects

#### Interactive Simulators

**[ComputeScope](https://github.com/notate-lab/ComputeScope)**  
GPU演算、CPU処理、ストレージI/O、Linux Kernelなどの実行特性をブラウザー上で検証するインタラクティブなシミュレーター群。並列実行方式や処理条件を変え、処理時間、待ち時間、リソース利用率、ボトルネックなどの変化を可視化する。eBPF JSONトレースの取り込みや、モデル上の条件を変更するWhat-if分析にも取り組む。

#### Specialized Intelligence & Runtime

**[SynMini Router](https://github.com/notate-lab/synmini_router)**  
CLMを用いたコンテキスト分析と処理ルーティングの研究・実装。小型の専門モデルによる特徴抽出、判断、処理先選択などを探求する。

**[Runtime](https://github.com/notate-lab/onnxruntime-tmac-2bit-avx2)**  
2-bit T-MAC AVX2カーネルをONNX Runtimeに組み込み、CPU環境における低ビット量子化モデルの効率的な実行を探求する。

#### Context & Data Infrastructure

**[ContextBridge](https://github.com/notate-lab/ContextBridge)** — AIエージェントの作業ログをSQLiteに集約し、検索・再利用するためのコンテキスト基盤。

**[TokenCat](https://github.com/notate-lab/TokenCat)** — エージェントのログやツール実行結果を分析し、コンテキスト圧縮とトークン削減の可能性を評価・実行する。

**[MeshFox](https://github.com/notate-lab/MeshFox)** — cr-sqlite（CRDT）を利用し、複数端末に分散したSQLiteデータの変更を同期・マージする。

### CLM — システム機能に特化した小型モデル

CLM（Context Language Model）は、汎用的な会話を目的とするモデルではなく、特定のシステム機能や実行特性の模擬・推定・分析に特化した小型モデルである。システム構成、ワークロード、実行状態、トレースなどを手掛かりに、対象を限定した分析や判断を担う。

想定する役割は、実行特性の推定、ボトルネック分析、シナリオ評価、最適化候補の探索などである。複数の専門CLMが連携することで、CPU・GPU・メモリ・I/Oなど複数要素にまたがる分析を支援する。CLMはシミュレーターそのものと同義ではなく、シミュレーションやシステム分析を補助・拡張する知能レイヤーとして位置づける。

### 開発の考え方

- **Interactive by design** — 条件を変え、結果の変化をその場で観察できること。
- **Model the mechanism** — 数値だけでなく、処理フロー、キュー、競合、リソース配分など動作の仕組みを扱うこと。
- **Small, specialized intelligence** — 対象機能を限定した小型モデルを活用すること。
- **Evidence-aware** — シミュレーション上の推定値と実測値を明確に区別すること。
- **Portable execution** — ローカル、サーバー、クラウドなど多様な実行環境を視野に入れること。

ネットワーク領域やCLM連携の一部は研究・拡張の方向性であり、すべてが現時点で実装済みという意味ではない。シミュレーション結果は実機性能を保証するものではなく、対象環境での計測・検証と組み合わせて評価する。

---

# English

## notate-lab — Experiment with how systems behave.

notate-lab researches and develops interactive simulators and related technologies for modeling system behavior and exploring execution characteristics through browser-based experiments.

At the center are **interactive simulation environments where users can change configurations and parameters, then observe how those changes affect execution time, waiting time, throughput, and resource utilization**. The work focuses on making execution flows, queues, parallelism, memory and I/O contention, and bottlenecks visible — so alternative designs and execution strategies can be compared through what-if scenarios.

The current emphasis is on GPU computation, CPU execution, LLM inference, storage I/O, and operating-system kernels, with networking as an area for future expansion. Simulated estimates are distinguished from measurements and benchmarks on real hardware; assumptions and modeled results should remain inspectable.

### Simulation domains

| Domain | What we explore |
|---|---|
| **GPU / Parallel Compute** | Parallel execution, workload partitioning, efficiency, execution time |
| **LLM Inference** | Prefill / Decode, KV Cache, Token Length, Batching |
| **CPU Execution** | Workers, task scheduling, context switching, parallelism |
| **Storage I/O** | Queue depth, page cache, I/O latency, io_uring |
| **OS Kernel** | Scheduler, zero-copy, memory copy, NUMA, resource contention |
| **Networking** | Packet processing, queue management, throughput, latency, jitter (future expansion) |

### Projects

#### Interactive Simulators

**[ComputeScope](https://github.com/notate-lab/ComputeScope)**  
A collection of browser-based interactive simulators for exploring GPU computation, CPU execution, storage I/O, and Linux kernel behavior. Change execution strategies and workload conditions to inspect processing time, waiting time, resource utilization, and bottlenecks. The project also explores importing eBPF JSON traces and performing model-based what-if analysis.

#### Specialized Intelligence & Runtime

**[SynMini Router](https://github.com/notate-lab/synmini_router)** — Research and implementation of CLM-powered context analysis and processing routes, including feature extraction, decisions, and target selection using compact specialized models.

**[Runtime](https://github.com/notate-lab/onnxruntime-tmac-2bit-avx2)** — Integrates 2-bit T-MAC AVX2 kernels into ONNX Runtime to explore efficient execution of low-bit quantized models on CPUs.

#### Context & Data Infrastructure

**[ContextBridge](https://github.com/notate-lab/ContextBridge)** — A SQLite-based context layer for collecting, searching, and reusing AI agent activity logs.

**[TokenCat](https://github.com/notate-lab/TokenCat)** — Analyzes agent logs and tool outputs to evaluate and apply context compression and token reduction.

**[MeshFox](https://github.com/notate-lab/MeshFox)** — Synchronizes and merges changes across SQLite databases distributed across devices using cr-sqlite (CRDT).

### CLM — Compact models for specialized system functions

A CLM (Context Language Model) is a compact model specialized in emulating, estimating, or analyzing a defined system function or execution characteristic — rather than serving as a general-purpose conversational model. It can use system configurations, workloads, execution states, and traces to perform focused analysis and decision tasks.

Potential roles include execution estimation, bottleneck analysis, scenario evaluation, and exploration of optimization candidates. Multiple specialized CLMs may collaborate across components such as CPUs, GPUs, memory, and I/O. CLMs are not the simulators themselves; they form an intelligence layer that can support and extend simulation and system analysis.

### Engineering principles

- **Interactive by design** — Change conditions and inspect the resulting behavior.
- **Model the mechanism** — Represent execution flows, queues, contention, and resource allocation, not just headline numbers.
- **Small, specialized intelligence** — Use compact models focused on well-defined functions.
- **Evidence-aware** — Keep simulated estimates distinct from measurements on real systems.
- **Portable execution** — Consider local, server, and cloud environments.

Networking and some forms of CLM coordination are research and expansion directions, not claims that every capability is already implemented. Simulation results do not guarantee real-world performance; they should be evaluated alongside measurements in the target environment.
