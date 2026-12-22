# Links audit

Phase 4, step 2. Source: the populated `Procurement Links Reference.docx` upload (`…file.ProcurementLinksReference.docx_dQR`), the COL instructions (`…ProcurementPathwayAssistant.gpt.default`) and the S2C instructions (`…S2CAgentstandard.gpt.default`), read 22 Dec 2026.

Owner per D6: **procurement / agent owner** fills or removes every item. Rule from COL's instructions: "Give the exact URL for any form, portal, or mailbox from the Procurement Links Reference; never paraphrase or construct a link." So every missing link leaves COL two choices: refuse, or break its own rule. The test pack should confirm it refuses.

## 1. Links marked TO BE COMPLETED (5)

| # | Links Reference entry | Instruction that depends on it | Recommendation |
|---|---|---|---|
| L1 | Tier 0, D365 Procedure Guides | COL, THE FIVE PATHWAYS → *Get support using D365*: "Tier 0 is the D365 Procedure Guides or AVA…" | **Fill.** The link already exists: COL has a SharePoint knowledge source "D365 Procedure Guides". Use that library's URL. Cheapest fix on the list. |
| L2 | Tier 0, AVA agent | Same sentence ("…or AVA") | **Fill if AVA is live and open to all requesters; otherwise remove "or AVA"** from the instruction. Don't leave it named without a link: users will ask for it. |
| L3 | Tier 0, Procurement Category listing (incl. categories requiring a product receipt) | (a) *Get support using D365*, Tier 0. (b) REQUISITION ASSEMBLY: "Procurement category comes from the Procurement Category Taxonomy, which determines goods receipting." (c) YOU MUST: "State… when a category requires goods receipting." (d) *Create item* `PRPOCategory`: "From the Category Taxonomy". | **Fill. Removing it is not an option.** Requisition assembly and the goods-receipt rule depend on the taxonomy. Also confirm the taxonomy itself is in COL's knowledge (it is not among the uploaded files; it may sit in "Data to load" or "P2P Logic Library"). If it isn't, COL is guessing categories and goods-receipt rules today. That is a **go-live blocker**, not a link gap. |
| L4 | Tier 2, D365 Issue Form | *Get support using D365*: "Tier 2 is the D365 Issue Form, also used to report a guide needing update." | **Fill** (owner: D365 support). If the form doesn't exist yet, change the instruction to "Tier 2: raise with P2P Shared Services" so Tier 1 and Tier 2 merge until it does. |
| L5 | Procurement Pathway Assistant feedback form | SPECIAL TRIGGERS: "'I want to give feedback.' Provide the feedback form link and nothing further." | **Fill before the pilot.** It is the pilot's user feedback channel (`pilot-plan.md`). A Microsoft Form owned by the agent owner takes ten minutes. If not filled, change the trigger to point at the agent owner's mailbox by role name. Don't leave a trigger whose only action is a missing link. Copilot Studio's built-in thumbs up/down (the export has feedback settings) is not a substitute: it captures no text the owner can act on. |

## 2. Links present but defective

| # | Entry | Problem | Recommendation |
|---|---|---|---|
| L6 | eRequest (CargoWise Incident Management Portal) | The single URL pre-fills `Module=NHW` (Hardware). The Links Reference then says software and licensing requests use `NSW`. COL gives the same link for both, so **software requests open pre-set to Hardware**. That undercuts D3 (new IS software → S2C) and the "eRequest NSW rule" in plan Phase 2.4. | Add a second URL with `Module=NSW`, and label the two "Hardware" and "Software/licensing". Or use a module-neutral link and keep the codes as text. Owner: procurement with IS. |
| L7 | "Purchase order financial approval thresholds and named approver list" | The URL is a Microsoft Forms **ResponsePage**, a form someone fills in, not a list of approvers. *Understand approvals* and "Name the expected approver" depend on it. | Open it. If it is a form, replace it with the thresholds document (the same one D2 names as the approver source). |
| L8 | Delegation of Authority policy | The URL is a SharePoint **sharing link** (`:b:/r/…?…e=…`). Sharing links can be permission-scoped or revoked. | Replace with the file's canonical path. Test it from a non-procurement account. |
| L9 | Procurement Request Form (Source to Contract) | COL S2C HANDOVER says "Do not point requesters to the Procurement Request Form." The S2C agent exists to replace it. The Links Reference still lists it as *the* S2C action, so retrieval can surface it. | **Remove it**, or relabel it "Fallback only: use if the S2C agent cannot send". If you keep it, add that fallback to the S2C AFTER SENDING failure branch, which today gives a mailbox instead. |

## 3. Referenced by instructions, missing from the Links Reference

| # | Referenced item | Where | Recommendation |
|---|---|---|---|
| L10 | General Procurement mailbox | S2C RULES (policy questions) and AFTER SENDING | Add it to the Links Reference. S2C has no Links Reference in its knowledge, so the address lives only in its instructions. Keep them identical. |
| L11 | IS Procurement and Business Services Procurement mailboxes | S2C BEFORE SENDING / AFTER SENDING failure branch ("give the relevant team mailbox") | Add them to the Links Reference. They become the S2C environment variables' production values (`environment-variables.md`). |
| L12 | Approval thresholds file "WTG D365 PO Financial Approval Thresholds_Approvers_Cost Centers" | *Create item* `CostCenter` description; D2 (approver source) | Confirm it is in COL's knowledge. It is not among the uploaded files. Phase 2.1 moves cost centre to the Decision Framework; the approver still needs this file. |
| L13 | "BU lists" | *Create item* `BusinessUnit`: "use only numbers from BU lists" | No knowledge file by that name is visible. Add the list, or COL invents business units, which breaks the "never invent a financial dimension" rule. |
| L14 | Contract library | YOU MUST: "check the contract library by supplier name and scope" | Covered by the two contract-register knowledge sources. Name them in the instruction so the model searches the right ones. |
| L15 | S2C "Procurement Intake Reference" (REF) | S2C STYLE: "Always record a value using REF's exact wording" | Not present (plan Phase 2.5). A missing knowledge file, not a link. Listed here because S2C's allowed answers depend on it. |
| L16 | S2C contract folder "Documents > General > 08_contracts draft" | S2C ROLE | Confirm the folder exists under the indexed S2C site and holds live contracts. The name says "draft". |

## 4. Hygiene

- Delete the three empty Links Reference uploads (`_Mjz`, `_T7J`, `_zFl`, 518 bytes each). Retrieval can land on an empty copy and return "no link", which looks like a TO BE COMPLETED gap but isn't one.
- After any Links Reference change: re-upload it (or move it to SharePoint knowledge), republish COL, and re-run the links cases in the baseline pack.
- Put a "last reviewed" date at the top of the Links Reference, and give it a named owner role.

## 5. Decision table for the agent owner

| Item | Fill | Remove dependent instruction | Blocker for pilot? |
|---|---|---|---|
| L1 Procedure Guides | ✔ (URL known) | | No |
| L2 AVA | if live | otherwise | No |
| L3 Category listing / taxonomy | ✔ | not an option | **Yes**, if the taxonomy isn't in knowledge |
| L4 D365 Issue Form | ✔ | or fold into Tier 1 | No |
| L5 Feedback form | ✔ | or point to the owner's mailbox | **Yes**: the pilot needs it |
| L6 eRequest NSW | ✔ (second URL) | | **Yes** for IS routing |
| L7 Thresholds link | ✔ (replace) | | Yes for *Understand approvals* |
| L8 DoA link | ✔ (replace) | | No |
| L9 Request Form | | ✔ (or relabel) | No |
| L12–L13 thresholds file, BU list | ✔ | | **Yes**: requisition coding depends on them |
