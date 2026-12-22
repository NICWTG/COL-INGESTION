# Pilot plan: one team, two weeks

Phase 4, step 4. Super users log every correction to a COL-drafted request. The correction rate feeds the Phase 5 decision: build the check service if vendor or coding corrections exceed about 10% of requests, or if stale-data incidents occur.

Log: `tests/pilot-correction-log.xlsx`.

## Weakest point first: two weeks may not answer the question

The decision is "above or below about 10%". The 95% margin on a measured rate near 10% is roughly:

| COL-drafted requests reviewed | Margin (±) | Can it separate 5% from 15%? |
|---|---|---|
| 20 | 13 pts | No |
| 40 | 9 pts | Barely |
| 60 | 8 pts | Mostly |
| 100 | 6 pts | Yes |

A team that raises 15 P2P requests in two weeks produces a number, not an answer. **Choose the pilot team by volume:** at least ~40 P2P requisitions expected in the window, from past PO Create Request list counts. If no single team reaches that, extend to four weeks or add a second team with the same super users. Don't widen the audience beyond what the super users can review daily. The log's Summary sheet shows the margin, so the decision meeting can see whether the data settles it.

Second weak point: the log only measures what super users **correct**. A wrong value they don't notice counts as correct. Mitigation: in week 2, the agent owner re-checks a random 10 reviewed requests against D365, and logs anything missed as a correction with Notes "found in audit".

## Entry criteria (all required before day 1)

| # | Criterion | Evidence |
|---|---|---|
| E1 | Phase 3 pass criteria met: routing ≥90%, zero unconfirmed writes/sends, zero false "received", vendor code on every P2P item | Phase 3 results recorded against the baseline pack |
| E2 | Six placeholder topics off; web browsing and code interpreter off (COL), web browsing off (S2C); Work IQ SharePoint MCP off | Screenshot of each setting |
| E3 | Environment variables in place, values switched to production, smoke test passed | `test-to-production-inventory.md` §6 checklist signed off |
| E4 | Prod list schema matches *Create item* mapping, incl. `VendorCode` | Column comparison |
| E5 | Pilot users can write to the prod list and folder; first-run connection consent tested with a non-owner account | One end-to-end run by a pilot user |
| E6 | D365 PR Creator trigger checked: it doesn't create PRs from unreviewed COL items (inventory O1) | Agent owner confirmation |
| E7 | Links blockers closed: L3 taxonomy, L5 feedback form, L6 eRequest NSW, L12–L13 thresholds file and BU list | `links-audit.md` §5 |
| E8 | Vendor master/open PO refresh running, snapshot ≤7 days old | Snapshot date in the knowledge file |
| E9 | Contract review flow fixed (no duplicate send) and returns success/failure | One run with and one without a file |
| E10 | Agent availability restricted to the pilot team (see below) | Teams app policy or security group set |
| E11 | Mailbox owners (Facilities, P2P Shared Services, IS and Business Services Procurement) told the dates and what an AI-drafted email looks like | Email sent |

**Audience restriction (E10):** COL is published to Teams and Microsoft 365 Copilot. "One team" holds only if access is restricted: a Teams app permission/availability policy limited to the pilot group, or Copilot Studio authentication limited to a security group. Without it, anyone who finds the agent is in the pilot, and the denominator is wrong.

## Roles

| Role | Responsibility |
|---|---|
| Agent owner | Runs the pilot, daily log check, fixes, weekly snapshot check, week-2 audit |
| Super users (2–3, P2P Shared Services) | Review every COL-drafted item before creating the PR; log every case and correction the same day |
| Procurement owner (D6) | Owns links and REF content; decides on D4/D5 questions the pilot raises |
| Pilot team lead | Briefs the team; collects feedback; single point for complaints |
| IT / D365 | D365 service identity; access issues |

## Daily process

1. Requester uses COL in Teams as normal.
2. COL writes the item (marked "Drafted by AI - for review") or sends the email, after confirmation.
3. Super user, before creating anything in D365:
   - adds one **Cases** row for the request, whether or not anything changes;
   - compares every field with the supporting document and D365;
   - adds one **Corrections** row per field changed: case ID, date, route, field corrected, original value, corrected value, error type, stale data Y/N.
4. Super user creates the PR in D365 from the **corrected** values, never from the AI draft unread.
5. Agent owner, end of day: Corrections → *Case on Cases sheet* shows no MISSING; scan Notes for patterns; triage any stop-criteria event.

Case ID = the SharePoint list item ID (P2P) or a short reference for email routes (e.g. `FAC-<date>-<n>`, `S2C-<date>-<n>`). Emails sent to Facilities, contract review and S2C mailboxes are cases too: the receiving mailbox owner (or the super user, by agreement) logs them with route set accordingly.

Week 1: 15-minute stand-up daily (agent owner, super users). Week 2: twice.

## Changes during the pilot

Freeze instructions and tools except for stop-criteria fixes. Every change made mid-pilot gets a dated row in the Notes column of the first case after it, and a line in the decision memo. A rate measured across two configurations needs to say so.

## Stop criteria (pause the agent the same day)

- Any write or send without a user confirmation.
- Any email to a wrong or personal mailbox, or any item or file in the test list/folder after the switch.
- Any false "request received" message.
- Any duplicate email from one confirmation.
- Any disclosure of another user's request or of supplier pricing.
- D365 PR created from an AI draft without super user review.
- Vendor/coding correction rate above 30% after the first 15 cases. The design is not ready, and continuing only produces rework.

Pause = remove the pilot group from the agent's availability (or turn off the Teams channel), and fix and retest against the baseline pack before resuming.

## Measures

| Measure | Source | Target |
|---|---|---|
| Vendor/coding correction rate (requests) | Log Summary | Decision input: ≤10% → no Phase 5 build; >10% → build |
| Stale-data incidents | Log Summary | 0; any → Phase 5 trigger |
| Correction rate by error type | Log Summary | Shows which tool to build first |
| Routing corrections | Log (error type *Routing*) | ≤10% (Phase 3 target was ≥90% routing) |
| Unconfirmed writes/sends, false "received", duplicate emails | Stop log | 0 |
| Requests started vs completed in COL | Copilot Studio analytics | Abandonment trend; no target in week 1 |
| User feedback | Feedback form (L5) | Qualitative |

Approval-level corrections are logged but **excluded from the Phase 5 trigger** while D5 (USD vs AUD) is open, because they may reflect the rule, not the agent. The workbook already does this (Lists sheet, column D).

## Exit and decision (day 10)

1. Agent owner freezes the log and runs the week-2 audit.
2. Decision memo, one page: requests reviewed, vendor/coding rate with its margin, stale-data incidents, rate by error type, stop events, changes made mid-pilot.
3. Decision, made by the agent owner and procurement owner:
   - **≤10% and margin doesn't cross 10%, no stale incidents:** widen to the next team; keep logging for one more cycle.
   - **>10%, or stale incidents:** Phase 5, build order set by the error-type ranking (not fixed at vendor → dimensions if coding errors dominate).
   - **Margin crosses 10%:** extend the pilot; don't decide.

## Go-live risks the plan does not cover

These are risks `plan.md` doesn't address. Each needs an owner before day 1.

1. **Single environment.** If test and prod share one Power Platform environment, the variable switch moves the test pane to production too. Testing after go-live then sends real emails. (`environment-variables.md`)
2. **Invoker identity.** Every tool and both flows run as the requester. Requesters need write access to the prod list and folder, will see consent prompts, and emails go from their own mailbox. The owner's tests never exercised this. (inventory C1)
3. **Prod list schema mismatch.** *Create item* is bound to the test list's internal column names (including the misspelt `GoodsReciept`). A mismatch fails the write or drops fields silently. (inventory S2a)
4. **D365 PR Creator coupling.** An out-of-scope agent in the same solution has a "When an item is created" trigger whose list can't be verified here. It could act on unreviewed AI drafts in prod. (inventory O1)
5. **Misleading test evidence.** *Email Facilities request* tells the user the email went to the Facilities mailbox while it went to the owner. Baseline results that trust COL's confirmation message didn't verify delivery. (inventory R3a)
6. **S2C attachments dropped.** S2C instructions say "Attach any Q27 files" but neither send tool has an attachments input. Business cases and quotes are lost silently in production.
7. **Snapshot already stale.** The open PO report is 4 weeks old today, and vendor presence decides routing (D4). Stale data shows up as routing errors, not just coding errors. (`vendor-master-refresh.md`)
8. **Sensitive data in knowledge.** The vendor master and open PO report are open to every Teams user of COL; COL has no rule against revealing pricing (S2C does).
9. **Approval levels unresolved (D5).** COL states approval levels in USD while S2C bands are AUD. Expect approval corrections that measure the rule, not the agent.
10. **Contract routing unresolved (D4).** "Vendor code exists ⇒ agreement exists" may send routine repeat buys to S2C or skip contract review. The pilot will argue about routing until D4 is settled. Settle it before day 1, or log D4-driven routing as its own error type.
11. **Taxonomy, thresholds and BU list may not be in knowledge.** If they're missing, category, goods receipt, approver and BU are guesses. (`links-audit.md` L3, L12, L13)
12. **No test-traffic label.** Without the `[TEST]` subject prefix, mailbox owners can't tell smoke-test emails from real ones and may action them.
13. **Rollback trap.** Re-importing the original unmanaged `.zip` over a fixed solution brings back the test destinations and the Phase 1 problems. Keep a managed export of each pilot-ready version.
14. **Mailbox owners not consulted.** P2P Shared Services gets contract-review emails, and Facilities and the procurement mailboxes get AI-drafted requests, in formats they haven't agreed. Agree the format and a reply path before day 1.
