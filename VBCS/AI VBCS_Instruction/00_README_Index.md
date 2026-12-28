# VBCS Master Framework – README / Index – v3

## What this set is
A reusable instruction set for Oracle VBCS / Fusion VBS custom applications (with ORDS and SQL / PL-SQL back end), built from the code you shared for the CIC Supplier Invoice application and the SMAC SQL / ORDS samples. Every application has the same structure; the samples show the pattern and the placeholders show what changes.

## Folder and file list

```
VBCS_Master_Framework/
├─ 00_README_Index.md                                   (this file)
├─ 01_MAIN_Master_Instructions.md                       standards, rules, registry (v3)
├─ 02_Development_Checklist.md                          Step-2 checklist (v3, no tick boxes, 22 sections)
├─ 03_Application_Mapping.md                            rule ↔ VBCS / VBS / OIC / ORDS / APEX / SQL
├─ 04_Code_Mapping.md                                   reference file ↔ source code ↔ where / when (v3)
├─ 05_Delivery_Format_Guardrail.md                      review checklist BEFORE code, single JS file, all-in-page-JSON (v1)
└─ reference/
   ├─ application-level/
   │  ├─ R01_AppModule_Encryption_Helpers.md            AppModule JS (encryption, loaders, helpers)
   │  ├─ R02_App_JSON_Types_Variables_Constants.md      Application JSON baseline (v3)
   │  ├─ R03_Login_Flow_Chains.md                       vbAfterNavigateListener, loginInfoAC, encryptAC (v3, no authCodeAc)
   │  └─ R04_App_CSS_Theme.md                           application CSS (#01474d theme)
   ├─ flow-level/
   │  └─ R05_FlowModule_Security_Toolbar_History.md     FlowModule JS + JSON + listener
   ├─ page-smart-search/
   │  ├─ R06_Page_JSON.md                               Smart Search page JSON
   │  ├─ R07_Page_HTML.md                               Smart Search page HTML
   │  ├─ R08_Search_Pagination_Reset_Refresh.md         page load, search, Prev / Next, reset, refresh
   │  ├─ R09_Row_Action_Chains.md                       create, edit, history, download, links, sync, error
   │  ├─ R10_Dialog_Patterns_Cancel_Delete.md           Open / Ok / Cancel chains: cancel, delete, pending, about
   │  ├─ R11_Excel_Export_SheetJS_DateFilter.md         onExportAC (date-filter Excel export)
   │  └─ R12_Excel_Export_ExcelJS_Styled.md             OPTIONAL styled export (needs decision)
   ├─ ords-plsql/
   │  ├─ R13_Ref_Number_Package.md                      yearly reference counter
   │  ├─ R14_Setup_CRUD_Package_ORDS.md                 simple setup table + ORDS
   │  ├─ R15_Header_Detail_Package_ORDS.md              header/detail packages + ORDS
   │  ├─ R16_Attachment_Package_ORDS.md                 attachments + ORDS
   │  └─ R17_Security_Token_Header_Contract.md          fs_security_pkg / fs_portal_utility_pkg / headers
   │  └─ R19_Oracle_Database_Reference_Generic.md       tables, indexes, views, comments, findings
   │  └─ R20_ORDS_EndPoint_Build_And_Test_List.md  ORDS module build + end point test list
   ├─ page-add-edit/
   │  └─ R18_AddEdit_Advanced_Page.md       Add / Edit page: layouts, toolbar, save, approval, child tables, attachments
   └─ pending/
      └─ README_Pending.md                              Add/Edit page, OIC, APEX placeholders
```

**Project guardrail (outside this folder, project root):**
- `VBCS_SmartSearch_UI_CSS_Guardrail.md` – Smart Search UI / CSS / chain corrections from testing (buttons, SDP endpoint + fetchChain, table templates, frozenEdge, filter wiring, `clearAllSmartSearchChips`, `onResetAc`, `onExportAC`, test list). **Read before every Smart Search page; wins over R01 / R08 / R11 samples.**

## Conventions inside the files
- **SAMPLE (as uploaded):** your code, unchanged except masking. Known issues are listed beside it, not silently fixed.
- **TEMPLATE (recommended):** a hardened version (try / catch / finally, consistent types) with `<PLACEHOLDERS>`. Marked as a proposal – it replaces the baseline only if you approve.
- Secrets, GUIDs, real e-mail addresses and environment URLs are masked as `<MASKED>`, `<GUID_MASKED>`, `<FUSION_BASE_URL_*>`, `<APPROVAL_HISTORY_APP_URL>`. Exception (user-approved, v3): the `secretKey` default value in R02.

## Assumptions (change any of them)
1. **ExcelJS (R12):** documented as an OPTIONAL, different-application pattern, not part of the baseline (the baseline says no new libraries).
2. `integration_status_Error.js`: only `HyperlinkClickChain` kept; scratch lines dropped.
3. Add/Edit page, OIC and APEX are placeholders until you upload them.
4. `NWS_CONT_VISITOR_PKG_01.sql` is not used as a template (older dynamic-SQL style); only its outline is referenced.
5. Where PAYMENT / SMAC packages are long, R15 embeds spec, helpers, `process_data`, `delete_data` and the ORDS module in full and points to the source for the long `post/put/get` bodies.

## Changelog
- 2026-12-28 – v3.3: R20 ORDS end point build and test list added.
- 2026-12-08 – v3: added `VBCS_SmartSearch_UI_CSS_Guardrail.md`; R03 without `authCodeAc`; MAIN, checklist, code mapping, R02 updated.
- 2026-12-14 – v3.2: R19 generic database reference added.
