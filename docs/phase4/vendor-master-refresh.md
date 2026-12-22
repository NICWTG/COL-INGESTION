# Vendor master and open PO refresh

Phase 4, step 3. "Schedule a weekly refresh of the vendor master and open PO uploads until a live lookup exists."

## Current state

| Knowledge item | Type | Snapshot | Age on 22 Dec 2026 |
|---|---|---|---|
| D365 Vendor Master – All Entities.xlsx | Uploaded file in COL | Unknown (no date in name) | Unknown |
| Open PO Line Item Report 2026-11-24.xlsx | Uploaded file in COL | 24 Nov 2026 | **4 weeks** |
| Master_Vendor_Data.xlsx | Uploaded file in COL | **Empty** | n/a |

Uploaded files are static. They change only when someone re-uploads them in Copilot Studio and republishes, and they travel inside the solution.

## Weakest point first: freshness does not fix retrieval

A weekly refresh fixes **staleness**. It doesn't fix **lookup accuracy**. COL finds vendors by generative search over a ~380 KB spreadsheet: the platform chunks the file and retrieves the passages that look relevant. That is not an exact-match lookup on vendor account and entity. Near-duplicate names, the same vendor in several entities, and codes that differ by one character all fail in ways a fresh file doesn't prevent. Expect vendor corrections in the pilot even with perfect refreshes. That is the Phase 5 `lookup_vendor` case, and the pilot log (`pilot-plan.md`) should separate "stale" from "wrong match on current data" (the *Stale data?* column).

## Why stale data matters more here than usual

Vendor presence in D365 **decides routing**, not just coding:
- COL: "Proceed with a vendor absent from D365" is forbidden. No exact match plus declined near match → S2C handover.
- D4: the contract check is decided today by whether a vendor code exists.

So a vendor created after the snapshot is a **wrong pathway**, not a wrong field: a routine repeat buy gets pushed into S2C sourcing. Other failure modes:

| Stale item | What goes wrong | Severity |
|---|---|---|
| New vendor missing | False "no match" → S2C handover; requester re-does intake | High (routing) |
| Vendor blocked/on hold after snapshot | COL proposes a vendor D365 will reject; super user catches it at PR creation | Medium |
| Vendor merged/renamed, entity added | Wrong code or wrong entity proposed | High (coding) |
| PO closed or fully received since snapshot | COL assembles an amendment against a dead PO | Medium |
| New PO missing | Requester asks about a PO COL can't see; risk of a duplicate request | Medium |

## Options

| Option | How | Effort | Pros | Cons |
|---|---|---|---|---|
| **A. Manual weekly re-upload** | Owner exports both reports from D365 every Monday, replaces the uploaded files in COL, republishes | Low setup, ~20 min/week | No new identity or flow | Depends on one person; easy to skip; republish each week; dev/prod drift if two environments |
| **B. Scheduled flow → SharePoint knowledge folder** *(recommended interim)* | Weekly Power Automate flow: D365 F&O connector *List items present in table* (vendor entity, open PO line entity), filtered and paginated → write CSV to a dedicated SharePoint folder → COL uses that folder as a SharePoint knowledge source instead of the uploads | 1–2 days | No republish; date-stamped; failures alert; same data in every environment | Needs the D365 service identity (Phase 0.4, still open); SharePoint indexing delay (hours, not minutes); retrieval limits above still apply |
| **C. D365 recurring data export** (Data management recurring export / Synapse Link) to SharePoint or storage | D365 admin sets up a recurring export job | D365 admin time | Built for bulk; reliable | Heavier; owned by D365 team; still lands as a file for retrieval |
| **D. Live lookup now** | Add a D365 *List items present in table* tool to COL, filtered by vendor name/account and `dataAreaId` | 1–3 days + testing | Removes staleness entirely for the vendor check | Is the Phase 5 `lookup_vendor` without the validation layer; the same identity is needed; the plan defers it to Phase 5 on purpose |

Note on D: the same solution already holds a D365 *List items present in table* action under the out-of-scope D365 PR Creator agent (`cr6db_D365PRCreator.action.FinOpsAppsDynamics365-Listsitemspresentintable`). Its configuration couldn't be read here. If it already reads the vendor entity with an identity that works, **option D may cost about the same as option B**, and it removes the stale-data trigger from Phase 5. Check it before building B.

## Recommended design (option B)

1. **Identity:** service account or app registration with **read-only** access to the vendor and purchase order entities. Not a person's connection: a flow on a personal connection stops when that person leaves or their password changes.
2. **Schedule:** weekly, Monday 06:00 local, before the working week. Run daily if the pilot shows new vendor incidents.
3. **Columns: minimum needed, nothing sensitive**
   - Vendor: vendor account, name, legal entity (`dataAreaId`), vendor group, blocked/on-hold status. **Exclude** bank details, tax IDs, addresses and contacts. Any Teams user can make COL quote what is in its knowledge.
   - Open PO: PO number, line, legal entity, vendor account, status, remaining quantity. Prices and values are a judgement call. The S2C rules forbid revealing supplier pricing and COL has no such rule, so exclude them unless the amendment flow needs them.
4. **Output:** one CSV per report, fixed names (`vendor-master.csv`, `open-po-lines.csv`), overwritten each run, plus a first line or column `Snapshot date: yyyy-mm-dd`. Keep the previous file in a `history/` subfolder for 4 weeks, so a pilot incident can be traced to the data COL saw.
5. **Folder:** a dedicated SharePoint folder with read access for the agent's audience only. Add it as a COL knowledge source. Remove the three uploaded files. The empty one goes either way.
6. **Pagination and limits:** filter by legal entity, and page through results (the F&O connector returns a limited page per call). Assert the row count against the previous run: alert if it drops by more than 5%, which catches partial exports.
7. **Failure handling:** on any failure, email the agent owner role mailbox, and don't overwrite the existing file with a partial one.
8. **Staleness guard in the instructions** (add to COL REQUISITION ASSEMBLY): "The vendor master and open PO files state a snapshot date. If it is more than 8 days before today, label every vendor and PO match *Needs check* and say the data may be out of date." This turns a silent failure into a visible one.
9. **Monitoring:** the agent owner checks the snapshot date every Monday during the pilot and logs it in the pilot daily check.

## Exit

Retire the refresh when the Phase 5 `lookup_vendor` replaces the vendor knowledge, or keep it for open POs only if no PO lookup is built.
