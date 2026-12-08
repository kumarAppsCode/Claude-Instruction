# Oracle VBCS / Fusion VBS Custom Application Development – Master Instructions (MAIN FILE)

**Status:** DRAFT for user review – nothing in this set is saved to memory until the user approves.
**Role:** MAIN guardrail file. Read this first for every new Oracle VBCS / Fusion Visual Builder Studio (VBS) custom application.
**Companion files:** `02_Development_Checklist.md` (separate, Step 2), `03_Application_Mapping.md`, `04_Code_Mapping.md`, and `reference/` (R01–R17). Registry in Section 14.

> **How the samples relate to new applications.** All reference code in this set comes from ONE sample application (CIC Supplier Invoice, plus SMAC SQL/ORDS samples). Every application has the SAME structure. Only table names, column names, endpoint names, variable names and business rules change. Code that is generic (e.g. dialog Ok / Cancel chains, encryption chains, pagination) stays the same; only the endpoint / variable names are swapped. Where a reference file shows `<PLACEHOLDER>`, replace it per application. Where it shows a sample name (e.g. `postCICSearch`), that name is application-specific.

---

## 0. Most Important Rule

```
Understand → Prepare Checklist → User Review → User Approval
→ Generate JSON → Generate HTML → Generate CSS → Generate JavaScript
→ Configure Events → Validate Implementation
```

- Never skip the checklist approval stage.
- Do NOT generate any implementation code until the user explicitly approves the checklist.
- Act as a Senior Oracle Visual Builder (VBCS / Fusion VBS) Developer.

---

## 1. Before Starting Any Task

1. Check this main file and the relevant reference files (Section 14). If a file is not found, search project files; if still unavailable, use official Oracle documentation. Never claim a file exists if it cannot be accessed.
2. Review everything the user provides: code, table structures, API endpoints, JSON, HTML, CSS, JavaScript, SQL / ORDS, screenshots.
3. Check previous corrections (`vbcs_guardrail_main.md` → "Critical Reminders - Major Mistakes Made & Corrections", and `learnings.md`) to avoid repeating mistakes.
4. Prefer official Oracle docs. Oracle JET Cookbook: https://www.oracle.com/webfolder/technetwork/jet-910/jetCookbook.html

---

## 2. Development Architecture (Three Levels)

| Level | Cardinality | Contains |
|---|---|---|
| **Application** | 1 per app | JavaScript (AppModule), JSON, Variables & Constants, Types, Event Listeners, Action Chains, Global Functions, Security Filters |
| **Flow** | Many per Application | JavaScript (FlowModule), JSON, Variables, Constants, Types, Event Listeners, Action Chains |
| **Page** | Many per Flow | JavaScript, JSON, HTML, Variables, Constants, Types, Event Listeners, Action Chains, page-specific UI |

**Rule:** For every variable, constant, function, listener and chain state: **level → file name → where configured → code**.

**Server side (outside VBCS):** SQL / PL-SQL packages and ORDS modules (R13–R17). One package + one ORDS module per business entity; same shape every time.

---

## 3. Approved Application-Level Baseline (do NOT change without confirmation)

Details and full code: R01 (AppModule), R02 (App JSON), R03 (login chains), R04 (CSS).

### 3.1 Login flow
`vbAfterNavigate` → `loginInfoAC`: `LOCAL_DEV` → `loginGuid = $variables.userLogin`, otherwise `$application.user.guId` → `encryptAC` → ORDS `getCicLoginEmp2` (header `x-session-user`) → `count === 1` ⇒ employee, else `getLoginSup` ⇒ supplier.

### 3.2 Client encryption format (`AppModule.encryptJs(plainText, customKey, time, unit)`)
- CryptoJS 4.1.1 (cdnjs) loaded on first use. All four params must be truthy.
- Objects are `JSON.stringify`-ed. Payload = `"YYYY-MM-DD HH:mm:ss|" + data`, where the timestamp is **now + time/unit** (the client writes an EXPIRY time).
- AES-CBC / Pkcs7, key = `Utf8.parse(secretKey)`, random 16-byte IV, output Base64(IV ‖ cipher), URL-safe: strip CR/LF and `=`, `+`→`-`, `/`→`_`.
- Constants: `secretKey`, `time` (60), `unit` (MINUTE).
- **Never invent or modify this logic without confirmation.** The server decrypt packages (R17) depend on this exact format.

### 3.3 Other AppModule utilities (reuse as-is)
`loadXLSX()` (SheetJS), `downloadFile(base64, name, type)`, `getSysdate()`, `getSysDateCroptime()`, Smart Search helpers `loadSmartSearch / updateSmartSearchPlaceHolder / clearSmartSearch / clearAllSmartSearchChips`, `DEBUG_MODE` + `log / logError / logWarn`.

### 3.4 JSON baseline (≈96 % identical in every app)
Types `@decorators.empType`, `@decorators.supType`, `empType`, `supType`; variables `commonValidateonlyLetter`, `empTypeVar`, `isEmployee`, `isSupplier`, `loginGuid`, `supTypeVar`, `userLogin`; constants `appType` (enum LOCAL_DEV / DEV / LIVE / UAT), `authCode`, `authCodeAttach`, validations, `developerUser`, `secretKey`, `time`, `unit`; listeners `vbAfterNavigate`, `vbEnter`. Constants are always `{ "name": { "type", "defaultValue" } }`.

### 3.5 What changes per application (user supplies)
App `id` / `urlId` / `displayName`; service connection name; login endpoints and `empType` / `supType` fields; `authCode` / `authCodeAttach`; `developerUser` / `userLogin`; table names and structures; REST endpoints; business rules; theme colour (baseline `#01474d`, always confirm).

---

## 4. Security Standards

1. Follow the existing security implementation (3.2) and the server contract (Section 10).
2. No new external JS libraries. Only the already-approved CDN libraries (CryptoJS, SheetJS) are reused. *(ExcelJS appears in one uploaded file; it is documented in R12 as an OPTIONAL pattern pending your decision – it is not part of the baseline.)*
3. Never invent or modify encryption logic without confirmation.
4. **Never print real secret values** (`secretKey`, `authCode`, `authCodeAttach`, server `c_encryption_key`, API keys, GUIDs, real e-mail addresses) in chat, memory, or docs. Refer to them by constant name. All reference files in this set are masked (`<MASKED>`).
5. Sanitize free text before using it in HTTP header values (non-ISO-8859-1 characters crash the call).
6. Encrypt ids as strings: `String(id)` – `encryptJs` rejects falsy values, including numeric `0`.
7. **One-time auth tokens (important):** ORDS modules that call `fs_portal_utility_pkg.validate_auth_token` (e.g. the attachment module, R16) reject a token that was already used (30-minute replay window). Therefore:
   - Generate a **fresh** token (`authCodeAc` / `encryptAC`) for **every** call – never cache a token in a variable.
   - A retry after a failed call must generate a new token; re-sending the old one returns "Token already used".

---

## 5. Mandatory Workflow

1. **Understand** – review all inputs.
2. **Checklist** – separate file (`02_Development_Checklist.md`), filled per application.
3. **User review and approval** – STOP; no implementation code before explicit approval.
4. **Generate, in this order:** A JSON → B HTML → C CSS → D JavaScript → E Buttons & event listeners. Each deliverable states file name, level, configuration location.
5. **Validate** – braces / syntax; variable names across JSON ↔ HTML ↔ JS; `callRest` endpoint, headers and body; imports; level placement.

---

## 6. Strict Code Generation Guardrails

1. Never assume table names, column names, endpoints, variable names or data types. Ask.
2. No partial or assumption-based code. Reuse approved patterns. Do not change working logic unnecessarily.
3. Keep Application / Flow / Page consistent. Always mention file name, configuration location, code placement.
4. Modular, maintainable, secure, reusable. Start/End comments for every logical group (Section 8). Include CSS when custom styling is needed.
5. No HTML document tags (`DOCTYPE`, `html`, `head`, `body`) – VBCS container only: `<div id="sampleDemo" class="demo-padding demo-container">`.
6. No sample / hardcoded data – REST only. Never change a user-specified colour; always ask the colour.
7. Scaffold stage: interactive elements carry `id` only; events are wired in Step 4-E.
8. No percentage margins on buttons.
9. `ArrayDataProvider2` tables are updated via `.data = ...`; do not rely on `fireDataProviderEvent` for them (see R08).
10. Use static `'$variables.x.y'` path strings in `assignVariable` / `resetVariables`.
11. Serial loops containing `await` use `for...of` (not `ActionUtils.forEach`).

---

## 7. JavaScript Rules (user rules – mandatory)

### 7.1 try / catch is mandatory
**Every JS block (action chain `run`, module function, event handler) MUST be wrapped in `try / catch`.** The `catch` must do something: show a user notification and/or log through `$application.functions.logError` / `console.error` when `DEBUG_MODE` is on, and **close any dialog or loading indicator that the block opened**. An empty `catch (error) {}` is not allowed in new code (the baseline samples contain several; they are listed in Section 12 and left as-is until the user approves a change).

Standard shape (use for every chain):

```js
async run(context, { event, originalEvent }) {
  const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;
  // <Chain name> - Start
  try {
    // ... work ...
  } catch (error) {
    await Actions.fireNotificationEvent(context, {
      summary: '<Short message>',
      message: (error && error.message) ? error.message : 'Unexpected error',
      type: 'error',
      displayMode: 'transient',
    });
  } finally {
    // close loading / progress dialogs opened by THIS chain
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' });
  }
  // <Chain name> - End
}
```

Rules: a `return` inside `try` still runs `finally`, so early-return branches do not leave dialogs open. Close in `finally` only what this chain opened.

### 7.2 Dialog flows use SEPARATE action chains (user rule)
Every confirmation / information dialog is driven by **three separate chains**, never one chain with branches:

| # | Chain | Does | Example (delete) |
|---|---|---|---|
| 1 | **Open chain** (row / page button) | Store the row key / status in page variables, then `callComponentMethod(<dialog>, 'open')` | `onClickDelete` (sets `currentRowId`, opens `#deleteDialog`) |
| 2 | **Ok chain** (dialog Yes / Ok button) | Open loading dialog → encrypt → REST call → handle result → close dialogs → refresh | `deleteBtnOkAC` |
| 3 | **Cancel chain** (dialog No / Cancel button, plus the dialog's close icon if used) | Only closes the dialog | `deleteBtnCancelAc` |

The **Ok** and **Cancel** chains are identical in every application for the same dialog; **only the REST endpoint and payload variable names change**. Reference: R10 (cancel + delete + about + pending + error dialogs).

### 7.3 Dialog and loading naming (observed convention)
Dialog ids: `deleteDialog`, `cancelDialog`, `aboutDialog`, `pendingDialog`, `errorDialog`, `loadingDialog`, `downloadProgressDialog`. Listener ids: `<button>Action` (e.g. `deleteBtnOkAction`). Chain names: `<Verb>Ac`, `onClick<Name>`, `on<Dialog>BtnOk`, `on<Dialog>BtnCancel`.

### 7.4 Excel export (user rule)
`exportExcelAC` / `onExportAC` is the **date-filter-based Excel export**: it re-uses the page's current `searchObj` (including the from / to date filters set by Smart Search), forces `in_limit` to a high value and `in_offset` to `0`, calls the `…Export` ORDS endpoint, then builds the workbook with SheetJS in chunks with a progress dialog. Columns are defined once in `COLUMN_DEFINITIONS`; dates are real `Date` objects (so Excel filter grouping works). Reference: R11.

---

## 8. Code Grouping and Comment Standards

Every logical section has Start and End markers (table, dialog, form, search, button, validation, service, page init, listener registration, CSS sections).

CSS:
```css
/* ========================================================================================================== */
/* Page Container Fit - Start */
/* ========================================================================================================== */
.oj-sp-public-primary-content-container { min-height: fit-content !important; }
/* Page Container Fit - End */
```
JavaScript:
```js
// ====================================================================
// Table Search - Start
// ====================================================================
// ...code...
// Table Search - End
```
HTML:
```html
<!-- ==================== Search Section - Start ==================== -->
<!-- ... -->
<!-- ==================== Search Section - End ====================== -->
```
JSON: no comments. Do not combine unrelated CSS groups; no large unstructured blocks.

Baseline CSS groups and theme values (`#01474d`, hover `#013540`, row hover `rgba(1, 71, 77, 0.05)`, 12px body) are in R04.

---

## 9. Page-Level (Smart Search) Standards – summary

Full code in R06–R12.
- Page JSON: `searchObj` (request), `searchObjEnc` (`{ payload }`), `adpSearch` (ADP2 table data), `vHasMoreRecords` (boolean), `paginationDisplay`, dialog helper variables (`rowKey`, `rowKeyStatus`, `currentRowId`, `clobMessage`, `about`, `postSearchVar`).
- Page load: `loadSmartSearch` → `updateSmartSearchPlaceHolder` → `searchAc`.
- Search request: `encryptAC(searchObj)` → `searchObjEnc.payload` → `authCodeAc` → ORDS search with header `x-authority-code`. Response fields: `OUT_COUNT`, `OUT_TOTAL_COUNT`, `OUT_HAS_NEXT` (`'Y'`/`'N'`), `P_OUTPUT`.
- Pagination: `in_offset` / `in_limit` are strings; Next adds the limit, Prev subtracts it (never below 0); display text is `(start-end of total items)`.
- Row actions (icons in the table): edit, history, cancel, delete, download, open Fusion deep link, pending-with, about, payment sync, error-details hyperlink.
- Export: see 7.4.

---

## 10. Server-Side Standards (ORDS + PL/SQL) – summary

Full code in R13–R17. These rules are the contract the VBCS chains rely on.

1. **One package + one ORDS module per entity.** Module `NWS<App>`, base path `/<app>/`, templates `search` (POST), `process` (POST), `dtl` (GET). Attachment modules add `upload`, `update`, `delete`, `download`.
2. **Tables / objects per entity:** sequence `<name>_s`, tables `<name>_t` (header + detail), indexes, views `<name>_v`, package `<name>_pkg`. Standard audit columns: `created_by`, `created_date`, `last_updated_by`, `last_updated_date`, `last_updated_login`, plus `object_version_num` for optimistic locking.
3. **`process_data` is the single write entry** (header `x-session-code` = method `POST` / `PUT` / `DELETE`, `x-entity-type` = `HDR` / `DTL`, `x-session-id` = primary key, body `{ "payload": "<encrypted JSON>" }`). It decrypts method, entity and key (`fs_security_pkg.fs_decrypt_data_time`), decrypts the payload (`fs_decrypt_data_large_time`), then routes to `post_data` / `put_data` / `delete_data`.
4. **Errors:** every procedure returns `p_err_code` `'S'` / `'E'` and `p_err_msg`; every body has `EXCEPTION WHEN OTHERS THEN ROLLBACK; p_err_code := 'E'; ...`. Use `fs_security_pkg.check_decryption_error` after each decrypt.
5. **Transactions:** write procedures commit on success and roll back on error. `nws_ref_number_pkg.next_number` does **not** commit – the caller's commit / rollback decides whether a reference number is consumed. Lock the header (`SELECT … FOR UPDATE`) before changing its lines.
6. **Optimistic locking:** `PUT` carries `object_version_num` in the payload (the column is `object_version_number` on header tables and `object_version_num` on the attachment table); `UPDATE … WHERE id = :id AND object_version_num = :ver`; zero rows ⇒ "Record not found, or changed by another user. Please refresh and try again."
7. **Search (`get_data`):** payload `{in_limit, in_offset, p_*…}`; returns `out_status`, `out_description`, `out_has_next` (`Y`/`N`), `out_total_count`, `out_count`, `p_output` (ref cursor). On error return an empty cursor (`SELECT * FROM dual WHERE 1 = 2`), never leave it unopened.
8. **Attachment module:** each value arrives in an encrypted `x-` header; the body is the raw file (BLOB). Categories `FILE` / `URL` / `TEXT`, 10 MB limit, version-checked update, `download` returns a BLOB cursor. Validates a one-time token via `fs_portal_utility_pkg.validate_auth_token`.
9. **Decrypt helper:** values from the client have `=` stripped. The attachment package re-pads (`RPAD(…, CEIL(LENGTH/4)*4, '=')`) before calling `fs_security_pkg`; follow the same pattern in every package that decrypts values.
10. **Table columns change per application** – the SQL samples are structure examples only.

---

## 11. Reusability Principle

For each new application the user supplies only: tables and structures, REST endpoints, Employee / Supplier field names, business-specific requirements. Everything else follows this file and the reference files. Do not rename variables, change defaults, data types or logic unnecessarily. Include service data providers and array data providers wherever required.

---

## 12. Known Observations (report to the user, do not silently fix)

**Application / flow level**
1. `loginInfoAC`, `encryptAC`, `authCodeAc` have empty `catch` blocks.
2. `encryptJs` rejects numeric `0` (use `String(id)`).
3. `secretKey` / `authCode` are client-side constants – obfuscation, not secrecy; the same key literal is also hard-coded in the server packages.
4. The client writes an **expiry** time in the payload; the server reads that time as a **creation** time and compares age to its limit (`fs_security_pkg` 60 min, `fs_portal_utility_pkg` 30 min). By reading the code the effective lifetime is therefore longer than the nominal one (client 60 min + server 60 min), and the auth token check (`decrypt_with_replay_check`) does not check the timestamp at all – only the replay table. Confirm the intended behaviour before changing either side.
5. `tryLoadXLSXCDN` sets `urlArgs` globally in `requirejs.config`, cache-busting every later module load. `loadXLSX()` is called un-awaited in the constructor.
6. Smart Search helpers hard-code ids (`freq_smartsearch-*`).
7. `mailValidation` message says 25 chars but max is 50; `phoneValidation` message says 20 but max is 15.
8. `FlowModule.historyJs` returns the same URL for every environment; `pcsSubmitBody.applicationName` contains the typo `CICSupplierInvoide`.
9. `userLogin` default and description hold real test GUIDs – keep out of production builds.

**Page level (Smart Search sample)**
10. `searchAc` calls `fireDataProviderEvent` on an ADP2 variable (unnecessary), has an empty `catch`, and skips `searchPopup = false` on the early return.
11. Prev button: `in_offset` is stored as a **number** while the HTML disables Prev on `in_offset === '0'` (string) – Prev is never disabled. `paginationDisplay` is typed `string` but Next / Prev write a number.
12. Empty `catch` in `onClickDownload`, `deleteBtnOkAC`, `onClickRefreshAc` leaves `#loadingDialog` open on error.
13. `onCancelBtnOk` has branches that return without closing `#cancelDialog` / `#loadingDialog`.
14. `onPendingWithAc` calls `$application.functions.encryptJs` directly (all other chains use `encryptAC`) and has no `try/catch`.
15. `deleteBtnOkAC` builds the auth code with `encryptAC` on `$constants.authCode` (functionally the same as `authCodeAc`; use `authCodeAc` for consistency).
16. `if (true)` leftovers in several chains; `searchAc.js` and `Search_Button_searchAc.js` are identical duplicates.
17. `Search.Js` `pastDate()` comment says 2 months but subtracts 6.
18. Unused constants `columnName`, `columnRaw`, `columnNameAdmin_copy`; both status selects bind to `searchObj.p_status_id`.
19. `integration_status_Error.js` contained scratch lines (hazard list, a localhost ORDS URL, dialog names); only `HyperlinkClickChain` is documented (R09).

**Server side**
20. `fs_security_pkg` spec header comment contains a stray SQL query; `fs_decrypt_data_permanent` contains a no-op `REPLACE(…, '/', '/')`; `validate_encrypted_external_token` hard-codes API keys (masked here).
21. `fs_security_pkg.fs_decrypt_data_large_time` computes age in whole minutes; `fs_decrypt_data_time` includes seconds.
22. `NWS_CONT_VISITOR_PKG` is an older dynamic-SQL style package (`sanitize_literal`) – not used as the template (outline only reviewed).

---

## 13. When Information Is Missing – Ask
Ask one clear question set (Add/Edit templates: one question at a time) about: table names / columns, endpoints, field names, data types, colour, popup vs inline editing, Action column, encryption vs standard search. Never fill gaps by guessing.

---

## 14. Reference File Registry

| ID | File | Level / Tech | Topic |
|---|---|---|---|
| R01 | `reference/application-level/R01_AppModule_Encryption_Helpers.md` | VBCS App | `WebAppJsCode.Js` |
| R02 | `reference/application-level/R02_App_JSON_Types_Variables_Constants.md` | VBCS App | `WebAppJson.json` |
| R03 | `reference/application-level/R03_Login_Flow_Chains.md` | VBCS App | login, `encryptAC`, `authCodeAc` |
| R04 | `reference/application-level/R04_App_CSS_Theme.md` | VBCS App | `Css_File.css` |
| R05 | `reference/flow-level/R05_FlowModule_Security_Toolbar_History.md` | VBCS Flow | FlowModule JS + JSON |
| R06 | `reference/page-smart-search/R06_Page_JSON.md` | VBCS Page | page JSON |
| R07 | `reference/page-smart-search/R07_Page_HTML.md` | VBCS Page | page HTML |
| R08 | `reference/page-smart-search/R08_Search_Pagination_Reset_Refresh.md` | VBCS Page | page load, search, paging, reset, refresh |
| R09 | `reference/page-smart-search/R09_Row_Action_Chains.md` | VBCS Page | create, edit, history, download, links, sync |
| R10 | `reference/page-smart-search/R10_Dialog_Patterns_Cancel_Delete.md` | VBCS Page | separate Open / Ok / Cancel chains |
| R11 | `reference/page-smart-search/R11_Excel_Export_SheetJS_DateFilter.md` | VBCS Page | `onExportAC` |
| R12 | `reference/page-smart-search/R12_Excel_Export_ExcelJS_Styled.md` | VBCS Page (optional) | ExcelJS tanker export |
| R13 | `reference/ords-plsql/R13_Ref_Number_Package.md` | SQL/PLSQL | reference number counter |
| R14 | `reference/ords-plsql/R14_Setup_CRUD_Package_ORDS.md` | SQL/PLSQL + ORDS | simple setup CRUD template |
| R15 | `reference/ords-plsql/R15_Header_Detail_Package_ORDS.md` | SQL/PLSQL + ORDS | header + detail (SMAC request, payment) |
| R16 | `reference/ords-plsql/R16_Attachment_Package_ORDS.md` | SQL/PLSQL + ORDS | attachments |
| R17 | `reference/ords-plsql/R17_Security_Token_Header_Contract.md` | SQL/PLSQL | `fs_security_pkg`, `fs_portal_utility_pkg`, headers |
| – | `reference/pending/README_Pending.md` | – | Add/Edit page, OIC, APEX (not yet provided) |

Existing project guardrails are linked, not copied: `vbcs_guardrail_main.md`, `Smart Search Guardrail Instruction.md`, `VBCS_AddEdit_Page_Guardrail_v2.md`, `VBCS_AddEdit_Reference_Patterns.md`, `VBCS_Conditional_Columns_Guardrail.md`, `VBCS_Excel_Export_Guardrail.md`, `VBCS_PDF_Generation_Guardrail.md`, `VBCS_PCS_ProcessOps_Guardrail.md`.

---

## 15. Final Objective
A reusable Oracle VBCS / Fusion VBS framework: for every new application the user supplies only the changed items (Section 11); everything else follows the approved standards above.
