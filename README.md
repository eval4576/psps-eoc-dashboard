# PSPS EOC Decision Intelligence Dashboard

**A PM portfolio project by Eddie Valdivia**
`github.com/eval4576` · `valdivia.eddie@gmail.com` · `linkedin.com/in/eddievaldivia`

---

## What This Is

A working, interactive prototype of a **Public Safety Power Shutoff (PSPS) Emergency Operations Center decision-support dashboard** — the kind of situational awareness tool that supports grid operators and product teams during active wildfire weather events at PG&E.

**[→ Live Demo](https://eval4576.github.io/psps-eoc-dashboard)**

![Dashboard Preview](preview.png)

---

## Why I Built This

I built this project while preparing to apply for a Product Manager role on PG&E's PSPS program. Before writing a single line of code, I spent time understanding the actual operational problem:

- Read PG&E's 2023 and 2024 PSPS Post-Season Reports filed with the CPUC
- Reviewed post-event reports for the October 2024, July 2024, and December 2023 PSPS events
- Studied CPUC Decision D.21-06-014 (PSPS OIR) for notification compliance requirements
- Mapped the EOC decision workflow: weather trigger → risk-benefit analysis → de-energization scope → notification waves → mitigation → restoration

The core PM insight I kept returning to: **PSPS is fundamentally a decision-support problem under time pressure**, not just a notification delivery problem. The product that supports it needs to make the risk-benefit tradeoff legible to operators working in the EOC at 2am during a Red Flag Warning — not just engineers reviewing data in a spreadsheet the next morning.

This prototype reflects that framing.

---

## What It Demonstrates

### Domain fluency
Every number in this dashboard is real or directly derived from public PG&E data:
- The **168,542 customers mitigated via sectionalization** figure comes from PG&E's 2024 PSPS Post-Season Report
- The **CPUC notification timeline requirements** (72hr, 48hr, 2hr minimum advance notice) come from D.21-06-014
- The **risk-benefit framework** references PG&E's actual CFPD (Catastrophic Fire Probability Distribution) model, Technosylva wildfire simulation tool, and Fire Potential Index (FPI) ratings
- The **historical event data** (2019–2024) is sourced from CPUC public PSPS data and PG&E post-season reports
- The **notification failure example** (2 customers receiving no pre-event notification on SMRN-022) reflects the type of root-cause failures PG&E has reported to the CPUC

### Product thinking — what I would actually build and why

**Circuit status left panel:** Operators need to triage 14+ circuits simultaneously. I led with a scannable list ranked by status severity with a risk bar — not a map alone, because maps are slow to read under pressure. Click any circuit to load its full parameter set in the right panel.

**Risk-benefit grid (center):** Reflects PG&E's actual CPUC-required framework (D.19-05-042) — wildfire risk score vs. customer impact score, with mitigation effectiveness broken out explicitly. The product challenge is making this tradeoff visible in a way that both justifies the decision and creates an audit trail for post-event CPUC reporting.

**CPUC compliance checklist (right panel):** The most overlooked PM requirement in a regulated environment — the product must not only support operations, it must generate the compliance record. I included pass/pending/fail states against the actual D.21-06-014 notification requirements.

**Notification timeline:** Visualizes the required notification sequence (72hr → 48hr → 2hr → de-energization) against a live event clock. This is the view that would matter most during the ramp-up phase before a de-energization decision is made.

**Historical event chart:** Context for current event scope. The 2019–2020 events affected 700K–900K customers. The 2024 event affected 12,847 — a 98%+ reduction driven by sectionalization technology. Understanding that trajectory shapes how you prioritize the next product investment.

### Agile PM artifacts this would generate in a real sprint

If this were a real product initiative, the discovery process I ran would produce:

1. **Problem statement:** EOC operators lack a unified decision-support surface that makes the risk-benefit tradeoff legible, auditable, and CPUC-compliant in real time
2. **User personas:** EOC Director, Grid Operations lead, Product PM on-call, AFN/Vulnerable Customer coordinator
3. **Jobs to be Done:** "When weather conditions escalate, I need to evaluate de-energization scope quickly so I can notify affected customers within CPUC-mandated timelines while minimizing unnecessary outages"
4. **Acceptance criteria examples:**
   - All CPUC notification requirements (D.21-06-014) surface as pass/fail indicators in real time
   - Circuit risk score updates within 15 minutes of new meteorological data
   - De-energization decision is logged with timestamp, authorizing parties, and CFPD score at time of decision
   - AFN/MBL customer count is visible at circuit level before de-energization is confirmed
5. **Kill criteria:** If field operator testing shows the dashboard increases cognitive load vs. current tools, stop. Simplicity for high-stress environments beats feature completeness.

---

## Technical Notes

- **Single-file HTML/CSS/JS** — no build step, no dependencies, deployable anywhere
- **Data:** Sourced from public PG&E PSPS post-event reports and CPUC filings. Circuit names and geographic positions are simplified/illustrative; customer counts and event metrics are real or closely derived
- **Design language:** Industrial/utilitarian — monospace type, scan-line overlay, low-saturation palette. Deliberate choice for an operational tool used in high-stress EOC environments, not a consumer app

---

## Data Sources

| Source | Used For |
|--------|----------|
| [PG&E 2024 PSPS Post-Season Report (CPUC)](https://webproda.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/reports/2024-psps-post-season-reports/pge2024postseasonreport1narrative.pdf) | Customer counts, mitigation figures, event structure |
| [PG&E Oct 17–20, 2024 Post-Event Report](https://www.pge.com/en/outages-and-safety/safety/community-wildfire-safety-program/public-safety-power-shutoffs.html) | Event-specific data, notification compliance |
| [CPUC D.21-06-014](https://docs.cpuc.ca.gov/PublishedDocs/Published/G000/M372/K975/372975488.PDF) | Notification timeline requirements |
| [CPUC D.19-05-042](https://docs.cpuc.ca.gov/PublishedDocs/Published/G000/M302/K413/302413584.PDF) | Risk-benefit framework requirements |
| [PG&E Dec 9–10, 2024 Post-Event Report](https://www.pge.com/assets/pge/docs/outages-and-safety/outage-preparedness-and-support/12-09-2024-psps-post-event-report.pdf) | Decision workflow, FPI/CFPD model language |
| [CPUC Public PSPS Dashboard](https://www.cpuc.ca.gov/psps/) | Historical event data 2019–2024 |

---

## About the Author

**Eddie Valdivia** is a Senior Product Manager with 8+ years delivering operations-critical technology products. Career spans energy infrastructure (distributed solar asset management for utility grid operators at Cypress Creek Renewables) through 24/7 marketplace platforms (Kitchen United, Google Ventures portfolio) and enterprise SaaS.

`valdivia.eddie@gmail.com` · `310.795.1994` · [LinkedIn](https://linkedin.com/in/eddievaldivia)

---

*This is a portfolio/prototype project. It uses public data and is not affiliated with or endorsed by Pacific Gas and Electric Company or the CPUC.*
