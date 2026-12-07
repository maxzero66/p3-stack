# Upstream tracking

upstream: https://github.com/cursor/plugins
subtree: pstack/
pin: aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb
pin-date: 2026-12-03
pin-version: 0.15.51
synced-on: 2026-12-07
sync-target: aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb
sync-spec: docs/sync-spec-aa9d1df.md

`pin` 取「上游 main 上最后一个动过 subtree 的 commit」，不取仓库 HEAD。同步进行中 `pin` 取各行「对齐到」的最小值，全部对齐后才前进到 `sync-target`。本轮已于 2026-12-07 对齐到 `aa9d1df`（0.15.51）：`/statechart` 新增 Lean 4 证明编译（`scripts/lean/**` 整目录按上游搬，SKILL.md 与 render.md 补 T3 展示方式），新增 `/no-prose` 技能并改 `.cursor` 路径为 `skills/**`，p3-mode 的 eval playbook 跟进预注册、对照臂、ablation 与顺序交换盲评，p3-help 与 README 同步。默认模型与角色预算按既定策略跳过。
`scripts/upstream-diff.sh` 与 `scripts/parity-check.sh` 只读本文件：头部 `key: value` 加下面四张表（前三张是 spec §5.1 的固定表，第四张是 parity-check 的可选扩展）。状态取值：`ported`（已落地）、`pending`（已决定移植、未落地）、`gap`（有意缺口）、`p3-only`（p3 独有）。

## 映射

| 上游 | p3 | 对齐到 | 状态 | 备注 |
|---|---|---|---|---|
| skills/architect | skills/architect | aa9d1df | ported | 架构探索交给 arena，删 3 个 references |
| skills/arena | skills/arena | aa9d1df | ported | 只改默认模型，按策略跳过 |
| skills/automate-me | skills/automate-me | aa9d1df | ported | 只删 speed 措辞，p3 本无 |
| skills/benchmark-checklist | skills/benchmark-checklist | aa9d1df | ported | 只删 Opening a PR 引用；p3 保留该 playbook |
| skills/blast-radius | skills/blast-radius | aa9d1df | ported |  |
| skills/bro | skills/bro | aa9d1df | ported |  |
| skills/correct | skills/correct | aa9d1df | ported |  |
| skills/create-formal-verification-skill | skills/create-formal-verification-skill | aa9d1df | ported | 新技能 |
| skills/create-verification-skill | skills/create-verification-skill | aa9d1df | ported |  |
| skills/figure-it-out | skills/figure-it-out | aa9d1df | ported | 只删 speed 措辞，p3 本无 |
| skills/how | skills/how | aa9d1df | ported |  |
| skills/in-your-own-words | skills/in-your-own-words | aa9d1df | ported | 新技能 |
| skills/interrogate | skills/interrogate | aa9d1df | ported |  |
| skills/ketchup | skills/ketchup | aa9d1df | ported | 新技能 |
| skills/ketchup-video | skills/ketchup-video | aa9d1df | ported | 新技能 |
| skills/maintain-formal-verification-skill | skills/maintain-formal-verification-skill | aa9d1df | ported | 新技能 |
| skills/maintain-verification-skill | skills/maintain-verification-skill | aa9d1df | ported |  |
| skills/make-bot-ui | skills/make-bot-ui | aa9d1df | ported |  |
| skills/no-comments | skills/no-comments | aa9d1df | ported | 只删 speed 措辞，p3 本无 |
| skills/no-prose | skills/no-prose | aa9d1df | ported | 新技能；Scope 路径清单改 T3（`skills/**`），eval 链接指向 p3-mode |
| skills/poteto-help | skills/p3-help | aa9d1df | ported | 改名；保留 Orchestrate close call，因为 p3 保留该 playbook；补 `/no-prose` 与 `/reframe` |
| skills/poteto-mode | skills/p3-mode | aa9d1df | ported | 改名；T3 改写，orchestrate 与 worker.md 的处理见有意缺口；eval playbook 跟进预注册与盲评 |
| skills/principle-attack-the-premise | skills/principle-attack-the-premise | aa9d1df | ported |  |
| skills/principle-boundary-discipline | skills/principle-boundary-discipline | aa9d1df | ported |  |
| skills/principle-build-the-lever | skills/principle-build-the-lever | aa9d1df | ported |  |
| skills/principle-encode-lessons-in-structure | skills/principle-encode-lessons-in-structure | aa9d1df | ported |  |
| skills/principle-exhaust-the-design-space | skills/principle-exhaust-the-design-space | aa9d1df | ported |  |
| skills/principle-experience-first | skills/principle-experience-first | aa9d1df | ported |  |
| skills/principle-explain-the-number | skills/principle-explain-the-number | aa9d1df | ported |  |
| skills/principle-fix-root-causes | skills/principle-fix-root-causes | aa9d1df | ported |  |
| skills/principle-foundational-thinking | skills/principle-foundational-thinking | aa9d1df | ported |  |
| skills/principle-guard-the-context-window | skills/principle-guard-the-context-window | aa9d1df | ported | description 保留 delegated tasks 用词 |
| skills/principle-laziness-protocol | skills/principle-laziness-protocol | aa9d1df | ported |  |
| skills/principle-make-operations-idempotent | skills/principle-make-operations-idempotent | aa9d1df | ported |  |
| skills/principle-migrate-callers-then-delete-legacy-apis | skills/principle-migrate-callers-then-delete-legacy-apis | aa9d1df | ported |  |
| skills/principle-minimize-reader-load | skills/principle-minimize-reader-load | aa9d1df | ported |  |
| skills/principle-model-the-domain | skills/principle-model-the-domain | aa9d1df | ported |  |
| skills/principle-never-block-on-the-human | skills/principle-never-block-on-the-human | aa9d1df | ported |  |
| skills/principle-outcome-oriented-execution | skills/principle-outcome-oriented-execution | aa9d1df | ported |  |
| skills/principle-prove-it-works | skills/principle-prove-it-works | aa9d1df | ported |  |
| skills/principle-redesign-from-first-principles | skills/principle-redesign-from-first-principles | aa9d1df | ported |  |
| skills/principle-separate-before-serializing-shared-state | skills/principle-separate-before-serializing-shared-state | aa9d1df | ported |  |
| skills/principle-sequence-verifiable-units | skills/principle-sequence-verifiable-units | aa9d1df | ported |  |
| skills/principle-subtract-before-you-add | skills/principle-subtract-before-you-add | aa9d1df | ported |  |
| skills/principle-test-behavior-not-implementation | skills/principle-test-behavior-not-implementation | aa9d1df | ported |  |
| skills/principle-type-system-discipline | skills/principle-type-system-discipline | aa9d1df | ported |  |
| skills/recall | skills/recall | aa9d1df | ported | 只删 speed 措辞，p3 本无 |
| skills/reframe | skills/reframe | aa9d1df | ported | 新技能 |
| skills/reflect | skills/reflect | aa9d1df | ported | 单文件、无子 agent；改读 t3_thread_read |
| skills/setup-pstack | skills/setup-p3 | aa9d1df | ported | 改名；角色退役跟进，默认模型与预算档位按策略跳过 |
| skills/sharpen | skills/sharpen | aa9d1df | ported | 新技能 |
| skills/show-me-your-work | skills/show-me-your-work | aa9d1df | ported | 改成 another vendor，p3 的 family 语义已等价 |
| skills/statechart | skills/statechart | aa9d1df | ported | Lean 4 证明编译；`scripts/**` 整目录搬，SKILL.md 补 `<skill dir>`、离线 TLA2TOOLS 与 Mermaid 回退 |
| skills/swarm | skills/swarm | aa9d1df | ported | 只删 speed 措辞，p3 本无 |
| skills/tdd | skills/tdd | aa9d1df | ported |  |
| skills/teach | skills/teach | aa9d1df | ported |  |
| skills/technical-writing | skills/technical-writing | aa9d1df | ported |  |
| skills/typescript-best-practices | skills/typescript-best-practices | aa9d1df | ported | 保留 p3 去掉的 paths: frontmatter 字段 |
| skills/unslop | skills/unslop | aa9d1df | ported |  |
| skills/why | skills/why | aa9d1df | ported |  |
| agents/poteto-agent.md | agents/p3-agent.md | aa9d1df | ported | 改名；只加 model 行，按默认模型策略跳过 |
| agents/comment-sicko.md | agents/comment-sicko.md | aa9d1df | ported | |
| README.md | README.md | aa9d1df | ported | p3 README 已重写，只摘技能表语义 |

## 有意缺口与忽略路径

| 上游路径（支持 glob） | 处理 | 理由 |
|---|---|---|
| .cursor-plugin/** | ignore | Cursor 清单，p3 靠 install.sh 软链 |
| plugin.json | ignore | Agent Plugins 根清单，p3 无插件清单 |
| docs/harness/** | ignore | Claude Code 适配说明，p3 面向 T3 Code |
| docs/guide/** | ignore | D5=A：本轮不带指南 |
| automations/** | ignore | 作者个人自动化，p3 从未带 |
| skills/poteto-mode/scripts/watch-pr/** | ignore | 由 watch_pull_request 取代 |
| skills/poteto-mode/scripts/orch/** | ignore | 上游已删除，p3 从未带 |
| skills/poteto-mode/scripts/worktree-audit.sh | ignore | 由 git worktree list --porcelain 与 gh 取代 |
| skills/poteto-mode/playbooks/orchestrate.md | note | 上游 9e278fe 删除；p3 保留为 p3 专属，因为台账与心跳把 T3 的 delegate/watch/schedule 组合成跨天程序 |
| skills/poteto-mode/playbooks/**（仅 Origin forge 分支） | note | 上游 playbook 里的 Origin forge 分支已删，p3 只保留 gh；这是正文缺口，不是文件缺口，不进忽略表 |
| pstack/**（默认模型内容） | note | 2026-11-16 max 定：不跟随上游默认模型换代（fable / opus / gemini），p3 角色模型由 setup-p3 按 orchestrator_capabilities 生成；其家族/vendor 语义、预算按步移动、defaults 标记一并跳过。见 docs/sync-spec-bf0c7cd.md §2.2 |

`install.sh` 是 p3 独有的安装方式：用户级多目标，把 `skills/*` 软链进 `~/.agents/skills` 与各 Claude 配置家目录的 `skills/`，同名外来条目跳过、不覆盖（`--replace <name>` 显式接管）。上游靠 `/add-plugin` 与 `.cursor-plugin/` 清单安装，没有对应脚本，所以不进映射表。

## 白名单

| 判据 | 路径 | 理由 |
|---|---|---|
| P2 | skills/*/agents/openai.yaml | Codex 隐式调用策略，p3 独有（2026-12-05 全量补齐） |
| P4 schedule | skills/p3-mode/playbooks/visual-parity.md | p3 改成事件唤醒，不再用定时 |
| P2 | skills/p3-mode/playbooks/orchestrate.md | 上游 9e278fe 已删除，p3 保留为 p3 专属 |
| P2 | skills/p3-mode/worker.md | 上游 9e278fe 新增；规则并入 agents/p3-agent.md，p3 不单独建文件 |
| P4 preview | skills/p3-help/SKILL.md | p3-help 没有 control-ui/cli 对应句；B3 改写时复核 |
| P5 | agents/p3-agent.md | T3 改写最深，B3 重写首段 |
| P5 | skills/make-bot-ui/SKILL.md | T3 改写最深（preview_*/device_* 取代 control-ui） |
| P5 | skills/p3-mode/playbooks/babysit.md | T3 改写最深（watch_pull_request 事件唤醒） |
| P5 | skills/p3-mode/playbooks/worktree-cleanup.md | T3 改写最深（git worktree/gh/t3_thread_search 取代审计脚本） |
| P5 | skills/setup-p3/SKILL.md | T3 改写最深（角色表与 providerInstanceId 写法） |
| P5 | skills/p3-mode/playbooks/opening-a-pr.md | T3 改写最深（link_pull_request 只登记、delegated children 不 watch） |
| P6 | skills/setup-p3/SKILL.md | T3 侧有意加 disable-model-invocation |
| P8 | agents/p3-agent.md | 基线已超出 |
| P8 | skills/figure-it-out/SKILL.md | 基线已超出 |
| P8 | skills/p3-mode/playbooks/pause-safely.md | 基线已超出 |
| P8 | skills/show-me-your-work/SKILL.md | 基线已超出 |
| P8 | skills/ketchup-video/SKILL.md | D3=B：HTML 页 + preview_recording 录制步骤需写明 |
| P8 | skills/p3-mode/playbooks/worktree-cleanup.md | +2 行：git worktree/gh/t3_thread_search 取代审计脚本 |
| P8 | skills/statechart/SKILL.md | +1 行：`<skill dir>` 自解析；同一行补上原生 Windows 运行方式 |
| P8 | skills/statechart/references/render.md | +1 行：T3 下用图片语法或 html_render 展示 SVG |
| P8 | skills/p3-mode/SKILL.md | T3 改写最深（Subagents 的角色与 option 解析规则） |
| P8 | skills/p3-mode/playbooks/babysit.md | T3 改写最深（watch_pull_request 事件唤醒） |
| P8 | skills/p3-mode/playbooks/opening-a-pr.md | T3 改写最深（link_pull_request 与 worker 不 watch） |

## 逐字搬运

| 路径（p3 侧，支持 glob） | 理由 |
|---|---|
| skills/principle-attack-the-premise/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-encode-lessons-in-structure/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-exhaust-the-design-space/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-explain-the-number/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-fix-root-causes/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-laziness-protocol/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-make-operations-idempotent/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-minimize-reader-load/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-model-the-domain/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-never-block-on-the-human/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-redesign-from-first-principles/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-subtract-before-you-add/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-test-behavior-not-implementation/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-type-system-discipline/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/correct/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/technical-writing/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/unslop/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/typescript-best-practices/references/patterns.md | B1 三方合并后与上游逐字相同 |
| skills/principle-build-the-lever/SKILL.md | B1 三方合并后与上游逐字相同 |
| skills/principle-boundary-discipline/SKILL.md | 与上游 9e278fe 逐字相同 |
| skills/principle-foundational-thinking/SKILL.md | 与上游 9e278fe 逐字相同 |
| skills/principle-prove-it-works/SKILL.md | 与上游 9e278fe 逐字相同 |
| skills/principle-separate-before-serializing-shared-state/SKILL.md | 与上游 9e278fe 逐字相同 |
| skills/principle-sequence-verifiable-units/SKILL.md | 与上游 9e278fe 逐字相同 |
| skills/in-your-own-words/SKILL.md | 新技能，与上游逐字相同 |
| skills/reframe/SKILL.md | 新技能，与上游 9e278fe 逐字相同 |
| skills/sharpen/SKILL.md | 新技能，与上游逐字相同 |
| skills/statechart/scripts/** | D6=A：整目录原样搬 |
