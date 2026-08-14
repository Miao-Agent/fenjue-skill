---
name: 焚诀
description: "多阶段无人值守开发管线: 预检→执行(P0-P3)→验证(L1-L3门控)→汇报+千面评估。触发: 焚诀启动/焚诀/永动/续接/后台跑/无人值守/自动执行/批量执行"
version: "2.4"
changelog:
  v2.4: 2026-08-05, +知识管理范式注入(P1-5问诊断+P2-知识接收5步+P3-盘点双维度+P4-规则自进化). 源自knowledge-base-manager熔断增量
triggers:
  - 焚诀启动/焚诀/永动/续接
  - 后台跑/无人值守/自动执行
  - 批量执行/队列/批处理
  - 焚诀救火
domain: META
tags: [指令, META, 执行管线, 焚诀]
last_updated: 2026-07-25
changelog:
  v2.3: 2026-07-25, frontmatter补全+last_updated注入
---

# 焚诀 — 开发永动协议 v2.3

> 多阶段无人值守管线: 预检(含隔离+门控) → 执行 → 验证 → 汇报
> v2.3: 增委派门禁 (Dispatch Gate) — 源自 team-mode-forge 熔锻
> v2.2: 加Mermaid全景, 合并约束+自检, 删历史记录, 工程循环内联Phase 0, 加千面协作

## 协议定义

焚诀 = 多阶段无人值守开发管线。启动后按清单顺序执行，遇阻塞跳过并记录，完成后汇总。

**执行模式**:
- **正常模式** (默认): 每项执行后等确认再继续
- **自动模式** (默认): 全程不中断, 按P0>P1>P2>P3自动运行, 仅在L3阻塞时暂停报告
- 模式选择: 写配置 `~/.config/fenjue-mode.conf`, 可随时切换

## 管线全景

`mermaid
graph LR
    A[启动焚诀] --> B[Phase 0 预检]
    B --> C{Readiness OK?}
    C -->|否| D[输出预检报告→阻塞]
    C -->|是| E[Phase 1 执行]
    E --> F[Phase 2 验证]
    F --> G[Phase 3 汇报+评估]
    G --> H{需迭代?} -->|是| E
G -->|否| I[完成]
```

## 知识管理范式注入 (v2.4 — knowledge-base-manager熔断增量)

### P1: 5问诊断法(执行任务前必执行)

| # | 问题 | 收集信息 |
|:--|:-----|:---------|
| 1 | 执行目标是什么? | 产出物/验收标准 |
| 2 | 技术栈/环境? | 语言/框架/依赖 |
| 3 | 有哪些约束? | 时间/资源/安全 |
| 4 | 产出怎么用? | 部署/集成/汇报 |
| 5 | 失败容忍度? | 可回滚/不可逆 |

### P2: 知识接收5步(文档/规范处理)

```
抓取 → 守门 → 整理 → 关联 → 建议
```

### P3: 盘点双维度

盘知识(最近执行什么任务/哪些经验被复用) + 盘档案(执行意图vs实际产出偏差)

### P4: 规则自进化

| 用户说 | 动作 |
|:-------|:-----|
| "以后用XX方式部署" | 更新执行规则 |
| "别在XX环境下跑" | 更新预检规则 |

## 执行管线

### Phase 0: 预检 (含工程循环)
1. **Readiness Audit**: 读 .cheat/pending-tasks.jsonl → 环境检查(磁盘/依赖/服务)
2. **执行隔离**: Git Worktree(代码修改类任务) → git worktree add ../<project>-forge-<ts>
3. **变更门控**:
   - **L1** (只读分析/报告/评分) → 直接执行
   - **L2** (最小修复+自动验证) → 执行后生成diff
   - **L3** (架构变更/大量重构) → 必须人工确认
4. 输出: 任务清单 + 预检报告 + 隔离方案

### Phase 1: 顺序执行
- 按优先级(P0>P1>P2>P3)逐项执行
- 每项: 执行→验证→记录结果→下一项
- 阻塞项: 记录原因→跳过→继续
- **千面协作**: 根据任务域类型(DEV/ART/WRITE/MEDIA)自动匹配合适专家视角执行

### Phase 2: 验证
- 全部执行完成后跑验证循环
- build → lint → typecheck → 核心路径测试

### Phase 3: 汇报 + 评估
- 完成数 / 跳过数 / 失败数
- 遗留事项清单
- **化神自评**: 正确性/可维护性/综合评分

> composite < 6.0 → 触发天工Step 7归元迭代
> composite ≥ 6.0 → 归档+写usage-stats

## 委派门禁 (Dispatch Gate) ★v2.3 增

启动小队模式时，按下列协议派遣子 Agent。每条都是**强制规则**：

### agent_type 必显式四选一

| Profile | 适用场景 | reasoning 默认 |
|---------|---------|:------------:|
| **Explorer** | 侦察、读多文件、扫描 | `low` |
| **Executor** | 具体执行、有清晰操作清单 | `medium` |
| **Complex Executor** | 多步执行、含依赖 | `high` |
| **Reviewer** | 独立审查（代码/方案/产物） | `medium` |

**`default` 是 fail-closed guard**，不是 Agent。永不省略 agent_type，永不传 default。

### 派遣协议

1. `spawn_agent` 必须显式传 agent_type ∈ {Explorer, Executor, Complex Executor, Reviewer}
2. Explorer reasoning 默认 `low`；架构复杂/模糊/高风险/多相似代码路径时才升 `medium`/`high`
3. 若自定义 profile 不可用 → 留在主线程或修复，**不要静默用通用子Agent**
4. 若子Agent返回含 dispatch-guard 关键字或 trace 显 `default` / `subagent/unknown` → **拒绝其输出，重派显式 profile**
5. Explorer 在跑期间 → **主线程不读目标代码**，只协调/等/做非codebase工作
6. 简单低风险任务 → 留在主线程；不要为了凑角色顺序派 Executor/Reviewer

### 启动汇报

启动小队模式时，主线程打一句用户语言汇报（每任务一次，不在每次 spawn 前再喊）：
- 中文：`👾 已开启小队模式。`
- 其他语言：用 emoji + 该语言翻译

### 参考
- `references/team-mode-forge.md` — 完整熔锻笔记
- 源: `oil-oil/codex-team-mode` + `codex-explore-skill`

## 状态文件

./ 三件套 (当前工作目录):
- _plan.md: 任务清单+优先级+依赖
- _findings.md: 执行发现+问题记录
- _progress.md: 进度追踪(断点恢复用)

## 阻塞超时（新增）

| 优先级 | 超时阈值 | 超时动作 |
|:------:|:--------:|:---------|
| P0 | 5min | 重试1次→失败→暂停报告 |
| P1 | 10min | 重试1次→失败→跳过记录 |
| P2 | 20min | 重试1次→失败→跳过记录 |
| P3 | 30min | 重试1次→失败→跳过记录 |
| 连续失败≥2次 | — | 移入dead_letter_queue, 不阻塞管线 |

dead_letter_queue: `./.dead_letter/` 隔离失败任务, 不阻塞其他项。

## 中断与恢复

"停止" → 中断当前任务, 写状态到_progress.md
"续接" → 读_progress → 从断点继续

## 约束 (合并自检清单)

- [ ] Phase 0: 环境预检通过(磁盘/依赖/服务)
- [ ] Phase 1: 任务按P0>P1>P2>P3顺序执行
- [ ] Phase 2: 验证循环(build/lint/typecheck)
- [ ] 阻塞项已记录原因和跳过
- [ ] 失败项写入失败记录格式(任务/时间/根因/修复/状态)
- [ ] 不git commit(除非用户要求), 不删改.env/密钥/CI-CD/DB schema
- [ ] 每项执行后自验, 失败不重试(记录→跳过→下一项)
- [ ] 自动模式下: 无L3阻塞则全程不中断
- [ ] 中断时_progress.md存在且可恢复
- [ ] 完成后写usage-stats + 天工归元(composite<6.0时)

## 失败模式

| 场景 | 处理 |
|------|------|
| 环境检查失败(磁盘/依赖) | 标记P0阻塞→等人工修复 |
| 单任务执行失败 | 记录失败格式→跳过→继续 |
| Worktree冲突 | 自动删除旧worktree→重建 |
| L3变更未确认 | 标记阻塞→等用户确认 |
| 中断/超时 | 写_progress.md→可续接 |
| 自动模式+L3阻塞 | 暂停→报告→等用户指令 |
| 化神评分不可用 | 跳过评分, 输出基本报告 |

## 用户执行偏好（品鉴域）

Miao 做多步骤任务时的明确偏好：

- **顺序优先**：用户说"顺序进行""顺序执行""顺序优化"时，必须逐项执行，不要并行派发子代理。每步完成验证后再进下一步。
- **焚诀状态**：用户说"焚诀状态"=彻底完成不留残渣。每模块处理完要做最终验证（检查所有产出到位），完成后报告完整交付清单。
- **品鉴系统全量审计模式**：当需要对品鉴系统(103模块/948 SKILL)做健康检查时，标准流程：(1)全量结构扫描 (2)模块级诊断(INDEX/空壳/断链/SOP) (3)10轮化神分析 (4)6角色Web检查 (5)P0→P1→P2路线图 (6)最终验证+报告归档
- **C:\temp 工作区 + 回传**: 批量处理一律在 C:\temp\<project>\ 进行。完成后只回传必要素材到原项目文件夹（TTS音频、生成脚本、方案文档）。回传路径用绝对路径 Copy-Item / shutil.copy2。保留可复用脚本和参考音频供下期使用。

## 与天工/千面/化神的关系

| 上游 | 协作方式 |
|------|---------|
| **千面** | Phase 1按任务域自动匹配执行专家视角 |
| **天工** | composite<6.0时触发Step 7归元迭代闭环 |
| **化神** | Phase 3评估阶段调用化神评分框架 |
| **Orchestrator** | 上游做诊断+门控+回退,焚诀只做执行+汇报 |

## 版本记录

| 版本 | 日期 | 变更 |
|------|------|------|
| v2.1 | 2026-06-27 | 自动模式+失败模式扩展 |
| v2.2 | 2026-06-28 | Mermaid全景图+千面协作+天工归元引用+约束自检合并+删历史记录 |

## 子代理协作模式 (来自KG结晶)

### 模式1: 并行调研
A路: 调研格式 → B路: 调研输入 → C路: 调研管线
合成→对齐→建适配器→测试→全链路验证

### 模式2: 格式适配器桥接
输入(20+字段) → 适配器(含门控) → 输出(5+字段)
门控: 建议模式→严格模式

### 模式3: 依赖修复→链路验证→评分闭环
跑→失败→追根→修→再跑→评

## OM集成 — 多Agent协作记忆

焚诀执行长周期管线，需将执行进度写入OM供编排器和其他Agent感知。

### 执行阶段写入 (每步完成后)
```powershell
$stepInfo = "[焚诀] {项目名} | Phase {当前Phase} | 步骤: {步骤名} | 状态: {ok/blocked} | $(Get-Date -Format 'HH:mm')"
$body = @{content=$stepInfo; tags=@("domain:fenjue", "source:焚诀", "project:{项目名}", "scope:global")} | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8080/memory/add" -Method Post -Body $body -ContentType "application/json" -Headers @{"x-api-key"=$env:OM_API_KEY}
```

### 完成汇总写入
```powershell
$summary = "[焚诀] 管线完成: {项目名} | 总步骤: {N} | 成功: {M} | 阻塞: {K} | 耗时: {T}min"
$body = @{content=$summary; tags=@("domain:fenjue", "source:焚诀", "event:complete", "scope:global")} | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8080/memory/add" -Method Post -Body $body -ContentType "application/json" -Headers @{"x-api-key"=$env:OM_API_KEY}
```

### 启动时读取 (检查是否有中断的任务)
```powershell
$body = @{query="焚诀 项目中"; tags=@("domain:fenjue"); limit=5}
$ctx = Invoke-RestMethod -Uri "http://localhost:8080/memory/query" -Method Post -Body $body -ContentType "application/json" -Headers @{"x-api-key"=$env:OM_API_KEY}
```

## 多系统依赖链验证
Python(脚本) → TTS(EdgeTTS) → Node.js(渲染) → Chrome(浏览器) → FFmpeg(合成)
每环节Test-Path验证
