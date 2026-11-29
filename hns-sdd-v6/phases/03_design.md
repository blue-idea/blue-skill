# STEP 3 · 技术方案（Design）

> **前置**：`docs/spec/versions/{{VERSION}}/requirements.md` 已定稿
> **输出文件**：
> - `docs/spec/versions/{{VERSION}}/design.md`（主文件）
> - `docs/spec/versions/{{VERSION}}/data.md`（数据库设计，按需）
> - `docs/spec/versions/{{VERSION}}/api.md`（接口设计，按需）
> **路径变量**：`{{VERSION}}` 取自 `docs/spec/README.md` 的 `current_version` 字段
> **跨 version 复用**：沿用旧版 `data.md` / `api.md` 时，按版本索引显式引用实际存在的路径（含 `-finished/`）；本版有变化时记录继承来源、变化及迁移/兼容方案

---

## 目标

根据已定稿的需求文档和现有技术架构，完成技术方案设计，覆盖：项目结构、架构图、技术栈选型、安全性说明。

> **规则**：数据库细节写入 `data.md`，接口细节写入 `api.md`，`design.md` 中**只包含对它们的引用**，不重复编写。

---

## 执行步骤

1. 通读 `docs/spec/versions/{{VERSION}}/requirements.md`，识别核心数据实体和主要接口边界。
2. 使用 **Mermaid 图表**描述整体架构（必须包含）：
   - 系统架构图（组件关系）
   - 核心数据流图
3. 使用**表格**呈现技术选型决策，说明选型理由。
4. 数据库设计另存 `docs/spec/versions/{{VERSION}}/data.md`，接口设计另存 `docs/spec/versions/{{VERSION}}/api.md`。
5. 比对所有相关旧版的有效 data/API 契约，核对数据字段与接口请求/响应的映射。对继承的定义给出实际路径；对变更记录字段/约束、端点/错误码、迁移/兼容方案及受影响的 REQ/AC 和测试。无变更则不复制旧文档。
6. 与用户确认后定稿，进入 STEP 4。

---

## design.md 必含章节

| 章节 | 内容说明 | 范围边界 |
|------|---------|---------|
| 项目结构 | 目录树（关键路径） | — |
| 架构概览 | Mermaid 系统架构图 | — |
| 技术选型 | 框架、ORM、状态管理等的选型表，含选型理由 | — |
| 测试工具选型 | 单元/集成/E2E 使用的测试框架（**仅框架名称**）| ⚠️ 只列框架，不写覆盖率目标和测试策略细节 |
| 安全性 | 认证方案、权限模型、密钥管理方式 | — |
| 数据库设计 | → 详见本版 `data.md`，或版本索引中实际存在的继承文件 | — |
| 接口设计 | → 详见本版 `api.md`，或版本索引中实际存在的继承文件 | — |

> **测试工具选型 vs 测试策略的边界**：
> - `design.md` 只写"使用什么框架"——例如"单元测试：Vitest；E2E：Playwright"。
> - 覆盖率目标、测试金字塔比例、风险等级决策、测试数据策略，全部留给 STEP 5 的 `test_strategy.md`。
> - 两份文档不得重复定义同一内容。如发现冲突，以 `test_strategy.md` 为准。

---

## 完成判定

- [ ] `docs/spec/versions/{{VERSION}}/design.md` 已创建，含 Mermaid 架构图
- [ ] `docs/spec/versions/{{VERSION}}/data.md` 已创建（如有数据库）
- [ ] `docs/spec/versions/{{VERSION}}/api.md` 已创建（如有 HTTP 接口）
- [ ] 已明确 data/API 的继承来源与本版变化，并核对字段、契约和迁移/兼容性
- [ ] design.md 中的测试工具选型仅列框架名，未写覆盖率或策略细节
- [ ] 用户已确认定稿
