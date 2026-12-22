# Decision D5: USD approval levels vs AUD value bands

For: Finance and Procurement. Decision owner: **[to be named]**. Needed before: Phase 3 retest (week 2).

## The problem

- **COL** states the expected approval level on every P2P requisition. Its instructions say: *"APPROVAL LEVELS, USD EQUIVALENT: Level 1 up to 25,000. Level 2 above 25,000 to 100,000. Level 3 above 100,000."* They do not say which rate to use, where it comes from, or what to do with AUD, EUR or GBP quotes. COL is also told *"never invent a threshold"*. In practice it has to convert with whatever rate the model assumes.
- **S2C Standard** records Q18, the estimated contract value, **in AUD, as a band**. It is told *"never convert with your own rates"* and *"do not tell users which approval level… their request will follow"*. So S2C bands are intake data for Procurement, not approval thresholds.
- The two agents therefore follow opposite rules on conversion, and nothing links a USD level to an AUD band.

S2C Q18 bands, as recorded in the Procurement Request Form responses in the export (the REF file that should hold the official list is missing, so confirm against the form definition):

| Q18 band (AUD) | Where it falls against COL levels, for **any** AUD→USD rate between 0.50 and 1.00 |
|---|---|
| Under 10,000 | L1 |
| 10,001–25,000 | L1 |
| 25,001–50,000 | **Straddles L1 / L2** |
| 50,001–100,000 | L2 |
| 100,001–250,000 | **Straddles L2 / L3** |
| 250,001–500,000 | L3 |
| 500,001–1,000,000 | L3 |
| 1,000,001–5,000,000 | L3 |
| Unknown / To Be Determined | — |

No rate is assumed above; the straddles hold across the whole 0.50–1.00 range. A band alone can never give an approval level for two of the eight bands.

## Check this first

**The band edges at 25,000 and 100,000 match the USD approval limits exactly, but in AUD.** That is either deliberate (bands chosen to look familiar) or a sign that one of the two currency labels is wrong. Before choosing an option, Finance should confirm from the Delegation of Authority and the Approval Thresholds file (D2) which currency the approval limits are set in. If the DoA is actually in AUD, D5 goes away: fix the COL instruction and stop.

Also note that about 38% of form responses in the export picked a non-AUD invoicing currency (USD, EUR, GBP). Many rows are test data, so treat this as a sign the problem is real, not as a measure of it.

## Options

| | Option | How it works | Main risk |
|---|---|---|---|
| 1 | **Convert the amount, compare after conversion** (closest to today's wording) | Finance publishes a rate table (for example monthly, in the Procurement SharePoint site). COL reads the rate for the quote currency, converts to USD and compares with 25k / 100k. | The model does the arithmetic. A wrong or stale rate near a limit gives the wrong level. Needs a named owner to refresh the table, or COL silently uses an old rate. |
| 2 | **Single reporting currency AUD** | Finance re-expresses the approval limits in AUD (a DoA change). COL and S2C both work in AUD. | A governance change to the DoA, not an agent fix. Slow. If the group DoA stays in USD, the AUD figures drift from it as rates move. |
| 3 | **Convert the limits, compare before conversion** | Finance publishes the L1/L2 limits in each invoicing currency (AUD, USD, EUR, GBP), refreshed on a fixed cycle (for example quarterly). COL compares the quote in its own currency against that row. Any value within ±10% of a limit is labelled **Needs check** and goes to the super user. | Limits are wrong between refreshes when rates move sharply; the ±10% margin covers normal moves. Someone in Finance owns the table. |

In every option S2C keeps Q18 in AUD as intake data and continues not to state approval levels. Do not try to derive an approval level from a Q18 band.

## Recommendation

**Option 3**, after the currency check above.

- It removes arithmetic and rates from the model. COL only looks up a row and compares two numbers in the same currency, which a tool can enforce later (Phase 5 could add it to `validate_dimensions` or a small `approval_level` operation).
- Finance owns the numbers in a file it controls, which fits *"never invent a threshold"*.
- The ±10% "Needs check" band makes the agent honest about rate uncertainty instead of hiding it.
- It needs no DoA change.

Weakest part of this recommendation: it depends on Finance actually refreshing the table. If there is no named owner and a refresh date in the file itself, choose option 1 with a rate source Finance already maintains (for example the D365 exchange rate table), and accept the arithmetic risk.

## What the decision owner needs to give

1. The currency of the approval limits in the DoA / Thresholds file.
2. The chosen option.
3. For option 1 or 3: the file location, its owner, refresh cycle, and the currencies it covers.
4. The near-limit margin (default proposal ±10%).

Then the agent owner updates the COL approval-level instruction (Phase 2) and adds a test case per straddling band to the Phase 3 set.
