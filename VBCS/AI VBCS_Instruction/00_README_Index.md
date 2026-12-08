# VBCS Master Framework – README / Index

**Status:** DRAFT for user review. Nothing here has been saved to memory. After your approval the finalized instructions replace the two earlier memory files (Master Instructions and Checklist) instead of duplicating them.

## What this set is
A reusable instruction set for Oracle VBCS / Fusion VBS custom applications (with ORDS and SQL / PL-SQL back end), built from the code you shared for the CIC Supplier Invoice application and the SMAC SQL / ORDS samples. Every application has the same structure; the samples show the pattern and the placeholders show what changes.

## Folder and file list

```
VBCS_Master_Framework/
├─ 00_README_Index.md                                   (this file)
├─ 01_MAIN_Master_Instructions.md                       standards, rules, registry
├─ 02_Development_Checklist.md                          Step-2 checklist (21 sections)
├─ 03_Application_Mapping.md                            rule ↔ VBCS / VBS / OIC / ORDS / APEX / SQL
├─ 04_Code_Mapping.md                                   reference file ↔ source code ↔ where / when
└─ reference/
   ├─ application-level/
   │  ├─ R01_AppModule_Encryption_Helpers.md            AppModule JS (encryption, loaders, helpers)
   │  ├─ R02_App_JSON_Types_Variables_Constants.md      Application JSON baseline (secrets masked)
   │  ├─ R03_Login_Flow_Chains.md                       login, encryptAC, authCodeAc, listener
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
   └─ pending/
      └─ README_Pending.md                              Add/Edit page, OIC, APEX placeholders
```

## Conventions inside the files
- **SAMPLE (as uploaded):** your code, unchanged except masking. Known issues are listed beside it, not silently fixed.
- **TEMPLATE (recommended):** a hardened version (try / catch / finally, consistent types) with `<PLACEHOLDERS>`. Marked as a proposal – it replaces the baseline only if you approve.
- Secrets, GUIDs, real e-mail addresses and environment URLs are masked as `<MASKED>`, `<GUID_MASKED>`, `<DEVELOPER_EMAIL>`, `<FUSION_BASE_URL_*>`, `<APPROVAL_HISTORY_APP_URL>`.

## Assumptions I made (change any of them)
1. **ExcelJS (R12):** documented as an OPTIONAL, different-application pattern, not part of the baseline (the baseline says no new libraries).
2. `integration_status_Error.js`: only `HyperlinkClickChain` kept; scratch lines dropped.
3. Secrets masked everywhere.
4. After approval, the two earlier memory files are replaced, not duplicated.
5. Add/Edit page, OIC and APEX are placeholders until you upload them.
6. `NWS_CONT_VISITOR_PKG_01.sql` is not used as a template (older dynamic-SQL style); only its outline is referenced.
7. Where PAYMENT / SMAC packages are long, R15 embeds spec, helpers, `process_data`, `delete_data` and the ORDS module in full and points to the source for the long `post/put/get` bodies.
