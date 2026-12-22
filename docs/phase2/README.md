# Phase 2 deliverables (plan.md, "Make the data correct")

Paste-ready text and specs. A person applies every change in Copilot Studio, Power Automate or SharePoint; nothing here has been applied.

| File | Plan step | What it is |
|---|---|---|
| `sharepoint-list-changes.md` | 2.1 | New columns (Vendor Code, Approval Level, Expected Approver, Coding Rationale, Supporting Document), Goods Receipt and Active Arrangement mapping, 17 buying entities from knowledge, full *Create item* input mapping |
| `col-instructions-v4.md` | 2.1, 2.2, 2.4 | COL instructions v4 with change log. Applies D1, D2, D3 and the single save-then-send order; D4 is a marked placeholder |
| `tool-descriptions.md` | 2.2, 2.5 | New descriptions for every COL and S2C tool, including the S2C IS/BS send tools |
| `contract-review-flow-fix.md` | 2.3 | Power Automate steps: one email per run, plus Respond to the agent (success/failure). Same fix for the requisition email flow |
| `s2c-ref-file.csv` / `s2c-ref-file.md` | 2.5 | Draft REF file (Q1–Q27 allowed answers) and the email body format recommendation |
| `d4-contract-check-options.md` | 2.4 | Options and recommendation for the open D4 conflict |

Order to apply: list columns → flow fixes → tool descriptions → instructions v4 → REF file → re-run the baseline pack (Phase 3).

## Sources
Solution export `ProcurementPathwayAssistant_1_0_0_2` (read-only): COL and S2C `gpt.default`, every COL and S2C tool definition, both flows. Knowledge: Procurement Request Form responses, Cost Centre Decision Framework, Procurement Links Reference, D365 Vendor Master (4 Nov 2026), Open PO Line Item Report (24 Nov 2026), and the approval thresholds and cost centers file (Procurement site, Published docs).

Not read: the Microsoft Form definition (the REF lists are therefore partial), the Goods Reciept choice values, the Procurement Category Taxonomy (not found in COL's knowledge list), flow run history.

## Where the plan looks wrong or incomplete
1. **D2:** the Decision Framework gives the cost centre **function**, but COR, P&D and S&M **codes** exist only in the Thresholds file. The two files also disagree (Finland 60163; the name of 50003; COR 10000 repeated per business unit).
2. **The approver needs USD, but most spend isn't in USD.** The Open PO report is 47% AUD, 21% GBP and 19% USD. D5 blocks COL's approval level as well as S2C's bands.
3. **The list has nowhere to store the approver.** Phase 2.1 says the approver comes from the Thresholds file, but there was no column for it. Added in the spec.
4. **Deleting *Email Facilities request* leaves Facilities with a flow that fails when there's no file.** Section B of the flow fix covers it.
5. **The S2C send tools can't attach files**, yet the instructions say "Attach any Q27 files".
6. **"Q numbers match the form" is false.** S2C renumbers 27 of the form's 53 questions and drops 26, including data residency and InfoSec assessment, which matter for the new IS software that D3 routes to S2C.
7. **The REF can't be built from the spreadsheet alone.** It is a response export (observed answers), not the form's option lists.
8. **D3 covers software only**, and "new vendor" was undefined. v4 defines it as "not in the D365 vendor master for the buying entity". IS hardware from a new vendor still goes to eRequest.
9. **Business unit has no source in knowledge** beyond the COR rows of the Thresholds file. A *Product* dimension exists in D365 that neither the list nor the instructions mention.
10. **Instruction length:** v4 is 7,988 characters against an 8,000 limit. Applying D4 option C needs about 200 more, so something must be cut or moved into knowledge.
11. **The Thresholds file exists in at least 8 copies** across personal OneDrive and SharePoint sites. COL's knowledge must point at one.
