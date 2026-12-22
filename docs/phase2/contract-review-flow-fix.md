# Notify Contract review: flow fix

Status: steps for a person to apply in Power Automate. Based on the exported definition `Workflows/NotifyContractreview-CBF2952D-53AB-F111-AAAB-6045BDC30296.json`.

## 1. What the flow does today

```
Trigger: manual (called from Copilot Studio)
  inputs: FileName (text), Emailto (text_1), EmailSubject (text_2), EmailBody (text_3), all required
│
├─ Condition: triggerBody()['text'] equals ""
│    ├─ Yes: Send an email (V2) 2          ← email WITHOUT attachment
│    └─ No:  Get file content using path   ← reads /Procurement Forms/PO Create Request/Pathway Agent attachment test/<FileName>
│
└─ Send an email (V2)    runAfter: Condition = Succeeded   ← email WITH attachment = body('Get_file_content_using_path')
```

There is no "Respond to the agent" step, so the agent learns nothing about the outcome.

## 2. The bug

| Case | What happens |
|---|---|
| **No file** (FileName empty) | Yes branch sends email 1. The Condition succeeds, so **Send an email (V2)** runs too. Its attachment refers to *Get file content using path*, which was skipped. The action fails, so the run fails **after** an email has already gone. If the agent or user retries, a duplicate email is sent. |
| **File, name correct** | Get file → Condition succeeds → one email with attachment. Works. |
| **File, name wrong** (missing extension, typo) | Get file fails → Condition fails → Send is skipped. Run fails, **no email**, and the agent is not told. |
| **FileName omitted** | The trigger marks FileName as required, so the agent may ask the user for a file name or fail the call instead of passing an empty value, which is what the tool description tells it to do. |

Confirm in Run history (Phase 0 step 3): failed runs where *Send an email (V2) 2* succeeded.

## 3. Target shape

```
Trigger: FileName optional
│
├─ Condition: empty(trim(coalesce(triggerBody()?['text'], '')))  is equal to  true
│    ├─ Yes: Send email without attachment
│    │        └─ Respond to the agent: Status = "success", AttachmentIncluded = "no"
│    └─ No:  Get file content using path
│             └─ Send email with attachment          ← moved here
│                 └─ Respond to the agent: Status = "success", AttachmentIncluded = "yes"
│
└─ Respond to the agent (failure)   runAfter: Condition = Failed, TimedOut
         Status = "failure", Message = <error text>
```

Only one email can be sent per run, and the agent always gets a result.

## 4. Steps

Before you start: Solutions → the solution → *Export* (or keep the original `.zip`, Phase 0). Edit the flow inside the solution, not a copy. The draft "Copy of – Send requisition email" flow is being deleted (Phase 2.6), so don't use it as a base.

1. **Open the flow:** Power Automate → Solutions → *ProcurementPathwayAssistant* → Cloud flows → **Notify Contract review** → Edit.
2. **Make FileName optional:** select the trigger → on the *FileName* input, open the **…** menu → **Make the field optional**. Leave the other three required.
3. **Harden the condition:** open **Condition**. Replace the left value `triggerBody()['text']` and right value `""` with:
   - left: expression `empty(trim(coalesce(triggerBody()?['text'], '')))`
   - operator: **is equal to**
   - right: expression `true`

   This treats a missing, empty or whitespace-only name as "no file".
4. **Rename the actions** so the run history is readable:
   - *Send an email (V2) 2* (Yes branch) → **Send email without attachment**
   - *Send an email (V2)* (after the Condition) → **Send email with attachment**
5. **Move the second send:** drag **Send email with attachment** into the **No** branch, directly **below** *Get file content using path*. (Or: copy it into the No branch with **Copy to my clipboard**, paste it there, then delete the original below the Condition.) Check that its *Attachments Content* still shows `body('Get_file_content_using_path')` and that its "Configure run after" is *Get file content using path: is successful*.
6. **Check nothing is left below the Condition** except what you add in step 9.
7. **Add the success response (Yes branch):** below *Send email without attachment* → **+ New step** → search "Respond to the agent" (Copilot Studio connector; older environments show it as "Return value(s) to Power Virtual Agents"). Add outputs:
   - Text `Status` = `success`
   - Text `AttachmentIncluded` = `no`
   - Text `Message` = `Contract review notification sent without attachment.`
8. **Add the success response (No branch):** same action below *Send email with attachment*, with `AttachmentIncluded` = `yes` and Message `Contract review notification sent with attachment.`

   The output names and types must be identical in every Respond action, or the flow won't save.
9. **Add the failure response:** below the Condition (outside both branches) → **+ New step** → *Respond to the agent* → outputs `Status` = `failure`, `AttachmentIncluded` = `no`, `Message` = expression:
   ```
   concat('Contract review notification failed: ', coalesce(outputs('Get_file_content_using_path')?['body']?['message'], outputs('Send_email_with_attachment')?['body']?['message'], outputs('Send_email_without_attachment')?['body']?['message'], 'unknown error'))
   ```
   (Use the action names exactly as renamed in step 4, with spaces replaced by underscores. If the expression editor rejects a reference, use the plain text `Contract review notification failed.` instead.)

   Then on this action → **…** → **Configure run after** → untick *is successful*; tick **has failed** and **has timed out** for *Condition*.
10. **Save.** Test from the COL test pane (step 12), not with the flow's own Test button, because the trigger expects a call from the agent.
11. **Refresh the tool in Copilot Studio:** COL → Tools → *Notify Contract review* → open → refresh the flow (or remove and re-add it) so the three outputs appear. Then paste the new description from `tool-descriptions.md`.
12. **Test cases** (recipient is still the test address):

| Test | Expected |
|---|---|
| Valid file name that exists in the attachment folder | 1 email with attachment; agent gets Status `success`, AttachmentIncluded `yes` |
| Empty file name | 1 email without attachment; run **succeeds**; Status `success`, AttachmentIncluded `no` |
| File name that doesn't exist | 0 emails; run shows failure branch; agent gets Status `failure`; COL tells the requester it was not sent |

Copilot Studio waits a limited time for a flow's response (around 100 seconds; check the current limit). These steps are quick, so it shouldn't be a problem, but don't add approvals or delays to this flow.

## 5. Section B: Send requisition email with attachment (same pattern)

`Workflows/Sendrequisitionemailwithattachment-004D22C9-….json` has the same weaknesses in a simpler form: *Get file content using path* → *Send an email (V2)*, no condition and no response. With no file or a wrong name, the run fails, no email is sent, and the agent isn't told. With *Email Facilities request* deleted, this is now the only Facilities path.

Minimum fix: add the two Respond actions from steps 7–9 (success after the send; failure with run-after *has failed / has timed out* on the send and the get-file step). Then refresh the tool and use the description in `tool-descriptions.md`.

Optional: add the same empty-file Condition so Facilities requests without a document can still be sent. v4 instructions require a supporting document anyway, so this can wait.

## 6. Not in scope here
- The recipient (`Emailto`) is fixed in the tool to the test address. Phase 4 switches it, ideally to an environment variable.
- The folder path is hard-coded to the *test* attachment folder in both flows. Phase 4 must change it in **both** flows and in *Create file*, or the flows will look for files in the wrong place.
