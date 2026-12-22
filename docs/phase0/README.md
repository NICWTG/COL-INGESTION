# Phase 0 outputs

| Plan step | Document | Who acts |
|---|---|---|
| 0.3 Confirm the flow bug | `contract-flow-run-history-check.md` | Agent owner (flow owner) |
| 0.4 D365 service identity | `d365-service-identity-request.md` | Agent owner sends to IT |
| 0.4 Decision D5 | `d5-currency-decision-brief.md` | Finance / Procurement decision owner |

Steps 0.1 (backup) and 0.2 (baseline run) need no new document: keep the original `.zip`, and run `tests/col-s2c-baseline-test-cases.xlsx`.

Source: the solution export `ProcurementPathwayAssistant_1_0_0_2` in OneDrive, read on 22 Dec 2026 (flow JSON, COL and S2C `gpt.default`, the *Notify Contract review* tool, the S2C Procurement Request Form knowledge file).

## Issues found while doing Phase 0

Things in the plan or the earlier review that look wrong or incomplete. None has been changed in the plan yet.

1. **The flow bug has a second failure mode.** The review describes the no-file case (email sent, then the run fails on the skipped file step). If the model passes "N/A" or "none" instead of an empty string, the flow goes down the file branch, fails on file-not-found, and sends **nothing**. The flow also has **no "Respond to the agent" action**, so COL cannot know either way. Phase 2 step 3 ("move the second send inside the has-file branch") fixes the first mode only. See the check document, section 6.
2. **Run history may be empty.** Power Automate keeps run history for a limited period (28 days by default). An empty history is "not enough data", not "no bug". The checklist includes a controlled test for that case.
3. **D5 may be a labelling error, not a policy gap.** The S2C bands break at AUD 25,000 and 100,000, the same numbers as the USD approval limits. Confirm the DoA currency before anyone debates conversion.
4. **D5 is narrower than the plan implies.** S2C is told not to state approval levels, so its AUD bands never drive approval. The real exposure is COL stating a level for non-USD quotes with no rate source, while S2C is told never to convert. The two agents follow opposite conversion rules.
5. **Phase 0.4 asks IT for an identity for a build that may not happen** (Phase 5 is conditional on pilot data). The request says so openly. Also, the same export has *D365 PR Creator* with D365 F&O connector actions, including *Create record*. A D365 connection already exists in this environment; find out whose identity it uses before asking IT for a new one.
6. **The proposal's "write access to the request list" is not a D365 permission.** It is SharePoint and needs its own request. It is left out of the D365 request on purpose.
7. **The S2C knowledge file is a form response export with personal data.** *ProcurementRequestForm_WisetechGlobal.xlsx* (S2C knowledge) holds 52 submitted responses with names and email addresses. Most look like test data, but S2C is told *"do not reveal other users' requests"* while having them in its knowledge. Replace it with a blank form definition, or the REF file, in Phase 2 step 5. This is not in the plan today.
8. **S2C Q18 band values exist only as submitted answers.** The REF file that should list them is missing (review finding 7). The D5 brief uses the values seen in the responses; confirm them against the form definition.
