# Check service: hosting options

Status: design. Date: 22 Dec 2026. Claude platform facts were checked against Anthropic's current API reference on that date; prices and availability change, so re-check them before any purchase decision.

## 1. Starting point

- **COL already runs on Claude.** The export shows both agents on Claude Opus 4.8 inside Copilot Studio (`copilot-studio-review.md`). The conversation, the judgement calls and the wording are already done by a Claude model.
- The five operations in `check-service-spec.md` are **deterministic**: look up, compare, hash, write, send. None of them needs a language model to give the right answer. The only possible exceptions are fuzzy vendor names and parts of the Cost Centre Decision Framework that may be judgement calls.
- The point of the service is to take decisions **away** from a model so they are repeatable and testable. Putting a second model inside it works against that.

## 2. Options

| | 0. Power Platform only | 1. Azure Functions, no LLM | 2. Azure Container Apps, no LLM | 3. Option 1 or 2 plus a Claude call |
|---|---|---|---|---|
| What it is | Power Automate flows as Copilot Studio tools, using the Dynamics 365 Finance and Operations connector to read D365 | A small HTTP API on the Functions **Flex Consumption** plan, exposed through a custom connector | The same API in a container on Container Apps (consumption profile, scale to zero) | Options 1/2, with one or two operations calling Claude through Microsoft Foundry |
| New platform to run | None | Functions app, Key Vault, App Insights | Container registry, Container Apps environment, Key Vault, App Insights | As option 1 or 2, plus a Foundry Claude deployment |
| D365 read | Connector, under a connection identity | Read-only service identity (managed identity or app registration) | Same as option 1 | Same as option 1 |
| Unit-testable logic | Poor. Flow logic is hard to version, diff and unit test | Good | Good | Good for the code, **not** for the model step (needs an eval set) |
| Duplicate check, hashing, signed tokens | Awkward. Possible with expressions and a unique list column, but fragile | Straightforward | Straightforward | Straightforward |
| Cold start | n/a | Small. Flex Consumption can keep one instance always ready | Seconds from zero unless `minReplicas = 1` | Adds model latency on top: typically seconds per call |
| Run cost (pilot scale, a few hundred calls a day) | Within existing Power Platform licensing, subject to request limits | Very low | Low (more if one replica is kept warm) | Low. Tokens are cheap at this volume (section 4); the cost is governance, not money |
| Ownership | Power Platform makers (same as today) | Needs a developer and an Azure owner | Needs a developer and a container/Azure owner | As 1/2, plus model change management and an eval |
| Governance approval | DLP policy for the F&O connector | Azure subscription, identity, network | Same as option 1 | Same, **plus** approval for a second AI data path (section 4) |

### Option 0, Power Platform only: the honest baseline

If the pilot only justifies `lookup_vendor`, a flow that queries D365's vendor data entity through the F&O connector and returns exact, near or none may be enough. It removes the stale spreadsheet with no new hosting. Its limits are the reasons the service exists at all: weak unit testing, awkward fuzzy matching, and no signed tokens, so `create_request` cannot prove where a vendor code came from. **Try it first for `lookup_vendor`.** Move to option 1 when you need `create_request` or need tests that run in a pipeline.

### Option 1, Azure Functions without an LLM: recommended if a service is built

- **Flex Consumption plan**, one Function app, one HTTP function per operation, .NET or Python (whichever the owning team supports).
- Microsoft Entra ID authentication on the app (built-in App Service auth) for the custom connector's OAuth. Validate the app role in code as well.
- Managed identity for Graph (`Sites.Selected`, and `Mail.Send` scoped by an application access policy) and, if D365 allows it, for D365. Otherwise an app registration with its secret in Key Vault.
- Application Insights for logs and the weekly export.
- No API Management at pilot scale: the connector calls the Function directly. Add APIM only if other consumers appear.
- Infrastructure as code (Bicep), with separate test and production apps, matching the `ENV` setting in the spec.

### Option 2, Container Apps without an LLM

The same code in a container. Choose it only if the organisation already standardises on containers, or the D365 integration needs a library or runtime that Functions does not support well. Otherwise it is more to run for no gain.

### Option 3, adding a Claude call inside the service

**Where it might help:**
- `lookup_vendor`: ranking trading names and abbreviations that trigram matching misses ("CBA" for Commonwealth Bank).
- `resolve_cost_centre`: framework steps that are judgement calls and cannot be written as a decision table.

**Why not, by default:**
- **The caller is already Claude.** COL can do the judgement in conversation and ask the user. The service should only check the result. "Fuzzy name to candidates" is the *model's* job (it already reads the user's words). "Candidates to a verified code" is the *service's* job.
- **It makes a deterministic component non-deterministic.** The value of `create_request` refusing an unverified code depends on the lookup being exact and repeatable.
- **It needs an eval, not unit tests.** Every model upgrade then needs a regression run.
- **A second AI data path.** Copilot Studio's Claude use is already approved inside the M365 boundary. A Foundry deployment is a separate approval, with its own retention terms (section 4).
- **Latency.** Seconds per call, inside a connector timeout, on a step where the user is waiting.

**Better alternatives:** an alias table that procurement maintains (it costs a spreadsheet); and making the Decision Framework explicit, which is a procurement task whatever the platform.

If option 3 is chosen anyway, constrain it: the model may only **rank candidates the code has already found**, or return `needs_input`. It must never produce a code. Use structured outputs with a strict schema, log every model answer, and keep the deterministic path as a fallback when the model is unavailable.

## 3. Recommendation

1. **Do not build anything until `decision-criteria.md` returns GO.**
2. If GO and only vendor issues justify it: **option 0** for `lookup_vendor`.
3. If GO and `create_request` is justified, or option 0 cannot be tested well enough: **option 1, Azure Functions without an LLM call.** It is the smallest thing that gives code-enforced, unit-tested checks.
4. **Do not put a Claude call in the service.** Revisit only if the `resolve_cost_centre` decision-table exercise shows judgement steps that procurement will not make explicit, and the pilot shows `CC_RULE` corrections are material.

## 4. Claude platform facts, if option 3 is ever taken

Checked 22 Dec 2026 against Anthropic's API reference.

| Model | ID | Price per million tokens (input / output) | On Microsoft Foundry | Data retention |
|---|---|---|---|---|
| Claude Haiku 5.5 | `claude-haiku-5-5` | $0.10 / $0.50 for prompts up to 100K tokens ($0.50 / $2.50 above that) | Available. Hosting mode (Azure or Anthropic) not confirmed in the reference used; check before planning | Not listed as needing 30-day retention; confirm |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | $2 / $10 | Available, **hosted on Azure or hosted on Anthropic** | Does not need 30-day retention |
| Claude Opus 5.5 | `claude-opus-5-5` | $4 / $20 | Available hosted on Azure (the default Opus there) | Does not need 30-day retention |
| Claude Opus 5.6 | `claude-opus-5-6` | $4 / $20 | **Hosted on Anthropic only** | **Requires 30-day data retention.** Not available under zero data retention unless Anthropic has authorised the organisation |

Notes:
- Foundry bills Claude through the Microsoft Marketplace at the standard Anthropic API rates.
- "Hosted on Azure" keeps inference inside Microsoft's infrastructure. "Hosted on Anthropic" sends requests to Anthropic. Data governance should approve the specific deployment, not "Claude" in general.
- On the 5.6 models and Opus 5.5, thinking cannot be switched off; use `effort: "low"` for a ranking step. Forced tool choice is not supported; use structured outputs (`output_config.format`) for a schema-bound answer, and treat `stop_reason: "schema_enforcement_failed"` as "no answer, use the deterministic path".
- **Fit for this job:** a ranking step is small and high-volume, which suits Haiku 5.5 or Sonnet 5.6 hosted on Azure. Opus 5.6's retention requirement and Anthropic-only hosting on Foundry make it the wrong choice here.
- **Cost check:** about 2,000 input and 200 output tokens per call on Haiku 5.5 is roughly $0.0003, so even 1,000 calls a day is about $0.30. Money is not the argument against option 3; determinism, testing and governance are.

## 5. Security baseline (options 1–3)

- No public write path without Entra authentication. Reject tokens without the `COL.User` app role.
- Least privilege: D365 **read** only; Graph `Sites.Selected` on one site; `Mail.Send` limited to one shared mailbox.
- Secrets in Key Vault, or none at all with managed identity.
- Separate test and production apps and identities, so a test run can never write to production.
- Log requests without attachment contents. Agree a retention period with records management.
