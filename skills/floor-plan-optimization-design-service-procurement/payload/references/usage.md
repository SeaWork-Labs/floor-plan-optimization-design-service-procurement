# 查询脚本使用说明

## 运行前提

- 运行平台提供 Python 3；脚本仅用标准库，不自动安装依赖。
- 使用平台安全凭据配置 `BBIAO_API_KEY`；可选 `BBIAO_SERVER_URL`，默认 `https://gate.gov-bid.com`。脚本不会自动注册、读取对话密钥或将密钥写入文件。
- 默认查询：

```text
python scripts/query_bid.py query
```

默认使用 Asia/Shanghai 近30个自然日、全国、第1页、每页10条；类别为采购意向、招标和中标信息。候选词聚焦户型优化、平面布局调整、住宅户型设计等表达，并以“设计”为包含词。此为技能检索策略，不是服务端官方类别。

## 条件与模式

可选参数包括 `--area`、`--keyword`、`--include`、`--exclude`、`--company`、`--classes`、`--start-date`、`--end-date`、`--page`、`--page-size`。起止日期须成对提供。已核对的 Agent 列表接口每页不超过20条；首页默认10条。明确续页时沿用上页日期和全部筛选条件，并核验上一页的 `hasNext`。

近6个月有限分析：

```text
python scripts/query_bid.py analysis --area 江苏
```

分析默认近6个日历月，每批最多5页，仅作为样本；不得称为全部采购总体。

只生成请求计划，不联网且不读取密钥：

```text
python scripts/query_bid.py query --dry-run
```

不得在命令行参数、普通对话、日志或完整请求URL中包含真实密钥。

## 输出与失败处理

脚本输出JSON。`query_executed=false` 或 `requests_attempted=0` 代表未发出业务请求；`dry-run`只输出请求计划。只有HTTP、已知业务状态、JSON结构和分页字段验证成功后，才将其作为结果；成功空列表与失败响应区别处理。

鉴权、权限、额度、参数错误停止，不通过重试绕过限制；只读网络临时失败最多补试1次。接口结构异常时由维护方复核契约，不猜测新字段。部分页失败时列明已完成和未完成范围。

## 接口依据

接口地址、请求字段、分页和响应口径见同目录 `bbiao-api-contract-v1.112.md`。该资料根据本地 v1.112 文档整理，不证明实时服务可用、账户已授权、额度充足或平台已安装。本版本未发出真实业务请求。
