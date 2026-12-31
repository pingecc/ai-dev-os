# AI Dev OS

个人 AI 工程操作系统：把开发中重复使用的判断和做法写成 AI 可直接查阅、执行的实践，并在使用中持续更新。

## 目录

```text
ai-dev-os/
├── README.md        # 项目概览
├── VISION.md        # 愿景与优化判据
├── AGENTS.md        # AI 工作约定
├── index.md         # 实践索引
└── practices/
    ├── backend/     # 后端
    ├── frontend/    # 前端
    ├── testing/     # 测试
    ├── product/     # 产品
    └── skills/      # AI 技能
```

每个领域目录都有 `template.md`；具体实践放在同目录，并登记在 [index.md](index.md)。

## 文档职责

| 文档 | 职责 |
| --- | --- |
| [VISION.md](VISION.md) | 长期方向、优化判据和非目标 |
| [AGENTS.md](AGENTS.md) | AI 开工前读什么、如何开发与交付、如何补充和维护实践 |
| [index.md](index.md) | 按领域查找模板和具体实践 |
| `practices/<领域>/template.md` | 新实践的填写模板 |
| `practices/<领域>/<kebab-case>.md` | 具体实践正文 |

## 使用

- **让 AI 开发：** 要求 AI 先读 `AGENTS.md` 和 `index.md`，查阅相关实践后再开始。
- **新增实践：** 复制对应领域的 `template.md`，填写后在 `index.md` 登记；状态和维护流程见 `AGENTS.md`。
- **优化仓库：** 先按 `VISION.md` 的判据取舍，再按 `AGENTS.md` 的流程执行。
