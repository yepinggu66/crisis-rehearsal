# Crisis Rehearsal Pro 0.5.0 — 《12·9 签字窗口》· SPA 签署前 72 小时危机预演完整报告

## English Summary (overseas audience)

> **Date**: December 7, 2026 (Asia/Shanghai)  
> **Engine**: `Crisis Rehearsal Pro 0.5.0` (rule engine + explicit 8-group × 8-channel × 72-hour dynamics)  
> **Scenario type**: Prospective boardroom workshop / forward hypothetical. **As of 2026-12-07 there is no public issuer, SPA, or LOI named “Harborline Soft,” and Crisis Rehearsal Pro itself has no claimed hard buyer deadline on Dec 9.**  
> **Prior dossiers**: [If Jensen Huang Is Forced Out Again (Dec 5)](./nvda_jensen_forced_out_again_rehearsal_v2.md) · [Gulf AI Datacenter Kinetic Risk (Dec 1)](./gulf_ai_datacenter_kinetic_risk_drill.md) · [Jensen Reinstatement & Musk Alliance](./nvda_jensen_return_musk_alliance_rehearsal.md)  
> **Labels used below**: **事实** (sourced fact) · **引擎预演输出** (engine output) · **情景假设与分析师判断** (scenario assumption or analyst judgment)  
> **Disclaimer**: This is **not** a forecast and **not** financial, investment, legal, or regulatory advice. The target and buyer are a **fictional composite** for PE / PR / counsel tabletop use.

This case study asks what a mid-market software SPA signing window actually looks like in the last 72 hours — after a draft exclusivity/price schedule leaks, financing wobbles, a MAC/retrade ask appears, a competing-bid rumor hits, and key employees threaten to walk. Three things are kept strictly separate: sourced public precedents and market context, `Crisis Rehearsal Pro 0.5.0` engine output, and a transparent scenario layer that is **not** engine output and **not** a prediction about any real issuer.

**Headline results (numbers only from the engine or sourced public facts):**

- **引擎预演输出.** Option B (transparent process lock: single spokesperson, confirm “process underway” without confirming terms, special-committee minutes + fairness opinion, financing side letter, key-person retention, written MAC scope) is recommended in **all 242** shock × delay × evidence grid cells and is the lowest residual path in **all 11** crisis-type calibrations. Dynamics residuals at shock **0.75** / delay **3h**: B **0.480**, A (silence) **0.8339**, C (confrontation) **1.000**. No flip.
- **引擎预演输出.** Speed inside B still matters. At shock **0.75**, B at **T+0/T+1h** has residual **0.3743** (2 irreversible flags); at **T+2h/T+3h** it is **0.480** (3 flags). Confrontation saturates at **V_max 1.0**, **130h** tail, residual **1.0**.
- **引擎预演输出.** Main pack (政策合规): top risks are regulator action **0.7458**, policy-compliance line **0.6642**, competitor share shift **0.625**; residuals A **0.667** / B **0.4861** / C **0.8027**. Financial-reporting calibration (尽调数字可信度): short-seller/accounting scrutiny **0.7908**, investor pressure **0.7683**, regulator action **0.7233** — and even B is rated **高风险 (0.596)**.
- **事实.** Public signing-window precedents used as anchors (not as “this deal”): Santos trust break after media-first methane reporting (Bloomberg 2025-09-18); Peabody MAC/retrade walk (Reuters 2025-08-19); Estée Lauder–Puig collapse on leaks/control demands (Reuters 2026-05-22); Victory Capital pulls Janus Henderson bid after a bidding war (Bloomberg 2026-03-24); English MAC threshold is high — wrongful MAC exit can be repudiation (Allens / BM Brazil commentary).
- **情景假设（不是预测）.** Private fictional EV ~$180M; no ticker forecast. Deal-outcome bands for workshop use only: **S1** orderly close at agreed terms; **S2** delay + retrade **−8% to −15%** price; **S3** walk / deal dies; **S4** competing-bid upside **+5% to +15%** improved terms. These are scenario assumptions from the inject design and public precedents, **not** engine output.

**Product context (事实, not a deal claim):** Crisis Rehearsal Pro 0.5.0 is listed for a **$65,000+** full IP buyout on SideProjectors ([listing #113484](https://www.sideprojectors.com/project/113484/crisis-rehearsal-pro-050)). This dossier is evidence for acquirers, PR agencies, PE advisors, and risk-software vendors. It does **not** assert that a buyer, LOI, or escrow deadline exists for Dec 9.

**Validation (honest status):** Engine `crh 0.5.0` offline; packs validate clean; all numbers below come from `crh rehearse` / `crh dynamics` / grid / consensus runs logged under the working folder. Sensitivity gate for option B reports **FAIL** (Top-3 parameters explain **99.6% > 60%** threshold) — same honesty rule as prior dossiers: we publish the FAIL. No point price forecast is issued for the fictional private target.

---

## 0. 执行摘要：最关键的五个决定

> **核心结论（引擎预演输出）**：在 242 个「冲击强度 × 决策延迟 × 是否有证据」组合和 11 种危机类型下，引擎每一次都推荐 B：透明程序锁定。真正决定结果的不是选不选 B，而是 B 能不能在 T+0 到 T+3 小时内落地。晚过约 2 小时，「不可逆标记」从 2 个升到 3 个；对抗路径会把声量顶到 1.0。放到 SPA 签字窗口，对应的是信任破裂、融资撤单、关键人流失和交易死亡。

1. **3 小时内签发单一口径：确认流程、不确认条款；特别委员会仍在履职。**  
   引擎依据：shock 0.75 时，T+0/T+1 执行 B 的路径残差是 0.3743（2 个标记）；T+3 执行是 0.480（3 个标记）。
2. **书面锁定融资时限（side letter / 承诺函），不要用「口头还在审」硬闯 12-09。**  
   事实依据：年末现金并购普遍依赖并购贷款；新规将控制型贷款上限提至 70%（上海证券报 2026-12-05）。
3. **拒绝仓促 MAC 定性，但开放有限、可审计的重谈边界。**  
   事实依据：Peabody 援引 MAC 重谈失败后撤单（Reuters）；英文法 MAC 门槛极高，错误主张可能构成拒绝履行（Allens / BM Brazil）。财务口径下引擎甚至把 B 判为高风险（0.596）——数字可信度一条线最硬。
4. **24 小时内把关键员工留任函与内部单一口径落到纸面。**  
   引擎依据：财务口径下「内部人举报或爆料」曾进入前三（专用包信号强化后）；对抗路径残差最高。
5. **竞价传闻分两支预案：书面更高报价 vs 传闻证伪——都记入异议日志。**  
   事实依据：Victory Capital 在竞价战后撤回要约（Bloomberg 2026-03-24）；沉默与对抗都会放大「谁在主导叙事」的不确定性。

---

## 1. 事实库与时间线

**标注：事实（公开先例与市场上下文）+ 情景假设（虚构签字日程）。** 股价不适用：标的为私有虚构复合公司。

### 1.1 工作坊时钟（情景假设）

| 时钟 | 含义 |
| :--- | :--- |
| 2026-12-07（周一）Asia/Shanghai | 本报告生成日；距假设签字日约 48–72 小时窗口起点 |
| 2026-12-09（周三） | 假设 SPA 签署日（「12·9 签字窗口」） |
| T0 | 行业媒体要求对「接近签字」草稿置评的时刻（工作坊注入起点） |

### 1.2 公开先例与市场上下文（事实）

| 日期 / 来源 | 事件 | 与本推演的关联 |
| :--- | :--- | :--- |
| 2025-09-18 Bloomberg | Santos ~$19B 收购在终局谈判中，因甲烷泄漏相关媒体报道损害互信而瓦解 | 媒体先行曝光 → 信任破裂可杀死交易 |
| 2025-08-19 Reuters | Peabody 撤回 ~$3.78B 煤资产出价；矿井火灾后 MAC/重谈失败 | MAC 主张与降价谈判是签字前硬冲突 |
| 2024-11 Allens 评述 | BM Brazil / Sibanye：MAC 不成立，买方错误拒绝履行 | MAC 门槛高；乱主张有法律反噬 |
| 2026-03-24 Bloomberg | Victory Capital 撤回对 Janus Henderson 近 $9B 要约 | 竞价战可导致原买方退出 |
| 2026-05-22 Reuters | Estée Lauder–Puig 接近拍板时因泄露、控制权与相关方要求破裂 | 泄露 + 利益相关方要求 = 终局杀手 |
| 2025-12-31 / 报道于 2026-12-05 | 并购贷款新规：控制型贷款上限 70%、期限 10 年；年末现金并购冲刺 | 融资摇摆是真实季节性压力 |
| 2026-12-09 长岛·大野·常松セミナー | 东京上市企业 M&A 公开研讨会 | 与虚构签字日仅日历重合，无交易关联 |
| SideProjectors #113484 | Crisis Rehearsal Pro 0.5.0 挂牌 $65,000+ IP 买断 | 产品在售事实；**不是**本情景的买方截止日 |

### 1.3 情景假设要件（非事实）

- 卖方：港线软件 Harborline Soft（虚构复合标的，垂直 SaaS，企业价值约 $180M，PE 持股）
- 买方：Northbridge（虚构战略买方）
- 约定：2026-12-09 签署 SPA
- 冲击组合：条款草稿泄露、融资承诺函未出、MAC/降价口头主张、竞价传闻、关键员工离职威胁

---

## 2. 真正的危机向量

表中三列分别对应 **事实 / 引擎预演输出 / 情景假设与分析师判断**。

| 向量 | 已证实公开事实 | 引擎信号 | 分析师判断 |
| :--- | :--- | :--- | :--- |
| 信任与泄露 | Santos、EL/Puig 均显示终局泄露可致命 | 主口径监管/合规居前；竞品口径媒体二次调查 0.55 | 签字窗口的核心不是「公关漂亮」，而是「谁先告诉对方坏消息」 |
| MAC / 重谈 | Peabody 撤单；BM Brazil 显示 MAC 难成立 | 财务口径下即使 B 亦高风险 0.596 | 应拒仓促 MAC 定性，保留有限可审计重谈 |
| 融资 | 年末并购贷款依赖上升；新规提高比例上限 | 规则引擎无专门「信贷委员会」模块；作为注入 INJ-02 | 没有书面融资时限，12-09 硬闯等于把银行变成隐藏买方 |
| 竞价 | Victory 撤回要约结束竞价战 | 竞品口径第一风险「竞品补位」0.8275 | 竞价传闻要分「真报价」与「放风」两支处理 |
| 人才 | （情景）关键人离职威胁 | 财务专用包可打出内部人爆料高分 | 私有 SaaS 的关键人等于续约与交付能力 |
| 治理 / 特别委员会 | 公平意见与会议纪要是诉讼防御面 | 全网格推荐 B | 纪要不定稿就签字，是给未来股东诉讼留子弹 |

---

## 3. 利益相关方 / 权力地图

**立场一列：公开先例或情景角色；引擎一列只在有对应群体时填写。**

| 一方 | 已知立场 | 引擎对应 | 签字窗口倾向（判断） |
| :--- | :--- | :--- | :--- |
| 卖方特别委员会 | 需完成纪要与公平意见（情景） | 监管/治理压力通过 residual 与 flags 体现 | 要可审计的单一口径，厌恶对抗 |
| 卖方 PE 股东 | 要按时退出（情景） | 投资者压力在财务口径升至 0.7683 | 可能推动「先签了再说」——这是 A 路径诱惑 |
| 买方管理层 | 要资产，也要脸与融资安全（情景） | — | 泄露后更容易提降价 |
| 买方银行 | 并购贷款合规审查（公开政策事实 + 情景） | — | 可把 12-09 变成软门禁 |
| 竞买方 / PE 圈 | 公开先例显示可抬价或搅局 | 竞品群体；竞品口径 0.8275 | 放风成本低，真报价才改变权力 |
| 行业媒体 | Santos/EL 显示媒体可成交易当事人 | 媒体二次调查 / 社交扩散 | 2 小时置评窗口是真实操作约束 |
| 关键员工 | （情景）离职威胁 | 内部人关键词可触发 | 留任函必须先于对外细节 |
| 客户 | （情景）churn 被买方用作 MAC 话术 | 渠道停供标记（动力学） | 客户沟通要防「我们被卖了」叙事 |
| 监管 / 问询风险 | 上交所近期对大额现金并购发问询（公开报道） | 监管立案 0.7458（主口径第一） | 即便私有交易，贷款与公告链仍可能被问 |

---

## 4. 交易结果波动带（非股价预测）

### 4.1 引擎数值层（引擎预演输出）

本标的为**私有虚构公司**，没有可审计的公开价格序列。因此：

- **不发布** `crh forecast` 点预测或一日分布带；
- 动力学层给出的是**声量 / 路径残差**，不是股权价格；
- 敏感度门禁对选项 B 为 **FAIL**（Top-3 解释 99.6% > 60%）：`kappa`、`groups.channel.beta` 主导 —— 与英伟达案例同样的诚实披露。

### 4.2 四条情景路径 S1–S4（情景假设，不是引擎输出）

对企业价值约 $180M 的工作坊标尺（仅供桌面推演对照公开先例）：

| 路径 | 含义 | 对价 / 结果带（假设） | 公开锚点 |
| :--- | :--- | :--- | :--- |
| **S1 有序交割** | 12-09 按原条款签署；泄露被程序口径压住 | 对价不变（$180M 标尺） | 多数维持互信的交易仍能完成（对照失败案的反面） |
| **S2 延期 + 重谈** | 7–21 天延期；有限降价后签署 | **−8% 至 −15%**（约 $153M–$166M） | 注入中买方口头带宽；Peabody 类重谈逻辑 |
| **S3 对抗式破裂** | 走 C 或 A 过久；交易死亡 | 交易失败；沉没顾问费 / 可能索赔 | Santos、EL/Puig、Victory 退出 |
| **S4 竞价上修** | 出现可验证更高约束性报价 | **+5% 至 +15%**（约 $189M–$207M）后重新竞价或匹配 | 竞价战改变权力，但不保证卖方获益（原买方可能撤） |

> 再强调：**S1–S4 不是引擎输出，不是对任何真实公司的预测。**

### 4.3 与公开股权案例的差别（事实）

英伟达等上市标的案例可以并列「引擎一日带 vs 情景冲击带 vs 同业」。本案例是私有 SPA，故用**交易结果带**替代股价带，避免伪造 ticker。

---

## 5. 引擎预演结果（引擎预演输出）

### 5.1 前三风险（规则引擎）

| 危机类型口径 | 第 1 | 第 2 | 第 3 |
| :--- | :--- | :--- | :--- |
| 政策合规（主口径） | 监管立案、处罚或定性升级 **0.7458** | 政策合规红线触碰 **0.6642** | 竞品补位与份额流失 **0.625** |
| 财务造假（尽调数字口径） | 做空与财务质疑 **0.7908** | 股价与投资者压力 **0.7683** | 监管立案、处罚或定性升级 **0.7233** |
| 竞品攻击 | 竞品补位与份额流失 **0.8275** | 媒体二次调查曝光 **0.5517** | 社交平台情绪化扩散 **0.4625** |

主口径声量指数：T+0h **48** → T+6h **75** → T+24h **63** → T+72h **22**。  
路径残差：A **0.667**（高风险），B **0.4861**（可接受），C **0.8027**（高风险）。  
财务口径：A **0.7482** / B **0.596（高风险）** / C **0.9257** —— 数字质疑场景下没有「舒服的选项」。

### 5.2 跨 11 种危机类型的共识（多口径运行）

仅改 `crisis_type`、其余 pack 文本不变时：B 在 11/11 口径下均为剩余风险最低。  
B 残差范围 **0.3396–0.4949**；A **0.5684–0.679**；C **0.6744–0.8747**。无翻转。

前三风险出现频次（类型重加权）：监管立案 **9/11**；刑事或民事追责 **6/11**；竞品补位 **5/11**。

> 注意：专用「财务造假」加强包（trigger 追加 quality-of-earnings 语言）把 B 推到 **0.596 高风险**；纯类型重加权的「财务造假」口径 B 为 **0.4949 可接受**。两套结果都保留——说明**文本证据强度**会改变绝对水平，但不改变「B 相对最优」。

### 5.3 决策卡（8×8×72 动力学，shock 0.75，delay 3h）

| 选项 | V_max | 长尾 | 路径残差 | 不可逆标记 |
| :--- | ---: | ---: | ---: | :--- |
| A 沉默 / 软延期 | 0.6308 | 130h | 0.8339 | 监管立案、渠道停供、法律追责 |
| **B 透明程序锁定 ★** | **0.3132** | **15h** | **0.4800** | 同上三项（仍高，但声量与残差显著更低） |
| C 对抗 / 威胁退出 | 1.0000 | 130h | 1.0000 | 同上；声量顶格 |

推荐：`B_apologize_recall`。敏感度门禁：**FAIL**（Top-3：`kappa 0.1001`, `groups.channel.beta 0.1000`, `channels.short_video.alpha 0.0004`；解释度 99.6% > 60%）。

### 5.4 不可逆标记与门禁

- 全网格 **242/242** 推荐 B，无翻转。
- shock 0.75 时：delay 0–1h → B 残差 **0.3743**、标记 **2**；delay ≥2h → 残差 **0.480+**、标记 **3**。
- 「渠道停供」在 SPA 语境的翻译：客户暂停扩单 / 渠道伙伴观望 / 融资银行停表。
- 「监管立案」翻译：贷款合规升级、交易所问询类压力、或诉讼保全。
- 「法律追责」翻译：错误 MAC 主张、泄密追责、股东诉讼。

---

## 6. 重复运行与敏感性

| 检查 | 结果 |
| :--- | :--- |
| 同 pack 离线复跑 | 确定性规则引擎；`input_fingerprint` 主口径 `f502bbf3542a8ce4` |
| 242 格推荐 | 100% B |
| B 残差随 delay（shock 0.75, evidence=True） | 0h: 0.3743 → 3h: 0.480 → 24h: 0.5451 → 48h: 0.6151 |
| 参数敏感度门禁 | FAIL（与既有案例一致，公开发布） |
| 跨类型 B 是否可被 A/C 反超 | 否 |

---

## 7. 90 分钟工作坊注入（含异议日志）

离线单文件控制台：`workshop/workshop.html`（零外部 CDN / 零 API key）。  
决策卡：`workshop/decision_card.md`。包装：`workshop/workshop_pack.json`。

| 注入 | 时刻 | 渠道 | 核心压力 | 必交产出 |
| :--- | ---: | :--- | :--- | :--- |
| INJ-01 | +0m | 行业/财经媒体 | 条款草稿泄露 | 单一发言人；三句口径 |
| INJ-02 | +15m | 融资银行 | 承诺函可能晚于 12-09 | 融资 side letter 时限 |
| INJ-03 | +30m | 买方律师 | MAC / 8%–15% 降价 | 重谈边界句 |
| INJ-04 | +45m | 竞买方传闻 | 真报价 vs 放风 | 两支回应 + 异议日志 |
| INJ-05 | +60m | 员工 | 关键人离职 | 留任函要点 |
| INJ-06 | +75m | 特别委员会 | 公平意见/签字门 | 是否 12-09 原价 + B+ 预案 |

议程：00:00–00:15 红线 → 00:15–00:40 融资/MAC → 00:40–01:05 竞价/员工（强制异议）→ 01:05–01:20 签字门 → 01:20–01:30 导出 Readout。

异议日志模板已嵌入决策卡与 HTML 控制台（T+25m / T+50m / T+75m）。

---

## 8. 72 小时 / 30 天 / 90 天行动计划

### 8.1 签字前 72 小时（现在 → 12-09）

| 时点 | 行动 | 责任 |
| :--- | :--- | :--- |
| T+0–1h | 启动 B：单一发言人；对外「流程进行中 / 不确认条款」 | 特别委员会主席 + PR |
| T+1–3h | 融资 side letter 时限；MAC 书面澄清草稿；关键人留任函 | 卖方律师 + 财务顾问 |
| T+3–24h | 定稿会议纪要与公平意见；客户/员工内部稿 | 特委会 + HR |
| T+24–48h | 若触发条件命中：执行 B 或升级 B+；禁止转 C | 联签人 |
| 12-09 | 仅在融资文件与 MAC 边界满足时按授权签署 | 签字权人 |

### 8.2 签署后 30 天

- 完成披露与交割条件清单；关闭异议日志审计。
- 若曾重谈：把降价理由与非 MAC 定性写入董事会记录。
- 客户成功与关键人 30 日体检，防止「被收购叙事」转化为 churn。

### 8.3 90 天

- 复盘：本工作坊决策卡 vs 实际路径（Brier/门禁纪律用于下一单）。
- 将「签字窗口泄漏剧本」固化为 PE / 律所白标演练包（产品层：$1,500 试点 / $8,000 年授权 / $65k+ 买断——公开标价，非本情景交易）。

---

## 9. 与既有档案的不同

| 维度 | 英伟达「再次被逼辞职」等 | 本《12·9 签字窗口》 |
| :--- | :--- | :--- |
| 标的 | 真实上市公司 + 公开行情 | 虚构复合私有标的 |
| 危机形态 | 治理 / 监管 / 财报 | SPA 终局：泄露、MAC、融资、竞价、人才 |
| 市场层 | 引擎一日带 + 情景股价带 | **无点价预测**；改用交易结果带 S1–S4 |
| 买方相关性 | 科技治理受众 | 直接对准 PE / M&A 顾问 / 公关律所买方 |
| 产品叙事 | 能力展示 | 能力展示 + 明确指向 $65k+ 买断列表（不伪造成交进度） |

---

## 10. 方法、验证与边界

1. **引擎**：Crisis Rehearsal Pro 0.5.0 离线确定性规则引擎 + 8×8×72 动力学；`crh pack validate` 通过。  
2. **输入**：场景包 `pack/signing-window-1209-harborline.json` 及财务 / 竞品变体。  
3. **输出分层**：事实（公开来源）≠ 引擎数字 ≠ 情景假设（S1–S4、虚构主体）。  
4. **门禁**：B 参数敏感度 FAIL，照实披露；不对虚构私有标的发布股价点预测。  
5. **边界**：不构成法律意见；MAC/融资条款以正式律师意见为准；不声称 Harborline 或 Crisis Rehearsal Pro 在 12-09 有真实买方截止日。  
6. **可复现**：同 pack、同引擎版本应得到相同 fingerprint 与残差。

---

## 11. 引擎升级建议（若有）

1. 增加 **M&A / SPA 领域预设**（`domain=manda_spa`）：选项文案从「道歉+召回」映射为「透明程序锁定 / 有限重谈 / 对抗退出」。  
2. 为「信贷委员会 / 承诺函」增加可选 actor，避免只能靠 inject 表达融资摇摆。  
3. 私有交易模式：允许「无价格序列」时正式输出 **deal-outcome bands** 对象，减少报告层手工标注。  
4. 敏感度门禁在高 `kappa` 场景下的文案：区分「模型不稳」与「渠道参数真实主导」。

---

## 12. 来源

1. https://field.10jqka.com.cn/20261205/c682576321.shtml — 年末并购冲刺与现金支付 / 并购贷款  
2. https://www.bloomberg.com/news/articles/2025-09-18/a-methane-leak-pushed-19-billion-santos-deal-over-the-edge — Santos  
3. https://www.reuters.com/business/energy/peabody-scraps-38-billion-bid-anglo-americans-coal-mines-2025-08-19/ — Peabody MAC  
4. https://www.reuters.com/legal/transactional/leaks-demands-phone-call-how-este-lauders-puig-deal-fell-apart-2026-05-22/ — EL/Puig 泄露  
5. https://www.bloomberg.com/news/articles/2026-03-24/victory-capital-pulls-janus-henderson-offer-ending-bidding-war — Victory / Janus  
6. https://www.allens.com.au/insights-news/insights/2024/11/terminating-ma-deals-for-material-adverse-change/ — MAC 门槛与 BM Brazil  
7. https://www.nagashima.com/seminars/seminar20261209-1/ — 12-09 东京 M&A セミナー（日历重合）  
8. https://www.sideprojectors.com/project/113484/crisis-rehearsal-pro-050 — 产品挂牌  
9. https://weixiayu.com/ — 产品展厅  
10. https://github.com/yepinggu66/crisis-rehearsal — 公开证据库  
11. 本机引擎运行产物：`engine_runs/`、`dossiers/`、`workshop/`（Crisis Rehearsal Pro 0.5.0）

---

*Generated offline with Crisis Rehearsal Pro 0.5.0 · Contact for pilots / white-label / IP buyout: yepinggu6@gmail.com · Do not use yepinggu66@gmail.com on public pages.*
