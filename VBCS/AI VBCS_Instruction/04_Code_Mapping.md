# Code Mapping – reference file ↔ source code ↔ when / where to use

**Used with:** `01_MAIN_Master_Instructions.md`. Status: DRAFT for review.
All source files below were uploaded as samples of ONE application. Names in the "Source file" column are the upload names; the code is embedded (masked) in the reference file.

## 1. Application level

| Ref | Source file(s) | Configured in VBCS | Use when | Per-app change |
|---|---|---|---|---|
| R01 | `WebAppJsCode.Js` | Application → JavaScript | Every app: encryption, CDN loaders, helpers, Smart Search DOM helpers | none (reuse as-is) |
| R02 | `WebAppJson.json` | Application → JSON | Every app: types, variables, constants, listeners | id, urlId, service name, endpoints, `empType`/`supType` fields, secrets |
| R03 | `vbAfterNavigateListener.js` (app), `loginInfoAC.js`, `encryptAC.js`, `authCodeAc.js` | Application → Action chains + listener | Every app: login detection, encryption wrapper, auth code | service connection + endpoint names in `loginInfoAC` |
| R04 | `Css_File.css` | Application → CSS | Every Smart Search app | confirm colour |

## 2. Flow level

| Ref | Source file(s) | Configured in VBCS | Use when | Per-app change |
|---|---|---|---|---|
| R05 | `FlowModule.js`, `FlowModuleJson.Json`, `vbAfterNavigateListener.js` (flow) | Flow → JavaScript / JSON / listener | Flows with approval toolbar, history navigation, DevTools security | process names, URLs, `cicType` branches |

## 3. Page level – Smart Search

| Ref | Source file(s) | Configured in VBCS | Use when | Per-app change |
|---|---|---|---|---|
| R06 | `Search_Page_Json.Json` | Page → JSON | Every Smart Search page | variables, types, columns, filters, LOVs |
| R07 | `PageHtml.html` | Page → HTML | Every Smart Search page | columns, templates, dialogs, buttons |
| R08 | `Search.Js`, `PageLoad.Js`, `searchAc.js` (= `Search_Button_searchAc.js`), `onResetAc.js`, `onClickRefreshAc.js`, `nextBtnAc.js` (`11_Next_Button.js`), `prevBtnAc.js` (`12_Previous_Button.js`) | Page → JS + chains | Search, paging, reset, refresh | endpoint name, `searchObj` fields |
| R09 | `10_Create_Button`, `13_Edit_Button`, `14_History_Navigation`, `16_Download_Report`, `17_link_to_integration`, `21_Syn_Data_From_integration`, `integration_status_Error.js` (only `HyperlinkClickChain`) | Page → chains | Row / toolbar actions | page names, params, endpoints |
| R10 | `15_Cancel_Button` (+ `15a` Ok, `15b` Cancel), `22a_Delete_Button_Ok`, `22b_Delete_Button_Cancel`, `18_pending_with_` (+ `18a` Close), `19_about_Button_in_table` (+ `19a` Close) | Page → chains | Any dialog flow: Open / Ok / Cancel are separate chains | endpoint + payload variable names only |
| R11 | `onExportAC.js` (`9_Export_Excel_Button`) | Page → chain | Excel export honouring date filters | `COLUMN_DEFINITIONS`, endpoint, sheet / file name |
| R12 | `attachment.txt` (ExcelJS tanker export, `b2ad3785`) | Page → chain | OPTIONAL styled export – needs your decision | everything |

## 4. Server side

| Ref | Source file(s) | Run order | Use when | Per-app change |
|---|---|---|---|---|
| R13 | `NWS_REF_NUMBER_PKG.sql` | 1 | Any entity needing a yearly reference number | application code only |
| R14 | `NWS_SMAC_HAZARD_SETUP_PKG.sql` | – | Simple setup / master table (one table CRUD) | table, columns, names |
| R15 | `NWS_SMAC_PAYMENT_PKG.sql`, `NWS_SMAC_PKG.sql` (+ outline of `NWS_CONT_VISITOR_PKG_01.sql`) | 2 (payment), 3 (request) | Header + detail transactions | tables, columns, business rules |
| R16 | `NWS_SMAC_ATTACHMENT_PKG.sql` | 4 | Attachments for any transaction | `transaction_id` target table, ORDS module |
| R17 | `FS_SECURITY_PKG.sql`, `FS_PORTAL_UTILITY_PKG.sql` | before all | Shared by every package | none (shared; keys masked) |

## 5. Decision aids

| Situation | Go to |
|---|---|
| New app, first day | MAIN §3, R01–R04, checklist |
| New Smart Search list page | R06 → R07 → R08 → R09 → R10 → R11 |
| Add a confirm dialog | MAIN §7.2, R10 (copy Ok / Cancel, change endpoint) |
| New table with CRUD from VBCS | R14 (simple) or R15 (header + detail), then R17 |
| Need a document reference number | R13 |
| Attachments | R16 |
| Excel export | R11 (SheetJS). R12 only if you approve it |
| Debug "Token already used" / "Token expired" | MAIN §4.7, R17 |
