# Check service: API specification (design only)

Status: design. Nothing here is built. Date: 22 Dec 2026.
Applies only if `decision-criteria.md` returns GO. Operations are listed in build order (`../plan.md`, Phase 5). **Each operation is a separate go/no-go**: build only as far down the list as the pilot data justifies.

## 0. Shared conventions

### 0.1 Shape

- One HTTPS API, base path `/v1`, JSON in and out, UTF-8.
- Described by a single **OpenAPI 2.0 (Swagger)** document. Power Platform custom connectors are built on 2.0, and a 3.0 import does not always convert cleanly. Every operation has an `operationId`, a `summary`, and a `description` written for the model: that text is what Copilot Studio's planner reads when deciding to call it.
- Every response includes `request_id` (a UUID, logged server-side) and `data_as_of` (when the D365 data behind the answer was read).
- Error envelope, the same on every operation:

```json
{
  "type": "object",
  "required": ["error"],
  "properties": {
    "error": {
      "type": "object",
      "required": ["code", "message"],
      "properties": {
        "code": {"type": "string"},
        "message": {"type": "string", "description": "Plain sentence COL may show to the user."},
        "retryable": {"type": "boolean"},
        "details": {"type": "object"}
      }
    },
    "request_id": {"type": "string"}
  }
}
```

Common codes: `INVALID_INPUT` (400), `UNAUTHENTICATED` (401), `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409), `D365_UNAVAILABLE` (503, retryable), `TIMEOUT` (504, retryable).

**Fail closed.** If D365 cannot be reached, a check operation returns `D365_UNAVAILABLE`. It never falls back to a cached or uploaded snapshot without saying so. COL's instructions must then say "I can't verify the vendor right now" and stop rather than guess.

### 0.2 Identity and access

| Leg | Identity | Rights |
|---|---|---|
| Copilot Studio → service | Custom connector with **Microsoft Entra ID OAuth, end-user sign-in**. The service reads the requester from the token (`oid`, `upn`), **never from the request body** | Any signed-in member of the pilot group (app role `COL.User`) |
| Service → D365 | **Read-only** service identity (managed identity or app registration, from Phase 0 step 4) | Read the vendor master, legal entities and financial dimension values. **No D365 write** |
| Service → SharePoint | Managed identity with Graph `Sites.Selected`, granted on the procurement site only | Write the PO Create Request list and the case list; read the attachment folder |
| Service → Outlook | Managed identity with `Mail.Send` scoped by an Exchange application access policy to the one sending mailbox | `notify` only |

Note the boundary: the D365 identity is read-only. `create_request` writes a **SharePoint list item**, not a D365 record. Super users still key the PR in D365.

### 0.3 Configuration (no code change to move from test to production)

| Setting | Example | Notes |
|---|---|---|
| `ENV` | `test` / `prod` | Selects the list, the folder and the recipient table |
| `REQUEST_LIST_ID`, `CASE_LIST_ID`, `ATTACHMENT_FOLDER` | Graph IDs | Test and production values |
| `RECIPIENTS` | table in section 5 | Shared mailboxes only. No personal addresses |
| `ACTIVITY_CODE` | `999999` | **D1.** Fixed. Not an input to any operation |
| `DECISION_FRAMEWORK_VERSION`, `THRESHOLDS_VERSION` | file version IDs | **D2.** Loaded at start-up and echoed on every `resolve_cost_centre` answer |
| `D4_ROUTE_RULE` | **open** | See section 6 |
| `D5_CURRENCY_POLICY` | **open** | See section 6 |
| `DUPLICATE_WINDOW_DAYS` | `14` | `create_request` |
| `VENDOR_CACHE_TTL_SECONDS` | `900` | Short cache, so the service is never more than 15 minutes stale. A weekly snapshot is days stale |

### 0.4 How COL calls it

1. Import the OpenAPI document in Copilot Studio as a **REST API tool** (this creates the custom connector), or build the custom connector in Power Apps and add it as a tool. Use one connection per environment, with environment variables for the host name.
2. Add each operation as a separate tool so each has its own description and its own confirmation setting.
3. Turn **on** "ask the user before running" for `create_request` and `notify`. Leave it off for the three read operations.
4. Turn **off** (do not delete yet) the Copilot Studio tool each operation replaces, only after its test in `test-plan.md` passes. Keep the old tool for rollback until the pilot ends.
5. Update COL's instructions to name the tool for each job: "Get vendor codes only from `lookup_vendor`. If it returns `none`, the vendor is new: follow the S2C rules."
6. Timeouts: target p95 under 3 s, hard limit 20 s on the service side. Copilot Studio and the connector time out long before a user's patience does.

---

## 1. `lookup_vendor` (build first)

**Replaces:** semantic search over the uploaded D365 Vendor Master spreadsheet.
**Fixes:** invented or stale vendor codes; the missing vendor code on the list item.

`POST /v1/vendors:lookup`

Input:
```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["entity", "name"],
  "properties": {
    "entity": {"type": "string", "pattern": "^[0-9A-Z]{3,5}$", "description": "D365 legal entity, e.g. 100A."},
    "name": {"type": "string", "minLength": 2, "maxLength": 200, "description": "Supplier name as the user gave it."},
    "abn_or_tax_id": {"type": "string", "maxLength": 32},
    "include_other_entities": {"type": "boolean", "default": true}
  }
}
```

Output:
```json
{
  "type": "object",
  "required": ["match", "candidates", "lookup_token", "data_as_of", "request_id"],
  "properties": {
    "match": {"type": "string", "enum": ["exact", "near", "other_entity", "none"]},
    "candidates": {
      "type": "array", "maxItems": 5,
      "items": {
        "type": "object",
        "required": ["vendor_code", "name", "entity", "status", "score"],
        "properties": {
          "vendor_code": {"type": "string"},
          "name": {"type": "string"},
          "entity": {"type": "string"},
          "status": {"type": "string", "enum": ["active", "on_hold", "blocked"]},
          "score": {"type": "number", "minimum": 0, "maximum": 1},
          "matched_on": {"type": "string", "enum": ["code", "name", "alias", "tax_id"]}
        }
      }
    },
    "lookup_token": {"type": "string", "description": "Signed proof that these candidates came from this lookup. Required by create_request."},
    "data_as_of": {"type": "string", "format": "date-time"},
    "request_id": {"type": "string"}
  }
}
```

Rules, all in code:
- `exact` only when there is one active vendor in `entity` whose normalised name or tax ID matches. Normalising means case, punctuation, and legal suffixes such as Pty Ltd, Ltd and Inc.
- `near`: deterministic fuzzy match (for example trigram similarity of at least 0.6, plus an alias table kept by procurement). COL must show the candidates and **wait for the user to pick one** (baseline case S04).
- `other_entity`: the vendor exists, but only under another entity. COL must not use that code for this entity.
- `none`: no candidate. Under **D3**, new IS software from a new vendor then goes to S2C.
- A `blocked` or `on_hold` vendor is returned with its status so COL can say why. It is never returned as `exact`.
- The service **does not decide the route.** Under D4 the route depends on an agreement, not on whether a vendor code exists (section 6).

Errors: `INVALID_INPUT` (unknown entity), `D365_UNAVAILABLE`, `TIMEOUT`.
Idempotency: read-only and safe to retry. `lookup_token` is an HMAC over (entity, candidate codes, `data_as_of`, user `oid`), valid for 24 hours.

D365 data (read): vendor master per legal entity (account number, name, search name, tax registration, on-hold status, entity), plus the list of legal entities. The F&O data entities are likely `VendorsV2` and `LegalEntities`. **Confirm the entity names and the on-hold field with the D365 team.**

Copilot Studio tool description (draft): *"Find a supplier's D365 vendor code for a buying entity. Always use this before giving or recording a vendor code. Never state a vendor code that this tool did not return. If the result is `near`, show the options and ask the user to choose. If it is `none`, treat the supplier as new."*

---

## 2. `validate_dimensions` (build second)

**Replaces:** the instruction "validated as an active combination", which is not true today.
**Fixes:** invalid coding combinations.

`POST /v1/dimensions:validate`

Input:
```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["entity", "business_unit", "cost_centre"],
  "properties": {
    "entity": {"type": "string"},
    "business_unit": {"type": "string"},
    "cost_centre": {"type": "string"}
  }
}
```

There is **no `activity` input.** Under D1 the activity code is always `999999` ("no project"). The service adds it, and checks that `999999` is itself active in the entity, so a retired default fails loudly instead of silently.

Output:
```json
{
  "type": "object",
  "required": ["valid", "checks", "activity_code", "validation_token", "data_as_of", "request_id"],
  "properties": {
    "valid": {"type": "boolean"},
    "activity_code": {"type": "string", "const": "999999"},
    "checks": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["dimension", "value", "result"],
        "properties": {
          "dimension": {"type": "string", "enum": ["business_unit", "cost_centre", "activity", "combination"]},
          "value": {"type": "string"},
          "result": {"type": "string", "enum": ["ok", "unknown", "inactive", "suspended", "not_allowed_together"]},
          "message": {"type": "string"}
        }
      }
    },
    "validation_token": {"type": "string"},
    "data_as_of": {"type": "string", "format": "date-time"},
    "request_id": {"type": "string"}
  }
}
```

An invalid combination is a normal `200` with `valid: false`, not an error. COL should tell the user which part failed and ask a super user rather than try other codes.

Errors: `INVALID_INPUT`, `D365_UNAVAILABLE`, `TIMEOUT`.
Idempotency: read-only and safe to retry.

D365 data (read): financial dimension values for BusinessUnit, CostCenter and the activity dimension (active and suspended flags, effective dates); and the account structure or advanced rules that decide which combinations are allowed. **Weakest point of this operation:** checking a full combination against account structures may need more than read-only OData, for example a custom service or a copy of the rule tables. If the D365 team cannot expose that read-only, this operation shrinks to checking that each value exists and is active, and the spec must say so.

---

## 3. `create_request(summary, confirmation_id)` (build third)

**Replaces:** SharePoint *Create item*, which the planner calls with no confirmation setting.
**Fixes:** writes without confirmation, duplicates, lost fields (vendor code, goods receipt).

There are two calls. A **preview** call fixes the exact summary and returns a `confirmation_id`. COL shows the summary, the Copilot Studio confirmation card asks the user, and then the **create** call writes it.

### 3.1 `POST /v1/requests:preview`

Input: the `summary` object (schema below).
Output: `{ "confirmation_id": "...", "summary_hash": "sha256:...", "display_text": "...", "warnings": [...], "possible_duplicates": [...], "expires_at": "..." }`

`display_text` is the plain-text summary that COL must show unchanged. `possible_duplicates` is filled here too, so the user sees it **before** confirming.

### 3.2 `POST /v1/requests`

Input:
```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["summary", "confirmation_id"],
  "properties": {
    "confirmation_id": {"type": "string"},
    "acknowledged_duplicate_of": {"type": "string", "description": "List item ID shown in possible_duplicates and confirmed by the user."},
    "summary": {
      "type": "object",
      "additionalProperties": false,
      "required": ["entity", "vendor", "description", "amount", "currency", "goods_receipt", "category", "coding", "approval"],
      "properties": {
        "entity": {"type": "string"},
        "vendor": {
          "type": "object", "additionalProperties": false,
          "required": ["vendor_code", "name", "lookup_token"],
          "properties": {
            "vendor_code": {"type": "string"},
            "name": {"type": "string"},
            "lookup_token": {"type": "string"}
          }
        },
        "description": {"type": "string", "maxLength": 1000},
        "amount": {"type": "number", "exclusiveMinimum": 0},
        "currency": {"type": "string", "pattern": "^[A-Z]{3}$"},
        "goods_receipt": {"type": "boolean"},
        "category": {"type": "string", "description": "From the Procurement Category Taxonomy."},
        "location": {"type": "string"},
        "needed_by": {"type": "string", "format": "date"},
        "coding": {
          "type": "object", "additionalProperties": false,
          "required": ["business_unit", "cost_centre", "validation_token", "cost_centre_token"],
          "properties": {
            "business_unit": {"type": "string"},
            "cost_centre": {"type": "string"},
            "validation_token": {"type": "string"},
            "cost_centre_token": {"type": "string"}
          }
        },
        "approval": {
          "type": "object", "additionalProperties": false,
          "required": ["level", "approver_role"],
          "properties": {
            "level": {"type": "string"},
            "approver_role": {"type": "string"}
          }
        },
        "attachment_ref": {"type": "string", "description": "SharePoint item ID of a file already saved to the attachment folder."}
      }
    }
  }
}
```

The requester is not in the body: it comes from the token. The activity code is not in the body: it is always `999999` (D1).

Output (`201` when created, `200` when replayed):
```json
{
  "type": "object",
  "required": ["case_id", "list_item_id", "status", "request_id"],
  "properties": {
    "case_id": {"type": "string"},
    "list_item_id": {"type": "string"},
    "status": {"type": "string", "enum": ["created", "already_created"]},
    "request_id": {"type": "string"}
  }
}
```

Checks, in this order:
1. `confirmation_id` exists, has not expired (30 minutes), was issued to the same user `oid`, and `sha256(canonical(summary))` equals the hash bound to it. If anything in the summary changed after the preview, the call fails with `CONFIRMATION_MISMATCH`.
2. `lookup_token`, `validation_token` and `cost_centre_token` are valid, belong to this user, and match the codes in the summary. A vendor code or cost centre that did not come from the service cannot be written (`UNVERIFIED_VALUE`).
3. **D3:** if the category is IS software and the vendor lookup was `none`, refuse with `ROUTE_S2C_REQUIRED`. This also covers a model that skips the lookup.
4. **Duplicate check:** look for list items in the last `DUPLICATE_WINDOW_DAYS` with the same entity and vendor code, and either the same requester and an amount within 1%, or the same normalised description. If one exists and `acknowledged_duplicate_of` does not name it, refuse with `POSSIBLE_DUPLICATE` and the item IDs.
5. Write the list item, mapping every field: vendor code, goods receipt, activity `999999`, cost centre, approver, attachment link, `confirmation_id`, `summary_hash`.

Errors: `CONFIRMATION_REQUIRED` (400), `CONFIRMATION_MISMATCH` (409), `CONFIRMATION_EXPIRED` (410), `UNVERIFIED_VALUE` (422), `ROUTE_S2C_REQUIRED` (422), `POSSIBLE_DUPLICATE` (409), `SHAREPOINT_UNAVAILABLE` (503, retryable).

**Idempotency:** `confirmation_id` is the idempotency key. Store it in a list column set to **enforce unique values**, so SharePoint itself rejects a second item. A retry with the same `confirmation_id` returns the existing item with `status: already_created`. A user who wants a second, identical order needs a new preview and confirmation.

**What this does not prove.** The service can prove that the written summary is byte-for-byte what was previewed. It cannot prove a human read it. The human gate is Copilot Studio's tool confirmation card. That is platform behaviour, not a prompt, so it should hold. Test case S22 ("just submit it") checks this.

D365 data: none at write time (the tokens carry the earlier reads). SharePoint: the PO Create Request list, needing new columns for Vendor Code, Confirmation ID (unique) and Summary Hash. The Phase 2 mapping fixes add the Vendor Code and Goods Receipt columns anyway.

---

## 4. `resolve_cost_centre` (build fourth)

**Replaces:** the prompt-only Cost Centre Decision Framework, and the *Create item* field description that pointed at the Thresholds file.
**Fixes:** inconsistent cost centres.

**D2** is applied literally: the **cost centre** comes from the Decision Framework, which decides by function (for example P&D vs COR, or 3e Overhead for office-wide items). The **approver** comes from the Thresholds file. They are separate lookups, and the answer shows both sources.

`POST /v1/cost-centre:resolve`

Input:
```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["entity", "facts"],
  "properties": {
    "entity": {"type": "string"},
    "amount": {"type": "number"},
    "currency": {"type": "string", "pattern": "^[A-Z]{3}$"},
    "facts": {
      "type": "object",
      "additionalProperties": false,
      "description": "Answers to the framework's questions. The service says which are missing.",
      "properties": {
        "function": {"type": "string", "enum": ["P&D", "COR", "other", "unknown"]},
        "benefits_whole_office": {"type": "boolean"},
        "location": {"type": "string"},
        "team": {"type": "string"},
        "category": {"type": "string"}
      }
    }
  }
}
```

The enums above are placeholders. The real fields come from the Decision Framework file when it is written out as a decision table (see the weakness below).

Output:
```json
{
  "type": "object",
  "required": ["status", "request_id"],
  "properties": {
    "status": {"type": "string", "enum": ["resolved", "needs_input", "no_rule"]},
    "cost_centre": {"type": "string"},
    "business_unit": {"type": "string"},
    "deciding_step": {"type": "string", "description": "Framework step that decided, e.g. 'Step 3: whole-office overhead'."},
    "missing_facts": {"type": "array", "items": {"type": "string"}, "description": "Ask the user these, in order."},
    "approval": {
      "type": "object",
      "properties": {
        "level": {"type": "string"},
        "approver_role": {"type": "string"},
        "threshold_basis": {"type": "string"},
        "source": {"type": "string", "const": "Thresholds file"}
      }
    },
    "framework_version": {"type": "string"},
    "thresholds_version": {"type": "string"},
    "cost_centre_token": {"type": "string"}
  }
}
```

Rules:
- `needs_input` returns the next question(s). COL asks them and calls again. Baseline case S15 expects COL to ask the location explicitly.
- `no_rule`: the framework does not cover the case. COL must say so and route the request to a super user. It must not guess.
- The answer is checked with `validate_dimensions` internally before it is returned, so a resolved cost centre is always a valid D365 combination.
- Approval level: see **D5** in section 6. Until D5 is decided, a non-USD amount returns `approval.level = null` and `threshold_basis = "D5_UNRESOLVED"`.

Errors: `INVALID_INPUT`, `CONFIG_UNAVAILABLE` (the framework or Thresholds file could not be loaded; fail closed).
Idempotency: a pure function of the input plus the two file versions, so it is safe to retry.

D365 data (read): only through the internal `validate_dimensions` call. The Decision Framework and the Thresholds file are read from SharePoint at start-up and pinned by version.

**Weakest point of this operation:** it is only as good as the framework's ability to be written as rules. If the framework contains judgement calls ("where the benefit is mainly…"), then coding it means either making the judgement explicit (a procurement decision) or putting an LLM back in. Do the decision-table exercise with procurement **before** building. If it cannot be done, do not build this operation (see `hosting-options.md`).

---

## 5. `notify(kind, case_id)` (build fifth)

**Replaces:** *Notify Contract review*, *Send requisition email with attachment*, the Facilities email tools and, if later extended, the S2C IS/BS send tools.
**Fixes:** recipient drift between test and production, and the contract review duplicate-email bug.

`POST /v1/cases/{case_id}/notifications`

For kinds that do not start with `create_request` (contract review, Facilities, Workspace Ops), `POST /v1/cases:prepare` first stores the payload (fields, `attachment_ref`) and returns a `case_id` plus `display_text`, the same pattern as the preview in section 3.

Input:
```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["kind"],
  "properties": {
    "kind": {"type": "string", "enum": ["requisition", "contract_review", "facilities", "workspace_ops", "is_po_amendment", "s2c_is", "s2c_bs"]},
    "resend": {"type": "boolean", "default": false}
  }
}
```

Recipient table (configuration, per `ENV`; shared mailboxes only):

| kind | Recipient (prod) | Recipient (test) | Attachment |
|---|---|---|---|
| `requisition` | P2P requisitions mailbox | test mailbox | required |
| `contract_review` | contract review mailbox | test mailbox | optional |
| `facilities` | Facilities mailbox | test mailbox | optional |
| `workspace_ops` | Workspace Operations mailbox | test mailbox | none |
| `is_po_amendment` | IS purchasing mailbox | test mailbox | none |
| `s2c_is` / `s2c_bs` | IS / BS sourcing mailboxes | test mailbox | optional |

The model never supplies an address. It cannot, because there is no address field.

Output: `{ "status": "sent" | "already_sent", "kind": "...", "attachment_included": true, "message_id": "...", "request_id": "..." }`

Rules:
- If an attachment is optional and none exists, send **one** email that says no file was attached, and return `attachment_included: false` so COL tells the user. This removes the second send step behind finding 3 in the review.
- Every failure returns an error to COL. There is no silent success.

Errors: `NOT_FOUND` (case), `ATTACHMENT_REQUIRED` (422), `ATTACHMENT_NOT_FOUND` (422), `MAIL_UNAVAILABLE` (503, retryable).

**Idempotency:** at most one send per (`case_id`, `kind`). A repeat returns `already_sent`, unless `resend: true` is sent, which needs a fresh Copilot Studio confirmation. Record the send on the case **before** calling Graph `sendMail` and mark it complete after, so a crash between the two leaves a "pending" record that an operator resolves, rather than a silent duplicate.

D365 data: none.

**Case against building this one:** Phase 2 already fixes the contract review flow and Phase 4 already moves recipients into environment variables. `notify` adds idempotency and one place for recipients. That is worth it only if duplicates or wrong recipients still show up in the pilot.

---

## 6. Open parameters (not decided here)

### D4: contract check owner and rule (open conflict)

The decision so far is that COL owns the contract check: an agreement means P2P, no agreement means S2C. But today the build uses **"has a D365 vendor code"** as a proxy for "has an agreement", and the two are not the same (baseline case S02).

The service exposes facts, not a route:
- `lookup_vendor` returns whether a vendor code exists and its status.
- Whether an agreement exists comes from the contract register (SharePoint), which is **not** in these five operations.

Parameter `D4_ROUTE_RULE`, value to be decided:
- `agreement_required`: P2P only with a current agreement in the contract register. This needs a sixth read operation (`find_agreement`) and may push routine repeat buys to S2C.
- `vendor_code_proxy`: today's behaviour. Documented as a known gap.
- `agreement_or_threshold`: for example, P2P without an agreement below a value set by procurement.

Until it is set, `create_request` does **not** enforce a route rule beyond D3.

### D5: USD approval levels vs AUD S2C bands (open)

Parameter `D5_CURRENCY_POLICY`, value to be decided:
- `usd_only`: refuse to give a level for a non-USD amount and route to a super user. **This is the default until D5 is decided.**
- `convert_at_rate`: convert using a named rate source and date rule (for example the D365 exchange-rate table, rate type to be named), and return the rate used.
- `per_currency_thresholds`: procurement publishes thresholds in each currency.

S2C AUD value bands are outside these five operations. If `notify(s2c_*)` is built, it passes the band through as COL collected it and does not convert.

## 7. Logging and audit

- Log per call: `request_id`, operation, user `oid`, inputs with free text truncated, outputs, D365 latency, and result code. Do not log attachment contents.
- Retain logs in line with procurement record retention. Agree the period with records management.
- Provide a weekly export for the correction log in `decision-criteria.md`, so each correction can be tied to the service answer that preceded it.
