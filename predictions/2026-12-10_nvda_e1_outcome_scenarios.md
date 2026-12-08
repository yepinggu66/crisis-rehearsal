# Pre-registration add-on: NVDA E1 outcome scenario tree
# 事前留底补充：E1 两种结果的外溢情景树

> **Synthetic tabletop exercise. Not investment advice. 合成桌面推演，非投资建议。**
> This layer is **analyst judgment** — not Crisis Rehearsal Pro engine output, not backtested.
> The pre-registered probabilities in [`2026-12-09_nvda_10q_deadline.md`](2026-12-09_nvda_10q_deadline.md) (commit `76ed95c0f8aa2732e57bffd6851d89fe5b9e4a46`) — **E1 0.60, E2 0.85, E3 0.30, E4 0.15, E5 0.25** — are **unchanged and authoritative**. This file assigns **no new probabilities**. [`LEDGER.md`](LEDGER.md) is not modified.

## EDGAR check at writing / 撰写时 EDGAR 状态

- **Checked:** 2026-12-09 05:22 Asia/Shanghai = 2026-12-08 16:22 ET, via `https://data.sec.gov/submissions/CIK0001045810.json`.
- **Result:** **No Form 10-Q for Q3 FY27 (quarter ended 2026-10-25) on EDGAR.** No new NT 10-Q and no new NVIDIA 8-K about the delay since the NT 10-Q.
  - Latest NVIDIA-filed item: NT 10-Q, accession 0001045810-26-000095, accepted 2026-12-04 16:45:13 ET (= 2026-12-05 05:45:13 Asia/Shanghai): https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm
  - Latest filing of any kind: Form 144, 2026-12-07 (third-party filer).
- **E1 resolves:** 2026-12-09 17:30 ET = **2026-12-10 06:30 Asia/Shanghai**. This file was written ~25 hours before that. The authoritative time is the GitHub server timestamp of the commit that adds this file.

## English summary

- **If E1 = YES (filed on time):** the acute "delinquent filer" tail closes; attention moves to the *content* of the 10-Q (ineffective controls, investigation risk factor, any Megaspeed-related reclassification — E2/E3). Risk: NVIDIA medium, supply chain/customers low, US tech/regulators low–medium, global markets low–medium. Best response = board path **B** (expanded disclosure, single voice, written buyback policy); avoid sliding into **C** (minimal-disclosure spin).
- **If E1 = NO (late / NT-only / not filed):** NVIDIA becomes a non-current filer; Nasdaq deficiency-notice process, limits on capital raising and buybacks, and a "what are they still hiding" narrative. Risk: NVIDIA high, supply chain/customers medium, US tech/regulators medium–high, global markets medium. Best response = a **disciplined A**: a dated, verifiable filing milestone, written buyback pause/limit, no blame (avoid **C**), dissent minuted.
- **Falsifiable watch list** at the end: concrete observations within 7 days that would show this analysis was wrong.

---

## 事实底座（仅用已公开来源）

1. NVIDIA NT 10-Q（2026-12-04，上方链接）：董事会自 2026-11-08 起开展独立调查（涉及 CEO 与一名 Megaspeed International 前高管的关系、其他政策事项、出口管制）；披露 ICFR 重大缺陷（高层基调、关系未上报、Speak Up 热线升级机制）；2026-12-03 认定 FY2026 10-K 中管理层 ICFR 有效性结论及 PwC 相关 ICFR 报告不应再被依赖；称未发现以往已发布财报的错报。
2. Semafor（2026-12-07）：部分董事倾向多给时间；财务团队预期周三定稿；改动范围从扩大风险因素/内控披露到重分类 Megaspeed 相关收入不等；只允许一次 5 日延期；未按期报告的公司在融资和回购上受限，包括 9 月宣布的约 $150B 回购。https://www.semafor.com/article/12/07/2026/nvidia-races-to-meet-earnings-report-deadline-as-directors-mull-further-delay
3. Motley Fool（2026-12-08）：错过截止将收到 Nasdaq 缺陷通知，60 天内提交合规计划，最长 180 天补救。https://www.fool.com/investing/2026/12/08/nvidia-is-supposed-to-submit-its-10-q-filing-by-dec-9-here-s-what-would-happen-if-it-misses-the-deadline/

以下所有"层级 / 风险等级 / 信号 / 方案"均为**分析师判断**，不是事实，不是引擎输出。台积电、云厂商等下游名称只作为传导对象出现，本文件**不声称**其对英伟达或 Megaspeed 有任何具体敞口。

---

## 结果 YES：12-09 17:30 ET 前按时提交 10-Q

| 层级 | 风险 | 72 小时内观察信号（1–3 条） | 时间尺度 |
|---|---|---|---|
| ① 英伟达自身：披露、内控、审计、董事会、回购、指引可信度 | **中** | (a) 10-Q 第 4 项是否结论"披露控制无效"、是否新增调查相关风险因素（即 E2）；(b) 是否出现 Megaspeed 相关收入重分类/修订（E3）；(c) 是否随后出现 Item 4.01/4.02/5.02 的 8-K（E5） | 72h 定性，30–90 天看补救 |
| ② 供应链与客户：台积电、云厂商、AI 初创、Megaspeed 相关 | **低** | (a) 10-Q 是否点名或量化 Megaspeed 相关交易对手；(b) 主要客户/供应商是否被媒体追问合同或出口合规；(c) 出口管制主管部门是否有公开回应 | 72h–30 天 |
| ③ 硅谷/美国科技板块与监管：SEC、指数/ETF、同业 | **低–中** | (a) SEC 是否出现与该事项相关的公开动作（如问询信公开、执法公告）；(b) 股东诉讼/律所"调查"公告数量；(c) 同业是否被追问 CEO 关联关系与热线升级机制 | 72h–90 天 |
| ④ 全球科技与股市（仅定性） | **低–中** | (a) 市场叙事是"程序闭环"还是"内容更糟"；(b) AI 链条的估值讨论是否从"会不会违规"转向"收入质量"；(c) 亚洲时段对 AI 供应链的情绪是否跟随 | 72h |

**传导通道（定性，不给价格/幅度/买卖建议）：** 按时提交消除"非当期申报人"这一尾部，压力方向偏向缓和；但若 10-Q 内容包含重分类或更宽的调查范围，压力会从"程序"转移到"收入质量与治理"，并沿 AI 链条叙事外溢。指数/ETF 层面不触发因"未按期报告"而来的机械性问题。

**最佳方案（YES）——对应决策卡路径 B：**
- *英伟达董事会/IR，首 24 小时：* 提交后同步发布一页式说明，指向 10-Q 具体章节（内控、调查、风险因素）；单一发言人；不评论未完结的调查结论；回购政策书面化（何种 MNPI 状态下执行/暂停）；特委会与审计委员会纪要归档。
- *72 小时：* 公布内控补救路线与里程碑；若有重分类，用一张旧口径→新口径对照表一次说清；避免滑向路径 **C**（"一切如常、无错报"式的最小化口径）。
- *下游公司危机小组（客户或供应商）：* 读 10-Q 中与自身相关的交易对手/出口管制段落；准备一份对外 holding statement（"已注意到、正在评估、不影响交付"仅在属实时使用）；内部核查自身与 Megaspeed 相关实体是否有往来，不对外猜测。

---

## 结果 NO：截止前未提交（再延迟 / 仅 NT / 未提交）

| 层级 | 风险 | 72 小时内观察信号（1–3 条） | 时间尺度 |
|---|---|---|---|
| ① 英伟达自身 | **高** | (a) 是否发布新的 8-K/新闻稿说明延迟原因与预计提交日；(b) 是否公告回购暂停/受限（E4）；(c) 是否出现高管或审计师变动的 8-K（E5：5.02 / 4.01） | 72h 起，60 天合规计划、最长 180 天补救 |
| ② 供应链与客户 | **中** | (a) 客户/供应商是否被追问交付与合同连续性；(b) 媒体是否把 Megaspeed 与出口管制叙事升级；(c) 依赖英伟达生态的 AI 初创是否公开回应融资或供货不确定性 | 72h–90 天 |
| ③ 硅谷/美国科技板块与监管 | **中–高** | (a) 是否收到并披露 Nasdaq 缺陷通知；(b) SEC 是否有公开动作；(c) 股东诉讼公告是否集中出现；指数/ETF 方面关注是否有指数编制方就"非当期申报"发布说明 | 72h–180 天 |
| ④ 全球科技与股市（仅定性） | **中** | (a) 叙事是否从"晚几天"变成"还在藏什么"；(b) AI 链条相关资产是否出现同向情绪压力；(c) 亚洲与欧洲时段的 AI 供应链讨论是否被该事件主导 | 72h–30 天 |

**传导通道（定性，不给价格/幅度/买卖建议）：** 程序违规标签 + 回购/融资通道受限 → 资本回报叙事受压；治理不确定性沿"AI 领头羊治理"框外溢到同业和供应链；压力方向偏向加重，持续时间取决于是否给出可验证的提交日期。

**最佳方案（NO）——"有纪律的 A"，严禁滑向 C：**
- *英伟达董事会/IR，首 24 小时：* 8-K 或新闻稿说明：未提交的事实、原因的可公开部分、**带日期的提交里程碑**；书面暂停或限速回购并说明"授权未取消"；异议董事意见入档；不点名甩锅审计师、媒体或调查对象（路径 C 红线）。
- *72 小时：* 与 Nasdaq 合规流程对齐时间表；披露增量清单可被外部核对；若能提前交，即刻转回路径 B。
- *下游公司危机小组：* 启动供货/合同连续性检查与替代方案评估（不对外渲染）；准备客户/投资者 holding statement；监控出口管制和 Megaspeed 相关报道，确认自身合规记录完整。

---

## 可证伪观察清单（7 天内，即至 2026-12-17 Asia/Shanghai）

出现以下任一情况，说明本文件的判断有误：

1. **YES 情形下**，7 天内出现 SEC 执法公告、或 Item 4.01（更换审计师）/4.02（不再依赖已发布财报）8-K —— 说明"按时提交即可把英伟达风险压到中"判断过轻。
2. **YES 情形下**，回购被公告暂停/受限 —— 说明"按时提交即保住回购通道"判断有误。
3. **NO 情形下**，7 天内英伟达补交 10-Q 且未收到/未披露 Nasdaq 缺陷通知、未出现回购受限公告 —— 说明"高"风险等级判断过重。
4. **任一情形下**，出现主要客户或供应商公开表示暂停或重新评估与英伟达的合作 —— 说明对供应链层"低/中"的判断过轻。
5. **任一情形下**，10-Q 或 8-K 披露以往已发布财报存在错报 —— 与 NT 10-Q 表述相反，本文件整个"程序风险为主、内容风险次之"的框架需推翻。

---

*Crisis Rehearsal Pro · synthetic tabletop exercise · not investment advice · analyst judgment, not engine output · contact: yepinggu6@gmail.com*
