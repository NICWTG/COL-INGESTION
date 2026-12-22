# Environment variables: spec

Phase 4, step 1. Replaces every hard-coded destination in `test-to-production-inventory.md`. Once this is in place, moving from test to production means changing variable values, not editing tools. The export has **no** environment variable definitions today (`customizations.xml` holds workflows and connection references only).

## Weakest point first

Environment variables only make test → prod a one-time change if there are **two environments**. If COL runs in a single Power Platform environment, changing a value moves every user, the test pane included, to production at once. You can't keep testing after go-live without sending real emails. Recommendation: a separate production environment, with the solution exported as **managed** and imported there with production values. If that isn't possible before the pilot, add `cr6db_COL_EnvironmentLabel` (below) so test traffic is at least labelled.

Second weakest point: whether a Copilot Studio **connector tool** input accepts an environment variable reference. Text inputs set by a Power Fx formula (`=Env.<schema name>`) work in current Copilot Studio builds. The SharePoint site and list inputs of *Create item* are bound at design time to a specific list's columns, though, and a formula may not rebind them. **Verify in the tenant before relying on it.** The fallback, which this spec recommends for SharePoint anyway, is to move the write into a Power Automate flow. Data-source environment variables are fully supported there.

## Variables

Publisher prefix `cr6db_` matches the existing solution. Set the **Default value** to the test value and give no Current value in the solution. In production, set the Current value at import (see "Steps").

| Schema name | Display name | Type | Test (default) value | Production value | Consumed by |
|---|---|---|---|---|---|
| `cr6db_COL_ProcurementSite` | COL – Procurement SharePoint site | Data source → SharePoint site | Procurement site URL | `<PROD_SITE_URL>` | *Create item*, *Create file* (or the flows that replace them), *Send requisition email with attachment* flow, *Notify Contract review* flow |
| `cr6db_COL_PORequestList` | COL – PO Create Request list | Data source → SharePoint list (parent: `cr6db_COL_ProcurementSite`) | `c70f4e69-8ecd-4fd6-992f-a18fc69a162b` | `<PROD_PO_CREATE_REQUEST_LIST_GUID>` | *Create item* |
| `cr6db_COL_AttachmentFolder` | COL – attachment folder path | Text | `/Procurement Forms/PO Create Request/Pathway Agent attachment test` | `<PROD_ATTACHMENT_FOLDER_PATH>` | *Create file*, both flows (`Get file content using path`) |
| `cr6db_COL_FacilitiesMailbox` | COL – Facilities mailbox | Text | test mailbox (shared test inbox, not a person) | Facilities mailbox | *Send requisition email with attachment* flow (or *Email Facilities request* if kept) |
| `cr6db_COL_ContractReviewMailbox` | COL – contract review mailbox | Text | test mailbox | P2P Shared Services mailbox | *Notify Contract review* flow |
| `cr6db_S2C_ISProcurementMailbox` | S2C – IS Procurement mailbox | Text | test mailbox | IS Procurement mailbox | *Send IS Procurement Email* |
| `cr6db_S2C_BSProcurementMailbox` | S2C – Business Services Procurement mailbox | Text | test mailbox | Business Services Procurement mailbox | *Send BS Procurement Email* |
| `cr6db_COL_EnvironmentLabel` | Agents – environment label | Text | `TEST` | `PROD` | Every send. Subject prefix `[TEST] ` when the value is not `PROD`. |

Not variables (on purpose):
- **Links** (forms, portals, policies) stay in the Procurement Links Reference. They are knowledge the model quotes, not tool configuration, and procurement owns them (D6).
- **Instruction text that names mailboxes** (S2C BEFORE SENDING, policy mailbox). Instructions can't read variables. Either delete the `To:` lines from the S2C instructions (the tool decides the recipient) or keep them as documentation and update them with the variable.
- **Test mailbox:** use a shared test mailbox, not the owner's personal address. Test sends then don't depend on one person, and nobody's inbox ends up in the solution.

## Where each variable plugs in

### Flows (native support, do these first)

1. **Send requisition email with attachment** and **Notify Contract review**:
   - `Get file content using path` → Site Address: *Enter custom value* → pick `cr6db_COL_ProcurementSite` from the Environment variables group of dynamic content.
   - File Path: `@{parameters('cr6db_COL_AttachmentFolder (cr6db_COL_AttachmentFolder)')}/@{triggerBody()['text']}`. Pick the variable from dynamic content; don't type the expression by hand.
   - `Send an email (V2)` → To: the mailbox variable (`cr6db_COL_FacilitiesMailbox` or `cr6db_COL_ContractReviewMailbox`).
   - Subject: `@{if(equals(<EnvironmentLabel>,'PROD'),'','[TEST] ')}@{triggerBody()['text_2']}`.
   - **Remove the `Emailto` (`text_1`) trigger input.** The recipient then lives only in the flow and can't be set by the agent, even if someone later switches the tool input from manual to automatic. Remove the matching input from both COL tool definitions and refresh the tool.
2. In *Notify Contract review*, make the Phase 2.3 fix in the same edit: put the attachment send inside the "has file" branch, and add a `Respond to the agent` step that returns success or failure in both branches.

### Copilot Studio tools

3. **S2C send tools** (`To` input): set the input to a formula, `=Env.cr6db_S2C_ISProcurementMailbox` or `=Env.cr6db_S2C_BSProcurementMailbox`. Test with one send. If the tool won't accept or resolve the formula, replace each tool with a small flow (inputs: subject, body; recipient from the variable), the same pattern as step 1.
4. **Create file** (`dataset`, `folderPath`): try formulas `=Env.cr6db_COL_ProcurementSite` and `=Env.cr6db_COL_AttachmentFolder`. Recommended instead: replace it with a flow *Save supporting document* (input: file, file name; output: saved file name and path). The flow then fixes the order of operations (save first, plan Phase 2.2) and returns the exact name the email flow needs.
5. **Create item** (`dataset`, `table`): **replace it with a flow** *Create PO request item*. Inputs are the mapped fields. Site and list come from the data-source variables, and the flow returns the item ID and link. Reasons: the connector tool's column schema is bound to the test list, so a formula can't change the list safely. The flow also gives a place for the duplicate check the Phase 5 build order wants, and for returning a clean success/failure.
6. Set "ask the user before running" on every replacement flow tool (plan Phase 1).

## Steps to add the variables to the solution

1. make.powerapps.com → select the dev environment → **Solutions** → open the solution that contains COL (`ProcurementPathwayAssistant`).
2. **New → More → Environment variable**. Create each row in the table above: display name, schema name, data type, default value. For the two data-source variables, choose Data type *Data source*, Connector *SharePoint*, the SharePoint connection reference, then the site (and for the list, its parent site variable).
3. Leave **Current value** empty. If the designer created one, open the variable and choose *Remove from this solution* on the current value. Otherwise the dev value travels with the export and overrides prod.
4. Edit the flows (steps 1–2 above). Save, turn off, turn on.
5. Edit the agents' tools (steps 3–6). Publish COL and S2C.
6. Test in dev: confirm each send reaches the test mailbox with a `[TEST]` prefix and each file lands in the test folder.
7. **Export as managed.** Generate a deployment settings file (`pac solution create-settings --solution-zip <zip> --settings-file prod.settings.json`), fill in the production values and the prod connection IDs, then import into the production environment with it, or enter the values in the import wizard's environment variable step.
8. In production: map connection references to prod connections. Confirm no variable shows the test value: Solutions → Default solution → Environment variables → each one's *Current value*.
9. Run the smoke test in `test-to-production-inventory.md` section 6.

## Rollback

- Unmanaged single-environment case: set each Current value back to the test value and republish. This also returns pilot users to test destinations. Tell them.
- Managed case: re-import the previous managed version, or remove the managed solution. **Don't** re-import the original unmanaged `.zip` over a solution that has variables. It overwrites the tool changes, and the hard-coded test values come back.
