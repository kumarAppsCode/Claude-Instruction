# Code Mapping – reference file ↔ source code ↔ when / where to use – v3

**Used with:** `01_MAIN_Master_Instructions.md`.
All source files below were uploaded as samples of ONE application. Names in the "Source file" column are the upload names; the code is embedded (masked) in the reference file.

> **v3 override:** `VBCS_SmartSearch_UI_CSS_Guardrail.md` replaces the `clearAllSmartSearchChips` (R01), `onResetAc` (R08) and `onExportAC` (R11) samples, and removes every `authCodeAc` call. When a row below says "also read the guardrail", read it before generating.

## 0. All pages (read first)

| File | Use when | Rule |
|---|---|---|
| `../vbcs-ui-guardrails.md` | Every page: dialogs, row action icons, comments, checklists, final check | Wins over R01-R18 where they differ |
| `../templates/step2-checklist-template.html` | New application: questions before the plan | Fill `DATA` only |
| `../templates/review-checklist-template.html` | Before any code: review list | Fill `DATA` only |

## 1. Application level

| Ref | Source file(s) | Configured in VBCS | Use when | Per-app change |
|---|---|---|---|---|
| R01 | `WebAppJsCode.Js` | Application → JavaScript | Every app: encryption, CDN loaders, helpers, Smart Search DOM helpers. **Use `clearAllSmartSearchChips` from guardrail §6** | none (reuse as-is) |
| R02 | `WebAppJson.json` | Application → JSON | Every app: types, variables, constants, listeners. Generated from the user's application JSON sample | id, urlId, displayName, Extension ID / service, login endpoints, `empType`/`supType` fields, `userLogin` |
| R03 | `vbAfterNavigateListener.js` (app), `loginInfoAC.js`, `encryptAC.js` | Application → Action chains + listener | Every app: login detection, encryption wrapper. **No `authCodeAc`** | Extension ID / service + endpoint names in `loginInfoAC` |
| R04 | `Css_File.css` | Application → CSS. **Also read `VBCS_SmartSearch_UI_CSS_Guardrail.md`** | Every Smart Search app | confirm colour |

## 2. Flow level

| Ref | Source file(s) | Configured in VBCS | Use when | Per-app change |
|---|---|---|---|---|
| R05 | `FlowModule.js`, `FlowModuleJson.Json`, `vbAfterNavigateListener.js` (flow) | Flow → JavaScript / JSON / listener | Flows with approval toolbar, history navigation, DevTools security. Flow JSON generated from the user's FlowModule JSON sample | process names, URLs, `cicType` branches |

## 3. Page level – Smart Search (always also read `VBCS_SmartSearch_UI_CSS_Guardrail.md`)

| Ref | Source file(s) | Configured in VBCS | Use when | Per-app change |
|---|---|---|---|---|
| R06 | `Search_Page_Json.Json` | Page → JSON | Every Smart Search page. SDPs need `endpoint` + `fetchChain` (guardrail §2); `searchContext` given separately (guardrail §5) | variables, types, columns, filters, LOVs |
| R07 | `PageHtml.html` | Page → HTML. **Also read `VBCS_SmartSearch_UI_CSS_Guardrail.md`** (buttons, table templates, frozenEdge) | Every Smart Search page | columns, templates, dialogs, buttons |
| R08 | `Search.Js`, `PageLoad.Js`, `searchAc.js`, `onClickRefreshAc.js`, `nextBtnAc.js`, `prevBtnAc.js` (`onResetAc` → guardrail §7) | Page → JS + chains | Search, paging, reset, refresh. Search header `x-entity-type` (no `authCodeAc`) | endpoint name, `searchObj` fields |
| R09 | `10_Create_Button`, `13_Edit_Button`, `14_History_Navigation`, `16_Download_Report`, `17_link_to_integration`, `21_Syn_Data_From_integration`, `integration_status_Error.js` (only `HyperlinkClickChain`) | Page → chains | Row / toolbar actions, hyperlink + error popup | page names, params, endpoints |
| R10 | `15_Cancel_Button` (+ `15a` Ok, `15b` Cancel), `22a_Delete_Button_Ok`, `22b_Delete_Button_Cancel`, `18_pending_with_` (+ `18a` Close), `19_about_Button_in_table` (+ `19a` Close) | Page → chains | Any dialog flow: Open / Ok / Cancel are separate chains | endpoint + payload variable names only |
| R11 | `onExportAC.js` → **use guardrail §8** | Page → chain | Excel export honouring date filters, `#downloadProgressDialog` | `COLUMN_DEFINITIONS`, endpoint, sheet / file name |
| R12 | `attachment.txt` (ExcelJS tanker export, `b2ad3785`) | Page → chain | OPTIONAL styled export – needs your decision | everything |
| R10B | Search review (corrections) | Page JSON / HTML / JS / chains | **Every Smart Search list page – read with R06–R10; wins over R06–R10 where they differ** (one page JSON with eventListeners and css imports, wired events, About column, Create saves header, `toggleDialogSafe`, try/catch/finally, cross-check before delivery) | endpoint ids, columns, `searchObj` fields |
| – | `filterCriterionListener` + `<app>searchconfig.json` + `searchContext` | Page → chain / `resources/data` / Page JSON | Every Smart Search page – delivered one by one (guardrail §5) | filters, tags, `searchObj` fields |
## 3b. Page level – Add / Edit (oj-sp-advanced-create-edit)
| Ref | Source | Configured in | When | Change per app |
|---|---|---|---|---|
| R18 | base_code_v1–v4 (CIC, Tanker Master, Tanker Transaction) | Flow JS + Page JSON / HTML / JS / chains | Every Add / Edit page | names, endpoints, fields, statuses, toolbar rows |
| R18D | SMAC Payment page review (corrections) | Page JSON / HTML / JS / chains + checklist | **Every Add / Edit page – read with R18; wins over R18 / R18A / R18B / R18C where they differ** (WHO columns, payload mapping, `status_code`, `getPageStatus`, toolbar matrix, encrypted `X-Session-Id`, child Add on CREATE, dialogs, no hard-coding) | status codes, WHO table, endpoint ids |


## 4. Server side

| Ref | Source file(s) | Run order | Use when | Per-app change |
|---|---|---|---|---|
| R13 | `APP_REF_NUMBER_PKG.sql` | 1 | Any entity needing a yearly reference number | application code only |
| R14 | `APP_SMAC_HAZARD_SETUP_PKG.sql` | – | Simple setup / master table (one table CRUD) | table, columns, names |
| R15 | `APP_SMAC_PAYMENT_PKG.sql`, `APP_SMAC_PKG.sql` (+ outline of `APP_CONT_VISITOR_PKG_01.sql`) | 2 (payment), 3 (request) | Header + detail transactions | tables, columns, business rules |
| R16 | `APP_SMAC_ATTACHMENT_PKG.sql` | 4 | Attachments for any transaction | `transaction_id` target table, ORDS module |
| R17 | `FS_SECURITY_PKG.sql`, `FS_PORTAL_UTILITY_PKG.sql` | before all | Shared by every package | none (shared; keys masked) |
| R19 | `R19_Oracle_Database_Reference_Generic.md` | before R13–R17 | Need tables, indexes, views, column comments or the object list for a new app | prefix, table and column names, lookup types |
| R20 | `R20_ORDS_EndPoint_Build_And_Test_List.md` | after tables + packages compile | Build the ORDS module and the end point test list (`<APP>_End_Points.md`) | module, base path, templates, headers, payloads |
## 5. Decision aids

| Situation | Go to |
|---|---|
| New app, first day | MAIN §3, R01–R04, checklist v3 |
| New Smart Search list page | Guardrail (whole file) → R06 → R07 → R08 → R09 → R10 → **R10B** (corrections, wins) → guardrail §8 |
| Add a confirm dialog | MAIN §7.2, R10 (copy Ok / Cancel, change endpoint) |
| New LOV / SDP | Guardrail §2 (endpoint + fetchChain) fetch chain pattern: R18D C17 |
| Smart Search filter not working | Guardrail §5 mapping table |
| New table with CRUD from VBCS | R14 (simple) or R15 (header + detail), then R17 |
| Need a document reference number | R13 |
| Attachments | R16 (ask about the one-time token header) |
| Excel export | Guardrail §8. R12 only if you approve it |
| After all code is delivered | Guardrail §9 – test list |
| Need an Add / Edit page | R18 → R18A (+ pattern) → R18B → **R18D** (corrections, wins) → R18C (prompt + self-check) |
| Add / Edit Save fails, field disabled wrongly, id / status problem | R18D C4–C9, C16 |
|Need DDL, indexes, views or column comments for a new table|R19, then R14 or R15
|Check a package for missing mandatory-field messages|R19 section 13
| Table and PL/SQL ready, need ORDS end points | R20 §4–§7, with R14 / R15 / R16 samples and R17 headers |
| Need the end point list to test one by one | R20 §8–§11 |


## Changelog
- 2026-12-28 – v3.3: R20 ORDS end point build and test list added.
- 2026-12-14 – v3.1: R18D row and Add / Edit decision aids added.
- 2026-12-08 – v3: guardrail added to R04 / R07 / Smart Search rows; R03 without `authCodeAc`; R08 / R11 / R01 overrides; filterCriterionListener row; decision aids updated.
- 2026-12-16 – v3.2: R10B Smart Search corrections guardrail added (R06–R10 review of the SMAC Request Search page).
