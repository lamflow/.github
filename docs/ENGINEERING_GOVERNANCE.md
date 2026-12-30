# LamFlow Organization Engineering Governance

**Status:** Engineering policy v1
**Scope:** All repositories in the `lamflow` organization
**Last reviewed:** 2026-12-27

This policy governs cross-repository engineering, compatibility, releases, and qualification. It complements existing ADRs, repository documentation, and implementation issues; it does not replace them.

## 1. Repository and product boundaries

- **Runtime:** `lamflow` owns the Rust runtime, Core, public interfaces, CLI, and in-repository built-in plugins.
- **Plugin ecosystem:** independent repositories (`lamflow-onnx`, `lamflow-whisper`, `lamflow-ncnn`, `lamflow-llama`, `lamflow-tts`) own optional integrations and heavy inference backends, integrating through the published Plugin ABI and SDK.
- **Developer experience and SDKs:** `studio`, `lamflow-plugin-template`, `lamflow-apple`, and platform/language SDKs own their respective experiences.
- **Distribution:** package repositories (`homebrew-tap`) and release workflows distribute versioned artifacts without taking ownership of Runtime internals.

Repository boundaries are intentional. Do not split or merge repositories solely for symmetry. Built-in plugins may remain in the Runtime monorepo; independently released plugins remain independently buildable and distributable.

## 2. Stable interface policy

The current public native plugin contract is **Core ABI v6** and **Plugin ABI v3**, frozen as additive-only binary interfaces across the `0.5.x`–`0.10.x` release lines.

- Preserve the documented additive-only compatibility commitment for applicable release lines.
- Do not change existing struct layouts, enum discriminants, vtable slots, exported signatures, ownership rules, or lifecycle semantics without an explicit ABI/versioning decision.
- Additive host API growth must follow the documented size/version negotiation rules. Consumers must check structure sizes before accessing appended fields.
- ABI compatibility is necessary but not sufficient for Runtime compatibility: a plugin may require host capabilities introduced after the ABI itself (e.g., live options control plane hooks, streaming continuation, or `LamFlowGpuBuffer`).
- Any proposed ABI break requires dedicated design review, migration plan, compatibility tests, and release-note treatment. This policy does not authorize an ABI change.

## 3. Plugin compatibility contract

Every official out-of-tree plugin must publish a machine-readable compatibility declaration containing:

| Field | Requirement |
| --- | --- |
| Core ABI | Required ABI version(s) |
| Plugin ABI | Required plugin ABI version(s) |
| Minimum Runtime | Lowest Runtime release actually tested and supported |
| Required Features | Host capabilities required for correct operation |
| Optional Features | Capabilities used only when available |
| Platforms | Supported OS, architecture, and toolchain combinations |
| SDK provenance | SDK release/version and source artifact used to build |
| Dependencies | External runtime libraries and supported ABI/version ranges |

Distinguish **declared**, **built**, and **runtime-tested** support. A documentation claim is not proof that an artifact was tested.

Enforce compatibility cleanly across both distribution and runtime paths without breaking single-DSO loading:

- **Install / package / CI time (`plugin.yaml`):** `lamflow plugin install`, `lamflow plugin verify`, and plugin CI enforce `min_runtime`, ABI versions, required host features, target platforms, and dependency metadata declared in `plugin.yaml`.
- **Load / runtime time (`lamflow_load_plugin` / `lamflow_verify_plugin`):** direct shared-library loading (`<exe-dir>/kernels/`, `LAMFLOW_KERNEL_PATH`, `lamflow.load_plugin(path)`) must not require a sidecar `plugin.yaml` on disk. Instead, native plugins that require post-base host capabilities declare them via an additive, optional C ABI probe (or struct-size negotiation) so the loader rejects incompatible binaries before registration or any kernel callback.

A minimum Runtime version is a useful conservative constraint; feature checks are more precise when capabilities can be queried directly.

Do not introduce a competing manifest format. Extend the existing `plugin.yaml` convention only through a reviewed schema change. Until the loader/installer consumes a field, label it informational rather than enforced.

## 4. Plugin CI requirements

Official plugin CI should, where applicable:

- Build against released SDK artifacts, not only the current development branch.
- Test the declared minimum supported Runtime/SDK version and the current supported version.
- Compile and load a real shared-library plugin through the production loader.
- Exercise a representative graph/kernel execution path.
- Validate ABI and required-feature rejection paths.
- Test every platform claimed as supported, or clearly mark it cross-compiled / not runtime-qualified.
- Retain artifact hashes, source commit, SDK version, compiler/toolchain, and CI run references.

A fallback to `main` must not silently turn a failed released-SDK test into a passing minimum-version test.

## 5. Cross-repository release gate

For each Runtime release candidate:

1. Freeze the candidate and record its immutable commit/tag.
2. Build and validate SDK artifacts from that exact candidate.
3. Run ABI/header/export and external-consumer tests.
4. Run official plugin compatibility jobs against the candidate and declared minimum supported baseline.
5. Validate platform SDKs and package-manager metadata that claim compatibility.
6. Publish an evidence-backed report with tested versions, platforms, hashes, CI links, known gaps, and explicit exceptions.

Classify gates as:
- **Required:** must pass for declared Tier-1 support.
- **Conditional:** must pass for each platform/backend claimed as supported.
- **Informational:** recorded but not a release blocker.

Roll out cross-repository gates incrementally so release velocity is not stalled by flaky downstream runners: start with published SDK external-consumer verification plus one flagship out-of-tree plugin (`lamflow-onnx`) as **Required**, and onboard remaining official plugins, `lamflow-apple`, and `homebrew-tap` as **Informational** before graduating stable jobs to **Required**.

Do not infer cross-repository compatibility from independent green CI badges. A skipped test is not a pass; cross-compilation is not physical-device qualification.

## 6. Artifact provenance and plugin trust

Native Plugin ABI v3 modules execute in the host process with the host's operating-system privileges. ABI validation, checksums, and atomic registration do not sandbox native code or authenticate its publisher. *(Browser-side WASM/JS pipelines in `studio` run inside a browser Web Worker for thread/DOM execution isolation—not as a security sandbox—and rely on static AST admission checks plus maintainer code review rather than native DSO trust semantics.)*

Use the existing trust categories:
- **Official:** released from a project-controlled repository/channel; provenance, not independent security certification.
- **Community:** maintained outside the project; do not imply project audit or endorsement.
- **Experimental:** pre-release or insufficiently qualified; not production-ready by default.

For production artifacts, retain immutable source tag/commit, checksum, release URL, SDK/toolchain provenance, and available signature/build-attestation evidence. Do not claim signature enforcement unless a consumer verifies the signature and trust chain.

Keep plugin installation paths and parent directories under trusted administrative control. Treat environment-based search paths as security-sensitive configuration. This policy complements the existing plugin trust policy in `lamflow/docs/kernel-plugins.md`.

## 7. Platform qualification levels

| Level | Evidence | Permitted claim |
| --- | --- | --- |
| L0 | Static analysis / source inspection | Static checks passed |
| L1 | Cross-compilation | Target compiled |
| L2 | Emulator / simulator | Simulated environment passed |
| L3 | Physical device | Real hardware smoke/integration test passed |
| L4 | Long-run qualification | Stability, resource, recovery, and performance campaign passed |

Never describe L1/L2 evidence as physical-device qualification. Record device models, OS versions, drivers, peripherals, duration, and limitations for L3/L4.

## 8. Studio and Runtime separation

Studio (`lamflow/studio`) remains an independent developer product. Runtime (`lamflow/lamflow`) owns deterministic execution and public runtime contracts. Studio may consume Runtime capabilities and produce portable graphs/configuration, but Studio-specific UI, browser, and collaboration concerns must not become Core dependencies.

Cross-repository boundaries for Studio:
- **Local companion protocol (`studio` ↔ `lamflow studio`):** browser-to-CLI pairing (HTTP/SSE job submission, kernel discovery, Chrome Trace retrieval) is an explicit versioned contract and must negotiate capabilities/versions via its health/metadata endpoint rather than relying on undocumented assumptions.
- **Browser-side WASM & lazy JS kernels:** Studio's WebAssembly builds and per-pipeline `kernels.mjs` modules execute in a browser Web Worker for off-main-thread and DOM isolation (not a security boundary for arbitrary untrusted JS). Contributions are gated by CI static AST admission checks (without executing PR JS) plus maintainer review, and remain isolated from Core's native ABI contract.

## 9. Cross-repository change control

Any change affecting multiple repositories must identify:
- Owning repository and responsible maintainers.
- Public contract or artifact affected.
- Compatibility impact and migration path.
- Downstream repositories and required CI jobs.
- Release ordering and rollback strategy.
- Evidence required for acceptance.

A repository-local implementation may merge independently only when it does not claim untested cross-repository compatibility.

## 10. Rollout

### Phase 1 — Compatibility contract
- Formalize the existing `plugin.yaml` schema for ABI, minimum Runtime, required/optional features, platforms, and SDK provenance.
- Enforce package-level compatibility in `lamflow plugin install` / `verify`, and add an additive optional C capability probe in the runtime loader so single-DSO loading enforces required host features before registration.
- Add minimum released-SDK and Runtime regression coverage to the plugin template and official plugin CI.

### Phase 2 — Release integration
- Define the official plugin/SDK/platform compatibility matrix.
- Add a release-candidate workflow that runs the matrix (starting with published SDK consumer + `lamflow-onnx` as Required, and remaining official plugins / Apple SDK / Homebrew as Informational) and publishes an evidence-backed report.
- Graduate stable Informational matrix jobs to Required after consecutive clean releases.

### Phase 3 — Supply-chain hardening
- Standardize provenance metadata and build attestations.
- Evaluate signature verification and publisher identity policy before making enforcement mandatory.

### Phase 4 — Hardware qualification
- Continue physical-device, driver, peripheral, long-run, and representative performance qualification under the existing support-tier policy.

## 11. Invariants and non-goals

This policy does not:
- authorize changing Core ABI v6 or Plugin ABI v3;
- require all plugins to move into the Runtime monorepo;
- move heavy inference dependencies into Core;
- make Studio a Runtime dependency;
- turn native plugins into sandboxed code;
- require a sidecar `plugin.yaml` on disk for direct single-DSO `lamflow_load_plugin()` calls;
- promote Tier-2 hardware work into a Tier-1 release blocker without an explicit scope decision;
- replace existing ADRs, release issues, or repository-specific implementation plans.

## 12. Existing work to reuse

Avoid duplicating completed work:
- [#528 — out-of-tree plugin template](https://github.com/lamflow/lamflow/issues/528) (completed).
- [#546 — ADR, ABI, ownership, and lifecycle guardrails](https://github.com/lamflow/lamflow/issues/546) (closed; review its disposition before proposing overlapping work).
- [#547 — architecture conformance checklist](https://github.com/lamflow/lamflow/issues/547) (completed).
- [#557 — plugin provenance and trust policy](https://github.com/lamflow/lamflow/issues/557) (completed).
- [#566 — v0.7.0 release gates](https://github.com/lamflow/lamflow/issues/566) (completed).
- [#534 — physical hardware qualification](https://github.com/lamflow/lamflow/issues/534) (existing qualification tracker).

New implementation issues must target missing enforcement or automation, not restate these deliverables.
