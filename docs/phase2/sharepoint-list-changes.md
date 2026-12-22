# PO Create Request list: column changes and Create item mapping

Status: spec for a person to apply. List: *PO Create Req Pathway Agent test* on the Procurement site (the test list; repeat on the production list in Phase 4). Tool: COL → Tools → *Create item*.

Sources: the *Create item* definition in the export (`botcomponents/cr6db_ProcurementPathwayAssistant.action.SharePoint-Createitem/data.txt`), the D365 Vendor Master (extract 4 Nov 2026), the Open PO Line Item Report (24 Nov 2026), the Cost Centre Decision Framework, and the approval thresholds and cost centers file (Procurement site, Published docs).

## 1. Column changes

| Column (display name) | Internal name | Type | Change | Notes |
|---|---|---|---|---|
| **Vendor Code** | `VendorCode` | Single line of text (40) | **Add** | D365 vendor account. Required for P2P items. Not unique: the same vendor can appear on many requests |
| **Approval Level** | `ApprovalLevel` | Choice: `Level 1`, `Level 2`, `Level 3`, `Needs check` | **Add** | From the USD bands in the instructions |
| **Expected Approver** | `ExpectedApprover` | Single line of text (255) | **Add** | Name(s) as written in the Thresholds file. Text, not a Person column: the file shows "A / B" pairs and "(Prod) / (Dev)" splits that a Person column can't hold |
| **Coding Rationale** | `CodingRationale` | Multiple lines of text (plain) | **Add** | One sentence naming the deciding Framework step, plus any Needs check reason |
| **Supporting Document** | `SupportingDocument` | Single line of text (255) | **Add** | File name returned by *Create file*. This only works because the file is now saved first |
| Buying Entity | `BuyingEntity` | Single line of text | **Change to Choice** (or keep as text with the description below) | 17 values in section 2. Choice prevents free-text variants. Check existing items first: converting a text column to Choice keeps values but flags any that don't match |
| Goods Reciept | `GoodsReciept` | Choice (exists) | **Map** (was unmapped) | Keep the existing choice values. The export shows it is a Choice column but not its values: read them from List settings → *Goods Reciept* and put them in the description below. Internal name is misspelled; don't rename it, because the flow and tool bind to it |
| Active Arrangement | `ActiveArrangement` | Yes/No (exists) | **Map** (was fixed `false`) | True only when the contract check found a matching agreement. Records a fact; doesn't apply D4 |
| Purchases Against Arrangement | `PurchasesAgainstArrangement` | Text (exists) | **Map** (was unmapped) | Contract name or file found in the contract library; blank if none |
| Activity Code | `ActivityCode` | Text (exists) | Make **manual** with value `999999` | D1. Today the model fills it from a description that says "always 999999"; a fixed value removes the chance of error |

Do **not** add a Business Unit list, a Product dimension column or a Cost Center choice in this phase. The BU list has no source in COL's knowledge (see section 4).

## 2. Buying entity values (from knowledge only)

The 17 company codes below are the union of the *Company* column in the D365 Vendor Master and the *Ledger Code / Ledger Name* columns in the Open PO Line Item Report. Names are copied from the Ledger Name column. No code has been added from outside those two files.

| Value to store | In vendor master | In open PO report |
|---|---|---|
| `100A - WiseTech Global Limited` | Yes | Yes |
| `101A - WiseTech Global (Australia) Pty Ltd` | Yes | Yes |
| `102A - WiseTech Global (Licensing) Pty Ltd` | No | Yes |
| `111A - WiseTech Global (NZ) Ltd` | Yes | Yes |
| `112A - WiseTechGlobal (Pty) Ltd` | Yes | Yes |
| `115A - WiseTech Global (UK) Ltd` | Yes | Yes |
| `156A - Pierbridge Limited` | Yes | Yes |
| `173A - WiseTech Academy Pty Ltd` | No | Yes |
| `176A - WiseTech Global (International) Ltd` | Yes | Yes |
| `202A - Bolero International Limited` | Yes | Yes |
| `209A - Shipamax Ltd` | Yes | Yes |
| `229A - MatchBox Exchange Pty Ltd` | Yes | Yes |
| `230A - Matchbox Exchange Limited` | Yes | Yes |
| `234A - Aktiv Data Oy Ab` | Yes | Yes |
| `236A - WiseTech Global (Holdings 3) Pty Ltd` | No | Yes |
| `238A - B S M Global Pty Ltd` | Yes | Yes |
| `315A - Centre for Customs and Excise Studies Pty Ltd` | Yes | Yes |

Checks for the owner before turning this into a Choice column:
- **102A, 173A, 236A have no vendors** in the vendor master extract. COL can't complete a P2P requisition for them (no vendor code). Keep them only if requests for them should reach the list for super users to handle.
- The COL instructions use the display format `AU - WiseTech Global Limited (100A)` (country prefix). The knowledge files don't give a country for each entity, so the list stores `code - name` only. Add country prefixes only from an authoritative entity list.
- The Ledger Name for 176A contains non-breaking spaces in the source; type it with normal spaces.
- Vendor default financial dimensions in the vendor master reference further codes (116A, 103A, 107A, 176D, 102A, 196A, 133A, 166A, 106A). These are not offered: they have no names in any knowledge file.

## 3. New Create item input mapping

Set each input in COL → Tools → *Create item* → Inputs. "Model" = *Dynamically fill with AI* with the description shown. "Fixed" = *Custom value*.

| List column | Fill | Value or description for the model |
|---|---|---|
| Site Address | Fixed | Procurement site URL (unchanged) |
| List Name | Fixed | List ID (unchanged; switch in Phase 4) |
| Team (`Title`) | Model | `Owning super user team. Use the super user team named against the cost center in the approval thresholds and cost centers file (Finance, Information Services or Property Management). If none is named, use "Shared Services".` (**Check with the owner** that "Shared Services" is the right default; the old description only gave it as an example) |
| Behalf of Name | Fixed | `=System.User.DisplayName` |
| Behalf of Email | Fixed | `=System.User.Email` |
| Buying Entity | Model | `Buying entity as "code - name", exactly one value from the Buying Entity list in the instructions' knowledge (e.g. "100A - WiseTech Global Limited"). Take it from the entity the supporting document is addressed to, as confirmed by the requester. Never invent a code.` |
| **Vendor Code** | Model | `D365 vendor account exactly as in the D365 Vendor Master for the chosen buying entity, e.g. "100A-VEN000000809". It must belong to that entity (most codes start with the entity code; 112A uses another format, so check the Company column). Only a code the requester confirmed. Never leave blank and never invent: if there is no code, do not create the item.` |
| Supplier Name | Model | `Vendor name exactly as in the Name column of the D365 Vendor Master for the vendor code above.` |
| Currency | Model | `Three-letter currency code and name of the quote or invoice, e.g. "AUD - Australian Dollar".` |
| Active Arrangement | Model | `true only if the contract check found a matching contract, agreement or statement of work for this supplier and scope; otherwise false.` |
| Purchases Against Arrangement | Model | `Name of the matching contract or agreement file from the contract library. Leave empty if Active Arrangement is false.` |
| PRPO Category | Model | `Procurement category from the Procurement Category Taxonomy, level 1 only, exactly as written there.` |
| PRPO Description | Model | `What is being bought, from the supporting document. Add "Project: <name>" if the requester named a project.` |
| PRPO Quantity | Model | `Numeric only. No currency symbol, separator, or unit text.` (unchanged) |
| PRPO Unit Price | Model | (unchanged) |
| PRPO Total Value | Model | (unchanged) |
| Business Unit | Model | `Four-digit business unit code. Use the business unit shown against the cost center in the approval thresholds and cost centers file. If that file shows none for the cost center, use the code the requester or document states and say Needs check in Coding Rationale. Digits only.` |
| Cost Center | Model | `Five-digit cost center code. Choose the function with the Cost Centre Decision Framework (steps 3a to 3e in order, stop at the first Yes), then take the code for that team or office from the approval thresholds and cost centers file. Digits only. Empty if no step applies (flag for Finance in Coding Rationale).` |
| Activity Code | **Fixed** | `999999` |
| **Goods Reciept** | Model | `Has the goods been received or the service completed, as the requester answered. One of: <paste the column's choice values>.` |
| **Approval Level** | Model | `Level 1 (up to USD 25,000), Level 2 (above 25,000 to 100,000), Level 3 (above 100,000), on the total value. If the total is not in USD and could fall either side of a threshold, Needs check.` |
| **Expected Approver** | Model | `Approver name(s) for this cost center and approval level, copied from the approval thresholds and cost centers file. For Overhead codes (60xxx) use the IS, Property Management or "All others" row as applies. Empty if Needs check.` |
| **Coding Rationale** | Model | `One sentence: the deciding Decision Framework step and why. Add any Needs check reason.` |
| **Supporting Document** | Model | `Exact file name returned by Create file for the supporting document, including the extension.` |
| Agent Draft | Fixed | `Drafted by AI - for review` (unchanged) |

Leave unmapped (super-user fields): Responder, SSC Team allocation, PR number, PR details shared date, PO number, PO details shared date, Status, SSC Notes, Color Tag, Compliance Asset Id.

## 4. Gaps this spec doesn't close
1. **Business unit has no full source.** The Thresholds file gives a BU only for COR 10000 rows (1001, 1002, 1013 …). The Open PO report shows 1001 on 70% of lines, but a frequency is not a rule. Needs a BU list as knowledge, or a rule from Finance.
2. **Goods Reciept choice values** are not in the export. Read them from the list before configuring.
3. **The list stores what COL decided, not what D365 will accept.** Nothing validates vendor code + entity + BU + cost center against D365. That is what `validate_dimensions` in Phase 5 is for.
4. **Duplicates:** nothing stops the same request being created twice if the requester confirms twice. Turning on "ask before running" (Phase 1) helps; a duplicate check needs the Phase 5 service.
