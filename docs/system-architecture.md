# 系统架构设计

## 推荐技术栈

### 浏览器插件

- Manifest V3。
- TypeScript。
- React + Vite。
- Tailwind CSS + shadcn/ui。
- Chrome Side Panel API。
- IndexedDB：缓存创作历史、提示词、上传记录。
- chrome.storage.local：保存非敏感偏好和加密后的配置。

### 创次元服务端

- Next.js + TypeScript。
- Supabase：用户、组织、任务、素材元数据、合作工厂关系。
- 对象存储：生成图片、源图、临时文件。
- 队列/任务系统：异步生图、检测、上传回调。

### ERP 适配服务

首版可以放在插件内实现适配；当 ERP 数量增多后，建议抽象为独立 Adapter Registry。

- 每个 ERP 一个 Adapter。
- Adapter 负责鉴权、素材库列表、素材上传、素材查询。
- 插件只调用统一接口，不直接感知不同 ERP 的字段差异。

## 总体架构

```mermaid
flowchart LR
  User["POD 商家/设计运营"] --> Extension["浏览器插件"]
  Extension --> LocalStore["本地配置与缓存<br/>chrome.storage + IndexedDB"]
  Extension --> CYC["创次元 API"]
  CYC --> AI["AI 能力服务<br/>生图/裂变/提取/检测/改图"]
  CYC --> AssetStore["创次元对象存储"]
  Extension --> ERPAdapter["ERP Adapter 层"]
  ERPAdapter --> ERP["工厂 ERP API<br/>方果/蜂鸟/其他"]
  ERP --> Library["ERP 素材库/生产素材"]
```

## 插件内部模块

```mermaid
flowchart TB
  Popup["Popup 快捷入口"] --> AppState["共享状态"]
  SidePanel["Side Panel 工作台"] --> AppState
  Options["Options 设置页"] --> Config["配置管理"]
  AppState --> TaskClient["创次元任务客户端"]
  AppState --> PromptManager["提示词管理"]
  AppState --> AssetManager["素材管理"]
  AssetManager --> ERPClient["ERP 统一客户端"]
  ERPClient --> AdapterA["Fangguo Adapter"]
  ERPClient --> AdapterB["Humbird Adapter"]
  ERPClient --> AdapterC["Custom Adapter"]
  Config --> SecretStore["密钥存储"]
```

## 模块说明

### Config Manager

负责：

- 管理创次元 API Key。
- 管理 ERP 类型、Base URL、API Key。
- 管理默认素材库、默认上传参数。
- 提供连接测试。

注意：

- 浏览器插件本地存储不能等同于高安全密钥保险箱。
- MVP 可先本地保存，但需要明确提示用户风险。
- 更稳妥方案是由创次元账号绑定 ERP 凭证，插件只保存短期 Token；但这会提升后端复杂度。

### Chuangciyuan Client

负责：

- 创建 AI 任务。
- 查询任务状态。
- 获取生成结果。
- 获取用户额度/套餐状态。
- 上传原始参考图。

### ERP Unified Client

对插件 UI 暴露统一方法：

- testConnection()
- listLibraries()
- uploadAsset()
- getAsset()
- listAssets()

不同 ERP 的鉴权、字段、文件上传方式由 Adapter 处理。

### Asset Manager

负责：

- 管理创次元生成结果。
- 保存元数据，如提示词、模型、尺寸、生成时间、侵权检测结果。
- 支持批量选择、重命名、标签。
- 记录上传到 ERP 的状态。

### Prompt Manager

负责：

- 保存常用提示词。
- 按 POD 场景分类。
- 从历史任务生成模板。
- 支持变量，如 `{product_type}`、`{theme}`、`{color}`。

## 数据流

### 生图数据流

```mermaid
sequenceDiagram
  participant U as 用户
  participant E as 浏览器插件
  participant C as 创次元 API
  participant A as AI 服务
  participant S as 创次元存储

  U->>E: 输入提示词和参数
  E->>C: 创建 AI 任务
  C->>A: 分发任务
  A->>S: 保存生成图片
  A-->>C: 更新任务完成
  E->>C: 轮询任务状态
  C-->>E: 返回图片 URL 和元数据
  E-->>U: 展示生成结果
```

### 上传 ERP 数据流

```mermaid
sequenceDiagram
  participant U as 用户
  participant E as 浏览器插件
  participant C as 创次元 API/图片源
  participant ERP as ERP API

  U->>E: 选择图片和素材库
  E->>C: 获取图片文件或临时下载 URL
  E->>ERP: 上传文件和元数据
  ERP-->>E: 返回素材 ID/URL
  E-->>U: 展示上传成功
```

## ERP 适配策略

### MVP 适配一个 ERP

优先选择当前愿意合作的工厂正在使用且 API 最开放的 ERP。首版只适配一个 ERP，验证真实成交路径。

### 第二阶段扩展多个 ERP

抽象 Adapter 接口：

```ts
interface ErpAdapter {
  id: string;
  name: string;
  testConnection(config: ErpConfig): Promise<TestConnectionResult>;
  listLibraries(config: ErpConfig): Promise<ErpLibrary[]>;
  uploadAsset(config: ErpConfig, input: UploadAssetInput): Promise<ErpAsset>;
}
```

### 自定义 ERP

对于有标准 HTTP API 但暂未正式适配的 ERP，可提供“自定义接口模式”：

- 配置上传 URL。
- 配置鉴权 Header。
- 配置字段映射。
- 配置响应字段路径。

该模式只建议给内部交付人员使用，不建议直接暴露给普通商家。

## 安全设计

### 密钥

- MVP：本地加密后存储在 chrome.storage.local。
- 推荐增强：使用创次元账号登录，插件获取短期 Token；ERP Key 由创次元后端托管或通过浏览器本地加密保存。
- 不应把 ERP API Key 明文上传到创次元，除非用户明确授权且有数据处理协议。

### 权限

- Manifest host_permissions 仅申请已配置的创次元域名和 ERP 域名。
- 避免申请 `<all_urls>`。
- 图片上传前让用户确认目标 ERP 和素材库。

### 数据

- 创次元生成图和源图可能包含商业素材，需要明确数据保留周期。
- 侵权检测结果应绑定素材记录，便于后续追溯。
- 删除本地历史不一定删除创次元云端文件，需要在 UI 中区分。

## 部署形态

### 插件

- Chrome Web Store 发布公开版或非公开分发版。
- 对合作工厂可以发放带默认 ERP 类型的渠道安装包。

### 创次元后端

- 已有创次元能力优先复用。
- 若没有统一任务 API，需要先包装为插件友好的 API。

### 配置后台

可作为第二阶段：

- 管理合作工厂。
- 管理 ERP Adapter。
- 查看渠道客户使用量。
- 配置默认提示词模板。

