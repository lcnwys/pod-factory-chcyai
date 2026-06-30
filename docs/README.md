# 创次元 POD 工厂 ERP 浏览器插件规格文档

本目录用于沉淀“创次元 AI 能力 x POD 工厂 ERP”的插件化产品方案，目标是把需求从业务设想推进到可评审、可报价、可开发的规格。

## 文档结构

- [product-requirements.md](./product-requirements.md)：产品定位、用户、MVP 范围、核心流程。
- [system-architecture.md](./system-architecture.md)：浏览器插件、创次元平台、ERP API 的系统架构。
- [api-contracts.md](./api-contracts.md)：插件侧、创次元侧、ERP 适配层的接口契约草案。
- [development-plan.md](./development-plan.md)：分阶段开发计划、里程碑、验收标准。
- [risks-and-questions.md](./risks-and-questions.md)：关键风险、商务/技术待确认问题。

## 一句话产品定义

面向无技术集成能力的 POD 工厂和其商家客户，提供一个浏览器插件，把创次元的 AI 生图、图裂变、侵权检测、印花提取、局部改图等能力，直接接入工厂现有 ERP 的素材库和生产流程。

## MVP 原则

第一版不替代 ERP，不重做店铺/订单/生产系统，只做三件事：

1. 用户在插件内完成创次元 AI 创作。
2. 用户管理生成素材、提示词和创作历史。
3. 用户选择目标 ERP 素材库，一键上传可生产图片。

