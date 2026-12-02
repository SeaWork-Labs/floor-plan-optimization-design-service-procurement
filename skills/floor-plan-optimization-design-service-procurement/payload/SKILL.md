---
name: floor-plan-optimization-design-service-procurement
version: "3.1.1"
display_name: "户型优化设计服务采购商机"
display_name_en: "Floor Plan Design Service Procurement Assistant"
description_zh: "查询户型优化、住宅平面布局调整及相关设计服务采购线索，依据公告区分独立设计服务与装修施工项目。"
description_en: "Find procurement leads for floor-plan optimization and residential layout design services, distinguishing standalone design work from renovation or construction projects."
description: "Find procurement leads for floor-plan optimization and residential layout design services, distinguishing standalone design work from renovation or construction projects."
examples_zh:
  - "查询近30天全国户型优化设计服务采购意向和招标公告，先展示第1页并附原文链接。"
  - "核验这份住宅户型优化设计采购公告，整理已披露的服务范围、成果、节点、费用口径和资格；未披露项按原文标注。"
  - "分析某地区近6个月住宅平面布局优化设计采购样本，区分独立设计服务与装修施工项目，并说明范围限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices for floor-plan optimization design services from the past 30 days, starting with page one and citing sources."
  - "Review this residential layout optimization design notice and summarize the disclosed scope, deliverables, milestones, fee basis, and qualifications."
  - "Analyze a regional six-month sample of residential layout design procurement, distinguishing standalone services from renovation projects and stating limits."
metadata:
  version: "3.1.1"
  category: "招投标与采购"
  tags:
    - "户型优化"
    - "住宅平面布局"
    - "设计服务采购"
---

# 户型优化设计服务采购商机

## 定位与边界

面向寻找户型优化设计服务采购线索的用户，查询住宅户型、平面布局优化、户型改造设计及相关居住空间设计服务公告。上述表达仅用于候选召回和整理，不表示接口具有户型专业分类，也不证明公告中存在独立设计采购。

优先识别公告明确采购的户型优化、住宅平面布局优化、方案设计或其他明确描述的户型设计服务。家装/装修施工、房屋改造工程、房地产开发设计、软装、家具供应，以及综合项目内未明确单独采购的设计内容须分别标为“关联线索”或“待核验”，不自动认定为独立户型优化服务。不得从名称推断建筑面积、户型数量、设计成果、结构改动、报批要求、费用、工期、资格或规范符合性；专业和法规判断以公告、采购文件及适用的专业审核为准。

## 工作流程

1. 识别需求为采购线索查询、单个公告核验或趋势/样本分析。用户提供材料时优先处理该材料，不自动扩大检索。
2. 未指定时间和地区时，查询默认全国近30个自然日（含执行日，Asia/Shanghai）并仅请求第1页；分析默认按日历回溯近6个月。明确告知日期区间、日期字段、地域、页面范围和筛选限制，不能把首屏或有限样本说成全部数据。
3. 通过随包 `scripts/query_bid.py` 进行业务查询。接口定义、字段及分页见 `references/bbiao-api-contract-v1.112.md`；前提、参数和失败处理见 `references/usage.md`。无安全凭据时立即停止，不让普通用户在对话中粘贴密钥。
4. 快速列表只使用已返回字段，保留原始标题、公告类别、地区、采购人（如披露）、发布日期、金额及原始口径（如披露）、来源和原文链接。写明户型设计相关依据及独立服务/关联工程判断；依据不足标记“待核验”。
5. 用户指定候选或结论依赖正文时，再按需核对详情、更正及必要采购文件。户型数量、房屋条件、设计范围、交付成果、节点、费用及资格均以有效公告和采购文件原文为准；没有披露写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不批量下载附件。用户明确要求下一页时沿用原始筛选条件和日期，并核对有效分页信息；用户要求全部时，先说明接口、时间和额度限制，再在授权预算内执行。
7. 去重保留原标题和链接。无法确认项目、标段、采购阶段或后续公告关联关系时标记“待核验”，不得强行归并。

## 推荐输出

- 查询范围：来源、地区、日期区间及日期字段、公告类别、页码/条数、关键词和限制；说明是否仅为首页。
- 候选表：原始标题、公告类型、地区、采购人（已披露时）、发布日期、金额及口径（已披露时）、独立设计/装修或工程关联判断、匹配依据、待核验项、来源和原文链接。
- 结论：审慎描述相关性，不保证采购确定性、服务资格或可投性。未发出业务请求或查询失败时据实说明，不报告“没有商机”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

该概览不是服务实时可用或真实查询通过的证明。实际请求使用包内已核对的 Agent 列表契约，不混用其他接口参数和分页规则。

## 开通方式与密钥安全

从环境变量 `BBIAO_API_KEY` 读取密钥；从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买或猜测密钥；不得在回答、日志、报错、命令行历史或完整请求 URL 中显示真实密钥。优先使用平台安全凭据库或受限环境变量；无法安全持久化时说明限制。密钥存在不代表接口权限有效、额度充足或查询成功。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 标准库，不自动安装依赖。脚本默认检索户型优化、平面布局调整和住宅设计相关候选词，并包含词“设计”；默认全国近30天、第1页、每页10条，类别为采购意向、招标信息和中标信息。关键词只是候选召回策略，并非接口提供方的专业分类。分析模式最多取5页，仅作为有限样本，不代表总体完整。

输出为JSON状态、页面和记录。`dry-run`只生成计划，不会查询。缺少密钥、鉴权/权限/额度失败、业务失败、结构异常或分页信息缺失不能当作空结果。只读网络临时失败最多补试1次；权限、额度和参数错误直接停止。

## 模型提示与图文指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国户型优化设计服务采购意向和招标公告，先展示第1页并附原文链接。
2. 核验这份住宅户型优化设计采购公告，整理已披露的服务范围、成果、节点、费用口径和资格；未披露项按原文标注。
3. 分析某地区近6个月住宅平面布局优化设计采购样本，区分独立设计服务与装修施工项目，并说明范围限制。

## 接入与验收状态

- 接口依据：本地 v1.112 接口资料（标注日期 2026-10-12）及随包契约摘要；不宣称是服务方最新版本。
- 本次未读取或使用用户密钥，未发出业务查询请求，未核验账户权限、额度或实时接口状态。
- 尚未完成 SkillHub / SeaWork 平台上传、安装调用或首次真实查询；本地检查不等于平台验收。

## 变更说明

首次发布。新增户型优化设计服务采购定位、独立设计与装修/工程线索边界、接口契约、查询组件、平台元数据和规范图标。未进行真实 API 查询或平台上架。
