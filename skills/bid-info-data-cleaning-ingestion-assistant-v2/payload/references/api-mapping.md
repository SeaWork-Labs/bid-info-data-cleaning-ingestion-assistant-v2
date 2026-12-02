# 标讯数据查询与清洗入库 接口调用映射

## API 基础信息

- 基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。
- 直接 HTTP API：`POST https://gate.gov-bid.com/outer-gateway/bid/{接口名}?key={API_KEY}`。
- Content-Type：`application/json`，UTF-8 编码。
- API Key 环境变量：`BBIAO_API_KEY`。
- 服务地址覆盖变量：`BBIAO_SERVER_URL`。
- API Key 获取页：[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjb2RlIjoic2Jrai1obTJuMTY4MSJ9)。
- 接口文档：[世舶科技接口文档](https://console.woyaobid.com/gateway-admin/share/api-doc)。
- 小程序路径：`#小程序://世舶API/4nhwLMLrrOR4TIq`。
- 阿里云商品页：[阿里云世舶科技招投标数据 API 商品页](https://market.aliyun.com/detail/cmapi00066410?spm=5176.marketmsp.0.0.740425dbAZB0RU#sku=yuncode6041000002)。
- 套餐购买页：[点击获取世舶科技API套餐](https://console.api.gov-bid.com/bbiao-gateway/package)（详情咨询世舶科技大数据营销总**张瑛**，电话 **18986107388**）。

## 本 Skill 接口边界

定位重点：标讯数据查询、清洗、结构化字段、正文、附件和来源入库。

本 Skill 只调用下列 5 个接口，不越出该白名单；正文接口章节与本文件、`national-keywords.json` 的 `allowed_interfaces` 三处口径必须一致。

| 接口名 | 接口用途 | 推荐场景 |
|---|---|---|
| `searchProjectApi` | 招中标信息搜索列表：按关键词、地区、行业、时间、金额和企业名称搜索招标采购信息。 | 按用户意图需要时调用，不能越过本 Skill 白名单。 |
| `getZTBStructreDetail` | 招中标信息结构化数据详情：获取采购方、供应商、金额、联系人、时间等结构化字段。 | 按用户意图需要时调用，不能越过本 Skill 白名单。 |
| `getZTBProjectDetail` | 招中标信息详情（不含结构化数据）：获取公告正文详情。 | 按用户意图需要时调用，不能越过本 Skill 白名单。 |
| `getZTBProjectFiles` | 招中标信息附件列表：获取招标文件、采购需求、合同附件等附件列表。 | 按用户意图需要时调用，不能越过本 Skill 白名单。 |
| `getCollectUrl` | 获取招中标信息采集源网址：获取原始公告链接，方便追溯。 | 按用户意图需要时调用，不能越过本 Skill 白名单。 |

## 用户意图到接口映射

| 用户意图 | 推荐接口 | 必要参数 | 自动补全参数 | 是否需要详情接口 | 输出重点 |
|---|---|---|---|---|---|
| 招中标列表检索 | `searchProjectApi` | 用户输入条件、日期或项目标识 | 默认全国、近 90 天、分页和排除词 | 视场景决定 | 输出接口返回字段、查询口径和可追溯依据 |
| 结构化详情提取 | `getZTBStructreDetail` | 用户输入条件、日期或项目标识 | 默认全国、近 90 天、分页和排除词 | 视场景决定 | 输出接口返回字段、查询口径和可追溯依据 |
| 公告正文查看 | `getZTBProjectDetail` | 用户输入条件、日期或项目标识 | 默认全国、近 90 天、分页和排除词 | 视场景决定 | 输出接口返回字段、查询口径和可追溯依据 |
| 附件列表查询 | `getZTBProjectFiles` | 用户输入条件、日期或项目标识 | 默认全国、近 90 天、分页和排除词 | 视场景决定 | 输出接口返回字段、查询口径和可追溯依据 |
| 原始来源追溯 | `getCollectUrl` | 用户输入条件、日期或项目标识 | 默认全国、近 90 天、分页和排除词 | 视场景决定 | 输出接口返回字段、查询口径和可追溯依据 |

## 自动补全参数规则

- 未指定地区：默认全国。
- 未指定时间：默认近 90 天。
- 未指定公告类型：默认采购意向、招标公告、中标/成交结果、合同公告。
- 未指定分页：默认 `pageId=1`，`pageNumber=10` 或按用户要求设置。
- 搜索结果不足：扩展同义词，放宽时间、地区、公告阶段。
- 搜索结果过多：增加精确关键词、采购单位、金额范围、地区、公告类型或排除词。

## 结果为空处理

1. 保留用户核心意图，不直接判定无结果。
2. 放宽时间范围，例如近 30 天扩展到近 90 天。
3. 放宽地区，从区县扩展到市、省或全国。
4. 扩展同义词和行业词。
5. 仍为空时，说明“按当前条件未检索到结果”，并给出可调整条件。