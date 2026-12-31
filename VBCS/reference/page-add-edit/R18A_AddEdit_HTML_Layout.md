# R18A – Add / Edit Page HTML Layout – Pattern Registry + Common Markup – FINAL v2

> Part of R18. Read with `R18_AddEdit_Advanced_Page.md` (rules, chains) and
> `R18B_AddEdit_Approval_Actions.md` (toolbar, approval dialogs, Ok / Cancel chains).
> This file = common HTML rules, the **pattern registry**, the shared shell, standard dialogs and JSON items.
> Each UI pattern has its own file (`R18A_P<n>_*.md`) with its markup, column rule and sample defects.
> **Copy the pattern markup. Change only names, labels, bindings and listeners. Do not restyle.**

---

## 0. Why this file exists (lesson learned)

R18 §4 describes the layout in words. A generated page that used app.css classes instead of the accepted
markup came out wrong (Cancel button visible, no card borders, white table header, black button labels,
tall Prev / Next). Accepted pages keep **all styling inline + one page-level `<style>` block**.
Different screens use different accepted layouts, so the markup is kept per pattern (§2).

---

## 1. Common HTML rules (every pattern)

| # | Rule |
|---|---|
| H1 | Styling lives **inline in the page HTML + one page `<style>` block** at the top. No app.css classes for page layout. |
| H2 | Page wrapper is always `sampleDemo1 > componentDemoContent1 (width:1px; min-width:100%) > mainContent1`. These ids are used once. Dialogs sit **outside** the wrapper, after it. |
| H3 | **Every `oj-*` component has a unique `id`** – form layouts, validation groups, tab bars, switchers, tables, trains, toolbars, buttons, inputs, dialogs. Repeated elements (table rows) build the id from `$current.key`. No generated ids (`oj-input-text-123…`). |
| H4 | **Column rule is per pattern** – take it from the pattern file (P1 §1, P2 §1, P3 §1). State it as a comment above each card / step / dialog form. |
| H5 | Editable sections are wrapped in an `oj-validation-group` bound to a page variable; every group is checked by the save / next chains. Read-only sections have no group. |
| H6 | Fields: `label-hint` (+ `placeholder` on editable fields); system fields `disabled="true"`; editable fields bound to the page edit flag; dates `dd-MMM-yyyy`; amounts 3 decimals, right aligned. |
| H7 | Read bindings use `[[ ]]`; `{{ }}` only for two-way values. |
| H8 | Table buttons and paging follow the pattern file; on CREATE child **Add** and **Refresh** are disabled. |
| H9 | **No invented hint messages, banners, sections or colours.** Theme colour comes from the pattern (P1 `#1e4655`, P2 / P3 `#084C4C`) unless the user gives the app's colour. |
| H10 | Shell Cancel is hidden by the page `<style>` (`#<pageId>_h_cancelAction { display:none }`); **Close** is the primary action. |
| H11 | Loading dialog opened / closed with `toggleDialogSafe`; one `#loadingDialog` per page. |
| H12 | Totals come from the GET response `P_TOTALS` (R18 Rule 3), never summed from the current page rows. |
| H13 | Never copy encrypted literals, real hosts / URLs, e-mails, GUIDs, keys from base code – constants by name only. |
| H14 | Every `oj-dialog` has `cancel-behavior="icon"`, `drag-affordance="title-bar"`, `modality="modeless"`. Exception: loading and download progress dialogs stay as shown in §5. See `../../vbcs-ui-guardrails.md`. |

---

## 2. Pattern registry

| Pattern | File | Use when | Baseline |
|---|---|---|---|
| **P1** Section cards + child tabs | `R18A_P1_Section_Cards_CIC.md` | Header split into several sections shown together (cards 2–3 per row) + one or more child tables in tabs; role scenarios (ADMIN / SUPPLIER) | CIC page (base code v1 / v4), SMAC Payment v4.3 |
| **P2** Train / wizard | `R18A_P2_Train_Wizard.md` | Long master form filled step by step (≥ 3 sections), each step validated before the next, review step at the end; single-file attachment per step | Tanker Master (base code v2) |
| **P3** Header card + line table | `R18A_P3_Header_Line_Table.md` | Short header + one main line table edited through a dialog, search + running total above the table | Tanker Transaction (base code v3) |
| **PX** Template | `R18A_PX_New_Pattern_Template.md` | A new design arrives – copy, fill from its base code, add a row here | – |

Future patterns (master-detail split view, read-only view page, etc.) are added only from an accepted base
code via the PX template. Do not design a pattern without a sample.

---

## 3. Choosing the pattern

1. The checklist states **`Layout pattern: P<n>`** and why (Section 4 of the checklist / R18 §4).
2. The user's choice wins. If none is given, pick by screen shape:
   - several header sections + child tables ⇒ **P1**
   - many sections filled in order, no editable child table ⇒ **P2**
   - small header + one editable line table ⇒ **P3**
   - none fits ⇒ ask for a sample page (PX); do not mix patterns on your own.
3. Mixing (e.g. P3 line table under P1 cards) only when the user asks; then each block keeps its own pattern markup and the column rule of its block.
4. Approval toolbar, approval dialogs and chains are the same for every pattern (R18B).

---

## 4. Page shell (all patterns)

```html
<!-- ==================== VBCS Container - Start ==================== -->
<div id="sampleDemo1" class="demo-padding demo-container">
  <div id="componentDemoContent1" style="width: 1px; min-width: 100%;">
    <div id="mainContent1">
      <!-- ==================== Advanced Create Edit - Start ==================== -->
      <oj-sp-advanced-create-edit id="<pageId>" page-title="<Page Title>" display-options.next="off"
        badge.status='[[ ($variables.<hdrVar>.status_code==="DRA")?"neutral":($variables.<hdrVar>.status_code==="APR")?"success":($variables.<hdrVar>.status_code==="REJ")?"danger":($variables.<hdrVar>.status_code==="PEN")?"info":"warning" ]]'
        badge.text='[[ $variables.<hdrVar>.<reference_no> || "New" ]]'
        primary-action.label="Close"
        secondary-actions="[[ $variables.aToolGeneric ]]"
        display-options.bottom-actions="on"
        on-sp-primary-action="[[$listeners.<pageId>SpPrimaryAction]]"
        on-sp-secondary-action="[[$listeners.<pageId>SpSecondaryAction]]">

        <div slot="main" style="padding-top: 0; margin-top: 0;">
          <div style="margin-top: 0;">
            <!-- Pattern body: P1 card rows + tab card | P2 train + steps + nav bar | P3 header card + line bar + table + paging -->
          </div>
        </div>
      </oj-sp-advanced-create-edit>
      <!-- ==================== Advanced Create Edit - End ====================== -->
    </div>
  </div>
</div>
<!-- ==================== VBCS Container - End ====================== -->

<!-- ==================== Dialogs - Start ==================== -->
<!-- child line, delete, close, about, loading, downloadProgress (§5) + pattern dialogs + approval dialogs (R18B §5) -->
<!-- ==================== Dialogs - End ==================== -->
```

---



P2 adds the train and step panels inside `slot="main"`; P3 uses `style="padding-top: 20px; background-color: white;"` on `slot="main"` (see each pattern file).

---

## 5. Standard dialogs (outside the wrapper, all patterns)

```html
<!-- Child line dialog -->
<oj-dialog id="<child>Dialog" dialog-title="Add <Child>" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body">
    <oj-validation-group id="<child>Form" valid="{{ $variables.validationObj.<child>Form }}">
      <oj-form-layout id="<child>FormLayout" label-edge="top" max-columns="1">
        <!-- LOV editable only when <child>Method === 'POST' -->
      </oj-form-layout>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="<child>CancelBtn" chroming="outlined" label="Cancel" on-oj-action="[[$listeners.<child>CancelBtnAction]]"></oj-button>
    <oj-button id="<child>SaveAnotherBtn" chroming="solid" label="Save &amp; Add Another" on-oj-action="[[$listeners.<child>SaveAnotherBtnAction]]"></oj-button>
    <oj-button id="<child>SaveCloseBtn" chroming="callToAction" label="Save &amp; Close" on-oj-action="[[$listeners.<child>SaveCloseBtnAction]]"></oj-button>
  </div>
</oj-dialog>

<!-- Delete -->
<oj-dialog id="deleteDialog" dialog-title="Delete" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body"><p id="deleteDialogText">Are you sure you want to delete this line?</p></div>
  <div slot="footer">
    <oj-button id="deleteCancelBtn" chroming="outlined" label="No" on-oj-action="[[$listeners.deleteCancelBtnAction]]"></oj-button>
    <oj-button id="deleteOkBtn" chroming="danger" label="Yes" on-oj-action="[[$listeners.deleteOkBtnAction]]"></oj-button>
  </div>
</oj-dialog>

<!-- Close -->
<oj-dialog id="closeDialog" dialog-title="Close" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body"><p id="closeDialogText">Unsaved changes will be lost. Do you want to close this page?</p></div>
  <div slot="footer">
    <oj-button id="closeCancelBtn" chroming="outlined" label="No" on-oj-action="[[$listeners.closeCancelBtnAction]]"></oj-button>
    <oj-button id="closeOkBtn" chroming="callToAction" label="Yes" on-oj-action="[[$listeners.closeOkBtnAction]]"></oj-button>
  </div>
</oj-dialog>

<!-- About -->
<oj-dialog id="aboutDialog" dialog-title="About" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body">
    <oj-form-layout id="aboutForm" label-edge="start" label-width="45%" readonly="true" max-columns="1">
      <oj-input-text id="aboutCreatedBy" label-hint="Created By" value="[[ $variables.about.created_by ]]"></oj-input-text>
      <oj-input-text id="aboutCreationDate" label-hint="Creation Date" value="[[ $functions.formatDateTime($variables.about.creation_date) ]]"></oj-input-text>
      <oj-input-text id="aboutUpdatedBy" label-hint="Last Updated By" value="[[ $variables.about.last_updated_by ]]"></oj-input-text>
      <oj-input-text id="aboutUpdatedDate" label-hint="Last Updated Date" value="[[ $functions.formatDateTime($variables.about.last_updated_date) ]]"></oj-input-text>
      <oj-input-text id="aboutUpdatedLogin" label-hint="Last Updated Login" value="[[ $variables.about.last_updated_login ]]"></oj-input-text>
    </oj-form-layout>
  </div>
  <div slot="footer">
    <oj-button id="aboutCloseBtn" chroming="callToAction" label="Close" on-oj-action="[[$listeners.aboutCloseBtnAction]]"></oj-button>
  </div>
</oj-dialog>

<!-- Loading -->
<oj-dialog dialog-title="Please wait..." id="loadingDialog" class="wd200" cancel-behavior="none"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body">
    <div style="text-align: center;">
      <oj-progress-bar id="loadingProgress" value="-1" style="margin-top: 20px;"></oj-progress-bar>
      <p style="margin-top: 10px;">Loading...</p>
    </div>
  </div>
</oj-dialog>

<!-- Download progress (R11 export) -->
<oj-dialog id="downloadProgressDialog" dialog-title="Download Progress" style="width: 500px; max-width: 90%;"
  cancel-behavior="none" modality="modal">
  <div slot="body">
    <div class="oj-flex oj-sm-flex-direction-column" style="padding: 20px;">
      <div class="oj-flex-item" style="margin-bottom: 20px;">
        <h6 class="oj-typography-subheading-sm" style="margin: 0 0 10px 0; color: #333;">
          <oj-bind-text value="[[$variables.downloadProgress.status]]"></oj-bind-text>
        </h6>
      </div>
      <div class="oj-flex-item" style="margin-bottom: 20px;">
        <oj-progress-bar id="downloadProgressBar" value="[[$variables.downloadProgress.percentage]]" max="100"></oj-progress-bar>
      </div>
      <div class="oj-flex-item">
        <span class="oj-typography-body-sm" style="color: #666;">Rows Processed: </span>
        <span class="oj-typography-body-sm" style="font-weight: 600;">
          <oj-bind-text value="[[$variables.downloadProgress.processedRows]]"></oj-bind-text> /
          <oj-bind-text value="[[$variables.downloadProgress.totalRows]]"></oj-bind-text>
        </span>
      </div>
    </div>
  </div>
</oj-dialog>
```
Approval dialogs (submit, approve, reject, withdraw, reassign, more info, RPA, approver response,
cancel request, return to creator) → `R18B_AddEdit_Approval_Actions.md` §5.

---


## 6. Page JSON items the HTML needs (all patterns)

| Item | Value |
|---|---|
| imports | `oj-sp-advanced-create-edit`, `oj-form-layout`, `oj-input-text`, `oj-input-date`, `oj-input-number`, `oj-select-single`, `oj-text-area`, `oj-validation-group`, `oj-button`, `oj-dialog`, `oj-progress-bar`, `oj-table`, `oj-bind-text`, `oj-tab-bar` (`ojs/ojnavigationlist`), `oj-switcher` (`ojs/ojswitcher`), plus radioset / checkbox if used |
| `selectedTab` | P1 only – default = first tab `li` id |
| `formValidation` | one key per editable section group |
| `pagination<Child>Display` | default `(0-0 of 0 items)` (P1 per child, P3 lines) |
| pattern variables | P2 §2 (`trainVar`, `validation`, edit flags), P3 §2 (`lineTotals`, `lineMethod` …) |
| `aToolGeneric` | **no default value** – filled by `getToolBarNew` in `vbAfterNavigateListener`, fallback in `finally` |
| every variable / constant | has a `description` (why it is used) |

---

---

## 7. HTML self-check before delivery (all patterns – plus the pattern file's self-check)

- [ ] Pattern stated in the checklist and its file followed; no markup mixed from another pattern unless asked.
- [ ] Page `<style>` block at the top; no layout classes added to app.css.
- [ ] Wrapper `sampleDemo1 / componentDemoContent1 / mainContent1` used once; dialogs after it.
- [ ] Every `oj-*` element has an id; no duplicate ids (run a script: count `id=`).
- [ ] Column rule of the pattern applied and written as a comment.
- [ ] Every editable section / step has its validation group, listed in the page variable and checked by the chains.
- [ ] Add / Refresh disabled on CREATE; no invented hint messages.
- [ ] Totals from `P_TOTALS`.
- [ ] Every listener in the HTML exists in page JSON `eventListeners`; every `$variables` / `$constants` / `$functions` exists.
- [ ] No secrets, hosts, URLs, e-mails or encrypted literals.
- [ ] All tags balanced.

## Changelog
- 2026-12-31 - Dialogs: child line, delete, close and about use `cancel-behavior="icon"` and `modality="modeless"` (H14). Loading and download progress unchanged.
- 2026-12-08 – FINAL v2: became the pattern registry. CIC markup moved to `R18A_P1_Section_Cards_CIC.md`; added P2 (Train / wizard, base code v2), P3 (Header + line table, base code v3) and the PX template. Common rules generalized (column rule per pattern, H11–H13 added).
- 2026-12-08 – FINAL v1: CIC-only layout (rules H1–H13, card rows, tab card, standard dialogs, self-check).
