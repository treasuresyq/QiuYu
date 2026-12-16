# 聆屿 · 多关系陪伴

一个自托管式、多关系 AI 陪伴产品 / 平台（作品集项目，面向投递与演示）。

## 产品

- 一角色一关系的多关系模组：心动信号 / 最佳损友 / 元气幼崽 / 时光摆渡
- 首版 Web：4 个预设角色（四模组各 1）、纯文字、关系阶段、角色状态、主动消息
- 三层陪伴记忆（用户级 / 角色级 / 会话级），可见可删（记忆星图）
- 合规：风险干预（温柔引导式开导）+ 青少年保护

## 技术栈

- 前端 React 19 + Vite + TypeScript + Tailwind CSS 4 + shadcn/Radix + Zustand
- 后端 Node.js 22+ + TypeScript + Hono + SQLite
- AI：Pi（pi-ai / pi-coding-agent）+ Pi Durable
- 记忆：sqlite-vec 向量 + FTS5 混合检索；第二版加 Rerank + 时序图谱
- 自托管；多用户 + 权限；计费骨架（可关闭，不接支付）

## 文档

- 术语：`GLOSSARY.md`
- 决策：`docs/adr/`（0001–0011）
- 路线：`docs/product-roadmap.md`
- 工程技能配置：`docs/agents/`
