# Phase 0.4: request to IT for a D365 read-only service identity

Draft. A person sends this through the normal IT request channel. Fill the bracketed fields. Nothing here has been sent.

## Before you send: three checks

1. **Is there already a D365 connection we could reuse?** The same solution export contains *D365 PR Creator*, which uses the Dynamics 365 Finance & Operations connector (*Create record*, *List items present in table*, *Dynamics 365 ERP MCP*). Find out which identity those connections run as. If it is a service account, IT may prefer to extend or clone it. If it is a person's account, that is a separate risk to raise (a write path into D365 tied to one user), and it is out of scope for COL.
2. **This is for a conditional build.** Phase 5 goes ahead only if the pilot shows vendor or coding corrections on more than about 10% of requests. We ask now only because of lead time. Say so; don't present it as committed.
3. **The SharePoint write is a separate request.** `claude-architecture-proposal.md` section 3a says the service also needs write access to the PO Create Request list. That is SharePoint, not D365, and is **not** part of this request. Raise it separately when (if) `create_request` is built.

---

## Draft request

**Subject:** Request: read-only D365 Finance & Operations service identity for procurement intake checks (lead-time request)

**Requested by:** [agent owner, Procurement]
**Business owner:** [Procurement lead]
**Priority:** Normal. Needed by [date, about week 4 of the project] only if the build is approved. Please tell us your lead time.

### Purpose

Procurement runs COL, a Copilot Studio agent in Teams that helps staff raise purchase requisitions. Today it looks up vendors and coding in spreadsheet snapshots that are uploaded by hand (the vendor master snapshot is from November). That leads to stale or wrong vendor codes and financial dimension combinations on requests that super users then correct.

We may build a small check service that COL calls instead of reading those snapshots. It would look up the live D365 vendor master and validate financial dimension combinations. It needs a non-personal identity to read that data.

### Scope

- **Read only.** No create, update, delete, post, submit or approve on any D365 entity. No workflow actions.
- No access to purchase requisitions, purchase orders, invoices, payments or general ledger transactions.
- Legal entities: [list the buying entities COL serves, e.g. 100A, 111A, 115A and any others in scope].
- Environments: a non-production (test/UAT) environment first, then production. [Confirm environment names.]

### Data touched

| Area | What we read | Why |
|---|---|---|
| Vendor master | Vendor account (code), name, legal entity, on-hold / blocked status, active flag | Confirm the vendor exists in the right entity and return its code; reject blocked vendors |
| Financial dimensions | Business unit, cost centre, activity code values; active / suspended status; valid combination rules (account structures) | Validate the combination before a request is drafted |

We do **not** need vendor bank details, tax IDs, addresses, contacts or any payment data. Please exclude them if the role design allows it.

### Why it is needed

- Phase 5 of the procurement agent plan ("hybrid check service"). The service exposes two read operations to COL: `lookup_vendor` and `validate_dimensions`.
- It replaces manual uploads of vendor master snapshots, which go stale between refreshes.
- Results are returned to the agent and shown to the requester and super user. The service writes nothing to D365. Super users still create every requisition in D365.

### Requested identity

- A non-human identity (app registration / service principal, or whatever IT's standard is for D365 integrations), mapped to a D365 user with a **custom read-only security role** limited to the entities above.
- Credentials held in [Azure Key Vault or IT's standard secret store]. Not stored in Power Platform environment variables or source code.
- Sign-in and data-access logging retained per IT standard.

### Open questions for IT

1. **Hosting:** where should the check service run (for example an Azure Function in an existing subscription, or a Power Platform custom connector backed by one)? Which subscription and resource group, and who owns it?
2. **Identity type:** app registration with a client secret, a certificate, or a managed identity (if hosted in Azure)?
3. **Access path:** OData entities directly, the Dataverse virtual tables for F&O, or another integration layer IT prefers?
4. **Role design:** can a custom read-only role be scoped to vendor and dimension entities only? Who approves it (D365 security owner)?
5. **Network:** any IP restrictions or private endpoints required between the hosting and D365?
6. **Non-production:** which environment holds data close enough to production to test vendor matching?
7. **Lead time and approvals:** what forms or reviews (security, data protection) are needed, and how long do they take?
8. **Existing connection:** does the D365 F&O connection used by *D365 PR Creator* in the same Power Platform environment use a service identity we should reuse instead?

### Not asked for (for clarity)

- Any write, approve or submit permission in D365.
- Access to the SharePoint PO Create Request list (separate request if needed later).
- Access for individual users.
