---
name: project-bootstrap
description: 初始化新项目的标准多 Agent 治理骨架（AGENTS.md、CLAUDE.md 桥接、progress.md、handoff.md、.gitignore 与标准目录规范）。在进入尚无 AGENTS.md 的新项目目录开始实质任务，或用户要求初始化项目规范时触发。
---

# Project Bootstrap（新项目治理骨架初始化）

## 执行步骤
1. 检查当前工作区根目录是否已存在 `AGENTS.md` 及既有文件；**绝不移动、覆写或删除已有历史文件**。
2. 明确或向用户快速确认 3 项核心信息（若已在对话中明确则直接填入，不再反问）：
   - 项目核心目标与边界（1–3 句）；
   - 外部/本地只读原始数据路径（若有）；
   - 领域专属红线（如防泄露、物理/业务约束，若有）。
3. 在项目根目录创建以下 5 个治理文件（按需仅建当前阶段用到的目录，不铺大量空目录）：
   - `AGENTS.md`（按下方模板填写项目专属目标、红线与命名规范）
   - `CLAUDE.md`（固定 1 行：`@AGENTS.md`，使 Claude Code 自动复用同一真源）
   - `progress.md`（初始化 Phase 0 条目）
   - `handoff.md`（初始化当前状态与 Phase 1 第一步入口）
   - `.gitignore`（屏蔽 `scratch/`、大体积数据/模型权重、常见缓存与临时日志）

## 文件模板

### 1. `AGENTS.md` 模板
- 章节结构固定为：`1. 项目目标与核心定位` → `2. 领域红线与不可违背约束` → `3. 强制工作流（接手顺序 / handoff.md / progress.md / 多 Agent 写权限）` → `4. 目录白名单与文件命名规范` → `5. 环境与工程约束`。
- 体积控制在 8 KB 以内，详细技术方案写入 `docs/RESEARCH_PLAN.md` 或 `docs/DESIGN.md` 并在 `AGENTS.md` 中链接引用。

### 2. `CLAUDE.md` 模板
```markdown
@AGENTS.md
```

### 3. `progress.md` 初始模板
```markdown
# 项目进展与阶段审计日志（progress.md）

> 采用**追加式**记录阶段里程碑，严禁篡改历史记录。最新单步状态见 [handoff.md](handoff.md)。

---

## Phase 0：项目立项与规范初始化
- **日期**：<YYYY-MM-DD>
- **状态**：`COMPLETED`
- **阶段目标**：明确项目目标、约束边界与目录治理规范。
- **执行方法与输入**：<说明依据或初始调研范围>
- **定量结果**：本阶段无实验运行（`NOT RUN`）。
- **关键决策与否决记录**：<记录已拍板及否决的方向>
- **交付产物与审校检查项**：`AGENTS.md`、`CLAUDE.md`、`progress.md`、`handoff.md`、`.gitignore`。
```

### 4. `handoff.md` 初始模板
```markdown
# 当前交接状态（handoff.md）

> 仅保留最新一步状态（覆盖刷新，≤120 行）。历史阶段见 [progress.md](progress.md)，规范见 [AGENTS.md](AGENTS.md)。
> **时效提醒**：以下事实仅保证在「更新时间」有效；动手前请先复核当前 git 状态、目标文件与运行环境是否已变化。

## 1. 当前阶段与状态
- **当前阶段**：`Phase 0 -> Phase 1`
- **更新时间**：<YYYY-MM-DD HH:MM>
- **状态**：`READY`

## 2. 本步已完成动作与产物路径
- 初始化项目治理骨架：`AGENTS.md`、`CLAUDE.md`、`progress.md`、`handoff.md`、`.gitignore`

## 3. 已验证的关键事实
- <列出已核实路径/数据/环境事实>

## 4. 当前阻断点 / 待决策问题
- 无

## 5. 下一步精确行动入口
- <下一位 Agent 可直接执行的目标脚本、输入与验收标准>

## 6. 建议加载的 Skills
- <列出下一轮直接需要调用的 skill 名称；无则写“无”>
```

### 5. `.gitignore` 默认基线
```gitignore
scratch/
__pycache__/
*.pyc
.pytest_cache/
.ipynb_checkpoints/
*.log
*.tmp
data/features/
*.npz
*.pt
*.pth
*.ckpt
*.parquet
*.tar.gz
*.zip
!configs/**
```
