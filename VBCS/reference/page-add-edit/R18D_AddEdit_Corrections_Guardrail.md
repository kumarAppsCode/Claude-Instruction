# R18D – Add / Edit Corrections Guardrail – v1

**Status:** v1 (2026-12-14). Built from your review of the SMAC Payment Add/Edit page (defects found, corrections given).
**Part of R18.** Read with `R18_AddEdit_Advanced_Page.md`, `R18A_AddEdit_HTML_Layout.md` (+ pattern file), `R18B_AddEdit_Approval_Actions.md`, `R18C_AddEdit_New_Chat_Prompt.md`.
**GitHub location:** `VBCS/reference/page-add-edit/R18D_AddEdit_Corrections_Guardrail.md`

**Precedence:** where R18 / R18A / R18B / R18C differ from this file on a topic below, **R18D wins** (these are your latest corrections). §19 lists the exact lines in the other files to patch. Everything not mentioned here stays as in R18–R18C.

**Why this file exists:** the same few mistakes (audit columns not mapped, status read from ids, fields disabled by the wrong flag, re-encrypted ids, hard-coded names) made Save fail or locked a Draft record. Every rule below has *Wrong → Right → How to check*, so the next page is generated correctly the first time.

> Masking: no URL, host, instance name, credential, token, GUID or real e-mail appears here. Endpoints are ids / placeholders (`<ExtensionID>:ords/<endpointId>`); e-mail placeholder is `zz.xx@yee.com`.

---

## 0. Rule index

| ID | Topic | One line |
|---|---|---|
| C1 | Checklist | Every checklist has a **sample UI flow** sketch |
| C2 | HTML start | Every Add/Edit page starts with the fixed wrapper |
| C3 | No hard-coding | No URL, credential, user name, id or e-mail in code or .md |
| C4 | Audit (WHO) columns | `defaultValue` on header **and** line types; `getPageSysdate()` in every page |
| C5 | Payload builders | Every table column is mapped; WHO columns included; null-safe |
| C6 | Status | Only `status_code` / `status_name`; no `defaultStatusId`, no `editableStatusIds`, no `status_id` logic |
| C7 | Edit state | `taskId` + `status_code` → JS → `isFieldDisable`; HTML only binds it |
| C8 | Toolbar | Built in JS from `status_code` + `taskId`; full button matrix in the checklist |
| C9 | Header save / load | `X-Session-Id` is already encrypted → `pNavId`; never re-encrypt; load header with `pNavId` |
| C10 | First-create save | No success message on the first (POST) save; keep it commented |
| C11 | Child Add | Enabled on CREATE; saves header first (silent), then opens the line dialog |
| C12 | LOV change chain | `updatedFrom === 'external'` ⇒ skip; try / catch / finally |
| C13 | Dialog buttons | Line dialog: Save & Add Another · Save & Close · **Cancel last**; confirm dialogs: Yes / No |
| C14 | Excel icon | `oj-ux-ico-export-excel-data` with white colour |
| C15 | Variables | Every variable / constant has a useful `description`; removed variables listed |
| C16 | Record stays editable | Draft record: add / edit / delete lines any number of times |
| C17 | LOV fetch chain | `get<Lov>Fetch` follows the `getMaterialFetch` pattern; search text goes in `uriParams.searchVal` |


---

## C1 – Sample UI flow in the checklist

**Rule:** Step-2 checklist (`02_Development_Checklist.md`, SMAC-style checklist) gets a section **"Sample UI flow"** *before* the field list. It is a sketch of the screen order so you can approve the layout before any code. The pattern (P1 / P2 / P3) is named next to it.

Use the notation: `header` = form card(s), `line` = child table, `Tab<n>` = tab, `|` = "contains".

```
A) header + 1 line table (P3)          B) header + 2 line tables (P1)         C) header + tabs (P1)
 header                                 header                                 header
   | line                                 | line                                  Tab1 - | line
                                          | line                                  Tab2 - | line2
```

Wireframe to put in the checklist (fill the real names):

```
┌ <Page title> ─────────────────────────────── [Status badge] ┐
│ Row 1:  [Card A: <fields>]   [Card B: <fields>]              │
│ Row 2:  [Status card (read-only)]   [System card (read-only)]│
│ ┌ Tab 1 <child 1> ──────────────────────────────────────────┐│
│ │ [Refresh] [Export] [Add]                                  ││
│ │ | edit | del | col1 | col2 | amount |                    ││
│ │ Footer: Total: 0.000          (Prev) (a-b of t) (Next)    ││
│ └───────────────────────────────────────────────────────────┘│
│ Toolbar (JS): Save · Save and Close · [Submit …] · About     │
└──────────────────────────────────────────────────────────────┘
```

**Check:** the checklist has the section, names the pattern, lists rows / tabs in the same order as the sketch.

---

## C2 – Page start (fixed)

Every Add/Edit HTML starts exactly like this (ids once per page; `<pageId>` = `<entity>AddEdit`, e.g. `paymentAddEdit`):

```html
<div id="sampleDemo1" class="demo-padding demo-container">
  <div id="componentDemoContent1" style="width: 1px; min-width: 100%;">
    <div id="mainContent1">
  <!-- ==================== Advanced Create Edit - Start ==================== -->
  <oj-sp-advanced-create-edit id="<pageId>" page-title="<Page Title>" display-options.next="off"
```

Dialogs sit after the wrapper (R18A §4). **Check:** first three `<div>` ids are `sampleDemo1`, `componentDemoContent1`, `mainContent1`.

---

## C3 – No hard-coding (URL, credential, user, id)

| Item | Wrong | Right |
|---|---|---|
| Endpoint | URL / host / instance name in code, JSON or .md | Endpoint id only: `<ExtensionID>:ords/<endpointId>` (id from your checklist) |
| Header name | "Normalising" `x_session_id` ↔ `x-session-id` | Exactly the name defined in the endpoint (checklist). Unsure ⇒ mark `⚠ CHECK` and list it in the validation list |
| Logged-in user | `$application.user.username`, typed name, GUID | `$application.user.fullName` (variable `auditUser`) |
| Secrets / tokens / keys / passwords | Literal in page JSON, JS, .md, answers | Constant **name** only; value supplied by you, never printed |
| E-mail | Real or invented address | `zz.xx@yee.com` |
| Process / app values | Typed in the chain | Flow variable `submitPCSPayload` / constant `apprProcess` (values from you) |
| Primary key | Number typed in a chain | From `pRawHeaderId` / row key |
| Libraries | New CDN loaders | Only CryptoJS + SheetJS (already loaded by R01) |

**Check (script, run on every generated file):**
```
grep -nE "https?://" <file>
grep -niE "(password|passwd|secret|token|apikey|api_key|authorization)[a-z_]*\s*[:=]\s*['\"][^'\"<{ ]" <file>
grep -nE "[A-Za-z0-9._-]+@[A-Za-z0-9.-]+\.[a-z]+" <file> | grep -v "zz.xx@yee.com"
grep -n "user.username" <file>
```
All four return nothing.

---

## C4 – Audit (WHO) columns: defaults on both tables

**Problem found:** WHO columns (`created_by`, `creation_date`, `last_updated_by`, `last_updated_date`, `last_updated_login`) were missing in the page variables and in the JS payload, so Save failed.

**Rule 1 – defaults in page JSON.** The header variable **and** the line variable both get the WHO defaults, plus the line's own id = 0:

```json
"defaultValue": {
  "<line_table>_id": 0,
  "created_by": "[[ $application.user.fullName ]]",
  "creation_date": "[[ $functions.getPageSysdate() ]]",
  "last_updated_by": "[[ $application.user.fullName ]]",
  "last_updated_date": "[[ $functions.getPageSysdate() ]]",
  "last_updated_login": "[[ $application.user.fullName ]]"
}
```
The header variable has the same five WHO keys with its own id key (`<header_table>_id`: 0).
Add the five WHO fields to the **type** of both tables (R02 / page types) if they are not there.

**Rule 2 – `getPageSysdate()` in every page's PageModule JS** ("each page level"; not in AppModule):
```js
getPageSysdate() {
  try {
    let today = new Date();
    const dd = String(today.getDate()).padStart(2, '0');
    const mm = String(today.getMonth() + 1).padStart(2, '0');
    const yyyy = today.getFullYear();
    return yyyy + '-' + mm + '-' + dd;
  } catch (e) {
    return '';
  } finally {
    // no resources to release
  }
}
```

**Rule 3 – user is `fullName`.**
```js
// WRONG
const auditUser = $application.user.username;
// RIGHT
const auditUser = $application.user.fullName;
```

**Check:** both types have the five WHO fields; both variables have `defaultValue` as above; `getPageSysdate` exists in the page JS; `grep "user.username"` is empty.

---

## C5 – Payload builders map every column

**Problem found:** payload defaults were not mapped in the JS code → `created_by` missing → Save failed (typically a NOT NULL WHO column on the table).

**Rules**
1. One builder per table: `build<Header>Payload(hdr, method, auditUser)` and `build<Line>Payload(dtl, method, auditUser)`. Same shape for both.
2. The builder has **one line per column** of the table (list taken from the checklist column table). A column is either mapped in the builder or listed in the checklist as "set by PL/SQL" – never silently missing.
3. WHO columns: `last_updated_by` and `last_updated_login` always; `created_by` on **POST only**; `object_version_num` on **PUT only**. Dates (`creation_date`, `last_updated_date`) are not sent – PL/SQL stamps them (confirm per table in the checklist).
4. Dates go through one helper (`toIsoDate`, or the existing `formatDateToISO` – one name per page). Text columns `|| ''`, numbers `Number(x) || 0`.
5. `status_id` is **not** defaulted or invented by the page (C6); the builder passes it through as received.
6. On error the builder returns `null`; **every caller checks `null`** → error notification, `return false`. Never send `null` as the payload.
7. Header builder also sends the header FK on the line builder (`<header_id>` = `pRawHeaderId` on POST).

```js
build<Header>Payload(hdr, method, auditUser) {
  try {
    const h = hdr || {};
    const payload = {
      // one line per business column of <HDR_TABLE>
      request_date: this.toIsoDate(h.request_date),
      <text_col>: h.<text_col> || '',
      <number_col>: Number(h.<number_col>) || 0,
      status_id: h.status_id,
      // WHO
      last_updated_by: auditUser,
      last_updated_login: auditUser,
    };
    if (method === 'POST') {
      payload.created_by = auditUser;
    } else {
      payload.object_version_num = Number(h.object_version_num) || 0;
    }
    return payload;
  } catch (error) {
    console.error('build<Header>Payload failed:', error);
    return null;
  } finally {
    // no resources to release
  }
}
```
⚠ In the SMAC sample the builder reads `h.object_version_number` and sends `object_version_num`. Use **one** name end-to-end, taken from the GET response and the ORDS payload; note it in the checklist.

**Check (add to validation list):** diff the builder keys against the checklist column list – no missing column; `created_by` only in POST branch; caller checks `null`.

---

## C6 – Status: `status_code` / `status_name` only

| Item | Wrong | Right |
|---|---|---|
| Default status on new record | Variable `defaultStatusId` in the page | **Removed.** PL/SQL sets the default status on POST |
| Editable list | Variable / constant `editableStatusIds` | **Removed.** The list lives inside one JS function (C7) |
| Logic input | `status_id` | `status_code` from the GET response |
| Status text on screen | `[[ $functions.getStatusLabel($variables.<hdrVar>.status_id) ]]` | `value="[[ $variables.<hdrVar>.status_name ]]"` |
| Missing in the payload | Guess / map by id | The GET response (ORDS / package) returns `status_id`, `status_code`, `status_name`. If your payload misses one, **add it** to the type, the response and the checklist (marked "added by Claude") |

```html
<oj-input-text id="statusInput" label-hint="Status" placeholder="Status" style="width: 100%;" disabled="true"
  value="[[ $variables.<hdrVar>.status_name ]]"></oj-input-text>
```
`getStatusLabel` is not generated any more. Confirmed codes: `DRA` Draft, `WD` Withdrawn, `REJ` Rejected, `RIM` Returned to me (all four: correct, then submit for approval). Read-only: `PEN`, `APR`, `CAN`, `RPA`, `RIA`. Any other code of an app comes from its status table – never guess; unconfirmed codes carry `⚠` (R18C #13).

**Check:** `grep -nE "defaultStatusId|editableStatusIds|getStatusLabel|isReadOnly\(" <files>` is empty.

---

## C7 – Edit state: JS decides, HTML binds

**Rule:** the page passes `status_code` (and `taskId`) to one JS function. It returns `true` = disabled. The result is stored in `isFieldDisable`. HTML only binds `$variables.isFieldDisable`.

`taskId` logic (your rule):
| `taskId` | Who is in the page | Result |
|---|---|---|
| present | approver acting on the request | always read-only (header + lines); only approval buttons |
| empty | requester / employee | editable only in the **editable status list** (confirmed): `DRA` draft – submit for approval; `WD` withdrawn – correct and submit; `REJ` rejected – correct and submit; `RIM` returned to me – correct and submit |
| empty + no status yet | new record (CREATE) | editable |

```js
getPageStatus(statusCode, taskId) {
  try {
    const hasTask = taskId !== undefined && taskId !== null && taskId !== '' && taskId !== 'undefined';
    if (hasTask) return true;                                   // approver session
    if (!statusCode) return false;                              // new record: no status yet
    const EDITABLE = ['DRA', 'WD', 'REJ', 'RIM'];               // confirmed 2026-12-14; all others read-only
    return !EDITABLE.includes(statusCode);
  } catch (e) {
    return true;                                                // fail closed
  } finally {
    // no resources to release
  }
}
```
Replaces `pageFieldValidation` and `isReadOnly(hdr, editableStatusIds)`. App-specific locks (e.g. payment status `PAID`) are a separate, named, checklist item – not part of the framework default.

**`loadHeader` – set after every GET and every save:**
```js
const hdr = <GET response header row>;
$variables.<hdrVar> = { ...hdr };
$variables.pRawHeaderId = String(hdr.<header_id>);              // from the response body
const statusCode = hdr.status_code;                              // NOT status_id
const taskId = $variables.taskId;
$variables.isFieldDisable = $functions.getPageStatus(statusCode, taskId);
$variables.aToolGeneric = $flow.functions.getToolBarNew(taskId, statusCode, <userType>, <pOpenBy>, <roleCode>, <roleName>);
```

**HTML – every editable field and every table button:**
```html
disabled="[[ $variables.isFieldDisable ]]"
```
```html
<!-- WRONG: status list inside the HTML -->
disabled="[[ !['DRAFT', 'REJ', 'RIM', 'RIA'].includes($variables.<hdrVar>.status_code) ]]"
```
**Check:** no status literal in any HTML; no `status_id` in any function; `isFieldDisable` is assigned in `loadHeader` and after child saves (C16).

---

## C8 – Toolbar from JS (full matrix)

1. `aToolGeneric` has **no** default in JSON (R18C #10). It is assigned in `vbAfterNavigateListener` (CREATE: `getToolBarNew(taskId, 'DRA', …)` with the app's draft code) and in `loadHeader` (C7), with a fallback in `finally`.
2. Any application with an approval flow gets the **normal** button set from `getToolBarNew` (R18B §2). The checklist lists the full matrix, then marks what is in scope:

| Button | id | When (no taskId / taskId) |
|---|---|---|
| Save · Save and Close | `save` · `saveClose` | editable status, no task |
| Submit | `Submit` | editable status, no task |
| Withdraw | `withdraw` | `PEN`, requester |
| Approve · Reject | `approve` · `reject` | task + `PEN` |
| Request More Information | `requireMoreInfo` | task + `PEN` |
| Attachment | – (tab / section, R18 §11) | toolbar shortcut `attachment` only if the checklist asks for it |
| Approval History | `approvalHistory` | non-supplier, always |
| About | `about` | always |

3. If the approval inputs (R18B §9) are not confirmed yet, the page ships a **stub** with the same ids: Save · Save and Close (editable only) + About. The stub is the framework function with fewer pushes – not a separate hand-written list – so adding Approve / Reject / History later is only adding `push` lines + dispatcher cases.
```js
// stub – same ids as the framework toolbar
getPageToolBar(readOnly) {
  try {
    const buttons = [];
    if (!readOnly) {
      buttons.push({ id: 'save', label: 'Save', icon: 'oj-ux-ico-save' });
      buttons.push({ id: 'saveClose', label: 'Save and Close', icon: 'oj-ux-ico-save-and-close' });
    }
    buttons.push({ id: 'about', label: 'About', icon: 'oj-ux-ico-information' });
    return buttons;
  } catch (error) {
    return [{ id: 'about', label: 'About', icon: 'oj-ux-ico-information' }];
  } finally {
    // no resources to release
  }
}
```
`readOnly` for the stub = `$functions.getPageStatus(statusCode, taskId)` (never `isReadOnly(hdr, editableStatusIds)`).
4. The toolbar is rebuilt after every `loadHeader` (status can change after Save / Submit).

---

## C9 – Header save and load: the id is already encrypted

**Problem found:** after the first save the page encrypted the returned id again and passed it to `loadHeader` – wrong.

**Facts:** ORDS returns the primary key in the `X-Session-Id` response header **already encrypted**. `pNavId` always holds an **encrypted** id.

**Save (POST, first create):**
```js
if (method === 'POST') {
  const newId = (response.headers && typeof response.headers.get === 'function')
    ? response.headers.get('X-Session-Id')
    : null;
  if (!newId) {
    throw new Error('Saved, but the new request id was not returned. Please refresh the list.');
  }
  $variables.pNavId = String(newId);        // already encrypted – no encryptAC
  $variables.pNavCode = 'EDIT';
}
```
No `pRawHeaderId = newId`. The raw id comes from the GET response in `loadHeader` (C7). Comments in code say "encrypted id", never "RAW id".

**`loadHeader` – no encryption step:**
```js
// const encrypt = (value) => Actions.callChain(context, {
//   chain: 'application:encryptAC',
//   params: { rawData: value },
// });

// pNavId is already encrypted: list page id on first open, X-Session-Id after the first save
let encHeaderId = $variables.pNavId;
// if (!encHeaderId) {
//   throw new Error('Header id is missing');
// }

// ⚠ CHECK: header name exactly as defined in the endpoint (C3)
const response = await Actions.callRest(context, {
  endpoint: '<ExtensionID>:ords/get<App>Hdr',
  headers: {
    '<x_session_id as defined>': encHeaderId,
  },
});
```
**Check:** `loadHeader` has no `encryptAC` call for the header id; `pNavId` is the only source of `encHeaderId`; save sets `pNavId` from `X-Session-Id` unchanged.
Child chains and approval chains that need an encrypted id still use a **fresh** `encryptAC` on `pRawHeaderId` (R18 Rule 5) – that is a different value.

---

## C10 – First-create save is silent

On the first save of a new record (`method === 'POST'`, header saved because the user pressed child **Add**) no success notification is shown. Keep the block in the chain, commented, so the developer can switch it on:
```js
// await Actions.fireNotificationEvent(context, {
//   summary: result.message || 'Saved successfully',
//   type: 'confirmation',
//   displayMode: 'transient',
// });
```
Applies to the header save used by `on<Child>AddAc` (C11) – i.e. `saveHeaderSubmit` (R18 §8.1: no notify). The toolbar **Save** keeps its normal notification. Errors are always shown.

---

## C11 – Child Add on a new record

R18 Rule 2 / R18A H8 disabled child **Add** on CREATE. **Changed:** Add is enabled; the chain saves the header first, then opens the line dialog – no "save first" warning.
```html
<oj-button id="<child>AddBtn" label="Add" class="oj-button-sm app-dark-btn" chroming="solid"
  style="background-color: #1e4655 !important; color: white !important;"
  disabled="[[ $variables.isFieldDisable ]]"
  on-oj-action="[[$listeners.<child>AddBtnAction]]">
  <span class="oj-ux-ico-plus" slot="startIcon" style="color: white !important;"></span>
</oj-button>
```
```
on<Child>AddAc
  try
    if pNavCode === 'CREATE'
       ok = await saveHeaderSubmit      // validation groups, POST, silent (C10), pNavId = X-Session-Id (C9), loadHeader
       if (ok !== true) return          // validation / save error already shown
    <child>Method = 'POST'; post<Child>ProcessVar = reset to its defaultValue (C4); open #<child>Dialog
  catch → error notification
  finally → close #loadingDialog
```
Refresh stays disabled while `pNavCode === 'CREATE'` (nothing to load). Colour `#1e4655` is the P1 theme – use the app colour from the checklist.

---

## C12 – LOV change chain (`updatedFrom`)

`updatedFrom === 'external'` = the application set the value; `'internal'` = the user selected it. Skip programmatic updates only.
```js
// WRONG: skips user selections
if (updatedFrom !== 'external') { return; }
// RIGHT
if (updatedFrom === 'external') { return; }
```
Template (Material Category → dependent Product LOV). Every chain keeps `finally`:
```js
define(['vb/action/actionChain', 'vb/action/actions', 'vb/action/actionUtils'], (ActionChain, Actions, ActionUtils) => {
  'use strict';
  class on<Lov>Change extends ActionChain {
    /**
     * <Lov> selected: store code and name, refresh the dependent LOV.
     * @param {Object} context
     * @param {Object} params
     * @param {any} params.valueItem
     * @param {string} params.updatedFrom
     */
    async run(context, { valueItem, updatedFrom }) {
      const { $page, $flow, $application, $constants, $variables } = context;
      // on<Lov>Change - Start
      try {
        // Skip only programmatic updates; user selections come as 'internal'
        if (updatedFrom === 'external') {
          return;
        }
        const data = valueItem && valueItem.data ? valueItem.data : null;

        $variables.<hdrVar> = {
          ...$variables.<hdrVar>,
          <lov>_code: data ? (data.<lov>_code || '') : '',
          <lov>_name: data ? (data.<lov>_name || '') : '',
        };

        await Actions.fireDataProviderEvent(context, {
          target: $variables.get<Dependent>ListSDP,
          refresh: null,
        });
      } catch (error) {
        await Actions.fireNotificationEvent(context, {
          summary: 'Unable to update <lov>',
          message: (error && error.message) ? error.message : 'Unexpected error',
          type: 'error',
          displayMode: 'transient',
        });
      } finally {
        // no resources to release
      }
      // on<Lov>Change - End
    }
  }
  return on<Lov>Change;
});
```
`fireDataProviderEvent` only for `vb/ServiceDataProvider` LOVs (learnings: ADP tables get `.data` assigned instead).
**Display rule for LOVs:** the select shows the **name** (`item-text`); code and name inputs are `disabled="true"`. Name input may be commented out ("developer will uncomment") when the select already shows it:
```html
<oj-select-single id="productSelect" label-hint="Product" required="true"
  data="[[ $variables.get<Lov>ListSDP ]]" item-text="<lov>_name"
  value="{{ $variables.post<Line>ProcessVar.<lov>_code }}" placeholder="Select <lov>"
  disabled="[[ $variables.<child>Method !== 'POST' ]]"
  on-value-item-changed="[[$listeners.<lov>ValueItemChange]]"></oj-select-single>
<oj-input-text id="productCodeInput" label-hint="Product Code"
  value="[[ $variables.post<Line>ProcessVar.<lov>_code ]]" disabled="true"></oj-input-text>
<!-- <oj-input-text id="productNameInput" label-hint="Product Name"
  value="[[ $variables.post<Line>ProcessVar.<lov>_name ]]" disabled="true"></oj-input-text> -->
```

---

## C13 – Dialog buttons

**Line dialog footer** (`<child>Dialog`) – Cancel is always present and **last**:
```html
<oj-button id="<child>SaveAnotherBtn" chroming="solid" label="Save &amp; Add Another"
  on-oj-action="[[$listeners.<child>SaveAnotherBtnAction]]"></oj-button>
<oj-button id="<child>SaveCloseBtn" chroming="callToAction" label="Save &amp; Close"
  on-oj-action="[[$listeners.<child>SaveCloseBtnAction]]"></oj-button>
<oj-button id="<child>CancelBtn" chroming="outlined" label="Cancel"
  on-oj-action="[[$listeners.<child>CancelBtnAction]]"></oj-button>
```
**Confirm dialogs** (delete, close, withdraw …): labels **Yes / No**, order **Yes first, then No** – in every HTML file:
```html
<oj-button id="deleteOkBtn" chroming="danger" label="Yes"
  on-oj-action="[[$listeners.deleteOkBtnAction]]"></oj-button>
<oj-button id="deleteCancelBtn" chroming="outlined" label="No"
  on-oj-action="[[$listeners.deleteCancelBtnAction]]"></oj-button>
```
(`danger` for delete, `callToAction` for the other confirm dialogs; No is always `outlined`.) R18A §5 and R18B dialogs currently have No first – swap them (§19).

**Check:** every line dialog has Save & Add Another, Save & Close, Cancel (3 ids, 3 listeners, 3 chains); no "OK" labels on confirm dialogs.

---

## C14 – Excel export icon

Every Export button (all patterns, header and child):
```html
<span class="oj-ux-ico-export-excel-data" slot="startIcon" style="color: white !important;"></span>
```
Same for Refresh (`oj-ux-ico-refresh`) and Add (`oj-ux-ico-plus`): inline `color: white !important` (class CSS does not reach the slotted icon).

---

## C15 – Variables and constants

1. **Every** variable and constant in page / flow / app JSON has `description`: *what it holds + why it is used (+ where)*. No empty or generic text.
```json
"deleteDtlKey": {
  "type": "string",
  "defaultValue": "",
  "description": "Current row key taken when the delete icon is clicked; used by the delete Ok chain to delete that row"
},
"paginationPaymentDtlDisplay": {
  "type": "string",
  "defaultValue": "(0-0 of 0 items)",
  "description": "Text shown between Prev / Next under the line table (a-b of total items)"
}
```
2. **Not generated any more** (do not re-create): `defaultStatusId`, `editableStatusIds`, a default value for `aToolGeneric` (`"type": "object[]"` only), a `getStatusLabel` function, `isReadOnly(hdr, editableStatusIds)`.
3. If a variable is asked about ("why this variable?") and has no real use ⇒ remove it, do not defend it.
4. `isFieldDisable` description: "true = header fields and line buttons are disabled; set from status_code and taskId by getPageStatus".

---

## C16 – A Draft record stays editable

**Problem found:** header in `DRA`; after the first line was added the line table's edit / delete turned disabled. It must stay editable for any number of add / update / delete actions while the status is editable.

**Cause to avoid:** edit state taken from `status_id` against a list variable (or from a stale / not-returned value). **Rules**
1. Row icons (edit / delete) and **Add** bind `$variables.isFieldDisable` only (C7). No per-row status logic.
2. After every child save / delete the chain reloads the header (R18 §9) so `status_code` is fresh, and `isFieldDisable` + `aToolGeneric` are recomputed from it (C7 block).
3. The GET header response always carries `status_code` (C6).

**Test (add to R18 §15):** new record → Save header → status `DRA` → Add line 1 (edit + delete + Add still enabled) → Add line 2 → edit line 1 → delete line 2 → Save → reopen: still editable; same with `WD` / `REJ` / `RIM`; `PEN`, `APR`, `CAN`, `RPA`, `RIA` read-only; opened with `taskId`: read-only + approval buttons.

---
## C17 – LOV fetch chain (`getMaterialFetch` pattern)

Every `fetchChain` of a `vb/ServiceDataProvider` uses this pattern (confirmed sample: `getMaterialFetch`).

| Item | Wrong | Right |
|---|---|---|
| Search text | `filterCriterion?.text` | `const fetchOptions = configuration.hookHandler.context.fetchOptions \|\| {};` then `const text = fetchOptions.filterCriterion ? fetchOptions.filterCriterion.text : '';` |
| Search parameter | `searchVar` | `uriParams: { searchVal: text }` (only when `text` is not empty) |
| On error | `console.error` and `return null` | `fireNotificationEvent` (type error, transient), then `throw error` |
| Dependent LOV | parent value read inside PL/SQL guess | parent value sent in `headers`, e.g. `headers: { 'x-material_category_code': $variables.<hdrVar>.material_category_code }` |
| Structure | bare `run` | full `define([...])` wrapper, `// <name> - Start` / `- End` markers |

**Check (add to validation list):** no `?.` and no `return null` in any `*Fetch` chain; the catch block notifies and rethrows; `searchVal` is the only search parameter name.
---

## 17. Validation list (add to R18 §14)

- C1 section "Sample UI flow" present in the checklist.
- C2 wrapper ids correct.
- C3 four grep checks empty; no hard-coded endpoint URL / header literal other than the endpoint definition.
- C4 WHO defaults on **both** variables; `getPageSysdate()` in the page JS; `fullName` used.
- C5 builder keys = checklist column list; `created_by` POST only; `object_version_num` PUT only; callers check `null`.
- C6 no `defaultStatusId`, `editableStatusIds`, `getStatusLabel`, `status_id` logic; status input bound to `status_name`.
- C7 `getPageStatus(statusCode, taskId)`; `isFieldDisable` assigned in `loadHeader`; HTML has no status literals.
- C8 toolbar matrix in the checklist; `aToolGeneric` has no default; rebuilt after every `loadHeader`.
- C9 `pNavId` from `X-Session-Id` unchanged; `loadHeader` has no header-id encryption.
- C10 first-create success notification present but commented.
- C11 child Add enabled on CREATE, saves header first.
- C12 guard is `=== 'external'`; chain has try / catch / finally.
- C13 line dialog ends with Cancel; confirm dialogs Yes / No.
- C14 white icons on Refresh / Export / Add.
- C15 every variable and constant has a description.
- C16 Draft test (above) passed.
- C17 Every `*Fetch` chain follows C17 (no `?.`, no `return null`, notify + throw, `searchVal`).
---

## 18. Final self-check before sending code (adds to R18C §4)
R18C §4 + R18A §7 + R18B §10 + the 16 items above. Report to you: files read (GitHub paths), the checklist items marked `⚠ CHECK`, and any status code / header name / version-column name that was not confirmed.

---

## 19. Patches to the other framework files (so the files stop contradicting)

| File | Where | Change |
|---|---|---|
| `R18_AddEdit_Advanced_Page.md` | Rule 2 (Add disabled until header saved) | Add enabled on CREATE; saves header first (C11). Keep Refresh disabled on CREATE |
| | §2 Header row / Rule 5 / §8.1 step 4 | WHO `defaultValue` on header **and** line; `created_by` POST only; user = `fullName` (C4, C5) |
| | §6.2 M1 (editable `DRA`, `REJ`, `WR`, `RIM`, `RIA`) | `getPageStatus(statusCode, taskId)`; editable = `DRA`, `WD`, `REJ`, `RIM` (C7) |
| | §8.1 step 9 | `pNavId` = `X-Session-Id` (already encrypted); no re-encrypt (C9) |
| | §10 function table | add `getPageSysdate`, `getPageStatus`, `toIsoDate`; remove `pageFieldValidation` |
| | §11.4 LOV fetch chain | replace the code block with the C17 pattern; change `searchVar` to `searchVal` |
| | §14 / §15 | add R18D §17 list and the C16 test |
| `R18A_AddEdit_HTML_Layout.md` | §5 delete / close dialogs and R18B §5 confirm dialogs | Yes button first, No second (C13) |
| | H8 | child Add is not disabled on CREATE; §5 line dialog footer order = SaveAnother · SaveClose · Cancel (C13) |
| `R18A_P1_Section_Cards_CIC.md` | §3.2 status input; child Add button | `status_name` instead of `getStatusLabel(status_code)`; Add disabled = `isFieldDisable` only (C6, C11) |
| `R18A_P3_Header_Line_Table.md` | Export button icon | add `style="color: white !important;"` (C14) |
| `R18B_AddEdit_Approval_Actions.md` | §1 status table | editable = `DRA`, `WD`, `REJ`, `RIM` only (`WR`/`WRW`/`RIA` no longer editable); §1 note on numeric `status_id`: remove "map in `getStatusLabel()`"; status comes from the response (C6) |
| `R18C_AddEdit_New_Chat_Prompt.md` | §1 file list; §3 table | add R18D to the read list; add corrections 17–33 = C1–C17 |
| `04_Code_Mapping.md` / `00_README_Index.md` | page-add-edit rows / tree | add R18D; New LOV / SDP row: fetch chain pattern = R18D C17 |
| `02_Development_Checklist.md`, `SMAC_Payment_Approval_Checklist.md` | new section | "Sample UI flow" (C1); toolbar matrix (C8) |
| `R02_App_JSON_Types_Variables_Constants.md` | `secretKey` default | documented exception for the application JSON only; never copy into page code or answers. Decide whether to keep or replace with a constant name |
| `R02`, `R14`, `R15` | sample e-mails other than `zz.xx@yee.com` | replace with `zz.xx@yee.com` (C3) |
| `VBCS_SmartSearch_UI_CSS_Guardrail.md` | §2 fetch chain template | remove "⚠ CHECK THIS", mark `getMaterialFetch` as the confirmed sample, use the C17 pattern; search parameter = `searchVal` |

---
## 20. Decisions (2026-12-14)
1. **Editable statuses:** `DRA`, `WD`, `REJ`, `RIM` – each means "correct and submit for approval". All other codes read-only (C7).
2. **Confirm dialogs:** Yes first, then No (C13).

---

## Changelog
- 2026-12-14 – v1.1: editable list fixed to `DRA`/`WD`/`REJ`/`RIM`; Yes before No; open points closed.
- 2026-12-14 – v1: C1–C16 from the SMAC Payment review (UI flow, WHO columns, payload mapping, status_code logic, `getPageStatus`, toolbar matrix, encrypted `X-Session-Id`, silent first save, child Add on CREATE, `updatedFrom` guard, dialog buttons, white icons, variable descriptions, Draft stays editable, no hard-coding); patch table for R18–R18C and mapping files.
- 2026-12-20 – v1.2: added C17 (LOV fetch chain = `getMaterialFetch` pattern, `searchVal`, notify + throw); patch rows for R18 §11.4 and the Smart Search guardrail §2.
