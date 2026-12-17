[English](./README.md) | 简体中文

# 刘烨 (Ye Liu)

**软件工程本科生 · AI Agent 工具链、开发者 CLI 与底层工程实践**

- 使用 **TypeScript**、**Python**、**Node.js** 与 **C++** 开发本地优先的开发者工具、跨 Agent CLI、macOS 效率工具与桌面应用。
- 关注可验证的工程指标与边界处理：零外部依赖运行时、原子写入与损坏恢复、实测低资源占用、确定性数值验收门禁。
- 活跃开源贡献者，持续向 AI 工作流与开发者工具仓库（`ui-ux-pro-max-skill`、`career-ops`、`ppt-master`、`agy-fast`、`antigravity-plugin-context-mode`）提交贡献。
- 正在寻找 **软件研发 / AI 工程实习机会**。

---

## 核心公开项目

> 以下 6 个项目均为已公开、已置顶且可直接检视源码的仓库。

| 项目 | 技术栈 | 定位与核心工程亮点 |
| :--- | :--- | :--- |
| [**dsh-shell-bridge**](https://github.com/liuye0209/dsh-shell-bridge) (`v1.2.1`) | `JavaScript` `Node.js` `PowerShell` | 面向 Windows DSH + PowerShell 的执行前语法守卫插件：在官方 `tools/pre-execute` 钩子上识别 POSIX/Bash 写法冲突，按 `deny > ask > allow` 单调聚合给出拦截/询问/放行决策，带语法上下文防误报过滤与 24 项通过测试。 |
| [**swiftbar-ai-quota**](https://github.com/liuye0209/swiftbar-ai-quota) (`v1.2.0`) | `Python` `SwiftBar` `GitHub Actions` | 零依赖 macOS 状态栏配额与本地 Token 统计工具（支持 Antigravity、Gemini CLI、Codex CLI），模块化拆分并配备 CI、单元测试与本地隐私隔离机制。 |
| [**agent-compaction-preset**](https://github.com/liuye0209/agent-compaction-preset) | `JavaScript` `Node.js CLI` `CI` | 零运行时依赖 CLI，用统一策略配置 6 大编码 Agent（OpenCode、DSH、Codex CLI、Claude Code、Gemini CLI、Qwen Code）原生上下文压缩参数，显式区分 `full` / `partial` 能力并提供备份、校验与恢复机制。 |
| [**dsh-contextpilot**](https://github.com/liuye0209/dsh-contextpilot) (`v1.0.0`) | `JavaScript` `Node.js` `Local JSON` | 面向 DeepSeek Harness 的本地优先记忆、项目隔离检索与显式上下文预算优化插件；支持原子写入、损坏恢复、凭据过滤与原始压缩档案保留。 |
| [**soft-raster**](https://github.com/liuye0209/soft-raster) | `C++` `Software Graphics` | 纯标准 C++、零第三方库、零 OpenGL 的 6 关软光栅渲染器（Bresenham 线段、z-buffer + 纹理、切线空间法线贴图、Phong 高光、阴影贴图），每关内置确定性数值门禁与退出码验收。 |
| [**career-ops-cn-intern-preset**](https://github.com/liuye0209/career-ops-cn-intern-preset) | `AI Agent Workflow` `YAML` `Markdown` | 零侵入 4 文件用户层预设，将 `career-ops` 适配为中国大陆技术实习求职场景，包含实习评分重加权、防打杂红线、国内招聘渠道核验豁免与反 AI 味中文沟通规范。 |

---

## 代表性开源贡献

| 上游项目 | 已合并 PR | 解决的真实工程问题 |
| :--- | :--- | :--- |
| [**nextlevelbuilder/ui-ux-pro-max-skill**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (164k+ ★) | [#677](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/pull/677) | 修复 `--design-system` 模式静默忽略写文件参数（`--page` / `--output-dir` / `--force`）却以 0 退出的问题；现按 `--persist` / `--preview` 校验并补回归测试（`+177 / -0`）。 |
| [**nextlevelbuilder/ui-ux-pro-max-skill**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (164k+ ★) | [#676](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/pull/676) | 修复 CLI 平台检测在各平台未共同共享 `.agents` 时误推荐 `codex` 的问题；仅当全部已检测平台都属于共享 `.agents` 组时才推荐，并补单元测试（`+60 / -8`）。 |
| [**career-ops-hq/career-ops**](https://github.com/career-ops-hq/career-ops) (88k+ ★) | [#8822](https://github.com/career-ops-hq/career-ops/pull/8822) | 验证 `/search` 与 `/api/public/jobs` 均返回 HTTP 403 Cloudflare 质询后，按上游下线规范完整移除 `themuse` 数据源（`+88 / -907`）。 |
| [**hugohe3/ppt-master**](https://github.com/hugohe3/ppt-master) (84k+ ★) | [#363](https://github.com/hugohe3/ppt-master/pull/363) | 同步修复中英双语安装文档，澄清单目录 Skill 安装方式，避免用户误将整仓克隆进宿主 `skills/` 目录（`+90 / -10`）。 |
| [**INK-Q/agy-fast**](https://github.com/INK-Q/agy-fast) (5.6k+ ★) | [#134](https://github.com/INK-Q/agy-fast/pull/134) | 为 `agy-fast doctor` / `status` 增加 `rules/*.local.md` 本地覆盖规则只读诊断，暴露每轮 Prompt Token 开销、缺失 Frontmatter 与截断风险（`+539 / -0`）。 |
| [**INK-Q/agy-fast**](https://github.com/INK-Q/agy-fast) (5.6k+ ★) | [#86](https://github.com/INK-Q/agy-fast/pull/86) | 基于离线对话遥测数据优化 `rules/AGENTS.md` 切片与超时规范，减少 8.8 KB 截断重试与 `>60s` 提示缓存失效（`+2 / -2`）。 |
| [**Domush/antigravity-plugin-context-mode**](https://github.com/Domush/antigravity-plugin-context-mode) (220+ ★) | [#2](https://github.com/Domush/antigravity-plugin-context-mode/pull/2) | 为 `PreToolUse` Hook 实现零依赖 Fast-Path 快速放行与可配置源码白名单上限，保持 100% 向后兼容默认行为（`+998 / -317`）。 |

---

## 技术栈

| 领域 | 语言与工具 |
| :--- | :--- |
| **编程语言** | `TypeScript` · `JavaScript (Node.js)` · `Python` · `C++` |
| **系统与桌面** | `Tauri v2` · `macOS CLI / SwiftBar` · `零依赖运行时` · `软光栅图形学` |
| **AI Agent 与工具链** | `MCP 生态` · `CLI 上下文治理` · `Hook 与诊断工具` |
| **工程实践** | `Git` · `GitHub Actions CI` · `Vitest` · `单元与回归测试` |

---

<sub>GitHub：[@liuye0209](https://github.com/liuye0209) · 欢迎技术交流、开源协作与软件研发 / AI 工程实习机会。</sub>
