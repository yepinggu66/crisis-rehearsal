# Crisis Rehearsal Pro — Pre-registered Prediction Ledger / 事前留底预测台账

This ledger exists so that anyone can check what we said **before** an outcome was public, and how well it scored afterwards.

## Rules / 规则

1. **Pre-registration only / 只做事前留底.** An entry is valid only if its commit is on GitHub (server timestamp) **before** the resolution source can show the outcome. Anything committed after the outcome is public is not a prediction and is not scored.
2. **Binary, falsifiable events / 二元、可证伪.** Each event has a probability `p` in [0, 1], a named resolution source (e.g. SEC EDGAR, the company's official press releases) and a written resolution rule. No price targets.
3. **Labels / 标注.** Every number is labelled either **engine output** (Crisis Rehearsal Pro `crh` residuals, which are *not* probabilities) or **analyst judgment (engine-referenced)**. All probabilities in this ledger are analyst judgment. They are not an "engine accuracy" claim.
4. **Scoring / 打分.** After resolution we add the outcome `o` (1 = YES, 0 = NO) and the Brier score `BS = (p − o)²` (0 is perfect; always answering 0.5 scores 0.25). Conditional events whose condition fails are marked **VOID** and are not scored. The running mean Brier score is reported over all scored events.
5. **Append-only / 只追加.** Committed entries are never edited or deleted. Outcomes, scores and corrections are added as new rows or new lines with their own dated commits (勘误只追加，不删改已提交条目). `git log` is the audit trail.

## Ledger / 台账

Times: ET = America/New_York; CST = Asia/Shanghai (UTC+8). "Submitted" = the first commit of the entry file, as timestamped by GitHub.

| ID | Event / 事件 | Submitted / 提交时间 | Resolves / 判定时间 | p | Label | Outcome | Brier |
|---|---|---|---|---|---|---|---|
| NVDA-20261209-1 | NVDA files the Q3 FY27 Form 10-Q on EDGAR by 2026-12-09 17:30 ET | see commit of `2026-12-09_nvda_10q_deadline.md` | 2026-12-09 17:30 ET / 2026-12-10 06:30 CST | 0.60 | analyst (engine-referenced) | YES | 0.16 |
| NVDA-20261209-2 | If filed: 10-Q states disclosure controls NOT effective **and** adds a new investigation/Megaspeed/material-weakness risk factor | same | 2026-12-16 17:30 ET / 2026-12-17 06:30 CST | 0.85 | analyst (conditional) | pending | – |
| NVDA-20261209-3 | NVIDIA discloses a reclassification/revision of Megaspeed-related revenue | same | 2026-12-16 17:30 ET / 2026-12-17 06:30 CST | 0.30 | analyst | pending | – |
| NVDA-20261209-4 | NVIDIA announces buybacks suspended, paused or currently restricted | same | 2026-12-16 17:30 ET / 2026-12-17 06:30 CST | 0.15 | analyst | pending | – |
| NVDA-20261209-5 | NVIDIA files an 8-K with Item 5.02(a)–(d), 4.01 or 4.02 | same | 2026-12-16 17:30 ET / 2026-12-17 06:30 CST | 0.25 | analyst | pending | – |

Full definitions and resolution rules: [`2026-12-09_nvda_10q_deadline.md`](2026-12-09_nvda_10q_deadline.md).

Running mean Brier (scored events): 0.16 (1 scored event)

---
Synthetic tabletop exercise, not investment advice. Contact: yepinggu6@gmail.com

### NVDA-20261209-1 (E1) — NVIDIA Q3 FY27 10-Q filed by 2026-12-09 17:30 ET?
- Prior probability: 0.60
- Outcome o: 1 (YES, filed on time)
- Brier: (0.60 − 1)² = 0.16
- Evidence: EDGAR 10-Q, accession 0001045810-26-000101, filing date 2026-12-09, accepted 2026-12-09 16:41:29 ET (21:41:29 UTC; 2026-12-10 05:41:29 Asia/Shanghai). https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm
- Scored (判定时间): 2026-12-10 06:50 Asia/Shanghai

### Summary table sync — 2026-12-12 Asia/Shanghai
- The summary table above is updated so NVDA-20261209-1 shows the E1 result already appended below on 2026-12-10: Outcome YES, Brier 0.16.
- The pre-registered probability 0.60 and the appended E1 record are unchanged.
- Running mean Brier is updated from none scored yet to 0.16, over the 1 scored event.
- E2–E5 remain pending until 2026-12-16 17:30 ET / 2026-12-17 06:30 Asia/Shanghai.
- The earlier pending cells remain in git history at commit f622ba1.
