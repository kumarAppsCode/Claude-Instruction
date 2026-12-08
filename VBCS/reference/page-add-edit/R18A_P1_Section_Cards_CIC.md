# R18A-P1 – Pattern P1: Section Cards + Tabs (CIC) – FINAL v1

> Pattern of the R18A registry (`R18A_AddEdit_HTML_Layout.md`). Common shell, standard dialogs and
> self-check live in R18A; this file holds only what is specific to P1.
> Baseline: CIC page HTML (base code v1) + SMAC Payment page v4.3 (accepted by the user).
> **Copy this markup. Change only names, labels, bindings and listeners. Do not restyle.**

## 1. When to use
| Use P1 when | Example |
|---|---|
| Header with 2+ business sections that fit side by side, plus 1+ child tables | CIC Supplier Invoice, SMAC Payment |
| Role / user-type scenarios inside sections (`oj-bind-if` per scenario) | CIC: ADMIN vs SUPPLIER blocks |

Look: dark cards (`#1e4655`), label-edge **start** (45 %), column rule, child tables in tabs,
Refresh / Export / Add right-aligned, Prev / Next under the table.

**Column rule (P1 only):** 2–3 cards in a row ⇒ `max-columns="1"`; a single card in its row ⇒
`max-columns="2" columns="2"`.

**Role scenarios (CIC v1):** one commented `oj-bind-if` block per scenario inside the card, e.g.
`<oj-bind-if test='[[ $variables.p<App>Type === "ADMIN" ]]'>`; status-dependent fields nested inside
(`status_code === "DRA"` editable LOV vs read-only text). Every element inside each block keeps a unique id.

## 2. Page `<style>` block (copy, rename `<pageId>` / `<child>`)

```html
<!-- ==================== Page Style (CIC pattern: page-level <style>) - Start ==================== -->
<style>
  /* Hide the shell Cancel button - Close is the only primary action */
  #<pageId>_h_cancelAction { display: none !important; }

  /* Child table header - dark theme like CIC */
  #<child>Content .oj-table-column-header-cell {
    background-color: #1e4655 !important; color: white !important; font-weight: bold !important;
    padding: 0.5rem !important; height: 40px !important; line-height: 1.2 !important;
  }
  #<child>Content .oj-table-header-row { background-color: #1e4655 !important; height: 40px !important; }
  #<child>Content .oj-table-column-header-cell:hover { background-color: #2a5f73 !important; }

  /* Refresh / Export / Add - dark button, WHITE label + icon */
  #<child>Content oj-button.app-dark-btn .oj-button-button { background-color: #1e4655 !important; border-color: #1e4655 !important; }
  #<child>Content oj-button.app-dark-btn .oj-button-text,
  #<child>Content oj-button.app-dark-btn .oj-button-icon,
  #<child>Content oj-button.app-dark-btn [slot="startIcon"] { color: #ffffff !important; }
  #<child>Content oj-button.app-dark-btn.oj-disabled .oj-button-button { background-color: #a5b5bb !important; border-color: #a5b5bb !important; }

  /* Prev / Next - same height as the paging text box (32px) */
  #<child>Content oj-button.app-page-btn .oj-button-button {
    height: 32px !important; min-height: 32px !important; padding-top: 0 !important; padding-bottom: 0 !important;
  }
  #<child>Content oj-button.app-page-btn .oj-button-label { height: 32px !important; line-height: 32px !important; }

  /* Child line dialog */
  #<child>Dialog { width: 480px; max-width: 95vw; }
  #<child>Dialog .amount-input input { text-align: right; }
</style>
<!-- ==================== Page Style - End ==================== -->
```
With 2+ child tabs, repeat the `#<child>Content` selectors per tab (or list them comma-separated).

---


## 3. Card rows

### 3.1 Row with 2 (or 3) cards → `max-columns="1"`
```html
<!-- ==================== Row 1: <Section A> + <Section B> - Start ==================== -->
<!--
  Layout rule (CIC sample):
    - 2 or 3 boxes side by side in one row  -> each oj-form-layout max-columns="1"
    - only 1 box in a row (full width)      -> oj-form-layout max-columns="2" columns="2"
-->
<div style="display: flex; gap: 1rem; margin-bottom: 1rem; flex-wrap: wrap;">

  <!-- ==================== <Section A> - Start ==================== -->
  <div class="oj-panel oj-panel-shadow-md oj-selected"
    style="flex: 1; min-width: 300px; border: 2px solid #1e4655; border-radius: 8px;">
    <div style="background-color: #1e4655; color: white; padding: 0.75rem; font-weight: bold; border-radius: 6px 6px 0 0;">
      <Section A Title>
    </div>
    <div style="padding: 1rem;">
      <oj-validation-group id="<sectionA>_validation" valid="{{ $variables.formValidation.<sectionA>_validation }}">
        <oj-form-layout id="<sectionA>Form" label-edge="start" style="width:100%;" label-width="45%"
          user-assistance-density="compact" max-columns="1" direction="column">

          <!-- read-only system field -->
          <oj-input-text label-hint="<Label>" placeholder="<Label>" style="width: 100%;" disabled="true"
            id="<field>Input" value="{{ $variables.<hdrVar>.<column> }}">
          </oj-input-text>

          <!-- editable text -->
          <oj-input-text label-hint="<Label>" placeholder="<Label>" style="width: 100%;" id="<field>Input"
            value="{{ $variables.<hdrVar>.<column> }}" validators="[[ $application.constants.normalValidation ]]"
            disabled="[[ $variables.isFieldDisable ]]">
          </oj-input-text>

          <!-- LOV -->
          <oj-select-single label-hint="<Label>" required="true" placeholder="Select" style="width: 100%;"
            id="<field>Select" data="[[ $variables.get<Lov>ListSDP ]]" item-text="<display_col>"
            value="{{ $variables.<hdrVar>.<code_col> }}" disabled="[[ $variables.isFieldDisable ]]"
            on-value-item-changed="[[$listeners.<field>ValueItemChange]]">
          </oj-select-single>

          <!-- date -->
          <oj-input-date label-hint="<Label>" placeholder="dd-MMM-yyyy" style="width: 100%;" id="<field>Input"
            value="{{ $variables.<hdrVar>.<date_col> }}"
            converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'
            disabled="[[ $variables.isFieldDisable ]]">
          </oj-input-date>

          <!-- long text -->
          <oj-text-area label-hint="Description" placeholder="Description" style="width: 100%;" rows="2"
            id="descriptionInput" value="{{ $variables.<hdrVar>.description }}"
            validators="[[ $constants.descriptionValidation ]]" disabled="[[ $variables.isFieldDisable ]]">
          </oj-text-area>

        </oj-form-layout>
      </oj-validation-group>
    </div>
  </div>
  <!-- ==================== <Section A> - End ====================== -->

  <!-- <Section B>: same card markup, own ids, own validation group -->

</div>
<!-- ==================== Row 1 - End ====================== -->
```

### 3.2 Read-only card (status / payment / audit) – no validation group
```html
<div class="oj-panel oj-panel-shadow-md oj-selected"
  style="flex: 1; min-width: 300px; border: 2px solid #1e4655; border-radius: 8px;">
  <div style="background-color: #1e4655; color: white; padding: 0.75rem; font-weight: bold; border-radius: 6px 6px 0 0;">
    Status Information
  </div>
  <div style="padding: 1rem;">
    <oj-form-layout id="statusForm" label-edge="start" style="width:100%;" label-width="45%"
      user-assistance-density="compact" max-columns="1" direction="column">
      <oj-input-text label-hint="Status" style="width: 100%;" disabled="true" id="statusInput"
        value="[[ $functions.getStatusLabel($variables.<hdrVar>.status_code) ]]"></oj-input-text>
      <oj-input-text label-hint="Total Amount (OMR)" placeholder="0.000" style="width: 100%;" disabled="true"
        id="totalAmountInput" class="oj-form-control-text-align-end"
        value="[[ $functions.formatNumber($variables.<hdrVar>.total_amount) ]]"></oj-input-text>
    </oj-form-layout>
  </div>
</div>
```
Numbers shown in a text input: `[[ '' + (x || 0) ]]` – never `String()` inside a binding.

### 3.3 Single full-width card in its row → `max-columns="2" columns="2"`
```html
<div style="display: flex; gap: 1rem; margin-bottom: 1rem; flex-wrap: wrap;">
  <div class="oj-panel oj-panel-shadow-md oj-selected"
    style="flex: 1; min-width: 300px; border: 2px solid #1e4655; border-radius: 8px;">
    <div style="background-color: #1e4655; color: white; padding: 0.75rem; font-weight: bold; border-radius: 6px 6px 0 0;">
      <Section Title>
    </div>
    <div style="padding: 1rem;">
      <oj-form-layout id="<section>Form" label-edge="start" style="width:100%;" label-width="45%"
        user-assistance-density="compact" max-columns="2" columns="2" direction="column">
        <!-- fields -->
      </oj-form-layout>
    </div>
  </div>
</div>
```

### 3.4 Row planning (state it in the checklist)
| Cards in the row | `max-columns` |
|---|---|
| 1 | `2` + `columns="2"` |
| 2 | `1` each |
| 3 | `1` each |
| 4+ | split into two rows |

Typical order: Row 1 = business sections (who / what) · Row 2 = status + system / integration
(read-only) · then the child tab card.

---


## 4. Child tab card (table + buttons + paging)

```html
<!-- ==================== Child Tabs - Start ==================== -->
<div class="oj-panel oj-panel-shadow-md oj-selected"
  style="margin-top: 1rem; border: 2px solid #1e4655; border-radius: 8px;">

  <oj-tab-bar edge="top" id="<pageId>TabBar" selection="{{ $variables.selectedTab }}">
    <ul>
      <li id="<child>Tab">
        <a href="#" style="font-size: larger; font-weight: bold;" aria-controls="<child>Content"
          id="<child>Link"><Child Tab Label></a>
      </li>
      <!-- one <li> per child table -->
    </ul>
  </oj-tab-bar>

  <oj-switcher id="<pageId>TabSwitcher" value="[[ $variables.selectedTab ]]">

    <!-- ==================== <Child> Tab - Start ==================== -->
    <div slot="<child>Tab" id="<child>Content" role="tabpanel" aria-labelledby="<child>Tab">
      <div style="padding: 1rem;">

        <!-- Buttons: Refresh · Export · Add (right aligned) -->
        <div style="display: flex; justify-content: flex-end; gap: 0.5rem; margin-bottom: 1rem;">
          <oj-button label="Refresh" class="oj-button-sm app-dark-btn" chroming="solid"
            style="background-color: #1e4655 !important; color: white !important;"
            id="<child>RefreshBtn" disabled="[[ $variables.pNavCode === 'CREATE' ]]"
            on-oj-action="[[$listeners.<child>RefreshBtnAction]]">
            <span class="oj-ux-ico-refresh" slot="startIcon" style="color: white !important;"></span>
          </oj-button>
          <oj-button label="Export" class="oj-button-sm app-dark-btn" chroming="solid"
            style="background-color: #1e4655 !important; color: white !important;"
            id="<child>ExportBtn"
            disabled="[[ $variables.isExporting || !$variables.<child>ADP.data || $variables.<child>ADP.data.length === 0 ]]"
            on-oj-action="[[$listeners.<child>ExportBtnAction]]">
            <span class="oj-ux-ico-export-excel-data" slot="startIcon" style="color: white !important;"></span>
          </oj-button>
          <oj-button label="Add" class="oj-button-sm app-dark-btn" chroming="solid"
            style="background-color: #1e4655 !important; color: white !important;"
            id="<child>AddBtn" disabled="[[ $variables.isFieldDisable || $variables.pNavCode === 'CREATE' ]]"
            on-oj-action="[[$listeners.<child>AddBtnAction]]">
            <span class="oj-ux-ico-plus" slot="startIcon" style="color: white !important;"></span>
          </oj-button>
        </div>

        <div id="<child>SampleDemo" class="demo-padding demo-container">
          <div id="<child>ComponentDemoContent" style="width: 1px; min-width: 100%;">
            <div id="<child>MainContent">

              <div class="oj-flex">
                <oj-table id="<child>Table" scroll-policy="loadMoreOnScroll"
                  class="oj-sm-width-full oj-bg-body" data="[[ $variables.<child>ADP ]]"
                  columns="[[ $constants.<child>Columns ]]" display="grid"
                  horizontal-grid-visible="enabled" vertical-grid-visible="enabled"
                  style="border-radius: 5px;" selection-mode.row="single">

                  <template slot="actionTemplate">
                    <div style="display: flex; gap: 4px; justify-content: center;">
                      <oj-button id="[[ '<child>EditBtn_' + $current.key ]]" display="icons" chroming="borderless"
                        class="oj-button-sm" label="Edit" disabled="[[ $variables.isFieldDisable ]]"
                        style="height: 20px !important;" on-oj-action="[[$listeners.on<Child>EditAction]]">
                        <span slot="startIcon" class="oj-ux-ico-edit" style="font-size: 18px;"></span>
                      </oj-button>
                      <oj-button id="[[ '<child>DeleteBtn_' + $current.key ]]" display="icons" chroming="borderless"
                        class="oj-button-sm" label="Delete" disabled="[[ $variables.isFieldDisable ]]"
                        style="height: 20px !important;" on-oj-action="[[$listeners.on<Child>DeleteAction]]">
                        <span slot="startIcon" class="oj-ux-ico-trash" style="font-size: 18px;"></span>
                      </oj-button>
                    </div>
                  </template>

                  <template slot="numberformat">
                    <oj-bind-text value="[[ $functions.formatNumber($current.data) ]]"></oj-bind-text>
                  </template>

                  <!-- one footer template per amount column (R18 Rule 3) -->
                  <template slot="<amount_col>Footer">
                    <div style="text-align: right; font-weight: bold;">
                      <oj-bind-text value="[[ 'Total: ' + $functions.formatNumber($variables.<child>Totals.<amount_col>) ]]"></oj-bind-text>
                    </div>
                  </template>
                </oj-table>
              </div>

              <!-- Paging -->
              <div class="oj-flex oj-sm-justify-content-center oj-sm-align-items-center"
                style="background-color:white; gap: 0.5rem; margin-top: 0.5rem;">
                <oj-button label="Prev" chroming="outlined" class="oj-button-sm app-page-btn" id="<child>PrevBtn"
                  disabled="[[ $variables.SearchObj_<Child>.in_offset === undefined || $variables.SearchObj_<Child>.in_offset === '0' ]]"
                  on-oj-action="[[$listeners.<child>PrevBtnAction]]">
                  <span slot="startIcon" class="oj-ux-ico-back"></span>
                </oj-button>
                <div style="display: flex; align-items: center; width: fit-content; min-width: 120px; max-width: 200px;">
                  <oj-input-text value="{{ $variables.pagination<Child>Display }}" readonly="true"
                    class="pagination-text-area" id="<child>PagingText" aria-label="paging text"
                    style="width: 100%; height: 32px; text-align: center; border: 1px solid #d4d4d4; border-radius: 4px; background-color: #f8f9fa; font-size: 14px; font-weight: 500; color: #495057; padding: 5px 12px; box-sizing: border-box; overflow: hidden; white-space: nowrap; flex: none;">
                  </oj-input-text>
                </div>
                <oj-button label="Next" chroming="outlined" class="oj-button-sm app-page-btn" id="<child>NextBtn"
                  disabled="[[ $variables.vHasMore<Child>Records === false ]]"
                  on-oj-action="[[$listeners.<child>NextBtnAction]]">
                  <span slot="endIcon" class="oj-ux-ico-forward-next"></span>
                </oj-button>
              </div>

            </div>
          </div>
        </div>

      </div>
    </div>
    <!-- ==================== <Child> Tab - End ====================== -->

  </oj-switcher>
</div>
<!-- ==================== Child Tabs - End ====================== -->
```
Column constant: action column first (`"template": "actionTemplate"`), amount columns with
`"template": "numberformat"`, `"footerTemplate": "<amount_col>Footer"`, `"style": "text-align:right"`.
Drop the Edit button when the line has no editable fields (SMAC Payment has Delete only).

---


## 5. P1 self-check (plus R18A §7)
- [ ] Page `<style>` block present (dark header, `app-dark-btn`, `app-page-btn`, cancel hidden).
- [ ] Column rule written as a comment above each row and applied.
- [ ] Child tables in `oj-tab-bar` + `oj-switcher`, even with one tab.

## Changelog
- 2026-12-08 – FINAL v1: moved from R18A v1 §2, §4, §5 into its own pattern file.
