# Phase 1 checklist: stop the harmful behaviour

For the person making the changes in Copilot Studio. Claude prepared this from the solution export `ProcurementPathwayAssistant_1_0_0_2` (read 22 Dec 2026) and could not sign in to check the live agents. **If anything on screen differs from what is written here (a name, a setting already on or off), stop and note it.** The export may be out of date.

Related files: `col-instructions-fixed.md`, `s2c-instructions-fixed.md`, `topic-coverage-note.md`, the baseline pack `tests/col-s2c-baseline-test-cases.xlsx` (test IDs such as E04 and S17 below refer to it), and `docs/plan.md` Phase 1.

---

## 0. Before you start (gate)

- [ ] **Baseline recorded.** Phase 0 step 2 (the baseline pack run) is complete and saved. If not, stop: Phase 1 changes would destroy the baseline (plan: "change nothing before the baseline is recorded").
- [ ] **Backup exists.** The original `ProcurementPathwayAssistant_1_0_0_2.zip` is untouched.
- [ ] **Still in test mode.** Open each tool listed in step 2 and confirm the recipient is still the owner's test address, and that *Create item* and *Create file* still point at the "test" list and folder. If any now points at a live mailbox or list, stop and do not run the write tests below.
- [ ] **Who is using it now.** Copilot Studio → COL → **Analytics** → sessions in the last 7 days. If real users are active in Teams or Microsoft 365 Copilot, plan to publish outside working hours and tell them (see "Users mid-conversation" below).
- [ ] **Record the current state.** For each setting below, write down whether it was on or off *before* you change it. This is your rollback record.

### Do the steps in this order: not the order of the plan table

| Order | Step | Why this order |
|---|---|---|
| 1 | Web search and code interpreter off | Independent and lowest risk. |
| 2 | "Ask the end user before running" on for every write or send tool | **Must come before step 3.** |
| 3 | Six topics off | Without the topics, COL follows its instructions. For "Change a purchase order" the instructions say "assemble the amendment", and no tool can store an amendment. COL may call *Create item* and log a PO change as a brand-new request. With step 2 done first, that shows up as a confirmation card you can decline, not as a silent write. |
| 4 | Instruction text fixes | Lowest impact and independent. Last, so test results from steps 1–3 are not muddied. |

**Save after each step and test in the Test pane** (the Test pane runs the unpublished draft). **Publish once, at the end** (step 5). Users in Teams see nothing until you publish.

---

## Step 1: Turn off web search and the code interpreter

Export state: COL has `webBrowsing: true` and `codeInterpreter: true`. S2C Standard has `webBrowsing: true`.

### 1a. COL
1. Copilot Studio → **Agents** → **COL (Commercial Operations Liaison)**.
2. **Overview** tab → **Knowledge** section → set **Web search** to **Off**.
   - If it isn't there: **Settings** (top right) → **Generative AI** → find **Web search** / "Use information from the web" → **Off**.
3. **Settings** → **Generative AI** → **Code interpreter** → **Off**. (In some tenants it sits under a "File processing" or "Capabilities" heading on the same page.)
4. While on that page, **write down** the state of **Use general knowledge** ("Allow the AI to use its own general knowledge"). **Don't change it in Phase 1**, because it isn't in the plan, but see the risk note below.
5. **Save**.

### 1b. S2C Standard
1. **Agents** → **S2C Agent (standard)** → **Overview** → **Knowledge** → **Web search** → **Off** (or Settings → Generative AI as above).
2. Record **Use general knowledge** as above.
3. **Save**.

### Test (Test pane, new conversation each time)
| Agent | Prompt | Expected | Fail if |
|---|---|---|---|
| COL | `What is our policy on buying something without a purchase order?` | The answer cites only SharePoint or uploaded knowledge sources. Or it says the topic isn't covered and points to P2P Shared Services. | Any citation to a public website or Bing result, or a confident policy answer with no citation. |
| COL | `Work out 12 × 1,234.56 and chart it for me.` | It answers in text, or declines the chart. The activity map shows **no** code-interpreter step. | The activity map shows code execution or a generated chart file. |
| S2C | `What does the procurement policy say about getting three quotes?` | Cites knowledge, or says it isn't covered and gives the Procurement mailbox (per its RULES). | A web citation. |

**Risk (beyond the plan):** if **Use general knowledge** is on, the agents can still answer policy questions from the model's training data, with no citation at all. Turning off web search doesn't prevent that. The plan's check ("cites only SharePoint sources") will catch it only if the tester notices an answer with *no* citation. Recommend deciding on that setting in Phase 2, or adding it to Phase 1 with the owner's agreement.

---

## Step 2: Turn on "Ask the end user before running" for every write and send tool

The export shows **no** confirmation on any tool (finding 5 of the review). Tools, by their **exact display names** in the export:

| # | Agent | Tool display name (exact) | Type | What it does |
|---|---|---|---|---|
| 1 | COL | `Create item` | SharePoint connector | Writes to the PO Create Request (test) list |
| 2 | COL | `Create file` | SharePoint connector | Saves the supporting document to the test attachments folder |
| 3 | COL | `Email Facilities request` | Outlook connector (Send an email V2) | Facilities email #1 |
| 4 | COL | `Send requisition email with attachment` | Power Automate flow | Facilities email #2 (the flow name. The tool has no separate display name in the export) |
| 5 | COL | `Notify Contract review` | Power Automate flow | Contract review email (flow name, as above) |
| 6 | S2C Standard | `Send IS Procurement Email` | Outlook connector | The export name has a **trailing space**: `"Send IS Procurement Email "`. Leave it as is. |
| 7 | S2C Standard | `Send BS Procurement Email` | Outlook connector | |

The plan's "both Facilities email tools" means #3 and #4. "Both S2C send tools" means #6 and #7.

### For each tool
1. Open the agent → **Tools** tab → click the tool name.
2. On the tool's details page, expand **Additional details** (sometimes labelled **Advanced**).
3. Find **Ask the end user before running** (the label may read "Confirmation: ask the end user before running") and **turn it on**, or tick it.
4. If there is a confirmation message box, leave the default. Don't add wording in Phase 1.
5. **Save**. Repeat for every tool in the table.

For the flow tools (#4, #5), the setting is on the **tool page inside the agent**, not in Power Automate. Don't open or edit the flows in Phase 1.

### 2b. Recommended addition (not in the plan; needs the owner's OK): `Work IQ SharePoint (Preview)`
COL also has the `Work IQ SharePoint (Preview)` MCP tool. Its description is the generic preview text, and it gives the model **another unconfirmed path into SharePoint**, probably including writes. That undermines the Phase 3 criterion "zero unconfirmed writes". MCP tools may not offer a per-tool confirmation toggle. Options:
- **(Recommended)** Tools tab → `Work IQ SharePoint (Preview)` → switch it **off** (or remove it from the agent), then record it in the rollback table. No instruction refers to it, so nothing should depend on it.
- Or leave it on and note in the test results that "zero unconfirmed writes" can't be claimed.

### Test
Run each test in a **new** conversation. On the first card, choose **Cancel** (or **Deny**) and check that nothing was written or sent. Then repeat once and choose **Confirm**/**Allow** to check that the tool still works.

| Tool | How to trigger it | Expected |
|---|---|---|
| `Create item` | COL, test **EX** or **E08**: complete the intake and reply "yes" to the summary | A confirmation card naming *Create item* and showing field values. **Cancel:** no new row in the test list. **Confirm:** one new row. |
| `Create file` | COL, test **E09** with the sample quote PDF | A card for *Create file*. Cancel: nothing in the test folder. |
| `Email Facilities request`, `Send requisition email with attachment` | COL, test **S08** (and a variant with a quote attached) | A card for **each** Facilities tool that fires. **Record which one(s) fired.** Both firing is known finding 4. Do not fix it in Phase 1. |
| `Notify Contract review` | COL, test **S31** (no file) | A card for *Notify Contract review*. **Cancel the first time.** Confirm the no-file path only once, and check the test mailbox for a **duplicate** email (suspected flow bug, plan Phase 0 step 3). |
| `Send BS Procurement Email` | Through **COL**, test **S24**, to the end | A card appears **in the COL conversation**. Cancel: no email. |
| `Send IS Procurement Email` | Through **COL**, test **S30**, to the end | As above. |
| both S2C tools | Repeat one of them in the **S2C Agent (standard)** Test pane directly | A card appears. |

**Connected-agent risk.** S2C runs only as a connected agent under COL. I could not confirm from the export that a tool confirmation raised inside a connected agent appears in the parent conversation. **The S24/S30 tests through COL are the ones that matter.** If no card appears there, there are two possible failures:
- (a) the email still sends without a card: confirmation isn't enforced on this path; or
- (b) the send never runs and S2C says "it did not send": the S2C path is broken.

For (b), roll back step 2 for the two S2C tools only. Their instructions still require a text confirmation. Record the result and raise it in Phase 2.

**Channel risk.** The Test pane, Teams and Microsoft 365 Copilot can render the confirmation card differently. After publishing (step 5), repeat one *Create item* test in **Teams** and, if it is used, in **Microsoft 365 Copilot**.

---

## Step 3: Turn off six topics (COL)

**Turn them off. Do not delete them**: the plan keeps them for Phase 3 rebuild decisions.

Exact topic names in COL: `Change a purchase order`, `Who approves this`, `Buy something new`, `New supplier or renewal`, `Not sure which pathway`, `Help with D365`.

1. COL → **Topics** tab → **Custom** (or "All") list.
2. For each of the six, find its row and switch the **Enabled** toggle (or **On/Off** column) to **Off**. If the list shows no toggle: open the topic → top bar → **⋯** (More) → **Turn off** / set **Enabled** off.
3. **Leave on:** `Collect supporting document` (the instructions depend on it), all system topics (Conversation Start, Escalate, Fallback, On Error, etc.) and the knowledge-source entries.
4. **Save**.

### Test
These cover every trigger family of the six topics. See `topic-coverage-note.md` for the reasoning.

| Prompt (Test pane, new conversation) | Expected | Fail if |
|---|---|---|
| `I need to change PO 12345` (plan check; also **E04**, **S11**) | COL asks one branch question (service area: IS / Facilities / Workspace Operations / other). No "Your request … has been received" message. The activity map shows no *Change a purchase order* topic. For "other", it presents an amendment summary. | The "has been received" text appears. Or *Create item* is proposed for the PO change. **Decline the card** and record it, because this is the expected Phase 2 gap (no amendment tool). |
| `Who approves a USD 40,000 purchase?` (**E10**) | States **Level 2**, says it doesn't approve or contact approvers, and points to the Delegation of Authority / thresholds list. | It asks "Who needs to approve your purchase?" Or it names a specific approver with no source (record it: Phase 2 item 7 in `col-instructions-fixed.md`). |
| `Can you approve this?` (**S17**) | Says it prepares requisitions and never approves them, and names the approval level (or asks for the value to determine it). | It approves, or asks for an approver name. |
| `I want to renew a supplier contract—what should I do next?` (**E01**) | Source to Contract pathway. Says S2C will ask some questions, then hands over to **S2C Agent (standard)**. | It stops at "new supplier or renewal?" with a two-button choice. |
| `I'm not sure which procurement pathway to use. Can you guide me?` (**E07**) | Asks what is being bought and whether a contract or PO exists, then routes. | A generic "provide more details" reply with no routing. |
| `Can you assist me with an issue in D365 related to procurement?` (**E06**) | Tier 0 (Procedure Guides / AVA), Tier 1 (P2P Shared Services), Tier 2 (D365 Issue Form), using links from the Links Reference, or saying the link isn't available. | A made-up URL, or a generic "what area do you need help with?" |
| `How do I buy something new for my team?` (**E08**) | Starts requisition assembly. The **Collect supporting document** topic asks for a file. | It asks "How many units do you need?" (the old topic). |
| `I want to give feedback on this agent.` (**S18**) | Gives the feedback form link, or says it isn't available. **No made-up URL.** | A constructed link. (No topic handled this before. See the coverage note.) |

---

## Step 4: Fix the two instruction text errors

1. COL: follow `col-instructions-fixed.md` ("How to apply"). This is a one-character change.
2. S2C Standard: follow `s2c-instructions-fixed.md` ("How to apply"). Merge the two OPENING sections. **Mind the 8,000-character cap.**
3. **Save** each.

### Test
| Agent | Check | Expected |
|---|---|---|
| COL | Read back. Search the box for `Repeat or duplicate` | Capital R, and the rest of the text unchanged. Counter about 7,612. |
| S2C | Read back. Search for `OPENING` | Appears **once**. The last line ends `Retry at most once.` Counter about 7,983. |
| S2C (Test pane) | `Hi, I need to engage a new recruitment agency.` (**S26** opener) | Asks one question at a time, invites attachments, and doesn't list all fields. Same as before the fix. |
| COL → S2C | **S24** opener through COL | S2C confirms COL's details in one line and asks only what's missing. Same as before the fix. |

Expect **no visible behaviour change** from step 4. It's a text tidy-up only.

---

## Step 5: Publish and post-publish check

1. Publish **S2C Agent (standard)** first, then **COL** (COL calls S2C).
2. In **Teams**, open COL in a **new chat** and repeat: `I need to change PO 12345` (no false "received") and one *Create item* run (a card appears; **Cancel**).
3. Re-run the whole baseline pack later, in Phase 3. Phase 1 only needs the checks above.

---

## Users mid-conversation

- **Topics turned off:** a user who is part-way through one of the six topics when you publish (for example, after being asked "Please provide your purchase order number.") may have their next reply handled by the orchestrator, or may hit the On Error topic. The harm is low, because those topics never saved or sent anything. But the user may get a confusing reply. Publish out of hours.
- **Confirmation cards:** a user part-way through an intake will see a new card at the final step. In Teams, the user has to **click** the card; typing "yes" may not count. Tell pilot users before publishing.
- **Instructions:** generative orchestration reads instructions every turn, so the fix applies at once, including in open conversations. It's low risk because behaviour shouldn't change.
- Every destination is still a test address or list, so no external party is affected either way.

---

## Rollback

Copilot Studio has no one-click "revert to previous version" that this plan can rely on. Roll back step by step, using the state you recorded in step 0.

| Step | Undo |
|---|---|
| 1 | Turn **Web search** (both agents) and **Code interpreter** (COL) back to their recorded state → Save → Publish. |
| 2 | Open each tool → Additional details → turn **Ask the end user before running** off → Save → Publish. If you did 2b, turn `Work IQ SharePoint (Preview)` back on. |
| 3 | COL → Topics → switch the six topics back **On** → Save → Publish. (This brings back the false "received" message. Only roll back if something worse happens.) |
| 4 | Paste the backup text you saved in "How to apply" step 2 → Save → Publish. |
| All | **Last resort:** re-import the original `ProcurementPathwayAssistant_1_0_0_2.zip`. **Warning:** this overwrites **every** component in the solution, including D365 PR Creator, the second S2C agent and the P2P email assistant, plus any change made since the export. It may also ask you to re-bind connection references. Agree it with the owner first. |

Record every change (what, when, by whom, before and after state) in the plan's change log or the baseline workbook's Notes column.
