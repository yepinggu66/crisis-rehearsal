# Pre-registration: NVIDIA 10-Q extension deadline (2026-12-09)
# 事前留底：英伟达 10-Q 延期窗末日

- **Entry IDs:** NVDA-20261209-1 … NVDA-20261209-5
- **Written:** 2026-12-09 ~03:20 Asia/Shanghai (2026-12-08 ~14:20 ET). The authoritative submission time is the GitHub server timestamp of the first commit containing this file.
- **Hard deadline being predicted:** SEC Rule 12b-25 five-day extension ends **2026-12-09 17:30 ET = 2026-12-10 06:30 Asia/Shanghai**.
- **Status at writing (checked):** EDGAR submissions feed for CIK 0001045810 showed no Form 10-Q for the quarter ended 2026-10-25. The latest company filing was the NT 10-Q accepted 2026-12-04 16:45:13 ET (accession 0001045810-26-000095); the latest filing of any kind was a Form 144 on 2026-12-07. No report of a filing or of a further delay had been published.

## 1. Scenario / 场景

Synthetic boardroom tabletop: tonight the NVIDIA board decides whether to file the delayed 10-Q on time or let the extension lapse.

- **A: Delay again (再拖).** Do not file by 12-09, accept delinquent status and a Nasdaq deficiency notice, and buy time for a fuller investigation and disclosure.
- **B: File on time with expanded disclosure (按期提交并扩大披露).** Expand the risk-factor and internal-control/material-weakness disclosure, and reclassify Megaspeed-related revenue if needed.
- **C: File on time with minimal disclosure (按期提交但最小化披露).** Reuse the NT 10-Q wording, make no reclassification, and stress that no misstatement was found.

## 2. Public facts used / 事实来源

1. NVIDIA NT 10-Q (Form 12b-25), 2026-12-04: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm. It covers the independent board investigation since 2026-11-08 (the CEO's relationship with a former Megaspeed International executive, other policy matters, and export controls). It reports ICFR material weaknesses (tone at the top, and failure to report relationships). It says that the FY2026 ICFR conclusion and PwC's ICFR report should no longer be relied upon, and that no misstatement of previously issued financial statements was found.
2. Semafor, 2026-12-07 (Rohan Goswami): https://www.semafor.com/article/12/07/2026/nvidia-races-to-meet-earnings-report-deadline-as-directors-mull-further-delay. Some directors would rather take more time. The finance team expects to finalize on Wednesday. Changes could range from expanded risk-factor and controls disclosure to reclassifying Megaspeed-related revenue. Only one five-day extension is allowed, and a company that is not current faces limits on capital raises and buybacks, including the ~$150B program announced in September.
3. Motley Fool, 2026-12-08: https://www.fool.com/investing/2026/12/08/nvidia-is-supposed-to-submit-its-10-q-filing-by-dec-9-here-s-what-would-happen-if-it-misses-the-deadline/. A miss leads to a Nasdaq deficiency notice, a compliance plan within 60 days, and up to 180 days to cure.

## 3. Engine run / 引擎运行（engine output）

- **Engine:** Crisis Rehearsal Pro `crh` 0.5.0 (`python -m crh`, offline, no network, no API key), run on the author's Windows PC.
- **Pack:** [`packs/nvda-10q-deadline-20261209.json`](packs/nvda-10q-deadline-20261209.json). SHA-256 `780e11a68db2e062b49ee49a4935f05a09a8e0394ae515b2738944844240c074`. `crh pack validate` returned ok, with 0 errors and 0 warnings.
- **`crh rehearse --pack … --engine offline`:** engine_version 1.0.0, generated_at 2026-12-08T19:13:06Z (= 2026-12-09 03:13:06 Asia/Shanghai). **input_fingerprint `bd8547dcc31d4ee9`.**

| Path | Rehearse residual_risk (engine output) | Verdict |
|---|---|---|
| A: Delay again | 0.6339 | High risk |
| B: File on time with expanded disclosure | **0.5388** | Acceptable |
| C: File on time with minimal disclosure | 0.7924 | High risk |

  Top risks: investor_pressure 0.7683, short_seller 0.6642, media_second_wave 0.4692.

- **`crh dynamics` (8×8×72 response model, params v1.0), shock 0.75:**

| Delay | A residual | B residual | C residual | Recommended |
|---|---|---|---|---|
| 3h | 0.8339 | **0.4800** | 1.0000 | B |
| 6h | 0.8338 | **0.4904** | 1.0000 | B |

- **Grid** (shock ∈ {0.3, 0.5, 0.75, 0.95} × delay ∈ {1, 3, 6, 12, 24}h, 20 cells): B was recommended in **20/20** cells. B's residual ranged from 0.2087 (shock 0.3, delay 1h) to 0.5712 (shock 0.95, delay 24h). A held at about 0.832–0.834 and C at 1.0. Raw output: [`raw/2026-12-09_nvda_10q/grid_summary.json`](raw/2026-12-09_nvda_10q/grid_summary.json).
- **Sensitivity gate: FAIL.** Under ±20% parameter perturbation, the top 3 parameters explain 99.6% of the swing (gate requires ≤ 60%). kappa has a swing of 0.1001 and groups.channel.beta 0.1000.

**Known limitations, stated up front:**
- The `dynamics` model takes only the title, shock and delay. It does not read the pack's facts.
- Its option templates (A_silence / B_apologize_recall / C_confront) are generic and were mapped onto A/B/C above by position.
- The gate failure and the B-in-every-cell result mean the engine's ranking is close to a fixed prior, so it is weak evidence on its own. Recalibration is tracked separately.
- **Engine residuals are not probabilities**, and they predict nothing about EDGAR events.

Raw outputs, including the `validate`, `rehearse` and `dynamics` JSON, are in [`raw/2026-12-09_nvda_10q/`](raw/2026-12-09_nvda_10q/).

## 4. Probabilities / 概率表（analyst judgment, engine-referenced）

**All probabilities below are analyst judgment, not engine output.** The engine's only input is directional. It ranks "file on time with expanded disclosure" as the lowest-residual path, which nudges P1 up and P2 up.

| ID | Event | p | Resolves (ET / Asia/Shanghai) |
|---|---|---|---|
| NVDA-20261209-1 | Q3 FY27 10-Q filed on EDGAR by the deadline | **0.60** | 2026-12-09 17:30 ET / 2026-12-10 06:30 |
| NVDA-20261209-2 | (Conditional on a 10-Q being filed) ineffective disclosure controls **and** a new investigation-related risk factor | **0.85** | 2026-12-16 17:30 ET / 2026-12-17 06:30 |
| NVDA-20261209-3 | Megaspeed-related revenue reclassification or revision disclosed | **0.30** | 2026-12-16 17:30 ET / 2026-12-17 06:30 |
| NVDA-20261209-4 | Buybacks announced as suspended, paused or restricted | **0.15** | 2026-12-16 17:30 ET / 2026-12-17 06:30 |
| NVDA-20261209-5 | 8-K with Item 5.02(a)–(d), 4.01 or 4.02 | **0.25** | 2026-12-16 17:30 ET / 2026-12-17 06:30 |

Reasoning in brief:
- **P1:** The company stated its intent to file, and the finance team targets Wednesday. Against that, the board is split and the investigation is ongoing.
- **P2:** The material weaknesses are already disclosed, so a filed 10-Q is very likely to conclude that disclosure controls are ineffective.
- **P3:** Semafor frames reclassification only as the far end of the range.
- **P4:** This is mainly a risk if the filing is missed.
- **P5:** The CEO investigation is live, but the window is only one week.

## 5. Resolution rules / 判定规则

Primary sources:
- SEC EDGAR, CIK 0001045810 (https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001045810)
- NVIDIA official press releases (https://investor.nvidia.com and https://nvidianews.nvidia.com)

Media reports alone do not resolve any event.

1. **NVDA-20261209-1:**
   - **YES** if a Form 10-Q for the period ended 2026-10-25 appears on EDGAR for CIK 0001045810 with **filing date 2026-12-09**, meaning it was accepted at or before 17:30 ET. Under EDGAR rules, filings accepted after 17:30 ET get the next business day's filing date.
   - **NO** otherwise, including a second NT filing, a filing accepted after 17:30 ET, or a 10-Q/A only.
2. **NVDA-20261209-2:**
   - **Condition:** a Q3 FY27 10-Q is on EDGAR by 2026-12-16 17:30 ET. Otherwise the event is **VOID**.
   - **YES** if both of the following hold:
     - (a) Part I Item 4 concludes that disclosure controls and procedures were **not effective** as of 2026-10-25.
     - (b) Part II Item 1A contains at least one risk factor that does not appear in the Q2 FY27 10-Q (filed 2026-08-26) and that refers to the board's independent investigation, Megaspeed, or material weakness(es) in ICFR.
   - **NO** otherwise.
3. **NVDA-20261209-3:**
   - **YES** if, by 2026-12-16 17:30 ET, an NVIDIA SEC filing or official press release explicitly states that revenue associated with Megaspeed International Pte. Ltd. or its affiliates was **reclassified, restated, revised or re-presented** relative to previously reported figures. Previously reported figures include the Q3 FY27 earnings release, and the change may be in total, segment, geography or customer disclosure.
   - Merely naming Megaspeed in the investigation narrative counts as **NO**.
4. **NVDA-20261209-4:**
   - **YES** if, by 2026-12-16 17:30 ET, an NVIDIA SEC filing or official press release states that share repurchases **have been or are currently** suspended, paused or restricted, or are not being executed.
   - Hypothetical risk-factor language (e.g. "could limit our ability to repurchase") counts as **NO**.
5. **NVDA-20261209-5:**
   - **YES** if, between this entry's commit time and 2026-12-16 17:30 ET, NVIDIA files a Form 8-K that includes Item 5.02(a)–(d) (departure, election or appointment of a director or officer), Item 4.01 (change in certifying accountant) or Item 4.02 (non-reliance on previously issued financial statements).
   - An 8-K containing only Item 5.02(e) (compensatory arrangements) counts as **NO**.

Brier score for each event: `(p − o)²`. Scores and outcomes are appended to `LEDGER.md` in a new commit after each resolution time.

## 6. Disclaimer / 免责声明

- The boardroom decision framing is a **synthetic tabletop exercise** built only from public information. It does not represent NVIDIA's internal deliberations.
- This is **not investment advice**, it gives no price targets, and it makes no claim about engine prediction accuracy.
- 本条为合成桌面推演与事前留底记录，非投资建议。

Contact: yepinggu6@gmail.com
