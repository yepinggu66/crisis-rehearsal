# Crisis Rehearsal Pro 0.5.0 — 《霍尔木兹 72 小时》· 海峡重开窗口与航运董事会危机预演完整报告

## English Summary (overseas audience)

> **Date**: December 7, 2026 (Asia/Shanghai)  
> **Engine**: `Crisis Rehearsal Pro 0.5.0` (rule engine + explicit 8-group × 8-channel × 72-hour dynamics)  
> **Scenario type**: Prospective boardroom workshop / forward hypothetical. **As of 2026-12-07 there is no public issuer named “Gulfreach Maritime,” and Crisis Rehearsal Pro itself has no claimed hard buyer deadline tied to this 72-hour clock.**  
> **Prior dossiers**: [12·9 Signing Window (Dec 7)](./signing_window_1209_rehearsal.md) · [If Jensen Huang Is Forced Out Again (Dec 5)](./nvda_jensen_forced_out_again_rehearsal_v2.md) · [Gulf AI Datacenter Kinetic Risk (Dec 1)](./gulf_ai_datacenter_kinetic_risk_drill.md)  
> **Labels used below**: **事实** (sourced fact) · **引擎预演输出** (engine output) · **情景假设与分析师判断** (scenario assumption or analyst judgment)  
> **Disclaimer**: This is **not** a forecast and **not** financial, investment, legal, shipping, insurance, or regulatory advice. The target company is a **fictional composite** for PE / PR / counsel / ops tabletop use.

This case study asks what a mid-size tanker owner’s board actually does in the last 72 hours of a Hormuz “reopen vs escalate” window — after clustered tanker-attack reports, war-risk brokers ask for voyage plans, a time-charterer demands a force-majeure answer, masters request diversion authority, and PE observers insist on a single disclosure line. Three things are kept strictly separate: sourced public backdrop as of 7 Dec 2026, `Crisis Rehearsal Pro 0.5.0` engine output, and a transparent scenario layer that is **not** engine output and **not** a prediction about any real issuer.

**Headline results (numbers only from the engine or sourced public facts):**

- **引擎预演输出.** Option B (transparent process lock: single spokesperson; confirm “contingency process underway” without predicting geopolitics; crew safety & diversion matrix; war-risk / force-majeure pack; charterer disclosure boundary; S1–S4 pre-authorizations) is recommended in **all 242** shock × delay × evidence grid cells and is the lowest residual path in **all 11** crisis-type calibrations. Dynamics residuals at shock **0.78** / delay **3h**: B **0.4851**, A (silence) **0.8339**, C (confrontation) **1.000**. No flip.
- **引擎预演输出.** Speed inside B still matters. At shock **0.78**, B at **T+0/T+1h** has residual **0.3793** (2 irreversible flags); at **T+2h** it is **0.4825** (3 flags); at **T+3h** **0.4851** (3 flags). Confrontation saturates at **V_max 1.0**, **130h** tail, residual **1.0**.
- **引擎预演输出.** Main pack (政策合规): top risks are policy-compliance line **0.7908**, regulator action **0.6192**, media second wave **0.4842**; residuals A **0.6209** / B **0.4209** / C **0.7892**. Financial-reporting calibration (战争险成本与披露可信度): short-seller/accounting scrutiny **0.9175**, regulator action **0.7233**, investor pressure **0.6417** — and even B is rated **高风险 (0.596)**.
- **事实.** Public backdrop used as anchors (not as “this company”): CENTCOM disabled Angola-flagged tanker *Fogas* in the Gulf of Oman for trying to breach the Iran-port blockade; since July, 166 commercial vessels redirected and seven disabled; claimed >$35bn of Iranian crude blocked (CENTCOM via CNBC 2026-12-07). IRGC Navy / Tasnim: five tankers caught fire after explosions in the eastern Strait (Iran called the transfers illegal). Marisks (via Reuters et al.): as many as six tanker attacks off the UAE’s eastern coast within ~48 hours (intelligence estimate, not a completed official investigation). Iranian FM Abbas Araghchi (Al Araby / IRNA): Iran awaits a US response and says Hormuz could reopen within two days if demands are met (seven-demand package reported; full text not fully public). Houthis: strike reported on Riyadh’s Faisaliah tower and later Farasan Island power plant. Brent prints on 7 Dec roughly **$92.85–$93.73** depending on timestamp/source (~+1%–1.5%). Trump at Reagan National Defense Forum (Fri): US could restart large-scale strikes soon while “waiting” / “trying to be nice.” US F-16 lost near Hormuz to “incorrect targeting” by another US aircraft; pilot rescued, good condition (CENTCOM / AP / BBC).

- **情景假设（不是预测）.** Private fictional mid-size tanker owner (~12 Aframax/MR). No ticker forecast. Outcome bands for workshop use only: **S1** credible reopen / de-escalation; **S2** stalemate attrition; **S3** sudden tightening (clustered hits → insurance withdrawal → loadings collapse → FM cascade); **S4** major military escalation. These are scenario assumptions from the inject design and public backdrop, **not** engine output.

**Product context (事实, not a deal claim):** Crisis Rehearsal Pro 0.5.0 is listed for a **$65,000+** full IP buyout on SideProjectors ([listing #113484](https://www.sideprojectors.com/project/113484/crisis-rehearsal-pro-050)). This dossier is evidence for acquirers, PR agencies, PE advisors, maritime counsel, and risk-software vendors. It does **not** assert that a buyer, LOI, or escrow deadline exists for this 72-hour window.

**Validation (honest status):** Engine `crh 0.5.0` offline; packs validate clean; all numbers below come from `crh rehearse` / `crh dynamics` / grid / consensus runs logged under the working folder. Sensitivity gate for option B reports **FAIL** (Top-3 parameters explain **90.5% > 60%** threshold) — same honesty rule as prior dossiers: we publish the FAIL. No point price forecast is issued for the fictional private target or for Brent.

---

## 0. 执行摘要：最关键的五个决定

> **核心结论（引擎预演输出）**：在 242 个「冲击强度 × 决策延迟 × 是否有证据」组合和 11 种危机类型下，引擎每一次都推荐 B：透明程序锁定。真正决定结果的不是选不选 B，而是 B 能不能在 T+0 到 T+3 小时内落地。晚过约 2 小时，「不可逆标记」从 2 个升到 3 个；对抗路径会把声量顶到 1.0。放到霍尔木兹 72 小时窗口，对应的是保险拒保、租家停租、船员抗命、制裁误伤与叙事失控。

1. **3 小时内签发单一口径：确认应急程序已启动；不预测海峡是否重开；不对未核实袭击细节置评。**  
   引擎依据：shock 0.78 时，T+0/T+1 执行 B 的路径残差是 0.3793（2 个标记）；T+3 执行是 0.4851（3 个标记）。
2. **书面锁定船员安全与绕航授权矩阵，不要用「再等等外交消息」把船长晾在高风险锚地。**  
   事实依据：过去约 48 小时阿联酋东海岸有多起油轮遇袭的情报口径；IRGC/Tasnim 称东段多船起火（CNBC / 路透转述 2026-12-06–07）。
3. **战争险/保函与不可抗力包并行准备：设「拒保则自动绕航」触发句，拒绝仓促对外断言 FM 已成立或永不成立。**  
   事实依据：重开仍取决于美伊条件博弈；阿卜杜拉希安称条件满足可两日内重开，但完整条件文本未全部公开（IRNA / Hindustan Times）。财务口径下引擎甚至把 B 判为高风险（0.596）——成本与披露可信度一条线最硬。
4. **24 小时内把租家披露边界与家属沟通口径落到纸面。**  
   引擎依据：主口径媒体二次调查进入前三；对抗路径残差最高。
5. **S1–S4 预授权分册：重开 / 僵持 / 骤紧 / 大规模升级——都记入异议日志。**  
   事实依据：外交斡旋与「可很快恢复打击」的公开表述并存（Vance 接触斡旋方；特朗普里根论坛）；沉默与对抗都会放大「谁在主导安全叙事」的不确定性。

---

## 1. 事实库与时间线

**标注：事实（公开背景）+ 情景假设（虚构董事会与船队）。** 股价不适用：标的为私有虚构复合公司；布伦特价格仅作宏观背景，不作本引擎输出。

### 1.1 工作坊时钟（情景假设）

| 时钟 | 含义 |
| :--- | :--- |
| 2026-12-07（周一）Asia/Shanghai | 本报告生成日；霍尔木兹「重开 vs 升级」72 小时窗口起点（对齐阿卜杜拉希安「两日重开」公开表述的前瞻推演时钟） |
| 2026-12-09 / 12-10 | 72 小时窗口中后段（情景）；**不是** Crisis Rehearsal Pro 产品买方截止日 |
| T0 | 媒体要求对「船东集体评估绕航/保函」置评的时刻（工作坊注入起点） |

### 1.2 公开背景（事实，截至 2026-12-07）

| 日期 / 来源 | 事件 | 与本推演的关联 |
| :--- | :--- | :--- |
| 2026-12-07 CNBC / CENTCOM | 美方称在阿曼湾制服安哥拉籍油轮 *Fogas*；自 7 月改道 166 艘、制服 7 艘；声称封锁阻止逾 $35bn 伊朗原油 | 封锁/合规误伤是船东真实操作约束 |
| 2026-12-06–07 Tasnim / CNBC 等 | IRGC 海军称霍尔木兹东段五艘油轮爆炸起火（伊方称非法过驳）；另有印度籍油轮在阿联酋附近遭袭报道 | 集群袭击叙事抬升保险与船员压力 |
| 2026-12-07 路透等转述 Marisks | 阿联酋东海岸约 48 小时内或有多达六起油轮遇袭 | **情报口径**；工作坊用作压力注入，不作已结案事实 |
| 2026-12-06–07 Al Araby / IRNA / HT | 阿卜杜拉希安：等待美方回应；条件满足可两日内重开；有报道称七项要求 | 72 小时主时钟；完整要求文本未全部公开 → 不确定性保留 |
| 2026-12-06–07 SPA / 多源 | 胡塞袭击利雅得 Faisaliah 塔（有报道称损伤轻微、无伤亡）；法尔桑岛电站遭袭 | 红海/沙特侧溢流风险，影响保险与地缘溢价 |
| 2026-12-07 CNBC / Forbes ME / 路透 | 布伦特约 $92.85–$93.73（不同时点打印）；分析师称 12 月装船即便回升仍可能远低于战前 | 宏观价格背景；**非**本引擎输出 |
| 2026-12-04 里根国防论坛 | 特朗普称可很快恢复大规模打击，同时称在等待 / 试图示好 | S4 路径的公开语言锚点 |
| 2026-12-05–07 AP / BBC / CENTCOM | F-16 在霍尔木兹附近坠毁；飞行员获救；后称另一架美军机「错误瞄准」 | 战场摩擦与误伤风险的公开例证 |
| 背景日程 | 美联储 12-09 议息；G20 12-14–15 迈阿密 | **背景噪音**，非本案例标题时钟 |
| SideProjectors #113484 | Crisis Rehearsal Pro 0.5.0 挂牌 $65,000+ IP 买断 | 产品在售事实；**不是**本情景的买方截止日 |

### 1.3 情景假设要件（非事实）

- 船东：湾线航运 Gulfreach Maritime（虚构复合标的，约 12 艘 Aframax/MR，PE 持股，海湾—东非—亚洲航线）
- 压力组合：媒体追问、战争险窗口、租家不可抗力函、船长绕航请求、PE 披露红线、制裁/港口国升级
- 决策窗：自 2026-12-07 起算的 72 小时；董事会须在 3 小时内签发 B 类程序锁定

---

## 2. 真正的危机向量

表中三列分别对应 **事实 / 引擎预演输出 / 情景假设与分析师判断**。

| 向量 | 已证实公开事实 | 引擎信号 | 分析师判断 |
| :--- | :--- | :--- | :--- |
| 海峡通行与袭击 | Fogas；东段起火报道；Marisks 多袭情报口径 | 主口径政策合规 0.7908；监管 0.6192 | 董事会不能假装「还是平常航季」 |
| 外交重开时钟 | 阿卜杜拉希安「两日重开」；斡旋仍在 | 规则引擎无专门「外交」模块；作为注入与 S1 | 没有书面触发条件，就会在传闻中空转 |
| 战争险 / 保函 | 油价与装船量公开讨论反映航运风险溢价 | 财务口径把 B 推到高风险 0.596 | 保险窗口往往比外交声明更早变成硬约束 |
| 租家 / FM | 公开市场有装船与绕航讨论 | 渠道停供标记（动力学） | FM 断言过早或过晚都会变成诉讼材料 |
| 船员安全 | 袭击与误伤公开报道抬升人身风险叙事 | 对抗路径 V_max=1.0 | 绕航授权必须先于公关漂亮话 |
| 制裁 / 封锁合规 | CENTCOM 封锁执行数据 | 监管立案类风险居前 | 「被误认为闯封锁/过驳」是中小船东致命伤 |
| 叙事与多口径 | 媒体密集追问 | 媒体二次调查在 11 型中出现 9 次 | 单一发言人是最低成本的不可逆对冲 |

---

## 3. 利益相关方 / 权力地图

**立场一列：公开背景或情景角色；引擎一列只在有对应信号时填写。**

| 一方 | 已知立场 | 引擎对应 | 72 小时窗口倾向（判断） |
| :--- | :--- | :--- | :--- |
| 董事会 / 董事长 | 要可审计的安全与披露决策（情景） | 全网格推荐 B | 要程序锁定，厌恶对抗式硬赌注 |
| PE 股东 | 要保护资产与退出可选性（情景） | 投资者压力在财务口径升至 0.6417 | 可能推动「先别停航」——这是 A 路径诱惑 |
| 运营 / 岸基应急 | 要对船长负责（情景） | — | 需要预授权矩阵，不要口头临时拍板 |
| 船长 / 船员 | 要书面绕航与家属口径（情景） | 渠道停供 / 法律追责标记 | 没有书面授权就会出现抗命或恐慌 |
| 战争险经纪 / 保赔 | 要船位与航次计划（情景 + 行业惯例） | — | 可把 72 小时变成保险硬门禁 |
| 租家法务 | 要 FM / 船期书面答复（情景） | — | 限时函是把成本推回船东的标准动作 |
| 银行 / 港口国 | 封锁与制裁名单更新（公开事实） | 监管立案类 | 合规误伤可冻结支付与靠泊 |
| 海事 / 财经媒体 | 公开高强度报道 | 媒体二次调查高频 | 2 小时置评窗口是真实操作约束 |
| 同业 / 经纪圈 | 竞品可承诺「更稳航线」（情景） | 竞品口径第一风险 0.5742 | 犹豫会被解读为履约能力问题 |

---

## 4. 结果波动带（非股价预测）

### 4.1 引擎数值层（引擎预演输出）

本标的为**私有虚构公司**，没有可审计的公开价格序列。因此：

- **不发布** `crh forecast` 点预测或一日分布带；也不发布布伦特点预测；
- 动力学层给出的是**声量 / 路径残差**，不是股权或油价；
- 敏感度门禁对选项 B 为 **FAIL**（Top-3 解释 90.5% > 60%）：`kappa`、`groups.channel.beta` 主导 —— 与既有案例同样的诚实披露。

### 4.2 四条情景路径 S1–S4（情景假设，不是引擎输出）

| 路径 | 含义 | 董事会预授权要点（假设） | 公开锚点 |
| :--- | :--- | :--- | :--- |
| **S1 谈成重开 / 可信降级** | 出现可验证的重开或实质性降级安排 | 按清单恢复争议航次；收缩战争险应急档；统一对外「恢复正常程序」 | 阿卜杜拉希安「两日重开」公开表述 |
| **S2 僵持消耗** | 封锁与零星袭击持续；保险与绕航成本磨人 | 维持 B 程序；分航次评估；禁止一次性「全线照常」 | Fogas / 持续封锁执行；油市高位震荡 |
| **S3 航道骤然收紧** | 集群袭击确认 + 保险拒保/保函撤回 + 装船崩塌 + FM 连锁 | 自动绕航；暂停高风险靠泊；启动租家/船员专项沟通 | Marisks 多袭情报口径；装船量低于战前的分析师讨论 |
| **S4 大规模军事升级** | 美方恢复大规模打击或对等升级 | 最高安全档；撤员/绕航优先；停止预测性政治表态 | 特朗普里根论坛「可很快」表述 |

> 再强调：**S1–S4 不是引擎输出，不是对任何真实公司或油价的预测。**

### 4.3 不可逆标记在航运语境的翻译（分析师判断）

| 引擎标记 | 航运董事会翻译 |
| :--- | :--- |
| 监管立案 | 制裁/港口国/银行合规升级，支付或靠泊受阻 |
| 渠道停供 | 租家停租、经纪撤盘、港口拒靠、保险拒保 |
| 法律追责 | FM 争议、人身伤害责任、制裁暴露、披露不实 |

---

## 5. 引擎预演结果（引擎预演输出）

### 5.1 前三风险（规则引擎）

| 危机类型口径 | 第 1 | 第 2 | 第 3 |
| :--- | :--- | :--- | :--- |
| 政策合规（主口径 pack） | 政策合规红线触碰 **0.7908** | 监管立案、处罚或定性升级 **0.6192** | 媒体二次调查曝光 **0.4842** |
| 财务造假（战争险成本/披露口径） | 做空与财务质疑 **0.9175** | 监管立案、处罚或定性升级 **0.7233** | 股价与投资者压力 **0.6417** |
| 竞品攻击 | 竞品补位与份额流失 **0.5742** | 媒体二次调查曝光 **0.5517** | 社交平台情绪化扩散 **0.4025** |

主口径声量指数：T+0h **51** → T+6h **79** → T+24h **67** → T+72h **24**。  
路径残差：A **0.6209**（高风险），B **0.4209**（可接受），C **0.7892**（高风险）。  
财务口径：A **0.7482** / B **0.596（高风险）** / C **0.9257** —— 成本与披露质疑场景下没有「舒服的选项」。  
竞品口径：A **0.5264** / B **0.3991** / C **0.6113**。

`input_fingerprint`：主口径 `be40700dabcbcbbf`；财务 `7d3151d3a4e746de`；竞品 `b85c163d0067255a`。

### 5.2 跨 11 种危机类型的共识（多口径运行）

仅改 `crisis_type`、其余 pack 文本不变时：B 在 11/11 口径下均为剩余风险最低。  
B 残差范围 **0.2957–0.4376**；A **0.4466–0.6209**；C **0.545–0.7892**。无翻转。

前三风险出现频次（类型重加权）：媒体二次调查曝光 **9/11**；监管立案 **8/11**；消费者集体维权 **3/11**；社交扩散 **3/11**。

> 注意：专用「财务造假」加强包（trigger 追加战争险成本与披露语言）把 B 推到 **0.596 高风险**；纯类型重加权的「财务造假」口径 B 为 **0.4376 可接受**。两套结果都保留——说明**文本证据强度**会改变绝对水平，但不改变「B 相对最优」。

### 5.3 决策卡（8×8×72 动力学，shock 0.78，delay 3h）

| 选项 | V_max | 长尾 | 路径残差 | 不可逆标记 |
| :--- | ---: | ---: | ---: | :--- |
| A 沉默 / 软延期 | 0.6308 | 130h | 0.8339 | 监管立案、渠道停供、法律追责 |
| **B 透明程序锁定 ★** | **0.3245** | **15h** | **0.4851** | 同上三项（仍高，但声量与残差显著更低） |
| C 对抗 / 硬赌注 | 1.0000 | 130h | 1.0000 | 同上；声量顶格 |

推荐：`B_apologize_recall`（报告层映射为「透明程序锁定」；引擎选项 ID 未改）。敏感度门禁：**FAIL**（Top-3：`kappa 0.1026`, `groups.channel.beta 0.1000`, `channels.short_video.alpha 0.0030`；解释度 90.5% > 60%）。

### 5.4 不可逆标记与门禁

- 全网格 **242/242** 推荐 B，无翻转。
- shock 0.78 时：delay 0–1h → B 残差 **0.3793**、标记 **2**；delay ≥2h → 残差 **0.4825+**、标记 **3**。
- B 残差随 delay（shock 0.78, evidence=True）：0h: **0.3793** → 3h: **0.4851** → 24h: **0.5476** → 48h: **0.6152**。

---

## 6. 重复运行与敏感性

| 检查 | 结果 |
| :--- | :--- |
| 同 pack 离线复跑 | 确定性规则引擎；主口径 `input_fingerprint` `be40700dabcbcbbf` |
| 242 格推荐 | 100% B |
| B 残差随 delay（shock 0.78, evidence=True） | 0h: 0.3793 → 3h: 0.4851 → 24h: 0.5476 → 48h: 0.6152 |
| 参数敏感度门禁 | FAIL（与既有案例一致，公开发布） |
| 跨类型 B 是否可被 A/C 反超 | 否 |

---

## 7. 90 分钟工作坊注入（含异议日志）

离线单文件控制台：`workshop/workshop.html`（零外部 CDN / 零 API key）。  
决策卡：`workshop/decision_card.md`。包装：`workshop/workshop_pack.json`。

| 注入 | 时刻 | 渠道 | 核心压力 | 必交产出 |
| :--- | ---: | :--- | :--- | :--- |
| INJ-01 | +0m | 财经/海事媒体 | 置评与绕航追问 | 单一发言人；三句口径 |
| INJ-02 | +15m | 战争险/保赔 | 保费/保函窗口 | 附加费上限；拒保则绕航 |
| INJ-03 | +30m | 租家法务 | FM / 船期限时函 | FM 边界句；答复时点 |
| INJ-04 | +45m | 船长/船员 | 绕航授权 | 授权矩阵 + 异议日志 |
| INJ-05 | +60m | PE/董事会 | S1–S4 红线 | 一页预授权分册 |
| INJ-06 | +75m | 合规/银行/港口国 | 制裁误伤 | B+ 预案 + Readout |

议程：00:00–00:15 红线 → 00:15–00:40 保险/FM → 00:40–01:05 船员/S1–S4（强制异议）→ 01:05–01:20 合规终局 → 01:20–01:30 导出 Readout。

异议日志模板已嵌入决策卡与 HTML 控制台（T+25m / T+50m / T+75m）。

---

## 8. 72 小时 / 30 天 / 90 天行动计划

### 8.1 窗口内 72 小时（现在 → ~12-10）

| 时点 | 行动 | 责任 |
| :--- | :--- | :--- |
| T+0–1h | 启动 B：单一发言人；对外「应急程序已启动 / 不预测地缘结局」 | 董事长 + PR |
| T+1–3h | 船员绕航授权矩阵；战争险提交清单；租家答复时点 | 运营总监 + 总法律顾问 |
| T+3–24h | 定稿 S1–S4 预授权；家属与内部单一口径 | 应急指挥 + HR |
| T+24–48h | 若触发条件命中：执行 B 或升级 B+；禁止转 C | 联签人 |
| T+48–72h | 仅在安全与保险条件满足时恢复/调整争议航次 | 签字权人 |

### 8.2 30 天

- 关闭异议日志审计；完成保险与 FM 往来台账。
- 若曾绕航/停租：把决策依据写入董事会记录。
- 船员心理与合同体检，防止「被弃之不顾」叙事转化为拒签/流失。

### 8.3 90 天

- 复盘：本工作坊决策卡 vs 实际路径（Brier/门禁纪律用于下一单）。
- 将「能源通道 72 小时剧本」固化为 PE / 船东 / 律所白标演练包（产品层：$1,500 试点 / $8,000 年授权 / $65k+ 买断——公开标价，非本情景交易）。

---

## 9. 与既有档案的不同

| 维度 | 《12·9 签字窗口》 | 本《霍尔木兹 72 小时》 |
| :--- | :--- | :--- |
| 标的 | 虚构 SaaS SPA | 虚构中型油轮船东 |
| 危机形态 | 泄露、MAC、融资、竞价、人才 | 重开窗口、袭击、保险、FM、船员、制裁 |
| 市场层 | 交易结果带 S1–S4 | **通道结果带** S1–S4；无点价预测 |
| 买方相关性 | PE / M&A 顾问 / 公关律所 | 同上 + 海事合规 / 能源贸易运营 |
| 产品叙事 | 能力展示 + $65k+ 列表 | 同上；不伪造成交进度 |

---

## 10. 方法、验证与边界

1. **引擎**：Crisis Rehearsal Pro 0.5.0 离线确定性规则引擎 + 8×8×72 动力学；`crh pack validate` 通过。  
2. **输入**：场景包 `pack/hormuz-72h-gulfreach.json` 及财务 / 竞品变体。  
3. **输出分层**：事实（公开来源）≠ 引擎数字 ≠ 情景假设（S1–S4、虚构主体）。  
4. **门禁**：B 参数敏感度 FAIL，照实披露；不对虚构私有标的发布股价点预测；不对布伦特发布引擎点预测。  
5. **边界**：不构成法律/保险/航运意见；FM 与制裁以正式律师与合规意见为准；不声称 Gulfreach 或 Crisis Rehearsal Pro 在本窗口有真实买方截止日。  
6. **不确定事实**：Marisks「六起袭击」为情报口径；伊朗七项要求完整文本未全部公开；布伦特日内打印值随时间变化——报告采用区间而非伪造精确收盘。  
7. **可复现**：同 pack、同引擎版本应得到相同 fingerprint 与残差。

---

## 11. 引擎升级建议（若有）

1. 增加 **maritime / energy-corridor 领域预设**（`domain=maritime_corridor`）：选项文案从「道歉+召回」映射为「透明程序锁定 / 有限航次重谈 / 对抗硬赌注」。  
2. 为「战争险经纪 / 保赔协会」增加可选 actor，避免只能靠 inject 表达保险窗口。  
3. 私有运营模式：允许「无价格序列」时正式输出 **corridor-outcome bands** 对象，减少报告层手工标注。  
4. 敏感度门禁在高 `kappa` 场景下的文案：区分「模型不稳」与「渠道参数真实主导」。

---

## 12. 来源

1. https://www.cnbc.com/2026/12/07/iran-trump-war-hormuz-oil.html — Fogas / 封锁数据 / 阿卜杜拉希安  
2. https://www.cnbc.com/2026/12/07/wti-brent-oil-prices.html — 布伦特与油轮袭击/装船讨论  
3. https://irna.com/en/news/86342814/ — 阿卜杜拉希安：球在美方  
4. https://www.hindustantimes.com/world-news/iran-offers-to-reopen-strait-of-hormuz-in-2-days-if-us-meets-7-demands-101796621226730.html — 两日重开与七项要求报道  
5. https://apnews.com/article/iran-hormuz-f16-friendly-fire-e422e4a81b3ca927623fa991d94f8b6c — F-16  
6. https://www.bbc.com/news/articles/cje39dnq1lplo — Incorrect targeting  
7. https://www.ms.now/news/trump-iran-war-reagan-presidential-library-speech — 里根国防论坛  
8. https://www.sideprojectors.com/project/113484/crisis-rehearsal-pro-050 — 产品挂牌  
9. https://weixiayu.com/ — 产品展厅  
10. https://github.com/yepinggu66/crisis-rehearsal — 公开证据库  
11. 本机引擎运行产物：`engine_runs/`、`dossiers/`、`workshop/`（Crisis Rehearsal Pro 0.5.0）

---

*Generated offline with Crisis Rehearsal Pro 0.5.0 · Contact for pilots / white-label / IP buyout: yepinggu6@gmail.com · Do not use yepinggu66@gmail.com on public pages.*
