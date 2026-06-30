# 蜂鸟 ERP 图库 API 验证记录

验证时间：2026-06-30

## 结论

蜂鸟 ERP 图库 API 已跑通核心链路：

1. 查询图片列表。
2. 上传图片到默认图库/分类。
3. 查询上传图片详情。
4. 获取上传图片原图下载 URL。

这说明插件 MVP 中“创次元生成图上传到蜂鸟 ERP 图库”的主链路成立。

## API 调用规范

统一网关：

```text
https://open.hihumbird.com/api/router
```

请求头：

```text
x-api-key: <商家后台创建的 api key>
content-type: application/json
```

公共参数：

```json
{
  "api_type": "gallery.picture.upload"
}
```

## 已验证接口

### 1. 图片列表

接口：

```text
gallery.picture.search
```

方法：

```text
POST
```

请求：

```json
{
  "api_type": "gallery.picture.search",
  "page": 1,
  "page_size": 1
}
```

验证结果：

- 网关 `code`: `200`
- 业务 `result_code`: `200`
- 当前测试账号可访问图片总数：`9893`
- 默认图库 ID：`313101`
- 默认图库名称：`默认图库`
- 默认分类 ID：`956490632707276672`

### 2. 图片上传

接口：

```text
gallery.picture.upload
```

方法：

```text
POST
```

请求示例：

```json
{
  "api_type": "gallery.picture.upload",
  "gallery_id": 313101,
  "category_id": 956490632707276672,
  "code": "CHCYAI_TEST_20260630173445",
  "image_name": "chcyai_test_20260630173445.png",
  "image_data": "data:image/png;base64,...",
  "names": [
    {
      "lang": "zh",
      "description": "创次元ERP接口测试图"
    },
    {
      "lang": "en",
      "description": "CHCYAI ERP API test image"
    }
  ],
  "keywords": [
    {
      "lang": "zh",
      "description": "创次元,ERP,接口测试"
    }
  ]
}
```

验证结果：

- 网关 `code`: `200`
- 业务 `result_code`: `200`
- 新图片 ID：`957234845036085120`
- 图片 URL：返回的是带 `x-image-process=style/s500` 的预览图 URL
- 图片尺寸：`1 x 1`
- 图片大小：`68.0` 字节

### 3. 图片详情

接口：

```text
gallery.picture.detail
```

方法：

```text
GET
```

请求：

```text
https://open.hihumbird.com/api/router?api_type=gallery.picture.detail&id=957234845036085120
```

验证结果：

- 网关 `code`: `200`
- 业务 `result_code`: `200`
- 能正确返回上传图片的 `gallery_id`、`category_id`、`file_name`、`file_url`、`names`、`keywords`

注意：

- 该接口用 `POST` 会返回业务错误：

```json
{
  "result_code": 1001,
  "msg": "请求方法: POST 不支持，当前支持方法: [GET]"
}
```

插件适配时必须按接口文档区分 GET/POST。

### 4. 原图下载

接口：

```text
gallery.picture.download
```

方法：

```text
POST
```

请求：

```json
{
  "api_type": "gallery.picture.download",
  "ids": [957234845036085120]
}
```

验证结果：

- 网关 `code`: `200`
- 业务 `result_code`: `200`
- 返回 `original_url`
- `original_url` 是带签名和过期时间的原图 URL

## 适配建议

### 上传链路

插件 MVP 推荐使用以下链路：

```text
创次元结果 Base64 -> gallery.picture.upload.image_data -> 蜂鸟默认图库
```

原因：

- 蜂鸟上传接口要求 `image_data` 为 Base64。
- 创次元多数结果查询接口支持 `getBase64Info`。
- 该方式不依赖蜂鸟服务器访问创次元临时 URL。

### 图库/分类选择

当前可从 `gallery.picture.search` 返回结果中推断可用 `gallery_id` 和 `category_id`。

但这不是理想方案。后续最好补充或获取：

- 图库列表接口。
- 分类列表接口。

若蜂鸟没有单独开放列表接口，MVP 可以：

- 默认不传 `gallery_id` 和 `category_id`，让系统写入默认图库。
- 或使用最近一次 `search` 结果中的默认图库/分类作为推荐目标。

### 响应结构处理

蜂鸟返回有两层状态：

```json
{
  "code": 200,
  "msg": "Success",
  "request_id": "...",
  "result": {
    "result_code": 200,
    "msg": "成功",
    "data": {}
  }
}
```

插件必须同时判断：

- 外层 `code === 200`
- 内层 `result.result_code === 200`

不能只判断 HTTP 状态或外层 `code`。

### ID 类型

蜂鸟返回的 ID 很大，例如：

```text
957234845036085120
```

前端和插件中应统一按字符串处理，避免 JavaScript Number 精度丢失。

### 图片 URL

- `file_url` 通常是预览图，可能带 `x-image-process=style/s500`。
- `original_url` 是原图签名 URL，有过期时间。
- 上传成功后应保存 `picture_id`，不要长期依赖 `original_url`。

## MVP 可用结论

蜂鸟 ERP 图库侧已具备插件 MVP 所需能力：

- 可查。
- 可传。
- 可回查。
- 可取原图 URL。

下一步可以进入创次元 API 联调：

1. 调创次元生成或处理图片。
2. 获取结果 Base64。
3. 将 Base64 写入蜂鸟 `gallery.picture.upload`。
4. 保存蜂鸟返回的 `picture_id` 和 `file_url`。

