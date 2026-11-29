# StandarReader 2.56.1 规则语义参考

本文档是香色闺阁（StandarReader）2.56.1 书源规则的权威语义参考，基于 `docs/STANDARREADER_2561_KERNEL_SPEC.md` 白皮书逆向分析、`docs/XBS_JSON_CODING_RULES.md` 编码规范以及历史实战案例编写。写规则前必须读此参考，了解求值语义、优先级与边界条件。

---

## 1. divisionRule 切分：`||` 与 `|` 的优先级与管道语义

在 `DomModelParser.divisionRule:withSplit:` (`0x1000ca6d4`) 和 `valueForNode:` (`0x1000caa98`) 中：

### 分隔符优先级

1. **若规则含 `||`**：仅按 `||` 切分，其它分隔符失效。
2. **若规则不含 `||` 但含 `|`**：仅当同时出现 `@js:`、`@replace:` 或 `%@result` 之一时，按 `|` 切分；否则 `|` 被视为字面字符。

### 段间语义：回退 vs 管道

- **`@path:` 段（XPath/JSONPath）**：短路 OR（回退）语义。第一个 `@path:` 返回非空后，后续 `@path:` 段不再执行。
  - 示例：`//h3/a/@title||//span[@class='name']`，仅当第一个 XPath 为空时才尝试第二个。
- **`@replace:` 和 `@js:` 段**：管道（Pipeline）语义。对当前 `result` 执行变换，输出作为新 `result`。
  - `@replace:` 格式：`replacement@replace:regex` 或 `prefix%@result`。
  - `@js:` 后所有剩余段会被重新拼接为 JS 函数体。
  
### 组合示例

```text
//a/text()||@js:return String(result || '').trim();
```

- 先执行 `//a/text()` XPath
- 若成功，`result` 传入 JS
- 返回 `trim` 后字符串作为字段值

### `@js:` 之后的段重新拼接

遇到 `@js:` 时，该段及之后的所有段会被合并为完整 JS 函数体（而非继续按分隔符拆分）。

---

## 2. 双轨 JSONPath：`$` 前缀 0 基（SMJJSONPath）与无 `$` 斜杠路径 1 基

在 `DomModelParser.valueForKey:` (`0x1000cbdac` – `0x1000cc3f0`) 中：

### `$` 前缀：SMJJSONPath 引擎（0 基索引）

- 格式：`$.data.list[0].title`
- 标准 JSONPath 语法，数组索引从 `0` 开始
- 支持过滤器、通配符等 JSONPath 高级特性

### 无 `$` 前缀：内置斜杠路径引擎（1 基索引）

- 格式：`data/list[1]/title` 或 `data/novelList`
- 数组索引从 `1` 开始（实际执行 `idx - 1` 在 `0x1000cc2d8`）
- 负索引：`count + idx`
- 索引 `0` 或越界：回退到 `firstObject`

### 实战建议

- JSON 响应优先使用 `$` 前缀标准 JSONPath
- 老规则的斜杠路径保持 1 基索引兼容
- 混用时需明确注释索引起点

---

## 3. 五个占位符：`%@result` / `%@keyWord` / `%@pageIndex` / `%@offset` / `%@filter`

在 `DomModelParser.getRequestInfoForConfig:` (`0x1000c8c30`) 和 `BookQueryManager.queryAction:` (`0x10005ec3c`) 中，`requestInfo` 支持以下占位符：

| 占位符 | 含义 | 典型场景 |
|---|---|---|
| `%@result` | 上一级传入的 URL 或 `nextPageUrl` | `bookDetail/chapterList/chapterContent` |
| `%@keyWord` | 搜索关键词（`params.keyWord`） | `searchBook` |
| `%@pageIndex` | 当前页码（从 1 开始） | 分页请求 |
| `%@offset` | 偏移量（部分站点使用） | 分页请求 |
| `%@filter` | 用户选择的分类筛选值 | `bookWorld` 分类请求 |

### URL 模板示例

```text
modules/article/search.php?searchkey=%@keyWord&page=%@pageIndex
```

### `%@filter` 传递链

- 用户在 UI 点击分类时，`params.filter` 传入选中分类值（实测验证 2026-08-12）
- 编辑器测试面板同时填充 `params.filters.category` 和 `params.filter`
- 推荐优先级：`params.filter > params.filters.category`

---

## 4. `#` 翻页哨兵：nextPageUrl 以 `#` 开头时立即终止分页

在 `DomModelParser.getRequestInfoForConfig:` (`0x1000c8d50`) 中：

- 若 `params.lastResponse.nextPageUrl` 存在且以 `"#"` 开头
- 立即返回 `nil`，终止 `getRequestInfo` 执行
- 分页循环终止，不再请求下一页

### 实战用途

- 章节正文分页：最后一页返回 `nextPageUrl: "#"`，停止翻页
- 目录分页：当检测到越界或重复页时，返回 `"#"` 终止

---

## 5. GBK 编码字段：`requestParamsEncode` / `responseEncode` 的合法值与场景

编辑器级字段（`lpnet_modelInfo` 确认）：

| 字段 | 合法值 | 含义 |
|---|---|---|
| `requestParamsEncode` | `""` (UTF-8), `"2147485234"` (GBK) | 请求参数编码 |
| `responseEncode` | `""` (UTF-8), `"2147485232"` (GB2312), `"2147485234"` (GBK) | 响应体编码 |

### 场景

- 老站点（如 `www.69shu.com`）使用 GBK 编码
- 设置 `responseEncode: "2147485234"` 后，客户端用 `iconv` 解码为 UTF-8
- GBK POST 参数编码（`requestParamsEncode: "2147485234"`）当前验证器不支持，会报 `unsupported` 阻断

---

## 6. `responseFormatType` 全表与 `responseDecryptType`

### `responseFormatType` 合法值（`lpnet_modelInfo` + 白皮书确认）

| 值 | 含义 | 场景 |
|---|---|---|
| `""` | 普通字符串（HTML 或纯文本） | 默认 |
| `html` | HTML 格式 | XPath 解析 |
| `xml` | XML 格式 | XPath 解析 |
| `json` | JSON 格式 | JSONPath 解析 |
| `base64str` | Base64 编码字符串 | 需解码 |
| `data` | 二进制数据 | 加密响应 |
| `filePath` | 写入本地文件并返回路径 | 大文件或缓存场景（写入 `<Caches>/lpnetcache/<timestamp>`，确认在 `0x1000898d4`） |

**禁止使用 `text`**（在契约中明确禁止）。

### `responseDecryptType`

| 值 | 含义 |
|---|---|
| `""` | 无需解密 |
| `encryptType1` | 使用内置 16 字节密钥（`"凼褆滿金溡候孞柦地橷旳"` 前 16 字节：`e587bce8a486e6bbbfe98791e6baa1e5`）进行标准 XXTEA 解密（确认在 `0x1001023d4`） |

---

## 7. `nativeTool` 23 个方法完整清单（含 AES-CBC/PKCS7）

`LCJSTool` 在 `0x1000f181c` 无条件注入 `parserParams[@"nativeTool"]`，提供以下方法（确认在官方未修改 `StandarReader.app` 二进制）：

| 方法 | 功能 |
|---|---|
| `log` | 日志输出 |
| `logWithKey` | 带键日志 |
| `stringByObject` | 对象转字符串 |
| `deviceId` | 设备 ID |
| `deviceIdWithTemplateWithSeparator` | 自定义格式设备 ID |
| `base64Encode` | Base64 编码 |
| `base64EncodeWithData` | 数据 Base64 编码 |
| `base64Decode` | Base64 解码 |
| `md5Encode` | MD5 哈希 |
| `sha1Encode` | SHA1 哈希 |
| `cookieByKey` | 按键获取 Cookie |
| `cookiesByUrl` | 按 URL 获取 Cookies |
| `getCache` | 读取缓存 |
| `setCache` | 写入缓存 |
| `readFile` | 读取文件 |
| `readTxtFile` | 读取文本文件 |
| `unzipFile` | 解压文件 |
| `unzipFileWithPassword` | 带密码解压 |
| `allFilesAtPath` | 列出路径下所有文件 |
| `dataByAesDecryptWithDataWithKeyWithIv` | AES-CBC 解密（PKCS7 填充，确认在 `0x1000c0dd8`） |
| `dataByAesDecryptWithBase64StringWithKeyWithIv` | Base64 字符串 AES 解密 |
| `dataByAesDecryptWithBase64DataWithKeyWithIv` | Base64 数据 AES 解密 |
| `XPathParserWithSource` | 创建 XPath 解析器（返回 `TFHpple` 实例） |

### AES 解密说明

- 使用 AES-CBC 模式，PKCS7 填充
- 参数：`data`（密文）、`key`（密钥）、`iv`（初始向量）
- 返回明文数据

---

## 8. `bookWorld` 必备要求：命名分类 map、禁用 `categories` 数组、`requestFilters` 字符串形态、分类性能规范

### 结构要求

- **使用命名分类 map**：`"bookWorld": {"玄幻": {...}, "都市": {...}}`
- **禁用 `categories` 数组**：2.56.1 在 Mac Catalyst 下存在 `-[__NSArrayI allKeys]` 崩溃风险（2026-08-12 实测验证）
- **必填字段**：每个分类至少包含 `actionID`, `parserID`, `requestInfo`, `responseFormatType`

### `requestFilters` 字符串形态（2.56.1 交付硬约束）

```text
category
玄幻::xuanhuan
都市::dushi
言情::yanqing
```

- 第一行：筛选器键名（如 `category`、`type`、`classId`）
- 后续行：`显示名::实际值`
- 禁止使用结构化数组/对象（高风险，编辑保存崩溃）

### 分类性能规范（`maxPage`）

- `maxPage` 应与站点实际页数匹配
- 避免"超大页上限 + 自动翻页"导致超时
- 推荐：先固定单页抓取验证字段，再逐步提高 `maxPage`
- 分类请求优先依赖 `pageIndex` 构造 URL，不默认依赖 `nextPageUrl` 连续翻页

### `bookWorld` 可见性要求

- **实测验证**（2026-08-12，官方 StandarReader 2.56.1 via PlayCover）：9/9 可见书源均包含 `bookWorld`，无 `bookWorld` 的交付不出现在书源管理和发现 UI
- **结论**：`bookWorld`（至少一个分类动作）为交付强制项，即使纯搜索源也必须提供

---

## 9. 搜索禁用站点的降级模式

### 场景

- 部分站点完全关闭搜索（如 `95txt.com` 返回"管理员已关闭此功能"）
- 搜索受 Cloudflare 保护（如 `novel543.com`）

### 降级策略

1. **保留 `searchBook` 动作**（契约要求）
2. **`requestInfo` 请求稳定可浏览页面**（如分类页 `/fenlei/5/1/`）
3. **在 `desc` 中注明降级说明**
4. **实现真实浏览功能在 `bookWorld` 分类中**

### 验证器行为

- 验证器 fixture/live 链仍会通过：搜索返回分类列表，后续链路从首项继续
- 文档中明确标注"搜索已降级为分类浏览"

---

## 10. XPath 规则偏好：list 子字段用 `//`、禁 `./` 与 `.//`、URL 字段优先 `//@href`、实战故障特征

### 香色闺阁 DOM 解析兼容约束

- **`list` 子字段统一使用绝对 XPath（`//`）**，不要用 `./` 或 `.//`
- **故障特征**：`listLengthOnlyDebug` 显示正常（如 50），但 `url` 或 `detailUrl` 丢失（只有 `title`）

### 章节字段强制双斜杠写法（实战验证）

即使 `list` 已定位到章节 `<a>` 节点，字段仍优先写：

```text
title: //text()
url: //@href
detailUrl: //@href
```

- 这是香色实测兼容写法，能规避"有标题但 url 为空"的问题
- 不要默认写成 `@href||//a/@href[1]||@js:...` 的复杂兜底链

### URL 字段优先 `//@href`

- 对"当前 list 节点自身属性"字段（尤其 `url/detailUrl`），优先使用 `//.../@href` 或 `//@href`
- 避免过度写成 `//a/@href[1]||@js:...` 复杂链

### 相对链接处理

- 多数情况客户端会自动补 `host`
- 仅在确认客户端没有补全时，再补 `||@js` 绝对化

---

## 11. `runtime` 对象：`config`/`params`/`result` 的全部已知键与传递链

JS 规则运行在 `function functionName(config, params, result) { ... }` 中（字符串确认在 2.56.1 二进制）。

### `config` 对象

| 键 | 含义 |
|---|---|
| `config.host` | 动作级 `host` 字段，回退到 `sourceUrl` |
| `config.httpHeaders` | 合并源级和动作级 `httpHeaders` |

### `params` 对象

| 键 | 含义 | 场景 |
|---|---|---|
| `params.keyWord` | 搜索关键词 | `searchBook` |
| `params.pageIndex` | 当前页码（从 1 开始） | 分页请求 |
| `params.offset` | 偏移量 | 旧式分页提示 |
| `params.filter` | 选中的分类筛选值 | `bookWorld` UI 点击（实测验证 2026-08-12） |
| `params.filters.<key>` | 编辑器测试面板填充的筛选值 | 编辑器测试 |
| `params.queryInfo` | 上一步选中项（含 `url`, `detailUrl` 等） | 链式 URL 传播的主渠道 |
| `params.responseUrl` | 最后一次响应的 URL | URL 回退 |
| `params.lastResponse` | 最后一次响应对象（含 `nextPageUrl`） | 分页续传 |
| `params.requestInfo` | 当前动作的 `requestInfo`（官方导出源验证） | 自引用 |
| `params.requestUrls` | WebView 导航期间累积的请求 URL 列表 | WebView 日志 |
| `params.nativeTool` | `LCJSTool` 桥接对象 | 原生能力调用 |

### `result` 对象

- 上一步传入的数据
- `chapterContent` 读取 `queryInfo.url`
- `bookDetail` 和 `chapterList` 读取 `queryInfo.detailUrl`
- `searchShudan`/`shudanDetail`/`shupingList`/`shupingHome` 读取 `queryInfo.id`
- 若 `params.lastResponse.nextPageUrl` 非空，`result` 变为 `nextPageUrl`
- **哨兵机制**：若 `nextPageUrl` 以 `"#"` 开头，立即中止 `getRequestInfo`（返回 `nil` 在 `0x1000c8d50`），停止分页

---

## 12. 章节分页守卫模式（同章 `bookId`/`chapterId`/页码递增判定）

### 问题场景

- 部分站点章节底部导航结构复用同一节点位（`上一章/目录/下一页或下一章`）
- 仅按 `contains(text(),'下一页')` 匹配不稳定
- 章节末页会跳到"下一章"或"目录"，导致误判"还有下一页"

### 守卫策略

#### 看书网（`kanzh.com`）实战规则

1. 优先从脚本变量 `hhekgv` 取下一页：`//script[contains(text(),'hhekgv')]/text()`
2. `hhekgv` 存在但指向"下一章"时，立即停止当前章分页（返回空）
3. 仅在抓不到 `hhekgv` 时，才允许 URL 拼接兜底（`cid.html -> cid_1.html -> cid_2.html`）
4. 若当前页是 `cid.html`（页码为 0）且没有任何"下一页"证据，不要猜测 `_1.html`

#### 守卫判定（通用模式）

- 解析当前页与候选页：`/{bookId}/{chapterId}(-{page})?.html`
- 仅在以下条件同时满足时继续翻页：
  - `bookId` 相同
  - `chapterId` 相同
  - `nextPage > currentPage`
- 否则视为"下一章或无分页"，`nextPageUrl` 返回空

#### 其他案例

- **sudugu**：`/{bookId}/{chapterId}(-{page})?.html`，仅同章递增翻页
- **bxwx**：`/{bookId}/{chapterId}(_{page})?.html`，仅同章递增翻页
- **shuhaoxs**：`/{aid}-{cid}-{p}.html`，仅 `p` 递增且同章时翻页

---

## 13. 编辑器兼容硬约束（`weight` 字符串、`enable` 整型、`validConfig` 空串、NEW_SCHEMA_WRAPPER 警告不可静态消除）

### 2026-03-10 编辑保存闪退复盘

- **问题**：书源可导入、可用，但进入编辑页点击保存闪退
- **根因**：`weight` 为数字（`NSNumber`），客户端保存路径按字符串调用 `length`，出现 `-[__NSCFNumber length]` 崩溃
- **修复**：`weight` 统一为整数字符串，默认 `"9999"`

### `weight` 规则（新版本）

- 数值越大优先级越高
- 交付产物目标：整数字符串（例如：`"9999"`）
- 输入层若出现 `int/bool`，应先归一化再发布
- 建议范围：`"1"` 到 `"9999"`
- 默认值：`"9999"`

### `enable` 规则（2.56.1）

- 交付产物目标：整型 `1` 或 `0`
- 输入层若出现 `"1"`/`true` 等多态，建议归一化为 `1/0`

### `validConfig` 规范

- 编辑器用来标记"该 Action 已被用户填写过至少一条有效规则"的 UI 状态标记
- 在运行时解析器（`DomModelParser` / `LPNetWork`）中不参与任何解析计算
- 推荐：优先空字符串（`""`），除非验证规则要求更多

### NEW_SCHEMA_WRAPPER 警告

- 源自必需的 alias wrapper 顶层结构
- 该警告无法通过静态分析消除（因为契约要求必须保留 wrapper）
- 官方 App 编辑器保存验证是唯一确认手段

---

## 14. ES5 写法要求与 `requestInfo` 转义坑位

### ES5 兼容写法

- 优先用 ES5 写法（`var`/`function`）
- 避免 `new URL()`、可选链、空值合并等新语法
- 不假定官方 App 规则运行时内置 `CryptoJS`、`atob` 或修改样本中的 `crypto.min.js`
- 不假定 `wkwebview_post`、`webViewSniff` 或 LCJSTool 方法可用（除非官方 App 运行时测试验证）

### `requestInfo` JS 转义兼容（实战坑位）

- `requestInfo` 为 `@js:` 时，字符串与正则都要经过 JSON 转义，容易出错
- **避免使用以下易错写法**做 URL 反转义：
  - `String(u).replace(/\\//g,'/')`（在 JSON + JS 组合下易出现转义歧义）
- **推荐使用稳定写法**：
  - `String(u).split('\\\\/').join('/')`
- 原则：优先"简单字符串处理"替代"高转义复杂正则"

### `bookWorld.requestInfo` 特殊约束

- **禁止引用 `config.httpHeaders`**
- 原因：App 运行时传给分类动作的 `config` 对象可能缺少验证器提供的字段，引用缺失属性会在 JS 引擎抛异常导致请求失败
- 推荐：仅从 `params` 构建 URL 字符串返回（所有官方导出分类动作均如此）

### 章节分页 `requestInfo` 推荐模板

```js
@js:
var host = (config && config.host) ? config.host : "https://www.xxx.com/";
function absUrl(u){
  if (!u) return "";
  u = String(u);
  if (/^https?:\/\//i.test(u)) return u;
  if (/^\/\//.test(u)) return "https:" + u;
  var base = (params && params.responseUrl) ? String(params.responseUrl) : host;
  var hm = base.match(/^(https?:\/\/[^\/]+)/i);
  var h = hm ? hm[1] : host.replace(/\/+$/, "");
  if (/^\//.test(u)) return h + u;
  return host + u.replace(/^\/+/, "");
}
if (params && params.lastResponse && params.lastResponse.nextPageUrl) {
  return {"url": absUrl(params.lastResponse.nextPageUrl), "httpHeaders": config.httpHeaders};
}
var u = (typeof result === "string" && result) ? result : (params.queryInfo ? params.queryInfo.url : "");
return {"url": absUrl(u), "httpHeaders": config.httpHeaders};
```

---

## 附录：实战案例参考

以下实战案例沉淀在 `docs/RETROSPECT_LOG.md` 中，供排障时参考：

- **deqixs**：token 二跳正文接口、动态请求头、混合响应解析
- **66shuba**：API-first 站点、目录哨兵章节过滤、占位正文识别
- **sudugu**：同章分页守卫、分类分页 URL 形态区分
- **shuhaoxs**：外部加密搜索降级、目录分页去重（chapterorder 页范围校验）
- **bxwx**：搜索限流识别、read_url 多形态兼容、正文分页守卫
- **libahao**：DOM 表格列表污染、封面由 URL 反推
- **kanzh**：`document.writeln` 动态写入、伪分页 URL 识别
- **17K**：加密正文验收、导入稳定性、分类完整性

---

**文档版本：** v1.0  
**最后更新：** 2026-11-29  
**适用范围：** StandarReader 2.56.1 书源规则开发
