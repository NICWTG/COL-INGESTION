# Phase 0.3: check the *Notify Contract review* flow run history

Goal: confirm or rule out the bug in `copilot-studio-review.md` finding 3 **before** Phase 2 changes the flow. Record what you see. Change nothing.

Who: the agent owner, or anyone who is an owner or co-owner of the flow in the solution's environment. Time: about 20 minutes.

## 1. What the flow does (read from the export)

Source: `Workflows/NotifyContractreview-CBF2952D-….json` in the export.

Inputs from the agent: `FileName` (`text`), `Emailto` (`text_1`), `EmailSubject` (`text_2`), `EmailBody` (`text_3`). All four are marked required. `Emailto` is fixed in the COL tool configuration to the test mailbox.

```
Trigger (Run a flow from Copilot)
└─ Condition: FileName equals ""
   ├─ True  → Send_an_email_(V2)_2        (no attachment)          ← email #1
   └─ False → Get_file_content_using_path (test attachment folder)
Send_an_email_(V2)   runAfter: Condition = Succeeded                ← email #2
   Attachment Name = FileName, ContentBytes = body('Get_file_content_using_path')
```

`Send_an_email_(V2)` sits **outside** the condition, so it runs on both branches.

There is **no "Respond to the agent" action** in the export. The agent is never told whether the notification went.

## 2. Expected run signatures

| # | Case | What the run should look like | Emails to the test mailbox |
|---|---|---|---|
| A | **No file** (`FileName` = "") — the path the COL instructions tell the agent to use | Condition: True branch green, `Send_an_email_(V2)_2` green. Then `Send_an_email_(V2)` **red**, error about `Get_file_content_using_path` (it was skipped, so its body cannot be read; expect an `InvalidTemplate` style message). Run status **Failed**. | 1 (no attachment), then the run fails |
| A′ | No file, if the platform reads the skipped body as empty instead of failing | Both send steps green. Run **Succeeded**. | **2**: one without attachment, one with an empty or broken attachment named "" |
| B | **Placeholder instead of empty** (the model passed "none", "N/A", "not provided" etc.) | Condition: False branch. `Get_file_content_using_path` **red** (404, file not found). `Send_an_email_(V2)` **Skipped**. Run **Failed**. | **0**, and the agent was never told |
| C | **File name given, file present** | False branch, `Get_file_content_using_path` green, `Send_an_email_(V2)` green. Run **Succeeded**. | 1 with attachment (correct) |
| D | **File name given, file not in the folder** (wrong name, saved to another folder, or the save step had not run yet) | As B: get-file red, send skipped, run Failed. | 0 |
| E | **Duplicate**: two or more runs within a few minutes with the same subject | Usually an A or B run followed by a retry from the agent. | 2 or more for one request |

A and A′ are the bug in the review. B and D are the same root cause seen from the other side: a failed run that sends nothing and says nothing. B was not in the review; look for it.

## 3. Click by click

1. Open **make.powerautomate.com**. Top right, **Environment**: pick the environment that holds the *Procurement Pathway Assistant* solution (the same one Copilot Studio uses).
2. Left menu: **Solutions** → open the solution → **Cloud flows** → **Notify Contract review**. (Flows inside a solution are not always listed under *My flows*.)
   - Do **not** open *Copy of – Send requisition email…*; that is the draft flow.
3. On the flow's details page, check the **Owners** panel. If you are not listed, ask the agent owner to add you as co-owner, or to do the check themselves. Without ownership the run history is empty or hidden.
4. Note the date of the oldest run shown in **28-day run history**. Power Automate keeps run history for a limited period (28 days by default). **An empty history does not prove there is no bug.** If it is empty, go to section 4.
5. Select **All runs**. Add the **Status** column if hidden. Sort by **Start** time.
6. For each run in the window (or the last 20 if there are many):
   1. Open it. The run view shows each action as green (succeeded), red (failed) or grey (skipped).
   2. Expand the **trigger** → **Show raw outputs** (or **Outputs**). Note `text` (FileName). Is it empty, a real file name, or a placeholder?
   3. Expand **Condition**: which branch ran (True or False)?
   4. Note the status of `Send_an_email_(V2)_2`, `Get_file_content_using_path` and `Send_an_email_(V2)`.
   5. On any red action, open it and copy the **error code and first line of the message** into the table. Don't copy the email body (it may hold supplier or requester details).
   6. Match the run to a signature in section 2.
7. Look for **duplicates**: two or more runs within about 5 minutes with the same `text_2` (subject). Record them as signature E, with both run times.
8. In the **test mailbox's** Sent Items (the flow sends from the connection owner's mailbox, because `runtimeSource` is *invoker*), search the subject of two or three failed runs. Count how many emails actually went for each. This is the only way to tell A from A′.
9. Optional, for context: in Copilot Studio → COL → **Activity** (or Analytics → Sessions), find the conversation at the same time and see what COL told the user after a failed run. Did it say "sent"?

## 4. If the history is empty or too old: controlled test

Safe only while every recipient is still the test mailbox (true in the export). Re-check that before you start.

1. Copilot Studio → COL → **Test** pane. Start a P2P requisition for a known supplier with no contract in the library. Say you have no copy of the contract. → expect **A** (or A′).
2. New test conversation. Same, but when asked for the file answer "I don't have one, put N/A". → watch for **B**.
3. New test conversation. Attach a small dummy PDF as the contract copy. → expect **C**.
4. After each test, go back to section 3 step 6 and record the run.
5. Do not repeat a test that failed to "see if it works now". Each attempt sends real email to the test mailbox and muddies the duplicate count.

## 5. Findings

| Run start (UTC) | Run status | `FileName` value (empty / real / placeholder) | Branch | `…V2_2` | Get file | `…V2` | Error code / first line | Emails counted | Signature (A–E) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
| | | | | | | | | | | |
| | | | | | | | | | | |
| | | | | | | | | | | |
| | | | | | | | | | | |

Summary (fill after the table):

| Question | Answer |
|---|---|
| Oldest run in history (date) | |
| Total runs inspected | |
| Runs with no file (A or A′) | |
| …of which Failed after email #1 (A) | |
| …of which sent two emails (A′) | |
| Placeholder file names (B) | |
| File not found (D) | |
| Duplicate groups (E) | |
| Did COL tell the user "sent" after a failed run? | |
| Bug confirmed? (yes / no / not enough data) | |
| Checked by (role), date | |

## 6. What the result changes

- **A, A′ or E seen:** the bug is confirmed. Phase 2 step 3 goes ahead as written.
- **B or D seen:** the Phase 2 fix must also (a) treat blank, "N/A", "none" etc. as no file, or have COL pass a true empty value, and (b) add a failure path (*Configure run after* → *has failed*) that returns an error to the agent. Moving the send into the branch alone does not fix B or D.
- **Only C seen, or no runs:** the no-file path is untested, not proven safe. Run section 4 before Phase 2.
- In every case the flow needs a **Respond to the agent** action on each branch, so COL can stop claiming success it cannot see. Plan Phase 2 step 3 already says "return success or failure"; this is how.
