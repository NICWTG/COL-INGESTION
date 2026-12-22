# Phase 5 go/no-go: decision criteria

Status: design. Date: 22 Dec 2026. Builds on `../plan.md` (Phase 4 pilot, Phase 5 trigger) and `../claude-architecture-proposal.md` section 3a.

The plan says: build the check service only if the pilot shows **vendor or coding corrections on more than about 10% of requests, or stale-data incidents**. As written, that rule cannot be applied. It has no denominator, does not say which corrections count, and the planned pilot is too small for 10% to mean anything. This document fixes those three gaps.

## 1. The weakest part of the trigger

**Sample size.** D365 had 612 PRs in Q1 FY27: about 47 a week across the whole organisation. A two-week pilot with one team will produce perhaps 10 to 30 COL-drafted P2P requests. At that size, an observed 10% is consistent with anything from about 3% to 30% (table in section 4). A go/no-go call made on that data is a coin toss dressed up as a metric.

Two smaller weaknesses:
- **Not every correction is one the service would prevent.** If a requester gives the wrong supplier, or the Decision Framework itself is ambiguous, a live lookup does not help. Counting those corrections inflates the case for building.
- **"Stale-data incidents" is open-ended.** One incident can usually be fixed by refreshing the snapshot more often, which costs far less than a service.

## 2. What the super users must log (Phase 4 correction log)

One row per COL-drafted request, **including requests that needed no correction**. Without the zero rows there is no denominator.

| Column | Values | Notes |
|---|---|---|
| `case_ref` | list item ID or email subject | no personal names |
| `date` | ISO date | |
| `pathway` | P2P, S2C, eRequest, Facilities, Workspace Ops, PO amendment, other | from what COL did |
| `p2p_item_written` | Y/N | Y if a PO Create Request list item was created |
| `fields_corrected` | none, or a list from: vendor, vendor_code, entity, cost_centre, business_unit, activity, approver_level, goods_receipt, category, other | one row can list several |
| `root_cause` | per corrected field, one of the codes in section 3 | the super user picks; the agent owner reviews weekly |
| `stale_data_incident` | Y/N | Y only under the definition in section 3 |
| `minutes_to_fix` | integer | used for the cost side of the decision |
| `reached_d365` | Y/N | Y if the wrong value got into a draft PR or PO before it was caught |

## 3. Metric definitions

**Denominator `N`:** COL-drafted P2P requests in the pilot (`p2p_item_written = Y`). S2C, eRequest and mailbox routes are excluded because none of the five operations except `notify` changes their outcome, and `notify` is not what the trigger measures.

**Root-cause codes:**

| Code | Meaning | Would the service prevent it? |
|---|---|---|
| `STALE` | The value was right in the snapshot but wrong in live D365 (vendor blocked, added, renamed, or moved entity since the upload) | Yes: `lookup_vendor` |
| `INVENTED` | COL gave a vendor code or dimension that does not exist in D365 at all | Yes: `lookup_vendor`, `validate_dimensions` |
| `WRONG_MATCH` | The data was correct, but COL picked the wrong vendor among several, or the wrong entity's vendor | Mostly: `lookup_vendor` returns candidates and refuses to guess |
| `INVALID_COMBO` | Cost centre and business unit are not a valid combination in D365 | Yes: `validate_dimensions` |
| `CC_RULE` | Cost centre valid in D365, but the wrong one under the Decision Framework | Partly: `resolve_cost_centre`, if the framework can be written as rules |
| `MAPPING` | Value collected in chat but lost or mis-mapped on the list item (for example goods receipt) | **No.** This is a Phase 2 fix in Copilot Studio |
| `USER` | The requester gave wrong information | No |
| `RULE_GAP` | The rules themselves are unclear (D4 or D5, a framework gap) | No. Fix the rule |

**Primary metric: addressable correction rate**

`R = (requests with at least one correction coded STALE, INVENTED, WRONG_MATCH, INVALID_COMBO or CC_RULE) / N`

Count each request once, however many fields were corrected.

**Secondary metrics** (reported but not used for the decision on their own):
- `R_all`: the same calculation over every root-cause code. The gap between `R_all` and `R` shows how much of the problem the service would *not* fix.
- `R_escaped`: requests where an addressable error got into D365 (`reached_d365 = Y`). This is the harm measure.
- Correction minutes per 100 requests. This is the cost side.

**Stale-data incident:** a request where a `STALE` error got into D365 (`reached_d365 = Y`), **or** caused a PO or payment to be blocked. A stale value caught by a super user before keying counts toward `R`, not as an incident.

## 4. Minimum sample size

Wilson 95% intervals for an observed 10%:

| N (P2P requests) | Observed | 95% interval |
|---|---|---|
| 20 | 2 | 2.8% to 30.1% |
| 30 | 3 | 3.5% to 25.6% |
| 50 | 5 | 4.3% to 21.4% |
| **100** | **10** | **5.5% to 17.4%** |
| 150 | 15 | 6.2% to 15.8% |
| 200 | 20 | 6.6% to 14.9% |

**Minimum N = 100 COL-drafted P2P requests.** That is the smallest round number at which an observed 10% rules out "about 5% or less". Below 100, do not decide on `R` alone.

Getting to 100 needs one of the following:
- **widen the pilot** to more teams, or run it for longer (at about 47 PRs a week organisation-wide, plan for roughly 3 to 4 weeks of most traffic), or
- **add an offline backtest** that needs no users (section 6). This answers the stale-data half of the question now, without waiting for the pilot.

## 5. Decision rule

Evaluate at N ≥ 100. Thresholds at N = 100 are shown; for other N use the Wilson bounds directly.

| Result | Condition | Decision |
|---|---|---|
| **GO** | Lower 95% bound of `R` > 5% (at N = 100: 10 or more addressable requests), **and** at least half of them are `STALE`, `INVENTED`, `WRONG_MATCH` or `INVALID_COMBO` | Build `lookup_vendor` and `validate_dimensions` first. Re-decide on the rest separately (section 7) |
| **GO (incident)** | Two or more stale-data incidents in the pilot, **or** one with a financial consequence (a payment to a blocked vendor, or a PO raised against the wrong entity), **and** the backtest shows the snapshot is materially stale (section 6) | Build `lookup_vendor` only |
| **NO-GO** | Upper 95% bound of `R` < 10% (at N = 100: 4 or fewer) and no incidents | Do not build. Close Phase 5 |
| **INCONCLUSIVE** | Anything else (at N = 100: 5 to 9) | Do not build yet. Apply the cheaper fixes in section 7, then run another 100 requests |

A single incident that traces to snapshot age is **not** a GO on its own. First move from a weekly to a daily refresh (Phase 4 step 3), then re-measure.

## 6. Offline backtest (start now, no users needed)

These answer most of the stale-data question before the pilot ends:

1. **Snapshot drift.** Compare the vendor master upload (snapshot 24 Nov 2026) with a live D365 export. Count vendors added, blocked or on hold, and renamed since then, as a share of vendors actually used on PRs in the same period. If fewer than 1% of PR vendors changed within a refresh interval, staleness is not the problem, whatever the pilot says.
2. **Historical PR replay.** Take the Q1 FY27 PRs (612). For each, check whether the vendor code, entity and cost centre/BU combination are valid against today's D365. This gives an upper bound for `INVENTED` and `INVALID_COMBO` in human-keyed PRs, which is the baseline COL has to beat anyway.

Both need the read-only D365 service identity that Phase 0 asked IT for. They can run as a one-off script or export. Nothing is built.

## 7. Results that argue for more Copilot Studio work instead

| Pattern in the log | Meaning | Do this instead |
|---|---|---|
| Most corrections are `MAPPING` | The Phase 2 list mapping is incomplete | Fix the *Create item* mapping. Re-run Phase 3 |
| Most are `USER` | COL is not asking for or confirming the value | Change the instructions: read back the vendor and entity before the summary |
| Most are `RULE_GAP` | D4 or D5, or the Decision Framework, is ambiguous | Resolve the decision. A service would only encode the ambiguity |
| Most are `CC_RULE`, with `INVALID_COMBO` near zero | The framework cannot be followed reliably as prose | Test the framework as a decision table in a Power Fx topic or a flow first. Build `resolve_cost_centre` only if it cannot be expressed there |
| `STALE` dominates, but the backtest shows a short refresh fixes it | The problem is snapshot cadence, not the lack of a live lookup | Daily automated refresh of the vendor master upload |
| `INVENTED` or `WRONG_MATCH` dominate | The model guesses from semantic search over a spreadsheet | This is the strongest case for `lookup_vendor`. First check the Power Platform-native option (`hosting-options.md`, option 0) |

## 8. The case against building, stated plainly

- **Most findings in the export review were configuration.** Phases 1 and 2 fix the placeholder topics, the mapping, the confirmations and the flow bug. If the pilot runs on a fixed build, the remaining error rate may simply be low.
- **`create_request` and `notify` duplicate Phase 1–2 fixes.** Copilot Studio's tool confirmation and the corrected contract review flow already cover most of what these two operations add. Their extra value is a duplicate check and code-chosen recipients, which matter only at volume.
- **A service adds a permanent owner.** It needs hosting, secrets, patching, monitoring and someone on call. The procurement team does not own any of that today.
- **A cheaper middle path exists.** A nightly **post-write audit** that reads new list items and flags any invalid vendor code or dimension combination before super users key the PR. It needs the same D365 read access, touches no conversation, and reports to super users. If it catches errors reliably, the live service may not be worth its cost.
- **The labels may be wrong.** The "correct" value is what a super user keyed. Some corrections will be super users disagreeing with each other. Review a sample of 20 corrections before trusting `R`.

## 9. Who decides

The agent owner presents `R`, its interval, the root-cause mix, the incidents, the backtest results and the correction minutes. Procurement and IT decide. Record the decision in the Decisions table in `../plan.md` as D7.
