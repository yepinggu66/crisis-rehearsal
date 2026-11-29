# Crisis Rehearsal Pro 0.5.0 — Geopolitical & Energy Risk War-Game Dossier
## Persian Gulf Escalation in the Sunday Night Pricing Vacuum: Fishing-Boat Drone Incident, Iran's Wartime Fiscal Crisis & The 3-Gate Pre-Open Decision Card

> **Date**: November 29, 2026 (22:06 CST — 9 hours before Monday 07:00 CST Asian crude open)  
> **Engine**: `Crisis Rehearsal Pro 0.5.0` (Explicit 8×8×72 Multi-Stakeholder Dynamics + P3 90-Min Executive Tabletop Console)  
> **Why This Scenario Tonight**: Sunday night is a **pricing vacuum**—Asian oil futures do not open until Monday 07:00 CST and London Lloyd's war-risk underwriters open Monday morning. Unlike a declared blockade (which gives AIS and naval-notice warnings), a contested **misattribution / fishing-boat strike** produces conflicting claims—forcing risk desks to sign off under irreducible uncertainty.

---

## 0. Verified Real-World Context (Nov 28–29, 2026)

1. **Contested Strait of Hormuz Fishing-Boat Strike (Nov 29, ~03:30 AM local)**: Iran's regular army and state media (*Mehr News*, *Shafaq*, *House of Saud*) reported a U.S. drone struck an Iranian fishing vessel near Sirik County (Hormozgan Province / Strait of Hormuz), rescuing two fishermen while the boat's owner (*Mahmoud Alafteh*) remained missing amid strict U.S./coalition naval blockade enforcement.
2. **Concurrent Regional Maritime Friction (Saudi Arabia, Kuwait, Houthis, Yemen)**: Over the same Nov 28–29 weekend, Somali pirates using a fishing boat briefly hijacked UAE cargo vessel *MV Marsa Virgo* off Yemen (*The National*, *The Hindu*), while coalition forces maintained heightened maritime enforcement across Gulf shipping lanes serving Kuwait, Saudi Arabia, and Iran (*Seatrade Maritime*, *Rudaw*).
3. **Iran's Wartime Fiscal Bleeding ("We Have No Money")**: In a rare televised admission, Iranian President **Masoud Pezeshkian** declared *"We have no money"* amid >80–90% inflation, smartcard bread/flour rationing, fuel subsidy cuts, and Tavanir 2-hour daily rolling blackouts (*Fortune*, *Washington Post*, *RFE/RL*, *New Arab*). Historically, fiscally cornered states face heightened pressure to project external toughness—raising asymmetric retaliation risk even when full-scale war is unaffordable.

---

## 1. Engine Simulation Output (`Crisis Rehearsal Pro 0.5.0`)

We modeled the exact **three institutional paths** across two timing regimes in `crh dynamics` (`model/params.v1.json`)—**Regime 1 (`T+2h` inside the Sunday pricing vacuum, `shock=0.78`)** vs. **Regime 2 (`T+10h` after Monday Asian oil open & London war-risk repricing, `shock=0.92`)**:

| Strategy Path | Regime 1: Pre-Open Sunday Vacuum (`T+2h`, `shock=0.78`) | Regime 2: Post-Open Delayed Reaction (`T+10h`, `shock=0.92`) | Institutional Risk Verdict |
| :--- | :--- | :--- | :--- |
| **Option A: Wait for Asian Market Open** (`观望等开盘`) | `V_max = 0.6308`<br>`Long-tail = 130h`<br>`Residual = 0.8339` | `V_max = 0.6307`<br>`Long-tail = 130h`<br>`Residual = 0.8338` | Unhedged exposure absorbs full Monday 07:00 CST crude gap-up and London >50% war-risk repricing. |
| **Option B: Pre-Open De-Risk & War-Risk Lock** (`开盘前降敞口并锁保险` ★ Recommended) | **`V_max = 0.3245` (-48.6%)**<br>**`Long-tail = 14h` (-89.2%)**<br>`Residual = 0.4825` (`0.0243` at T+72h) | `V_max = 0.3772` (+16.2%)<br>`Long-tail = 22h` (+57.1%)<br>`Residual = 0.5270` (`0.0259` at T+72h) | **The delay is the damage**: waiting 8 hours past Asian open stretches the tail **+57.1%** (`14h → 22h`) and locks in worse hedge/insurance fills. |
| **Option C: Speculative Long Escalation Bet** (`反向加仓押升级`) | **`V_max = 1.0000` (ceiling)**<br>`Long-tail = 130h`<br>`Residual = 1.0000` | **`V_max = 1.0000` (ceiling)**<br>`Long-tail = 130h`<br>`Residual = 1.0000` | **The #1 Post-Mortem Fiduciary Trap**: Most institutions dare not put Option C on a decision card—yet in an unverified misattribution event, betting long on escalation triggers violent mean-reversion losses and compliance inquiries if CENTCOM denies or Iran limits response to verbal protest. |

---

## 2. The 3 Mandatory Decision Gates

1. **Decision Gate 1 (`T+0`, Pre-Open Sunday Night — Before Monday 07:00 CST)**:
   - *Questions*: Do we hedge crude oil and Gulf freight exposure before Asian open? To what ratio (e.g., 30%–50% tactical collar vs. 100%)? **Who holds explicit Sunday-night sign-off authority to move positions when markets are closed?**
2. **Decision Gate 2 (`T+6h`, Verification Window)**:
   - *Questions*: If Iran issues only a verbal diplomatic protest, do we unwind or hold the pre-open hedge? Conversely, if retaliation targets a U.S. military base or Saudi energy node rather than a contested fishing vessel, do we double coverage immediately?
3. **Decision Gate 3 (`T+24h`, London Lloyd's War-Risk & Chartering)**:
   - *Questions*: If London war-risk premiums jump >50% in a single session, do we reroute, divert ports, or suspend Strait of Hormuz transits? **Who notifies cargo/energy clients, and at what exact hour?**

---

## 3. Five Falsifiable Early Signals (Upgrade / De-Escalation Triggers)

| # | Observable Early Signal | What It Confirms | Immediate Desk Action |
| :---: | :--- | :--- | :--- |
| **1** | **IRGC publishes drone wreckage or formal attribution report** | Regime is framing the incident for escalatory domestic mobilization | Hold pre-open hedge; prepare Gate 2 upgrade |
| **2** | **U.S. CENTCOM formally acknowledges vs. denies the strike** | Acknowledgment = hard red-line; denial/ambiguity = diplomatic off-ramp | If denied + verbal Iran protest only → execute Gate 2 controlled unwind |
| **3** | **Houthi strike on Saudi energy nodes (Abqaiq / Yanbu)** | Escalation has crossed from maritime friction into core oil supply | Trigger B+ emergency hedge doubling & freight surcharge clause |
| **4** | **Lloyd's London war-risk premium jumps >50% in 1 day** | Insurance market pricing active Strait choke-point risk | Trigger Gate 3 port diversion / transit suspension & client notice |
| **5** | **Iran seizes a commercial vessel in the Strait of Hormuz** | Classic tit-for-tat asymmetric retaliation | Lock multi-week rerouting & charter force-majeure protocol |

---

## 4. Reproducibility & 90-Minute Tabletop Console

```bash
# Regime 1: Pre-Open Sunday Vacuum (T+2h, shock=0.78)
crh dynamics --title "Persian Gulf Escalation R1" --shock 0.78 --delay 2 --sensitivity --json

# Regime 2: Post-Open Delayed Reaction (T+10h, shock=0.92)
crh dynamics --title "Persian Gulf Escalation R2" --shock 0.92 --delay 10 --sensitivity --json

# 90-Minute Interactive Boardroom Console (domain=gulf_escalation, en, W3C aria-live enabled)
crh workshop --domain gulf_escalation --lang en --shock 0.78 --delay 2 --title "Persian Gulf Escalation: Sunday Night Pricing Vacuum" --out ./workshop_kit
```

> **Disclaimer**: This dossier is a deterministic geopolitical and energy-risk tabletop exercise generated by `Crisis Rehearsal Pro 0.5.0`. It is **not** trading, investment, maritime-legal, or military advice.
