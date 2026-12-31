# 实践索引

按领域查找模板和具体实践。`template.md` 仅用于创建新实践；AI 工作规则见 [AGENTS.md](AGENTS.md)。

## 后端（backend）

[模板](practices/backend/template.md) · 接口、领域逻辑、数据库、缓存、消息、后台任务、事务与一致性。

- [事务提交成功后再发送消息](practices/backend/transaction-commit-then-send-message.md) — 提交后发送消息的时机、可靠性边界与 Spring/Outbox 做法。

## 前端（frontend）

[模板](practices/frontend/template.md) · 页面、组件、交互、状态、表单、可访问性、性能。

- 暂无。

## 测试（testing）

[模板](practices/testing/template.md) · 测试设计、自动化、回归、测试数据、稳定性。

- 暂无。

## 产品（product）

[模板](practices/product/template.md) · 需求、范围、验收、指标、变更。

- 暂无。

## AI 技能（skills）

[模板](practices/skills/template.md) · AI 工作流、触发、工具编排、权限、输出。

- 暂无。

## 登记

新实践放到 `practices/<领域>/<kebab-case>.md`，在对应领域下追加 `- [标题](相对路径) — 一句话摘要`；首个实践替换“暂无”。状态与补充流程见 [AGENTS.md](AGENTS.md)。
