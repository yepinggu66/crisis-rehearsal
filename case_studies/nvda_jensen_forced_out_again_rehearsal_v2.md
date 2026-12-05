# Crisis Rehearsal Pro 0.5.0 — 黄仁勋再次被逼辞职 · 英伟达危机预演完整报告（第二轮）

## English Summary (overseas audience)

> **Date**: December 5, 2026 (Asia/Shanghai)  
> **Engine**: `Crisis Rehearsal Pro 0.5.0` (rule engine + explicit 8-group × 8-channel × 72-hour dynamics)  
> **Scenario type**: Forward hypothetical stress test. **As of 2026-12-05 there is no public report that Jensen Huang has been forced to resign a second time.**  
> **Prior dossiers**: [Post-Jensen Boardroom Rehearsal (Nov 22)](./nvda_post_jensen_boardroom_rehearsal.md) · [Jensen Reinstatement & Musk Alliance (Nov 23 / 25)](./nvda_jensen_return_musk_alliance_rehearsal.md) · [Jensen's Tightrope & 90-Day Market Stress Test (Nov 25)](./nvda_jensen_tightrope_90d_market_rehearsal.md)  
> **Labels used below**: **事实** (sourced fact) · **引擎预演输出** (engine output) · **情景假设与分析师判断** (scenario assumption or analyst judgment)  
> **Disclaimer**: This is **not** a forecast and **not** financial, investment, legal, or regulatory advice.

This case study asks what NVIDIA would actually face if Jensen Huang were forced out again — after the 11-12 resignation, the 11-23 reinstatement, the 12-03 Senate hearing, and the 12-04 10-Q delay with a disclosed material weakness. Three things are kept strictly separate: sourced facts, `Crisis Rehearsal Pro 0.5.0` engine output, and a transparent event-shock scenario layer that is **not** engine output and **not** a forecast.

**Headline results (numbers only from the engine or sourced prices):**

- **引擎预演输出.** Option B (an independent-director-led, transparent transition) is recommended in **all 11 crisis-type calibrations** and in **all 242** shock × delay × evidence grid cells. Residual ranges: B **0.355–0.663**, A (silence) **0.564–0.781**, C (confrontation) **0.697–0.976**. No flip.
- **引擎预演输出.** Speed inside B is what matters. At shock **0.80**, B at **T+0** has residual **0.383** (2 flags); at **T+1h** it is **0.483** (3 flags). Confrontation saturates at **V_max 1.0**, **130h** tail, residual **1.0**.
- **引擎预演输出.** In the financial-reporting calibration (10-Q / material weakness), the top risks are investor pressure **0.895** and short-seller scrutiny **0.791**, and even B is rated high risk (**0.66**).
- **事实 / 引擎预演输出.** All 12 engine one-day 90% forecast bands failed the 2% skill gate (best skill: SMH **0.7%**). In the crisis window, NVDA moved more than the band's ±**4.06%** half-width on **38.5%** of days vs **8.4%** before; realized vol rose from **37%** to **112%**.
- **情景假设（不是预测）.** First-day NVDA bands from the 12-04 close **$138.81**: S1 orderly handover **−4.34% to +6.30%** ($132.79–$147.56); S2 delay + White House reversal **−14.01% to −6.87%** ($119.36–$129.27); S3 confrontation + 10-Q loss of control **−32.68% to −19.02%** ($93.45–$112.41; SMCI mid-cap anchor, an extreme bound for a mega-cap); S4 upside **+17.35% to +31.48%** ($162.89–$182.51).

**Validation (honest status):** as downloaded, pytest **116/117** passed (`test_evidence_endpoint` returned 409); `crh evidence verify` failed (exit 4) on `market/nvda.csv` and `market/btcusdt.csv`. Those two CSVs match the engine repository HEAD byte-for-byte; the committed `evidence.sha256` manifest is stale. After `crh evidence rebuild` in a scratch copy only, **46** files verified and **117/117** tests passed. The private engine repository was not modified.

---

## 0. 执行摘要：最关键的五个决定

> **核心结论（引擎预演输出）**：在 242 个「冲击强度 × 决策延迟 × 是否有证据」组合和 11 种危机类型下，引擎每一次都推荐 B：由独立董事主导、透明地完成过渡。真正决定结果的不是选不选 B，而是 B 能不能在 T+0 到 T+3 小时内落地。晚一步，「渠道停供」这个不可逆标记就会触发；放到英伟达身上，对应的是大客户转单和多元化采购。

1. **3 小时内签发单一口径：临时 CEO 人选、独立调查时间表、10-Q 补交日期。**  
   引擎依据：shock 0.80 时，T+0 执行 B 的剩余风险是 0.383（2 个标记）；T+1 执行是 0.483（3 个标记）。
2. **主动配合国会调取文件，不走对抗路线。**  
   引擎依据：C 路径在所有组合里声量都顶到 1.0，尾长 130h，剩余风险 1.0。
3. **把 10-Q 和内控重大缺陷当成第一危机，而不是附带问题。**  
   引擎依据：危机类型取「财务造假」时，前三风险是股价与投资者压力 0.895、做空与财务质疑 0.791，而且连 B 都被判为高风险（0.66）。
4. **24 小时内把核心云客户的交付承诺落到书面。**  
   情景依据：11-09 与 11-12 NVDA 下跌时 AVGO、AMD 上涨，说明只涉及领导层的冲击会让需求转向替代品。
5. **提前写好白宫两种翻转方向的应对：公开施压要求复职，或撤回背书。**  
   事实依据：特朗普 12-04 称可以「很容易改变主意」；11-23 复职当日 NVDA +31.48%，12-04 下跌 −7.81%，政治表态是最大的单日波动来源。

---

## 1. 事实库与时间线

**标注：事实。** 来源见每一行；股价为 Yahoo Finance 日线收盘，单位美元。

关键收盘价（Yahoo）：10-06 历史高点 **239.24**；11-12 辞任日 **166.19**；11-20 SEC 报道日 **125.53**；11-23 复职日 **165.05**（+31.48%）；12-04 **138.81**。

| 日期 | 事件 | NVDA 当日 | 来源 |
| :--- | :--- | :--- | :--- |
| 10-29 | 《纽约时报》报道黄仁勋成为中国间谍行动目标，指向 Megaspeed 的 Alice Huang | 10-30 −4.22% | AFP 时间线 |
| 11-08 | 黄仁勋承认婚外情，董事会启动调查 | 11-09 −4.27%（开盘 −7.27%） | AFP |
| 11-12 | 辞任总裁、CEO 与董事；Kress 任临时 CEO；Jones 任首任董事长 | −4.34%（开盘 −13.08%） | NVIDIA 新闻稿 |
| 11-17 | Q3 营收 1158 亿美元；董事长称不打算让其复职 | −0.44% | Investing.com / Reuters |
| 11-19 | 加州总检察长 Bonta 向英伟达发出传票 | −3.30% | Yahoo Finance |
| 11-20 | Reuters：SEC 执法人员审查潜在会计问题 | −14.01%，收 125.53 | CNBC |
| 11-23 | 董事会一致投票复职；BIS 把 Megaspeed 等 7 家实体列入实体清单 | +31.48% | NVIDIA / Semafor / 联邦公报 |
| 12-02 | Lutnick 确认 12-17 出席参议院作证 | −3.16% | CNBC |
| 12-03 | 参议院银行委员会听证：承认芯片被走私到中国，Scott 称愿意传唤董事会 | −0.76% | stockanalysis / CBS |
| 12-04 | 特朗普称「很容易改变主意」；收盘后 10-Q 延迟，披露内控重大缺陷 | −7.81%，收 138.81 | Axios / Reuters |

10-06 到 11-20 累计下跌 47.5%；12-04 收盘比 11-23 低 15.9%（Yahoo 收盘价计算）。截至 2026-03-23，BlackRock 持股 7.43%，Vanguard 7.31%，黄仁勋本人 3.58%（代理声明）。

---

## 2. 英伟达真正的危机向量

表中三列分别对应 **事实 / 引擎预演输出 / 情景假设与分析师判断**。

| 向量 | 已证实事实 | 引擎信号 | 分析师判断 |
| :--- | :--- | :--- | :--- |
| 治理 | 董事会 11-17 说不复职、11-23 又一致复职；Semafor 报道正在考虑换董事 | 政策合规 0.79（v2 场景包第一名） | 第二次反转会让董事会自身的公信力成为主要问题 |
| 出口管制与法律 | 承认芯片被走私；实体清单；DOJ 调查 Megaspeed；Megaspeed 有 133 亿美元受管制合同 | 监管立案 0.62；三条路径都触发「监管立案」与「法律追责」标记 | 风险从 CEO 个人延伸到公司层面的执法 |
| 财务报告 | 10-Q 延迟；内控重大缺陷；SEC 审查会计问题；FT 报道 2025 年约 1040 亿美元收入经新加坡入账（经 Yahoo Finance 转引） | 「财务造假」口径下：股价压力 0.895、做空质疑 0.791，B 也是高风险 | 压力最大的一条线，10-Q 截止日就是硬时点 |
| 客户与供应链 | Jassy：长期伙伴、竞合关系；Nadella：「不由我决定」，Vera Rubin 正在扩量 | shock 0.80 时，「渠道停供」标记只有在 T+0 执行 B 才不触发 | 大客户不会断供，但会把增量订单转向 AVGO、AMD 或自研芯片 |
| 人才 | 年度评估从 3 月提前到 12 月（CNBC 11-20） | 引擎有「内部人」群体参数，但不单独输出 | 第二次动荡期间，留住核心架构师是隐性成本 |
| 中国市场 | 北京否认间谍指控，称美方借题实施「技术封锁」（AFP） | 引擎没有地缘政治模块 | 对华收入和合规的不确定性继续上升 |

---

## 3. 硅谷权力地图

**立场一列是带来源的事实**；引擎一列只在引擎有对应群体或标记时填写，其余是 **分析师判断**。

| 一方 | 已知立场（事实） | 引擎对应 | 二次辞任时的倾向（判断） |
| :--- | :--- | :--- | :--- |
| 董事会 / 独立董事 | 董事长 Jones 11-17 说不复职，11-23 又宣布复职；Reuters 采访的治理学者给董事会打了 F | 监管群体：立案标记触发 | 为保住自己而更强硬，或被换掉 |
| 独立调查委员会 | Wachtell 律所主导调查（ESG Dive 12-01） | 无 | 结论发布时间是关键催化剂 |
| 白宫 | 11-23 复职有美国政府参与；12-04 特朗普称可以「很容易改变主意」 | 无（作为注入 INJ-04） | 最大的双向波动来源 |
| 国会 | 两党在 12-03 听证会上都提出质询；Scott 表示愿意传唤董事会；Politico 报道民主党获得新的调查权力 | 监管与原告群体：立案、追责标记触发 | 无论谁当 CEO 都会继续追查 |
| 商务部 / BIS | 实体清单（7 家实体，推定拒绝许可）；Lutnick 12-17 作证 | 监管群体 | 可能扩大清单，转移部分压力 |
| 超大规模云厂商 | Jassy 称是长期伙伴、竞合关系；Nadella 称「不由我决定」，Vera Rubin 继续扩量；Bezos 反对外聘 CEO | 渠道群体：停供标记取决于决策速度 | 多元化采购加速 |
| 马斯克 / xAI 阵营 | 马斯克是 15.8 万人以上联署公开信的签名者之一；复职后 Altman 发文「Jensen!」 | 无 | 公开声援会把事情进一步政治化 |
| AMD / 博通 / 台积电 | 11-09、11-12 AVGO 与 AMD 上涨；11-20、12-04 同步下跌 | 竞品群体：初始立场 −0.6（参数） | 领导层问题对它们是利好，系统性问题则一起下跌 |
| 员工 | 年度评估从 3 月提前到 12 月（CNBC） | 内部人群体：初始立场 +0.15（参数） | 可能支持黄仁勋，也可能出现人才流失（可参照 2023 年 OpenAI 罢免风波中员工的反应） |
| 机构股东 | BlackRock 7.43%、Vanguard 7.31%；Boston Common 呼吁设立独立监督 | 投资者群体：触发门槛 0.30（参数） | 要求公开调查结论并设立独立监督 |
| 中国 | 外交部否认指控 | 无 | 对华业务不确定性上升 |

---

## 4. 股市波动

### 4.1 引擎一日分布带（引擎预演输出，门禁全部未通过）

| 标的 | 12-04 收盘 | 90% 区间 | 区间半宽 |
| :--- | ---: | :--- | ---: |
| NVDA | 138.81 | 133.13 至 144.40 | 4.06% |
| AVGO | 317.18 | 304.06 至 332.90 | 4.55% |
| AMD | 451.14 | 427.31 至 484.97 | 6.39% |
| TSM | 358.41 | 345.65 至 374.03 | 3.96% |
| SMH | 440.79 | 424.61 至 456.47 | 3.61% |
| QQQ | 654.41 | 641.56 至 667.48 | 1.98% |
| MSFT | 450.00 | 438.80 至 460.18 | 2.38% |
| AMZN | 254.52 | 246.73 至 262.83 | 3.16% |
| GOOGL | 285.39 | 277.99 至 294.65 | 2.92% |
| META | 625.70 | 605.39 至 645.81 | 3.23% |
| ORCL | 97.52 | 92.29 至 102.09 | 5.02% |
| MU | 727.08 | 686.86 至 781.43 | 6.50% |

12 个标的里，最好的模型比随机游走最多只好 0.7%（SMH），都低于 2% 的发布门槛，所以引擎拒绝给点位。

### 4.2 危机期间噪声带失真（实测，基于 Yahoo 收盘价）

统计的是 NVDA 单日涨跌超过引擎 90% 区间半宽 4.06% 的天数占比。

| 样本 | 越界天数 | 占比 |
| :--- | ---: | ---: |
| 危机前 226 个交易日 | 19 | 8.4% |
| 危机窗口 26 个交易日 | 10 | 38.5% |

按 90% 区间，正常应在 10% 左右；危机窗口里是它的近 4 倍。NVDA 年化波动率从危机前的 37% 升到危机窗口的 112%。这就是为什么要在引擎之外再叠一层事件情景。

### 4.3 事件情景层（情景假设，不是引擎输出，也不是预测）

算法是透明的算术：历史锚点涨跌 × 实测同业比例。NVDA 价格从 12-04 收盘 138.81 起算。

| 情景 | NVDA 首日幅度 | 对应价格 | 同业算法 |
| :--- | :--- | :--- | :--- |
| S1 有序 B 路径过渡 | −4.34% 至 +6.30% | 132.79 至 147.56 | 同业取 11-09、11-12 两个只涉及领导层的冲击日的实际涨跌（替代效应） |
| S2 拖延 + 白宫翻转 | −14.01% 至 −6.87% | 119.36 至 129.27 | NVDA 幅度 × 系统性冲击日（10-30、11-20、12-04）同业与 NVDA 涨跌比的中位数 |
| S3 C 对抗 + 财报失控 | −32.68% 至 −19.02% | 93.45 至 112.41 | 同 S2 比例法；锚点来自中型股 SMCI，用于超大市值公司时属于压力上限 |
| S4 上行尾：不确定性解除 | +17.35% 至 +31.48% | 162.89 至 182.51 | 同业列 11-23 复职当日的实际涨跌 |

同业首日情景区间：

| 标的 | S1 有序过渡 | S2 拖延翻转 | S3 对抗失控 | S4 上行尾 |
| :--- | :--- | :--- | :--- | :--- |
| AVGO | +5.54% 至 +8.78% | −14.01% 至 −6.87% | −32.68% 至 −19.02% | +3.00% |
| AMD | +5.86% 至 +13.26% | −14.43% 至 −7.08% | −33.66% 至 −19.59% | +6.85% |
| TSM | −1.90% 至 +3.51% | −9.53% 至 −4.67% | −22.22% 至 −12.93% | +14.08% |
| SMH | −1.03% 至 +5.05% | −10.79% 至 −5.29% | −25.16% 至 −14.65% | +15.03% |
| QQQ | −0.32% 至 +3.54% | −5.60% 至 −2.75% | −13.07% 至 −7.61% | +7.00% |
| MSFT | +0.36% 至 +2.75% | −5.18% 至 −2.54% | −12.09% 至 −7.04% | +1.65% |
| AMZN | +0.48% 至 +2.94% | −4.06% 至 −1.99% | −9.48% 至 −5.52% | +3.47% |
| GOOGL | +1.18% 至 +1.79% | −3.92% 至 −1.92% | −9.15% 至 −5.33% | +6.34% |
| META | −0.82% 至 +5.12% | −5.04% 至 −2.47% | −11.76% 至 −6.85% | +6.55% |
| ORCL | −0.99% 至 +3.18% | −16.95% 至 −8.31% | −39.54% 至 −23.01% | +12.34% |
| MU | −1.59% 至 +6.25% | −13.87% 至 −6.80% | −32.35% 至 −18.83% | +19.04% |
| 标普 500 | −0.35% 至 +2.35% | −3.64% 至 −1.79% | −8.50% 至 −4.95% | +4.73% |

历史锚点（Yahoo 收盘价计算）：

| 情景 | 历史锚点 |
| :--- | :--- |
| S1 | NVDA 2026-11-12 −4.34%；INTC 2024-12-02 Gelsinger 被迫离任 −0.50%（5 日 −13.01%）；DIS 2022-11-21 Iger 回归 +6.30% |
| S2 | NVDA 2025-04-16 H20 出口许可费用 −6.87%；NVDA 2026-12-04 −7.81%；TSLA 2018-09-28 SEC 起诉马斯克 −13.90%；NVDA 2026-11-20 −14.01% |
| S3 | SMCI 2024-08-28 10-K 延迟 −19.02%（5 日 −22.67%）；SMCI 2024-10-30 安永辞任审计师 −32.68%（5 日 −43.61%） |
| S4 | TSLA 2018-10-01 与 SEC 和解 +17.35%；NVDA 2026-11-23 复职 +31.48% |

### 4.4 替代还是传染：同业怎么跟（实测）

| 日期 | NVDA | AVGO | AMD | SMH | MSFT |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 11-09 承认婚外情 | −4.27% | +8.78% | +13.26% | +5.05% | +2.75% |
| 11-12 辞任 | −4.34% | +5.54% | +5.86% | −1.03% | +0.36% |
| 11-20 SEC 报道 | −14.01% | −12.19% | −13.25% | −10.60% | −2.77% |
| 11-23 复职 | +31.48% | +3.00% | +6.85% | +15.03% | +1.65% |
| 12-04 10-Q 延迟 | −7.81% | −7.82% | −8.01% | −6.05% | −3.66% |

规律：只涉及领导层的冲击，资金转向替代品；涉及监管和财报的冲击，整个 AI 板块一起跌。危机窗口里 SMH 与 NVDA 的相关系数从危机前的 0.69 升到 0.85。第二次辞任如果和 10-Q 问题叠在一起，更可能走传染路线。

---

## 5. 引擎预演结果（引擎预演输出）

### 5.1 前三风险（规则引擎，v2 场景包）

| 危机类型口径 | 第 1 | 第 2 | 第 3 |
| :--- | :--- | :--- | :--- |
| 政策合规（主口径） | 政策合规红线 0.791 | 股价与投资者压力 0.715 | 监管立案升级 0.619 |
| 财务造假（10-Q 口径） | 股价与投资者压力 0.895 | 做空与财务质疑 0.791 | 媒体二次调查 0.656 |
| 高管言论（第一轮变体） | 高管言论二次伤害 0.79 | 股价与投资者压力 0.74 | 媒体二次调查 0.68 |

主口径的声量指数：T+0h 51 → T+6h 79 → T+24h 67 → T+72h 24。剩余风险：A 0.697（高风险），B 0.496（可接受），C 0.874（高风险）。

### 5.2 跨 11 种危机类型的共识（多口径运行）

前三风险出现频次：媒体二次调查曝光 **10 / 11**；股价与投资者压力 **6 / 11**；监管立案升级 **5 / 11**；高管言论二次伤害 **4 / 11**；做空与财务质疑 **2 / 11**。

B 在 11 种口径下都是剩余风险最低的选项：B 的范围 0.355–0.663，A 0.564–0.781，C 0.697–0.976。

### 5.3 决策卡（8 方群体 × 8 渠道 × 72 小时动力学）

| 情景 | A 沉默 | B 透明处置 ★ | C 对抗 |
| :--- | :--- | :--- | :--- |
| R1：shock 0.80，T+3h | V_max 0.631，尾 130h，剩余 0.834 | V_max 0.332，尾 15h，剩余 0.489 | V_max 1.0，尾 130h，剩余 1.0 |
| R2：shock 0.92，T+24h | 0.629，130h，0.833 | 0.377，37h，0.566 | 1.0，130h，1.0 |

72 小时声量曲线（每 3 小时抽样，引擎输出）：

| 时点 | A 沉默（R1） | B（R1，T+3h） | C 对抗（R1） | B（R2，T+24h） |
| :--- | ---: | ---: | ---: | ---: |
| T+0h | 0.325 | 0.325 | 0.325 | 0.370 |
| T+3h | 0.367 | 0.309 | 0.434 | 0.351 |
| T+12h | 0.468 | 0.086 | 0.962 | 0.302 |
| T+24h | 0.550 | 0.040 | 1.000 | 0.309 |
| T+48h | 0.613 | 0.029 | 1.000 | 0.042 |
| T+72h | 0.630 | 0.025 | 1.000 | 0.030 |

A 在 72 小时内一直没有回落，声量到第 72 小时还在爬升，所以 130h 的尾长是外推出来的。B 拖到 T+24h 时，前 24 小时一直停在 0.30 左右，决策落地后才开始下降。

### 5.4 不可逆标记与门禁

| 项目 | 说明 | 状态 |
| :--- | :--- | :--- |
| 监管立案风险 | 所有组合、所有路径都触发 | 已触发 |
| 法律追责 / 诉讼风险 | 所有组合、所有路径都触发 | 已触发 |
| 渠道下架 / 停供风险 | 只有 B 足够快时才不触发：shock ≤0.85 要在 T+0 执行，≤0.75 要在 T+1h 内，≤0.65 要在 T+2h 内，≤0.55 要在 T+3h 内（共 20 / 121 格） | 取决于速度 |
| 敏感性门禁（前三参数解释 ≤60%） | A 100%，B 96.3%–99.5%，C 0%（顶格饱和） | 未通过 |
| 价格发布门禁（技能 ≥2%） | 12 个标的都没通过 | 未通过 |

---

## 6. 多次运行与敏感性（引擎预演输出）

| 扫描 | 范围 | 结论会不会翻转 | 说明 |
| :--- | :--- | :--- | :--- |
| shock × 延迟 × 证据 | 0.50–1.00 × 0–48h × 有/无（242 格） | 不翻转，全推荐 B | B 的尾长随延迟拉长：14h 到 64h |
| B 力度打折 | 立场改善 0.38 到 0 × 冲击倍数 0.62 到 1.10 | 不翻转 | B 剩余风险从 0.497 升到 0.739，仍低于 A 的 0.834 |
| 单渠道放大系数 | ×0.5 到 ×2.0 | 不翻转 | A 只在 0.816–0.861 之间变化，B 几乎不动 |
| 全部渠道放大系数 | ×0.5 到 ×2.0 | 不翻转 | A 从 0.727 升到 0.989 |
| 群体传染系数 kappa | ×0.5 到 ×2.0 | 不翻转 | B 从 0.297 跳到 0.497：标记数从 1 变成 3 |

门禁为什么没通过：A 路径的结果只受三个病毒式传播渠道（主流媒体、社交、短视频）的放大系数影响，而且摆幅只有 0.011–0.015，说明沉默的坏结果非常稳。B 路径的摆幅几乎全部来自 kappa 和渠道群体的 beta，因为它们决定「渠道停供」标记会不会越过门槛，一个标记就是 0.10 的剩余风险跳变。所以「推荐 B」这个结论很稳，但「B 的剩余风险具体是多少」主要由一个离散门槛决定，引用时要注意。

---

## 7. 90 分钟工作坊注入

由引擎 `workshop` 流程生成，替换掉了通用模板；离线可用，没有外部引用。下列注入是 **人写的情景假设**，不是引擎自动生成的事件预测。

1. **T+00m 假设：二次辞任公告** — 参照 11-12 开盘 −13.08%。产出：指定单一发言人，锁定临时 CEO、调查进度、10-Q 时间表的口径。
2. **T+15m 假设：参议院向董事会送达传票** — 背景：Scott 已表示愿意传唤。产出：文件保全范围，决定由谁代表董事会出面。
3. **T+30m 假设：审计师扩大内控测试范围** — 背景：12-04 披露重大缺陷，SEC 正在审查会计问题。产出：10-Q 若再延期的披露口径。
4. **T+45m 假设：白宫翻转（主持人二选一）** — 背景：「很容易改变主意」。产出：两条支线各写一句回应，记录异议。
5. **T+60m 假设：头部云厂商宣布多元化采购** — 背景：Jassy 说「竞合」，11-09 时 AMD +13.26%。产出：24 小时客户触达名单和交付承诺。
6. **T+75m 假设：BIS 扩大实体清单** — 背景：Megaspeed 133 亿美元合同，Lutnick 12-17 作证。产出：任命临时 CEO，启动 48h B+ 预案。

---

## 8. 72 小时 / 30 天 / 90 天行动方案

**标注：分析师判断**，基于引擎推荐 B 和上面的事实。

1. **0–3 小时** — 首席独立董事签发：临时 CEO、调查时间表、10-Q 日期、对国会的配合口径；关键是赶在「渠道停供」标记触发之前。
2. **3–24 小时** — 前 10 大客户书面确认交付；准备好白宫两种表态的回应稿；启动核心工程师留任方案。
3. **24–72 小时** — 按期提交 10-Q 或提前公布新日期；向国会主动提交文件；公布独立合规监督人。
4. **30 天** — 公布调查结论摘要；董事会增补有 CEO 和技术背景的独立董事；常任 CEO 的遴选标准。
5. **90 天** — 内控整改验证完成；出口合规审计；三年继任与供应链韧性计划。

预警指标：

| 预警指标 | 触发条件 | 对应引擎或情景 |
| :--- | :--- | :--- |
| 10-Q 提交 | 错过公司承诺的补交日期 | 财务口径 B 也是高风险，转向 S3 |
| 董事会传票 | 正式送达 | 监管标记已触发，进入 INJ-02 |
| 白宫表态 | 公开施压或撤回背书 | S2 或 S4 |
| 云客户声明 | 出现「多元化」措辞 | 渠道停供标记 |
| BIS 或 DOJ 行动 | 扩大实体清单或提起诉讼 | 法律追责标记 |
| NVDA 单日涨跌 | 超出引擎 90% 区间（±4.06%） | 启动情景层，不再引用噪声带 |
| VIX | 11-20 时为 35.89，12-04 时为 21.67 | 超过 30 按 S2 准备 |

---

## 9. 与之前几份档案的区别

| 档案 | 情景与参数 | B 的 V_max / 尾长 | 这次的不同 |
| :--- | :--- | :--- | :--- |
| [11-22 领导真空](./nvda_post_jensen_boardroom_rehearsal.md) | 6 小时内公布继任方案，shock 未披露 | 0.30 / 19h | 当时风险在领导真空；这次叠加了 10-Q、国会、实体清单 |
| [11-23 复职与马斯克联盟](./nvda_jensen_return_musk_alliance_rehearsal.md) | T+2h，shock 0.72 | 0.3019 / 15h | 当时担心芯片分配不公平；这次是二次反转后的公信力问题 |
| [走钢丝 90 天](./nvda_jensen_tightrope_90d_market_rehearsal.md) | T+3h，shock 0.60 | 0.2566 / 17h | 当时没有财报和传票线 |
| 第一轮（2026-12-05 22:03，Asia/Shanghai） | shock 0.80 / T+3h 与 0.92 / T+24h | 0.332 / 15h，0.377 / 37h | 本轮补齐：全量测试、11 种口径、242 格网格、情景层、定制注入 |

第一轮场景包把辞任日期写成了 11-11（来自二手汇总），官方新闻稿是 11-12，v2 场景包已改正。

---

## 10. 方法、验证与局限

| 项目 | 说明 |
| :--- | :--- |
| 引擎 | Crisis Rehearsal Pro 0.5.0，私有仓 HEAD；离线确定性，无需 API Key |
| 代码与数据完整性 | 96 个文件与 HEAD 的 git blob 哈希逐一一致（`ui.png`、Dockerfile、部分 docs 没下载） |
| pytest | 117 个测试：116 通过，1 失败（`test_evidence_endpoint` 返回 409） |
| `crh evidence verify` | 未通过（exit 4）：`market/nvda.csv`、`market/btcusdt.csv` 与清单不符 |
| 原因 | 这两个 CSV 与 HEAD 字节一致，是仓库里的 `evidence.sha256` 没随行情样本更新。在临时副本里 rebuild 后，46 个文件校验通过、117 个测试全部通过；私有仓本身没有改动 |
| 输入指纹 | 政策口径 `8f1b01728bc53047`，财务口径 `4b8f027c5650ac01`（引擎离线确定性） |

局限：

- 规则引擎是基线，不是预测；得分是排序证据，不是概率。
- 动力学模型的数值只取决于 shock、delay 和参数；场景文字不参与计算。shock 和 delay 由分析师设定，所以给出了完整网格。
- 情景层是透明的算术：历史锚点涨跌 × 实测同业比例。它不是引擎输出；SMCI 锚点用于超大市值公司时偏极端。
- 所有标的的覆盖率都报 79%/89% 或 80%/90%，说明覆盖率检查比较弱；危机窗口的实测越界比例是 38.5%。
- 规则引擎的语料是 30 个中国市场事件，用在美国超大市值公司上，泛化能力没有验证过。
- 工作坊注入是人写的假设，不是引擎生成的。

公开证据仓可复现的是本仓库的 30 事件历史回测，不是上述 Pro 动力学数字：

```bash
# Verify evidentiary SHA-256 hashes
python -m crisis_rehearsal verify

# Recompute published 30-event backtest statistics (82.2%, 95% CI 78.5-85.9)
python -m crisis_rehearsal stats

# Generate offline self-contained HTML verification dossiers
python -m crisis_rehearsal demo
```

（上述 8×8×72 动力学、网格与情景层由专有引擎 `Crisis Rehearsal Pro 0.5.0` 计算；本公开仓库中的命令可在 Python ≥ 3.9 下完全离线运行。）

---

## 11. 引擎能力升级建议

**只是建议，没有修改或推送私有仓。**

1. 按事件调整价格分布：引入事件锚点库和同业比例矩阵，让 `crh forecast --event` 输出有条件的价格区间，并用历史事件做回测。
2. 支持自定义注入：让场景包和 `crh workshop` 接受 `injects`、`agenda`、`trigger`、`regret` 字段，模板标题按注入数量生成。
3. 相关方网络模拟：把实体（董事会、国会、BIS、云厂商、竞品）映射到群体，并输出每个群体的立场和就绪度轨迹，而不是只有三个标记。
4. 多参数共识：内置参数抽样，报告推荐结论的稳定率和剩余风险的分布，代替单点输出。
5. 让场景文本进入动力学：用规则引擎的前三风险和得分来设定 shock 与群体初始立场，不再由分析师手工设定。
6. 修复证据清单：行情样本刷新时自动 rebuild `evidence.sha256`，并在 CI 里检查。
7. 按行业的本体：增加半导体和出口管制、财报重述、美国国会等原型；同时修正覆盖率在危机窗口里明显偏乐观的问题。

---

## 12. 来源

- [NVIDIA Announces CEO Transition](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-CEO-Transition/default.aspx) — investor.nvidia.com，2026-11-12
- [NVIDIA Board Reinstates Jensen Huang](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director) — nvidianews.nvidia.com，2026-11-23
- [As Huang falters before lawmakers, Nvidia board confronts governance test](https://www.investing.com/news/stock-market-news/analysisas-huang-falters-before-lawmakers-nvidia-board-confronts-governance-test-5068067) — Reuters via Investing.com，2026-12-04
- [Jensen Huang scrutiny lingers as Nvidia stock plunges](https://www.axios.com/2026/12/04/nvidia-jensen-huang-scrutiny-stock) — Axios，2026-12-04
- [Nvidia faces even more heat after Huang's Senate hearing](https://www.cbsnews.com/news/jensen-huang-senate-hearing-nvidia-china-megaspeed/) — CBS News，2026-12-04
- [Nvidia tumbles after Huang faces bipartisan grilling](https://stockanalysis.com/news/huang-senate-banking-hearing-geopolitics/) — stockanalysis.com，2026-12-04
- [Nvidia's board faces new threat from Congress](https://www.politico.com/news/2026/12/05/nvidias-board-faces-new-threat-from-congress-01194786) — Politico，2026-12-05
- [Nvidia plunges, longest weekly losing streak since 2008](https://www.cnbc.com/2026/11/20/nvidias-7-week-losing-streak-is-longest-since-2008-financial-crisis.html) — CNBC，2026-11-20
- [Nvidia stock extends rout as SEC probe reportedly investigates accounting](https://finance.yahoo.com/markets/article/nvidia-stock-extends-25-trillion-rout-as-sec-probe-reportedly-investigates-its-accounting-194945274.html) — Yahoo Finance，2026-11-21
- [AI and spies: a timeline of the Nvidia scandal](https://www.afp.com/en/ai-and-spies-timeline-nvidia-scandal-1) — AFP
- [Additions to the Entity List 2026-23999](https://policyrisk.com/federal-register/2026-23999) — PRIA / Federal Register，2026-11-25
- [Commerce adds Megaspeed to trade blacklist](https://www.semafor.com/article/11/23/2026/commerce-to-add-megaspeed-to-trade-blacklist) — Semafor，2026-11-23
- [Lutnick to face Senate hearing Dec. 17](https://www.cnbc.com/2026/12/02/howard-lutnick-nvidia-china-senate-banking.html) — CNBC，2026-12-02
- [Pressure mounts on Lutnick ahead of hearing](https://www.investing.com/news/stock-market-news/pressure-mounts-on-lutnick-ahead-of-us-hearing-on-nvidia-china-chips-5067949) — Reuters via Investing.com，2026-12-04
- [NVIDIA 2026 proxy statement](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000036/nvda-20260512.htm) — sec.gov
- [Nvidia board of directors 2026](https://www.growthcab.com/nvidia-board-of-directors) — growthcab
- [NVDA 日线行情（Exa 市场库）](https://exa.ai/library/markets/stocks/NVDA?date=2026-12-04&view=daily) — exa.ai，2026-12-04
- [Yahoo Finance chart API](https://query1.finance.yahoo.com/v8/finance/chart/NVDA?range=2y&interval=1d) — 全部价格与历史锚点数据

计算用的 Yahoo 日线、网格扫描与工作坊 HTML 是离线工作产物，**未随本公开证据仓一并发布**，以免混入私有引擎内部材料。

> **Disclaimer**: This dossier is a deterministic strategic stress-test simulation produced with `Crisis Rehearsal Pro 0.5.0`, plus a separately labeled scenario layer built from historical analogues and realized prices. It is **not** a forecast and **not** financial, investment, legal, or regulatory advice. As of 2026-12-05 (Asia/Shanghai) there is no public report that Jensen Huang has been forced to resign a second time.
