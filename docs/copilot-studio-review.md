# Copilot Studio review: COL and S2C Standard

Status: review of solution export `ProcurementPathwayAssistant_1_0_0_2` (version 1.0.0.2, unmanaged). Date: 22 Dec 2026.
Scope: **COL (Procurement Pathway Assistant)** and **S2C Agent (standard)** only. The export also contains D365 PR Creator, a second S2C agent and a P2P shared services email assistant; those are out of scope here.

## 1. Method

- Read from the exported solution in OneDrive: agent instructions (`gpt.default`), every custom topic, every tool/action definition, the connected-agent definition, the global variable, the three Power Automate flows, and the agent configuration files.
- The component `data` files had no extension and could not be read by the Microsoft 365 connector. 22 of them (COL and S2C Standard only) were renamed to `data.txt` in the OneDrive export copy. The original `.zip` is unchanged and remains the one to re-import.
- Not reviewed: knowledge file contents (vendor master, open PO report), run history, environment security roles.

## 2. Headline

**Both agents already run on Claude** (`modelNameHint: Opus48`, i.e. Claude Opus 4.8). The issues below come from the topics, the tool configuration, and contradictions between instructions and tools, not from the model. Moving to Claude does not by itself fix them.

## 3. What is deployed

| | COL | S2C Standard |
|---|---|---|
| Orchestration | Generative (the model picks topics and tools). Web browsing **on**, code interpreter **on** | Generative. Web browsing **on** |
| Instructions | Match `COL_instructions_v3.txt`, plus "Do not interrupt the S2C agent" and a truncated rule under YOU MUST NEVER: "…repeat or duplicate S2C agent questions" | Match `S2C_instructions_v2.txt`, but the OPENING section appears twice |
| Topics (custom) | Buy something new, Change a purchase order, Collect supporting document, Help with D365, New supplier or renewal, Not sure which pathway, Who approves this | Conversation start, Documents (knowledge) |
| Tools | SharePoint *Create item* (PO Create Request list), SharePoint *Create file*, *Email Facilities request* (Outlook), *Send requisition email with attachment* (flow), *Notify Contract review* (flow), *S2C Agent (standard)* (connected agent), Work IQ SharePoint MCP (preview) | *Send IS Procurement Email*, *Send BS Procurement Email* (Outlook) |
| Recipients | Fixed in tool configuration, currently the owner's own address (test mode) | Fixed in tool configuration, currently the owner's own address (test mode) |
| Data destination | **Test** list ("PO Create Req Pathway Agent test") and **test** folder (`/Procurement Forms/PO Create Request/Pathway Agent attachment test`) | Email only |
| Knowledge | 7 SharePoint sources (contract register matched/not matched, D365 procedure guides, quick reference cards, data to load, P2P logic library, Procurement) and uploaded files: Cost Centre Decision Framework, Procurement Links Reference (4 copies, 3 empty), D365 Vendor Master, Master Vendor Data (empty), Open PO Line Item Report (snapshot 24 Nov 2026) | SharePoint `sites/Procurement/Shared Documents`, Procurement Request Form spreadsheet. **No REF ("Procurement Intake Reference") file** |
| Hand-off | Connected agent receives the **full conversation history** | n/a |
| Channels | Teams, Microsoft 365 Copilot | Connected agent only |
| Evaluation | 10 test questions in the solution (pathway, renewal, PO change, approvals, D365 help) | none |

## 4. Findings

Severity: **High** = wrong outcome for a user or data, **Medium** = unreliable behaviour, **Low** = hygiene.

### High

1. **Placeholder topics override the instructions.** In generative orchestration a selected topic runs its own fixed steps instead of the instructions.
   - *Change a purchase order*: collects the PO number and change, then replies "Your request… has been received. We will process your request and notify you." **Nothing is sent or saved.**
   - *Who approves this*: asks the user who the approver and threshold are, then repeats their answer back. The instructions say COL should state the approval level.
   - *Buy something new*: retail trigger phrases ("new arrivals", "shop latest items"); asks for item and quantity, then sends an empty message, bypassing requisition assembly.
   - *New supplier or renewal*: asks "new supplier or renewal?" and stops; it never invokes S2C.
   - *Not sure which pathway*: education trigger phrases ("which program is right for me", "pick a course of study"); generic reply.
   - *Help with D365*: generic question; none of the Tier 0/1/2 routing or links.
2. **The list item does not store what the instructions collect.**
   - No D365 vendor code field; *Supplier Name* is free text.
   - *Activity Code* fixed at `999999`, contradicting "validated as an active combination".
   - *Cost Center* told to come from the Approval Thresholds file, not the Cost Centre Decision Framework the instructions mandate.
   - *Goods Receipt* exists on the list but is not mapped, so the receipt answer is lost.
   - *Buying Entity* offers only 100A, 111A, 115A.
3. **Likely bug in *Notify Contract review*.** With an empty file name, the flow sends the email without an attachment, then runs a second send step that references the skipped file-fetch step. The run probably fails after the first email has gone, which risks a retry and duplicate emails. The instructions use exactly this path ("If no copy is available, send the notification without a file name"). Check the flow run history to confirm.

### Medium

4. **Conflicting order of operations across tools.**
   - Instructions: save to SharePoint, then send the email.
   - *Email Facilities request*: send **before** the file is shared to SharePoint.
   - *Create file*: save **after** creating the list item or sending the email.
   - *Send requisition email with attachment* (flow): reads the file **from** SharePoint, so it must already be saved.
   - Two Facilities email tools compete for the same job.
5. **No tool asks for confirmation.** "Present a complete summary and obtain explicit confirmation before writing anything" exists only in the prompt.
6. **The approved-sources rule isn't enforced.** Web browsing is on in both agents; vendor master and open PO data are static uploads, not live D365 lookups.
7. **S2C answer wording is uncontrolled.** The REF file the instructions depend on is not present.
8. **S2C email format conflicts.** Instructions: "HTML only… one table per summary group". Both tools: plain lines "Q#. Question: Answer". Tool descriptions are the default "This operation sends an email message.", so they give the model no guidance on when to use each.

### Low

9. Duplicates: 4 Links Reference uploads (3 empty), 2 vendor master files (1 empty), a draft "Copy of – Send requisition email" flow.
10. Truncated rule in COL instructions; duplicated OPENING section in S2C instructions.
11. Work IQ SharePoint MCP is a preview connector, available to the planner with no description of when to use it.
12. No environment variables: site, list and folder are hard-coded, so moving from test to production means editing every tool.

## 5. Go-live blockers

Before production, regardless of platform:
- Switch every recipient from the test address to the real mailboxes.
- Point *Create item* and *Create file* at the production list and folder.
- Resolve findings 1–5.

## 6. Recommended fixes in Copilot Studio (option A)

| # | Fix | Addresses |
|---|---|---|
| 1 | Delete the six placeholder topics, or rebuild each as a real flow (for example, *Change a purchase order* routes to the IS amendment mailbox, Facilities/Workspace mailboxes, or amendment assembly) | 1 |
| 2 | Add *Vendor Code* and *Goods Receipt* to the list and map them; keep activity code 999999 but describe it as a fixed default, not a validated combination; cost centre from the Decision Framework, approver from the Thresholds file (see `plan.md` D1, D2) | 2 |
| 3 | Fix the contract review flow so the second send only runs on the "has file" branch; add failure handling that returns a result to the agent | 3 |
| 4 | Keep one Facilities email path and one file-handling order: save file → create item or email; align every tool description with the instructions | 4 |
| 5 | Turn on "ask for confirmation" for *Create item* and every send tool | 5 |
| 6 | Turn off web browsing and the code interpreter; schedule a refresh of the vendor master and open PO uploads, or replace them with a live lookup (option B) | 6 |
| 7 | Add the REF file to S2C; choose one email body format; write real descriptions for both send tools | 7, 8 |
| 8 | Remove duplicate knowledge files and the draft flow; fix the two instruction text errors; add environment variables for site, list, folder and recipients | 9–12 |

Then run the 10 built-in evaluation questions plus a labelled set of real requests and record the results as the baseline.

## 7. Where a Claude build adds value

Since the model is already Claude, see `claude-architecture-proposal.md` section 3a for the hybrid option (Copilot Studio front end, Claude-built check service behind it) and when a full custom build is justified.
