<!-- writing-profile: readme -->
<!-- markdownlint-disable MD013 -->
# Sovereign Epistemics Stack: Getting-Started and Cross-Domain Migration Atlas

**Tools Are Philosophy.** Every repository maintained by Zain Dana Harper connects into one local-first, receipt-verified ecosystem anchored at [harperz9.github.io](https://harperz9.github.io/) across five capability families:

1. **Systems, OS, Compilers, and Binary Tools:** [BuildLang v2.1.0 (`HarperZ9/buildlang`)](https://github.com/HarperZ9/buildlang) (`0` open language gaps, `117` certified omniverse kernels, `274+` built author ideas, `buildc port`, `Debuild` `N93` and `N95`, `BuildDB` and `BuildQL`), BuildOS (Ring -1 UEFI bare-metal OS), BuildSDK (`N109`), BuildUI 2.0, BuildTex, and the `N112` Universal Content-Addressed AST and Merkle Build Bus.
2. **Rendering, Physics, Audio, Color, and Games:** [Superframe (The Playground) v2.1.0 (`HarperZ9/superframe`)](https://github.com/HarperZ9/superframe) and [RAW DX12 v7.1.0 (`HarperZ9/raw`)](https://github.com/HarperZ9/raw) (`583/583` runtime checks), *Low Water* (`N67`), Wave 2 Physical-Model DAW and 8-Engine and 34-Engine Studio (`254/254` tests), Multiphysics Liquid-Sand-Cloth-Layer Engine (`N116`), TypeEngine and Dynamic 3D Accession, Distill, BuildColor, Calibrate Pro, Engine Revival, BRender Archival, and Elder ENB.
3. **Frontier Native Models, Science, Finance, and Hardware:** HyperSym-SDM (`N98` and `N104` pure-CPU sequence model at `1.799` BPB), Rosetta-Iso (`N110`), Quantum 1,024-Qubit Stabilizer and 6D MPS (`N113`), Bio-Cybernetics and Robotics MPC (`N108`), Omnidomain Polymath (`N114`), Corpus Ceiling Harness (`N117`), BuildFinance, BuildOracle, Bio-Research, Crypto-Margins, Verilog RTL and Silicon Synthesis, and WoL-Pi.
4. **Verification, Writing, Research, and Knowledge Commons (`33+` Standalone Packages):** [The Flywheel v2.2.0 (`HarperZ9/flywheel`, OSI `MIT`)](https://github.com/HarperZ9/flywheel) (`33` standalone packages), [Articulate v0.19.1](https://github.com/HarperZ9/articulate) (`17`-tool register-adaptive writing and STE engine), [Gather v2.6.0](https://github.com/HarperZ9/gather), Crucible, Forum, Mneme, Canon, Plexus, Relay, Index, Learn, Library, Accountable-Surface, Coherence-Membrane, Proof-Surface, Model-Provenance-Validator, Repo-Proof-Index, [The Commons (CMMNS) v3.12.0 (`HarperZ9/cmmns`)](https://github.com/HarperZ9/cmmns) (`1,800/1,800` tests), Daylight (`53,000+` indexed local-first captures), Bulletin, Workspace, and Workstation Native Studio (`23` MCP tools).
5. **Defensive Security, Anti-Cheat, and Assurance Suite:** Phantom, WARDEN (`59`-module C++ anti-cheat framework, `3,065` tests), Anti-Cheat Sentinel (`N100`), Isomorph, Sofer, Aleph, Array, Seed, and Orca.

---

## Part 1: 5-Minute User and Developer Quickstart Across Core Toolchains

Every core repository ships a fail-closed `SHA256SUMS` one-command installer alongside standard package-manager distributions.

### 1. Install the Core Toolchain

**Windows (PowerShell 5.1+):**

```powershell
# 1. BuildLang v2.1.0 (buildc + qdb + port + debuild)
irm https://raw.githubusercontent.com/HarperZ9/buildlang/main/install.ps1 | iex

# 2. The Flywheel v2.2.0 (localhost AI gateway + 33 standalone packages + gate)
irm https://raw.githubusercontent.com/HarperZ9/flywheel/main/install.ps1 | iex

# 3. The Commons / CMMNS v3.12.0 (MV3 browser extension + cmmns CLI)
irm https://raw.githubusercontent.com/HarperZ9/cmmns/main/install.ps1 | iex

# 4. The Playground / Superframe v2.1.0 (renderer + raw_native_cli)
irm https://raw.githubusercontent.com/HarperZ9/superframe/main/install.ps1 | iex
```

**Linux and macOS:**

```sh
curl -fsSL https://raw.githubusercontent.com/HarperZ9/buildlang/main/install.sh | sh
curl -fsSL https://raw.githubusercontent.com/HarperZ9/flywheel/main/install.sh | sh
curl -fsSL https://raw.githubusercontent.com/HarperZ9/cmmns/main/install.sh | sh
curl -fsSL https://raw.githubusercontent.com/HarperZ9/superframe/main/install.sh | sh
```

**Via Cargo and PyPI:**

```sh
cargo install buildlang --locked
python -m pip install flywheel-verify articulate-writing
```

### 2. Verify Every Layer Offline in Under Two Minutes

```sh
# Seal and re-witness an offline engine-receipt/1 envelope (zero network, zero model keys)
flywheel gate

# Lint a Markdown draft locally for em dashes, filler hedges, and marketing words
articulate check README.md --profile readme --gate

# Compile and verify an effect-typed BuildLang program with native optimization
buildc check app.bld
buildc build app.bld -O 3 --native-cpu

# Verify Web/AI provenance and RFC 6962 Merkle bundles offline
cmmns provenance verify ./site-dir --origin https://harperz9.github.io/
```

---

## Part 2: How the Stack Connects End-to-End (Developer Architecture)

```text
  [ Primary Web, Code, Media & Sensor Sources ]
                       |
                       v
  1. CMMNS v3.12.0 + Gather v2.6.0 + Daylight (Local Intake & RFC 6962 Merkle Provenance)
     - Captures threads, pages (cmmns.page/1), .mp4/.flac/.vtt (#150..#152), 53,000+ Daylight items
     - Transpiles 465,147 multimodal items to typed BuildLang bld_code (N101), 1,800/1,800 tests
                       |
                       v
  2. BuildLang v2.1.0 + BuildOS + BuildSDK (Deterministic Compilation, Proof & Execution Spine)
     - Self-hosted Zero-C compiler (0 open gaps, 117 omniverse kernels, 274+ built author ideas)
     - Emits native x86-64/ARM64/RISC-V, 5 GPU shader targets (N106), WASM, Verilog RTL
                       |
          +------------+------------+
          |                         |
          v                         v
  3a. Superframe v2.1.0 + RAW v7.1  3b. The Flywheel v2.2.0 (33 packages) + WARDEN
      - 40/40 0-ULP BLD modules         - Localhost gateway (127.0.0.1:8799)
      - 600/600 5-API GPU shaders       - 115/115 Three-Plate Oracle & Lean 4 proofs
      - N102 2.03M rays/s, N116 physics - durable_log_rag (100% Recall@1) & Data Forge
      - RAW DX12 v7.1.0 + Wave 2 DAW    - engine-receipt/1 (8.79 ms write / 21.5 us check)
          |                         |
          +------------+------------+
                       |
                       v
  4. harperz9.github.io + Articulate v0.19.1
     - Live WebGPU Playground, 32-module WASM Bridge V8, 30 studies, STE prose gates
```

---

## Part 3: Cross-Language & Binary Migration Guide (`buildc port` + `debuild`)

### 1. Source-to-BuildLang Transpilation (`buildc port`)

`buildc port` deterministically migrates source modules across **12 languages** (**C, C++, Rust, Python, TypeScript/JavaScript, Go, Zig, Lua, SQL, HLSL/GLSL/WGSL, and Verilog**) into effect-typed `.bld` source (`18/18` byte-for-byte output parity on supported slices and `14/14` fail-closed refusals with exact line diagnostics on unsupported constructs):

```sh
# Port C, Rust, Python, SQL, or shader code into effect-typed BuildLang
buildc port legacy_filter.c -o legacy_filter.bld
buildc port analytics.py -o analytics.bld
buildc port query.sql -o query.bld
buildc port lighting.hlsl -o lighting.bld

# Type-check, prove contracts, emit superoptimizer certificates, and compile native
buildc verify legacy_filter.bld
buildc build legacy_filter.bld -O 3 --native-cpu --superopt-cert cert.json
buildc verify-cert cert.json
```

### 2. Binary-to-BuildLang Lifting (`debuild`)

When legacy source is unavailable or locked in compiled binaries, `debuild` (`N93`/`N95`) lifts **PE64, ELF, Mach-O, and WebAssembly** binaries into structured, verifiable BuildLang IR at `192,797` functions/s (with a `0.556 ms` bytecode VM devirtualizer). Recompiled through `buildc -O 3`, lifted real-world game binary functions (`Zero Parades`) run `1.43x` faster than the original x86-64 machine code.

---

## Part 4: Cross-Domain Migration Playbooks

### Domain A: Python, NumPy, SQLite, PyTorch, and CUDA HPC -> `BuildLang v2.1.0`

| Starting Stack | Target in `HarperZ9/buildlang` | Migration Outcome |
| :-- | :-- | :-- |
| Python, NumPy, and SciPy scripts | `stdlib/domains/` (`N105` `7`-domain stdlib) | **`16.3x` to `155.6x` faster**, `15/15` bit-exact `0`-ULP special functions |
| SQLite and embedded DuckDB queries | `BuildDB` and `BuildQL` (`qdb`) | **`15.44x` faster** deterministic query execution, `0/500` silent corruptions |
| Native CUDA FP64 HPC kernels | `N97` Fused GPU Ozaki-II RNS-CRT | **`8.29x` faster** and **`120x` more accurate** than RTX 4090 hardware FP64 |
| Small GPU PyTorch Transformers | `N98` and `N104` `HyperSym-SDM Pass 4` | **`1.799` BPB** (`67.94%` top-1) in `45.2s` CPU-only (`0 MB` VRAM) vs `3.014` BPB RTX 4090 Transformer |
| Single-API Slang, DXC, and Naga shaders | `N106` Unified Host-GPU Shader IR | **5 backends** (`SPIR-V`, `WGSL`, `HLSL`, `GLSL`, `MSL`), static SSA uniformity + layout proofs, `3.88M` inv/s VM |
| Raster PNG textures and style references | `N107` `art_into_code` | **`28.80 dB` PSNR** at **`27.42x` compression** as pure procedural BuildLang code |

### Domain B: Unity, Unreal, ENB, Community Shaders, and Heavy DAWs -> `Superframe v2.1.0` and `RAW DX12 v7.1.0`

| Starting Stack | Target in `HarperZ9/superframe` and `HarperZ9/raw` | Migration Outcome |
| :-- | :-- | :-- |
| Legacy D3D11, ENB, and Community Shaders post-FX | `RAW DX12 v7.1.0` and Wave 1 `raw-rt9` | **`583/583` runtime checks**, XeSS/DLSS/custom 4K RILSS 8.5-4K upscaling, GPU trails, zero-stutter PSO cache |
| Leaky polygon CSG and slow voxel marchers | `N102` Watertight Hybrid Voxel and Polygon Core | **`2.03M` rays/s** CPU raycast with **`0` manifold leaks** |
| High-overdraw foliage and distant LOD meshes | `N99` 8-Strip Octahedral Impostors | **`70.17%` overdraw reduction** with deterministic view interpolation |
| Unverified C++ shader and math helpers | `native/bld/` and GPU Shader Pack | **`40/40` `0`-ULP** C++23 parity modules + **`600/600`** verified 5-backend GPU shaders |
| Opaque VST audio chains | Wave 2 Physical-Model FDTD and Navier-Stokes DAW | **`254/254` deterministic audio tests**, 48 kHz FDN-8 reverb, LUFS and true-peak verification |

### Domain C: LangChain, LlamaIndex, OpenRouter, and LLM Judges -> `The Flywheel v2.2.0`

See the dedicated [Flywheel Migration and Benchmarks Guide](https://github.com/HarperZ9/flywheel/blob/main/docs/MIGRATION-AND-BENCHMARKS.md):

- **Agent wrappers -> `flywheel code` + `accountable-surface` + `Three-Plate Oracle` (`115/115` recall):** Default-deny `ALLOW`, `DENY`, or `NEEDS_HUMAN` grants, shell AST capability checks, and `48/48` witnessed harness capabilities (`10` declared by none of `codex`, `cursor`, `claude code`, `hermes`, `omp`).
- **Lossy chunk RAG (`62.5%` Recall-at-1) -> `durable_log_rag` (`100.0%` Recall-at-1):** Append-only `256`-token SHA-256 blocks in pure Python stdlib (`0` runtime deps).
- **Hosted proxy routers -> `flywheel up` (`127.0.0.1:8799`):** Local `/v1/chat/completions`, `/v1/responses`, and `/v1/messages` routing at `5.81 ms` median plain overhead (two durable fsync commits included) with OS credential-store keys.
- **Regex dataset scripts -> `Data Forge` (`283.7k` rows/s):** 6-stage Merkle-sealed synthesis with `> 150x` faster `SIG-058` privacy scanning and `emet` `#![forbid(unsafe_code)]` Rust byte witnesses.
- **Soft LLM judges -> `flywheel check-output --lean --verify-lean`:** External authority contracts + machine-checked Lean 4 theorems.

### Domain D: Opaque Platform Moderation and Cloud C2PA Silos -> `CMMNS v3.12.0` and `Articulate v0.19.1`

See the dedicated [CMMNS Getting-Started and Migration Guide](https://github.com/HarperZ9/cmmns/blob/main/docs/GETTING-STARTED-AND-MIGRATION.md):

- **Engagement-ranked threads -> Local `CMMNS` MV3 Evidence Window:** 95% thread skew intervals, `19,000` ClaimReview fact-checks (`319` outlets), Wikidata site ownership, `1,800/1,800` tests, and held-out precision reporting with zero browsing telemetry.
- **Cloud C2PA vendor APIs -> Offline RFC 6962 `cib-verify`:** `O(N log N)` Merkle trees (`28/28` inclusion and consistency proofs) + fail-closed PII firewall + `32` Browser and V8 WASM Bridge V8 modules (`0` npm deps).
- **Manual media folders -> `#150..#152` Study Pipeline + `Daylight` + `N101`:** Direct multi-site `.mp4`, `.flac`, and `.vtt` intake (refusing DRM, paywalls, and CAPTCHAs) across `53,000+` Daylight captures and `465,147` SHA-256-sealed `bld_code` study records.
- **Cloud grammar checkers and black-box AI detectors -> `Articulate`:** Local zero-dependency `17`-tool register gates (`pip install articulate-writing`).

---

## Part 5: Published Scientific Nulls and Honesty Ledger

Rigorous measurement requires keeping negative and null outcomes in the denominator permanently:

1. **Empirical Research Corpus (`harperz9.github.io/studies/`):** `12` of `30` published Wave-1 empirical studies report null results openly alongside full reproduction scripts.
2. **Continued Pretraining Null (`flywheel` `paired-replication`):** Continued pretraining on the workspace corpus moved general code completion `-3.05` percentage points across `164` tasks (`9` gains, `14` regressions, exact `p = 0.4049`).
3. **Retired Shared-First-Attempt Benchmark (`flywheel` `m7`):** Verified inference scored `9/10` vs single-shot `8/10` (`+0.100`, 95% CI `[-0.236, +0.420]` spanning zero); retired 2026-07-26 because both arms shared their first call, and no capability uplift is claimed.
4. **Stylometric Authorship False-Positive Rate (`articulate`):** Across `183` texts of known origin, prose tell counts flagged `57` of `75` human-written texts alongside `84` of `84` AI texts; Articulate is therefore documented strictly as a prose-quality linter, never an authorship detector.

---

## Part 6: Direct Links to Ecosystem Guides

- **BuildLang v2.1.0, BuildOS, BuildSDK, and Debuild:** [HarperZ9/buildlang](https://github.com/HarperZ9/buildlang) (`docs/GETTING-STARTED.md`, `docs/MIGRATION-AND-TRANSPILER-GUIDE.md`)
- **Superframe v2.1.0, RAW DX12 v7.1.0, Low Water, and Wave 2 DAW:** [HarperZ9/superframe](https://github.com/HarperZ9/superframe) and [Live WebGPU Studio](https://harperz9.github.io/playground/)
- **The Flywheel v2.2.0 (33 packages) and Articulate v0.19.1:** [Getting Started](https://github.com/HarperZ9/flywheel/blob/main/docs/GETTING-STARTED.md) and [Migration and Benchmarks](https://github.com/HarperZ9/flywheel/blob/main/docs/MIGRATION-AND-BENCHMARKS.md)
- **The Commons (CMMNS v3.12.0) and Daylight:** [Getting Started and Migration](https://github.com/HarperZ9/cmmns/blob/main/docs/GETTING-STARTED-AND-MIGRATION.md) and [Install Guide](https://harperz9.github.io/cmmns/install.html)
- **Publications, Studies, and Security Suite:** [Publications](https://harperz9.github.io/publications.html), [30 Empirical Studies](https://harperz9.github.io/studies/), and [Security](https://harperz9.github.io/security.html)
