# Oracle VBCS / Fusion VBS – Application Development Checklist (Template) – v3

**Used with:** `01_MAIN_Master_Instructions.md` (Step 2) and `VBCS_SmartSearch_UI_CSS_Guardrail.md` (Smart Search pages).

**Application name:** ____________  **Date:** ____________  **Version:** ____

## How this checklist works (v3 – no tick boxes)
- **Claude fills every line** with the proposed value. The user does **not** tick anything.
- The user **reviews**, corrects any line in chat, then replies **"approved"**.
- After "approved", Claude sends the **HTML review checklist** (what will be generated: columns, buttons, events, chains, listeners, assumptions, test list) BEFORE any code. The user marks OK / Change / Missing with comments. Only after the user confirms it does code generation start. See `05_Delivery_Format_Guardrail.md`.
- Each line carries one tag:

| Tag | Meaning |
|---|---|
| `[Baseline]` | Unchanged framework value |
| `[Generated]` | Claude filled it from the user's input (endpoint, JSON sample, table) |
| `[Provide]` | Still missing – the user must give it |
| `[Question]` | Claude is not sure – the user must answer |

**Inputs the user gives** (everything else is generated): Extension ID / service name, endpoints, application JSON sample, FlowModule JSON sample, page JSON sample (if any), tables / columns, theme colour, business rules.

---

## 1. Application Architecture
- Application JSON – generated from the user's application JSON sample (`id`, `urlId`, `description`, `defaultFlow`, `unifiedAppSettings.displayName`, `security`) `[Generated]` – full JSON shown here for review
- Default flow and list of Flows `[Generated]`
- List of Pages per Flow `[Generated]`
- Shell page / Fire Message configuration (shell page only) `[Baseline]`
- Environments `appType`: LOCAL_DEV / DEV / UAT / LIVE, **default `LOCAL_DEV`** `[Baseline]`

## 2. Level Requirements
- Application level: JS, JSON, variables, constants, types, listeners, chains, global functions, filters `[Generated]`
- Flow level: items required (if any) `[Generated]`
- Page level: items required (if any) `[Generated]`
- Each variable / function / listener / chain → level, file name, configuration location `[Generated]`

## 3. Security and Encryption
- `encryptJs` format reused unchanged (AES-CBC, expiry|data, URL-safe Base64) `[Baseline]`
- `encryptAC` reused `[Baseline]`
- **`authCodeAc` is NOT created and NOT called in any chain** `[Baseline]`
- `authCode`, `authCodeAttach`: **optional** – generated only if the user asks (normally not) `[Baseline]`
- `x-session-user` header on login calls; `x-entity-type` (encrypted `entityType`) on search / export calls `[Baseline]`
- No new external libraries (only CryptoJS and SheetJS) `[Baseline]`
- Numeric `0` ids cast to string before encryption `[Baseline]`
- Free-text values not placed in HTTP headers `[Baseline]`

## 4. Variables, Constants and Data Types
- Baseline variables: `empTypeVar`, `supTypeVar`, `isEmployee`, `isSupplier`, `loginGuid`, `userLogin`, `commonValidateonlyLetter` `[Baseline]`
- `loginGuid` rule: LOCAL_DEV → `loginGuid = userLogin` (developer hard-codes `userLogin`); DEV / UAT / LIVE → `loginGuid = $application.user.guId` `[Baseline]`
- Baseline constants: `appType` (default `LOCAL_DEV`), `secretKey` (default value per R02), `time` (60), `unit` (MINUTE), validations `[Baseline]`
- **`developerUser` is removed** – never generated `[Baseline]`
- New app-specific variables and constants (name, type, default, level) `[Generated]`
- Constants use `{ type, defaultValue }` format `[Baseline]`

## 5. JSON Structures and Default Values
- Application JSON – full file generated from the user's sample `[Generated]`
- Flow JSON – full file generated from the user's FlowModule JSON sample `[Generated]`
- Page JSON – full file generated (variables, types, SDPs, constants, listeners, imports) `[Generated]`
- `empType` / `supType` field lists – from the login endpoint responses `[Generated]` / `[Provide]` if no sample response
- Event listener registration (`vbAfterNavigate`, `vbEnter`) `[Baseline]`
- JSON validity (no comments, no trailing commas, CSP-safe expressions) `[Baseline]`

## 6. Service Connections and REST Endpoints
**Input from the user:** Extension ID, service name and endpoint names (+ sample JSON if available). **Claude generates the rest.**

Endpoint id format: **`<ExtensionID>:<serviceName>/<endpointName>`** – e.g. `site_SmacApplication:ords/getSupplierDtl`.

| # | Endpoint id (as used in `callRest`) | Method | Purpose | Headers (constant / variable names only) | Used by chain |
|---|---|---|---|---|---|
| 1 | `<ExtensionID>:<service>/<endpoint>` | | | | |

For each endpoint:
### 6.x `<endpoint id>`
- Request JSON payload (plain, before encryption) `[Generated]`
- Encrypted body shape `{ "payload": "<encryptAC(...)>" }` / headers `[Generated]`
- Response / OUT fields (`P_OUTPUT`, `OUT_COUNT`, `OUT_TOTAL_COUNT`, `OUT_HAS_NEXT`, `p_err_code`, `p_err_msg` …) `[Generated]`
- Field mapping: payload field ← VB variable `[Generated]`
- `callRest` snippet as it will appear in the chain `[Generated]`
- Anything not derivable from the endpoint `[Question]`

Example:
```javascript
const responseSup = await Actions.callRest(context, {
  endpoint: 'site_SmacApplication:ords/getSupplierDtl',
  headers: {
    'x-session-id': $variables.loginGuid,
  },
});
```

## 7. Tables and Data Providers
- Database tables and columns `[Provide]`
- Service Data Providers: **each has `endpoint` AND `fetchChain`**, and each fetch chain JS is listed for delivery `[Generated]`

| SDP | endpoint | keyAttributes | responseType | fetchChain |
|---|---|---|---|---|

- Array Data Providers (`ArrayDataProvider2`, key attribute) `[Generated]`
- Table columns (7 column attributes); first column `frozenEdge: start`; **last column `frozenEdge: end`** (Pending With if approval, else About) `[Generated]`
- Pagination (toolbar) and page size `[Baseline]`

## 8. HTML and Oracle JET UI Components
- Container structure (no document tags) `[Baseline]`
- Components list (forms, tables, dialogs, collapsibles, LOVs) `[Generated]`
- Imports for every component used `[Generated]`
- Toolbar buttons with white start-icon `<span>` (search, reset-variable, refresh, file-excel, plus) `[Baseline]`
- oj-table templates (guardrail §3): status `badge` `[Generated]`, `pending_with_template` `[Generated]` / "no approval", hyperlink column `[Generated]` / "none", `integration_status` Error/Success + error popup `[Generated]` / "no integration"
- `downloadProgressDialog` present for export `[Baseline]`
- Input width `16rem` and placeholders on inputs (Add/Edit) `[Baseline]`
- Popup vs inline editing `[Question]`
- Start/End HTML comments planned `[Baseline]`

## 9. CSS and Styling
- Theme colour `[Provide]` (baseline `#01474d`)
- Reuse baseline CSS groups; list new groups `[Generated]`
- Header strip hidden for Smart Search pages `[Baseline]`
- Start/End comment per group `[Baseline]`

## 10. Buttons and Event Listeners
- Button list with ids and icons `[Generated]`
- Listener name per button / per table `[Generated]`
- Event wiring in Step 4-E `[Baseline]`

## 11. Action Chains
- **Mandatory application chains:** `encryptAC`, `loginInfoAC` (no authCode), `vbAfterNavigateListener` `[Baseline]`
- `loginInfoAC` login endpoints: `<ExtensionID>:<service>/<employee login>`, `<…>/<supplier login>` `[Generated]`
- Page chains (name, level, params, return value) `[Generated]`
- Smart Search: `searchAc`, `onResetAc` (guardrail §7), `onClickRefreshAc`, `onExportAC` (guardrail §8), `filterCriterionListener`, fetch chains `[Generated]`
- Serial loops use `for...of`; static `'$variables.x.y'` paths `[Baseline]`

## 12. Smart Search Wiring (delivered one by one – guardrail §5)
- 12.1 `<app>searchconfig.json` (`resources/data/`) `[Generated]` (structure from the user's sample – `[Provide]` if missing)
- 12.2 `searchContext` default value – separate block `[Generated]`
- 12.3 `filterCriterionListener` `[Generated]`
- Mapping table: `$tag` ↔ config ↔ searchContext ↔ LOV ↔ listener ↔ `searchObj` field `[Generated]`

## 13. Validations and Error Handling
- Field validators (required, regExp, length, mail, phone) `[Generated]`
- try/catch with user-visible notification (no empty catch) `[Baseline]`
- Success, failure, loading and error scenarios `[Generated]`

## 14. Dialogs, Notifications and Loading Indicators
- Dialogs (progress, delete, cancel, about, pending, error, add/edit) `[Generated]`
- Fire Message in shell page `[Baseline]`

## 15. Navigation and Page Dependencies
- Navigation between pages / flows; Create button → new page `[Generated]`
- Parameters passed between pages `[Generated]`
- Employee-only / Supplier-only page access `[Question]`

## 16. Reusability and Code Dependencies
- Baseline application files reused (R01 with new `clearAllSmartSearchChips`) `[Baseline]`
- Guardrails used: Smart Search UI/CSS, Add/Edit, Excel, PDF, QR, PCS, Conditional Columns `[Generated]`

## 17. Code Grouping and Start/End Comments
- JavaScript / HTML / CSS groups listed; JSON comment-free `[Generated]`

## 18. Deliverables and Placement Plan
| Order | Deliverable | File name | Level | Configured at |
|---|---|---|---|---|
| 1 | App JSON / App JS | | Application | |
| 2 | Flow JSON / JS | | Flow | |
| 3 | Page JSON | | Page | |
| 4 | searchconfig.json → searchContext → filterCriterionListener | | Page / resources | |
| 5 | HTML | | Page | |
| 6 | CSS | | App / Page | |
| 7 | JavaScript chains | | Page | |
| 8 | Events / buttons | | Page | |
| 9 | Validation list | | – | |
| 10 | **Test list** (guardrail §9) | | – | |

## 19. Open Questions
1. 
2. 

## 20. Approval
- User reviewed and corrected the lines above in chat
- User replied **"approved"** → Claude sends the HTML review checklist (before code)
- User confirmed the HTML review checklist → code generation starts

---

## 21. Server Side – SQL / PL-SQL / ORDS
- Entities: header only / header + detail / attachments `[Provide]`
- Tables, columns, data types, keys, indexes, views `[Provide]`
- Object names `<name>_s / _t / _v / _pkg` `[Baseline]`
- Audit columns + `object_version_num` `[Baseline]`
- Package procedures `process_data`, `post_data`, `put_data`, `delete_data`, `get_data`, `get_data_detail` (R14 / R15) `[Baseline]`
- Decrypt helpers + `check_decryption_error` `[Baseline]`
- `p_err_code` / `p_err_msg`; `ROLLBACK` in every `WHEN OTHERS` `[Baseline]`
- Reference number (R13) `[Question]`
- Header locking, delete cascade `[Generated]`
- Search filters (`p_*`), page size, sort order, empty cursor on error `[Generated]`
- ORDS module, base path, templates, methods → **endpoints listed once in Section 6** `[Generated]`
- ORDS header parameters and OUT parameters → **see Section 6** `[Generated]`
- Token check: time-based decrypt only (default) / one-time token `[Question]`
- Attachment rules (R16) `[Provide]` if attachments
- Run order of SQL scripts `[Generated]`

## 22. JavaScript Quality Gates
- Every JS block has `try / catch` (no empty catch) `[Baseline]`
- Chains that open a dialog close it in `finally` `[Baseline]`
- Dialog flows: Open, Ok, Cancel chains `[Baseline]`
- No `authCodeAc` call anywhere `[Baseline]`
- Ids encrypted as strings `[Baseline]`
- Excel export = `onExportAC` with `#downloadProgressDialog` (guardrail §8) `[Baseline]`
- Notifications for success and error `[Baseline]`
- Uncertain code marked `⚠ CHECK THIS ACTION CODE` in the test list `[Baseline]`

---

## Changelog
- 2026-12-08 – v3: tick boxes replaced by review tags; endpoint + payload generated by Claude from the user's endpoint; endpoint id format `<ExtensionID>:<service>/<endpoint>`; app / flow / page JSON generated from user samples; `appType` default LOCAL_DEV; `developerUser` removed; `authCodeAc` removed, `authCode` / `authCodeAttach` optional; SDP endpoint + fetchChain; table templates and frozenEdge; Smart Search wiring one by one; test list deliverable.
- v2: Server side and JS quality gates added.
- 2026-12-15 – v3.1: HTML review checklist added before code generation (see 05_Delivery_Format_Guardrail.md); code starts only after the user confirms it.



