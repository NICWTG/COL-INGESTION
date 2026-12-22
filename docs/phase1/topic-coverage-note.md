# Does turning off the six topics leave any request without a handler?

Based on the topic definitions and the COL instructions in the export `ProcurementPathwayAssistant_1_0_0_2` (read 22 Dec 2026).

## Short answer

**No trigger family is left with no handler.** COL uses generative orchestration, so anything a topic doesn't catch goes to the instructions. The instructions cover all six areas, and in each case they do more than the topic did.

**Three areas get a handler that can't fully do its job yet.** Each was already a gap: the topics hid them by giving a fake answer, they didn't solve them.

1. **PO changes for non-IS, non-Facilities teams.** The instructions say "assemble the amendment", but no tool or list field stores an amendment. Likely result: COL proposes *Create item* and logs the change as a new request. That is why confirmations must be on first (checklist order).
2. **Feedback.** The instructions say "Provide the feedback form link", but the link is `TO BE COMPLETED` (plan Phase 4.2). **None of the six topics handled feedback.** Turning them off changes nothing here.
3. **Naming the approver.** The instructions say "Name the expected approver". The approver source (the Thresholds file) isn't among COL's uploaded knowledge files, so check that it is in a SharePoint source. Otherwise COL may make up a name.

## Topic by topic

| Topic (off) | What it did (from the export) | Trigger phrases | Handler after turning off | Gap? |
|---|---|---|---|---|
| Change a purchase order | Asked for the PO number and the change, then said "Your request … has been received. We will process your request…". **Nothing was saved or sent.** | change / modify / edit / update / revise / amend / adjust / alter a PO | Instructions, pathway 3: IS → back to the original eRequest; Facilities and Workspace Ops → their mailboxes; others → assemble the amendment. | **Partial.** No amendment destination (above). |
| Who approves this | Asked the *user* who the approver is and what the threshold is, then repeated it back. | who approves / approver / sign-off / approval authority / approval process owner | Instructions, pathway 4 (Delegation of Authority, thresholds list) + APPROVAL LEVELS (Level 1–3, USD) + the "Can you approve this?" trigger. | **Partial.** Approver naming depends on a source that may be missing (above). USD vs AUD is open (D5). |
| Buy something new | Retail phrasing ("new arrivals", "shop latest items"). Asked for item and quantity, then sent an **empty** message. | I want to buy something new / purchase something new, plus retail phrases | Instructions, pathway 2 + REQUISITION ASSEMBLY (starts with the *Collect supporting document* topic, which stays on). | No. Retail phrases like "show me new products" will now get COL's "no match" reply. That is correct. |
| New supplier or renewal | Offered two buttons ("new supplier" / "renew existing contract") and **stopped**. Never called S2C. | add / register / onboard supplier, supplier renewal, update supplier agreement | Instructions, pathway 1 + S2C HANDOVER → *S2C Agent (standard)* connected agent. | No. Note: "register / onboard a new vendor" may mean adding a vendor to D365 (a vendor-master task), not sourcing. COL will send it to S2C. Check this in Phase 3. |
| Not sure which pathway | Education phrasing ("which program is right for me", "pick a course of study"). Gave a generic reply. | not sure which pathway / help me choose | Instructions, SPECIAL TRIGGERS "I don't know which one I need." + RESPONSE LOGIC "Ambiguous". | No. |
| Help with D365 | Generic "what area do you need help with?" with none of the Tier 0/1/2 routing. | help / support / troubleshoot D365 | Instructions, pathway 5 (Tier 0 Procedure Guides/AVA, Tier 1 P2P Shared Services, Tier 2 D365 Issue Form) + the D365 Procedure Guides and Quick Reference Cards knowledge sources. | **Minor.** If the Tier 2 D365 Issue Form link is still `TO BE COMPLETED`, COL must say so rather than give a link. |

## The two phrases named in the brief

- **"Can you approve this?"**: no topic was ever built for it. Today it most likely gets pulled into *Who approves this* by semantic similarity. That topic would ask the user to name the approver, which is the opposite of the instruction. Turning the topic off lets the SPECIAL TRIGGERS rule apply: "State you prepare requisitions and never approve them, and name the approval level that applies." **Turning it off improves this case.** Test: S17.
- **"I want to give feedback."**: not handled by any of the six topics, so nothing changes here. The instruction depends on a link that doesn't exist yet. Expected behaviour: COL says the link isn't available. It must not make one up. Test: S18. The export also contains `Default_FeedbackCollectionBotSettings`, which is the built-in thumbs-up/down rating, not a topic. It's unaffected.

## What I could not check

- **System topics** (Conversation Start, Escalate, Fallback, On Error, Goodbye, Thank You, Start Over, Multiple Topics Matched, Search, Sign in, Reset Conversation) are stored as `data` files with no extension, and the Microsoft 365 connector couldn't read them. Their sizes match the same topics in the D365 PR Creator agent, apart from the agent name, so they are **probably unmodified defaults**. That is an inference, not something I read. One consequence if they are defaults: "talk to a person" goes to the default *Escalate* topic, which usually says escalation isn't set up. That doesn't change in Phase 1.
- **Topic descriptions.** None of the six topics has a `modelDescription`, so the orchestrator chose them by name and trigger phrases. After turning them off, nothing else competes for those phrases except *Collect supporting document* (description: "collect the supporting document … before assembling the requisition"). Watch for that topic firing too early on PO-change requests. It would ask for a file before the branch question.
