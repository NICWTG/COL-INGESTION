# Tool descriptions aligned with COL v4

Paste each description into the tool's **Description** field (Tools → tool → Details). The model reads these to decide when to call a tool, so they must say the same thing as `col-instructions-v4.md`. Where an input description changes, it is listed under the tool.

Current text is from the solution export. Recipients stay as configured (test address) until Phase 4.

## COL

### Create item (SharePoint)
Current: *"Creates a purchase request in the PO Create Req Pathway Agent test for Finance and other D365-supported teams. Use only after the requester has confirmed the request summary. Do not use for Information Services, Facilities, or Workspace Operations requests."*

New:
> Creates one purchase requisition draft in the PO Create Request list for Finance and other D365-supported teams. Use only after the requester has explicitly confirmed the summary and only after Create file has saved the supporting document; pass that saved file name. Requires a D365 vendor code for the buying entity: never call it without one. Call it once per confirmed request. Never use it for Information Services, Facilities, Workspace Operations, or Source to Contract requests.

Input descriptions: see `sharepoint-list-changes.md` section 3.

### Create file (SharePoint)
Current: *"…Use whenever the requester has provided a file, after creating the list item or sending the email. Do not use for Information Services requests."*

New:
> Saves the requester's supporting document (quote, invoice, contract or statement of work) to the procurement attachments folder. Use for Procure to Pay requests (Finance and D365-supported teams, and Facilities) after the requester confirms the summary and before Create item or Send requisition email with attachment. Also use it to save an agreement copy before Notify Contract review. Returns the saved file name: pass that exact name, with its extension, to the next tool. Never use it for Information Services or Source to Contract requests.

Input `name`:
> File name: vendor name, then the quote or invoice number from the document, then the original extension, e.g. "Acme Pty Ltd - Q12345.pdf". Use only letters, numbers, spaces, hyphens and dots.

(The extension matters: both flows read the file back by exact name.)

### Send requisition email with attachment (flow)
Current: *"Sends the purchase requisition email to the Facilities team with the supporting document attached. Use only for facilities requests. FileName must be the exact name of the file that was just saved to SharePoint, including its file extension."*

New:
> Emails a confirmed Facilities purchase requisition to the Facilities team with the saved supporting document attached. Use only for Facilities requests, only after the requester confirmed the summary, and only after Create file succeeded. FileName must be the exact name Create file returned, including the extension. Call it once. If it reports failure, tell the requester it was not sent and give the Facilities mailbox from the Procurement Links Reference.

Input `text_3` (EmailBody), unchanged list plus approval fields:
> Requisition details, one per line: Buying entity; Vendor name and D365 vendor code; Procurement category; Description; Quantity, unit price, total value and currency; Business unit; Cost center and the deciding Framework step; Activity code 999999; Goods receipt answer; Approval level and expected approver; Contract check result.

### Notify Contract review (flow)
Current: *"Notifies P2P Shared Services that a purchase requisition has no matching contract and requires contract review. Use only after the requester has confirmed no contract can be located. If the requester provided a copy of the agreement, pass its file name. If they did not, leave the file name empty."*

New:
> Notifies P2P Shared Services that a confirmed purchase requisition has no matching contract in the contract library and needs contract review. Use only after Create item or Send requisition email with attachment has succeeded for the same request, and only when the contract check found no match. If the requester provided an agreement copy, pass the exact file name Create file returned for it; otherwise pass an empty file name. Call it once. It returns Status "success" or "failure"; on failure tell the requester the notification was not sent.

(The "returns Status" sentence becomes true only after `contract-review-flow-fix.md` is applied. Don't paste it before then.)

Input descriptions: EmailSubject `Contract review - {Vendor name} - {Requester name}`; EmailBody `Vendor name and code, buying entity, description, total value and currency, and what the requester said about any contract.`

### S2C Agent (standard) (connected agent)
Current: *"Use when the requester wants to source something new, change or renew a contract, or buy from a supplier that is not in the D365 vendor master. Requests details and sends them to the procurement team. Do not use for suppliers already in D365."*

New:
> Hands the conversation to the S2C agent, which collects the Procurement Request Form answers and emails them to the IS or Business Services procurement team. Use when the requester wants to source something new or change or renew a contract; when the request is new Information Services software from a vendor not in the D365 vendor master for the buying entity; or when the vendor has no exact match and the requester declined any near match. Do not use for Information Services purchases from existing vendors, for changes to an existing purchase order, or after a failed vendor lookup.

(Removed "Do not use for suppliers already in D365": renewals and contract changes with existing suppliers belong in S2C.)

### Email Facilities request (Outlook)
**Delete.** Its description ("Do this step before the file is shared to SharePoint") and fixed reply contradict v4.

### Work IQ SharePoint MCP (preview)
Recommendation: **turn it off** in COL. It is a preview connector with no description of when to use it, and COL's SharePoint knowledge sources already cover the contract library and procedure guides. If you keep it:
> Searches Procurement SharePoint content (contract library, procedure guides) when the knowledge sources do not answer. Read only. Never use it to create, edit or share files.

### Collect supporting document (topic)
Current: *"Use this topic to collect the supporting document for a purchase requisition… Use it before assembling the requisition."*

New:
> Asks the requester to upload the supporting document (quote, invoice, contract or statement of work) and stores it for Create file. Use it once per Procure to Pay requisition, before assembling the summary. Never use it for Information Services or Source to Contract requests.

## S2C Standard

Both send tools today have the default description "This operation sends an email message." and a body description that asks for plain lines, while the instructions ask for HTML tables. The recommended format (HTML table) is explained in `s2c-ref-file.md` section 3. The bodies below use it.

### Send IS Procurement Email
> Sends the confirmed S2C intake to the Information Services procurement team. Use only when the confirmed Q6 category is Information Services, and only after the requester explicitly confirmed the full summary. Call it once per request. Never use it for Business Services. If it fails, say the request was not sent and give the IS procurement mailbox; retry at most once.

Input `Subject`: `Procurement Request | IS | [Q2 entity] | [Q4 request type] | [requester name]`

Input `Body`:
> HTML only. First a paragraph with the requester's name and email. Then one table per summary group (Requester, Description, Category, IS pathway, Financial and timeline, Supplier, Supporting information) with columns Q, Question, Answer and one row per question Q1–Q27 on the IS pathway. Use the REF file's exact wording for answers. Keep "Not provided" gaps and document-source marks such as "(from Quote.pdf)". For Q27, list the file names.

### Send BS Procurement Email
> Sends the confirmed S2C intake to the Business Services procurement team. Use only when the confirmed Q6 category is Business Services, and only after the requester explicitly confirmed the full summary. Call it once per request. Never use it for Information Services. If it fails, say the request was not sent and give the Business Services procurement mailbox; retry at most once.

Input `Subject`: `Procurement Request | Business Services | [Q2 entity] | [Q4 request type] | [requester name]`

Input `Body`: same as IS, with the BS pathway group and Q14–Q16 instead of Q7–Q13.

### S2C issues these descriptions can't fix
1. **No attachments.** Neither send tool has an Attachments input, but the S2C instructions say "Attach any Q27 files". Either add the Attachments input (and decide where the file comes from in a connected-agent call), or change the instruction to "list Q27 file names". The bodies above assume the second.
2. **Subject wording differs.** The instructions say "IS or Business Services"; the BS tool already says "Business Services". The subjects above follow the tools.
3. **Duplicated OPENING section** in the S2C instructions (Phase 1 item) is still there in the export.
