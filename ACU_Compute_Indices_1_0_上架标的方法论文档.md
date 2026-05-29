# ACU / Compute Indices 1.0 上架标的方法论与实施文档

版本：v0.1 demo methodology
日期：2026-05-29
用途：用于 Nexum / ACU Dashboard v1 的标的定义、数据采集、指数计算、后端接口与前端展示。

## 0. 执行摘要

本文件整合首批 8 个上架标的的完整实施方法。标的分为两组：外部算力价格与自建 ACU 指数。外部算力价格类用于建立市场价格锚；自建 ACU 类用于建立 AI 使用能力与单位美元生产率的自有指数体系。

| 组别 | 标的 | 类型 | 核心问题 | 更新方式 |
| --- | --- | --- | --- | --- |
| 外部算力价格 | H100-SPOT | 单卡现货价格 | H100 每 GPU-hour 多少钱 | 10-60 分钟检查 |
| 外部算力价格 | H200-SPOT | 单卡现货价格 | H200 每 GPU-hour 多少钱 | 10-60 分钟检查 |
| 外部算力价格 | GPU-BASKET | 价格篮子 | 高端 AI GPU 租赁价格整体涨跌 | 跟随组件更新 |
| 外部算力价差 | H200/H100-PREMIUM | 相对价差 | H200 相对 H100 贵多少 | 跟随 H100/H200 更新 |
| 自建 ACU | ACU-CodeFix | 能力指数 | AI 是否能修好代码 | 每日检查，事件驱动更新 |
| 自建 ACU | ACU-Coding/USD | 单位美元效率 | 每 1 美元买到多少代码能力 | 日更，价格可小时级检查 |
| 自建 ACU | ACU-Reasoning | 能力指数 | AI 复杂推理能力如何 | 每日检查，事件驱动更新 |
| 自建总指数 | ACU-CPI | 综合生产率 | 单位成本下综合 AI 使用能力如何 | Official 事件驱动，Nowcast 小时级检查 |

核心原则：价格类指数可以高频刷新；能力类指数不应强行实时跳动，应采用“正式指数 + 高频检查 + Nowcast”的结构。

## 1. 总体数据架构

### 1.1 文件结构
```text
data/
  instrument_master.json
  source_prices.json
  derived_indices.json
  gpu_basket_components.json
  acu_codefix_raw.csv
  acu_codefix_model_scores.csv
  acu_codefix_index_history.csv
  acu_coding_usd_raw.csv
  acu_coding_usd_model_scores.csv
  acu_coding_usd_index_history.csv
  acu_reasoning_raw.csv
  acu_reasoning_model_scores.csv
  acu_reasoning_index_history.csv
  acu_cpi_inputs.csv
  acu_cpi_index_history.csv
methodology/
  h100_spot.md
  h200_spot.md
  gpu_basket.md
  h200_h100_premium.md
  acu_codefix.md
  acu_coding_usd.md
  acu_reasoning.md
  acu_cpi.md
backend/
  adapters/
  services/
  routers/
frontend/
  dashboard/
```

### 1.2 instrument_master.json 通用字段
每个上架标的必须在 instrument_master.json 中有一条记录。字段不能省略。
```json
{
  "symbol": "H100-SPOT",
  "display_name": "H100 Spot Compute",
  "category": "External Compute",
  "type": "spot_compute_index",
  "unit": "USD / GPU-hour",
  "secondary_unit": null,
  "status": "active_demo",
  "latest": null,
  "change_24h_pct": null,
  "change_7d_pct": null,
  "source_count": null,
  "confidence": "Medium",
  "data_mode": "manual_public",
  "primary_sources": [],
  "reference_sources": [],
  "methodology": "",
  "last_updated": null,
  "last_checked": null
}
```

字段规则：latest 是前端主值；secondary_unit 是辅助单位；data_mode 只能取 live_public、manual_public、derived、mixed、simulated、reference_only、official_plus_nowcast；last_checked 是系统最后检查来源时间，last_updated 是指数值最后变化时间。

### 1.3 后端 API 契约
```text
GET /api/dashboard/overview
GET /api/instruments
GET /api/indices/{symbol}/latest
GET /api/indices/{symbol}/history?range=30d
GET /api/indices/{symbol}/sources
GET /api/indices/{symbol}/methodology
```
前端首页优先调用 /api/dashboard/overview，一次性返回 8 个标的的卡片、sparkline、状态、更新时间和来源状态。

## 2. H100-SPOT

### 2.1 定义
H100-SPOT 衡量公开市场中 NVIDIA H100 GPU 算力的按小时租赁价格，统一折算为 USD / GPU-hour。它是外部算力价格板块的核心锚。Demo 阶段仅定义为公开数据参考指数，不得宣称为正式授权结算指数。

### 2.2 数据源
| 优先级 | 来源 | 接入方式 | 纳入主指数 | 说明 |
| --- | --- | --- | --- | --- |
| P0 | Vast.ai pricing / H100 页面 | REST/API 或页面抓取 | 是 | 接近 marketplace spot offer，适合作为市场化价格输入 |
| P0 | RunPod pricing / H100 GPU 页面 | 页面抓取或公开 pricing 数据 | 是 | 开发者认知强，价格透明 |
| P1 | Lambda pricing / cloud 页面 | 页面抓取 | 是/待确认 | 适合作为云服务商报价锚；需要区分 instances 与 cluster |
| P2 | AWS EC2 P5/P5en | AWS Price List API 或 pricing 页面 | 否，reference | hyperscaler 溢价明显，第一版只作参考层 |
| P2 | Ornn / Silicon Data / CME | 授权或公开参考 | 否，reference | 不能在无授权时宣称接入 |

来源 URL：Vast.ai https://vast.ai/pricing；RunPod https://www.runpod.io/pricing；Lambda https://lambda.ai/pricing；AWS Capacity Blocks https://aws.amazon.com/ec2/capacityblocks/pricing/

### 2.3 原始记录字段
```json
{
  "provider": "Vast.ai",
  "gpu_model": "H100",
  "gpu_variant": "H100_80GB",
  "price_usd_per_gpu_hour": null,
  "region": "global",
  "availability": null,
  "pricing_type": "on_demand",
  "market_type": "marketplace",
  "include_in_index": true,
  "data_mode": "manual_public",
  "captured_at": null,
  "source_url": "https://vast.ai/pricing"
}
```
强制校验：gpu_model 必须等于 H100；price_usd_per_gpu_hour 必须大于 0；source_url 不能为空；include_in_index=true 的记录必须可公开追溯。

### 2.4 计算方法
v0.1 使用中位数：
```text
H100-SPOT = median(P_i)
P_i = 合格公开数据源中的 H100 USD/GPU-hour 价格
```
纳入条件：H100；可折算为 USD/GPU-hour；on-demand 或近似现货租赁；公开可追溯；include_in_index=true。缺失值不参与计算。

### 2.5 输出 JSON
```json
{
  "symbol": "H100-SPOT",
  "display_name": "H100 Spot Compute",
  "category": "External Compute",
  "unit": "USD / GPU-hour",
  "latest": null,
  "change_24h_pct": null,
  "change_7d_pct": null,
  "source_count": 3,
  "confidence": "Medium",
  "data_mode": "manual_public",
  "last_updated": null,
  "methodology": "Median of selected public H100 GPU-hour rental prices."
}
```
前端文案：Tracks public H100 GPU rental prices normalized to USD per GPU-hour. 中文：追踪公开市场 H100 GPU 按小时租赁价格，并统一折算为 USD/GPU-hour。

## 3. H200-SPOT

### 3.1 定义
H200-SPOT 衡量公开市场中 NVIDIA H200 GPU 算力的按小时租赁价格，统一折算为 USD / GPU-hour。它是 H100 的升级代际价格锚，也是 H200/H100-PREMIUM 的直接输入。

### 3.2 数据源
| 优先级 | 来源 | 接入方式 | 纳入主指数 | 说明 |
| --- | --- | --- | --- | --- |
| P0 | Vast.ai H200 页面 | 页面抓取/API | 是 | 公开 H200 租赁报价 |
| P0 | RunPod H200 页面 | 页面抓取 | 是 | 公开 H200 起租价与规格 |
| P1 | AWS p5e/p5en H200 | pricing 页面/API | 否，reference | 实例含 8 x H200，需 instance_price / 8 折算 |
| P1 | Lambda H200/cluster | 页面/商务报价 | 否或待确认 | 如果无明确单卡小时价，先 reference_only |
| P2 | Ornn / Silicon Data / CME | 授权或公开参考 | 否，reference | 不能在无授权时宣称接入 |

来源 URL：Vast H200 https://vast.ai/pricing/gpu/H200；RunPod H200 https://www.runpod.io/gpu-models/h200；AWS https://aws.amazon.com/ec2/capacityblocks/pricing/

### 3.3 计算方法
```text
H200-SPOT = median(P_i)
P_i = 合格公开数据源中的 H200 USD/GPU-hour 价格
```
对于 AWS 等整机实例，先折算：
```text
price_usd_per_gpu_hour = instance_hourly_price / gpu_count
例如 p5e.48xlarge = instance_hourly_price / 8
```
第一版建议 AWS 仅 reference，不进入主指数，以免 hyperscaler 企业服务溢价污染 marketplace 价格。

### 3.4 输出 JSON
```json
{
  "symbol": "H200-SPOT",
  "display_name": "H200 Spot Compute",
  "category": "External Compute",
  "type": "spot_compute_index",
  "unit": "USD / GPU-hour",
  "status": "active_demo",
  "latest": null,
  "change_24h_pct": null,
  "change_7d_pct": null,
  "source_count": 3,
  "confidence": "Medium",
  "data_mode": "manual_public",
  "primary_sources": [
    "Vast.ai",
    "RunPod"
  ],
  "reference_sources": [
    "AWS EC2 p5e/p5en",
    "Lambda Cloud",
    "Ornn OCPI-H200",
    "Silicon Data",
    "CME Compute Futures"
  ],
  "methodology": "Median of selected public H200 GPU-hour rental prices.",
  "last_updated": null
}
```

## 4. GPU-BASKET

### 4.1 定义
GPU-BASKET 是 AI GPU 价格篮子指数，衡量一组主流 AI GPU 在公开租赁市场中的综合价格水平。它不是性能指数，而是价格篮子。

### 4.2 成分与权重
| 成分 | linked_symbol | 权重 | 角色 | 数据状态 |
| --- | --- | --- | --- | --- |
| H100 | H100-SPOT | 50% | 当前高端 AI GPU 价格锚 | 真实/半真实 |
| H200 | H200-SPOT | 30% | 新一代高端 GPU 价格锚 | 真实/半真实 |
| A100 | A100-SPOT-INTERNAL | 10% | 上一代存量高端算力参考 | manual_public |
| B200 | B200-SPOT-INTERNAL | 10% | Blackwell 前沿算力参考 | manual_public/reference |

v0.1 不建议纳入 RTX 4090、RTX 5090、L40S 等，因为消费级/准专业卡的租赁场景、服务质量、显存规格与 H100/H200/B200/A100 差异较大。

### 4.3 计算方法
```text
GPU-BASKET Price = 0.50*P_H100 + 0.30*P_H200 + 0.10*P_A100 + 0.10*P_B200
GPU-BASKET Index = Current Basket Price / Base Basket Price * 1000
```
缺失处理：某一成分缺失时，剩余权重按比例重新归一化。
```text
adjusted_weight_i = original_weight_i / sum(available_original_weights)
```

### 4.4 输出 JSON
```json
{
  "symbol": "GPU-BASKET",
  "display_name": "AI GPU Basket",
  "category": "External Compute",
  "type": "basket_price_index",
  "unit": "Index Points",
  "secondary_unit": "USD / weighted GPU-hour",
  "status": "active_demo",
  "latest": null,
  "basket_price_usd_per_gpu_hour": null,
  "components": [
    {
      "component": "H100",
      "linked_symbol": "H100-SPOT",
      "weight": 0.5
    },
    {
      "component": "H200",
      "linked_symbol": "H200-SPOT",
      "weight": 0.3
    },
    {
      "component": "A100",
      "linked_symbol": "A100-SPOT-INTERNAL",
      "weight": 0.1
    },
    {
      "component": "B200",
      "linked_symbol": "B200-SPOT-INTERNAL",
      "weight": 0.1
    }
  ],
  "methodology": "Weighted basket of selected public AI GPU rental prices, normalized to an index base of 1000."
}
```
前端文案：Tracks the weighted price level of selected AI GPUs across public rental markets. 中文：追踪主流 AI GPU 在公开租赁市场中的加权综合价格水平。

## 5. H200/H100-PREMIUM

### 5.1 定义
H200/H100-PREMIUM 衡量 H200 GPU 相对于 H100 GPU 的公开租赁价格溢价水平。它是价差类标的，不直接采集外部数据，只由 H100-SPOT 和 H200-SPOT 派生。

### 5.2 计算方法
```text
premium_ratio = H200-SPOT / H100-SPOT
premium_pct = (H200-SPOT / H100-SPOT - 1) * 100
```
主显示建议用倍数，例如 1.40x；副显示用百分比，例如 +40.00% over H100。

### 5.3 解读矩阵
| GPU-BASKET | Premium | 含义 |
| --- | --- | --- |
| 上升 | 上升 | 整体算力变贵，且新一代 GPU 更紧缺 |
| 上升 | 下降 | 整体算力变贵，但 H100 涨得更快或 H200 溢价收窄 |
| 下降 | 上升 | 整体价格下降，但 H200 仍相对稀缺 |
| 下降 | 下降 | 整体供给改善，H200 稀缺性也下降 |


### 5.4 derived_indices.json
```json
{
  "H200/H100-PREMIUM": {
    "calculation_method": "ratio",
    "base_symbol": "H100-SPOT",
    "quote_symbol": "H200-SPOT",
    "inputs": {
      "h100_spot": null,
      "h200_spot": null
    },
    "outputs": {
      "premium_ratio": null,
      "premium_pct": null
    },
    "formula": {
      "premium_ratio": "H200-SPOT / H100-SPOT",
      "premium_pct": "(H200-SPOT / H100-SPOT - 1) * 100"
    },
    "data_mode": "derived",
    "last_updated": null
  }
}
```

## 6. ACU-CodeFix

### 6.1 定义
ACU-CodeFix 衡量主流 AI 模型或 AI 编程代理在标准化代码修复任务中的综合解决能力。它只关注可验证的代码修复任务：给定真实代码仓库、issue、测试用例或修复目标，AI 是否能够生成有效补丁并通过验证。
ACU-CodeFix 不衡量 token 便宜程度、GPU 价格、主观审美、文风或回答是否像人。

### 6.2 主数据源
| 来源 | 权重 | 用途 | 纳入状态 | URL |
| --- | --- | --- | --- | --- |
| SWE-bench Verified | 75% | 真实 GitHub issue 修复能力 | 主指数 | https://www.swebench.com/verified.html |
| Aider Polyglot Benchmark | 25% | 多语言代码编辑/补丁生成能力 | 主指数 | https://aider.chat/docs/leaderboards/ |
| LiveCodeBench | 0% | 代码生成/竞赛式编程参考 | reference_only | https://livecodebench.github.io/ |

SWE-bench Verified 是 human-filtered subset，共 500 个实例；Aider Polyglot 测试 225 个跨 C++、Go、Java、JavaScript、Python、Rust 的 Exercism 编程练习。

### 6.3 原始数据表 acu_codefix_raw.csv
```csv
date,model_id,display_name,provider,base_model,agent_scaffold,run_mode,swe_resolved_pct,swe_resolved_count,swe_total_count,swe_source_url,aider_score_pct,aider_cost_usd,aider_source_url,livecodebench_score_pct,livecodebench_source_url,api_available,notes
```
字段规则：SWE 分数可用 resolved_pct，也可用 resolved_count / total_count * 100 计算；Aider score_pct 若可用直接使用；成本不进入 ACU-CodeFix，而进入 ACU-Coding/USD。

### 6.4 代理框架处理规则
SWE-bench Verified 的结果通常是“模型 + agent scaffold + 工具调用 + 搜索策略 + patch 流程”，不是裸模型能力。必须分别记录 base_model、agent_scaffold、run_mode。run_mode 可取 official_agentic、model_native、internal_standard_agent。

### 6.5 单模型分数
```text
SWE_Score = swe_resolved_pct 或 resolved_count / total_count * 100
Aider_Score = aider_score_pct
Model_CodeFix_Score = (w_swe*SWE_Score + w_aider*Aider_Score) / (w_swe + w_aider)
w_swe = 0.75 if SWE_Score available else 0
w_aider = 0.25 if Aider_Score available else 0
```
缺失值不能当作 0；缺失的 benchmark 被排除，剩余权重重新归一化。

### 6.6 Excel 公式
假设 H 列 = swe_resolved_pct，L 列 = aider_score_pct，Q 列 = api_available，R 列 = Model_CodeFix_Score。
```excel
=IF((IF(ISNUMBER(H2),0.75,0)+IF(ISNUMBER(L2),0.25,0))=0,"",(IF(ISNUMBER(H2),0.75*H2,0)+IF(ISNUMBER(L2),0.25*L2,0))/(IF(ISNUMBER(H2),0.75,0)+IF(ISNUMBER(L2),0.25,0)))
```
候选池：
```excel
=IF(AND(Q2=1,ISNUMBER(R2)),1,0)
```

### 6.7 模型篮子
ACU-CodeFix 使用 Top 5 eligible models / agents 的去极值平均。步骤：计算所有 Model_CodeFix_Score；剔除 api_available=0；按分数降序；取 Top 5；满 5 个则去最高和最低，对剩余 3 个平均；有效模型 3-4 个则直接平均；少于 3 个则 insufficient_data。
```text
CodeFix_Basket_Score = trimmed_mean(Top5 Model_CodeFix_Score)
ACU-CodeFix = CodeFix_Basket_Score / 50 * 1000 = CodeFix_Basket_Score * 20
```

### 6.8 seed CSV 临时数据
以下数据只作为 manual_public seed，用于跑通 demo。正式发布前必须逐行复核来源、模型版本、agent scaffold 与评测设置。
```csv
date,model_id,display_name,provider,base_model,agent_scaffold,run_mode,swe_resolved_pct,swe_resolved_count,swe_total_count,swe_source_url,aider_score_pct,aider_cost_usd,aider_source_url,livecodebench_score_pct,livecodebench_source_url,api_available,notes
2026-05-29,openai_gpt5_high,GPT-5 high,OpenAI,GPT-5,Aider,model_native,74.9,,,https://openai.com/index/introducing-gpt-5/,88.0,29.08,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
2026-05-29,openai_gpt5_medium,GPT-5 medium,OpenAI,GPT-5,Aider,model_native,,,,,86.7,17.69,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
2026-05-29,anthropic_claude_opus_4_5_high,Claude Opus 4.5 high reasoning,Anthropic,Claude Opus 4.5,mini-SWE-agent,official_agentic,76.8,,500,https://www.swebench.com/,,,,,1,temporary_seed
2026-05-29,google_gemini_3_flash_high,Gemini 3 Flash high reasoning,Google,Gemini 3 Flash,mini-SWE-agent,official_agentic,75.8,,500,https://www.swebench.com/,,,,,1,temporary_seed
2026-05-29,google_gemini_2_5_pro_0605,Gemini 2.5 Pro Preview 06-05 32k think,Google,Gemini 2.5 Pro,Aider,model_native,,,,,83.1,49.88,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
2026-05-29,deepseek_v3_2_exp_reasoner,DeepSeek V3.2 Exp Reasoner,DeepSeek,DeepSeek V3.2 Exp,Aider,model_native,,,,,74.2,1.30,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
2026-05-29,deepseek_v3_2_exp_chat,DeepSeek V3.2 Exp Chat,DeepSeek,DeepSeek V3.2 Exp,Aider,model_native,,,,,70.2,0.88,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
2026-05-29,qwen3_coder_next,Qwen3-Coder-Next,Alibaba / Qwen,Qwen3-Coder-Next,MiniSWE-Agent,official_agentic,71.1,,500,https://arxiv.org/html/2603.00729v1,,,,,1,temporary_seed
2026-05-29,anthropic_claude_opus_4_20250514,Claude Opus 4 20250514 32k thinking,Anthropic,Claude Opus 4,Aider,model_native,,,,,72.0,65.75,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
2026-05-29,anthropic_claude_sonnet_4_20250514,Claude Sonnet 4 20250514 32k thinking,Anthropic,Claude Sonnet 4,Aider,model_native,,,,,61.3,26.58,https://aider.chat/docs/leaderboards/,,,1,temporary_seed
```

### 6.9 输出 JSON
```json
{
  "symbol": "ACU-CodeFix",
  "display_name": "ACU CodeFix",
  "category": "ACU Capability",
  "unit": "Index Points",
  "latest": null,
  "codefix_basket_score": null,
  "model_count": null,
  "confidence": "Medium",
  "data_mode": "manual_public",
  "methodology": "Top-5 trimmed mean of standardized SWE-bench Verified and Aider Polyglot scores, scaled to 1000 = 50% CodeFix Basket Score."
}
```

## 7. ACU-Coding/USD

### 7.1 定义
ACU-Coding/USD 衡量每 1 美元能够购买到多少标准化 AI 代码修复能力。它是能力 / 成本，不是单纯能力榜。

### 7.2 成本源优先级
| 优先级 | 成本源 | 使用方式 |
| --- | --- | --- |
| P0 | Aider Polyglot 实测成本 | 如果存在 aider_cost_usd，优先使用 |
| P1 | 官方 API pricing | OpenAI、Anthropic、Google Gemini、DeepSeek、Qwen 等官方价格 |
| P2 | OpenRouter / 第三方聚合 | 仅 reference，需标注路由差异 |
| P3 | 人工估算 | 只可用于 demo，不可正式发布 |

官方价格源：OpenAI https://openai.com/api/pricing/；Anthropic https://platform.claude.com/docs/en/about-claude/pricing；Gemini https://ai.google.dev/gemini-api/docs/pricing；DeepSeek https://api-docs.deepseek.com/quick_start/pricing

### 7.3 原始数据表 acu_coding_usd_raw.csv
```csv
date,model_id,display_name,provider,model_codefix_score,aider_score_pct,aider_cost_usd,input_price_per_mtok,cached_input_price_per_mtok,output_price_per_mtok,pricing_source_url,currency,api_available,cost_mode,notes
```

### 7.4 Aider 成本口径
```text
Aider_Task_Count = 225
Aider_Solved_Count = aider_score_pct / 100 * 225
Aider_Solved_Per_USD = Aider_Solved_Count / aider_cost_usd
```
示例：aider_score_pct=88.0，aider_cost_usd=29.08，则 solved=198，solved_per_usd=6.81。

### 7.5 官方 API 成本口径
当没有 Aider 成本时，使用标准任务画像估算。
```text
Standard_CodeFix_Task_v0.1:
standard_input_tokens = 200000
standard_cached_input_tokens = 0
standard_output_tokens = 30000
Standard_Task_Cost_USD = 0.2*input_price_per_mtok + 0.03*output_price_per_mtok
Official_API_Efficiency_Raw = (model_codefix_score / 100) / Standard_Task_Cost_USD
```
v0.1 不使用 cached input 折扣，避免不同平台缓存策略不可比。

### 7.6 总效率、门槛与归一化
```text
如果有 Aider 成本：Model_Coding_USD_Raw = Aider_Solved_Per_USD
否则若有官方 API 价格：Model_Coding_USD_Raw = Official_API_Efficiency_Raw
纳入门槛：model_codefix_score >= 50；api_available=1；raw_efficiency 有效
Model_Coding_USD_Index_Score = ln(1 + raw_efficiency) / ln(11) * 1000
```
这里设定 10 expected successful tasks per USD = 1000 points。对数压缩用于防止极低价模型把指数打爆。

### 7.7 Excel 公式
```excel
Aider solved per USD: =IF(AND(ISNUMBER(F2),ISNUMBER(G2),G2>0),(F2/100*225)/G2,"")
Standard task cost: =IF(AND(ISNUMBER(H2),ISNUMBER(J2)),0.2*H2+0.03*J2,"")
Official API efficiency: =IF(AND(ISNUMBER(E2),ISNUMBER(P2),P2>0),(E2/100)/P2,"")
Raw efficiency: =IF(ISNUMBER(O2),O2,IF(ISNUMBER(Q2),Q2,""))
Eligible: =IF(AND(M2=1,ISNUMBER(E2),E2>=50,ISNUMBER(R2)),1,0)
Normalized score: =IF(S2=1,LN(1+R2)/LN(11)*1000,"")
```

### 7.8 seed CSV 临时数据
```csv
date,model_id,display_name,provider,model_codefix_score,aider_score_pct,aider_cost_usd,input_price_per_mtok,cached_input_price_per_mtok,output_price_per_mtok,pricing_source_url,currency,api_available,cost_mode,notes
2026-05-29,openai_gpt5_high,GPT-5 high,OpenAI,88.0,88.0,29.0829,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,openai_gpt5_medium,GPT-5 medium,OpenAI,86.7,86.7,17.6930,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,google_gemini_2_5_pro_0605_32k,Gemini 2.5 Pro Preview 06-05 32k think,Google,83.1,83.1,49.8822,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,deepseek_v3_2_exp_reasoner,DeepSeek V3.2 Exp Reasoner,DeepSeek,74.2,74.2,1.3045,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,anthropic_claude_opus_4_20250514_32k,Claude Opus 4 20250514 32k thinking,Anthropic,72.0,72.0,65.7484,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,deepseek_v3_2_exp_chat,DeepSeek V3.2 Exp Chat,DeepSeek,70.2,70.2,0.8800,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,anthropic_claude_sonnet_4_20250514_32k,Claude Sonnet 4 20250514 32k thinking,Anthropic,61.3,61.3,26.5755,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,kimi_k2,Kimi K2,Moonshot / Kimi,59.1,59.1,1.2357,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,deepseek_r1,DeepSeek R1,DeepSeek,56.9,56.9,5.4193,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,google_gemini_2_5_flash_0520_24k,Gemini 2.5 Flash Preview 05-20 24k think,Google,55.1,55.1,8.5625,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,deepseek_v3_0324,DeepSeek V3 0324,DeepSeek,55.1,55.1,1.1164,,,,https://aider.chat/docs/leaderboards/,USD,1,aider_empirical,temporary_seed
2026-05-29,qwen3_235b_a22b_no_think,Qwen3 235B A22B no think,Alibaba / Qwen,59.6,59.6,,,,,https://aider.chat/docs/leaderboards/,USD,1,missing_cost,temporary_seed; do not include until valid cost added
```

### 7.9 模型篮子与指数
Top 5 normalized scores，满 5 个则去最高和最低后平均；3-4 个直接平均；少于 3 个 insufficient_data。
```text
ACU-Coding/USD = trimmed_mean(Top5 Model_Coding_USD_Index_Score)
```

## 8. ACU-Reasoning

### 8.1 定义
ACU-Reasoning 衡量主流 AI 模型在复杂推理任务中的综合解决能力，重点覆盖数学推理、科学推理和动态客观推理任务。它不是“模型智商指数”，也不是主观聊天体验榜。

### 8.2 核心数据源与权重
| 来源 | 权重 | 用途 | 备注 |
| --- | --- | --- | --- |
| GPQA Diamond | 35% | 高难度科学推理 | 若给出百分比，直接作为 GPQA_Score |
| AIME 2025 / 2024 | 35% | 高难度数学推理 | 优先 2025；只有 2024 时乘 0.90 折扣 |
| LiveBench Reasoning / Math | 30% | 动态客观推理与数学 | 优先子项，不直接使用 overall score |
| Artificial Analysis Intelligence Index | 0% | 外部校验 | reference_only，不直接作为主指数 |

LiveBench 的价值在于动态更新、客观答案和 contamination-limited 设计。官方页面显示其覆盖多任务、多类别，并会继续发布更难任务。

### 8.3 原始数据表 acu_reasoning_raw.csv
```csv
date,model_id,display_name,provider,base_model,run_mode,gpqa_diamond_score_pct,gpqa_source_url,aime_year,aime_score_pct,aime_source_url,livebench_reasoning_score,livebench_math_score,livebench_data_analysis_score,livebench_source_url,artificial_analysis_index,artificial_analysis_source_url,api_available,notes
```

### 8.4 标准化公式
```text
GPQA_Score = gpqa_diamond_score_pct
AIME_Adjusted_Score = AIME_Score * 1.00 if year=2025
AIME_Adjusted_Score = AIME_Score * 0.90 if year=2024
LiveBench_Score = 0.50*Reasoning + 0.35*Math + 0.15*DataAnalysis  # 三项都有
LiveBench_Score = 0.60*Reasoning + 0.40*Math  # 只有两项
```
如果只有 LiveBench overall score，则 reference_only，不进入 ACU-Reasoning。

### 8.5 单模型综合分数
```text
Model_Reasoning_Score = (0.35*GPQA + 0.35*AIME_Adjusted + 0.30*LiveBench) / available_weights_sum
缺失值不当 0，缺失项排除并重新归一化。
```
纳入标准：至少有 GPQA、AIME、LiveBench 中任意一个有效分数；api_available=1；来源可追溯。只有一类数据默认 Low confidence，进入观察池；主指数优先使用 Medium/High。

### 8.6 Excel 公式
```excel
AIME adjusted: =IF(ISNUMBER(J2),J2*IF(I2=2025,1,IF(I2=2024,0.9,1)),"")
LiveBench score: =IF(AND(ISNUMBER(L2),ISNUMBER(M2),ISNUMBER(N2)),0.5*L2+0.35*M2+0.15*N2,IF(AND(ISNUMBER(L2),ISNUMBER(M2)),0.6*L2+0.4*M2,""))
Model reasoning score: =IF((IF(ISNUMBER(G2),0.35,0)+IF(ISNUMBER(S2),0.35,0)+IF(ISNUMBER(T2),0.3,0))=0,"",(IF(ISNUMBER(G2),0.35*G2,0)+IF(ISNUMBER(S2),0.35*S2,0)+IF(ISNUMBER(T2),0.3*T2,0))/(IF(ISNUMBER(G2),0.35,0)+IF(ISNUMBER(S2),0.35,0)+IF(ISNUMBER(T2),0.3,0)))
```

### 8.7 指数计算
```text
Reasoning_Basket_Score = trimmed_mean(Top5 Model_Reasoning_Score)
ACU-Reasoning = Reasoning_Basket_Score / 50 * 1000 = Reasoning_Basket_Score * 20
```
前端显示：ACU-Reasoning Official + Reasoning Nowcast。能力指数不应强行实时跳动，正式值只在新 benchmark 或新分数出现时变化。

### 8.8 输出 JSON
```json
{
  "symbol": "ACU-Reasoning",
  "display_name": "ACU Reasoning",
  "category": "ACU Capability",
  "unit": "Index Points",
  "latest": null,
  "reasoning_basket_score": null,
  "model_count": null,
  "confidence": "Medium",
  "data_mode": "manual_public",
  "methodology": "Top-5 trimmed mean of standardized GPQA Diamond, AIME and LiveBench reasoning/math scores, scaled to 1000 = 50 Reasoning Basket Score."
}
```

## 9. ACU-CPI

### 9.1 定义
ACU-CPI = AI Capability Productivity Index，中文为 AI 使用能力生产率指数。它衡量单位经济成本下，市场可获得的综合 AI 使用能力水平。CPI 在本项目中不是 Consumer Price Index。

### 9.2 子指数与权重
| 组件 | 权重 | 角色 |
| --- | --- | --- |
| ACU-CodeFix | 35% | 代码修复能力，最接近可验证生产力 |
| ACU-Reasoning | 35% | 复杂推理能力，高阶 AI 使用能力核心 |
| ACU-Coding/USD | 30% | 单位美元代码能力，商业可用性和成本效率 |


### 9.3 为什么用几何平均
不能简单算术平均。三个子指数的波动来源不同，能力项更新慢，价格效率项更新较快；而且 ACU-Coding/USD 可能因极低价模型大幅波动。加权几何平均可以限制单一项极端值对总指数的支配。

### 9.4 正式指数公式
```text
CF = ACU-CodeFix
RS = ACU-Reasoning
CU = ACU-Coding/USD
ACU-CPI = 1000 * (CF/1000)^0.35 * (RS/1000)^0.35 * (CU/1000)^0.30
```
如果三个子指数都等于 1000，则 ACU-CPI=1000。

### 9.5 Official 与 Nowcast
ACU-CPI 必须分为 Official 与 Nowcast。Official 严肃、稳定、可复算；Nowcast 更快，但置信度较低。
| 版本 | 输入 | 更新频率 | 用途 |
| --- | --- | --- | --- |
| ACU-CPI Official | ACU-CodeFix Official、ACU-Reasoning Official、ACU-Coding/USD Daily | 每日检查，事件驱动 | 正式展示值 |
| ACU-CPI Nowcast | 新模型、API 价格、第三方公开 eval、可用性变化 | 小时级检查 | 产品活性与预估趋势 |

Nowcast 不允许使用社交媒体吹捧、demo 视频、无法复查截图、主观评价或无来源排行榜。

### 9.6 缺失值处理
```text
缺失项不参与计算，剩余权重重新归一化。
至少 2 个子指数有效才能发布 ACU-CPI。
adjusted_weight_i = original_weight_i / sum(original_weight_i for available indices)
ACU-CPI = 1000 * product((Index_i/1000)^adjusted_weight_i)
```

### 9.7 输入与输出 CSV
acu_cpi_inputs.csv
```csv
date,sub_index_symbol,official_value,nowcast_value,weight,data_mode,last_updated,last_checked,confidence,notes
```
acu_cpi_index_history.csv
```csv
date,official_value,nowcast_value,change_24h_pct,change_7d_pct,codefix_value,reasoning_value,coding_usd_value,confidence,data_mode,last_updated,last_checked
```

### 9.8 输出 JSON
```json
{
  "symbol": "ACU-CPI",
  "display_name": "ACU Capability Productivity Index",
  "category": "ACU Composite",
  "unit": "Index Points",
  "official_value": null,
  "nowcast_value": null,
  "latest": null,
  "components": [
    {
      "symbol": "ACU-CodeFix",
      "weight": 0.35,
      "confidence": "Medium"
    },
    {
      "symbol": "ACU-Reasoning",
      "weight": 0.35,
      "confidence": "Medium"
    },
    {
      "symbol": "ACU-Coding/USD",
      "weight": 0.3,
      "confidence": "Medium"
    }
  ],
  "confidence": "Medium",
  "data_mode": "official_plus_nowcast",
  "methodology": "Weighted geometric mean of ACU-CodeFix, ACU-Reasoning and ACU-Coding/USD."
}
```

## 10. 更新频率与状态设计

| 层级 | 标的 | 正式值更新 | 前端检查 | 备注 |
| --- | --- | --- | --- | --- |
| Market Data | H100-SPOT / H200-SPOT | 10-60 分钟 | 5-15 分钟 | 价格类可高频 |
| Market Data | GPU-BASKET / Premium | 跟随组件 | 5-15 分钟 | 派生计算 |
| Capability | ACU-CodeFix | 事件驱动，每日检查 | 1 小时 | 无新 benchmark 则横盘 |
| Capability | ACU-Reasoning | 事件驱动，每日检查 | 1 小时 | 无新 benchmark 则横盘 |
| Productivity | ACU-Coding/USD | 日更，价格可小时级检查 | 15-60 分钟 | 能力不变时价格可变 |
| Composite | ACU-CPI Official | 事件驱动 | 15-60 分钟 | 子指数变则重算 |
| Composite | ACU-CPI Nowcast | 小时级检查 | 5-15 分钟 | 标明估算与置信度 |

前端必须区分 last_checked 与 last_updated。能力指数长期不变不是产品失败，而是 benchmark 未更新；页面应显示“系统已检查，无新 benchmark 数据”。

状态标签：Live = 价格类高频刷新；Checked = 已检查来源但指数未变；Updated = 发现新数据并重算；Simulated = demo 模拟历史，严禁冒充真实历史。

## 11. 前端 Dashboard 结构

首页不做交易，只做 market data dashboard。分两块：
```text
External Compute Indices
  H100-SPOT
  H200-SPOT
  GPU-BASKET
  H200/H100-PREMIUM
ACU Dashboard
  ACU-CodeFix
  ACU-Coding/USD
  ACU-Reasoning
  ACU-CPI
```
每张卡片必须有：symbol、display_name、latest、unit、change_24h、change_7d、confidence、data_mode、last_updated、last_checked、source_count。
底部必须写：External data uses public reference sources. Some historical series are simulated for demo purposes.

## 12. 后端服务划分
```text
backend/app/adapters/vast.py
backend/app/adapters/runpod.py
backend/app/adapters/lambda_cloud.py
backend/app/adapters/aws.py
backend/app/services/h100_spot.py
backend/app/services/h200_spot.py
backend/app/services/gpu_basket.py
backend/app/services/premium.py
backend/app/services/acu_codefix.py
backend/app/services/acu_coding_usd.py
backend/app/services/acu_reasoning.py
backend/app/services/acu_cpi.py
backend/app/routers/indices.py
```
服务层规则：adapter 只负责抓取和标准化原始来源；service 负责计算指数；router 只返回 API JSON，不包含业务计算。

## 13. 实施清单

### 13.1 Day 1
- 建立 instrument_master.json，并录入 8 个标的。
- 建立 source_prices.json，至少录入 H100/H200 的 Vast、RunPod、Lambda/AWS reference 行。
- 建立 acu_codefix_raw.csv 与 acu_coding_usd_raw.csv，先使用 seed 表跑通。
- 实现 /api/dashboard/overview mock。
- 前端完成 8 张卡片 + 2 个板块布局。

### 13.2 Day 2
- 接入 H100-SPOT 与 H200-SPOT 的至少一个半自动来源。
- 实现 GPU-BASKET 和 H200/H100-PREMIUM 派生计算。
- 跑通 ACU-CodeFix、ACU-Coding/USD 的 CSV -> model_scores -> index_history。
- ACU-Reasoning 先录入 raw 模板，Official 可以为空，Nowcast 可以 simulated 但必须标注。
- 部署 demo。

### 13.3 不要做
- 不做真实交易；不做订单簿；不做永续 funding；不做用户登录；不做结算价；不宣称正式授权数据；不把 simulated history 当真实历史。

## 14. 风险与合规口径

所有 v0.1 指数都是 demo-stage public reference indices，不代表正式授权指数、真实成交价、结算价或投资建议。外部数据可能受到地区、库存、SLA、网络、存储、租期、促销、实例规格和刷新频率影响。ACU 数据可能受到 benchmark 污染、agent scaffold 差异、模型版本差异、API 可用性、官方价格变化、第三方榜单更新时间不一致等影响。
对外应使用“public reference”“methodology demo”“nowcast estimate”“not for settlement”的表达。


## 15. 最小可运行计算管线

### 15.1 计算顺序

```text
1. load instrument_master.json
2. load source_prices.json
3. compute H100-SPOT
4. compute H200-SPOT
5. compute GPU-BASKET
6. compute H200/H100-PREMIUM
7. load acu_codefix_raw.csv
8. compute acu_codefix_model_scores.csv
9. compute acu_codefix_index_history.csv
10. load acu_coding_usd_raw.csv
11. compute acu_coding_usd_model_scores.csv
12. compute acu_coding_usd_index_history.csv
13. load acu_reasoning_raw.csv
14. compute acu_reasoning_model_scores.csv
15. compute acu_reasoning_index_history.csv
16. load acu_cpi_inputs.csv
17. compute acu_cpi_index_history.csv
18. merge all latest values into /api/dashboard/overview
```

### 15.2 每次运行后的硬性校验

- 每个 latest 必须有 unit。
- 每个 source 必须有 source_url。
- include_in_index=true 的外部价格必须 price_usd_per_gpu_hour > 0。
- derived 指数不能直接写死，应从输入标的读取。
- ACU 缺失值不能当 0。
- simulated history 必须在 data_mode 中标记 simulated。
- Official 与 Nowcast 必须分字段，不得相互覆盖。
- dashboard 返回值中必须同时包含 last_updated 和 last_checked。

### 15.3 Dashboard 验收标准

```text
页面顶部能看到 8 个核心标的；
每个标的有当前值、单位、24h change、7d change；
H100/H200 有数据源明细；
GPU-BASKET 和 Premium 是自动派生；
ACU-CodeFix 能显示模型池和 CodeFix Basket Score；
ACU-Coding/USD 能显示单位美元效率；
ACU-Reasoning 能显示 Official 与数据检查状态；
ACU-CPI 能显示 Official + Nowcast；
页面底部明确写明 public reference / simulated demo / not for settlement。
```

### 15.4 第一版开发优先级

```text
P0：instrument_master.json + /api/dashboard/overview + 8 张卡片
P0：H100-SPOT 手工公开价格 + H200-SPOT 手工公开价格
P0：GPU-BASKET / Premium 派生公式
P0：ACU-CodeFix 与 ACU-Coding/USD 使用 seed CSV 跑通
P1：ACU-Reasoning raw 表和 Official/Nowcast 字段
P1：历史数据生成与 sparkline
P2：自动 adapter、定时任务、数据库持久化、数据源差异审计
```

## 16. 资料来源清单

- vast_pricing: https://vast.ai/pricing
- vast_h100: https://vast.ai/pricing/gpu/H100-PCIE
- vast_h200: https://vast.ai/pricing/gpu/H200
- runpod_pricing: https://www.runpod.io/pricing
- runpod_h200: https://www.runpod.io/gpu-models/h200
- lambda_pricing: https://lambda.ai/pricing
- lambda_cloud: https://lambda.ai/cloud
- aws_capacity_blocks: https://aws.amazon.com/ec2/capacityblocks/pricing/
- swe_bench: https://www.swebench.com/
- swe_bench_verified: https://www.swebench.com/verified.html
- aider: https://aider.chat/docs/leaderboards/
- livebench: https://livebench.ai/
- livebench_paper: https://arxiv.org/abs/2406.19314
- artificial_analysis: https://artificialanalysis.ai/
- artificial_analysis_method: https://artificialanalysis.ai/methodology/intelligence-benchmarking
- openai_pricing: https://openai.com/api/pricing/
- anthropic_pricing: https://platform.claude.com/docs/en/about-claude/pricing
- gemini_pricing: https://ai.google.dev/gemini-api/docs/pricing
- deepseek_pricing: https://api-docs.deepseek.com/quick_start/pricing