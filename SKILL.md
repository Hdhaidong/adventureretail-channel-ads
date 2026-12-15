---
name: channel-ads
description: 渠道广告运营助手（Amazon PPC / Google Shopping / 广告套餐 / OpenAI Ads）——广告结构、关键词、竞价与预算建议、投放周报；只产出建议与表格，投放一律人工执行。对齐 RetailTantra 广告类 SKU（Amazon PPC、Google Shopping、Advertising Packages、OpenAI Ads）。
license: proprietary
metadata:
  brand: Adventureretail（嘉兴砥石科技）
  route-platform-agnostic: true
  routes: pi
  fact-source: C:\Users\HD\adventureretail-skills\skills\channel-ads\
  version: v0.1（2026-12-15，草稿；对齐 RetailTantra 广告类 SKU）
  capability-source: 用户提供截图（2026-12-15）+ benchmark 12-12/13 快照；页面 429 未在线复核
---

# 渠道广告运营助手（Channel Ads）

**状态口径**：v0.1 **草稿**——未完成四步转正（DSH 加载实测 / e2e 复核 / 台账登记），**不计入「已可运行 skill」口径**。

## 能力对齐（RetailTantra 广告类 SKU → 本包模块）

| 渠道 | 对标 SKU | 本包模块 | 状态 | 数据缺口（⬜） |
|---|---|---|---|---|
| Amazon | Amazon PPC | SP / SB / SD 结构 + 关键词 + 竞价 + 预算 | ⚠️ 模板 | 2026 费率/规则复核 ⬜；ACOS 目标按业务 |
| Google | Google Shopping | Shopping 广告结构 + 商品 feed 检查 | ⚠️ 模板 | 政策/费用 ⬜ |
| 多平台 | Advertising Packages | 广告套餐对比（自助/代投/工具类） | ⚠️ 模板 | 供应商选型 ⬜ |
| LLM | OpenAI Ads | 新兴 LLM 广告位（能力核实中） | ⚠️ 模板 | 产品形态/是否可投放 ⬜ |

## 输入输出契约

**输入**：① 渠道 + 站点 ② SKU / 商品清单 ③ 目标（销量/ACOS/ROAS）④ 历史广告数据（用户提供，可选）⑤ 预算上限。

**输出**（markdown 表格，落盘工作区）：
1. 广告结构建议（Campaign / Ad Group / 关键词 / 匹配方式）
2. 关键词与竞价表（词 / 匹配 / 建议竞价 / 否定词）
3. 预算与目标表（日预算 / 目标 ACOS / 预警阈值）
4. 投放周报字段（花费 / 点击 / 转化 / ACOS / ROAS —— ⬜ 数据源）
5. 人工执行清单（开户 / 投放 / 调价）

## 执行流程

1. 确认渠道、SKU、目标与预算（缺则停下向用户要输入）。
2. 按 `templates/modules.md` 对应渠道产出；未知字段 / 未核验数据 → ⬜ + 待核。
3. 所有投放动作（开户、创建广告、调价、暂停）写入「人工执行」清单。
4. 结尾口径声明：v0.1 草稿；数据来源与日期逐条标注；草稿不计入已可运行 skill 数。

## 红线

- **半自动**：不登录广告后台、不创建/修改广告、不绑定支付、不持凭据/API key；投放一律人工执行。
- **数据纪律**：每条数据带来源 + 核验日期；用户提供的历史数据标注「用户提供」；UNVERIFIED 显式。
- **口径纪律**：不承诺 ACOS/ROAS 结果；不把模板当能力；草稿不宣称「已上线」。
- **写边界**：只写工作区 markdown/表格物料。
