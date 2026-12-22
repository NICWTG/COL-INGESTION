# Test → production inventory

Phase 4, step 1 of `docs/plan.md`. Source: solution export `ProcurementPathwayAssistant_1_0_0_2` (v1.0.0.2) in OneDrive, read 22 Dec 2026. Scope: COL, S2C Agent (standard) and the three Power Automate flows they call.

A person applies every change below. Do it after the environment variables in `environment-variables.md` exist, so each change is made once, as a variable value, and not in each tool.

## How to read this

- **Component** = the folder name under `botcomponents/` or `Workflows/`.
- **Field** = the property inside that component's `data` file (YAML) or flow JSON.
- **Test value**: personal addresses are written as *owner's personal address*. The export holds the agent owner's own mailbox in every recipient field.
- **Production value**: a mailbox name from the Procurement Links Reference or the S2C instructions. Where nobody has supplied the value yet, it is a `<PLACEHOLDER>` that the agent owner must fill and confirm with the mailbox or site owner.

## 1. Recipients (test address in every send)

| # | Agent / flow | Component | Field | Test value | Production value | Notes |
|---|---|---|---|---|---|---|
| R1 | COL | `cr6db_ProcurementPathwayAssistant.action.NotifyContractreview` | `inputs` → `text_1` (flow input *Emailto*), `ManualTaskInput` | owner's personal address | **P2P Shared Services mailbox** (the Links Reference lists it for "contract review referrals") | Confirm with P2P Shared Services that it wants these emails and has a process for them. Nobody has confirmed this yet. |
| R2 | COL | `cr6db_ProcurementPathwayAssistant.action.Sendrequisitionemailwithattachment` | `inputs` → `text_1` (flow input *Emailto*), `ManualTaskInput` | owner's personal address | **Facilities mailbox** (Links Reference: "Facilities purchases and amendments") | This is the Facilities path to keep (plan Phase 2.2). |
| R3 | COL | `cr6db_ProcurementPathwayAssistant.action.Office365Outlook-SendanemailV2` (display name *Email Facilities request*) | `inputs` → `To`, `ManualTaskInput` | owner's personal address | **Delete the tool** (plan Phase 2.2). If it is kept, use the Facilities mailbox. | See R3a. |
| R3a | COL | same component | `response.activity` (Strict mode) | "Your request was sent to the Facilities team at *facilities mailbox address*" | Remove the address from the text, or reference the variable | **This message is false in test today.** It tells testers the email went to Facilities when it went to the owner. Any baseline result that relied on this message did not test the real delivery. |
| R4 | S2C | `cr6db_S2CAgentstandard.action.Office365Outlook-SendanemailV2` (*Send IS Procurement Email*) | `inputs` → `To`, `ManualTaskInput` | owner's personal address | **IS Procurement mailbox** (named in the S2C instructions, BEFORE SENDING) | The `To:` rule in the S2C instructions does nothing, because the tool fixes the recipient. Keep the instruction text in step with the variable, or remove it. |
| R5 | S2C | `cr6db_S2CAgentstandard.action.Office365Outlook-SendanemailV2_u6k` (*Send BS Procurement Email*) | `inputs` → `To`, `ManualTaskInput` | owner's personal address (upper case) | **Business Services Procurement mailbox** (named in the S2C instructions) | Same as R4. |

Not test values, but hard-coded production addresses that must stay in step with the variables:
- S2C instructions (`cr6db_S2CAgentstandard.gpt.default`): IS Procurement, Business Services Procurement and general Procurement mailboxes.
- Procurement Links Reference (knowledge): Facilities, Workspace Operations, IS Purchasing, P2P Shared Services mailboxes.
- The general Procurement mailbox appears only in the S2C instructions. It is not in the Links Reference (see `links-audit.md`, L10).

## 2. SharePoint site, list and folder

| # | Agent / flow | Component | Field | Test value | Production value | Notes |
|---|---|---|---|---|---|---|
| S1 | COL | `…action.SharePoint-Createitem` (*Create item*) | `inputs` → `dataset` | `https://wisetechglobal.sharepoint.com/sites/Procurement` | `<PROD_SITE_URL>`. Probably the same Procurement site. Confirm. | If prod is the same site, the variable's value does not change. Still create it: a separate prod environment may need a different value. |
| S2 | COL | `…action.SharePoint-Createitem` | `inputs` → `table` | `c70f4e69-8ecd-4fd6-992f-a18fc69a162b` (list "PO Create Req Pathway Agent test") | `<PROD_PO_CREATE_REQUEST_LIST_GUID>` | Get it from List settings → the URL after `List=`. **The prod list must have the same internal column names** (see S2a). |
| S2a | COL | `…action.SharePoint-Createitem` | `dynamicInputSchema` (column internal names) | Bound to the test list's schema | Prod list must match: `Title`, `BehalfofName`, `BehalfofEmail`, `BuyingEntity`, `SupplierName`, `Currency`, `ActiveArrangement`, `PRPOCategory`, `PRPODescription`, `PRPOQuantity`, `PRPOUnitPrice`, `PRPOTotalValue`, `BusinessUnit`, `CostCenter`, `ActivityCode`, `AgentDraft`, `GoodsReciept` (sic), plus the new `VendorCode` from Phase 2 | The connector binds columns at design time. A mismatch either fails the write or drops the field silently. Compare the two lists' column internal names before the switch. |
| S3 | COL | `…action.SharePoint-Createitem` | `modelDescription` | "Creates a purchase request in the PO Create Req Pathway Agent test…" | Remove the list name: "Creates a purchase request in the PO Create Request list…" | Text only, but the model reads it. |
| S4 | COL | `…action.SharePoint-Createfile` (*Create file*) | `inputs` → `dataset` | Procurement site (as S1) | `<PROD_SITE_URL>` | |
| S5 | COL | `…action.SharePoint-Createfile` | `inputs` → `folderPath` | `/Procurement Forms/PO Create Request/Pathway Agent attachment test` | `<PROD_ATTACHMENT_FOLDER_PATH>` (e.g. `/Procurement Forms/PO Create Request/<prod attachments folder>`) | Nobody has said which folder the super users use today. Ask them. |
| S6 | Flow | `Workflows/Sendrequisitionemailwithattachment-004D22C9-…json` | action `Get_file_content_using_path` → `parameters.dataset` | Procurement site | `<PROD_SITE_URL>` | Must equal S4. |
| S7 | Flow | same | `Get_file_content_using_path` → `parameters.path` | `/Procurement Forms/PO Create Request/Pathway Agent attachment test/@{triggerBody()['text']}` | `<PROD_ATTACHMENT_FOLDER_PATH>/@{…}` | Must equal S5, or the flow can't find the file *Create file* just saved. |
| S8 | Flow | `Workflows/NotifyContractreview-CBF2952D-…json` | `Condition` → else branch → `Get_file_content_using_path` → `dataset` | Procurement site | `<PROD_SITE_URL>` | |
| S9 | Flow | same | same action → `path` | test folder path, as S7 | `<PROD_ATTACHMENT_FOLDER_PATH>/@{…}` | Fix the Phase 2.3 bug (second send outside the "has file" branch) in the same edit. |
| S10 | Flow | `Workflows/Copyof-Sendrequisitionemailwithattachment-5FF85D18-…json` (draft, off) | `Get_file_content_using_path` → `dataset`, `path` | test site/folder | **Delete the flow** (plan Phase 2.6) | If it is ever turned on, it sends to whatever the agent passes and reads from the test folder. |

## 3. Knowledge sources

| # | Agent | Component | Field | Current value | Action |
|---|---|---|---|---|---|
| K1 | S2C | `cr6db_S2CAgentstandard.topic.Documents_K6EILzzUVK6znx1aVo_cR` | `source.site` | `…/sites/Procurement/Shared%20Documents` | Already production. No change. The S2C instructions also name a folder "Documents > General > 08_contracts draft". Confirm that folder exists and is the live contract copy, not a draft area. |
| K2 | COL | 7 SharePoint knowledge components (`…topic.01_Suppliercontracts…`, `02_…`, `D365ProcedureGuides…`, `D365QuickReferenceCards…`, `Datatoload…`, `P2PLogicLibrary…`, `Procurement…`) | `source.site` | **Not verified.** These `data` files have no extension and the connector can't read them. | Open each knowledge source in Copilot Studio and confirm its URL points at the live library, not a test copy. |
| K3 | COL | Uploaded files: D365 Vendor Master, Open PO Line Item Report (24 Nov 2026), empty Master Vendor Data, Links Reference ×4 (3 empty) | n/a (static uploads) | Snapshot | Replace with the refreshed SharePoint copy (`vendor-master-refresh.md`). Delete the empty duplicates. |

## 4. Identity and connections (not destinations, but they decide whether the switch works)

| # | Item | Finding | Action before go-live |
|---|---|---|---|
| C1 | Every COL and S2C tool, both flows | `connectionProperties.mode: Invoker`. Flow connections use `runtimeSource: invoker`. | Writes and sends run **as the requester**. Every pilot user needs Contribute on the prod list and on the attachment folder, and will see a connection-consent prompt on first use. Emails go out from the requester's own mailbox. Test this with a non-owner pilot account before day 1. |
| C2 | *Create item* vs *Create file* | Different SharePoint connection references (`…2742e8f8…` vs `…ada2f789…`). The second one is shared with the out-of-scope D365 PR Creator. | Map both to the prod connection on import. Consider moving to one reference. |
| C3 | *Notify Contract review* flow | Its SharePoint connection reference `cr6db_ProcurementPathwayAssistant.cr.liAn5VMt` has no display name. | Give it a name so it is easy to identify when mapping connections on import. |
| C4 | Work IQ SharePoint MCP (preview) | Invoker access to any SharePoint content the user can reach. No description, no confirmation. | Turn it off for go-live (review finding 11). |

## 5. Out-of-scope coupling (check, don't skip)

| # | Item | Why it matters |
|---|---|---|
| O1 | `cr6db_D365PRCreator.ExternalTriggerComponent.Whenanitemiscreated…` and `cr6db_D365PRCreator.action.SharePoint-Getitem` | The D365 PR Creator agent in the same solution has a "When an item is created" SharePoint trigger. The `data` file can't be read here, so the list it watches is **unverified**. If it watches the PO Create Request list, switching COL to the prod list may make PR Creator start creating D365 PRs from unreviewed AI drafts, or stop firing where it fires today. Open the trigger and confirm the list and the agent's state before the switch. |
| O2 | `cr6db_s2cagent_yRAocn.tool.SendanemailV2_*` (second S2C agent) | Not inventoried (out of scope). It may also send to the test address. Check it if that agent is published. |

## 6. Switch-over checklist

1. Environment variables exist and every component in sections 1–2 reads from them (`environment-variables.md`).
2. Prod list columns match S2a; `VendorCode` added.
3. Pilot user (not the owner) has Contribute on the prod list and folder; first-run consent tested.
4. O1 checked.
5. Set the variable values to production. Publish both agents. Turn the flows off and on again.
6. Smoke test, with mailbox owners told in advance: one Facilities request, one contract review (with and without a file), one S2C IS and one S2C BS request, one P2P item. Confirm each email arrives once, in the right mailbox, and each item and file lands in prod.
7. Delete the smoke-test items and files, or mark them as tests, so super users don't process them.
