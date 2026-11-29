---
name: release-config
description: "仅配置变更工作流：经 route 确认纯配置差异后执行 Schema 校验与 prepare --workflow config（裁剪代码类门禁），按 workflowDecision 记录发布路径（公开字节未变则无发布路径；变化或不可判定走 approve → publish → verify）"
---

> **Antigravity 安装入口解析协议（适用于 Antigravity `AGY` 与 DeepSeek Harness `DSH` 等独立技能目录宿主）**：在调用 CLI 前，Agent 必须从宿主当前已加载技能的元数据中取得本 `SKILL.md` 的实际绝对路径，并将该字面量记为 `SKILL_FILE`。
> `SKILL_FILE` 不是环境变量；禁止从工作目录、可执行搜索路径、源码仓库或 shell 调用上下文猜测。若宿主未提供该绝对路径，立即停止并报告安装定位失败。
> 对 `SKILL_FILE` 执行 `realpath`，取其目录向上两级得到 `PLUGIN_ROOT`；校验真实技能路径匹配 `PLUGIN_ROOT/skills/*/SKILL.md` 且仍位于插件根内（路径包含检查）。
> 校验 `PLUGIN_ROOT/plugin.json` 是根内的普通文件，且名称为 `release-skill`；清单缺失或不一致时停止。Antigravity（`AGY`）与 DeepSeek Harness（`DSH`）等独立技能目录宿主均不保证注入插件根变量，统一从 `SKILL_FILE` 经 `realpath` 向上两级定位 `PLUGIN_ROOT`。
> 令 `RELEASE_SKILL_ENTRY=PLUGIN_ROOT/bin/release-skill.mjs`，对入口执行 `realpath` containment、`lstat` 非符号链接且为普通文件校验。
> 每一次 shell 工具调用都必须在同一个调用中用上述已验证绝对值设置 `RELEASE_SKILL_ENTRY`，然后执行 `node "$RELEASE_SKILL_ENTRY" ...`；不得依赖前一次 shell 的变量。
>

# release-config

## 触发

用户发起仅配置变更的发布流程，涉及 `.release-skill/project.yaml`、配置 schema、`releaseUnits` 映射、`policy` 策略定义等配置文件的修改，且无代码、文档或 marketplace 变更。

## 当前状态

`release-config` 是工作流配置文件（§4）定义的独立工作流之一，专门处理仅配置变更场景。其遵循简化生命周期，专注于配置验证与发布路径决策分支。

**机械实现**：`prepare --workflow config` 确定性地裁剪代码类门禁（H5），并比较当前各单元 `snapshotDigest` 与最新冻结计划——公开字节未变时输出 `publishPath: 'no-publish-needed'`（清空 `externalActions`，不进入发布路径）；公开字节有变化或无前序计划可对比时，按安全保守原则进入 `publishPath: 'publish-needed'`。决策结果通过 `workflowDecision` 绑定进计划摘要，不可篡改。系统**不存在** `NO_PUBLISH_NEEDED` 或 `REPORTED` 等顶层虚构状态，`prepare` 的真实输出即为计划内的 `workflowDecision`。

**边界**：裁剪代码类检查（declared hooks、snapshot-verify gates、skill-resource-closure），保留基线、快照、计划冻结和文档新鲜度检查。来源权威检查按发布分支决定，不能一并裁掉：

- **场景 A**：公开字节未变，`externalActions=[]`，不生成 `plan.sourceAuthority`（冻结的源码来源权威），也不进入 approve/publish/verify。即使配置了公开来源收据，这一边界也不变。
- **场景 B**：公开字节变化或不可判定，需要发布。production prepare 必须通过现有来源权威检查并冻结 `plan.sourceAuthority`；publish、reconcile、verify 继续校验冻结绑定和远端一致性，consumer-verify 保留。

旧 production 计划缺少 `sourceAuthority` 时，仍在外部写入前拒绝。未发生外部写入的旧计划必须重新 prepare 并批准新摘要，不补字段、不迁移旧批准。已有 `PARTIAL` 保留检查点，走匹配版本的恢复路径。docs production 同样要求来源权威；marketplace 委托目标工作区发布的边界不变。

## 职责与边界

- **步骤① diff 确认 config-only**：调用 `release-skill route` 命令确认仅有配置变更
- **步骤② assess with schema validation**：执行配置结构验证、schema 检查、contract 一致性
- **步骤③ prepare --workflow config**：本地 freeze 检查，生成只读计划；输出 `workflowDecision`
- **步骤④ decision branch**（来自 plan.workflowDecision）：
  - **场景 A**：`publishPath === 'no-publish-needed'`（公开字节未变化）→ 记录决策并结束，无 publish 路径，不运行 approve/publish/verify
  - **场景 B**：`publishPath === 'publish-needed'`（公开 surface 变化或不可判定）→ 运行轻链（approve→publish→verify）

存量增量只改本轮目标映射。已有合法字段、历史发行记录与精确授权保持不变，不要重建 `.release-skill/project.yaml`。

正式可公开资源写入 `releaseUnits[].publicFiles`：`from` 为仓根相对输入，`to` 为快照目标。必需运行文件写入 `releaseUnits[].requiredPublicFiles`，该项是快照目标路径，必须被同一单元 `publicFiles[].to` 覆盖。私有正式设计与非正式日志不得进入公开映射；需要挡住时，`policy.forbiddenPaths` 按快照目标路径配置，`forbiddenContentPatterns` 按内容扫描。

`delivery.include/exclude` 不是文件包含或排除。排除不得覆盖 `requiredPublicFiles`。互相冲突的配置必须失败关闭。Foundation 建议不能作为发布批准。未经精确批准不产生远端动作。分类文字不会机械识别全部私有内容。接入评估缺失码 `REQUIRED_PUBLIC_FILE_MISSING` 不属于本技能的 prepare 路径；config-only prepare 仍走 `release-prepare` 原生错误。

**授权边界**：命令调用本身即授权执行配置的 hooks/gates。config-only 工作流的远程写操作受标准 approval 机制约束，不 bypass 安全 gate。

**接入选择**：进入本入口的新一轮生产准备前，必须按 `release-prepare` 同一完整流程核对 `testIntake`。若缺失，须说明缺项并默认推动 `skill-family-test:skill-family-test-plan`，再在授权范围内调用 `skill-family-test:skill-family-test-run`，由 TEST 组织检查并交回结果。跳过须先明确征询，再依据本轮适用且范围匹配的明确同意决定。**沉默、拒绝、仅普通发布预授权、旧轮次、其他项目、版本或范围不匹配均不可跳过**。本轮匹配答复可复用。**不得把跳过写成测试已达标，也不得用跳过清除已声明的适用要求**。已冻结计划的批准、发布、对账与正式验证不回头追加接入义务。只读和非生产准备不新增接入义务。直接非交互 CLI 仍接受可选 `testIntake`，不新增选择参数。答复与适用范围记入既有任务或执行计划。

**阶段通过规则**：
- **场景 A**：prepare 输出 `workflowDecision.decision === 'public-bytes-unchanged'`（无 publish 路径）
- **场景 B**：`status === 'VERIFIED'` + CLI exit code 0

## 正向执行路径

1. 运行 `release-skill route --root <path> [--target-version <ver>] --json` 获取 diff 分类；已知目标版本时显式传入，`route` 只是工作流建议
2. 若推荐 `workflowKind === 'config-only'`，则使用本技能
3. 执行步骤②：运行 `release-skill assess --root <path> --offline --json` 进行 schema validation
4. 进入本入口新一轮生产准备前完成接入选择：按 `release-prepare` 同一完整流程核对 `testIntake`，默认推动 `skill-family-test:skill-family-test-plan` 与授权范围内的 `skill-family-test-run`。跳过须先明确征询再依据本轮匹配答复决定。未完成接入且无有效跳过时，不进入下一步 `prepare`。该分支只决定后续是否进入发布链，不改变生产 prepare 前的测试接入要求。
5. 执行步骤③：
   - 仅本地预检（不接 `publish`）：`release-skill prepare --offline --workflow config --target-version <ver> --json`
   - 正式进入发布链（接 `approve -> publish -> verify`）：`release-skill prepare --online --production --workflow config --target-version <ver> --json`（或使用 `release-skill ship --target-version <ver>`）
6. 读取输出中的 `workflowDecision`：
   - **A**：`publishPath === 'no-publish-needed'` → 记录决策（plan 已冻结，无 `externalActions`），结束。无需 approve/publish/verify
   - **B**：`publishPath === 'publish-needed'` → 基于第 5 步产生的 `--online --production` 计划继续 `approve → publish → verify` 链条（`--offline` 产物仅用于本地预检，不能接 `publish`）
7. （场景 B 续）执行步骤⑥：运行 `release-skill approve --plan <path> --actor <name>`
8. （场景 B 续）执行步骤⑦：运行 `release-skill publish --plan <path> --approval <path>`
9. （场景 B 续）执行步骤⑧：运行 `release-skill verify --plan <path> --run <path> --json`

## 确定性脚本调用

```bash
# Step 1: Diff classification confirmation (config-only; pass the known target)
node "$RELEASE_SKILL_ENTRY" route --root <path> --json
node "$RELEASE_SKILL_ENTRY" route \
  --root <path> --target-version <version> --json

# Step 2: Assess with schema validation
node "$RELEASE_SKILL_ENTRY" assess --root <path> --offline --json

# Step 3a: Local preflight only (does not proceed to publish)
node "$RELEASE_SKILL_ENTRY" prepare --offline \
  --workflow config --target-version <version> --json

# Step 3b: Production prepare --workflow config (required before approve -> publish -> verify)
node "$RELEASE_SKILL_ENTRY" prepare --online --production \
  --workflow config --target-version <version> --json
# Output (JSON): { workflowKind: 'config',
#   workflowDecision: { decision: 'public-bytes-unchanged'|'public-bytes-changed'|'indeterminable',
#     publishPath: 'no-publish-needed'|'publish-needed', comparedPlan: '<digest>.json' } }

# Decision Branch A (no-publish-needed): plan frozen with zero externalActions;
# the decision is bound into the plan digest. No publish commands run.

# Decision Branch B (publish-needed): light chain execution (using Step 3b production plan)
node "$RELEASE_SKILL_ENTRY" approve \
  --plan <path> --actor <person-name>
node "$RELEASE_SKILL_ENTRY" publish \
  --plan <path> --approval <path>
node "$RELEASE_SKILL_ENTRY" verify \
  --plan <path> --run <path> --json
```

## 故障路由

| 场景 | 状态 | 处理 |
|------|------|------|
| 非纯配置变更（mixed=true） | full-happy-end | 路由到 `release-skill ship` 完整工作流 |
| schema validation 或配置语义冲突失败 | `CONFIG_INVALID` | 修正 `project.yaml` 或配置冲突后重试 step② |
| prepare 或发布前检测到基线漂移 | `BASELINE_CHANGED` | 人工审查基线变化后决定重新 `prepare` 或回滚 |
| workflowDecision 不可判定（无对比 plan） | indeterminable | fail-safe 到 publish-needed，走场景 B |
| approval expired | APPROVAL_EXPIRED | 重新执行 `release-skill approve`，digest 必须匹配 |
| remote conflict at publish | REMOTE_CONFLICT | 人工决策；不得 force override 或覆盖远端状态 |

## 决策树 (Step 4)

```
┌─────────────────────────────────────────┐
│  prepare --workflow config completed    │
└──────────────────┬──────────────────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
┌───────────────┐   ┌───────────────────┐
│ public bytes  │   │ public bytes      │
│ unchanged     │   │ changed /         │
│               │   │ indeterminable    │
│               │   │ (no prior plan)   │
└───────┬───────┘   └────────┬──────────┘
        │                    │
        ▼                    ▼
┌───────────────┐   ┌───────────────────┐
│ no-publish    │   │ light chain       │
│ needed:       │   │ approve→publish   │
│ decision      │   │ →verify           │
│ recorded in   │   │                   │
│ plan digest   │   │                   │
└───────────────┘   └───────────────────┘
```

## 与其他工作流的关系

- **docs-only**：纯文档变更时使用 `release-docs`
- **marketplace-only**：仅 marketplace 变更时使用独立工作流
- **full-happy-end**：混合变更（code+config+docs）时降级到此完整路径

## 关联技能与命令

- `release-skill route`：快速入门决策路由（§4.3）
- `release-assess`：配置 schema/contract 验证入口
- `release-prepare`：冻结计划检查（`--workflow config` 输出 `publishPath` 决策；正式发布须加 `--online --production`）
- `release-skill approve`：Plan approval 命令（仅场景 B，无独立 `release-approve` Skill）
- `release-publish`：制品发布（仅在 public surface 变化时执行）
- `release-verify`：消费者验证（场景 B 的最终验证门）

## 人类最终回复

纯问询或转交时短答：写明实际回答、适用范围或理由、必要限制和下一步。建议保持为建议。

执行路径说明实际分支、已完成步骤、未执行步骤，以及既有计划、`workflowDecision` 产物和限制。`publishPath` 为 `no-publish-needed` 时按原合同结束，无发布路径。场景 B 只写入已经执行的 approve、publish、verify 结果。已有文件输出按原合同呈现。栏目只收录当前命令或分支已经返回的事实。