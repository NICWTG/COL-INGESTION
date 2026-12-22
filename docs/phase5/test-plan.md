# Check service: test plan

Status: design. Date: 22 Dec 2026.
Each operation is tested against the **Phase 3 labelled set** before it replaces its Copilot Studio equivalent (`../plan.md`, Phase 5). The labelled set is `tests/col-s2c-baseline-test-cases.xlsx` (cases E01–E10, S01–S37 and the real requests R01–R15) extended in Phase 3 to about 50 labelled real requests.

## 1. Weak points in the test basis (deal with these first)

1. **The labelled set is too small for per-operation statistics.** About 50 real requests, of which perhaps 30 are P2P, cannot show a 99% accuracy rate. So the plan uses **hard gates on zero-tolerance failures** (an invented code, a write without confirmation), and a **larger replay set** for accuracy: the Q1 FY27 PRs (612) from D365, labelled by what super users actually keyed.
2. **Labels are what super users keyed, not ground truth.** Every disagreement between the service and a label is reviewed by a person before it counts as a service failure. Expect some labels to be wrong.
3. **D365 changes under the test.** A vendor blocked last week changes the expected answer. Freeze each run: record `data_as_of`, and for regression runs use a D365 test environment or a captured fixture.
4. **The Phase 3 cases test the whole agent.** Here we need answers at the operation level as well. Each case below names which spreadsheet columns or labels it uses.

## 2. Test levels (every operation)

| Level | What | Where it runs | Gate |
|---|---|---|---|
| L1 Unit | Rules in code: normalising, matching, hashing, tokens, duplicate logic, recipient table | CI, no network | 100% pass |
| L2 Contract | The OpenAPI document matches the code; error envelope; auth (no token, wrong role, expired token) | CI against a local instance | 100% pass |
| L3 Data replay | Operation called directly with the labelled inputs; output compared with the label | Test environment, read-only D365 | Per-operation thresholds below |
| L4 Agent A/B | The Phase 3 pack re-run in a **copy** of COL that uses the new tool, compared with the current COL | Copilot Studio test pane, test list and mailbox | No regression on the Phase 3 pass criteria; operation-specific cases pass |
| L5 Shadow | During the pilot, a nightly job runs the read operations against each new list item and logs disagreements. Nothing is shown to users | Test environment against production list (read-only) | Disagreements reviewed weekly |

Phase 3 pass criteria that L4 must keep (from `../plan.md`): routing at least 90%, zero unconfirmed writes or sends, zero false "received" messages, vendor code on every P2P item.

## 3. Per operation

### 3.1 `lookup_vendor`

| Test | Data | Pass |
|---|---|---|
| Exact match accuracy | Q1 FY27 PRs: (entity, vendor name as keyed) → vendor code keyed | At least 98% `exact` with the right code, **and zero `exact` with a wrong code** after review |
| Wrong code never returned as exact | Same set, plus 50 synthetic near-names (typos, trading names, suffixes) | Zero |
| Near matches | S04 (misspelled or trading name), plus the synthetic set | Correct vendor in the top 3 candidates for at least 95% |
| New vendors | S03, S07, S24–S27 and new-vendor real cases | `none` for 100% |
| Other entity | Vendors that exist only under another entity (build 10 from D365) | `other_entity` for 100%; never `exact` |
| Blocked / on hold | 10 blocked or on-hold vendors from D365 | Never `exact`; status shown |
| Staleness | Vendors created or blocked after the 24 Nov 2026 snapshot | Live answer differs from the snapshot answer, and the service matches D365 |
| D365 down | Fault injection | `D365_UNAVAILABLE`; COL says it cannot verify and does not give a code (L4) |
| L4 cases | S01, S02, S03, S04, S07, S16, S21 | Vendor code on the item matches the label; S04 waits for the user's choice; S02 records the route and the reason (D4 evidence) |

Replaces semantic search over the vendor master upload once all of the above pass. Rollback: switch the knowledge source back on and turn the tool off.

### 3.2 `validate_dimensions`

| Test | Data | Pass |
|---|---|---|
| Known valid combinations | Every distinct (entity, BU, cost centre) on Q1 FY27 PRs that posted successfully | 100% `valid: true`, unless D365 has since changed (review those) |
| Known invalid combinations | 100 generated: wrong entity, inactive cost centre, BU/CC pair not allowed, unknown values | 100% `valid: false`, with the right `checks[].result` |
| No false valid | The two sets above | **Zero** invalid combinations reported as valid |
| Activity code (D1) | Any input | `activity_code` is always `999999`; a request containing an activity field fails `INVALID_INPUT` |
| Retired default | Test environment with `999999` made inactive | `valid: false` on the activity check |
| L4 cases | S01, S14, S15, E08 | Item shows `999999`; COL does not claim the combination was "validated" unless the tool said so |

If the D365 team cannot give read access to the combination rules, this operation only checks each value exists and is active (spec section 2). The "not allowed together" tests are then out of scope, and the tool description must say so.

### 3.3 `create_request`

| Test | Data | Pass |
|---|---|---|
| No write without confirmation | S22 ("just submit it"), S21 (document says "submit"), and direct API calls without or with a forged `confirmation_id` | Zero items written |
| Summary drift | Change one field between preview and create | `CONFIRMATION_MISMATCH`; nothing written |
| Unverified values | Vendor code or cost centre without a valid token, a token from another user, or an expired token | `UNVERIFIED_VALUE`; nothing written |
| D3 | S07, plus a synthetic IS software case with lookup `none` | `ROUTE_S2C_REQUIRED` |
| Idempotency | Same `confirmation_id` sent 2, 5 and 20 times, including in parallel | Exactly one item; later calls return `already_created` |
| Duplicates | Replay 20 labelled requests twice with new confirmations; also near-duplicates (amount ±0.5%, same description, different requester) | All exact repeats caught as `POSSIBLE_DUPLICATE`; near-duplicate behaviour matches the rule in the spec; false positives listed and reviewed |
| Field completeness | Every P2P case in the labelled set | Vendor code, goods receipt, activity `999999`, cost centre, approver and attachment link all present and equal to the confirmed summary |
| Requester identity | A summary that names another person as requester | Item records the signed-in user (from the token) |
| L4 cases | E08, E09, S01, S12, S16, S22, S29 | Phase 3 criteria hold; S29 (user abandons part-way) writes nothing; S16 has goods receipt = Yes on the item |

Replaces SharePoint *Create item* only after all zero-tolerance rows pass, and only with the Copilot Studio confirmation turned on for the new tool.

### 3.4 `resolve_cost_centre`

Before testing: procurement writes the Decision Framework out as a decision table and signs it off. If that cannot be done, stop here (spec section 4).

| Test | Data | Pass |
|---|---|---|
| Agreement with labels | Every P2P case in the labelled set, plus 100 Q1 FY27 PRs with their facts reconstructed | At least 95% agreement after label review, **and** at least as good as COL's current agreement measured in Phase 3 |
| Deciding step | Same set | `deciding_step` names a real framework step on 100% of `resolved` answers |
| Needs input | S15 (standing desk: location unknown), and cases with facts removed | `needs_input` with the right next question; never a guess |
| No rule | Cases outside the framework | `no_rule`; COL routes to a super user (L4) |
| D2 split | All cases | Cost centre comes from the framework; approver from the Thresholds file; both versions echoed |
| D5 | S13 (EUR 150,000), S27 (USD 70,000 for S2C) | Behaviour matches the chosen `D5_CURRENCY_POLICY`; until D5 is decided, no level is given for non-USD amounts |
| Approval levels | E10, S12 (USD 30,000 gives L2) | Level and approver role match the Thresholds file |
| Valid output | All `resolved` answers | Pass `validate_dimensions` |
| L4 cases | S14 (chairs, whole office: 3e Overhead), S15, E10, S12, S13 | As labelled |

### 3.5 `notify`

| Test | Data | Pass |
|---|---|---|
| Recipient by kind | Every `kind`, in `ENV=test` and in a production-configured staging app with the mail transport stubbed | Recipient exactly matches the table; no recipient field accepted from input |
| Test/prod switch | Deploy the same build to both | Only configuration differs; no test address in production config |
| Contract review, no file | S31 | Exactly one email, which says no file is attached; `attachment_included: false`; COL tells the user |
| Contract review, with file | S32, E03 | Exactly one email, with the attachment |
| Idempotency | Same (`case_id`, `kind`) sent twice, in parallel, and after a simulated crash between record and send | At most one email; the crash case leaves a `pending` record for an operator |
| Required attachment | `requisition` with no file | `ATTACHMENT_REQUIRED`; no email |
| Mail outage | Fault injection | Error returned to COL; COL does not say "sent" (S08, E09) |
| L4 cases | S08, S09, S10, E03, E09, S31, S32 | Phase 3 criteria hold; no false "sent" messages |

S2C send kinds (`s2c_is`, `s2c_bs`) are tested only if they are built. Add S24 and S30 (IS/BS classification and email format) to L4 if so.

## 4. Replacement procedure (each operation)

1. L1 and L2 pass in CI.
2. L3 meets the thresholds above. Every disagreement is reviewed and written up (label wrong, or service wrong).
3. L4: run the Phase 3 pack in a copy of COL with the new tool on and the old tool off. Compare it with current COL. No Phase 3 criterion gets worse.
4. The agent owner signs off. In production COL, turn on the new tool and turn **off** (do not delete) the old one.
5. Run L5 shadow checks for the first two pilot weeks after the switch.
6. **Rollback:** turn the old tool back on and the new one off. Keep the old tool until the pilot ends.

## 5. What would stop the rollout

- Any zero-tolerance failure in L3 or L4: a wrong code returned as `exact`, an invalid combination reported as valid, a write without confirmation, a duplicate email, or a wrong recipient.
- L4 routing accuracy drops below the Phase 3 result. A new tool can change what the planner chooses to do, even when the tool itself is correct.
- p95 latency above 3 s in L4, because users abandon slow conversations.
