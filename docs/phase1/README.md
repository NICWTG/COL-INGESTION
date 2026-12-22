# Phase 1 outputs

| Plan step | Document | Who acts |
|---|---|---|
| 1.1 Turn off six topics, 1.2 web search / code interpreter, 1.3 tool confirmations | `checklist.md` | Agent owner in Copilot Studio |
| 1.4 Fix two instruction text errors | `col-instructions-fixed.md`, `s2c-instructions-fixed.md` (linked from the checklist, step 4) | Agent owner |
| Coverage check for the turned-off topics | `topic-coverage-note.md` | Read before step 3 |

Source: the solution export `ProcurementPathwayAssistant_1_0_0_2` in OneDrive, read on 22 Dec 2026: COL and S2C `gpt.default`, the six topics, *Collect supporting document*, all seven write/send tools, the *S2C Agent (standard)* connected-agent action, *Work IQ SharePoint (Preview)*, and `customizations.xml` for flow names. System topics could not be read (extension-less `data` files).

## Issues found while doing Phase 1

Things in the plan that look wrong or incomplete. The plan itself has not been changed.

1. **The plan's step order is unsafe.** Turning off *Change a purchase order* hands PO changes to the instructions ("assemble the amendment"), and no tool can store an amendment. COL will probably call *Create item* and log a PO change as a new request. The checklist puts confirmations **before** turning topics off.
2. **A write path the plan doesn't list.** COL's *Work IQ SharePoint (Preview)* MCP tool can reach SharePoint with no confirmation. While it stays on, the Phase 3 target "zero unconfirmed writes" can't be claimed. The checklist recommends turning it off (step 2b, needs the owner's OK).
3. **Confirmation inside a connected agent is unverified.** S2C runs only under COL. Whether its confirmation card shows in COL's conversation must be tested (checklist step 2, tests S24/S30). There is a rollback if it breaks sending.
4. **Turning off web search doesn't enforce "approved sources only".** If *Use general knowledge* is on, the agents can answer from training data with no citation. That setting isn't in the plan and its state isn't in the files read.
5. **S2C instructions are at 7,992 of 8,000 characters.** The Phase 1 fix makes them 9 characters shorter. Any Phase 2 wording for S2C (REF, email format, OPENING rules) must cut text first.
6. **The two "text errors" are cosmetic.** COL's "half-sentence" is a lowercase first letter. S2C's two OPENING sections have different content, so merging them changes no behaviour. Fixing them is cheap and safe, but expect nothing from it. The real problems behind them are ambiguity in COL and a conflict between the two S2C openings, both moved to Phase 2.
7. **A contradiction in COL bigger than either text error.** YOU MUST NEVER includes "Route to eRequest and stop", while the IS pathway says to give the eRequest link "and stop". Listed as Phase 2 item 2 in `col-instructions-fixed.md`.
8. **Two tools don't have the display name the plan uses.** *Notify Contract review* and *Send requisition email with attachment* are flows with no tool display name in the export. The Tools tab shows the flow name. *Send IS Procurement Email* has a trailing space in the export.
