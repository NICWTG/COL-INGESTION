# D4: who owns the contract check, and what decides P2P vs S2C

Status: **open decision**. v4 instructions keep v3 behaviour behind a marked placeholder (`CONTRACT CHECK [D4 PENDING …]`). Nothing here is applied.

## 1. The conflict

| | Rule |
|---|---|
| Stated rule (plan, D4) | COL owns the contract check. Agreement exists → P2P. No agreement → S2C. |
| What COL does today (v3 and v4 interim) | **Vendor code** decides: vendor in the D365 vendor master → P2P; not → S2C. The contract check runs inside P2P and only triggers a *Contract review* email when nothing matches. The request still goes to P2P. |
| What S2C does | Also checks `08_Contracts` for an existing contract (S2C instructions, ROLE). |

A vendor code shows the vendor was onboarded once. It doesn't show a current agreement covering this scope. So the proxy lets through new scope with old vendors (the risk the rule is meant to close), and the strict rule would block buys that are routine today.

## 2. What the data says

From the knowledge files COL already has. These are rough, because they're snapshots.

- **Vendor master:** 1,380 vendor accounts across 14 entities (4 Nov 2026).
- **Open PO report:** 3,981 lines (24 Nov 2026). 834 lines (21%) are flagged "Small Supplier". Small, repeat suppliers (catering, events, couriers, subscriptions) are the group least likely to have a signed agreement.
- **Contract library:** COL's knowledge has two SharePoint sources, *Supplier contracts matched to Contract Register* and *Supplier contracts **NOT** matched to Contract Register*. The second exists because the register is incomplete. A "no match" result is therefore often a gap in the register, not a missing contract.
- **The list already has a field for this:** *Active Arrangement* (Yes/No) and *Purchases Against Arrangement*. Today the first is hard-coded `false` and the second is unmapped. `sharepoint-list-changes.md` maps them, so the result is recorded whichever option is chosen.

Not measured, and needed before deciding: of the last ~100 P2P requisitions, how many had a contract the agent could find? Phase 3's labelled set should capture this. See section 6.

## 3. Options

### A. Keep the vendor-code proxy (status quo, v4 interim)
Vendor code → P2P. No vendor code → S2C. No contract match → P2P **plus** the contract review email to P2P Shared Services.

- **For:** no change for requesters; P2P Shared Services already receives the referrals.
- **Risks:** new scope with an existing vendor never reaches Procurement before the PO, which is the leak the rule exists to stop. Review emails may pile up with no owner or SLA. Two contract checks (COL and S2C) remain.

### B. Strict rule: agreement → P2P, none → S2C
- **For:** matches the stated policy; one owner (COL).
- **Risks:**
  - **Routine repeat buys get pushed to S2C:** a monthly catering order, a conference ticket, a renewal of a low-value subscription. Requesters face 27 questions for a purchase P2P used to handle in minutes. Procurement mailboxes fill with low-value intakes.
  - **False negatives from an incomplete register** (the NOT-matched source) send requests with real contracts to S2C.
  - **The agent decides on a semantic search** of contract PDFs by supplier name and scope. "Scope matches" is a judgment, and a wrong judgment now changes the pathway instead of just adding an email.
  - Requesters will learn to say "yes, there's a contract", and COL can't verify that.

### C. Tiered rule (recommended)
1. No vendor code for the buying entity → **S2C** (unchanged).
2. Vendor code **and** a matching agreement → **P2P**, *Active Arrangement* = Yes.
3. Vendor code, **no** matching agreement:
   - **New scope** (the requester says it's a different product or service from what the vendor supplies today), **or** total value **above a threshold set by Procurement** → **S2C**.
   - Otherwise (repeat purchase, at or below the threshold) → **P2P**, *Active Arrangement* = No, **and** the contract review email.

- **For:** catches the main leak (new scope or large spend without an agreement) without moving routine buys. Records the result on every item, so the threshold can be tuned with data.
- **Risks:**
  - **Needs a threshold in one currency.** USD would align with approval levels; AUD with S2C bands. That is D5, which is unresolved.
  - **"New scope" rests on the requester's answer.** Mitigation: ask it as a closed question ("Is this the same product or service you already buy from this vendor?"), and let the super user team see it on the item.
  - **Splitting:** requests can be cut to stay under the threshold. The super user review and the open PO report are the control here, not the agent.
  - More rules mean more instruction text, and v4 is close to the 8,000-character limit. The contract section grows by about 200 characters, which must come out of OTHER PATHWAYS.

### D. Record only, route nothing
Contract check result goes on the list item. Routing stays on vendor code. No contract review email; P2P Shared Services filters the list on *Active Arrangement* = No.

- **For:** simplest; removes a flow (and its bug) from the path.
- **Risks:** nobody is prompted. It depends on someone filtering a list weekly, and S2C is never involved, so the stated rule is not met.

## 4. Recommendation

**Option C**, with two preconditions:
1. Procurement sets the threshold and its currency (this unblocks D5 for COL as well).
2. Procurement confirms that S2C stops doing its own `08_Contracts` check when COL hands over. Otherwise the check runs twice and the S2C agent may tell the requester something different. S2C can keep checking for **direct** S2C users who didn't come through COL.

Until both are done, keep **A** (v4 interim) and the mapped *Active Arrangement* column. After two weeks of pilot data, count how many items are Vendor code = yes / Active Arrangement = No, by value. That count is the cost of option B and sets C's threshold.

## 5. Draft instruction text for option C (do not paste until decided)

Replaces the CONTRACT CHECK placeholder in v4 (about 520 characters, roughly 200 more than the placeholder):

```text
CONTRACT CHECK: Ask whether the purchase is covered by a contract, agreement, or statement of work, and check the contract library by supplier name and scope. If one matches, continue on P2P and record it. If none matches, ask: "Is this the same product or service you already buy from this vendor?" If no, or if the total value is above [THRESHOLD, CURRENCY], use S2C HANDOVER. Otherwise continue on P2P, ask for a copy of any agreement, and send the contract review notification after the requisition (see SAVE AND SEND).
```

## 6. What to measure to settle this
Add to the Phase 3 labelled set: for each P2P case, (a) vendor code present, (b) contract library match per COL, (c) contract actually exists per Procurement, (d) same scope as existing purchases, (e) value. That gives the false-negative rate of the contract search (b vs c) and the S2C volume each option would cause.
