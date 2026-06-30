# 创次元到蜂鸟 ERP 图库端到端联调记录

验证时间：2026-06-30

## 结论

创次元生成图到蜂鸟 ERP 图库上传的端到端链路已跑通。

完整链路：

```text
创次元创建生图任务
-> 查询创次元任务结果 Base64
-> 将 Base64 包装为 data:image/png;base64,...
-> 调蜂鸟 gallery.picture.upload
-> 蜂鸟默认图库入库成功
-> 用 picture_id 可查询详情和获取原图 URL
```

这意味着插件 MVP 的核心闭环已经具备工程可行性。

## 本次验证结果

### 创次元任务

- 创建任务接口：`POST /v1/images/generations`
- 查询结果接口：`GET /v1/query/images/getBase64Info/{taskId}`
- 任务 ID：`3bbed89c0e4947a78c0cc5e2b9274546`
- 任务状态：`EXECUTE_SUCCESS`
- 本次扣费：`2.5`
- Base64 长度：`2171620`
- 生成图尺寸：`1024 x 1024`

### 蜂鸟上传结果

- 上传接口：`gallery.picture.upload`
- 网关：`https://open.hihumbird.com/api/router`
- 网关状态码：`200`
- 业务状态码：`200`
- 图片 ID：`957248817411981184`
- 图库 ID：`313101`
- 图库名称：`默认图库`
- 分类 ID：`956490632707276672`
- 文件名：`chuangciyuan_e2e_20260630180231`
- 文件格式：`png`
- 图片尺寸：`1024 x 1024`
- 文件大小：`1628715.0`
- 预览图 URL：`https://obs-hm103.hihumbird.com/hm103/protect/20260630/72ea1102801a420a82213164f030ef0e.png?x-image-process=style/s500`

### 蜂鸟回查结果

`gallery.picture.detail` 可通过 GET 查询到上传图片详情。

`gallery.picture.download` 可通过 POST 获取原图签名 URL。

注意：`original_url` 带签名和过期时间，不应长期保存为唯一引用。应长期保存 `picture_id`。

## 请求链路

### 1. 创建创次元生图任务

```http
POST https://api.chcyai.com/v1/images/generations
Authorization: Bearer <CHUANGCIYUAN_API_KEY>
Content-Type: application/json
```

请求体：

```json
{
  "schema": "basic",
  "prompt": "simple black star icon on transparent background, clean vector style",
  "aspectRatioId": 0,
  "resolutionRatioId": 0,
  "fileName": "chcyai_hihumbird_e2e_test_20260630180231.png"
}
```

响应：

```json
{
  "data": "3bbed89c0e4947a78c0cc5e2b9274546",
  "requestId": "req_0e4525790ace4b30ad2645d9af87258b",
  "status": "REQUEST_SUCCESS"
}
```

### 2. 查询创次元结果 Base64

```http
GET https://api.chcyai.com/v1/query/images/getBase64Info/3bbed89c0e4947a78c0cc5e2b9274546
Authorization: Bearer <CHUANGCIYUAN_API_KEY>
```

响应结构：

```json
{
  "data": {
    "deductibleAmount": 2.5,
    "orderStatus": "EXECUTE_SUCCESS",
    "base64": "<base64>"
  },
  "status": "REQUEST_SUCCESS"
}
```

### 3. 上传到蜂鸟图库

```http
POST https://open.hihumbird.com/api/router
x-api-key: <HIHUMBIRD_API_KEY>
Content-Type: application/json
```

请求体：

```json
{
  "api_type": "gallery.picture.upload",
  "gallery_id": 313101,
  "category_id": 956490632707276672,
  "code": "CHCYAI_E2E_20260630180231",
  "image_name": "chuangciyuan_e2e_20260630180231.png",
  "image_data": "data:image/png;base64,<base64>",
  "names": [
    {
      "lang": "zh",
      "description": "创次元端到端联调生成图"
    },
    {
      "lang": "en",
      "description": "CHCYAI end-to-end generated image"
    }
  ],
  "keywords": [
    {
      "lang": "zh",
      "description": "创次元,蜂鸟ERP,端到端联调"
    }
  ]
}
```

响应摘要：

```json
{
  "code": 200,
  "result": {
    "result_code": 200,
    "msg": "成功",
    "data": {
      "picture_id": "957248817411981184",
      "gallery_id": "313101",
      "category_id": "956490632707276672",
      "file_name": "chuangciyuan_e2e_20260630180231",
      "file_ext": "png",
      "width": 1024,
      "height": 1024,
      "size": "1628715.0"
    }
  }
}
```

## 插件实现建议

### 优先使用 Base64 链路

建议 MVP 采用：

```text
创次元 getBase64Info -> 蜂鸟 image_data
```

而不是：

```text
创次元 tempUrl -> 下载图片 -> 转 Base64 -> 蜂鸟 image_data
```

原因：

- 少一次图片下载请求。
- 避免临时 URL 过期或跨域访问问题。
- 与蜂鸟上传接口的 `image_data` 字段天然匹配。

### 轮询策略

创次元任务查询时应判断：

- `status === "REQUEST_SUCCESS"`
- `data.orderStatus === "EXECUTE_SUCCESS"`
- `data.base64` 存在

建议轮询：

- 间隔：3-6 秒。
- 超时：2-5 分钟，按任务类型区分。
- 失败：若 `REQUEST_FAILED` 或 `EXECUTE_ERROR`，立即停止并展示错误。

### 蜂鸟响应判断

蜂鸟需要同时判断两层状态：

- 外层 `code === 200`
- 内层 `result.result_code === 200`

### ID 类型

蜂鸟 ID 必须按字符串处理，避免 JavaScript Number 精度问题。

需要按字符串处理的字段：

- `picture_id`
- `gallery_id`
- `category_id`
- `id`

### 上传记录建议保存字段

插件或后端至少保存：

```ts
type ErpUploadRecord = {
  provider: "hihumbird";
  taskId: string;
  pictureId: string;
  galleryId: string;
  categoryId?: string;
  code: string;
  fileName: string;
  fileExt: string;
  width: number;
  height: number;
  size: string;
  previewUrl?: string;
  uploadedAt: string;
};
```

### 安全注意

本次验证使用的 API Key 不应写入前端源码或提交到仓库。插件实际实现时：

- 用户在 Options 页面自行录入 Key。
- 本地保存时至少做基础加密/混淆。
- 日志中不得打印完整 Key。
- 上传调试时不得打印完整 Base64。

## 下一步

可以开始进入插件 MVP 设计和实现，优先级建议：

1. 配置页：保存创次元 Key、蜂鸟 Key。
2. 蜂鸟连接测试：调用 `gallery.picture.search`。
3. 创次元生图表单：最小支持 prompt、比例、分辨率。
4. 任务轮询：拿 Base64。
5. 上传蜂鸟：调用 `gallery.picture.upload`。
6. 上传记录：保存 `picture_id` 和 `file_url`。

