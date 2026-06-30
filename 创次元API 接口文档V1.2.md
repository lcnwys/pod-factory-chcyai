# API 接口文档V1\.2

# API 接口文档

# 开放 API 接口文档 V1\.2

**v1\.2 更新简报**

> 1. 新增「电商套图」功能，支持根据参考图生成多平台（亚马逊/TEMU/SHEIN）电商套图（白底主图 \+ 细节图 \+ 场景图），部分成功按比例退款。
> 
> 2. 新增「标题生成」功能，支持根据参考图生成多语言标题（中文/英文）。
> 
> 3. 新增「侵权检测」功能，检测图片是否存在侵权风险，返回检测结果文本。
> 
> 4. 新增「局部改图」功能，支持对图片指定区域（bounding box）进行局部修改。
> 
> 5. 新增「去水印」功能，自动去除图片水印。
> 
> 6. 新增「风格转换」功能，支持动漫风、街头涂鸦、古装风、刺绣、立体植绒、国潮风等多种风格。
> 
> 7. 新增「AI 融图」功能，支持背景替换、印花融合两种融合模式，需提供两张参考图。
> 
> 8. 新增平台类型、语言类型、风格类型、融图类型等枚举说明（详见「类型信息」）。
> 
> 9. 印花提取、服装提取、3D服装图 新增 品类 字段。
> 
> 10. 印花提取新增 背景色 字段。
> 
> 

## 一、鉴权（Authentication）

### 1\.1 概述

调用开放 API 时，请使用平台为您分配的 **API Key** 进行身份校验。所有需要鉴权的接口均通过标准 HTTP 头传递密钥；

### 1\.2 获取 API Key

API Key 由平台 用户中心 =\> API 接口 =\> 新增API接口  操作申请

### 1\.3 请求头格式

在每次 HTTP 请求头中的取值形如：Authorization: Bearer \<YOUR\_API\_KEY\>（将 \<YOUR\_API\_KEY\> 替换为实际密钥）。

|规则项|说明|
|---|---|
|头名称|Authorization（大小写不敏感，建议与示例一致）|
|取值格式|固定前缀 Bearer \+ **一个半角空格** \+ API Key 字符串|
|前缀写法|Bearer 首字母大写，与常见 REST / OpenAPI 实践一致|

**请求头一览**

|请求头|取值说明|是否必填|
|---|---|---|
|Authorization|Bearer \<YOUR\_API\_KEY\>|是|

### 1\.4 Base URL（服务根地址）

固定域名为： 。

请将下文各接口路径拼接在该根地址之后（例如：https://api\.chcyai\.com/v1/files/uploads）。

### 1\.5 鉴权失败时的表现

当 API Key 缺失、格式不符合要求或已失效时，接口将返回错误响应。请根据 HTTP 状态码与响应体中的 message 排查问题；常见 code 为 PARAM\_ERROR。

|情况|建议处理|
|---|---|
|未携带 Authorization|检查网关、代理或客户端是否剥离了请求头|
|未以 Bearer  开头（含末尾空格）|按 1\.3 节格式完整拼接|
|密钥无效或已停用|在平台核对 Key 是否正确、是否仍启用，必要时重新生成|

### 1\.6 安全建议

- 仅在服务端或受控环境保存 API Key，通过 **HTTPS** 调用本服务。

- 定期轮换密钥；泄露后立即在平台作废并更换。

- 勿在日志、错误上报、截图中输出完整 Key。

## 二、通用响应结构

**成功:**

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|taskId、业务数据，具体见各接口|
|—|requestId|String|请求标识/任务 ID|
|—|status|String|REQUEST\_SUCCESS|

**失败：**

|层级|字段名|类型|说明|
|---|---|---|---|
|—|error|Object|错误信息（含 code、success、taskId 等）|
|—|requestId|String|当前请求标识|
|—|status|String|REQUEST\_FAILED|

## 三、 类型信息

**模式类型 \(schema\)（高阶 / 基础）**

|取值|说明|
|---|---|
|advanced|高阶|
|basic|基础|

部分接口（如打印图、标题生成、侵权检测）不使用 schema 区分模式，以接口说明为准。

支持任务回调的接口可提供 callbackUrl**（非必填）**：不传则不会向该地址推送完成通知；若填写，须为可公网访问的 http 或 https 地址，且不得为本机、内网或未解析主机名等不可用地址（以服务端校验为准）。

**比例类型 \(aspectRatioId\):**

|类型|说明|支持|
|---|---|---|
|0|1:1|高阶、低阶|
|1|4:3|高阶|
|2|3:4|高阶|
|3|4:5|高阶|
|4|5:4|高阶|
|5|9:16|高阶|
|6|16:9|高阶|
|7|21:9|高阶|

**分辨率类型 \(resolutionRatioId\):**

|类型|说明|支持|
|---|---|---|
|0|1K|高阶、低阶|
|1|2K|高阶、低阶|
|2|4K|高阶|

**主体类型\(primaryId\):**

|类型|说明|
|---|---|
|1|通用|
|2|人像|

**背景类型 \(backgroundId\):**

|类型|说明|
|---|---|
|1|黑色|
|2|白色|

**平台类型 \(platform\):**

|取值|说明|
|---|---|
|AMAZON|亚马逊|
|TEMU|TEMU|
|SHEIN|SHEIN|

**语言类型 \(language\):**

|取值|说明|
|---|---|
|zh\-CN|中文|
|en\-US|英文|

**风格类型 \(exampleKey / 风格转换\):**

|取值|说明|
|---|---|
|ANIME\_STYLE|动漫风|
|STREET\_GRAFFITI|街头涂鸦|
|ANCIENT\_COSTUME|古装风|
|EMBROIDERY|刺绣|
|FLOCKING|立体植绒|
|CHINA\_CHIC|国潮风|

**融图类型 \(exampleKey / AI融图\):**

|取值|说明|
|---|---|
|BACKGROUND\_REPLACEMENT|背景替换|
|PATTERN\_FUSION|印花融合|

**电商套图结果图类型 \(type\):**

|类型|说明|
|---|---|
|1|白底主图 \(MAIN\_IMAGE\)|
|2|细节图 \(DETAIL\_IMAGE\)|
|3|场景图 \(SCENE\_IMAGE\)|

**订单状态 \(orderStatus\):**

|类型|说明|
|---|---|
|WAIT / EXECUTE|执行中|
|EXECUTE\_SUCCESS|执行成功|
|EXECUTE\_ERROR|执行失败|

**是否补全 \(isPatternCompleted\):**

|类型|说明|
|---|---|
|0|不补全|
|1|补全|

## 四、 接口说明

### 4\.1 上传文件

- **方法：** POST 

- **路径：** /v1/files/uploads 

- **Content\-Type：** multipart/form\-data（表单字段名：file）

#### 请求参数（表单）

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|file|MultipartFile|是|文件二进制|

#### 响应参数 （200 OK）

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|上传成功后的 fileId（用于下载接口）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|FILE\_NOT\_EXIST|文件不存在|
|401|FILE\_SIZE\_ERROR|文件超出\(最大不能超出5M\)|
|401|FORMAT\_ERROR|上传文件格式错误|

### 4\.2 获取文件下载地址

- **方法：** GET 

- **路径：** /v1/files/downloads/\{fileId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|fileId|String|是|文件 ID（上传接口返回的 data）|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|临时下载 URL|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

### 4\.3 创建生图任务

- **方法：** POST 

- **路径：** /v1/images/generations 

- **Content\-Type：** application/json

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|referenceImageIdList|List\<String\>|条件|原图文件 ID 列表，最多 6 个 （ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrlList|List\<String\>|条件|原图 URL 列表，最多 6 个（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64List|List\<String\>|条件|原图 Base64 列表，最多 6 个（ID/ URL/ Base64 选其一上传）|
|—|prompt|String|是|用户提示词|
|—|aspectRatioId|Integer|否|比例（详见「类型信息」）|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息）|
|—|fileName|String|否|文件名称|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId），用于查询结果|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.3\.1 获取生图结果文件ID

- **方法：** GET 

- **路径：** /v1/query/images/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建任务时返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.3\.2 获取生图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/images/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.3\.3 获取生图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/images/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.4 生成打印图

- **方法：** POST 

- **路径：** /v1/prints/generations 

- **Content\-Type：** application/json

**说明：** 该接口请求体**无需** schema 字段（服务端按基础模式计费）。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|fileName|String|否|文件名称|
|—|referenceImageId|String|条件|原图文件 ID （ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|dpi|Integer|是|DPI \(0\-1200\)|
|—|selectedArea|Object|否|裁剪区域|
|selectedArea|cropX|Integer|否|裁剪左上角 X|
|selectedArea|cropY|Integer|否|裁剪左上角 Y|
|selectedArea|cropW|Integer|否|裁剪宽度|
|selectedArea|cropH|Integer|否|裁剪高度|
|—|imageHeight|Integer|是|图片高度|
|—|imageWidth|Integer|是|图片宽度|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|同 taskId|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.4\.1 获取打印图结果文件ID

- **方法：** GET 

- **路径：** /v1/query/prints/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.4\.2 获取打印图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/prints/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.4\.3 获取打印图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/prints/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.5 创建印花提取任务

- **方法：** POST 

- **路径：** /v1/pattern\-extraction/generations

- **Content\-Type：** application/json

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|否|提示词|
|—|category|String|否|品类|
|—|referenceImageId|String|条件|原图 ID （ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图URL （ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图Base64 （ID/ URL/ Base64 选其一上传）|
|—|fileName|String|否|文件名称|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|isPatternCompleted|Integer|是|是否补全（详见「类型信息」）|

**category**

**backgroundColor**

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.5\.1 获取印花提取结果文件ID

- **方法：** GET 

- **路径：** /v1/query/pattern\-extraction/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.5\.2 获取印花提取结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/pattern\-extraction/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.5\.3 获取印花提取结果 Base64

- **方法：** GET 

- **路径：** /v1/query/pattern\-extraction/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.6 创建图裂变任务

- **方法：** POST 

- **路径：** /v1/fission/generations

- **Content\-Type：** application/json

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|否|提示词|
|—|fileName|String|否|文件名称|
|—|referenceImageId|String|条件|原图 ID （ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|similarity|BigDecimal|是|相似度，0\.01–1|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|aspectRatioId|Integer|是|比例 （详见「类型信息」）|
|—|generatedQuantity|Integer|否|生成数量, 默认1张|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.6\.1 获取图裂变结果文件ID

- **方法：** GET 

- **路径：** /v1/query/fission/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageIds|Array|图裂变 生成图文件 ID 集合|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.6\.2 获取图裂变结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/fission/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrls|Array|图裂变生成图 URL 集合|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.7 创建 AI 变清晰任务

- **方法：** POST 

- **路径：** /v1/becomes\-clear/generations

- **Content\-Type：** application/json

**说明：** 该接口请求体 schema 字段， 暂 仅支持 高阶模式\[ advanced \]。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|referenceImageId|String|条件|原图文件 ID；（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|primaryId|Integer|否|主体类型（详见「类型信息」）|
|—|fileName|String|否|文件名称|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.7\.1 获取 AI 变清晰结果文件ID

- **方法：** GET 

- **路径：** /v1/query/becomes\-clear/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.7\.2 获取 AI 变清晰结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/becomes\-clear/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.7\.3 获取 AI 变清晰结果 Base64

- **方法：** GET 

- **路径：** /v1/query/becomes\-clear/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.8 创建服装上身任务

- **方法：** POST 

- **路径：** /v1/clothing\-upper/generations

- **Content\-Type：** application/json

**说明：** 该接口请求体 schema 字段， 暂 仅支持 高阶模式\[ advanced \]。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|topsReferenceImageId|String|条件|上装：文件 ID（与 URL、Base64 三选一）上装下装必填其中一项|
|—|topsReferenceImageUrl|String|条件|上装 URL|
|—|topsReferenceImageBase64|String|条件|上装 Base64|
|—|bottomsReferenceImageId|String|条件|下装：文件 ID（与 URL、Base64 三选一）上装下装必填其中一项|
|—|bottomsReferenceImageUrl|String|条件|下装 URL|
|—|bottomsReferenceImageBase64|String|条件|下装 Base64|
|—|customTalentFileId|String|条件|自定义模特文件 ID（与 URL、Base64 三选一，均可选）模特图可不填|
|—|customTalentFileUrl|String|条件|自定义模特 URL|
|—|customTalentFileBase64|String|条件|自定义模特 Base64|
|—|customReferenceImageFileId|String|条件|场景/姿势参考：文件 ID（与 URL、Base64 三选一）参考图必填其中一项|
|—|customReferenceImageFileUrl|String|条件|场景/姿势参考 URL|
|—|customReferenceImageFileBase64|String|条件|场景/姿势参考 Base64|
|—|aspectRatioId|Integer|是|比例（详见「类型信息」）|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|fileName|String|否|文件名称|
|—|prompt|String|否|提示词|

**业务约束：** 上装、下装相关字段不能**全部**为空（至少提供上装或下装之一）；自定义场景/姿势参考必须提供一组；具体校验以服务端为准。

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.8\.1 获取服装上身结果文件ID

- **方法：** GET 

- **路径：** /v1/query/clothing\-upper/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.8\.2 获取服装上身结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/clothing\-upper/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.8\.3 获取服装上身结果 Base64

- **方法：** GET 

- **路径：** /v1/query/clothing\-upper/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.9 创建服装去皱任务

- **方法：** POST 

- **路径：** /v1/clothing\-wrinkle\-removal/generations

- **Content\-Type：** application/json

**说明：** 该接口请求体 schema 字段， 暂 仅支持 高阶模式\[ advanced \]。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|aspectRatioId|Integer|是|图片规格（详见「类型信息」）|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|prompt|String|否|提示词|
|—|fileName|String|否|文件名称|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.9\.1 获取服装去皱结果文件ID

- **方法：** GET 

- **路径：** /v1/query/clothing\-wrinkle\-removal/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.9\.2 获取服装去皱结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/clothing\-wrinkle\-removal/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.9\.3 获取服装去皱结果 Base64

- **方法：** GET 

- **路径：** /v1/query/clothing\-wrinkle\-removal/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.10 创建抠头像任务

- **方法：** POST 

- **路径：** /v1/cut\-out\-portrait/generations

- **Content\-Type：** application/json

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|fileName|String|否|文件名称|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.10\.1 获取抠头像结果文件ID

- **方法：** GET 

- **路径：** /v1/query/cut\-out\-portrait/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.10\.2 获取抠头像结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/cut\-out\-portrait/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.10\.3 获取抠头像结果 Base64

- **方法：** GET 

- **路径：** /v1/query/cut\-out\-portrait/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.11 创建 3D 服装图任务

- **方法：** POST 

- **路径：** /v1/clothing\-diagram/generations

- **Content\-Type：** application/json

**说明：** 该接口请求体 schema 字段， 暂 仅支持 基础模式\[ basic \]。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl<br>|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|否|提示词|
|—|category|String|否|品类|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|aspectRatioId|Integer|是|图片规格（详见「类型信息」）|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|exampleId|String|否|示例 ID|
|—|fileName|String|否|文件名称|

**category**

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.11\.1 获取 3D 服装图结果文件ID

- **方法：** GET 

- **路径：** /v1/query/clothing\-diagram/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.11\.2 获取 3D 服装图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/clothing\-diagram/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.11\.3 获取 3D 服装图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/clothing\-diagram/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.12 创建服装提取任务

- **方法：** POST 

- **路径：** /v1/garment\-extractions/generations

- **Content\-Type：** application/json

**说明：** 该接口请求体 schema 字段， 暂 仅支持 基础模式\[ basic \]。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|否|提示词|
|—|category|String|否|品类|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|backgroundId|Integer|是|背景类型，取值 1–2（详见「类型信息」）|
|—|aspectRatioId|Integer|否|比例（详见「类型信息」）|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|fileName|String|否|文件名称|

**category**

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.12\.1 获取服装提取结果文件ID

- **方法：** GET 

- **路径：** /v1/query/garment\-extractions/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.12\.2 获取服装提取结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/garment\-extractions/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.12\.3 获取服装提取结果 Base64

- **方法：** GET 

- **路径：** /v1/query/garment\-extractions/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.13 创建智能抠图任务

- **方法：** POST 

- **路径：** /v1/intelligent\-matting/generations

- **Content\-Type：** application/json

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|smooth|Integer|否|平滑，0–10|
|—|fileName|String|否|文件名称|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.13\.1 获取智能抠图结果文件ID

- **方法：** GET 

- **路径：** /v1/query/intelligent\-matting/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表（结构同其他生图类查询，以实际返回为准）|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.13\.2 获取智能抠图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/intelligent\-matting/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.13\.3 获取智能抠图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/intelligent\-matting/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.14 创建电商套图任务

- **方法：** POST 

- **路径：** /v1/listing\-visual\-suite/generations

- **Content\-Type：** application/json

**说明：** 电商套图根据一张参考图生成多张电商平台套图，同时生成白底主图、细节图、场景图，支持多平台（亚马逊/TEMU/SHEIN）。该接口为多结果任务，每张图逐张回调写入结果，全部完成后通过 callbackUrl 通知。部分图片生成失败时按成功数量比例退还差额。

该接口请求体schema 字段， 暂 仅支持 高阶模式\[ advanced \]。

**平台类型 \(platform\):**

|取值|说明|
|---|---|
|AMAZON|亚马逊|
|TEMU|TEMU|
|SHEIN|SHEIN|

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|否|提示词|
|—|fileName|String|否|文件名称|
|—|platform|String|是|平台类型（详见「类型信息」）：AMAZON=亚马逊、TEMU=TEMU、SHEIN=SHEIN|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|
|—|aspectRatio|String|否|比例文本，如 "自动"、"1:1" 等|
|—|mainImageCount|Integer|否|白底主图数量，取值范围 0–1（默认 0）|
|—|detailImageCount|Integer|否|细节图数量，取值范围 0–5（默认 0）|
|—|sceneImageCount|Integer|否|场景图数量，取值范围 0–5（默认 0）|

**业务约束：** mainImageCount \+ detailImageCount \+ sceneImageCount 之和必须大于 0。

**计费说明：** 总扣费 = 单价 × 总图片生成数量。若部分图片生成失败，将按成功数量比例退还差额。

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.14\.1 获取电商套图结果

- **方法：** GET 

- **路径：** /v1/query/listing\-visual\-suite/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|data|results|Array|结果列表，见下表|
|results|type|Integer|结果图类型：1=白底主图、2=细节图、3=场景图|
|results|typeName|String|结果图类型名称|
|results|generateImageId|String|生成图文件 ID|
|results|tempUrl|String|结果图临时访问 URL|
|results|status|Integer|结果状态：1=成功、2=失败|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.14\.2 获取电商套图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/listing\-visual\-suite/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL（返回第一张结果图的 URL）|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.14\.3 获取电商套图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/listing\-visual\-suite/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串（返回第一张结果图的 Base64）|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.15 创建标题生成任务

- **方法：** POST 

- **路径：** /v1/title/generations

- **Content\-Type：** application/json

**说明：** 根据参考图生成多语言商品标题，支持中文（zh\-CN）和英文（en\-US）。暂 仅支持 基础模式\[ basic\]

**语言类型 \(language\):**

|取值|说明|
|---|---|
|zh\-CN|中文|
|en\-US|英文|

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|是|提示词|
|—|fileName|String|否|文件名称|
|—|language|String|是|语言（详见「类型信息」）：zh\-CN=中文、en\-US=英文|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.15\.1 获取标题生成结果

- **方法：** GET 

- **路径：** /v1/query/title/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|title|String|生成的标题文本|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.16 创建侵权检测任务

- **方法：** POST 

- **路径：** /v1/infringement\-detection/generations

- **Content\-Type：** application/json

**说明：** 对参考图进行侵权风险检测，返回检测结果文本。暂 仅支持 基础模式\[ basic\]

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|fileName|String|否|文件名称|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.16\.1 获取侵权检测结果

- **方法：** GET 

- **路径：** /v1/query/infringement\-detection/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|result|String|侵权检测结果文本|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.17 创建局部改图任务

- **方法：** POST 

- **路径：** /v1/image\-inpainting/generations

- **Content\-Type：** application/json

**说明：** 对参考图的指定区域（bounding box 列表）进行局部修改，根据 prompt 描述修改选中区域的内容。暂 仅支持 基础模式\[ basic\]

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|是|提示词，描述修改内容|
|—|fileName|String|否|文件名称|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|bboxList|List|是|边界框列表，格式为 \[\[\[x,y,w,h\],\.\.\.\],\.\.\.\]，每个框为左上角坐标\+宽高|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.17\.1 获取局部改图结果文件ID

- **方法：** GET 

- **路径：** /v1/query/image\-inpainting/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.17\.2 获取局部改图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/image\-inpainting/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.17\.3 获取局部改图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/image\-inpainting/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.18 创建去水印任务

- **方法：** POST 

- **路径：** /v1/remove\-watermark/generations

- **Content\-Type：** application/json

**说明：** 自动检测并去除参考图中的水印。暂 仅支持 基础模式\[ basic\]

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|fileName|String|否|文件名称|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.18\.1 获取去水印结果文件ID

- **方法：** GET 

- **路径：** /v1/query/remove\-watermark/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.18\.2 获取去水印结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/remove\-watermark/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.18\.3 获取去水印结果 Base64

- **方法：** GET 

- **路径：** /v1/query/remove\-watermark/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.19 创建风格转换任务

- **方法：** POST 

- **路径：** /v1/style\-transfer/generations

- **Content\-Type：** application/json

**说明：** 将参考图转换为指定艺术风格，支持动漫风、街头涂鸦、古装风、刺绣、立体植绒、国潮风共六种风格。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|否|提示词|
|—|fileName|String|否|文件名称|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|exampleKey|String|是|风格类型（详见「类型信息 — 风格类型」）|
|—|referenceImageId|String|条件|原图文件 ID（ID/ URL/ Base64 选其一上传）|
|—|referenceImageUrl|String|条件|原图 URL（ID/ URL/ Base64 选其一上传）|
|—|referenceImageBase64|String|条件|原图 Base64（ID/ URL/ Base64 选其一上传）|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.19\.1 获取风格转换结果文件ID

- **方法：** GET 

- **路径：** /v1/query/style\-transfer/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.19\.2 获取风格转换结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/style\-transfer/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.19\.3 获取风格转换结果 Base64

- **方法：** GET 

- **路径：** /v1/query/style\-transfer/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

### 4\.20 创建 AI 融图任务

- **方法：** POST 

- **路径：** /v1/image\-blending/generations

- **Content\-Type：** application/json

**说明：** 将两张参考图按指定模式融合，支持背景替换和印花融合两种模式。需同时提供两张参考图。

#### 请求参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|schema|String|是|模式（详见「类型信息」）|
|—|callbackUrl|String|否|非必填。回调地址；若传则须合法公网地址 （详见「任务结果回调说明」）|
|—|prompt|String|是|提示词|
|—|fileName|String|否|文件名称|
|—|aspectRatioId|Integer|是|比例（详见「类型信息」）|
|—|resolutionRatioId|Integer|是|分辨率（详见「类型信息」）|
|—|exampleKey|String|是|融合模式（详见「类型信息 — 融图类型」）|
|—|reference\_image\_1\_id|String|条件|参考图1 文件 ID（ID/ URL/ Base64 选其一上传）|
|—|reference\_image\_1\_url|String|条件|参考图1 URL|
|—|reference\_image\_1\_base64|String|条件|参考图1 Base64|
|—|reference\_image\_2\_id|String|条件|参考图2 文件 ID（ID/ URL/ Base64 选其一上传）|
|—|reference\_image\_2\_url|String|条件|参考图2 URL|
|—|reference\_image\_2\_base64|String|条件|参考图2 Base64|

**业务约束：** 参考图1 和参考图2 都必须提供（ID / URL / Base64 各选其一）。

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|String|任务 ID（taskId）|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|
|402|INSUFFICIENT\_BALANCE|余额不足|

#### 4\.20\.1 获取 AI 融图结果文件ID

- **方法：** GET 

- **路径：** /v1/query/image\-blending/info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|generateImageId|String|生成图文件 ID|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.20\.2 获取 AI 融图结果临时 URL

- **方法：** GET 

- **路径：** /v1/query/image\-blending/getTempUrlInfo/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|tempUrl|String|结果图临时访问 URL|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 4\.20\.3 获取 AI 融图结果 Base64

- **方法：** GET 

- **路径：** /v1/query/image\-blending/getBase64Info/\{taskId\}

#### 路径参数

|层级|字段名|类型|必填|说明|
|---|---|---|---|---|
|—|taskId|String|是|创建打印图任务返回的 data|

#### 响应参数 \(200 OK\)

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|见下表|
|data|base64|String|结果图 Base64 字符串|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态，见「订单状态」|
|—|requestId|String|请求标识|
|—|status|String|请求状态 \[REQUEST\_SUCCESS / REQUEST\_FAILED\]|

#### 错误码

##### 公共错误码

|状态码|错误码\(code\)|说明|
|---|---|---|
|401|PARAM\_ERROR|参数错误或鉴权失败|

**业务错误码**

|状态码|错误码\(code\)|说明|
|---|---|---|
|404|TASK\_NOT\_EXIST|任务不存在|

## 五、任务结果回调说明

创建任务时若传递了callbackUrl \(回调地址参数\), 平台将在任务结束后主动通过 HTTP POST 请求进行调用通知。

**请求方式：** POST

**请求头：** Content\-Type: application/json

回调响应体采用与查询接口一致的 ApiSuccess\<T\> 结构包裹业务数据（成功）或以 ApiError 结构返回错误信息（失败）。以下按功能分别说明回调时的数据结构。

### 5\.1 标题生成 回调

**成功回调：** ApiSuccess\<TitleGenerationVO\>

\{
  "data": \{
    "taskId": "任务ID",
    "orderStatus": "EXECUTE\_SUCCESS",
    "title": "生成的标题文本",
    "deductibleAmount": 12\.50
  \},
  "requestId": "请求标识",
  "status": "REQUEST\_SUCCESS"
\}


---

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|业务数据|
|data|taskId|String|任务 ID|
|data|orderStatus|String|订单状态|
|data|title|String|生成的标题文本|
|data|deductibleAmount|BigDecimal|应扣金额|
|—|requestId|String|请求标识|
|—|status|String|请求状态|

### 5\.2 侵权检测 回调

**成功回调：** ApiSuccess\<InfringementDetectionVO\>

\{
  "data": \{
    "taskId": "bab2c052124741b8afec865081d782ae",
    "orderStatus": "EXECUTE\_SUCCESS",
    "deductibleAmount": 1\.0,
    "result": \{
      "score": 15,
      "level": "low",
      "advice": \{
        "usage\_restrictions": \[
          "当前评估基于视觉相似度，低风险不代表无版权，商用前仍需确认图片的具体授权链条（如购买记录或原创声明）。",
          "适用于电商详情页装饰、社交媒体配图等非核心品牌资产场景；不建议直接注册为商标图形。",
          "如无法提供确权材料，建议限制为非商用展示或内部测试用途。"
        \],
        "risk\_basis": \[
          "画面主体为一只具有大眼睛、圆润特征的卡通幼猫，属于常见的通用美术表达，未识别出特定知名IP（如Hello Kitty等）的独有特征。",
          "背景为纯色块处理，无受保护的复杂场景设计或特定品牌标识。",
          "画风呈现典型的数字绘画或AI生成特征，缺乏指向特定艺术家的强烈个人风格印记。"
        \],
        "correction\_actions": \[
          "若用于商业发布，建议保留创作过程的图层记录或AI生成提示词记录，以证明素材来源合法及原创性。",
          "检查画面中是否存在隐含的文字水印或微小版权标记，如有需彻底清除。",
          "避免在后续使用中强行添加与知名动漫角色相似的服饰或道具，以免产生新的混淆风险。"
        \]
      \},
      "label": \[
        "卡通猫咪插画",
        "拟人化动物形象",
        "通用美术风格"
      \]
    \}
  \},
  "requestId": "req\_30a2cf9d40994f3f9d4b13dc2ec495d9",
  "status": "REQUEST\_SUCCESS"
\}


---

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|业务数据|
|data|taskId|String|任务 ID|
|data|orderStatus|String|订单状态|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|result|Object|侵权检测结果，见下表|
|result|score|Integer|侵权风险评分（0\-100），分值越高风险越大|
|result|level|String|风险等级：low / medium / high|
|result|advice|Object|检测建议|
|result\.advice|usage\_restrictions|Array\[String\]|使用限制建议|
|result\.advice|risk\_basis|Array\[String\]|风险评估依据|
|result\.advice|correction\_actions|Array\[String\]|纠正措施建议|
|result|label|Array\[String\]|识别标签列表|
|—|requestId|String|请求标识|
|—|status|String|请求状态|

### 5\.3 局部改图 / 去水印 / 风格转换 / AI 融图 回调

**成功回调：** ApiSuccess\<ImageGenerateCallbackVO\>

局部改图、去水印、风格转换、AI 融图四种功能使用相同回调结构：

\{
  "data": \{
    "taskId": "任务ID",
    "deductibleAmount": 12\.50,
    "tempUrl": "https://oss\.example\.com/xxx\.png?expire=\.\.\.",
    "orderStatus": "EXECUTE\_SUCCESS"
  \},
  "requestId": "请求标识",
  "status": "REQUEST\_SUCCESS"
\}


---

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|业务数据|
|data|taskId|String|任务 ID|
|data|tempUrl|String|结果图临时访问 URL（含签名，有时效性）|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|orderStatus|String|订单状态|
|—|requestId|String|请求标识|
|—|status|String|请求状态|

### 5\.4 电商套图 回调

**成功回调：** ApiSuccess\<ListingVisualSuiteVO\>

电商套图为多结果任务，每张子图逐张生成并回调写入，全部完成后统一通知。回调中仅返回成功生成的图片项，若有部分失败平台已自动按比例退还差额。

\{
  "data": \{
    "taskId": "任务ID",
    "orderStatus": "EXECUTE\_SUCCESS",
    "deductibleAmount": 100\.00,
    "results": \[
      \{
        "type": 1,
        "tempUrl": "https://oss\.example\.com/xxx\.png?expire=\.\.\.",
        "status": 1
      \},
      \{
        "type": 2,
        "tempUrl": "https://oss\.example\.com/yyy\.png?expire=\.\.\.",
        "status": 1
      \}
    \]
  \},
  "requestId": "请求标识",
  "status": "REQUEST\_SUCCESS"
\}


---

|层级|字段名|类型|说明|
|---|---|---|---|
|—|data|Object|业务数据|
|data|taskId|String|任务 ID|
|data|orderStatus|String|订单状态|
|data|deductibleAmount|BigDecimal|应扣金额|
|data|results|Array|结果列表（仅含成功项）|
|results|type|Integer|图类型：1=白底主图、2=细节图、3=场景图|
|results|tempUrl|String|结果图临时访问 URL|
|results|status|Integer|状态：1=成功|
|—|requestId|String|请求标识|
|—|status|String|请求状态|

### 5\.5 失败回调（所有功能通用）

当任务执行失败时，回调返回 ApiError 结构：

\{
  "error": \{
    "code": "GENERATE\_ERROR",
    "message": "服务器繁忙, 请稍后重试\!\!",
    "taskId": "任务ID"
  \},
  "requestId": "请求标识",
  "status": "REQUEST\_FAILED"
\}


---

|层级|字段名|类型|说明|
|---|---|---|---|
|—|error|Object|错误信息|
|error|code|String|错误码|
|error|message|String|错误描述|
|error|taskId|String|任务 ID|
|—|requestId|String|请求标识|
|—|status|String|REQUEST\_FAILED|

### 5\.6 注意事项

1. 平台连上您的服务后，只会短时间等一个 HTTP 应答。请您在收到 POST 后 **尽快先返回正常的 HTTP 成功响应（如 200 OK）**，不要在回调接口中进行耗时业务操作，否则容易超时。

2. 超时或异常时，平台会按规则 **自动重试**（最多 2 次，间隔 10 秒）；若多次仍失败则不再推送，届时请您用文档中的 **查询类接口** 核对任务最终状态。

3. 建议对接方对 status 字段做兼容处理：REQUEST\_SUCCESS 表示成功，取 data 字段；REQUEST\_FAILED 表示失败，取 error 字段。

