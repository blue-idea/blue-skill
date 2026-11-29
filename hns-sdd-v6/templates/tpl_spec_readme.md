# docs/spec/README.md — 版本索引

> 文件路径：`docs/spec/README.md`
> 创建步骤：STEP 1（首次立规矩时生成）
> 本文件记录当前活跃 version，由 Agent 在每个 STEP 开始前读取；用户明确要求结束 version 且对齐通过后，自动创建并启用下一版

---

## 当前活跃 Version

```yaml
current_version: v1      # 首次明确开启 v1 后填写；明确结束 v1 且对齐通过后更新为 v2
```

---

## Version 清单

| Version | 状态 | 路径 | 说明 |
|---------|:----:|------|------|
| v1 | active | `docs/spec/versions/v1/` | 首个 version，正在执行 |
| v2 | planned | — | 明确结束 v1 且对齐通过后自动创建并启用 |

> TASK、测试或发布完成不自动结束版本。用户明确要求结束 v1 时，先完成文档与 data/API 对齐，再将目录改名为 `v1-finished/` 并修复引用，创建 `v2/`，把 v2 标记为 `active`，设置 `current_version: v2`。若用户明确要求只结束、不创建下一版，则设置 `current_version: null`。

---

## 目录结构

```
docs/spec/
├── README.md                     # 本文件
├── test_strategy.md              # 项目级测试策略
├── info.md                       # 项目级测试账号与数据（gitignore）
├── steering/                     # 项目级恒定规则（不随 version 变更）
│   ├── project-rules.md          # 协作 / Git / 测试门槛
│   ├── tech-stack.md             # 锁定技术栈
│   └── style-guide.md            # 命名 / 错误格式 / 日志
└── versions/
    ├── v1/                       # 首个 version
    │   ├── constitution.md       # 项目宪法（vN+1 沿用 v1）
    │   ├── requirements.md       # 需求与 AC
    │   ├── design.md             # 技术设计
    │   ├── data.md               # 数据库设计（如有）
    │   ├── api.md                # 接口设计（如有）
    │   ├── traceability.md       # 可追溯性矩阵
    │   ├── tasks.md              # 任务清单
    │   ├── analysis-report-{{DATE}}.md
    │   ├── ac/                   # AC 验收矩阵
    │   │   └── TASK-XXX-AC.md
    │   └── reports/              # 测试报告
    │       └── REPORT_ID-report.md
    └── v2/                       # 明确结束 v1 且对齐通过后自动创建
        └── ...
```

---

## 结束 Version 的步骤（仅在用户明确要求时）

```
1. 核对 vN 的 requirements/design/data/api/tasks/traceability/AC/测试报告与实现和测试证据，完成相关文档对齐。
2. 比较历次版本的有效 data/API 契约，核对继承来源、字段和接口变更、迁移/兼容性及契约测试；冲突或缺失项未解决时保持 active 并报告。
3. 预先检查 vN+1 目录及索引没有冲突；有冲突时报告，不覆盖已有文件，也不部分切换。
4. 对齐通过后，将 docs/spec/versions/vN 改名为 docs/spec/versions/vN-finished，修复所有受影响的显式引用。
5. 创建 docs/spec/versions/vN+1/；编辑本 README.md：将 vN 标记为 finished、路径改为 vN-finished/，新增或更新 vN+1 为 active，设置 current_version: vN+1，并记录继承的 data/API 实际路径。本版需求与任务待范围明确后编写。
6. 若用户明确要求只结束、不创建下一版，则跳过第 5 步，并设置 current_version: null。
```

## 单独开启 Version 的步骤（仅在用户明确要求时）

核对版本号和已有索引；若其他版本仍为 active，先报告冲突，不擅自结束。否则创建指定版本目录，将其标记为 active，设置 `current_version` 为该版本；列出其继承的最近有效 `data.md` / `api.md` 路径及本版变更。所有跨版本引用都使用清单中的实际目录路径。
