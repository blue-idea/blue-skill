# AGENTS.md — 项目级 Agent 入口

> 文件路径：`docs/AGENTS.md`
> 创建步骤：STEP 1（首次立规矩时生成）
> 本文件告诉 Agent 项目当前活跃的 SDD version 与恒定规则位置

---

## 入口说明

本项目遵循 `hns-sdd` 技能流程。Agent 进入项目后，**先读取本文件**，再读取 `docs/spec/README.md` 取得 `current_version`，随后按 SDD 阶段执行。

---

## 必读文件（按顺序）

1. `docs/spec/README.md` — 当前活跃 version（`current_version`）
2. `docs/spec/steering/project-rules.md` — 协作 / Git / 测试门槛
3. `docs/spec/steering/tech-stack.md` — 锁定技术栈
4. `docs/spec/steering/style-guide.md` — 命名 / 错误格式 / 日志
5. 首版实际目录中的 `constitution.md` — 项目宪法（按版本索引定位，后续版本沿用）
6. `docs/spec/versions/{{VERSION}}/requirements.md` — 当前 version 需求（vN 阶段 STEP 2+ 必读）

> `{{VERSION}}` 替换为 `docs/spec/README.md` 中 `current_version` 的值。

`current_version: null` 表示没有活跃 version。用户明确要求结束当前版本且文档对齐通过后，自动创建并启用下一版；若用户明确要求只结束，则保持 `null`。完成 TASK、阶段或发布不触发版本切换。

---

## 触发词

在本项目目录中，可使用以下触发词唤起 SDD 流程：

- `按 SDD 流程进入 STEP N`
- `按 SDD 流程为当前 version 编写 requirements.md`
- `执行 TASK-XXX`
- `按规格回退协议处理`

---

## 跨 version 引用规范

- REQ/AC 编号建议带 version 前缀（如 `v1.REQ-001`、`v2.REQ-001`）
- constitution 引用首版的实际目录路径（由版本索引确定，结束后可能为 `v1-finished/`）
- data.md / api.md 跨 version 引用时使用版本索引中实际存在的路径，并说明继承来源与本版变更；核对数据字段、API 契约和迁移/兼容性

---

## 与 hns-sdd 技能的关系

本文件不是 skill 包的一部分，是项目级入口。Skill 包位于 `hns-sdd/`（或 Codex/Claude skills 目录），由 Agent 按需加载 `SKILL.md` 与 `phases/*`。
