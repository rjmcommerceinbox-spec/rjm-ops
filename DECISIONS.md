# Decision log (newest first)

| Date | Decision / fact | Approved by | Source |
|---|---|---|---|
| 2026-12-01 | Rule: any session that completes an action (payment, email sent, order, listing change) records it in CURRENT_STATE (via state_updates.md or Helm) before it ends. Trigger: the 30 Nov ExaClair payment was not recorded. | Rob | chat 1 Dec 08:30 |
| 2026-11-30 | ExaClair statement £547.12 PAID in full (evening), funded by £500 director's loan (total £3,000). ExaClair balance £0, £500 credit headroom. | Rob | Rob confirmed 1 Dec 08:30 |
| 2026-12-01 | **Single source of truth:** live status, open items and rules in force live in `CURRENT_STATE.md` in Drive "RJM AI Team/aiteam" (https://drive.google.com/drive/folders/15I5-FbiW9AffejOeJ2KDix6NrYh6Xrgb (file named exactly CURRENT_STATE.md; the newest one wins)). Docket owns it (daily rewrite); agents feed `state_updates.md`. This repo keeps the decision log, rules and app code. Every session reads CURRENT_STATE first. | Rob | chat/voice 1 Dec |
| 2026-12-01 | Clearance stock from Sam = bigger opportunity: flag same day, buy beyond 77 days' cover; take all if ROI ≥100%, ≥5 sales/mo, not gated; clearance first for cash. | Rob | chat 1 Dec 07:08 |
| 2026-12-01 | Actual Amazon fees (Nov orders) written to master inventory col O for 10 SKUs; fees ~£0.90/unit above plan. Rhodia 116114C now loss-making – don't reorder. | Rob | Seller Central Transaction View 1 Dec |
| 2026-11-30 | Exacompta/Guildhall restriction LIFTED on all 11 ASINs (case 13539525452). Return-for-credit cancelled; 65 units to go to FBA. Min/max set 1 Dec. | Amazon | email 30 Nov 13:22 |
| 2026-11-30 | PureBox 3-pack listings created: RJM-PB-B100-3 B0HQZL2J18 £39.99, N100-3 B0HQZM3G2P £34.99, N40-3 B0HQZHBRD5 £29.99. | Rob | Amazon emails 30 Nov 18:15 |
| 2026-11-30 | IONOS → Gmail forwarding confirmed live. | Rob | charter 30 Nov |
| 2026-11-29 | Supermetrics dropped (trial ends 2 Dec, not renewed); sales data from the RJM Amazon App. No paid subscriptions without Rob's yes. | Rob | chat 29 Nov |
| 2026-11-29 | ExaClair orders ≥ £200 nett per warehouse; raise quantities rather than send small orders. Pre-order checklist: eligible, Amazon BB ≤70%, good sales data, profit ≥£2.50 & ROI ≥50%. | Rob | chat 29 Nov |
| 2026-11-29 | Helm named (Head of AI Operations) with team-admin autonomy and routine supplier chasers (Sam, Tamas, Hitesh, Annie). | Rob | chat 29 Nov |
| 2026-11-29 | SP-API app token authorised for the US account, not UK – Seller Support case 13541359542. App DOWN for UK data until fixed. | Helm | case 29 Nov 20:07 |
| 2026-11-27 | Director's loan +£500 (total £3,000) to pay ExaClair statement £547.12 in full early (ref ZRJ01000 NOV STMT). Payment to be confirmed in Monzo. | Rob | chat 27 Nov 20:05 |
| 2026-11-27 | Opted out of all Amazon EU stores (UK only). | Rob | Seller Central 27 Nov |
| 2026-11-27 | Rule: stock blocked >3 weeks goes back for credit unless there is a firm fix date. Check eligibility before every purchase. | Rob | cash-flow analysis 27 Nov |
| 2026-11-16 | UK bank account (Monzo Business, RJM Commerce Limited) VERIFIED by Amazon. | Amazon | email 16 Nov 05:59 |
| 2026-11-26 | Ops Dashboard created and pinned: https://claude.ai/artifact/8g41eUVa7D9TtpWnoGPoBr – live issues & actions list (16 items), ticked off by Rob. | Rob | chat 26 Nov |
| 2026-11-26 | costs.csv: T1197Z £3.57, 975921C £4.30, 3500383D £3.24 added from invoice 5580278525. Only Wisdom toothbrush still blank. | Rob (invoice supplied) | invoice 5580278525 |
| 2026-11-26 | costs.csv: GPT1A4Z £3.21 added; T229Z and 4 PureBox SKUs added from invoices 5580278253/5580278282; pens confirmed (Staples 3N24371). Still blank: T1197Z (needs invoice 5580278525), 975921C, 3500383D, Wisdom. 50300E, 116114C, 50000E costs known (£1.44, £5.82, £9.20) but SKUs not confirmed. | Rob (invoices supplied) | 8 invoices uploaded 26 Nov |
| 2026-11-26 | costs.csv: 7 costs added from ExaClair invoice 5580278281 (31/16Z, 38/16Z, GP2Z, GP8SZ, 53310E, 55046E, 31/5Z). 5 still blank. | Rob (invoice supplied) | invoice 5580278281 |
| 2026-11-26 | costs.csv drafted from project records: 16 SKUs costed (incl. 12 Herbin SKUs added), 11 still need invoice figures (marked NEED COST). Draft only - Rob to check before use. | pending Rob | project docs |
| 2026-11-26 | RJM Amazon App confirmed LIVE (green banner, connected to Amazon UK seller account). SP-API app client set up. | Rob | Rob confirmed in chat 15:50 |
| 2026-11-26 | RJM Amazon App code added to `app/` (scanned: no keys; logs and data/ excluded). | Rob | zip uploaded 26 Nov |
| 2026-11-26 | Private GitHub repo `rjm-ops` created as the single source of truth; guardrails adopted; backups to Google Drive "RJM Ops Backup". | Rob | Chat 26 Nov |
| 2026-11-26 | Weekly Operating Instruction adopted: one Monday 08:00 run, each data source pulled once, dashboard + numbered action list, nothing done without approval. Designed to cut token usage. | Rob | Chat 26 Nov (artifact GXNL6Y3LCNdLGrLQbZHc6E) |
| 2026-11-21 | RJM Amazon App built on Rob's Mac Desktop ("RJM Amazon App" folder): Eligibility, Stock & inbound, Sales & orders, Fees & profit. Keys via setup_keys.command into Keychain. Shows sample data until live. | Rob | Chat 21 Nov |
| 2026-11-20 | SP-API developer registration APPROVED (17:54, all 6 roles requested). Next: create private app client, self-authorise; Rob handles credentials. Go-live status to be confirmed. | Amazon | IONOS email; project doc claude/sp_api_registration_2026-11-20.md |
| 2026-11-20 | SP-API security policy written: keys never seen or pasted by Claude. | Rob | project doc claude/sp_api_security_policy_2026-11-20.md |

## Open items
Live open items are tracked in Drive `CURRENT_STATE.md` (not here) from 1 Dec 2026.
- [closed 26 Nov] Fill costs.csv with unit costs (only Wisdom toothbrush blank).
- App log shows macOS blocked start.command from reading the Desktop folder ("Operation not permitted"): fix via System Settings → Privacy & Security → Files and Folders / Full Disk Access for Terminal, or move the app folder to ~/Applications.
