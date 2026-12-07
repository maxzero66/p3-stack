# p3-stack 跟上游 pstack 同步：实施 spec（aa9d1df）

- 上游：https://github.com/cursor/plugins
- 上一 pin：`9e278fe`（2026-11-24，0.15.48）
- 本轮目标：`aa9d1df`（上游 2026-12-03 18:00 −0800，即 2026-12-04 10:00 UTC+8，0.15.51）
- 授权：max 2026-12-07 同意同步

## 0. 结论摘要

上游本轮 3 个提交动过 `pstack/`，102 个文件、+14722/−106。最大的是 `/statechart` 新增 Lean 4 证明编译，其余是新技能 `/no-prose`、statechart 文案瘦身、eval playbook 强化。三块已全部落地，`pin` 前进到 `aa9d1df`。

`scripts/parity-check.sh` 全绿（PASS 7、ALLOW 6、FAIL 0、STALE 0）。`scripts/upstream-diff.sh` 报 0 个单元、0 个 warning。statechart 脚本测试 491 项：403 pass、0 fail、88 skipped（未设 `TLA2TOOLS` 与 Lean 工具链）。

另外补了两处台账问题：`aa2db21` 给 59 个技能加了 `agents/openai.yaml`（Codex 隐式调用策略），P2 因此报 59 个「extra in p3」；本轮在白名单登记 `skills/*/agents/openai.yaml`，并把 58 行「对齐到」从 `9e278fe` 推到 `aa9d1df`。

## 1. 上游范围

| 提交 | 日期 | 内容 | 处理 |
|---|---|---|---|
| `4d5593e` | 11-28 | `/statechart` 新增 Lean 4 证明编译：`scripts/lean/**`（Extract.lean + IR + 11 passes + 3 后端 + 测试语料），SKILL.md 与 render.md 扩写 | 跟进，`scripts/**` 整目录搬 |
| `eb55343` | 11-30 | statechart SKILL.md 与 render.md 文案瘦身，语义不变 | 跟进，作为新 SKILL.md 的底稿 |
| `aa9d1df` | 12-03 | 新技能 `/no-prose`；eval playbook 加预注册、对照臂、负控制、ablation、确定性检查优先、交换顺序盲评、verbosity 偏差、重复试验、transcript 合规与污染审计；p3-help、recipes、README 同步 | 跟进 |

## 2. 与上游差异的成因

本轮差异仍然只有三类。

**运行时原语。** eval playbook 里上游的 `agent-transcripts/`、`~/.cursor/projects/*/` 与 `claude-opus-5-5-medium-fast` 换成 `t3_thread_read`/`t3_thread_search` 与 `target.options` + `delegate_task`。statechart 的 SVG 展示补了 Markdown 图片语法与 `html_preview`/`html_render` 两条 T3 路径。

**发行方式。** 不变。本轮没有新增安装逻辑。

**上游机制。** `/no-prose` 的 Scope 清单列的是 `.cursor/rules/**`、`.cursor/skills/**`，p3 改成 `skills/**`；它引用的 `poteto-mode/playbooks/eval.md` 指向 `p3-mode`。其余正文逐字保留。

默认模型与角色预算仍按 2026-11-16 既定策略跳过；上游本轮未改默认模型，这一条只是沿用。

## 3. 本轮落地

| 上游路径 | p3 路径 | 做法 |
|---|---|---|
| `skills/statechart/scripts/**` | 同路径 | 整目录按 `aa9d1df` 替换，新增 `lean/` 24 个源文件与 8 个测试、7 组 Lean 语料 |
| `skills/statechart/SKILL.md` | 同路径 | 以 `aa9d1df` 为底，补 `<skill dir>` 自解析、离线 `TLA2TOOLS`/`JAVA` 出路、Mermaid 不渲染时的 SVG 回退 |
| `skills/statechart/references/render.md` | 同路径 | 以 `aa9d1df` 为底，补一条 SVG 展示方式（Markdown 图片语法或 `html_preview` + `html_render`） |
| `skills/no-prose/SKILL.md` | 同路径 | 新技能；Scope 路径改 `skills/**`，eval 链接指向 `p3-mode`；同步加 `agents/openai.yaml` |
| `skills/poteto-mode/playbooks/eval.md` | `skills/p3-mode/playbooks/eval.md` | 跟进预注册、对照臂、ablation、顺序交换盲评等新内容；保留 T3 的 `delegate_task` 与 `t3_thread_read` 写法 |
| `skills/poteto-help/SKILL.md` | `skills/p3-help/SKILL.md` | 技能表加 `/no-prose`，Close calls 加 `/correct` 与 `/no-prose` 的分界 |
| `skills/poteto-help/references/recipes.md` | `skills/p3-help/references/recipes.md` | 补 `/reframe` 与 `/no-prose` 两条配方 |
| `README.md` | `README.md` | 同步版本号到 `aa9d1df`，技能表加 `no-prose` |

## 4. 有意不同步

| 上游改动 | 处理 | 理由 |
|---|---|---|
| 默认模型与角色表 | 跳过 | 既定策略；p3 角色由 setup-p3 按 `orchestrator_capabilities` 生成 |
| `third_party/**` 的 MCP 插件新增（约 60 个提交） | 忽略 | 不在 `pstack/` 子树内，p3 不跟 |

## 5. 验收

| 判据 | 命令 | 结果 |
|---|---|---|
| 上游覆盖与双向对应 | `scripts/parity-check.sh` | PASS 7、ALLOW 6、FAIL 0、STALE 0 |
| 未同步单元清单 | `scripts/upstream-diff.sh` | 0 个单元，0 个 warning |
| statechart 脚本 | `npm test`（`skills/statechart/scripts`） | 491 tests：403 pass、0 fail、88 skipped（未设 `TLA2TOOLS` 与 Lean 工具链） |
| 逐字一致性 | parity-check P9 | 524 个文件与 `aa9d1df` 逐字相同，pin-version 0.15.51 |

Lean 路径的端到端运行未验证：本机没有 Lean `v4.34.1` 工具链，`lean-live.test.ts` 因此跳过。上游测试语料覆盖 Extract/passes/后端，但真实 `.lean` 项目的 `lake setup-file` 行为未在本机跑过。

跑 `npm test` 前先在 `skills/statechart/scripts` 执行 `npm install --no-package-lock`，跑完把 `node_modules` 移出仓库。`scripts/**` 是逐字目录，parity-check 的 P6/P9 不跳过 `node_modules`，会把依赖文件当成缺上游对应物的逐字文件。
