<p align="center">
  <img src="./logo.svg" width="84" height="84" alt="LamFlow logo" />
</p>

<h1 align="center">LamFlow</h1>

<p align="center">
  <strong>Deterministic dataflow engine for real-time multimodal &amp; AI inference pipelines</strong><br/>
  Rust core &middot; C / C++17 SDK &middot; Python &middot; WebAssembly &amp; Studio &middot; Android, Apple &amp; HarmonyOS Mobile SDKs &middot; Plugin ABI v3
</p>

<p align="center">
  <a href="https://lamflow.github.io/"><img src="https://img.shields.io/badge/portal-lamflow.github.io-14b8a6?style=flat-square" alt="LamFlow Portal"/></a>
  <a href="https://lamflow.github.io/studio/"><img src="https://img.shields.io/badge/LamFlow%20Studio-Try%20in%20Browser-6366f1?style=flat-square" alt="LamFlow Studio"/></a>
  <a href="https://lamflow.github.io/lamflow/"><img src="https://img.shields.io/badge/docs-lamflow.github.io-0f172a?style=flat-square" alt="Docs"/></a>
  <a href="https://pypi.org/project/lamflow/"><img src="https://img.shields.io/pypi/v/lamflow?style=flat-square&color=14b8a6" alt="PyPI"/></a>
  <a href="https://crates.io/crates/lamflow"><img src="https://img.shields.io/crates/v/lamflow?style=flat-square&color=f59e0b" alt="crates.io"/></a>
  <a href="https://github.com/lamflow/lamflow/releases"><img src="https://img.shields.io/github/v/release/lamflow/lamflow?style=flat-square" alt="Releases"/></a>
</p>

---

### Ecosystem Repositories

| Repository | Description | Prebuilt Targets |
| --- | --- | --- |
| **[`lamflow/lamflow`](https://github.com/lamflow/lamflow)** | Core Rust dataflow engine (frozen **Core ABI v6** / **Plugin ABI v3** with pre-registration runtime &amp; feature compatibility enforcement, unified core plugin host, zero-downtime live `update_node_options` + mid-stream barge-in, `LamFlowGpuBuffer` zero-copy contract, `sticky_inputs`, deadline-bounded `batch`, cooperative token streaming), C/C++17 SDK, `lamflow` CLI (`plugin install/upgrade/rollback/doctor/verify`, `studio` bridge, `--ui`, `--ui-control`, `--trace`, `--diag-dot`, `--metrics-out`, `/healthz`, `/readyz`, Prometheus + OTLP `/api/otlp/metrics`), Python bindings (`lamflow` with NumPy &amp; DLPack v0.8/v1.0 zero-copy interop), WebAssembly runtime (`@lamflow/web`), **Android Prefab AAR**, **Apple XCFramework / SwiftPM**, **HarmonyOS CameraKit** demo, in-repo plugins (`lamflow-jsonl`, `lamflow-image`, `lamflow-rtsp`, `lamflow-record`, `lamflow-realtime-sinks`), and the single-YAML **See + Hear + Think + Speak** voice assistant demo. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64`, WebAssembly, Android AAR, Apple XCFramework, PyPI, crates.io |
| **[`lamflow/studio`](https://github.com/lamflow/studio)** | Local-first visual workbench &amp; shareable pipeline gallery ([**Try Live →**](https://lamflow.github.io/studio/)). Ships 14 direct-link pipelines (**AI Depth Bokeh**, **4× Super-Res**, **Portrait Matting**, **Hair Silhouette**, **Risograph Duotone**, **Edge-Aware ASCII Art**, conditional routing, feedback loops, and native video pipelines) powered by Rust WASM, WebGPU / ONNX Runtime Web, and lazy-loaded per-pipeline JS custom kernels (`pipelines/<slug>/kernels.mjs`), with live webcam, DAG / YAML Playground, Chrome Trace timeline profiler, and native `lamflow studio` protocol `v1.1.0` bridge. | GitHub Pages (Browser WASM / WebGPU) &amp; Native `lamflow studio` bridge |
| **[`lamflow/lamflow-tts`](https://github.com/lamflow/lamflow-tts)** | Out-of-tree streaming neural text-to-speech plugin (`TtsSynthesize`, `TextStreamSource`, `WavAudioSink`) powered by `sherpa-onnx` (Kokoro, Piper VITS, Matcha, Kitten) plus a zero-model offline `synth` backend, clause-level streaming, and live barge-in interruption via `update_node_options`. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64` |
| **[`lamflow/lamflow-llama`](https://github.com/lamflow/lamflow-llama)** | Out-of-tree `llama.cpp` LLM &amp; `libmtmd` VLM plugin (`LlamaGenerate`, `PromptTemplate`, `PromptSource`, `TextStreamSink`) with `LamFlowGpuBuffer` VLM ingestion, cooperative low-TTFT token streaming, `Graph::reset()` weight reuse, and multimodal **See + Hear + Think + Speak** pipelines. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64`, Android `arm64` static |
| **[`lamflow/lamflow-onnx`](https://github.com/lamflow/lamflow-onnx)** | Out-of-tree ONNX Runtime vision inference plugin (`OnnxDetect`, `OnnxDrawBoxes`, `OnnxJsonSink`) with `LamFlowGpuBuffer` zero-copy support and reproducible Python-vs-native CLI benchmarks using conditional routing (`type: route`). | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64` |
| **[`lamflow/lamflow-whisper`](https://github.com/lamflow/lamflow-whisper)** | Out-of-tree streaming audio AI plugin (`AudioVadGate` via Silero VAD / energy VAD, `WhisperTranscribe` via `whisper.cpp`, `WavAudioSource`, `TranscriptSink`) with `type: route` speech branching, `on_error: skip`, and `--trace` RTF/RSS benchmarks. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64` |
| **[`lamflow/lamflow-ncnn`](https://github.com/lamflow/lamflow-ncnn)** | Lightweight edge &amp; mobile inference plugin (`NcnnInfer` wrapping Tencent NCNN with CPU + Vulkan `LamFlowGpuBuffer` zero-copy), `Graph::reset()` weight reuse, Python-vs-CLI parity, and a 30 FPS YOLOv8n CameraX Android APK. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64`, Android `arm64` static |
| **[`lamflow/lamflow-plugin-template`](https://github.com/lamflow/lamflow-plugin-template)** | *(Template)* Standalone 5-minute starter repository for authoring, testing (`KernelRunner`), declaring runtime/feature compatibility (`plugin.yaml` + `LAMFLOW_DEFINE_KERNEL_PLUGIN_COMPAT_EX`), and packaging out-of-tree C++17 kernel plugins against a prebuilt LamFlow SDK archive. | Template (Linux / macOS / Windows) |
| **[`lamflow/homebrew-tap`](https://github.com/lamflow/homebrew-tap)** | Official Homebrew tap (`brew install lamflow/tap/lamflow` &amp; `lamflow-ffmpeg`) distributing the native CLI, C/C++ SDK, and FFmpeg media plugins. | macOS `arm64`, Linux `x86_64`/`aarch64` |
| **[`lamflow/lamflow-apple`](https://github.com/lamflow/lamflow-apple)** | Official Swift Package Manager distribution (`CLamFlow.xcframework` + idiomatic `import LamFlow` Swift bindings) for Apple platforms. | iOS `arm64`, iOS Simulator `arm64`, macOS `arm64` |

### Why LamFlow?

- **Prototype in Python, deploy natively on the exact same YAML** — load C++ plugins in Python via `lamflow.load_plugin()`, exchange tensors zero-copy via NumPy &amp; **DLPack v0.8/v1.0** (PyTorch / JAX / CuPy), then run the identical graph definition in the native `lamflow` CLI, mobile app, or embedded Rust/C++ host with zero Python overhead.
- **Zero-install browser workbench &amp; native bridge** — open [**LamFlow Studio**](https://lamflow.github.io/studio/) to run Rust WASM + WebGPU + lazy JS pipelines locally in your browser (zero uploads), inspect real LamFlow DAGs &amp; per-node timelines, or connect to `lamflow studio` (protocol `v1.1.0`) for native GPU &amp; video execution.
- **End-to-end GPU zero-copy &amp; real-time scheduling** — unified `LamFlowGpuBuffer` contract across Vulkan, OpenCL, ONNX Runtime, NCNN, and `llama.cpp`, paired with timestamp-ordered streams, `sync` / `immediate` / `fixed_size` / `sync_set` / deadline-bounded `batch` policies, multi-rate `sticky_inputs`, cooperative 1-to-N streaming, backpressure watermarks, feedback edges, and subgraphs.
- **Zero-downtime live control plane** — hot-reconfigure node options, route rules, and mid-stream barge-in cancellation via `update_node_options` (Rust / C / C++ / Python / Kotlin / Swift) or the opt-in Web Inspector control panel (`lamflow run --ui-control`) without stopping the graph or dropping frames.
- **Version-safe plugin ecosystem &amp; mobile SDKs** — frozen **Core ABI v6** (`flow.h`) and **Plugin ABI v3** (`plugin.h`) with pre-registration `min_lamflow_version` &amp; `required_features` enforcement, full CLI lifecycle management (`lamflow plugin install / upgrade / rollback / doctor / verify`), prebuilt **Android Prefab AAR** &amp; **Apple XCFramework / SwiftPM** packages, and a signed catalog at `https://lamflow.github.io/lamflow/plugins.json`.
- **Production observability &amp; verifiable releases** — `/healthz`, `/readyz`, Prometheus `/metrics`, OTLP/JSON `/api/otlp/metrics`, `--metrics-out`, `SIGTERM` graceful shutdown, live zero-CDN web inspector (`--ui`), Chrome Trace (`--trace`), Graphviz bottleneck graphs (`--diag-dot`), deterministic record/replay (`lamflow-record`), plus an evidence-backed cross-repository compatibility matrix and **SLSA Build Provenance v1** attestations on every release.

### Quick Install

```bash
# Native CLI + C/C++ SDK (Homebrew or one-line SHA-256 verified installer)
brew install lamflow/tap/lamflow
curl -fsSL https://lamflow.github.io/lamflow/install.sh | sh

# Python bindings (prebuilt wheels with NumPy & DLPack interop)
pip install lamflow

# Rust core crate
cargo add lamflow

# Official prebuilt CLI plugins (SHA-256 + Plugin ABI v3 + runtime compatibility verified)
lamflow plugin search
lamflow plugin install lamflow-onnx
lamflow plugin install lamflow-tts
lamflow plugin doctor

# Connect local native GPU / video plugins to LamFlow Studio (https://lamflow.github.io/studio/)
lamflow studio
```

Or try LamFlow directly in your browser with zero installation at [**lamflow.github.io/studio**](https://lamflow.github.io/studio/). Prebuilt native SDK archives (C/C++ headers, `lamflow` CLI, CMake package config), **Android Prefab AAR**, **Apple XCFramework / SwiftPM** bundles, and **SLSA Provenance v1** attestations are published on [GitHub Releases](https://github.com/lamflow/lamflow/releases).

### Links

- **Official Portal:** <https://lamflow.github.io/>
- **LamFlow Studio (Try in Browser):** <https://lamflow.github.io/studio/>
- **Documentation Portal:** <https://lamflow.github.io/lamflow/>
- **Installation Guide:** [`docs/installation.md`](https://github.com/lamflow/lamflow/blob/main/docs/installation.md)
- **Voice Assistant Demo (See + Hear + Think + Speak):** [`docs/demos/voice-assistant.md`](https://github.com/lamflow/lamflow/blob/main/docs/demos/voice-assistant.md)
- **GPU Zero-Copy Benchmarks:** [`docs/benchmarks/gpu-zero-copy.md`](https://github.com/lamflow/lamflow/blob/main/docs/benchmarks/gpu-zero-copy.md)
- **Production Readiness Guide:** [`docs/production-readiness.md`](https://github.com/lamflow/lamflow/blob/main/docs/production-readiness.md)
- **Release Compatibility Matrix:** [`docs/release-compatibility-matrix.md`](https://github.com/lamflow/lamflow/blob/main/docs/release-compatibility-matrix.md)
- **Hardware Qualification Report:** [`docs/qualification-report.md`](https://github.com/lamflow/lamflow/blob/main/docs/qualification-report.md)
- **Engineering Governance:** [`docs/ENGINEERING_GOVERNANCE.md`](https://github.com/lamflow/.github/blob/main/docs/ENGINEERING_GOVERNANCE.md)
- **Roadmap:** [`lamflow/lamflow/ROADMAP.md`](https://github.com/lamflow/lamflow/blob/main/ROADMAP.md)
- **Contributing:** [`good first issue`](https://github.com/lamflow/lamflow/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) &middot; [`help wanted`](https://github.com/lamflow/lamflow/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
