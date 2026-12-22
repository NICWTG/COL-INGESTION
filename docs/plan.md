# COL + S2C Standard: delivery plan

Five phases over about four weeks. Fix the Copilot Studio build first (option A in `copilot-studio-review.md`), measure, and only build the hybrid check service (proposal section 3a) if the pilot data justifies it.

The weakest point of any plan here is measurement: change nothing before the baseline is recorded. The baseline pack is `tests/col-s2c-baseline-test-cases.xlsx`.

Every change in Phases 1, 2 and 4 is made by a person in Copilot Studio, Power Automate or SharePoint. Claude sessions produce the paste-ready text, checklists and specs; they cannot sign in to those tools.

## Phase 0: Prepare (days 1–2)
1. **Backup:** keep the original export `.zip` untouched as the rollback.
2. **Baseline:** run `tests/col-s2c-baseline-test-cases.xlsx` in the Copilot Studio test pane. Fill R01–R15 with real past requests first. *(Pack built; run pending.)*
3. **Confirm the flow bug:** Power Automate → *Notify Contract review* → Run history. Look for failed runs or duplicate emails after a successful send, especially runs with no file.
4. **Long lead-time items, in parallel:**
   - Ask IT for a D365 service identity with read access to the vendor master and financial dimensions (needed in Phase 5).
   - Get an owner for decision D5 (USD vs AUD).

## Phase 1: Stop the harmful behaviour (days 2–3)
| Step | Where | Check |
|---|---|---|
| Turn **off** six topics (don't delete yet): Change a purchase order, Who approves this, Buy something new, New supplier or renewal, Not sure which pathway, Help with D365 | COL → Topics | "I need to change PO 12345" follows the instructions, no false "request received" |
| Turn off web browsing and the code interpreter in COL; web browsing in S2C | Each agent → Settings → Generative AI / Knowledge | A policy question cites only SharePoint sources |
| Turn on "ask the user before running" for *Create item*, *Create file*, both Facilities email tools, *Notify Contract review*, both S2C send tools | Each tool's details page | Every write or send shows a confirmation |
| Fix the two instruction text errors (COL half-sentence, S2C duplicated OPENING section) | Each agent → Instructions | Read back |

## Phase 2: Make the data correct (days 3–7)
1. **List item mapping:**
   - Add a *Vendor Code* column to the list and map it in *Create item*.
   - Map *Goods Receipt*.
   - Complete the buying-entity options.
   - Cost centre comes from the Decision Framework (function, e.g. P&D vs COR). The approver comes from the Thresholds file (D2). Update the tool description to match.
   - Keep activity code 999999 (D1). Change the COL instruction wording from "validated as an active combination" to "fixed default 999999 (no project)".
2. **One file-and-email order:** save the file → then create the item or send the email.
   - Keep the requisition email flow for Facilities and delete the separate *Email Facilities request* action.
   - Align every tool description with the instructions.
3. **Contract review flow:** move the second send inside the "has file" branch, and return success or failure to the agent.
4. **Routing rules:**
   - New IS software from a new vendor goes to S2C, ahead of the eRequest NSW rule (D3).
   - COL owns the contract check (D4); resolve the vendor-code proxy conflict first.
5. **S2C:**
   - Create the REF file and add it as knowledge.
   - Pick one email body format.
   - Write real descriptions for the IS and BS send tools.
6. **Clean up:** remove the empty Links Reference copies, the empty vendor master file and the draft "Copy of" flow.

## Phase 3: Retest and measure (week 2)
1. Re-run the baseline pack and compare.
2. Extend it to about 50 labelled real requests (new IS vendor, renewal with changed scope, vendor under another entity, mixed IS/BS).
3. Pass criteria:
   - routing ≥90%
   - zero unconfirmed writes or sends
   - zero false "received" messages
   - vendor code on every P2P item
4. Rebuild a turned-off topic only where testing shows a gap the instructions can't cover.

## Phase 4: Go-live preparation (weeks 2–3)
1. Switch recipients, list and folder from test to production. Use environment variables so this is a one-time change.
2. Fill the `TO BE COMPLETED` links (D365 support tiers, feedback), or remove the instructions that depend on them.
3. Schedule a weekly refresh of the vendor master and open PO uploads until a live lookup exists.
4. Pilot with one team for 2 weeks. Super users log every correction to a COL-drafted request.

## Phase 5: Decide on the hybrid (week 4 onward)
Build the check service only if the pilot shows vendor or coding corrections on more than about 10% of requests, or stale-data incidents.

Build order:
1. `lookup_vendor`
2. `validate_dimensions`
3. `create_request` (confirmed-only, with a duplicate check)
4. `resolve_cost_centre`
5. `notify`

Each one is tested against the Phase 3 set before it replaces its Copilot Studio equivalent.

## Decisions
| Ref | Decision | Answer | Status |
|---|---|---|---|
| D1 | Activity code 999999 deliberate? | Yes: no reliable code-to-project reference, so 999999 = no project | Resolved |
| D2 | Cost centre source | Decision Framework for the cost centre/function; Thresholds file for the approver | Resolved |
| D3 | New IS software, new vendor | Always S2C | Resolved |
| D4 | Contract check owner | COL: agreement → P2P, none → S2C. Today decided by D365 vendor code presence | **Open conflict:** vendor code ≠ agreement; strict rule may push routine repeat buys to S2C |
| D5 | USD approval levels vs AUD S2C bands | Unknown | **Open** |
| D6 | REF file and Links Reference owner | Procurement / agent owner | Resolved |
