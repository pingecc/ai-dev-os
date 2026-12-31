# AI Dev OS

AI Dev OS 是个人 AI 工程操作系统。它不是普通文档库，而是给 AI 使用的开发工作底座：通过统一约定，让 AI 在开发前先查阅相关实践，在开发中遵循工程原则，在交付时说明风险与验证结果，并把新经验继续沉淀回仓库。

## 目录结构

```text
ai-dev-os/
├── README.md
├── AGENTS.md
├── index.md
└── practices/
    ├── backend/
    │   └── template.md
    ├── frontend/
    │   └── template.md
    ├── testing/
    │   └── template.md
    ├── product/
    │   └── template.md
    └── skills/
        └── template.md
```

## 核心文件

| 文件 | 用途 |
| --- | --- |
| [README.md](README.md) | 项目定位、目录结构和使用方式 |
| [AGENTS.md](AGENTS.md) | 给 AI 的工作约定：查阅流程、通用工程原则、风险提示、实践补充与维护规则 |
| [index.md](index.md) | 实践总索引：按领域定位模板和具体实践 |
| `practices/<领域>/template.md` | 创建该领域新实践时使用的统一模板 |

当前五个领域分别是后端（`backend`）、前端（`frontend`）、测试（`testing`）、产品（`product`）和 AI 技能（`skills`）。各领域目前只有模板；后续形成的具体实践放在对应目录中，并登记到 `index.md`。

## 使用方式

### 让 AI 基于本仓库开发

在项目任务中明确要求 AI 先读仓库约定，例如：

> 请先阅读本仓库的 `AGENTS.md` 和 `index.md`，找到与本次任务相关的 `practices/` 文档，说明将遵循的关键约束与风险，再开始开发；交付前给出验证结果。

AI 的预期工作流程：

1. 阅读 `AGENTS.md`，确认通用工程原则和交付要求。
2. 在 `index.md` 定位任务涉及的领域，阅读对应的具体实践。
3. 开发前说明采用的实践、关键约束和风险；高风险或关键信息缺失时先确认。
4. 按实践完成开发与验证，并如实报告结果。
5. 现有实践不足时，按对应 `template.md` 提出补充建议；经确认后沉淀文档并登记到 `index.md`。

### 沉淀一条新实践

1. 复制对应领域的 `template.md`，创建 `practices/<领域>/<kebab-case>.md`（例如 `practices/backend/transaction-boundaries.md`）。
2. 填写适用场景、常见问题、推荐做法、示例、注意事项 / 风险和相关实践，并补充该领域需要的检查清单。
3. 将文档状态设为“草稿”，更新“最后更新”日期。
4. 在 `index.md` 对应领域下，把“待补充”替换为实践链接和一句话摘要。
5. 评审通过后将状态改为“已评审”；内容变更时同步更新索引、相关链接和日期。

### 日常维护

- `AGENTS.md` 管规则，`index.md` 管索引，`README.md` 管概览，避免在多处重复维护同一内容。
- 模板保持通用；具体实践和示例放在各自的文档中。
- 需要新增领域时，先确认领域边界，再创建 `practices/<新领域>/`、对应模板和索引条目。
- 过期实践标记为“已废弃”并指向替代文档，不要直接删除仍被引用的内容。
- 不要提交密钥、令牌或个人敏感信息；使用 Git 记录仓库的持续演进。
