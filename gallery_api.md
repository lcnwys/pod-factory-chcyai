# 图库图片接口文档

## 目录

* [图片列表](#图片列表)
* [图片详情](#图片详情)
* [图片上传](#图片上传)
* [原图下载](#原图下载)

---

# 图片列表

## 接口说明

搜索图库中的图片，支持多维度筛选条件，返回分页的图片列表。

## 接口类型

```text
gallery.picture.search
```

## 请求方法

```http
POST
```

## 请求参数

| 参数名              | 类型      | 是否必填 | 说明                                                                           |
| ---------------- | ------- | ---: | ---------------------------------------------------------------------------- |
| gallery_ids      | Array   |    否 | 图库 ID 列表，为空时查询所有可用图库                                                         |
| category_id      | Long    |    否 | 图片分类 ID                                                                      |
| lang             | String  |    否 | 语言，影响 `picture_name`、`picture_label` 参数，默认中文。可选值：`zh`、`zh_TW`、`en`、`th`、`ja` |
| created_user_ids | Array   |    否 | 创建人 / 上传人 ID 列表                                                              |
| picture_name     | String  |    否 | 图片名称                                                                         |
| picture_label    | String  |    否 | 图片关键词                                                                        |
| ids              | Array   |    否 | 图片 ID 列表，最多 200 个                                                            |
| codes            | Array   |    否 | 图片编码列表，最多 200 个                                                              |
| ai_workflow_ids  | Array   |    否 | 工作流任务 ID 列表，最多 200 个                                                         |
| source           | Integer |    否 | 图片来源，`1`：普通；`2`：AI                                                           |
| drawing_type     | Integer |    否 | 绘图类型：`1` 图生图；`2` 文生图；`3` 擦除；`5` 替换；`6` 四方连续图；`7` 艺术字；`12` 高清放大；`20` 提取印花     |
| width_range      | Object  |    否 | 图片宽度范围                                                                       |
| height_range     | Object  |    否 | 图片高度范围                                                                       |
| created_range    | Object  |    否 | 创建时间范围                                                                       |
| file_exts        | Array   |    否 | 图片格式列表                                                                       |
| dimension_tags   | Array   |    否 | 维度标签集                                                                        |
| sorts            | Array   |    否 | 排序规则                                                                         |
| page             | Integer |    否 | 页码，默认 `1`                                                                    |
| page_size        | Integer |    否 | 每页数量，默认 `20`                                                                 |

## width_range / height_range 对象说明

| 参数名  | 类型      | 是否必填 | 说明  |
| ---- | ------- | ---: | --- |
| from | Integer |    否 | 最小值 |
| to   | Integer |    否 | 最大值 |

## created_range 对象说明

| 参数名  | 类型     | 是否必填 | 说明                            |
| ---- | ------ | ---: | ----------------------------- |
| from | String |    否 | 开始时间，格式：`yyyy-MM-dd HH:mm:ss` |
| to   | String |    否 | 结束时间，格式：`yyyy-MM-dd HH:mm:ss` |

## dimension_tags 数组元素说明

| 参数名          | 类型     | 是否必填 | 说明    |
| ------------ | ------ | ---: | ----- |
| dimension_id | Long   |    是 | 维度 ID |
| tag          | String |    是 | 标签名称  |

## sorts 数组元素说明

| 参数名       | 类型      | 是否必填 | 说明                            |
| --------- | ------- | ---: | ----------------------------- |
| sort_by   | String  |    是 | 排序字段，如：`created`、`modified` 等 |
| sort_type | Integer |    是 | 排序类型，`1`：升序；`2`：降序            |

## 请求示例

```json
{
  "gallery_ids": [660],
  "page": 1,
  "page_size": 2
}
```

## 响应参数

| 参数名       | 类型      | 说明   |
| --------- | ------- | ---- |
| total     | Long    | 总记录数 |
| page      | Integer | 当前页码 |
| page_size | Integer | 每页数量 |
| data      | Array   | 图片列表 |

## data 数组元素说明

| 参数名             | 类型         | 说明                            |
| --------------- | ---------- | ----------------------------- |
| id              | Long       | 图片 ID                         |
| gallery_id      | Long       | 图库 ID                         |
| gallery_name    | String     | 图库名称                          |
| category_id     | Long       | 分类 ID                         |
| file_name       | String     | 图片名称，不带后缀                     |
| file_ext        | String     | 图片后缀                          |
| file_url        | String     | 图片 URL                        |
| width           | Integer    | 图片宽度                          |
| height          | Integer    | 图片高度                          |
| size            | BigDecimal | 图片大小，单位：字节                    |
| created         | String     | 创建时间，格式：`yyyy-MM-dd HH:mm:ss` |
| modified        | String     | 更新时间，格式：`yyyy-MM-dd HH:mm:ss` |
| code            | String     | 图片编码                          |
| names           | Array      | 多语言图片名称列表                     |
| keywords        | Array      | 多语言图片关键字列表                    |
| created_user_id | Long       | 创建用户 ID                       |

## names / keywords 响应元素说明

| 参数名         | 类型     | 说明                                   |
| ----------- | ------ | ------------------------------------ |
| lang        | String | 语言编码，可选值：`zh`、`zh_TW`、`en`、`th`、`ja` |
| description | String | 名称 / 关键字内容                           |

## 成功响应示例

```json
{
  "result_code": 200,
  "msg": "成功",
  "data": {
    "total": 5915,
    "page": 1,
    "page_size": 2,
    "list": [
      {
        "id": "906473564184516608",
        "gallery_id": "660",
        "gallery_name": "Snow",
        "category_id": "540288072479152128",
        "file_name": "906387644076857344",
        "file_ext": "jpg",
        "file_url": "https://obs-xxx.com/fat103/protect/2f35e8cca31e45259cba4c2405c39100/d828ae5978244b7c8d854e2eaeabda4e.jpg",
        "width": 375,
        "height": 500,
        "size": "38645.00",
        "created": 1776760870000,
        "modified": 1776760875000,
        "code": "906387644076857344",
        "names": null,
        "keywords": null,
        "created_user_id": "207001"
      },
      {
        "id": "906431082923038720",
        "gallery_id": "660",
        "gallery_name": "Snow",
        "category_id": "540288072479152128",
        "file_name": "I8mketmppsd0ie",
        "file_ext": "jpeg",
        "file_url": "https://obs-xxx.com/fat103/protect/d4105644f8744e42825970637696c398/51122e57fbb048d0a77e38c33a4490c9.jpeg",
        "width": 2096,
        "height": 1414,
        "size": "2673557.00",
        "created": 1776755805000,
        "modified": 1776755809000,
        "code": "I8mketmppsd0ie",
        "names": null,
        "keywords": null,
        "created_user_id": "207001"
      }
    ]
  }
}
```

## 失败响应示例

```json
{
  "result_code": 10050006,
  "msg": "数据权限异常",
  "data": null
}
```

## 异常码

|      异常码 | 异常信息   |
| -------: | ------ |
| 10050001 | 数据权限错误 |

---

# 图片详情

## 接口说明

根据图片 ID 查询图片详细信息，返回图片的完整信息。

## 接口类型

```text
gallery.picture.detail
```

## 请求方法

```http
GET
```

## 请求参数

| 参数名 | 类型   | 是否必填 | 说明    |
| --- | ---- | ---: | ----- |
| id  | Long |    是 | 图片 ID |

## 响应参数

| 参数名             | 类型         | 说明                            |
| --------------- | ---------- | ----------------------------- |
| id              | Long       | 图片 ID                         |
| gallery_id      | Long       | 图库 ID                         |
| gallery_name    | String     | 图库名称                          |
| category_id     | Long       | 分类 ID                         |
| file_name       | String     | 图片名称，不带后缀                     |
| file_ext        | String     | 图片后缀                          |
| file_url        | String     | 图片 URL                        |
| width           | Integer    | 图片宽度                          |
| height          | Integer    | 图片高度                          |
| size            | BigDecimal | 图片大小，单位：字节                    |
| created         | String     | 创建时间，格式：`yyyy-MM-dd HH:mm:ss` |
| modified        | String     | 更新时间，格式：`yyyy-MM-dd HH:mm:ss` |
| code            | String     | 图片编码                          |
| names           | Array      | 多语言图片名称列表                     |
| keywords        | Array      | 多语言图片关键字列表                    |
| created_user_id | Long       | 创建用户 ID                       |

## names / keywords 数组元素说明

| 参数名         | 类型     | 说明                                   |
| ----------- | ------ | ------------------------------------ |
| lang        | String | 语言编码，可选值：`zh`、`zh_TW`、`en`、`th`、`ja` |
| description | String | 名称 / 关键字内容                           |

## 成功响应示例

```json
{
  "result_code": 200,
  "msg": "成功",
  "data": {
    "id": "906473564184516608",
    "gallery_id": "660",
    "gallery_name": "Snow",
    "category_id": "540288072479152128",
    "file_name": "906387644076857344",
    "file_ext": "jpg",
    "file_url": "https://obs-xxx.com/fat103/protect/2f35e8cca31e45259cba4c2405c39100/d828ae5978244b7c8d854e2eaeabda4e.jpg?x-image-process=style/s500",
    "width": 375,
    "height": 500,
    "size": "38645.0",
    "created": 1776758650000,
    "modified": 1776758655000,
    "code": "906387644076857344",
    "names": [
      {
        "lang": "zh",
        "description": "906387644076857344"
      },
      {
        "lang": "zh_TW",
        "description": "906387644076857344"
      },
      {
        "lang": "en",
        "description": "906387644076857344"
      },
      {
        "lang": "th",
        "description": null
      },
      {
        "lang": "ja",
        "description": null
      }
    ],
    "keywords": [
      {
        "lang": "zh",
        "description": null
      },
      {
        "lang": "zh_TW",
        "description": null
      },
      {
        "lang": "en",
        "description": null
      },
      {
        "lang": "th",
        "description": null
      },
      {
        "lang": "ja",
        "description": null
      }
    ],
    "created_user_id": null
  }
}
```

## 失败响应示例

### 图片不存在

```json
{
  "result_code": 10050032,
  "msg": "图片不存在",
  "data": null
}
```

### 数据权限异常

```json
{
  "result_code": 10050006,
  "msg": "数据权限异常",
  "data": null
}
```

## 异常码

|      异常码 | 异常信息   |
| -------: | ------ |
| 10050032 | 图片不存在  |
| 10050006 | 数据权限异常 |

---

# 图片上传

## 接口说明

上传单张图片到指定图库、分类，返回图片 ID 和文件路径。

## 接口类型

```text
gallery.picture.upload
```

## 请求方法

```http
POST
```

## 请求参数

| 参数名         | 类型     | 是否必填 | 说明                                         |
| ----------- | ------ | ---: | ------------------------------------------ |
| gallery_id  | Long   |    否 | 图库 ID，不传则使用默认图库                            |
| category_id | Long   |    否 | 图片分类 ID                                    |
| code        | String |    否 | 图片编码，最多 300 个字符                            |
| names       | Array  |    否 | 多语言图片名称列表，最多 100 个                         |
| keywords    | Array  |    否 | 多语言图片关键字列表                                 |
| image_data  | String |    是 | 图片文件 Base64 编码数据，图片最大不超过 25MB，总像素不超过 2.5 亿 |
| image_name  | String |    是 | 原始文件名，包含扩展名                                |

## names / keywords 数组元素说明

| 参数名         | 类型     | 是否必填 | 说明                                   |
| ----------- | ------ | ---: | ------------------------------------ |
| lang        | String |    是 | 语言编码，可选值：`zh`、`zh_TW`、`en`、`th`、`ja` |
| description | String |    是 | 名称 / 关键字内容                           |

## 请求示例

```json
{
  "gallery_id": 660,
  "category_id": 540288072479152128,
  "code": "PIC_001",
  "image_data": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABuYAAAN4CAYAAAA/W15WAAAgAElEQVR4nOy9abQkR3Xv+4/...",
  "image_name": "example.png",
  "names": [
    {
      "lang": "zh",
      "description": "示例图片"
    },
    {
      "lang": "en",
      "description": "Example Image"
    }
  ],
  "keywords": [
    {
      "lang": "zh",
      "description": "风景,自然"
    }
  ]
}
```

## 响应参数

| 参数名          | 类型         | 说明                            |
| ------------ | ---------- | ----------------------------- |
| picture_id   | Long       | 图片 ID                         |
| gallery_id   | Long       | 图库 ID                         |
| gallery_name | String     | 图库名称                          |
| category_id  | Long       | 分类 ID                         |
| file_name    | String     | 图片名称，不带后缀                     |
| file_ext     | String     | 图片后缀                          |
| file_url     | String     | 图片 URL                        |
| width        | Integer    | 图片宽度                          |
| height       | Integer    | 图片高度                          |
| size         | BigDecimal | 图片大小，单位：字节                    |
| created      | String     | 创建时间，格式：`yyyy-MM-dd HH:mm:ss` |
| modified     | String     | 更新时间，格式：`yyyy-MM-dd HH:mm:ss` |
| code         | String     | 图片编码                          |
| names        | Array      | 多语言图片名称列表                     |
| keywords     | Array      | 多语言图片关键字列表                    |

## names / keywords 响应元素说明

| 参数名         | 类型     | 说明                                   |
| ----------- | ------ | ------------------------------------ |
| lang        | String | 语言编码，可选值：`zh`、`zh_TW`、`en`、`th`、`ja` |
| description | String | 名称 / 关键字内容                           |

## 成功响应示例

```json
{
  "result_code": 200,
  "msg": "成功",
  "data": {
    "picture_id": "897837427337467904",
    "file_url": "https://obs-xxx.com/fat103/protect/20260409/6dd56e6e358942.png?x-image-process=style/s500",
    "gallery_id": 123,
    "gallery_name": "默认图库",
    "category_id": 456,
    "file_name": "example",
    "file_ext": "png",
    "width": 1920,
    "height": 1080,
    "size": 524288,
    "created": "2026-04-09 10:30:00",
    "modified": "2026-04-09 10:30:00",
    "code": "PIC_001",
    "names": [
      {
        "lang": "zh",
        "description": "示例图片"
      },
      {
        "lang": "en",
        "description": "Example Image"
      }
    ],
    "keywords": [
      {
        "lang": "zh",
        "description": "风景,自然"
      }
    ]
  }
}
```

## 失败响应示例

```json
{
  "result_code": 1000,
  "msg": "请求参数非法: [imageData], 图片文件数据不能为空!",
  "data": null
}
```

## 异常码

|      异常码 | 异常信息                   |
| -------: | ---------------------- |
| 10050073 | 图片上传失败                 |
| 10050074 | 图片文件大小超过限制，最大支持 25MB   |
| 10050075 | 图片总像素超过限制，最大支持 2.5 亿像素 |

---

# 原图下载

## 接口说明

批量获取图片原图的下载 URL，可根据该 URL 直接下载原图。

## 接口类型

```text
gallery.picture.download
```

## 请求方法

```http
POST
```

## 请求参数

| 参数名 | 类型         | 是否必填 | 说明                       |
| --- | ---------- | ---: | ------------------------ |
| ids | List<Long> |    是 | 图片 ID 列表，最少 1 个，最多 200 个 |

## 请求示例

```json
{
  "ids": [897837427337467904, 897837427337467905]
}
```

## 响应参数

该接口返回 JSON 格式数据，`data` 为图片原图 URL 信息数组。

| 参数名          | 类型     | 说明       |
| ------------ | ------ | -------- |
| id           | Long   | 图片 ID    |
| original_url | String | 图片原图 URL |

## 成功响应示例

```json
{
  "result_code": 200,
  "msg": "成功",
  "data": [
    {
      "id": "906473564184516608",
      "original_url": "http://obs-xxx.com/fat103/protect/2f35e8cca31e45259cba4c2405c39100/d828ae5978244b7c8d854e2eaeabda4e.jpg?AccessKeyId=84N9WxxxxMIUZMW1CDSG&Expires=1777020706&Signature=Hn6kh1adVhupIRKjidcxJ7q6WbI%3D"
    },
    {
      "id": "906431082923038720",
      "original_url": "http://obs-xxx.com/fat103/protect/d4105644f8744e42825970637696c398/51122e57fbb048d0a77e38c33a4490c9.jpeg?AccessKeyId=84N9WMCGxxxUZMW1CDSG&Expires=1777020706&Signature=%2F6J0rnsa45cR1%2FihtnrH68yf5ls%3D"
    }
  ]
}
```

## 失败响应示例

### 图片不存在

```json
{
  "result_code": 10050032,
  "message": "图片不存在",
  "data": null
}
```

## 异常码

|      异常码 | 异常信息        |
| -------: | ----------- |
|     1000 | 请求参数非法      |
| 10050032 | 图片不存在       |
| 10050006 | 数据权限异常      |
| 10050076 | 原图 URL 获取失败 |
