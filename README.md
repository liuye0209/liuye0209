English | [简体中文](./README.zh-CN.md)

# Ye Liu (刘烨)

**Software Engineering Undergrad · AI Agent Tooling, Developer CLIs & Systems Fundamentals**

- Builds local-first developer tools, cross-agent CLIs, macOS utilities, and desktop apps in **TypeScript**, **Python**, **Node.js**, and **C++**.
- Prioritizes verifiable engineering tradeoffs: zero-dependency runtimes, atomic state recovery, measured idle footprint, and deterministic test gates.
- Active open-source contributor to AI tooling and workflow repositories (`ui-ux-pro-max-skill`, `career-ops`, `ppt-master`, `agy-fast`, `antigravity-plugin-context-mode`).
- Open to **Software Engineering / AI Engineering Internships**.

---

## Featured Projects

> All six repositories below are public, pinned, and directly verifiable.

| Project | Stack | Engineering Focus & Highlights |
| :--- | :--- | :--- |
| [**dsh-shell-bridge**](https://github.com/liuye0209/dsh-shell-bridge) (`v1.2.1`) | `JavaScript` `Node.js` `PowerShell` | Pre-execute PowerShell syntax guard plugin for DeepSeek Harness (DSH) on Windows: detects POSIX/Bash conflicts on the official `tools/pre-execute` hook and returns monotonic `deny > ask > allow` decisions, with context-aware false-positive filtering and 24 passing tests. |
| [**swiftbar-ai-quota**](https://github.com/liuye0209/swiftbar-ai-quota) (`v1.2.0`) | `Python` `SwiftBar` `GitHub Actions` | Zero-dependency macOS menu bar monitor for Antigravity, Gemini CLI, and Codex CLI quotas plus local day/month/year token telemetry; modular codebase with CI, unit tests, and strict local-first privacy boundaries. |
| [**agent-compaction-preset**](https://github.com/liuye0209/agent-compaction-preset) | `JavaScript` `Node.js CLI` `CI` | Zero-runtime-dependency CLI that writes native context-compaction policies across 6 coding agents (OpenCode, DSH, Codex CLI, Claude Code, Gemini CLI, Qwen Code) with explicit `full` vs `partial` contracts and backup/verify/restore safety. |
| [**dsh-contextpilot**](https://github.com/liuye0209/dsh-contextpilot) (`v1.0.0`) | `JavaScript` `Node.js` `Local JSON` | Local-first memory, project-scoped retrieval, and explicit context-budget optimization plugin for DeepSeek Harness; supports atomic writes, corruption recovery, credential filtering, and archived source preservation. |
| [**soft-raster**](https://github.com/liuye0209/soft-raster) | `C++` `Software Graphics` | Pure standard C++ software rasterizer with zero external libraries and zero OpenGL, structured across 6 stages (Bresenham lines, z-buffer + UV texturing, tangent-space normal mapping, Phong specular, shadow mapping) with deterministic numerical acceptance gates. |
| [**career-ops-cn-intern-preset**](https://github.com/liuye0209/career-ops-cn-intern-preset) | `AI Agent Workflow` `YAML` `Markdown` | Zero-intrusion 4-file user-layer preset adapting `career-ops` for China tech internships—re-weighted intern scoring, anti-grunt-work redlines, domestic ATS/JD exemptions, and concise zh-CN outreach rules. |

---

## Selected Open-Source Contributions

| Upstream Repository | Merged PR | Engineering Problem Solved |
| :--- | :--- | :--- |
| [**nextlevelbuilder/ui-ux-pro-max-skill**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (164k+ ★) | [#677](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/pull/677) | Fixed `--design-system` mode silently ignoring file-write flags (`--page` / `--output-dir` / `--force`) and exiting 0; now validates them against `--persist` / `--preview` with regression tests (`+177 / -0`). |
| [**nextlevelbuilder/ui-ux-pro-max-skill**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (164k+ ★) | [#676](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/pull/676) | Fixed CLI platform detection wrongly suggesting `codex` when detected platforms do not all share `.agents`; only suggests it when every detected platform belongs to the shared-`.agents` group, with unit tests (`+60 / -8`). |
| [**career-ops-hq/career-ops**](https://github.com/career-ops-hq/career-ops) (88k+ ★) | [#8822](https://github.com/career-ops-hq/career-ops/pull/8822) | Retired the `themuse` job provider following upstream's deprecation pattern after verifying HTTP 403 Cloudflare managed challenges on `/search` and `/api/public/jobs` (`+88 / -907`). |
| [**hugohe3/ppt-master**](https://github.com/hugohe3/ppt-master) (84k+ ★) | [#363](https://github.com/hugohe3/ppt-master/pull/363) | Clarified single-directory skill setup across paired EN/ZH installation docs to prevent users from cloning the entire repository into host `skills/` directories (`+90 / -10`). |
| [**INK-Q/agy-fast**](https://github.com/INK-Q/agy-fast) (5.6k+ ★) | [#134](https://github.com/INK-Q/agy-fast/pull/134) | Implemented read-only `agy-fast doctor` / `status` diagnostics for local `rules/*.local.md` overrides, surfacing per-turn token overhead, missing frontmatter, and truncation risks (`+539 / -0`). |
| [**INK-Q/agy-fast**](https://github.com/INK-Q/agy-fast) (5.6k+ ★) | [#86](https://github.com/INK-Q/agy-fast/pull/86) | Refined `rules/AGENTS.md` slicing and timeout hygiene based on offline transcript telemetry to cut 8.8 KB truncation retries and `>60s` prompt-cache expirations (`+2 / -2`). |
| [**Domush/antigravity-plugin-context-mode**](https://github.com/Domush/antigravity-plugin-context-mode) (220+ ★) | [#2](https://github.com/Domush/antigravity-plugin-context-mode/pull/2) | Added a zero-dependency `PreToolUse` hook fast-path bypass and opt-in bounded source-file allowlist with 100% backward-compatible defaults (`+998 / -317`). |

---

## Technical Stack

| Area | Tools & Languages |
| :--- | :--- |
| **Languages** | `TypeScript` · `JavaScript (Node.js)` · `Python` · `C++` |
| **Systems & Desktop** | `Tauri v2` · `macOS CLI / SwiftBar` · `Zero-Dependency Runtimes` · `Software Rasterization` |
| **AI Agent & Workflow** | `MCP Ecosystem` · `CLI Context Management` · `Hook & Diagnostic Tooling` |
| **Engineering Practices** | `Git` · `GitHub Actions CI` · `Vitest` · `Unit & Regression Testing` |

---

<sub>GitHub: [@liuye0209](https://github.com/liuye0209) · Open to technical collaboration and Software / AI Engineering internships.</sub>
