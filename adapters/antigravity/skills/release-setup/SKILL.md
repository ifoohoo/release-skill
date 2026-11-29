---
name: release-setup
description: "首次接入 release-skill：只读发现发布单元与个性化验证候选，机械提取提案，经人工确认 setupDigest 后仅首次创建配置"
---

> **Antigravity 安装入口解析协议（适用于 Antigravity `AGY` 与 DeepSeek Harness `DSH` 等独立技能目录宿主）**：在调用 CLI 前，Agent 必须从宿主当前已加载技能的元数据中取得本 `SKILL.md` 的实际绝对路径，并将该字面量记为 `SKILL_FILE`。
> `SKILL_FILE` 不是环境变量；禁止从工作目录、可执行搜索路径、源码仓库或 shell 调用上下文猜测。若宿主未提供该绝对路径，立即停止并报告安装定位失败。
> 对 `SKILL_FILE` 执行 `realpath`，取其目录向上两级得到 `PLUGIN_ROOT`；校验真实技能路径匹配 `PLUGIN_ROOT/skills/*/SKILL.md` 且仍位于插件根内（路径包含检查）。
> 校验 `PLUGIN_ROOT/plugin.json` 是根内的普通文件，且名称为 `release-skill`；清单缺失或不一致时停止。Antigravity（`AGY`）与 DeepSeek Harness（`DSH`）等独立技能目录宿主均不保证注入插件根变量，统一从 `SKILL_FILE` 经 `realpath` 向上两级定位 `PLUGIN_ROOT`。
> 令 `RELEASE_SKILL_ENTRY=PLUGIN_ROOT/bin/release-skill.mjs`，对入口执行 `realpath` containment、`lstat` 非符号链接且为普通文件校验。
> 每一次 shell 工具调用都必须在同一个调用中用上述已验证绝对值设置 `RELEASE_SKILL_ENTRY`，然后执行 `node "$RELEASE_SKILL_ENTRY" ...`；不得依赖前一次 shell 的变量。
>

# release-setup

## 适用场景

项目尚未存在 `.release-skill/project.yaml`，或需初始化、接入、校准发布规则时使用。已有配置只审计并转交至 `release-assess`，不得重新生成。

## 硬边界

- 默认只读。README、slogan、CHANGELOG、业务脚本和已有配置均为人工权威内容，不得重写或覆盖。
- 发现脚本不等于选择或授权。间接脚本以 `SIDE_EFFECTS_UNPROVEN` 排除；项目特有 hook/gate 只能人工增量注册。
- 仓库、公开文件等证据冲突时停止自动提案，交给人工修正权威事实后重新发现。
- npm 单元只读提取 `package.json` 的具体入口和旧 `npmRequiredPackagePaths`，报告
  tracked/untracked/ignored/missing/non-regular 状态与覆盖漂移；这些是人工复核候选，
  不得自动写入 `publicFiles` 或 `requiredPublicFiles`。
- 写入只允许 create-once（仅创建一次），必须同时提供 answers 与精确 `setupDigest`；无安全原生写入能力时失败关闭。
- Agent 的多次 shell 调用彼此独立；只能用首轮打印的会话目录绝对路径续接，不得假设变量仍存在。

## 工程材料角色

正式不等于公开。首次只对已确认材料向现有字段提案，不新造配置键，不自动写入。`delivery.include/exclude` 选择宿主，不能决定文件是否进入发布包。

| 材料角色 | 现有字段 | 首次接入约束 |
|---|---|---|
| 正式可公开资源 | `releaseUnits[].publicFiles`（`sourceScope/from/to/mode`） | `from` 为仓根相对输入，`to` 为快照目标；仅提案已确认映射，不得自动写入 |
| 必需运行文件 | `releaseUnits[].requiredPublicFiles` | 快照目标路径须被同一单元 `publicFiles[].to` 覆盖。接入评估按目标找 `from` 再查仓根输入。排除不得拿掉这些资源 |
| 私有正式设计 | 不列入 `publicFiles`；挡住时用 `policy.forbiddenPaths` | `forbiddenPaths` 按快照目标配置，不得将源目录名误作重命名后的禁路径 |
| 非正式日志与运行记录 | 不列入 `publicFiles`；使用 `policy.forbiddenPaths` / `forbiddenContentPatterns` | 不进入公开快照或发布包 |

Foundation 建议不构成发布批准。冲突必须失败关闭。分类文字无法机械识别全部私有内容，未配置的材料不会因文字说明自动排除。

## 首次接入

1. 检查入口：

```bash
node "$RELEASE_SKILL_ENTRY" help --json
```

2. 只读发现并机械提取提案。完整报告仅写入临时会话目录；不要设置 `trap EXIT`，确认前必须保留会话文件：

```bash
set -eu
PROJECT=<项目绝对路径>
SETUP_SESSION="$(mktemp -d "${TMPDIR:-/tmp}/release-setup.XXXXXX")"
REPORT="$SETUP_SESSION/discovery.json"
ANSWERS="$SETUP_SESSION/answers.json"
printf 'SETUP_SESSION=%s\nPROJECT=%s\n' "$SETUP_SESSION" "$PROJECT"
set +e
node "$RELEASE_SKILL_ENTRY" setup --root "$PROJECT" --json > "$REPORT"
SETUP_STATUS=$?
set -e
[ "$SETUP_STATUS" -eq 0 ] || [ "$SETUP_STATUS" -eq 2 ] || exit "$SETUP_STATUS"
node -e 'const fs=require("node:fs");const r=JSON.parse(fs.readFileSync(process.argv[1],"utf8"));if(!r.compactSummary){console.error("compactSummary missing");process.exit(2)}process.stdout.write(JSON.stringify(r.compactSummary,null,2)+"\n")' "$REPORT"
node -e 'const fs=require("node:fs");const r=JSON.parse(fs.readFileSync(process.argv[1],"utf8"));if((r.proposalConflicts??[]).length){console.error("proposal conflicts require human resolution");process.exit(2)}if(!r.recommendedAnswers){console.error("recommendedAnswers missing");process.exit(2)}fs.writeFileSync(process.argv[2],JSON.stringify(r.recommendedAnswers,null,2)+"\n",{flag:"wx",mode:0o600})' "$REPORT" "$ANSWERS"
```

若 `proposalConflicts` 非空，暂停，让用户修正仓库/映射权威事实或 npm 入口候选，
删除本会话目录后从第 2 步重跑，不得猜测选边。构建后才产生且被忽略的入口应先由
人工确认构建流程与最终 tarball 边界，不能因为 setup 发现了路径就自动信任或纳入公开
配置。无冲突时可人工增量编辑 `answers.json`：hook 写入
`recommendedAnswers.projectConfig.hooks` 对应的 `projectConfig.hooks`；gate 写入
`verificationGates`，并把同一 id 加入 `selectedGateIds`。人工文件保持
`mode: preserve`，跨单元共享源使用 `sourceScope: workspace`。

3. 使用上一步打印的两个绝对字面量重新赋值，运行绑定 dry-run；任何人工编辑后都必须重跑本步：

```bash
set -eu
SETUP_SESSION=<上一步打印的会话目录绝对路径>
PROJECT=<上一步打印的项目绝对路径>
ANSWERS="$SETUP_SESSION/answers.json"
BOUND_REPORT="$SETUP_SESSION/bound.json"
node "$RELEASE_SKILL_ENTRY" setup --root "$PROJECT" --answers "$ANSWERS" --json > "$BOUND_REPORT"
node -e 'const fs=require("node:fs");const r=JSON.parse(fs.readFileSync(process.argv[1],"utf8"));if(!r.compactSummary||!r.setupDigest){console.error("bound setup report incomplete");process.exit(2)}process.stdout.write(JSON.stringify({compactSummary:r.compactSummary,setupDigest:r.setupDigest},null,2)+"\n")' "$BOUND_REPORT"
printf 'SETUP_SESSION=%s\nPROJECT=%s\n' "$SETUP_SESSION" "$PROJECT"
```

只向用户展示绑定摘要、配置差异和精确 `setupDigest`，取得一次明确确认。

4. 确认后用原会话与已确认摘要首次创建。三个完整报告均重定向到文件，固定提取器成功后才清理会话目录：

```bash
set -eu
SETUP_SESSION=<已确认会话目录的绝对路径>
PROJECT=<已确认项目的绝对路径>
CONFIRMED_SETUP_DIGEST=<用户确认的精确 setupDigest>
ANSWERS="$SETUP_SESSION/answers.json"
CREATED_REPORT="$SETUP_SESSION/created.json"
POST_REPORT="$SETUP_SESSION/post-setup.json"
ASSESS_REPORT="$SETUP_SESSION/assess.json"
node "$RELEASE_SKILL_ENTRY" setup --root "$PROJECT" --answers "$ANSWERS" --write --confirm-setup "$CONFIRMED_SETUP_DIGEST" --json > "$CREATED_REPORT"
node "$RELEASE_SKILL_ENTRY" setup --root "$PROJECT" --json > "$POST_REPORT"
set +e
node "$RELEASE_SKILL_ENTRY" assess --root "$PROJECT" --offline --json > "$ASSESS_REPORT"
ASSESS_EXIT=$?
set -e
[ "$ASSESS_EXIT" -eq 0 ] || [ "$ASSESS_EXIT" -eq 1 ] || exit "$ASSESS_EXIT"
node -e 'const fs=require("node:fs");const [c,p,a]=process.argv.slice(1).map(x=>JSON.parse(fs.readFileSync(x,"utf8")));if(c.status!=="CONFIG_CREATED"||p.status!=="ALREADY_CONFIGURED"){console.error("setup lifecycle verification failed");process.exit(2)}if(!["ASSESSED","NEEDS_INPUT","BLOCKED"].includes(a.status)){console.error("assessment report invalid");process.exit(2)}const blocking=(a.gaps??[]).filter(g=>g.severity==="error").map(({code,scope,message})=>({code,scope,message}));process.stdout.write(JSON.stringify({created:{status:c.status,compactSummary:c.compactSummary},postSetup:{status:p.status,compactSummary:p.compactSummary},assessment:{status:a.status,summary:a.summary,gapCount:(a.gaps??[]).length,blockingGaps:blocking}},null,2)+"\n")' "$CREATED_REPORT" "$POST_REPORT" "$ASSESS_REPORT"
node -e 'require("node:fs").rmSync(process.argv[1],{recursive:true,force:false})' "$SETUP_SESSION"
```

## 接入评估（只读）

对已配置项目运行接入评估，报告已满足、必选缺口、可选建议和不适用项；对未配置项目返回 `NOT_CONFIGURED` 并指向首次 setup：

```bash
node "$RELEASE_SKILL_ENTRY" setup --assess-adoption --root "$PROJECT" --json
```

需要共同证明时另加 `--conclusion-output <absolute-path>`。该文件必须尚未存在；排他写入成功后，报告才含 `conclusionPath`。

需要核对已声明宿主覆盖时，先收集 `schemaVersion=1` 的输入文件，再在同一命令上加 `--host-coverage <file>`。本 Skill 只收集输入、调用 CLI 并解释 `hostCoverage`，不在 Skill 内另做比较。可选 `--observe-hosts` 必须与 `--host-coverage` 一起使用，只观察输入身份对应的 Claude 与 Codex 列表；未实现宿主保持 `unknown`。不安装、不写入配置。无新选项时 `hostCoverage.requested` 为 false，旧四态与退出码不变。

- 完全只读：评估后仓库不新增任何文件，不修改配置，不执行 hook。不带 `--conclusion-output` 时不另写证明。覆盖诊断同样不安装宿主插件。
- 报告四态：`NOT_CONFIGURED`、`PARTIALLY_ADOPTED`、`ADOPTED`、`ADOPTED_WITH_SUGGESTIONS`。
- findings 分四类：`mandatory-gap`（必选缺口，阻断接入）、`satisfied`（已满足）、`optional-suggestion`（可选建议）、`not-applicable`（不适用）；每条带 `code`、`fieldPath`、`evidence` 与 `action`。
- `gateSuggestions` 只列可执行且尚未登记的配置草案。无法安全形成草案的脚本保留在 `gateDiagnostics`，不计入建议数量，也不把状态改成 `ADOPTED_WITH_SUGGESTIONS`。
- 建议边界：hook 缓存候选只提示 `cacheInputs` 必须由项目自己声明并证明完整，评估不代猜、不代写；hook 耗时只从描述匹配且生产者可信的 started/completed 事件对推导，`timeoutMs` 不是实际成本；任何建议都不改变接入状态。
- 必选缺口存在时须先修复并重跑 `setup --assess-adoption`，再进入发布流程。`REQUIRED_PUBLIC_FILE_MISSING` 表示快照目标对应的仓根相对 `from` 不存在；`LICENSE_MISSING` 不能代替。该码只属于本入口；prepare 用自身原生错误。
- 覆盖请求在配置缺失或无效时也要出现在报告里，不得把未知或接线不足写成已完成。专业结论使用最终 `status`。

## publisher 字段与个人片段泄漏策略

setup 生成的 `.release-skill/project.yaml` 中 `publisher` 是**已批准的公开发布身份**：它是人工确认的对外发布署名，属于公开面的一部分，而非需要隐藏的私有信息。

若目标仓库用“个人片段”类泄漏策略扫描仓树，而该策略按片段匹配恰好覆盖到 `publisher` 字段，应保留既有策略，并由贡献者在**本地、gitignore 的个人片段 overlay** 中为该规则声明位置豁免（如 `approvedPlacements`：限定 `publisher` 所在的确切文件路径与行键前缀）。豁免只放行已批准的放置位置，其余出现照常命中；overlay 不入库，个人片段本身不进 committed 策略。

## 故障路由

- `NEEDS_INPUT`：审阅紧凑摘要；有冲突先修正权威事实并重跑。
- `LOCAL_ONLY_DETECTED`：只能建立本地配置，由用户决定是否创建远端渠道。
- `ALREADY_CONFIGURED` / `CONFIG_EXISTS`：不覆盖，转 `release-assess`。
- `SETUP_DIGEST_MISMATCH`：事实或 answers 已变化，重新只读发现与确认。
- `SAFE_WRITE_UNAVAILABLE`：保留只读报告，不启用普通路径写入兜底。

## 完成标准

完整报告未进入 Agent 上下文；跨 shell 只靠显式会话路径续接；无冲突提案由机器机械提取；写入仅创建一次且摘要精确匹配；创建后状态和 assess 只输出紧凑结果；人工文件保持原字节。

## 人类最终回复

纯问询或转交时短答：写明实际回答、适用范围或理由、必要限制和下一步。建议保持为建议。

首次发现、绑定确认和首次创建，只解释本轮已经得到的 `compactSummary`、绑定摘要、`setupDigest` 和命令实际可见结果。接入评估解释原生状态与 findings；若请求了覆盖诊断，同时解释 `hostCoverage` 与最终 `status`。回复沿用既有提取器，使用已打印的紧凑摘要。完整报告只在发现、人工确认和提取期间暂存于会话目录。第4步在固定提取器成功后按原步骤清理会话目录。成功路径的最终回复只用已经打印的紧凑摘要及命令可见结果，不重新读取完整报告。该回复不得把完整报告写成之后仍可读取。发现待确认或绑定待确认时，原会话目录仍按第2、3步保留，不把成功路径的清理提前。已有文件输出按原合同呈现。栏目只收录当前命令已经返回的事实。
