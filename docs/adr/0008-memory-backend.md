# 记忆底座：sqlite-vec 向量 + FTS 关键词混合检索

用户级与角色级陪伴记忆采用 SQLite + sqlite-vec 存储向量，配合 FTS5 关键词检索做混合召回；embedding 使用可配置的 OpenAI 兼容端点（本地模型作为离线 / 隐私场景的可选路径，后置）。会话级（运行态 / 续跑 / 恢复点）由 Pi Durable 承载，不参与向量检索。首版不做 Rerank；第二阶段将"混合召回 + Rerank 精排"作为记忆检索的金牌方案。

## Considered Options

- 仅用 FTS5 关键词（OpenDot 原方案）：缺语义召回，无法支撑"语义 / 关系 / 时序"的陪伴记忆诉求。
- 独立向量库（LanceDB / Qdrant 本地模式）：需额外组件与独立存储，破坏单库 / 单文件的自托管与演示简洁性。
- 首版即上 Rerank：需额外模型 / 服务，非核心假设验证所必需，后置。
