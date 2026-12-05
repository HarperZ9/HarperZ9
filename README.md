<!-- markdownlint-disable MD013 MD033 MD041 -->

<a href="https://harperz9.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/art/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/art/hero-light.svg">
    <img alt="Zain Dana Harper. Deterministic compilers, local verification models, and real-time rendering engines." src="docs/art/hero-light.svg" width="100%">
  </picture>
</a>

<p>
  <a href="https://github.com/HarperZ9/buildlang/releases/latest"><img alt="BuildLang latest release" src="docs/art/badge-buildlang.svg"></a>
  <a href="https://github.com/HarperZ9/superframe/releases/latest"><img alt="The Playground latest release" src="docs/art/badge-playground.svg"></a>
  <a href="https://github.com/HarperZ9/flywheel/releases/latest"><img alt="Flywheel latest release" src="docs/art/badge-flywheel.svg"></a>
  <a href="https://github.com/HarperZ9/cmmns/releases/latest"><img alt="CMMNS latest release" src="docs/art/badge-cmmns.svg"></a>
  <a href="https://github.com/HarperZ9/articulate/releases/latest"><img alt="Articulate latest release" src="docs/art/badge-articulate.svg"></a>
  <a href="https://harperz9.github.io/publications.html"><img alt="Latest writing" src="docs/art/badge-writing.svg"></a>
</p>

I am Zain Dana Harper, a sole proprietor in Kent, Washington building deterministic compilers, verifiable local AI models, and real-time rendering engines across 168 public repositories (215 total).
I came to software after eleven years in Pacific Northwest production arboriculture and thirteen years of self-taught programming.
Every benchmark and study ships with offline replay scripts, planted failing controls, and public null results (12 honest nulls across 30 empirical studies and 13 Zenodo DOIs).

[Site](https://harperz9.github.io/) ·
[3D Studio](https://harperz9.github.io/playground/studio/) ·
[Models](https://harperz9.github.io/models.html) ·
[Benchmarks](https://harperz9.github.io/benchmarks.html) ·
[Tools](https://harperz9.github.io/tools.html) ·
[Security](https://harperz9.github.io/security.html) ·
[Research](https://harperz9.github.io/research.html) ·
[Work / Hire](https://harperz9.github.io/hire.html) ·
[Resume](https://harperz9.github.io/resume.html) ·
[CV](https://harperz9.github.io/cv.html)

## Current Releases (December 2026)

| Platform | Version | License | What It Ships | Live Surface |
| --- | --- | --- | --- | --- |
| [BuildLang](https://github.com/HarperZ9/buildlang) | `v2.10.0` | `AGPL-3.0-only` | Self-hosted deterministic compiler (x86-64, WASM with bit-exact fdlibm math and persistent globals, C, HLSL, GLSL, WGSL, Metal), Forma B-Rep CAD pipe, BuildDB, and pure BuildLang WASM Studio Workbench | [buildlang.html](https://harperz9.github.io/buildlang.html) |
| [Superframe](https://github.com/HarperZ9/superframe) | `v2.4.0` | `FSL-1.1-MIT` | Pure BuildLang WASM 3D Viewport Studio with UE6-style dirty-tracked GPU caching, 5 shading modes (GGX PBR, Clay, Normals, Kubelka-Munk Impasto, Darkroom Halation), Ruined Wall + Rebar, Penrose/Phyllotaxis/Silicon generators, Forma B-Rep import, LOD bake, OBJ/STL IO, and `window.superframeAPI` | [playground/studio/](https://harperz9.github.io/playground/studio/) |
| [Flywheel](https://github.com/HarperZ9/flywheel) | `v2.5.0` | `FSL-1.1-MIT` | 34/34 packages wired with zero siloed modules, pure BuildLang native Three-Plate oracle CLI (`115/115` recall, `0` false accepts), WASM Unified Cockpit, and `engine-receipt/1` trails | [flywheel.html](https://harperz9.github.io/flywheel.html) |
| [RAW DX12](https://github.com/HarperZ9/raw) | `v7.8.1` | `MIT` | 45 native BuildLang rendering kernels with clean-room shader disjointness, Filmic tonemap monotonicity, and Kasten-Young airmass gates | [superframe.html](https://harperz9.github.io/superframe.html) |
| [CMMNS](https://github.com/HarperZ9/cmmns) | `v3.13.0` | `AGPL-3.0-only` | Cross-browser MV3 web provenance and offline ML-DSA-87 archive verifier (`1,809` passing tests) | [cmmns.html](https://harperz9.github.io/cmmns.html) |
| [Articulate](https://github.com/HarperZ9/articulate) | `v0.19.1` | `FSL-1.1-MIT` | Local deterministic prose linter and CI gate (`2,096` passing tests) | [tools.html](https://harperz9.github.io/tools.html) |

## Verified Local Models & Parity Benchmarks

- **JFC3P-14B-Oracle v5:** `66/84` Arm C (`78.57%`, `+21.43 pp` over Base 14B `48/84`), `15/15` long-context zero drift, `21/24` trap resistance, `6/6` A1..A6 pass ([live HF Space](https://huggingface.co/spaces/zaindanaharper/jfc3p-oracle-demo)).
- **JFC3P-7B-Oracle v1 & v4:** Lifted live `buildc` compile-test-repair from `16.67%` to `95.83%` (`+79.16 pp`, `p = 4e-6`), and `63/84` (`75.0%`) on the sealed 84-item holdout (`31` live tool calls, `15/15` longppl).
- **8 NVIDIA L4 Checkpoints (`1.85M` total params):** `Sovereign-SSA-v1` (`100.0%` multi-hop RULER recall vs `0.78%` baseline), `KleeneOracle-3V-v1` (`99.02%` epistemic accuracy, `0.0%` trap false accepts vs `63.58%` BCE), `Carve-DyLoMo` (`37.5%` FLOPs carved with higher single-cell Pearson `r` `0.8752` vs `0.8694`), `DyLoMo-LayerFlow-v1` (`14.91 dB` vs `13.41 dB` 32-step DDPM at `7.06x` speedup), `Impasto-KubelkaMunk-v1` (`+13.97 dB` PSNR vs RGB), `BuildStudio-PipeCoder-v1` (`100.0%` manifold validity, `4.57x` fewer tokens), `ArcTactician-MCTS-v1` (`98.5%` 400-match win rate), and `BuildCost-HilbNet-v1` (`2.68x` smaller, `3.0x` higher R2/KB).
- **HyperSym-SDM Pass 4 (N104):** `1.799 BPB` CPU-only (`0 MB` VRAM) beating an RTX 4090 `3.28M`-param Causal Transformer (`3.014 BPB`) on the same corpus.
- **Elder ENB (Skyrim SE):** `1,011,193` total downloads, `181,597` unique downloads, `2,423` endorsements ([Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/117327), verified 4 Dec 2026).

## Upstream Contributions
41 merged pull requests across 34 external repositories including DeepEval (`#2822`), AgentFence (`#253`, `#261`, `#262`), Pydantic AI (`#6205`), Datasette (`#2815`, `#2861`), grimp (`#303`-`#305`), and Free Law Project (`#820`).

**Verified:** 4 December 2026 against published GitHub releases (`buildlang v2.10.0`, `superframe v2.4.0`, `flywheel v2.5.0`, `raw v7.8.1`, `cmmns v3.13.0`), `engine-receipt/1` SHA-256 verification, and Nexus Mods live stats.
