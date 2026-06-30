# 接口契约草案

本文档定义插件、创次元 API、ERP Adapter 之间的接口草案。字段命名暂按 TypeScript 风格，后续可按实际后端规范调整。

## 插件配置模型

```ts
type ExtensionConfig = {
  chuangciyuan: {
    apiBaseUrl: string;
    apiKey: string;
  };
  erp: {
    type: "fangguo" | "humbird" | "custom";
    apiBaseUrl: string;
    apiKey: string;
    defaultLibraryId?: string;
  };
  upload: {
    defaultNameTemplate: string;
    includePromptMetadata: boolean;
    blockHighRiskCopyright: boolean;
  };
};
```

## 创次元 API

### 测试连接

`GET /v1/me`

响应：

```json
{
  "userId": "user_123",
  "name": "Demo User",
  "plan": "pro",
  "remainingCredits": 1000
}
```

### 创建 AI 任务

`POST /v1/ai/tasks`

请求：

```json
{
  "type": "text_to_image",
  "inputs": {
    "prompt": "vintage floral print for oversized t-shirt",
    "negativePrompt": "low quality, blurry",
    "referenceImageUrl": null,
    "maskImageUrl": null
  },
  "options": {
    "width": 1024,
    "height": 1024,
    "count": 4,
    "style": "pod-print",
    "transparentBackground": true
  },
  "metadata": {
    "source": "browser_extension",
    "erpType": "fangguo"
  }
}
```

任务类型建议：

- `text_to_image`：纯 AI 生图。
- `image_variation`：图裂变。
- `print_extract`：印花提取。
- `inpaint`：局部改图。
- `copyright_check`：侵权检测。

响应：

```json
{
  "taskId": "task_123",
  "status": "queued"
}
```

### 查询任务

`GET /v1/ai/tasks/{taskId}`

响应：

```json
{
  "taskId": "task_123",
  "type": "text_to_image",
  "status": "succeeded",
  "progress": 100,
  "outputs": [
    {
      "assetId": "asset_001",
      "url": "https://cdn.example.com/asset_001.png",
      "width": 1024,
      "height": 1024,
      "mimeType": "image/png",
      "sha256": "..."
    }
  ],
  "usage": {
    "credits": 12
  },
  "error": null
}
```

### 侵权检测响应

```json
{
  "taskId": "task_456",
  "status": "succeeded",
  "result": {
    "riskLevel": "low",
    "score": 0.12,
    "signals": [
      {
        "type": "trademark",
        "label": "No obvious trademark detected",
        "confidence": 0.92
      }
    ],
    "suggestion": "可作为低风险素材使用，仍建议人工复核热门 IP 元素。"
  }
}
```

## ERP Adapter 统一接口

### 测试连接

```ts
type TestConnectionResult = {
  ok: boolean;
  accountName?: string;
  message?: string;
};
```

### 获取素材库

```ts
type ErpLibrary = {
  id: string;
  name: string;
  parentId?: string;
  path?: string;
  writable: boolean;
};
```

### 上传素材

```ts
type UploadAssetInput = {
  libraryId: string;
  file: Blob;
  fileName: string;
  mimeType: "image/png" | "image/jpeg" | "image/webp";
  metadata: {
    source: "chuangciyuan";
    prompt?: string;
    taskId?: string;
    copyrightRiskLevel?: "low" | "medium" | "high" | "unknown";
    tags?: string[];
  };
};
```

响应：

```ts
type ErpAsset = {
  id: string;
  name: string;
  url?: string;
  libraryId: string;
  createdAt?: string;
  raw?: unknown;
};
```

## ERP 方果/蜂鸟适配待确认项

每个 ERP 至少需要拿到以下信息：

- API 文档。
- 鉴权方式：API Key、Token、签名、OAuth 或 Cookie。
- 素材库列表接口。
- 文件上传接口。
- 上传文件字段名。
- 元数据字段支持情况。
- 上传大小限制。
- 图片格式限制。
- 是否支持跨域请求。
- API 调用频率限制。
- 是否有测试环境。

## 上传命名规则

默认模板：

```text
{date}_{function}_{prompt_slug}_{index}
```

示例：

```text
20260630_text2img_vintage_floral_tshirt_01.png
```

支持变量：

- `{date}`
- `{time}`
- `{function}`
- `{prompt_slug}`
- `{task_id}`
- `{index}`
- `{risk_level}`

## 错误码建议

```ts
type ExtensionErrorCode =
  | "CHUANGCIYUAN_AUTH_FAILED"
  | "CHUANGCIYUAN_TASK_FAILED"
  | "ERP_AUTH_FAILED"
  | "ERP_LIBRARY_NOT_FOUND"
  | "ERP_UPLOAD_FAILED"
  | "IMAGE_DOWNLOAD_FAILED"
  | "COPYRIGHT_HIGH_RISK_BLOCKED"
  | "NETWORK_ERROR"
  | "UNKNOWN_ERROR";
```

