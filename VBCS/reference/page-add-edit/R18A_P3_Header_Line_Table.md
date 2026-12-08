# R18A-P3 – Pattern P3: Header Card + Line Table (Tanker Transaction) – FINAL v1

> Pattern of the R18A registry (`R18A_AddEdit_HTML_Layout.md`). Common shell, standard dialogs,
> approval dialogs (R18B) and the common self-check live in R18A / R18B; this file holds only what is P3-specific.
> Baseline: Tanker Transaction page (base code v3). Structure copied; the sample defects in §7 are **not** copied.

---

## 1. When to use

| Use P3 when | Example |
|---|---|
| A short header (≤ 10 fields, mostly read-only / system) and **one** main line table that the user edits | Tanker Transaction (period, wilayat → transaction lines) |
| The line table needs a search box and a running **total** next to the buttons | Invoice / payment lines |
| Lines are added / edited in a dialog, deleted by a row icon | – |

More than one child table ⇒ P1 (tab card). Many header sections ⇒ P1 or P2.

Look: one shadowed header card (no dark strip), a title bar under it (title left · Search · Total ·
Refresh · Export · Add Line right), the line table in a shadowed panel, centered borderless Prev / paging
text / Next. Theme title colour `#084C4C` (app theme – use the app's own colour).

**Column rule (P3):** the header card is alone in its row ⇒ `max-columns="2"` `label-edge="start"`
`label-width="45%"` `colspan-wrap="wrap"` (same as the P1 single-card rule). Line dialog: `direction="column"`,
`max-columns="3"` (≤ 6 fields ⇒ 2).

---

## 2. Page variables (P3-specific)

| Variable | Type | Description |
|---|---|---|
| `<hdr>Var` | object | Header record (incl. `status_code`, `total_amount` from the header GET / `P_TOTALS`) |
| `<hdr>Disable` | boolean | Header form read-only flag (status not editable or not CREATE / EDIT) |
| `lineTableADP` | ArrayDataProvider (`keyAttributes` = line id) | Line rows of the current page |
| `lineSearchObj` | `{ in_offset, in_limit, in_search }` | Line GET params (offset as string, as in R18 §9) |
| `lineSearchText` | string | Search box value |
| `lineTotals` | object | Totals of **all** lines from the GET response `P_TOTALS` (R18 Rule 3) – not summed from the page |
| `paginationLineDisplay` | string, default `(0-0 of 0 items)` | Paging text |
| `vHasMoreRecords` | boolean | From the GET response, drives Next |
| `lineMethod` | `'POST'` / `'EDIT'` | Line dialog mode |
| `lineVar` | object | Line being edited in the dialog |
| `lineEditableStatuses` (constant) | `["DRA","RIA","RIM","WR","REJ"]` | Statuses where lines can be added / deleted (app list – confirm in checklist) |

---

## 3. Header card

```html
<!-- ==================== Header Card - Start ==================== -->
<!-- Column rule: single card in its row → max-columns="2" -->
<div slot="main" style="padding-top: 20px; margin-top: 0; background-color: white;">
  <div class="oj-panel oj-panel-shadow-md oj-selected" id="<hdr>Card"
    style="margin-left: 2%; margin-right: 2%; margin-bottom: 2%;">
    <oj-validation-group id="<hdr>_validation" valid="{{ $variables.formValidation.<hdr>_validation }}">
      <oj-form-layout id="<hdr>Form" max-columns="2" label-edge="start" label-width="45%" colspan-wrap="wrap"
        readonly="[[ $variables.<hdr>Disable ]]" user-assistance-density="compact">

        <oj-input-text id="<hdr>NumberInput" label-hint="<Number>" readonly="true"
          value="{{ $variables.<hdr>Var.<number_col> }}"></oj-input-text>
        <oj-input-date id="<hdr>DateInput" label-hint="<Date>" required="true"
          value="{{ $variables.<hdr>Var.<date_col> }}"
          converter='{"type": "datetime", "options": {"pattern": "dd-MMM-yyyy"}}'></oj-input-date>
        <oj-input-text id="<hdr>StatusInput" label-hint="Status" disabled="true"
          value="{{ $variables.<hdr>Var.status_name }}"></oj-input-text>
        <!-- system / LOV-name fields disabled="true"; editable fields follow R18 §4.5 -->

      </oj-form-layout>
    </oj-validation-group>
  </div>
<!-- ==================== Header Card - End ==================== -->
```

---

## 4. Line title bar (title · Search · Total · Refresh · Export · Add Line)

```html
  <!-- ==================== Line Title Bar - Start ==================== -->
  <div class="oj-flex oj-sm-justify-content-space-between" id="<line>TitleBar" style="margin-right: 2%;">
    <h6 id="<line>Title" style="color: #084C4C; margin-left: 20px; margin-top: 5px;"><Line Title></h6>

    <div class="oj-flex oj-sm-align-items-center" style="gap: 8px;">
      <div class="oj-flex oj-sm-align-items-center" style="flex-wrap: nowrap;">
        <oj-label id="<line>SearchLabel" for="<line>SearchInput" class="oj-flex-item oj-sm-flex-initial oj-md-margin-1x-end"
          style="white-space: nowrap;">Search</oj-label>
        <oj-input-text id="<line>SearchInput" class="oj-flex-item oj-sm-flex-initial"
          value="{{ $variables.lineSearchText }}" on-value-changed="[[$listeners.<line>SearchValueChanged]]">
          <span slot="end" class="oj-ux-ico-search" id="<line>SearchIcon" style="cursor: pointer; padding: 0 6px;"
            on-click="[[$listeners.<line>SearchIconClick]]"></span>
        </oj-input-text>
      </div>

      <oj-label id="<line>TotalLabel" for="<line>TotalInput" class="oj-flex-item oj-sm-flex-initial">Total Amount:</oj-label>
      <oj-input-number id="<line>TotalInput" class="oj-flex-item oj-sm-flex-initial oj-form-control-text-align-end"
        style="width: 200px; font-weight: bold;" readonly="true"
        value="[[ $variables.lineTotals.total_amount ]]"
        converter='[[ new $imports.ojConverterNumber.IntlNumberConverter({"useGrouping":true,"minimumFractionDigits":3,"maximumFractionDigits":3}) ]]'>
      </oj-input-number>

      <oj-button id="<line>RefreshBtn" label="Refresh" chroming="solid" style="margin: 0.125rem; height: 35px;"
        disabled="[[ $variables.pNavCode === 'CREATE' ]]" on-oj-action="[[$listeners.<line>RefreshBtnAction]]">
        <span class="oj-ux-ico-refresh" slot="startIcon"></span>
      </oj-button>
      <oj-button id="<line>ExportBtn" label="Export" chroming="solid" style="margin: 0.125rem; height: 35px;"
        on-oj-action="[[$listeners.<line>ExportBtnAction]]">
        <span class="oj-ux-ico-export-excel-data" slot="startIcon"></span>
      </oj-button>
      <oj-button id="<line>AddBtn" label="Add Line" chroming="solid" style="margin: 0.125rem; height: 35px;"
        disabled="[[ $variables.pNavCode === 'CREATE' || !$constants.lineEditableStatuses.includes($variables.<hdr>Var.status_code) ]]"
        on-oj-action="[[$listeners.<line>AddBtnAction]]">
        <span class="oj-ux-ico-playlist-add-check" slot="startIcon"></span>
      </oj-button>
    </div>
  </div>
  <!-- ==================== Line Title Bar - End ==================== -->
```
White label / icon on solid buttons: if the app theme shows dark labels, add `app-dark-btn` from the
P1 page `<style>` (R18A-P1 §2). No hint messages on CREATE (R18A H11).

---

## 5. Line table + paging

```html
  <!-- ==================== Line Table - Start ==================== -->
  <div id="<line>SampleDemo" class="demo-padding demo-container" style="margin-top: 19px;">
    <div id="<line>DemoContent" style="width: 1px; min-width: 100%;">
      <div class="oj-panel oj-panel-shadow-md" id="<line>TablePanel"
        style="overflow: hidden; margin-left: 20px; margin-right: 20px; margin-top: -10px;">
        <div class="oj-flex" id="<line>TableWrap">
          <oj-table id="<line>Table" scroll-policy="loadMoreOnScroll" data="[[ $variables.lineTableADP ]]"
            columns="[[ $constants.lineTableColumns ]]" display="grid"
            selection-mode.row="single" selection-mode.column="single"
            on-oj-row-action="[[$listeners.<line>TableRowAction]]" style="width: 100%;">

            <!-- Row actions -->
            <template slot="actionTemplate">
              <oj-bind-if test="[[ $constants.lineEditableStatuses.includes($variables.<hdr>Var.status_code) ]]">
                <span class="oj-ux-ico-delete-all" id="[[ '<line>Delete_' + $current.key ]]" role="button"
                  aria-label="Delete line" title="Delete"
                  style="margin: 2px; font-size: 20px; color: red; cursor: pointer;"
                  on-click="[[$listeners.<line>DeleteIconClick]]"></span>
              </oj-bind-if>
              <oj-bind-if test="[[ !$constants.lineEditableStatuses.includes($variables.<hdr>Var.status_code) ]]">
                <span class="oj-ux-ico-delete-all" id="[[ '<line>DeleteOff_' + $current.key ]]" aria-hidden="true"
                  style="margin: 2px; font-size: 20px; color: grey;"></span>
              </oj-bind-if>
            </template>

            <!-- Amount: 3 decimals, read-only -->
            <template slot="numberTemplate">
              <oj-input-number id="[[ '<line>Num_' + $current.key + '_' + $current.columnIndex ]]" readonly="true"
                value="[[ $current.data ]]" class="oj-form-control-text-align-end" style="font-size: 12px;"
                converter='[[ new $imports.ojConverterNumber.IntlNumberConverter({"useGrouping":true,"minimumFractionDigits":3,"maximumFractionDigits":3}) ]]'>
              </oj-input-number>
            </template>

            <!-- Date -->
            <template slot="dateTemplate">
              <oj-input-date id="[[ '<line>Date_' + $current.key + '_' + $current.columnIndex ]]" readonly="true"
                value="[[ typeof $current.data === 'string' ? $current.data : null ]]"
                converter='{"type": "datetime", "options": {"pattern": "dd-MMM-yyyy"}}' style="font-size: 12px;">
              </oj-input-date>
            </template>

            <!-- Footer totals: from P_TOTALS (all lines), never summed from the page -->
            <template slot="<amountCol>Footer">
              <div style="font-weight: bold; color: #2E7D32; font-size: 12px; text-align: right;">
                <oj-bind-text value="[[ 'Total: ' + $functions.formatAmount($variables.lineTotals.<amountCol>) ]]"></oj-bind-text>
              </div>
            </template>
          </oj-table>
        </div>
      </div>
    </div>
  </div>
  <!-- ==================== Line Table - End ==================== -->

  <!-- ==================== Line Paging - Start ==================== -->
  <div class="oj-flex oj-sm-justify-content-center" id="<line>Paging" style="background-color: white;">
    <oj-toolbar id="<line>PagingToolbar" chroming="solid" class="oj-flex-item oj-sm-flex-initial">
      <oj-button id="<line>PrevBtn" label="Prev" chroming="borderless"
        disabled="[[ !$variables.lineSearchObj.in_offset || $variables.lineSearchObj.in_offset === '0' ]]"
        on-oj-action="[[$listeners.<line>PrevBtnAction]]">
        <span slot="startIcon" class="oj-ux-ico-back"></span>
      </oj-button>
      <div style="display: flex; align-items: center; width: fit-content; min-width: 120px; max-width: 200px;">
        <oj-input-text id="<line>PagingText" aria-label="Paging" readonly="true" class="pagination-text-area"
          value="[[ $variables.paginationLineDisplay ]]"
          style="width: 100%; height: 32px; text-align: center; border: 1px solid #d4d4d4; border-radius: 4px;
                 background-color: #f8f9fa; font-size: 14px; font-weight: 500; color: #495057; padding: 5px 12px;
                 box-sizing: border-box; overflow: hidden; white-space: nowrap; flex: none;">
        </oj-input-text>
      </div>
      <oj-button id="<line>NextBtn" label="Next" chroming="borderless"
        disabled="[[ $variables.vHasMoreRecords === false ]]" on-oj-action="[[$listeners.<line>NextBtnAction]]">
        <span slot="endIcon" class="oj-ux-ico-forward-next"></span>
      </oj-button>
    </oj-toolbar>
  </div>
  <!-- ==================== Line Paging - End ==================== -->
</div> <!-- closes slot="main" -->
```
Column definitions (constant `lineTableColumns`): first column `template: "actionTemplate"`, amounts
`template: "numberTemplate"` + `footerTemplate: "<amountCol>Footer"`, dates `template: "dateTemplate"`,
`headerText` + `field` + `id` on every column.

---

## 6. Line dialog (outside the wrapper)

```html
<!-- ==================== Line Dialog - Start ==================== -->
<oj-dialog id="<line>Dialog" dialog-title="<Line> Details" cancel-behavior="icon" resize-behavior="resizable"
  drag-affordance="title-bar" position.at.vertical="top" style="width: auto; max-height: 100vh; overflow: hidden;">
  <div slot="body" style="padding-top: 10px; background-color: white;">
    <div class="oj-panel oj-panel-shadow-md oj-selected" id="<line>DialogPanel">
      <oj-validation-group id="<line>_validation" valid="{{ $variables.formValidation.<line>_validation }}">
        <oj-form-layout id="<line>DialogForm" label-edge="start" direction="column" max-columns="3"
          user-assistance-density="compact" style="max-width: fit-content;">

          <!-- LOV only when adding -->
          <oj-bind-if test="[[ $variables.lineMethod === 'POST' ]]">
            <oj-select-single id="<line>LovSelect" label-hint="<Select …>" required="true" style="width: 16rem;"
              data="[[ $variables.<lov>SDP ]]" item-text="<display_col>"
              value="{{ $variables.lineVar.<key_col> }}" on-value-item-changed="[[$listeners.<line>LovValueItem]]">
              <template slot="collectionTemplate" data-oj-as="collection">
                <oj-table id="<line>LovTable" scroll-policy="loadMoreOnScroll" display="grid" selection-mode.row="single"
                  data="[[ collection.data ]]" selected.row="[[ collection.selected ]]"
                  current-row="{{ collection.currentRow }}" on-oj-row-action="[[ collection.handleRowAction ]]"
                  columns="[[ $constants.<lov>Columns ]]" style="overflow: hidden;">
                  <template slot="cellTemplate" data-oj-as="cell">
                    <oj-bind-text value="[[ String(cell.data) ]]"></oj-bind-text>
                  </template>
                </oj-table>
              </template>
            </oj-select-single>
          </oj-bind-if>
          <oj-bind-if test="[[ $variables.lineMethod === 'EDIT' ]]">
            <oj-input-text id="<line>LovName" label-hint="<Name>" readonly="true" style="width: 16rem;"
              value="[[ $variables.lineVar.<display_col> ]]"></oj-input-text>
          </oj-bind-if>

          <!-- derived fields disabled="true"; amounts 3 decimals right aligned; dates dd-MMM-yyyy -->
          <oj-text-area id="<line>Comments" label-hint="Comments" placeholder="Enter Comments" rows="3" style="width: 16rem;"
            length.max="250" length.counter="remaining" value="{{ $variables.lineVar.comments }}"></oj-text-area>

        </oj-form-layout>
      </oj-validation-group>
    </div>
  </div>
  <div slot="footer" style="background-color: white;">
    <oj-button id="<line>SaveCloseBtn" chroming="solid" label="Save &amp; Close"
      on-oj-action="[[$listeners.<line>SaveCloseBtnAction]]"></oj-button>
    <oj-button id="<line>DialogCancelBtn" chroming="solid" label="Cancel"
      on-oj-action="[[$listeners.<line>DialogCancelBtnAction]]"></oj-button>
  </div>
</oj-dialog>
<!-- ==================== Line Dialog - End ==================== -->
```
Negative amounts are blocked by validators / `min="0"` on the inputs and by the save chain – not only by
the button `disabled` expression. Delete confirmation uses the standard delete dialog (R18A §5).

### 6.1 P3 chains
| Chain | Steps |
|---|---|
| `<line>LoadAC` | loading dialog (`toggleDialogSafe`) → line GET (`in_offset`, `in_limit`, `in_search`) → ADP, `lineTotals` = `P_TOTALS`, `vHasMoreRecords`, paging text → finally close loading |
| `<line>SearchIconClick` / value changed | `in_offset = '0'` → `<line>LoadAC` |
| `<line>Prev` / `<line>Next` | offset ∓ limit → `<line>LoadAC` |
| `<line>AddBtnAC` | `lineMethod = 'POST'`, reset `lineVar` → open dialog |
| `<line>TableRowAction` | editable status ⇒ `lineMethod = 'EDIT'`, copy row → open dialog |
| `<line>SaveCloseBtnAC` | validate group → POST / PUT line → close dialog → `<line>LoadAC` + header reload (totals) |
| `<line>DialogCancelBtnAC` | reset group messages → close dialog |
| `<line>DeleteIconClick` | Open delete dialog → Ok: DELETE → reload; Cancel: close |
| `<line>ExportBtnAC` | R11 SheetJS export (date filter / all lines from ORDS, not the page) |

---

## 7. Sample defects – do not copy
- `<div id="componentDemoContent2" min-width: 100%;">` – broken attribute; use `style="width:1px; min-width:100%;"`.
- `sampleDemo1` / `mainContent1` reused for the line table – those ids belong to the page wrapper (R18A H2).
- No ids on `oj-form-layout`, `oj-table`, header inputs; `deleteicon` repeated in every row – add unique ids (H3).
- Generated ids such as `oj-input-text-1328431924-1` – use readable ids.
- Footer totals `calculateTotal($variables.tableADP.data, …)` – page rows only; use `P_TOTALS` (R18 Rule 3).
- `formatNumber` with `en-IN` grouping – use the app locale / `IntlNumberConverter`.
- Search icon as `img Search.png` with `{{ }}` on a read binding; columns bound with `{{ }}` – use `[[ ]]`.
- Missing closing `</div>` for `slot="main"`; commented-out dead markup (copy / edit icons, Save & Add Another).
- Edit / delete icons with `slot="startIcon"` inside a table template – not a button, drop the slot.

## 8. P3 self-check (plus R18A §7)
- [ ] Header card `max-columns="2"` `label-edge="start"` `label-width="45%"`.
- [ ] Title bar: title left; Search, Total, Refresh, Export, Add Line right; Add / Refresh disabled on CREATE.
- [ ] Totals (title bar + footers) from `P_TOTALS`.
- [ ] Line table, paging and dialog ids unique; row ids built from `$current.key`.
- [ ] Line dialog: LOV only on POST, read-only name on EDIT; Save & Close / Cancel chains separate.
- [ ] §7 defects absent.

## Changelog
- 2026-12-08 – FINAL v1: from Tanker Transaction (base code v3) – header card, title bar with search + total, line table templates, paging toolbar, line dialog, chain list, sample defects.
