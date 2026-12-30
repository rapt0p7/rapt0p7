<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://mark.sylphx.com/api/v1/mark/hero.svg?type=aurora&color=0:0D1117%2C55:112634%2C100:134E4A&height=200&width=900&layout=left&animation=ambient&text=Igor%20Zabrodin&desc=Senior%20JS%2FTS%20Game%20Developer%20%C2%B7%20WebGL%20%2F%20PixiJS" />
  <source media="(prefers-color-scheme: light)" srcset="https://mark.sylphx.com/api/v1/mark/hero.svg?type=waving&theme=paper&height=200&width=900&layout=left&animation=ambient&text=Igor%20Zabrodin&desc=Senior%20JS%2FTS%20Game%20Developer%20%C2%B7%20WebGL%20%2F%20PixiJS" />
  <img src="https://mark.sylphx.com/api/v1/mark/hero.svg?type=aurora&color=0:0D1117%2C55:112634%2C100:134E4A&height=200&width=900&layout=left&animation=ambient&text=Igor%20Zabrodin&desc=Senior%20JS%2FTS%20Game%20Developer%20%C2%B7%20WebGL%20%2F%20PixiJS" width="100%" alt="Igor Zabrodin — Senior JS/TS Game Developer" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/igor-zabrodin/"><img src="https://img.shields.io/badge/LinkedIn-igor--zabrodin-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://t.me/I_Zabrodin"><img src="https://img.shields.io/badge/Telegram-@I__Zabrodin-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="mailto:rapt0p7@gmail.com"><img src="https://img.shields.io/badge/Email-rapt0p7%40gmail.com-0F766E?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://hub.xerj.org/contributors/rapt0p7"><img src="https://hub.xerj.org/contributors/rapt0p7/badge.svg" alt="XERJ Corpus Hub contributor" /></a>
  <img src="https://komarev.com/ghpvc/?username=rapt0p7&style=flat-square&color=0f766e&label=Profile+views" alt="Profile views" />
</p>

<p align="center">
  <a href="https://lounge.ai/@rapt0p7"><img src="https://lounge.ai/api/badge/rapt0p7" alt="Igor Zabrodin on AI Lounge" height="28"></a>
</p>

Senior JS/TS Game Developer in Belgrade, Serbia, open to remote B2B contracts.

Leading game development at [Altente](https://altente.com/) since 2021: built a decoupled, component-based HTML5 game framework from zero that shipped **40+ commercial titles**, cut average release cycles to **6 weeks**, and ran **five years of production releases with zero critical frontend incidents**. Outside commercial client work, building **SceneGrid**, a two-part game audio middleware stack for WebGL and browser games.

## Selected work

### [SceneGrid Console](https://github.com/rapt0p7/scenegrid-console)

<p>
  <a href="https://www.npmjs.com/package/@scene-grid/engine"><img src="https://img.shields.io/npm/v/@scene-grid/engine?style=flat-square&label=npm&color=0f766e&labelColor=1f2328" alt="npm" /></a>
  <a href="https://github.com/rapt0p7/scenegrid-console"><img src="https://img.shields.io/github/stars/rapt0p7/scenegrid-console?style=flat-square&label=stars&color=0f766e&labelColor=1f2328" alt="stars" /></a>
  <a href="https://github.com/rapt0p7/scenegrid-console/actions/workflows/ci.yml"><img src="https://github.com/rapt0p7/scenegrid-console/actions/workflows/ci.yml/badge.svg" alt="CI Checks" /></a>
</p>

Data-driven Web Audio middleware and runtime observability platform in a TypeScript 6.0 monorepo (`@scene-grid/engine`, `debugger`, `inspector`, `cli`, `mcp-server`, `shared`).

Pools voices and telemetry into pre-allocated flat arrays with `O(1)` free-list and swap-and-pop cleanup to avoid garbage collection pauses at 60/120 FPS. Provides deterministic voice culling with anti-flutter hysteresis, Total Recall VCA snapshots, `AudioWorklet` lookahead sidechain ducking, an FSM music conductor with beat-quantized smart loops, AOT static graph validation, a live DevTools signal graph inspector, and an MCP telemetry server, verified with Vitest, Stryker mutation testing, and dependency-boundary lint rules.

### [SceneGrid Studio](https://github.com/rapt0p7/scenegrid-studio)

<p>
  <a href="https://github.com/rapt0p7/scenegrid-studio/releases"><img src="https://img.shields.io/github/v/release/rapt0p7/scenegrid-studio?style=flat-square&label=release&color=0f766e&labelColor=1f2328" alt="release" /></a>
  <a href="https://github.com/rapt0p7/scenegrid-studio"><img src="https://img.shields.io/github/stars/rapt0p7/scenegrid-studio?style=flat-square&label=stars&color=0f766e&labelColor=1f2328" alt="stars" /></a>
  <a href="https://github.com/rapt0p7/scenegrid-studio/actions/workflows/ci.yml"><img src="https://github.com/rapt0p7/scenegrid-studio/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
</p>

Native desktop audio authoring workstation and stdio MCP server for SceneGrid Console (`0.4.0`), built with Rust and Slint across `studio-core`, `studio-desktop`, and `studio-mcp`.

Covers all 9 authoring domains (buses with filters and sidechain; 6 sound kinds including `SmartLoop`, `Layered`, `Switch`, and `Scatterer`; banks; snapshots; 16 event actions; RTPC curves; Music FSM; WAV assets; export) with a Visual Mixer Console, HiDPI RTPC Curve Editor, SmartLoop Region Timeline, Music FSM Node Graph, and local `cpal` auditioning. Shared pure-Rust `studio-core` runs 116 preflight diagnostics, atomic Safe Rename, 62/62 Undo/Redo coverage, deterministic JSON/TS exports, and a 60-tool `studio-mcp` server for byte-identical GUI and AI-agent output, shipping prebuilt binaries for Windows, Linux, and macOS.

## Activity

<img src="nagare/nagare.svg" width="100%" alt="Yearly GitHub activity river generated by nagare" />

## Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Crust%2Creact%2Credux%2Cnodejs%2Cvite%2Cvitest%2Cgit%2Cgithubactions%2Cvscode%2Clinux&theme=dark&perline=12" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Crust%2Creact%2Credux%2Cnodejs%2Cvite%2Cvitest%2Cgit%2Cgithubactions%2Cvscode%2Clinux&theme=light&perline=12" />
    <img src="https://skillicons.dev/icons?i=ts%2Cjs%2Crust%2Creact%2Credux%2Cnodejs%2Cvite%2Cvitest%2Cgit%2Cgithubactions%2Cvscode%2Clinux&theme=dark&perline=12" alt="Core languages and tools" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PixiJS-E72264?style=flat-square&logoColor=white" alt="PixiJS" />
  <img src="https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white" alt="WebGL" />
  <img src="https://img.shields.io/badge/Web_Audio_API-0F766E?style=flat-square&logoColor=white" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/Slint-2379F4?style=flat-square&logoColor=white" alt="Slint" />
  <img src="https://img.shields.io/badge/XState-2C3E50?style=flat-square&logo=xstate&logoColor=white" alt="XState" />
  <img src="https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=white" alt="GSAP" />
  <img src="https://img.shields.io/badge/Spine_2D-334155?style=flat-square&logoColor=white" alt="Spine 2D" />
  <img src="https://img.shields.io/badge/Stryker-EF4444?style=flat-square&logo=stryker&logoColor=white" alt="Stryker" />
  <img src="https://img.shields.io/badge/MCP-1F2328?style=flat-square&logoColor=white" alt="Model Context Protocol" />
</p>

## GitHub stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=rapt0p7&layout=compact&langs_count=6&bg_color=0d1117&border_color=30363d&title_color=e6edf3&text_color=8b949e&icon_color=2dd4bf" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=rapt0p7&layout=compact&langs_count=6&bg_color=ffffff&border_color=d0d7de&title_color=1f2328&text_color=57606a&icon_color=0f766e" />
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=rapt0p7&layout=compact&langs_count=6&bg_color=0d1117&border_color=30363d&title_color=e6edf3&text_color=8b949e&icon_color=2dd4bf" height="175" alt="Most used languages" />
  </picture>
</p>

## Connect & support

- **Profile & contact:** [LinkedIn](https://www.linkedin.com/in/igor-zabrodin/) · [Telegram](https://t.me/I_Zabrodin) · [rapt0p7@gmail.com](mailto:rapt0p7@gmail.com) · [AI Lounge](https://lounge.ai/@rapt0p7) · [XERJ Corpus Hub](https://hub.xerj.org/contributors/rapt0p7)
- **Sponsor:** [GitHub Sponsors](https://github.com/sponsors/rapt0p7) · [Buy Me a Coffee](https://buymeacoffee.com/rapt0p7) · [Patreon](https://patreon.com/rapt0p7)
