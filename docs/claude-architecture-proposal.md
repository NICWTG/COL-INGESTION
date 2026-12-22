# COL on Claude: architecture proposal

Status: draft for discussion. Date: 22 Dec 2026. Updated after the solution export review (see `copilot-studio-review.md`).

> **Update:** the deployed agents were reviewed from a solution export. Two things change the recommendation:
> 1. COL and S2C Standard **already run on Claude** (Opus 4.8) inside Copilot Studio. Most defects are configuration (placeholder topics, list mapping, tool order, missing confirmations), not the model.
> 2. The COL → S2C hand-off passes the **full conversation history**, so weak point 1 below is less severe than first assumed.
>
> Recommended order is now: **A.** fix in Copilot Studio → **B.** hybrid (section 3a) → **C.** full custom build (sections 2–6) only if A and B miss the targets on the test set.

## 0. What this is based on

The Copilot Studio portal could not be opened from this session. Claude in Chrome was not connected, and the fallback headless browser hit the Microsoft sign-in page. This proposal is therefore based on the agent definitions in your OneDrive and SharePoint, **not on the deployed agents**:

| Source | What it gave |
|---|---|
| `Documents/COL_instructions_v3.txt` (11 Nov 2026) | COL system prompt: five pathways, requisition assembly, S2C handover, cost centre, approval levels |
| `Documents/S2C_instructions_v2.txt` (15 Nov 2026) | S2C Standard system prompt: replaces the 27-question Procurement Request Form |
| `COL Procurement Agent Workflow.pptx` | Target design: "one front door, two specialists" (COL → D365 PR Creator / S2C) |
| `Procurement Links Reference.docx` | The URLs and mailboxes the agents are allowed to give out |
| Cost Centre Decision Framework, Procurement Category Taxonomy | Knowledge files COL relies on |

What could not be seen: Copilot Studio topics, Power Automate flows (the SharePoint save, the email send, the PO Create Request list write), connector configuration, the "Procurement Intake Reference" (REF) knowledge file, and whether the deployed instructions match these text files. **Check these before relying on this design.**

## 1. Weak points in the current design (worth fixing whatever the platform)

1. **The COL → S2C handover is a seam.** S2C already contains a patch for it: *"If called by COL: treat its details as given, confirm in one line…"*. *(Export review: the connected agent receives the full conversation history, which reduces the risk. Whether the uploaded supporting document reaches S2C is unverified.)*
2. **Controls are written as prose, not enforced.** "Never invent a vendor code", "never construct a link", "confirm before writing" and "choose recipient by Q6 only" are all instructions that a model *usually* follows. In a finance process they should be enforced in code.
3. **Contract checking is done twice.** COL must check the contract library and send a contract review notification. S2C must *also* check `08_Contracts`. Nothing says who owns this when both run.
4. **Two currencies with no rule linking them.** COL approval levels are in USD. S2C Q18 value bands are in AUD. Neither says how to reconcile them.
5. **Dead links.** Five Links Reference entries are `TO BE COMPLETED`: D365 Procedure Guides, AVA, Category listing, D365 Issue Form, and the feedback form. COL is told to give "the exact URL" for the D365 support pathway and the feedback trigger, so both dead-end today.
6. **The boundary between IS buying and IS sourcing is undefined.** COL sends Information Services purchases to eRequest and stops. The deck says IS *sourcing* goes to S2C. Take "new software from a vendor we have never used": which route? A classifier will flip-flop wherever the rules do.
7. **D365 access is still unresolved.** The deck marks it "access validation pending". This blocks the P2P write path on Claude exactly as much as on Copilot.

## 2. Recommended shape: one agent, two playbooks

```
Teams (Azure Bot / M365 Agents SDK, Entra SSO)
        │  user identity, messages, attachments
        ▼
COL service (Azure Container Apps or Functions)  ← you host the loop
  ├─ Case record (server-side JSON: entity, supplier, value, docs, answers)
  ├─ Claude Messages API (tool-use loop)
  │    system: COL core role + guardrails + classification rules
  │    playbook loaded on route: P2P requisition | S2C intake | IS/Facilities routing
  └─ Tools (code-enforced, least privilege)
       classify_request      → structured output: pathway enum + confidence + missing fields
       search_contracts      → Graph: SharePoint 08_Contracts
       lookup_vendor         → D365 vendor master (read-only; exact/near/none)
       lookup_category       → taxonomy table (returns goods-receipt flag)
       validate_dimensions   → D365 active BU/CC/activity combination
       get_link              → Links Reference table; refuses TO BE COMPLETED
       save_document         → SharePoint
       submit_s2c_request    → email; recipient picked in code from IS|BS enum
       submit_p2p_request    → PO Create Request list / draft PR; needs confirmed-summary hash
       hand_off_mailbox      → Facilities / Workspace Ops / IS amendments
```

Key decisions:

- **Fold S2C Standard into COL as a playbook, not a second agent.** One conversation and one case record. Switching from P2P to S2C (for example when the vendor is not in D365) changes the active playbook. It does not hand over. Everything already collected stays in the record. This removes weak point 1.
- **Routing is a structured-output step**, not free text. `pathway ∈ {S2C, P2P_ASSEMBLE, P2P_AMEND, IS_EREQUEST, FACILITIES, WORKSPACE_OPS, GOVERNANCE, D365_SUPPORT, OUT_OF_SCOPE}` + `confidence` + `clarifying_question`. Your code (not the model) decides what to do with low confidence.
- **Controls move into tools** (weak point 2):
  - Vendor codes, categories, dimensions and links can only come from tool results. The submit tools reject any value that did not come from a lookup in this case.
  - The submit tools require a hash of the summary the user confirmed. Writing anything without confirmation is impossible, not just discouraged.
  - Email recipients are chosen by code from an enum. The model never types an address.
- **Attachments are data.** Quotes and SOWs go in as document blocks. The S2C rule "fill only when stated explicitly; never Q1/Q3/Q11/Q20/Q23" carries over unchanged.

## 3. Which Claude surface

| Option | Fit | Why / why not |
|---|---|---|
| **Messages API + your own tool loop, hosted in Azure** (recommended) | Best | Teams bots are request/response services anyway. Your Graph and D365 credentials stay in your tenant. Confirmation gates and audit logging live in your code. Also available through **Microsoft Foundry**, which keeps billing and procurement inside Azure. |
| Managed Agents (Anthropic-hosted loop + sandbox) | Possible | Less code to own, but it is in beta, **not available on Foundry**, and charges for session runtime. Its main extras (bash, file sandbox) add little for an intake bot. Consider it if Foundry and data location do not matter to you. |
| Claude Agent SDK | Poor | This is the Claude Code harness, built for file and coding agents. It is the wrong tool for a chat intake bot. |
| Claude Enterprise seats + M365 connector + a Project/Skill | Prototype only | Quick to try, but every requester needs a seat and it cannot safely write to D365. Good for testing the prompts with the procurement team before building anything. |

Model: Claude Opus 5.6 (`claude-opus-5-6`), with adaptive thinking and explicit `effort` (start at `medium`; classification turns can run at `low`). Note that Opus 5.6 needs 30-day data retention, and on Foundry it is "Hosted on Anthropic" only, so data governance has to approve that. Sonnet 5.6 is the cheaper option if you choose to trade cost against quality. Measure it on the eval below rather than assuming.

## 3a. Hybrid option: keep the Copilot Studio front end, add a Claude-built check service

Keep COL in Teams (Copilot Studio, already on Claude), but have it call a small service you own, for example an Azure Function exposed to Copilot Studio as a custom connector or tool, for the parts Copilot Studio handles badly:

| Service operation | Replaces | Fixes |
|---|---|---|
| `lookup_vendor(entity, name)` against live D365 vendor master; returns exact matches with codes or none | Semantic search over a static vendor spreadsheet | Invented or stale vendor codes; missing vendor code on the list item |
| `validate_dimensions(bu, cost_centre, activity)` against D365 | Prompt rule plus fixed activity code `999999` | Invalid coding combinations |
| `resolve_cost_centre(facts)` applying the Decision Framework steps in code, returning the deciding step | Prompt-only framework, conflicting tool description | Inconsistent cost centres |
| `create_request(summary, confirmation_id)` writes the list item only from the confirmed summary, with a duplicate check, and stores vendor code and goods receipt | Planner-called *Create item* with no confirmation setting | Writes without confirmation, duplicates, lost fields |
| `notify(kind, case_id)` with recipients chosen in code from a fixed table | Generic email flows | Recipient drift when moving from test to production; the contract review flow bug |

Why this is attractive:
- It targets the highest-severity findings without rebuilding Teams publishing, SSO or Power Platform governance.
- The checks become testable code with unit tests and logs, independent of the model.
- It is reusable if you later move to a full custom build (section 2): the same operations become that agent's tools.

Costs: you host and secure one service; it needs a D365 service identity with read access to the vendor master and dimensions and write access to the request list only.

## 4. What you give up by leaving Copilot Studio

Be honest about this in any business case. Copilot Studio gives you these for free:
- Teams publishing, SSO, and the requester's identity ("Name: from the signed-in profile")
- Power Automate connectors to SharePoint, Outlook and Dataverse
- Power Platform DLP and environment governance that IT already understands

On Claude you build and run the Teams bot, the auth, the Graph and D365 integrations, logging, and hosting. That is a real engineering cost. It pays off only if what you get back (deterministic controls, a single conversation instead of a handover, testable routing) matters more than the platform you lose.

## 5. Proving it is better than Copilot

Don't decide on demos. Build a labelled set first:
- Historical Procurement Request Form submissions (S2C) and Q1 FY27 PRs (612) from D365 (P2P), each labelled with its correct pathway.
- Add the awkward cases: new IS software from a new vendor, renewals with changed scope, vendor in D365 under a different entity, mixed IS+BS spend.
- Score **routing accuracy**, **field accuracy** (entity, vendor code, category, cost centre against what super users actually used), and **turns-to-complete**. Run the same set through the Copilot agent for a baseline.

## 6. Phasing

1. **Shadow routing.** Classify historical requests offline and compare with actual outcomes. No user exposure.
2. **S2C intake live.** Its only output is an email to a procurement mailbox, so it is the lowest-risk write.
3. **P2P with D365 reads.** Vendor, category and dimension lookups, producing a summary for super users who key it in manually.
4. **P2P writes.** Draft PR or PO Create Request list, once D365 access is approved. Never submit or approve.

Before phase 1, fix weak points 3–6 in the source rules. They are rule gaps, not platform gaps, and an eval will otherwise just measure the ambiguity.

## 7. Existing asset

This Claude environment already has a `p2p-pr-classification` skill: "Classify procurement emails, quotes and invoices into a D365 PR draft table: entity, vendor, category, goods receipt, cost center, approval level. Never submits". Review it as a possible starting point for the P2P playbook and its eval.
