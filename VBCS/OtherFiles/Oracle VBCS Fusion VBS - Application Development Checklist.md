# Oracle VBCS / Fusion VBS – Application Development Checklist (Template) – v2 (extended)

**Used with:** `01_MAIN_Master_Instructions.md` (Step 2).
**Status of this checklist:** ☐ Draft ☐ Shared for review ☐ **Approved by user** (no code until this is ticked)

**Application name:** ____________  **Date:** ____________  **Version:** ____

How to use: fill every section for the current application. Items marked **[Baseline]** come from the approved Application-level files and normally stay unchanged. Items marked **[Provide]** must come from the user. Mark anything unclear as **[Question]** and ask before approval.

---

## 1. Application Architecture
- [ ] Application id / urlId / displayName **[Provide]**
- [ ] Default flow and list of Flows **[Provide]**
- [ ] List of Pages per Flow **[Provide]**
- [ ] Shell page / Fire Message configuration needed? (shell page only)
- [ ] Environments: LOCAL_DEV / DEV / UAT / LIVE (`appType`) **[Baseline]**

## 2. Level Requirements
- [ ] **Application level:** JS, JSON, variables, constants, types, listeners, chains, global functions, filters
- [ ] **Flow level:** items required (if any)
- [ ] **Page level:** items required (if any)
- [ ] Each variable / function / listener / chain assigned to a level, file name and configuration location

## 3. Security and Encryption
- [ ] Existing `encryptJs` format reused unchanged (AES-CBC, expiry|data, URL-safe Base64) **[Baseline]**
- [ ] `encryptAC` and `authCodeAc` reused **[Baseline]**
- [ ] `x-session-user` header on every ORDS call
- [ ] Global filtering mechanism confirmed
- [ ] `authCode`, `authCodeAttach` values for this app **[Provide]** (never printed in chat/docs)
- [ ] No new external libraries (only CryptoJS and SheetJS already approved)
- [ ] Numeric `0` ids cast to string before encryption
- [ ] Free-text values not placed in HTTP headers

## 4. Variables, Constants and Data Types
- [ ] Baseline variables kept: `empTypeVar`, `supTypeVar`, `isEmployee`, `isSupplier`, `loginGuid`, `userLogin`, `commonValidateonlyLetter` **[Baseline]**
- [ ] Baseline constants kept: `appType`, `authCode`, `authCodeAttach`, validations, `developerUser`, `secretKey`, `time`, `unit` **[Baseline]**
- [ ] New app-specific variables and constants (name, type, default, level) **[Provide]**
- [ ] Constants use `{ type, defaultValue }` format

## 5. JSON Structures and Default Values
- [ ] `empType` field list **[Provide]**
- [ ] `supType` field list **[Provide]**
- [ ] New page/flow types **[Provide]**
- [ ] Event listener registration (`vbAfterNavigate`, `vbEnter`)
- [ ] JSON validity (no comments, no trailing commas, CSP-safe expressions)

## 6. Service Connections and REST Endpoints
- [ ] Service connection name **[Provide]**
- [ ] Employee login endpoint **[Provide]**
- [ ] Supplier login endpoint **[Provide]**
- [ ] Business endpoints (name, method, request/response, headers) **[Provide]**
- [ ] Endpoint parameter types match PL/SQL output types

## 7. Tables and Data Providers
- [ ] Database tables and columns **[Provide]**
- [ ] Service data providers (name, endpoint)
- [ ] Array data providers (`ArrayDataProvider2`, key attribute)
- [ ] Table columns and the 7 required column attributes
- [ ] Pagination approach (toolbar structure) and page size

## 8. HTML and Oracle JET UI Components
- [ ] Container structure (no document tags)
- [ ] Components list (forms, tables, dialogs, collapsibles, LOVs)
- [ ] Imports required for every component used
- [ ] Input width `16rem` and placeholders on inputs (Add/Edit)
- [ ] Popup vs inline editing **[Question]**
- [ ] Action column required? **[Question]**
- [ ] Start/End HTML comments planned

## 9. CSS and Styling
- [ ] Theme colour **[Provide]** (baseline `#01474d`)
- [ ] Reuse baseline CSS groups; list new groups
- [ ] Header strip hidden for Smart Search pages
- [ ] Each group has Start/End comment in the standard format
- [ ] Responsive and print rules needed?

## 10. Buttons and Event Listeners
- [ ] Button list with ids (create, reset, refresh, export, previous, next, …)
- [ ] Listener name per button / per table (dedicated names)
- [ ] Binding between UI and JSON variables
- [ ] Event wiring done in Step 4-E (scaffold HTML has ids only)

## 11. Action Chains
- [ ] Login chain `loginInfoAC` reused **[Baseline]**
- [ ] New chains (name, level, params, return value)
- [ ] Serial loops use `for...of`
- [ ] Static `'$variables.x.y'` paths in `assignVariable` / `resetVariables`
- [ ] `callRest` body / endpoint verified per chain

## 12. Validations and Error Handling
- [ ] Field validators (required, regExp, length, mail, phone)
- [ ] try/catch with user-visible notification (no empty catch)
- [ ] Success, failure, loading and error scenarios

## 13. Dialogs, Notifications and Loading Indicators
- [ ] Dialogs (progress, delete confirm, add/edit)
- [ ] Fire Message in shell page (`messageADP`, `messageObj`, `vbNotification`)
- [ ] Loading / progress indicator usage

## 14. Navigation and Page Dependencies
- [ ] Navigation between pages / flows
- [ ] Parameters passed between pages
- [ ] Employee-only / Supplier-only page access rules **[Provide]**

## 15. Reusability and Code Dependencies
- [ ] Baseline Application-level files reused unchanged
- [ ] Sub-guardrails needed (Smart Search, Add/Edit, Excel, PDF, QR, PCS, Conditional Columns)
- [ ] Shared helpers from `AppModule` used (`encryptJs`, `loadXLSX`, `downloadFile`, date helpers)
- [ ] Baseline observations reviewed with the user (empty catch blocks, client-side secrets, etc.)

## 16. Code Grouping and Start/End Comments
- [ ] JavaScript groups listed
- [ ] HTML groups listed
- [ ] CSS groups listed
- [ ] JSON left comment-free

## 17. Deliverables and Placement Plan
| Order | Deliverable | File name | Level | Configured at |
|---|---|---|---|---|
| 1 | JSON | | | |
| 2 | HTML | | | |
| 3 | CSS | | | |
| 4 | JavaScript | | | |
| 5 | Events / buttons | | | |

## 18. Open Questions
1. 
2. 

## 19. Approval
- [ ] User reviewed the checklist
- [ ] Missing/incorrect items updated
- [ ] **Explicit approval received** → code generation may start

---

## 20. Server Side – SQL / PL-SQL / ORDS (added in v2)
- [ ] Entities: header only, or header + detail? Attachments needed? **[Provide]**
- [ ] Table names, columns, data types, keys, unique indexes, views **[Provide – columns change per app]**
- [ ] Sequence / table / index / view / package names follow `<name>_s / _t / _v / _pkg`
- [ ] Audit columns + `object_version_num` on every table
- [ ] Package procedures: `process_data`, `post_data`, `put_data`, `delete_data`, `get_data`, `get_data_detail` (R14 / R15)
- [ ] Decrypt helpers (`decrypt_token`, `decrypt_payload`) and `check_decryption_error` used after every decrypt
- [ ] `p_err_code` `'S'/'E'` + `p_err_msg` on every procedure; `ROLLBACK` in every `WHEN OTHERS`
- [ ] Reference number needed? (`nws_ref_number_pkg`, application code, year restart, no commit inside) (R13)
- [ ] Header locking (`FOR UPDATE`) before line changes; cascade rules for delete
- [ ] Search filters (payload `p_*` names), page size, sort order, empty-cursor on error
- [ ] ORDS module name, base path, templates (`search`, `process`, `dtl`), HTTP methods
- [ ] ORDS header parameters (`x-session-code`, `x-entity-type`, `x-session-id`, `x-authority-code` / `x-auth-token`) and OUT parameters
- [ ] Which token check this module uses: time-based decrypt only, or one-time token (`validate_auth_token`)
- [ ] Attachment rules: categories, max size, allowed types, mime mapping (R16)
- [ ] Run order of SQL scripts documented
- [ ] ORDS endpoints registered in the VBCS service connection

## 21. JavaScript Quality Gates (added in v2)
- [ ] Every JS block has `try / catch` (no empty catch)
- [ ] Every chain that opens `#loadingDialog` closes it in `finally`
- [ ] Dialog flows use three separate chains: Open, Ok, Cancel
- [ ] Fresh auth token generated per ORDS call (no cached token)
- [ ] Ids encrypted as strings (`String(id)`)
- [ ] Excel export (if any) uses `exportExcelAC` pattern with `COLUMN_DEFINITIONS` and date-filter based `searchObj`
- [ ] Notifications used for success and error
