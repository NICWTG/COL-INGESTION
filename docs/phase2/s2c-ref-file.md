# S2C REF file ("Procurement Intake Reference"): draft

Status: draft for the REF owner (D6: Procurement / agent owner). The data is in `s2c-ref-file.csv`, one row per allowed answer. Upload it to **S2C Agent (standard) → Knowledge**, and name it so the instructions' reference "Procurement Intake Reference (REF)" matches.

## 1. How this was built, and why to treat it as partial

- **Source:** the *Procurement Request Form* spreadsheet in S2C's knowledge, plus the S2C v2 instructions. Nothing else.
- **That spreadsheet is a response export, not the form definition.** It has 52 submissions. It shows which answers people **chose**, not which answers the form **offers**. Any option nobody picked is missing. For example, the licence bands jump from "26–100" to "501–1,000", so "101–500" almost certainly exists but isn't listed. Status column values:
  - **Confirmed**: the set is closed and both sources agree (e.g. Q6, Q12, Q20, Q21).
  - **Partial: full choice list TBC**: values are real but the list may be incomplete.
  - **Free text**: no allowed list.
  - **TBC**: no usable source.
- **To finish it:** open the Microsoft Form in edit mode (link in the Procurement Links Reference) and copy each choice list. That takes about 20 minutes and replaces all the "Partial" rows. I could not open the form from here.
- **Removed from the observed values:** answers that are clearly someone's "Other" free text ("EY - …", "Global Data Source", "Event", "Team entertainment", "Talent", "People and Culture"). They're named in the Notes column so the owner can check.

## 2. Question map

S2C says "Q numbers match the form". **They don't.** The form has 53 questions; S2C keeps 27 and renumbers them. Mapping used:

| S2C | Form question (spreadsheet column) | Status |
|---|---|---|
| Q1 | Department / Business Unit | Partial |
| Q2 | What Wisetech entity is this for? | **TBC**: form answers are "Option 1/2/3", "Wisetech AUS", "Wisetech Global Ltd" |
| Q3 | Manager / Approving Manager Name | Free text |
| Q4 | What type of request are you submitting? | Partial |
| Q5 | Provide a detailed description of the business need… | Free text |
| Q6 | Which procurement category does your request fall under? | Confirmed |
| Q7 | What is the specific sub-category of your IS request? | Partial |
| Q8 | What is the deployment / hosting model? | Partial |
| Q9 | How many users or licenses are required? | Partial (missing bands) |
| Q10 | Primary purpose of this IS request | Partial |
| Q11 | Has the Information Services (IT) team reviewed and endorsed this request? | Partial |
| Q12 | Will this solution process, store or transmit personal data (PII)? | Confirmed |
| Q13 | What contract / subscription term is required? | Partial |
| Q14 | What is the specific sub-category of your Business Services request? | Partial |
| Q15 | What is the estimated duration of the engagement? | Partial |
| Q16 | Does this engagement require on-site access to WiseTech premises? | Partial |
| Q17 | What is the preferred invoicing currency? | Partial |
| Q18 | What is the estimated total contract value…? $AUD | Partial (no band above $5m seen) |
| Q19 | What is the required start or go-live date? | Free text (date) |
| Q20 | What is the priority of this request? | Confirmed |
| Q21 | Do you have a preferred supplier in mind? | Confirmed |
| Q22 | Preferred Supplier Name | Free text |
| Q23 | Has this supplier been engaged by WiseTech previously? | Partial (+ S2C's "Not applicable (open to market)") |
| Q24 | Supplier Contact Name (if known) | Free text |
| Q25 | Supplier Contact Email (if known) | Free text |
| Q26 | Is there any other relevant context or information for Procurement? | Free text |
| Q27 | Please upload any supporting documents | Free text (file names) |

**Q2 options for the owner.** The form's entity answers are unusable. Two choices:
1. Use the D365 legal entity names (17, listed in `sharepoint-list-changes.md` section 2). They match what COL writes, but requesters may not know their legal entity.
2. Ask the requester for their country and office, and let Procurement map it. This is simpler for requesters but loses consistency with COL.

Recommendation: option 1, because S2C's rule "if the wording could match more than one entity, ask which" only works against a defined list. Leave Q2 as TBC until the owner picks.

**Form questions S2C drops.** 26 form questions have no S2C equivalent, including data classification, integration requirements, data residency, budget approval status, expenditure type (CAPEX/OPEX), whether a SoW or contract is needed, InfoSec risk assessment, insurance, and whether the supplier is onboarded in D365. Procurement should confirm it is happy to lose these. Some were sparse (budget approval was answered in 9 of 52), but data residency and InfoSec matter for new IS software, which D3 now sends to S2C.

## 3. Email body format: recommendation

**Use HTML: one table per summary group, columns Q | Question | Answer.**

Why this one rather than the plain "Q#. Question: Answer" lines the send tools currently ask for:
- **The plain format breaks.** *Send an email (V2)* sends an HTML body by default. Plain lines separated by newlines run together into one paragraph unless the model adds `<br>` tags. The COL requisition flow already works around this with `replace(..., '%0A', '<br>')`; the S2C tools have no flow to do that.
- **It is what the S2C instructions already say**, so only the two tool body descriptions change (text in `tool-descriptions.md`). There's no instruction edit and less chance of the two fighting.
- **Keeping a Q column** means the Q number survives if the mailbox team later parses the emails, or if a later version writes to a list.

Risk: the model writes the HTML, so a malformed table is possible. Check 10 sent emails in Phase 3. If they break, move the send into a small flow that builds the table from structured inputs.

## 4. Open items for the REF owner
1. Replace "Partial" rows with the form's full choice lists.
2. Decide Q2 (section 2).
3. Decide whether the REF also carries the IS/BS classification examples (currently only in the instructions). Form responses show tech advisory work, such as two "EY" consulting answers, filed as IS, which the S2C rule says is BS. Expect requesters to disagree with the agent on this.
4. Pick one spelling: "Licence" or "License" (both appear in form answers for on-premise software).
