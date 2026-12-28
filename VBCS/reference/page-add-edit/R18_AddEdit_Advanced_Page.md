# R18 – Advanced Add / Edit Page (`oj-sp-advanced-create-edit`) – FINAL v3

**Status:** FINAL v2 (2026-12-08) – baseline for every new Add/Edit page. Built from four uploaded samples, your decisions (§17) and the SMAC Payment build (v4.3, layout accepted).

**R18 is a set of four files – read all of them:**

| File | Holds |
|---|---|
| `R18_AddEdit_Advanced_Page.md` (this file) | rules, variables, listeners, page load, save family, child chains, validation / test lists |
| `R18A_AddEdit_HTML_Layout.md` | **pattern registry** + common HTML rules, shell, standard dialogs, JSON items, HTML self-check |
| `R18A_P1_Section_Cards_CIC.md` | P1 markup – section cards + child tabs (CIC) |
| `R18A_P2_Train_Wizard.md` | P2 markup – train / wizard (Tanker Master) |
| `R18A_P3_Header_Line_Table.md` | P3 markup – header card + line table (Tanker Transaction) |
| `R18A_PX_New_Pattern_Template.md` | template to add a future UI pattern |
| `R18B_AddEdit_Approval_Actions.md` | **copy-ready code**: toolbar (`getToolBarNew`), dispatcher, all action dialogs, listeners, Cancel chains, Ok chains (Save · Submit · Approve · Reject · Withdraw · Reassign · More Info · RPA · Cancel), approval inputs checklist |
| `R18C_AddEdit_New_Chat_Prompt.md` | prompt to paste in a new chat, corrections not to repeat, final self-check |

If this file and R18A (+ pattern files) / R18B differ on markup or chain code, **R18A / R18B win** (they are copied from the accepted page).
**Level / Tech:** VBCS Page + the Flow functions it depends on → ORDS (R13–R17)
**GitHub location:** `VBCS/reference/page-add-edit/R18_AddEdit_Advanced_Page.md` (§18)
**Read with:** `01_MAIN_Master_Instructions.md` (v3), `04_Code_Mapping.md`, `R03` (`encryptAC`, `loginInfoAC`), `R05` (FlowModule), `R08` (search / paging / refresh), `R10` (dialogs Open / Ok / Cancel), `R11` (export), `R15` (`process_data`), `R16` (attachments – server), `R17` (headers), `OtherFiles/VBCS_SmartSearch_UI_CSS_Guardrail.md` §1 (buttons), §2 (SDP), §8 (`onExportAC`).

| Sample | Source | Application | Layout | Teaches |
|---|---|---|---|---|
| **S1** | `base_code_v1` | CIC Supplier Invoice | Section panels + tabs | JS toolbar (`getToolBarNew`), dispatcher, role scenarios, receipts / attachments tabs |
| **S2** | `base_code_v2` | Tanker Master | Train / wizard | Section edit flags, Revise, single-file attachments, LOV search dialogs, number-to-words |
| **S3** | `base_code_v3` | Tanker Transaction | Header + line table | Table corner buttons, footer totals, line dialog |
| **S4** | `base_code_v4` | CIC Supplier Invoice (chains) | – | Page load, save family, all approval Ok chains via ORDS, cancel / withdraw / return-to-creator / reassign-to-previous, receipt line save + search, attachment upload / download,  |

**Baseline rule:** S1 + S4 (CIC) is the baseline for toolbar, dispatcher, save and approval chains. S2 gives the train layout, S3 gives the table / totals layout. Sample code is copied with structure unchanged; only table / column names, endpoints, variable names and business rules change (MAIN §1).

> **Masking:** no real e-mail (`zz.xx@yee.com`), hostname, GUID, auth code or encrypted literal appears in this file. No real endpoint name, URL, hostname or company name either: endpoints are placeholders (`{{…_ENDPOINT}}`, `<ExtensionID>:<service>/post<App>…`) – the real ids come from you per app in the checklist.

---

## 0. MANDATORY RULES

### Rule 1 – Three navigation parameters
| Variable | Type | Input | Required | Meaning |
|---|---|---|---|---|
| `pNavCode` | string | `fromUrl` | true | `CREATE` / `EDIT`. Drives `POST`/`PUT` (`onPageNaviFun`) and key `"0"` vs real id (`getPrimaryKey`). After the first save the page sets it to `EDIT`. |
| `pNavId` | string | `fromUrl` | true | Encrypted header id. Replaced by the `X-Session-Id` response header after the first save. |
| `taskId` | string | `fromUrl` | true | PCS task id. Value ⇒ approval mode (approver toolbar, window closes after an action). Empty / `null` / `undefined` / `"undefined"` ⇒ requester mode. |

Extras only when the screen needs them (list in checklist): `p<App>Type` (user type), `pOpenBy` (`fromCaller`), `pRawHeaderId` (decrypted header id, page variable – not an input), `trainVar` (train), `reviseStatus` (revise).

### Rule 2 – Every table: Refresh · Export · Add above the table + Prev / Next below
Markup: the chosen pattern file (P1 §4 tab card, P3 §4–5 line bar + table; copy exactly). Buttons right-aligned, `chroming="solid"`, class `oj-button-sm app-dark-btn`; white label and icon from the page `<style>` (R18A-P1 §2; P2 adds `hide-required-icon`, R18A-P2 §2) – inline `style` does not reach the inner label. Paging: outlined Prev / read-only `pagination-text-area` / outlined Next, class `oj-button-sm app-page-btn` (32 px), text `(a-b of t items)`.
No `table-header-bar` / `table-title` app.css classes and no invented hint text ("Save the request first…").
- Add is disabled until the header is saved (`pNavCode === 'CREATE'` ⇒ no header id yet) and when the page is read-only. (S4 `onAddAttachBtn` auto-saves the header first – use that pattern only for attachments, §11.3.)
- Read-only / history tables are **not** on the Add/Edit page (separate page).
- Row icons (edit / delete / download / about) in the first column: `template: "customTemplate"`, `frozenEdge: "start"`; delete / edit hidden or grey when read-only.

### Rule 3 – Every amount column has a total
1. Column: `"template": "numberformat"`, `"style": "text-align: right;"`, `"footerTemplate": "<field>Footer"`.
2. Footer shows the **grand total of all lines of the header** (decision Q3):
   - The child search is filtered by the header id.
   - The ORDS child search returns `P_TOTALS` = sum of each amount column over **all** lines of the header (not only the current page). The page stores it in `<child>Totals`.
   - If the endpoint has no `P_TOTALS` yet, the fallback is `calculateTotal(<child>ADP.data, '<field>')` – the checklist must say which one is used.
```html
<!-- ==================== Footer Total - <field> - Start ==================== -->
<template slot="<field>Footer">
  <div class="amount-total">
    <oj-bind-text value="[[ 'Total: ' + $functions.formatNumber($variables.<child>Totals.<field>) ]]"></oj-bind-text>
  </div>
</template>
<!-- ==================== Footer Total - <field> - End ====================== -->
```
3. Export: every amount column `type: 'number', total: true` (guardrail §8 adds the total row; export loads all lines so it equals the footer).
4. Amount format: CUR, 3 decimals, `1,234,567.890`.

### Rule 4 – Toolbar in JS (CIC pattern)
`secondary-actions="[[ $variables.aToolGeneric ]]"`; array built by `$flow.functions.getToolBarNew(...)` (CIC FlowModule, §7.1); one dispatcher chain with `switch(actionId)` (§7.2); every dialog has its own Open (handler) / Ok / Cancel chain. No static toolbar constants for new pages (S4 page load still assigns `toolDraft` / `toolDraftSup` on CREATE – replace with `getToolBarNew` called with status `DRA`).

### Rule 5 – Framework rules
try / catch / finally in every chain and function; dialogs opened by a chain are closed in `finally`; fresh `encryptAC` per value; call `application:encryptAC` exactly as the web app defines it (param `rawData` in the CIC app – §17 Q8); endpoint ids as you share them; no real secret / e-mail / hostname; `authCode` / `authCodeAttach` headers only when you confirm (MAIN §3 – they are optional; S4 uses them); unique element ids; Start / End comment markers; only CryptoJS + SheetJS.


### Rule 6 – HTML = R18A, no restyling
Styling inline + one page `<style>` block; wrapper `sampleDemo1 / componentDemoContent1 / mainContent1`; **every `oj-*` component has an id**; column rule: 2–3 cards in a row ⇒ `max-columns="1"`, a single card in its row ⇒ `max-columns="2" columns="2"` (R18A §1 H1–H13). The column rule is per pattern – P1: 2–3 cards ⇒ 1, single card ⇒ 2; P2: step panel ⇒ 4; P3: header ⇒ 2.

### Rule 7 – Approval = R18B, inputs first
Toolbar, dispatcher, dialogs and Ok / Cancel chains are copied from R18B. Approval chains are written only when the R18B §9 inputs (endpoint ids, `apprProcess`, `submitPCSPayload`, status list) are confirmed; until then the page ships with Save / Save and Close / About.

---

## 1. Files per Add/Edit page

| # | Deliverable | Configured in | From |
|---|---|---|---|
| 1 | Flow JSON: `actionValidation`, `pcsSubmitBody`, `submitPCSPayload` (`processName`, `callSubmitPackage`, `applicationName`, `applicationVersion`), `updateActionObj`, `responseComments` | Flow → JSON | S1 |
| 2 | FlowModule JS: `getToolBarNew` + helpers, `historyJs` | Flow → JS | S1 |
| 3 | Page JSON (variables, types, constants, SDPs, listeners, imports) | Page → JSON | S1–S4 |
| 4 | Page HTML (layout §4) + dialogs (§5) | Page → HTML | S1–S3 |
| 5 | CSS | Page / app CSS | §12 |
| 6 | PageModule JS (§10) | Page → JS | S1–S3 |
| 7 | Chains: page load, header load, save family, dispatcher, approval Ok / Cancel, child, attachment, LOV fetch, field change | Action Chains | S4 + S1 |

**No external approval JS module.** `resources/js/approvalProcess.js` is **not** used. PCS submit / re-submit goes through ORDS (`{{PCS_SUBMIT_ENDPOINT}}` pattern) with values from `$flow.variables.submitPCSPayload` (decision Q6).

---

## 2. Page variables

| Group | Names | Rule |
|---|---|---|
| Nav | `pNavCode`, `pNavId`, `taskId` (+ extras) | Rule 1 |
| Raw id | `pRawHeaderId` (string, `"0"` on CREATE) | Set by `loadHeader` (decrypt / response). Used for child filters and encryption. |
| Header | `post<App>ProcessVar` : `<App>HeaderType` | Has `object_version_num`, `status_code`, `status_name`, reference no, audit fields (`created_by`, `created_date`, `last_updated_by`, `last_updated_date`, `last_updated_login`). CREATE defaults from `loginInfoAC` (§6.1). No hard-coded user. |
| Long text | `original<Field>` (S4 `originalInvoiceNote`) | Only when a field > 200 chars is saved separately (`update<Field>AC`). |
| Toolbar | `aToolGeneric : object[]` | Rule 4 |
| Edit state | `isFieldDisable` (M1) or `bankEditVar` / `otherDisableVar` / `reviseStatus` (M2) | §6 |
| Header validation | `formValidation { <section>_validation }` | One key per `oj-validation-group id="<section>_validation"`; key name = group id. |
| Dialog validation | one string per action dialog: `pcs_app_validateForm`, `pcs_rej_validateForm`, `pcs_wd_validateForm`, `pcs_reas_validateForm`, `pcs_emp_validateForm`, `pcs_rpa_validateForm`, `pcs_rpa_ok_validateForm` (S4) | Group ids in HTML: `<action>ValidationGroup` (rename from S4 `validateForm`…`validateForm8`). |
| Approval | `approvalRoleCode`, `submitProcessCode`, `reassignPreObj`, `reassignToPrevious` | From `updateApproavalAction` / validation response. |
| Child | `<child>ADP : vb/ArrayDataProvider2` (`keyAttributes` = line id), `post<Child>ProcessVar`, `<child>Method`, `SearchObj_<Child> { in_limit, in_offset, p_<header_id> }`, `vHasMore<Child>Records`, `pagination<Child>Display`, `<child>Totals`, `validationObj.<child>form` | §9 |
| Attachments | `SearchObj_Attachment`, `attachmentADP` (+ role variants e.g. `attachmentADPEU`) | §11 |
| Encryption bodies | `encryptedBody { payload }` | Fresh per call |
| Export | `downloadProgress`, `isExporting`; constant `entityType` | guardrail §8 |
| About | `about { created_by, created_date, last_updated_by, last_updated_date, last_updated_login }` | §7.2 E |
| LOV | `get<Lov>ListSDP` | `endpoint` + `fetchChain` (guardrail §2, §11.4) |

**Constants:** `apprProcess`, `<child>Columns`, `SIZE_LIMIT`, `entityType`, `appType` (application). Optional only with your confirmation: `authCode`, `authCodeAttach`.

---

## 3. Listeners
| Listener | Chain | Params |
|---|---|---|
| `vbAfterNavigate` | `vbAfterNavigateListener` | `event` |
| `<pageId>SpPrimaryAction` | `AdvancedCreateAndEditPageTemplateSpPrimaryActionChain` (opens `#closeDialog`) | `event` |
| `<pageId>SpSecondaryAction` | `AdvancedCreateAndEditPageTemplateSpSecondaryActionChain` | `event`, `secondaryItem: {{$event.detail.secondaryItem}}`, `actionId: {{$event.detail.secondaryItem}}` |
| `<child>RefreshBtnAction` / `ExportBtnAction` / `AddBtnAction` / `PrevBtnAction` / `NextBtnAction` | §9 | `event`, `originalEvent` |
| row icons | `on<Child>Edit` / `Delete` / `Download` | `key`, `index`, `current` |
| file picker (row) | `lineFilePickerSelectChain` | `files: [[ Array.prototype.slice.call($event.detail.files) ]]`, `key`, `index`, `current` |
| dialog Ok / Cancel | `on<Action>Ok` / `<action>CancelAC` | `event`, `originalEvent` |
| LOV search text | `onsearch<Lov>` (fires SDP refresh) | `value`, `previousValue` |

---

## 4. Layout (decision Q5)

| Screen shape | Layout |
|---|---|
| Single form, no child table | **B – Train** = pattern **P2** (`R18A_P2_Train_Wizard.md`) |
| Header + 1 child table | **C – Header + line table** = pattern **P3** (`R18A_P3_Header_Line_Table.md`) |
| Header + 2+ child tables / role sections | **A – Section panels** = pattern **P1** (`R18A_P1_Section_Cards_CIC.md`) |
| New design | add a pattern with `R18A_PX_New_Pattern_Template.md` from an accepted base code |

The checklist states `Layout pattern: P<n>`; the user's choice wins over the screen-shape default (R18A §3).

Form columns: section panels (A / C) follow the column rule (Rule 6: cards side by side ⇒ 1, single card in its row ⇒ 2). Train steps (B) may use more columns: ≤ 6 fields → 2, 7–16 → 3, > 16 → 4. The checklist states layout + columns per section.

### 4.1 Shell (all layouts)
```html
<div id="mainContent">
  <!-- ==================== Advanced Create Edit - Start ==================== -->
  <oj-sp-advanced-create-edit id="<pageId>" page-title="<Page Title>" display-options.next="off"
    badge.status='[[ ($variables.<hdr>.status_code==="DRA")?"neutral":($variables.<hdr>.status_code==="APR")?"success":($variables.<hdr>.status_code==="REJ")?"danger":($variables.<hdr>.status_code==="PEN")?"info":"warning" ]]'
    badge.text="[[ $variables.<hdr>.<reference_no> ]]"
    primary-action.label="Close"
    secondary-actions="[[ $variables.aToolGeneric ]]" display-options.bottom-actions="on"
    on-sp-primary-action="[[$listeners.<pageId>SpPrimaryAction]]"
    on-sp-secondary-action="[[$listeners.<pageId>SpSecondaryAction]]">
    <div slot="main"> <!-- layout A / B / C --> </div>
  </oj-sp-advanced-create-edit>
  <!-- ==================== Advanced Create Edit - End ====================== -->
</div>
<!-- ==================== Dialogs - Start ==================== --> … <!-- ==================== Dialogs - End ==================== -->
```

### 4.2 Layout A – Section panels (S1)
Markup: **R18A-P1 §3–4** – `oj-panel` cards in flex rows (`flex: 1; min-width: 300px`), dark header strip, each editable card = `oj-validation-group id="<section>_validation" valid="{{ $variables.formValidation.<section>_validation }}"` + `oj-form-layout label-edge="start" label-width="45%" max-columns` by the column rule (Rule 6). Role / type scenarios with `oj-bind-if` (one commented block per scenario). Child tables in tabs, each with the Rule 2 bar.

### 4.3 Layout B – Train (S2)
`oj-train` steps 1…N-1 = sections, N = **Review and Confirm** (`readonly`, `hide-required-icon`). Step disabled when status `PEN`, or a previous section's group ≠ `valid`, or a required section attachment is missing (status ≠ `APR`). Section shown by `oj-bind-if` on `trainVar`. Bottom bar: Close (step 1), Back (2…N), Next (1…N-1, validates the current group first). Section form `label-edge="top" max-columns="4"`. Markup + chain contracts: **R18A-P2**.

### 4.4 Layout C – Header + line table (S3)
Markup: **R18A-P3** (P1 header cards allowed when the user asks). Header card (column rule of the pattern) → status / system card read-only → Rule 2 bar + header total (read-only) → `oj-table` (custom action column, `numberformat`, `Date`, footers) → paging bar (R07 style: Prev / `pagination<Child>Display` / Next) → line dialog (`#<child>Dialog`, validation group, Save & Close, Save & Add Another, Cancel; LOV editable only when `<child>Method === 'POST'`).

### 4.5 Field rules
System fields `disabled="true"`; editable fields bound to the edit-state flag; dates `dd-MMM-yyyy` converter with `min` chains; amounts number converter (3 decimals), right aligned, calculated amounts disabled; repeated validators as page constants; LOV popup search via read-only input + search icon (S2); unique ids.

---

## 5. Dialogs
Markup of every dialog: R18A §5 (standard), the pattern file (pattern dialogs) and R18B §5 (approval actions). Listener names: R18B §6.

| Dialog | Open (handler) | Ok chain | Cancel chain |
|---|---|---|---|
| `loadingDialog` | any | – | – |
| `downloadProgressDialog` | `<child>ExportAC` | – | – |
| `closeDialog` | primary Close | `closeOkBtnAC` (`navigateBack`, or `window.close()` when `taskId`) | `closeCancelBtnAC` |
| `submitDialog` | `handleSubmit` | `onClickSubmitOk` (§8.3) | `onClickCancelSubmitAC` |
| `approveDialog` / role variants (`approveCICDialog`, `approveEndDialog`) | `handleApprove` | `onPCSApproveOk` | `approveCancelAC` |
| `rejectDialog` | `handleReject` | `onPCSRejectOk` | `rejectCancelAC` |
| `withdrawDialog` | `handleWithdraw` | `onPCSWithDrawOk` | `withdrawCancelAC` |
| `reassignDialog` | `handleReassign` | `onPCSReassingOk` | `reassignCancelAC` |
| `reassignPreviousDialog` | `reassignToPrevioisDialogOpenAC` | `reassignToPreviousApproveOK` | `reassignPreviousCancelAC` |
| `moreinfoDialog` | `handleRequireMoreInfo` | `onPCSEmpMoreinfOk` | `moreinfoCancelAC` |
| `rpaDialog` | `handleApprMoreInfo` | `onPCSApprovMoreinfoOk` | `rpaCancelAC` |
| `apprResponseDialog` | `handleApprResponseMoreInfo` | `onPCSRPA_ResponseOk` | `apprResponseCancelAC` |
| `returnToCreatorDialog` | `returnToCreatorNew` | `returntoCreatorOk` | `returnToCreatorCancelAC` |
| `cancelDialog` | `handleCancelInfo` | `onPCSCancelOkBtn` | `cancelCancelAC` |
| `aboutDialog` | `handleAbout` | close only | – |
| `<child>Dialog` | `on<Child>AddAc` / `on<Child>EditAc` | `on<Child>SaveClose`, `on<Child>SaveAnother` | `<child>CancelAC` |
| `deleteDialog` | `on<Child>Delete` | `delete<Child>OkAC` | `delete<Child>CancelAC` |

Action dialog body: `oj-validation-group id="<action>ValidationGroup" valid="{{ $variables.pcs_<x>_validateForm }}"` → comment `required="true"` bound to `$flow.variables.responseComments`; reassign / RPA add approver LOV bound to `$flow.variables.updateActionObj.p_to_person_id`; more-info adds the `p_more_info_type` radioset. Ok button not disabled – the Ok chain validates.

---

## 6. Page load, header load, edit state

### 6.1 `vbAfterNavigateListener` (S4 pattern)
```
try
  open #loadingDialog
  if pNavCode === 'EDIT'
     callChain loadHeader                    // GET header by pNavId → post<App>ProcessVar, pRawHeaderId,
                                             // edit state (§6.2), approvalRoleCode, aToolGeneric = getToolBarNew(...),
                                             // then child searches + attachments
     app-specific flags (S4: supplierDirectAccess from supTypeVar.direct_po_access or taskId present)
  else  (CREATE) – run in parallel:
     a) callChain application:loginInfoAC → prefill preparer (employee) or supplier fields from
        $application.variables.empTypeVar / supTypeVar
     b) pRawHeaderId = '0'; isFieldDisable = false; header type field = p<App>Type;
        aToolGeneric = $flow.functions.getToolBarNew(taskId, 'DRA', userType, pOpenBy, null, null)
catch → error notification
finally → close #loadingDialog
```
S4 `Promise.all([...].map(fn => fn()))` is the VB parallel pattern – keep it.

### 6.2 Edit-state models
| Model | Use | Logic |
|---|---|---|
| M1 `isFieldDisable` | header + child pages | `pageFieldValidation(statusCode, taskId)`: editable `DRA`, `REJ`, `WR`, `RIM`, `RIA`; read-only `PEN`, `APR`, `CAN`, `RPA` |
| M2 section flags | train / revise pages | `setFormDisableState(context, taskId, statusCode)` |

---

## 7. Toolbar and dispatcher (CIC – baseline)
Full code: **R18B §2 (toolbar) and §3 (dispatcher)**.

### 7.1 FlowModule `getToolBarNew(taskId, statusCode, userType, appOpenBy, roleCode, roleName)`
Task ⇒ `getApprovalToolBar`, no task ⇒ `getNonApprovalToolBar`; supplier users drop `approvalHistory`.

| id | Label | Icon | When |
|---|---|---|---|
| `save` | Save | `oj-ux-ico-save` | no task; editable status |
| `saveClose` | Save and Close | `oj-ux-ico-save-and-close` | no task; editable status |
| `Submit` | Submit | `oj-ux-ico-page-success` | no task; `DRA` / `REJ` / `RIM` / `RIA` / `WR` / `WRW` |
| `withdraw` | Withdraw | `oj-ux-ico-withdraw-request` | no task; `PEN`; requester |
| `cancelinfo` | Cancel Request | `oj-ux-ico-cancel` | task + `PEN`, or `RIA` |
| `approve` / `reject` | Approve / Reject | `oj-ux-ico-check-circle` / `oj-ux-ico-close-circle` | task + `PEN` |
| `requireMoreInfo` | Request More Information | `oj-ux-ico-request-information` | task + `PEN` |
| `reassign` | Reassign | `oj-ux-ico-assign-to-me` | task + `PEN` |
| `apprMoreInfo` | Approver More Info | `oj-ux-ico-app-info` | task + `PEN` |
| `apprResponseMoreInfo` | Approver Response | `oj-ux-ico-app-info` | task + `RPA` |
| `returnToCreator` | Return to Creator | `oj-ux-ico-undo` | task + `PEN` (S4 chain exists; confirm per app) |
| `reassignPrevious` | Reassign to Previous | `oj-ux-ico-assign-to-me` | task + `PEN` (confirm per app) |
| `approvalHistory` | Approval History | `oj-ux-ico-clock-history` | non-supplier |
| `about` | About | `oj-ux-ico-information` | always |

### 7.2 Dispatcher `AdvancedCreateAndEditPageTemplateSpSecondaryActionChain` (S4 – copy structure)
`run` = `switch(actionId)` only, outer catch closes `#loadingDialog` and notifies. Helpers: `openLoading`, `closeLoading`, `openDialog(selector)`, `getEncryptedHeaderId` (encrypt header id), `callUpdateApproval(encryptId, appCheck)` → chain `updateApproavalAction` (`p_transaction_id`, `p_app_check`).

| Pattern | Ids | Steps |
|---|---|---|
| A Direct | `save` → `saveHeader`; `saveClose` → `saveHeaderClose` | – |
| B Submit | `Submit` | loading → `saveHeaderSubmit` must return `true` → encrypt `apprProcess` (`x-app-code`) + `pRawHeaderId` (`x-session-id`) → `{{COMMON_VALIDATION_ENDPOINT}}` → `P_ERR_CODE === 'E'` ⇒ notify; else `submitProcessCode = P_PROCESS_CODE` → close loading → open `#submitDialog` |
| C Lock check | `reassign`, `requireMoreInfo`, `apprResponseMoreInfo` (`appCheck=false`); `approve`, `reject`, `apprMoreInfo` (`appCheck=true`) | loading → `saveHdrApproval` → encrypt id → `callUpdateApproval` → close loading → `true` ⇒ open dialog, else "already processed" message |
| C1 Role | `approve` | after C: route by `approvalRoleCode` to the role dialog; business pre-checks (S4: end user + PO invoice needs ≥ 1 receipt line) |
| D Conditional | `cancelinfo` | `PEN` ⇒ C (`appCheck=false`) then `#cancelDialog`; else open `#cancelDialog` |
| E About | `about` | copy audit fields into `about` **first**, then open `#aboutDialog` |
| F History | `approvalHistory` | `saveHeaderSubmit` → encrypt `pRawHeaderId` → `$flow.functions.historyJs(appType)` → `navigateToFlow('approvalhistory', target 'parent', page 'approvalhistory-start', params lv_appr_request_code, lv_title, lv_transaction_id)` |

Every handler: `try { … } finally { closeLoading }` (fixes the S1/S4 early-return leak). `result === true` compare only (S4 also accepts `'true'` in approve – make `updateApproavalAction` return a boolean).

### 7.3 `updateApproavalAction` (contract – code not shared)
Input `p_transaction_id` (encrypted header id), `p_app_check` (boolean). Reads the current approval row for the logged-in approver and fills `$flow.variables.updateActionObj` (`p_action_id`, `p_instance_number`, `p_transaction_id`, `p_action_user_email`, …) and `approvalRoleCode`. Returns `true` when the approver may act, `false` when already processed. Send the chain if you want it copied exactly; otherwise it is generated from this contract in the checklist.

---

## 8. Save and approval chains (S4 – baseline)
Full code of the approval Ok / Cancel chains: **R18B §7–§8**. Inputs to collect first: **R18B §9**.

### 8.1 Save family
| Chain | After success | Returns |
|---|---|---|
| `saveHeader` | notify `P_ERR_MSG`, `loadHeader` (stay on page) | – |
| `saveHeaderClose` | `navigateBack` | – |
| `saveHeaderSubmit` | `loadHeader` (no notify) | `true` / `false` (used by Submit, Approve, History) |
| `saveHdrApproval` | approver-editable fields only (before C handlers) | – |

Common steps (all four):
1. Open `#loadingDialog`.
2. `showMessages` on every header validation group, then check every `formValidation.<group>` (same list – S4 lists differ between chains, keep one list per page).
3. Invalid ⇒ error notification "Please fill all required fields", `return` (false).
4. Set audit fields (`last_updated_login`, `created_by` = `$application.user` value used by the app), header type.
5. Long text field > 200 chars ⇒ store original, send `null` in the main payload, then `update<Field>AC(encryptId)` after save.
6. `onPageNaviFun(pNavCode)`, `getPrimaryKey(pNavCode, pRawHeaderId)`; encrypt in parallel: method, key, payload (+ `authCode` only if confirmed).
7. `callRest <ExtensionID>:ORDS/post<App>Process` headers `x-session-code` (method), `x-session-id` (key), `x-entity-type` (`HDR`) [or `x-authority-code` when confirmed]; body `{ payload }`.
8. `!response.ok` ⇒ error; `P_ERR_CODE === 'E'` ⇒ error with `P_ERR_MSG`.
9. Success ⇒ `pNavId = response.headers.get('X-Session-Id')`, `pNavCode = 'EDIT'`, then the chain-specific step.
10. `catch` ⇒ error notification; `finally` ⇒ close `#loadingDialog` (S4 `saveHeaderSubmit` finally – apply to all; remove the nested try blocks).

Recommended (TEMPLATE – proposal): one private `validateHeaderGroups(context)` helper per chain file so the group list is defined once.

### 8.2 Approval Ok chains – all through ORDS (no approvalProcess.js)
Common start: `showMessages` on the dialog group → invalid ⇒ notify, `return` → open `#loadingDialog` → `updateActionObj.p_comments = responseComments || '-'` → set `p_action_code` → `encryptedBody.payload = encryptAC(updateActionObj)` → `{{APPROVAL_UPDATE_ENDPOINT}}` (body) → `P_ERROR_CODE` (or `p_error_code`) must be `'S'`.

| Ok chain | `p_action_code` | After the approval update | Success end |
|---|---|---|---|
| `onPCSApproveOk` | `APPROVE` | pre-checks: `saveHeaderSubmit === true`, role attachment (`endUserAttachment`) → update → encrypt `taskId` → `{{OPA_TASK_OUTCOME_ENDPOINT}}` headers `P_COMMENT`, `P_OUTCOME: APPROVE`, `P_TASK_ID` → `P_HTTP_STATUS == 200` | notify → `window.close()` after 3 s |
| `onPCSRejectOk` | `REJECT` | same with `P_OUTCOME: REJECT` | notify → close window 3 s |
| `onPCSEmpMoreinfOk` | `MOREINFO` | encrypt `p_instance_number` → `{{OPA_STOP_ENDPOINT}}` headers `P_INSTANCE_ID`, `P_REASON` → `ok` | notify → close window 3 s |
| `onPCSApprovMoreinfoOk` | `RPA` (+ `p_more_info_type = 'RPA_DIRECT'`, `p_to_person_id` as string, `p_action_user_email` from `empTypeVar`) | OPA stop (**timeout tolerated** – info notification, continue) → `pCSSubmitBody` → encrypt `pRawHeaderId` → `{{PCS_SUBMIT_ENDPOINT}}` header `P_TRANSACTION_ID`, body `pCSSubmitBody` → `P_HTTP_STATUS == 201` | notify → close window 3 s |
| `onPCSRPA_ResponseOk` | `RPA_RESPONSE` | same as RPA (stop → re-submit) | notify → close window 3 s |
| `onPCSReassingOk` | `REASSIGN` | encrypt `p_instance_number` → `{{OPA_REASSIGN_ENDPOINT}}` header `P_INSTANCE_ID` → `ok` | notify → close window 3 s |
| `reassignToPreviousApproveOK` | `REASSIGN` | `{{REASSIGN_PREVIOUS_ENDPOINT}}` with `x-action_id`, `x-appr_role_id`, `x-comment`, `x-cur_appr_level`, `x-new_email`, `x-updated_by`, `x-new_appr_level`, `x-idcs_user`, `x-new_person_id` from `reassignPreObj` → `x-error_code === 'S'` → OPA reassign with `reassignToPrevious.approval_instance_num` | notify → close window 3 s |
| `onPCSWithDrawOk` | `WITHDRAW` | OPA stop (`P_REASON` = comment or "User withdrawn") | notify → `navigateBack` |
| `returntoCreatorOk` | – | `{{RETURN_TO_CREATOR_ENDPOINT}}` headers `x-action_id` (enc), `x-transaction_id` (enc), `x-process_code`, `x-updated_by`, `x-comment` → `P_ERROR_CODE 'S'` → OPA stop with encrypted `P_PCS_INSTANCE_NUM` | notify → close window 3 s |
| `onPCSCancelOkBtn` | – | `{{CANCEL_ENDPOINT}}` headers `x-session-id` (enc header id), `x-session-user` (enc), `p_cmd` (comment) → `p_err_code 'S'` → if `PEN`: OPA stop | notify → `taskId` ? `window.close()` : `navigateBack` |

`pCSSubmitBody` (RPA / RPA response / submit):
```js
{
  p_process_name:     $flow.variables.submitPCSPayload.processName,
  p_appr_process:     $variables.submitProcessCode || $constants.apprProcess,
  p_person_id:        $application.variables.isEmployee ? empTypeVar.person_id : supTypeVar.user_id,
  p_action_id:        $flow.variables.updateActionObj.p_action_id,
  p_type:             status_code === 'RIA' ? 'MORE_INFO' : 'INITIAL',
  p_trx_id:           <header id>,
  p_PACKAGE_CALL:     $flow.variables.submitPCSPayload.callSubmitPackage,
  applicationName:    $flow.variables.submitPCSPayload.applicationName,
  applicationVersion: $flow.variables.submitPCSPayload.applicationVersion
}
```
Every Ok chain: `catch` ⇒ error notification (persist for approve / reject); `finally` ⇒ close `#loadingDialog` and its own dialog, `resetVariables(['$flow.variables.responseComments'])`. Remove the `if (true)` / unreachable `else handleValidationError` blocks and the step-by-step `console.log` lines from S4.

### 8.3 Submit Ok (`onClickSubmitOk`) – chain not in S4
Built from the same pieces: validation group → loading → `pCSSubmitBody` with `p_type` (`INITIAL`, or `MORE_INFO` when `RIA`) and `p_action_id` empty → encrypt `pRawHeaderId` → `{{PCS_SUBMIT_ENDPOINT}}` (header `P_TRANSACTION_ID`) → `P_HTTP_STATUS == 201` → notify → `navigateBack`. Confirm the endpoint / body in the checklist.

### 8.4 Window close vs navigate back
| Opened from | After a final action |
|---|---|
| Worklist / e-mail (taskId present) | notify, `setTimeout(() => window.close(), 3000)` |
| List page (no taskId) | notify, `navigateBack` |

---

## 9. Child table chains (search-page pattern R08 + Rule 2 / 3)

| Chain | Steps |
|---|---|
| `load<Child>(rawHeaderId)` | `SearchObj_<Child>.p_<header_id> = rawHeaderId` → encrypt → `post<App><Child>Search` (`x-entity-type` header) → `OUT_COUNT >= 1` ⇒ `<child>ADP.data = P_OUTPUT`, `<child>Totals = P_TOTALS` (or `calculateMultipleTotals`), `vHasMore<Child>Records = OUT_HAS_NEXT === 'Y'`, `pagination<Child>Display = (start-end of OUT_TOTAL_COUNT items)`; `OUT_COUNT === 0` ⇒ `data = []`, totals 0, display `(0-0 of 0 items)` |
| `<child>RefreshAc` | open loading → `in_offset = "0"` → `load<Child>` → finally close |
| `<child>NextAc` / `<child>PrevAc` | `in_offset = String(offset ± limit)` (Prev never below `"0"`, always string – fixes R08 note) → `load<Child>` |
| `<child>ExportAC` | guardrail §8 `onExportAC` shape, filter `p_<header_id>`, high `in_limit`, `in_offset "0"`, amount columns `total: true` |
| `on<Child>AddAc` | `<child>Method = 'POST'`, reset `post<Child>ProcessVar`, open `#<child>Dialog` |
| `on<Child>EditAc` | copy row → `post<Child>ProcessVar`, `<child>Method = 'PUT'`, open dialog |
| `on<Child>SaveClose` / `on<Child>SaveAnother` (S4 `onReceiptSaveAnother`) | validation group (`showMessages` + `focusOn('@firstInvalidShown')`) → `lineId = post<Child>ProcessVar.<line_id> || 0`, method `lineId > 0 ? 'PUT' : 'POST'`, `<header_id> = pRawHeaderId` → encrypt method / key / payload in parallel → `post<App><Child>Process` headers `x-session-code`, `x-session-id`, `x-entity-type` (`DTL`) → `P_ERR_CODE 'S'` ⇒ notify, reset var, `load<Child>`, re-load header (totals) → SaveClose closes the dialog, SaveAnother keeps it open → finally close loading |
| `on<Child>Delete` → `delete<Child>OkAC` / `CancelAC` | R10 delete pattern, then `load<Child>` + header reload |

Paging bar under each child table (R07): Prev disabled when `in_offset === '0'`, Next disabled when `!vHasMore<Child>Records`.

---

## 10. PageModule JS
| Function | From | Use |
|---|---|---|
| `onPageNaviFun(navCode)`, `getPrimaryKey(navCode, key)` | S1 | save headers |
| `pageFieldValidation(statusCode, taskId)` | S1 | M1 |
| `setFormDisableState(context, taskId, statusCode)` | S2 | M2 |
| `validateFormJs` + `checkNullOrUndefined` (S1 version) | S1 | business required fields |
| `handleValidationError(groupId)` | S2 / S3 | `showMessages` + `focusOn` |
| `endUserAttachment(docs)` / `validateAttachments` | S1 / S2 | required documents |
| `calculateTotal`, `calculateMultipleTotals`, `formatNumber` (3 dp), `formatCurrency` (`CUR `) | S3 | Rule 3 |
| `numberToWordsWithDecimals` (Rials / Baisas) | S2 | amount in words |
| `formatDateToISO`, `cleanDateFields`, `getMonthDifference` | S2 | dates |
| `validateFile`, `validateFileType`, `getFileSizeLimit`, `formatFileSize` | S1 / S2 | uploads |
| `downloadFile(base64, name, type)` | S1 / S4 | download (S2 `downloadBase64File` equivalent) |

```js
// ==================== Amount Totals - Start ====================
calculateTotal(data, field) {
  try {
    if (!data || data.length === 0) return 0;
    return data.reduce((sum, row) => sum + (parseFloat(row[field]) || 0), 0);
  } catch (e) { return 0; }
}
calculateMultipleTotals(data, fields) {
  try {
    const totals = {};
    (fields || []).forEach(f => { totals[f] = this.calculateTotal(data, f); });
    return totals;
  } catch (e) { return {}; }
}
// Amount style 1,234,567.890
formatNumber(num) {
  try {
    if (num === null || num === undefined || num === '' || isNaN(num)) return '0.000';
    return parseFloat(num).toLocaleString('en-US', { minimumFractionDigits: 3, maximumFractionDigits: 3 });
  } catch (e) { return '0.000'; }
}
formatCurrency(num) {
  return 'CUR ' + this.formatNumber(num);
}
// ==================== Amount Totals - End ======================
```

---

## 11. Attachments and LOVs (S4)

### 11.1 Upload per row – `lineFilePickerSelectChain`
open loading → `validateFile(files[0], SIZE_LIMIT)` (invalid ⇒ persist error, return) → encrypt in parallel: row `document_id` (`x-session-id`), file name (`x-doc-name`), file type (`x-doc-type`), `String(object_version_num)` (`x-doc-obj`), user (`x-session-user`) [+ `authCodeAttach` → `x-authority-code` only if confirmed] → `callRest {{ATTACHMENT_UPLOAD_ENDPOINT}}`, **body = the raw File** (binary, not base64) → check `response.ok` → notify → `loadAttachment(pRawHeaderId)` → finally close loading.

### 11.2 Download – `onClickDownloadAttachment`
open loading → encrypt `key` (`x-session-id`) → `{{ATTACHMENT_DOWNLOAD_ENDPOINT}}` → check `ok`, `P_OUTPUT[0].document_file` → `$functions.downloadFile(document_file, document_name, document_type)` → notify → finally close loading.

### 11.3 Attachments on CREATE – `onAddAttachBtn`
If the header is not saved yet (`pRawHeaderId === '0'`): validate all header groups → save header (same as 8.1) → `pNavCode = 'EDIT'` → `loadHeader` so the attachment rows (document ids) exist. If already saved: nothing to do.

### 11.4 LOV fetch chain (guardrail §2)
```js
define(['vb/action/actionChain', 'vb/action/actions', 'vb/action/actionUtils'], (ActionChain, Actions, ActionUtils) => {
  'use strict';

  class get<Lov>Fetch extends ActionChain {
    /**
     * fetchChain of get<Lov>ListSDP (guardrail §2, R18 §11.4).
     * @param {Object} context
     * @param {Object} params
     * @param {{hookHandler:'vb/RestHookHandler'}} params.configuration
     */
    async run(context, { configuration }) {
      const { $page, $flow, $application, $constants, $variables } = context;

      // get<Lov>Fetch - Start
      try {
        const fetchOptions = configuration.hookHandler.context.fetchOptions || {};
        const text = fetchOptions.filterCriterion ? fetchOptions.filterCriterion.text : '';

        const callRestResult = await Actions.callRest(context, {
          endpoint: '<ExtensionID>:ords/get<Lov>',
          responseType: 'get<Lov>Response',
          hookHandler: configuration.hookHandler,
          requestType: 'json',
          // dependent LOV only: headers: { 'x-<name>': $variables.<hdrVar>.<field> },
          ...(text ? { uriParams: { searchVal: text } } : {}),
        });

        return callRestResult;
      } catch (error) {
        await Actions.fireNotificationEvent(context, {
          summary: 'Unable to load <lov>',
          message: (error && error.message) || 'Unexpected error',
          type: 'error',
          displayMode: 'transient',
        });
        throw error;
      }
      // get<Lov>Fetch - End
    }
  }

  return get<Lov>Fetch;
});
```
Dependent LOV refresh on a field change: `fireDataProviderEvent({ target: $variables.get<Lov>ListSDP, refresh: null })` (S4 `onsearchPONumber`).

---

## 12. CSS
No page-layout classes in app.css. Everything the page needs is in the **page `<style>` block at the top of the HTML (R18A-P1 §2; P2 adds `hide-required-icon`, R18A-P2 §2)**: hide `#<pageId>_h_cancelAction`, dark table header per child content id, `app-dark-btn` (white labels), `app-page-btn` (32 px), child dialog width. Theme = the app's existing theme (S1 `#1e4655`, S2/S3 `#084C4C` / border `#043f3f`); a different colour only when you give it. The CSS step of the generation order therefore delivers "no app.css change" unless the app needs a global class.

---

## 13. Generation order
Checklist → "approved" → Flow JSON → FlowModule JS → Page JSON → HTML → CSS → PageModule JS → page load / `loadHeader` → save family → dispatcher → action Open / Ok / Cancel chains → child chains → attachment chains → LOV fetch / field change → listeners → validation list → test list. One file per step.

Checklist must list: layout + columns, nav params + extras, header / child types, every table with its 3 buttons + paging, every amount column + total source (`P_TOTALS` or page sum), edit-state model + status list, toolbar matrix (§7.1 rows used), dialogs, every endpoint (id, method, headers, body, response codes), LOVs, attachment style, optional `authCode` use, theme.

## 14. Validation list
- 3 nav params `fromUrl`, required.
- Every table: Refresh / Export / Add + Prev / Next, all wired.
- Every amount column: `numberformat` + footer + template + export `total: true`; footer = header grand total.
- Toolbar id ↔ `case` ↔ handler ↔ dialog ↔ Ok + Cancel chain.
- Secondary listener passes `actionId: {{$event.detail.secondaryItem}}`.
- Every chain: try / catch / finally; loading dialog closed on every path.
- `encryptAC` called with the app's parameter name only.
- No external approval JS; PCS via ORDS endpoints.
- No duplicate ids; no real secret / e-mail / hostname / hard-coded user.
- SDPs: `endpoint` + `fetchChain`.
- HTML passes the R18A §7 self-check + the pattern file self-check; approval code passes the R18B §10 self-check.
- Page load opens / closes `#loadingDialog` safely (`toggleDialogSafe`: `customElements.whenDefined('oj-dialog')` + busy context) – avoids "Cannot access methods before element is upgraded".
- `aToolGeneric` has no JSON default; every variable / constant has a `description`.

## 15. Test list
CREATE / EDIT open · approval mode (taskId) · each toolbar button per status · Save / Save & Close / Submit (valid + invalid) · each approval Ok (success, update error, OPA error, OPA timeout for RPA) · window close vs navigate back · each table Add / Edit / Delete / Refresh / Export / Prev / Next · footer total = export total = header total after changes · attachment upload (size / type reject) and download · LOV search · read-only states.

---

## 16. Observations in the samples (report, do not silently fix)

**S1** – see DRAFT v1: 31 duplicate ids; About opens before data copy; mixed SDP styles; `if (true)` placeholders.
**S2** – encrypted literal defaults in page JSON (masked); `developerUser` (removed in v3); duplicate ids; double `disabled`; `{{ }}` on `badge.status`.
**S3** – listener `actionId: "{{$event}}"`; totals on one column only, page-only sums; `en-IN` / `₹`; hard-coded `created_by`; approve dialog not closed.
**S4**
1. `onReceiptSaveAnother` calls `application:encryptAC` with `plainText` and `JSON.stringify(...)`; every other S4 chain uses `rawData` with the object – use the app's `rawData` call everywhere.
2. Header validation-group lists differ between `saveHeader`, `saveHeaderClose`, `saveHeaderSubmit`, `onAddAttachBtn`; `formValidation.additional_details_validation_new` key vs group id `additional_details_validation_newid` – mismatch.
3. Nested try blocks, empty `catch` in `vbAfterNavigateListener`, `loadReceipt`, `get<Lov>Fetch`, `onReceiptSaveAnother`; `#loadingDialog` left open on several error paths (only `saveHeaderSubmit` has `finally`).
4. `handleSubmit` / `handleApprove` early returns skip `closeLoading`; `handleRequireMoreInfo` and role branches use `if (true)`; `isActive` computed but unused.
5. `handleAbout` opens the dialog before copying values.
6. `vbAfterNavigateListener` CREATE uses static `toolDraft` / `toolDraftSup`; the `pNavCode === 'CREATE'` check inside the EDIT branch can never be true.
7. `onPCSRejectOk` and `onPCSApproveOk` keep many `console.log` lines; reject logs `updateActionObj` (may contain e-mail) – remove.
8. `onPCSReassingOk`, `onPCSWithDrawOk`, `onPCSEmpMoreinfOk` validate outside try; `else handleValidationError(...)` unreachable.
9. `onPCSCancelOkBtn` never opens `#loadingDialog` but closes it; `navigateBack` runs before closing dialogs; error notification uses type `info`.
10. `returnToCreatorNew` opens and immediately closes the loading dialog after the lock check; result of `updateApproavalAction` ignored.
11. `reassignToPreviousApproveOK` sends unencrypted headers (comment, e-mail, person id) – confirm with R17.
12. `saveHeaderClose` / `saveHeader` set `created_by` on every save (also on update).
13. `loadReceipt` total via `reduce` on the page data only (Rule 3: use `P_TOTALS`); sets `receiptADP.refresh()` on an ADP2.
14. `lineFilePickerSelectChain` does not check `response.ok` / error code before "Upload Successful"; `Promise.all` with one item.
15. `x-authority-code` / `authCode` / `authCodeAttach` used throughout – optional under MAIN v3 (§17 Q10).
16. Stray text line `onAddAttachBtn validate the fields` between chains in the upload file.

---

## 17. Decisions (2026-12-08)
| # | Topic | Decision |
|---|---|---|
| Q1 | Endpoints / app type | You share endpoints per app; used as given. |
| Q2 | Theme | Keep app theme; change only when you give the colour. |
| Q3 | Totals | Child data filtered by header id; footer = grand total of all lines (`P_TOTALS` from ORDS, fallback page sum). |
| Q4 | Number format | [Country]: CUR, 3 decimals, `1,234,567.890`. |
| Q5 | Layout / edit model | By screen shape (§4); single form → train. |
| Q6 | `approvalProcess.js` | Not used. PCS via ORDS endpoints + `submitPCSPayload` flow variable. |
| Q7 | Toolbar | CIC `getToolBarNew` for all pages. |
| Q8 | `encryptAC` | Same as the web app code (`rawData`), no change. |
| Q9 | Read-only tables | Separate page. |
| Q10 | Child chains | Same as the search page (R08): search, Refresh, Prev / Next, Export. |
| Q11 | `authCode` header | Not used unless you confirm for an app (MAIN v3). |

---

## 18. GitHub placement
```
VBCS/
├─ AI VBCS_Instruction/
│  ├─ 00_README_Index.md            ← add page-add-edit/ to the tree
│  ├─ 01_MAIN_Master_Instructions.md ← §14 registry: R18
│  ├─ 02_Development_Checklist.md   ← Add/Edit section (§13 items)
│  └─ 04_Code_Mapping.md            ← "Page level – Add / Edit" row R18
└─ reference/
   ├─ page-add-edit/
   │  ├─ R18_AddEdit_Advanced_Page.md   (this file – rules)
   │  ├─ R18A_AddEdit_HTML_Layout.md    (pattern registry + common HTML)
   │  ├─ R18A_P1_Section_Cards_CIC.md   (P1 – section cards + tabs)
   │  ├─ R18A_P2_Train_Wizard.md        (P2 – train / wizard)
   │  ├─ R18A_P3_Header_Line_Table.md   (P3 – header + line table)
   │  ├─ R18A_PX_New_Pattern_Template.md (template for future patterns)
   │  ├─ R18B_AddEdit_Approval_Actions.md (toolbar, dialogs, Save / Submit / Approve / Reject … code)
   │  └─ R18C_AddEdit_New_Chat_Prompt.md  (prompt + corrections + self-check)
   └─ pending/README_Pending.md     ← Add/Edit row → done (R18)
```

## Changelog
- 2026-12-08 – FINAL v3: layouts A / B / C linked to R18A patterns P1 / P2 / P3 (registry + one file per pattern + PX template); column rule per pattern; references renumbered.
- 2026-12-08 – FINAL v2: split into R18 + R18A (HTML) + R18B (approval actions) + R18C (new-chat prompt) after the SMAC Payment build; Rule 2 now points to the accepted markup (no app.css classes); new Rules 6–7; column rule; CSS in the page `<style>`; validation list adds the R18A / R18B self-checks, safe loading dialog and variable descriptions.
- 2026-12-08 – FINAL v1: added S4 (page load, save family, all approval Ok chains through ORDS, cancel / withdraw / return to creator / reassign to previous, receipt line chains, attachment upload / download, LOV fetch); removed `approvalProcess.js`; CIC toolbar for all pages; child chains on the search-page pattern with Prev / Next and server grand totals; S4 observations; decisions Q6–Q11.
- 2026-12-08 – DRAFT v3: decisions Q1–Q5, Q8, Q9.
- 2026-12-08 – DRAFT v2: consolidated S1–S3, mandatory rules.
- 2026-12-08 – DRAFT v1: S1 only.
