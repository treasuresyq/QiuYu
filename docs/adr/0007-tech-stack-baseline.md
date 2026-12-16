# 全局技术栈基线（参考 OpenDot）

技术栈沿用既有项目 OpenDot 的成熟基线：前端 React 19 + Vite + TypeScript + Tailwind CSS 4 + shadcn/Radix + Zustand；后端 Node.js 22+ + TypeScript + Hono + SQLite（better-sqlite3）；AI 层用 Pi（@earendil-works/pi-ai / pi-coding-agent）与 Pi Durable（会话持久化、续跑、幂等）；自托管，Docker 仅用于可选的 Agent 执行隔离，Electron 仅作为后续 Desktop Shell。

范围决策：多用户 + 权限要做（数据按用户隔离）；三方渠道首版不做、仅保留架构接口；商业化计费做成可关闭的骨架（不接支付、不真实收费）；Agent Runner 容器首版不做（陪伴首版不跑代码工具），后续再补。

## Considered Options

- 换用其他前端/后端框架：与既有项目不同构，学习与演示成本更高，且无收益。
- 首版即接三方渠道：入口是 Web，渠道是重资产，会拖慢核心假设验证。
- 首版即做真实计费：与"当前不做商业化"冲突。
