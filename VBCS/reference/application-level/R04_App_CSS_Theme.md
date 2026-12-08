# R04 – Application CSS (theme and component styling)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Application · **Configured at:** Application → CSS · **Technology:** VBCS / Fusion VBS

## Purpose
Smart Search page theme and common component styling. Theme: primary `#01474d`, hover `#013540`, row hover `rgba(1, 71, 77, 0.05)`, font `"Helvetica Neue", Helvetica, Arial, sans-serif`, body 12px.

## Groups (each has Start / End comments)
Root Variables · Page Container Fit · Smart Search Page Header · Button Enable / Hover / Disabled / Active-Focus · Button ID overrides (`createBtn`, `resetBtn`, `refreshBtn`, `exportBtn`) · Button Icons Color · Table Structure / Header / Header Wrapping Prevention / Body Row / Data Cell / Row Hover / Action Column · Smart Search Filter / Filter Chip · Pagination Display / Button (`preBtn`, `nextBtn`) · Input Field / Readonly / Disabled · Date Picker · Select Single · Dialog · Form Layout · Collapsible · Panel · Responsive (Mobile) · Print · Custom Utility Classes.

## Rules
Always confirm the colour with the user before reuse. Do not combine unrelated groups; keep Start / End markers.

## Code (SAMPLE, as uploaded)
**Source file:** `Css_File.css`

```css
/**
 * CIC Invoice Smart Search Page Theme with User Specified Color: #01474d
 * Organized CSS with clear topic sections for easy maintenance
 */
 
/* ========================================================================================================== */
/* Root Variables - Start */
/* ========================================================================================================== */

:root {


--oj-text-field-border-width:0px!important;

  --user-primary-color: #01474d;
  --oj-button-height: 2rem;

--oj-form-layout-horizontal-margin:10px !important;

}

/* Root Variables - End */



/* ========================================================================================================== */
/* Page Container Fit - Start */
/* ========================================================================================================== */

.oj-sp-public-primary-content-container {
    min-height: fit-content !important;
    max-width: 100vw !important;
    max-height: 100vh !important;
    box-sizing: border-box !important;
}

/* Page Container Fit - End */


/* ========================================================================================================== */
/* Smart Search Page Header - Start */
/* ========================================================================================================== */

.oj-sp-header-general-overview-header-strip {
  display: none;
}

#oj_exssp1_h_selectContext {
   display: none;
}

#oj_exssp1_h_pageTitle {
  color: #01474d;
  font-weight: bold;
}

/* Smart Search Page Header - End */


/* ========================================================================================================== */
/* Button Enable Style - Start */
/* ========================================================================================================== */

.oj-button.oj-default.oj-button-outlined-chrome .oj-button-button {
    background-color: #01474d !important;
    color: white !important;
}

.oj-button-toggle.oj-default.oj-button-outlined-chrome, 
.oj-button-toggle.oj-disabled.oj-button-outlined-chrome, 
.oj-button-toggle.oj-focus-only.oj-button-outlined-chrome, 
.oj-button.oj-default.oj-button-outlined-chrome .oj-button-button, 
.oj-button.oj-disabled.oj-button-outlined-chrome .oj-button-button, 
.oj-button.oj-focus-only.oj-button-outlined-chrome .oj-button-button {
    border-color: var(--oj-button-outlined-chrome-border-color);
    background-image: none;
    background-color: #01474d !important;
}

.oj-button-toggle.oj-default.oj-button-outlined-chrome, 
.oj-button-toggle.oj-focus-only.oj-button-outlined-chrome, 
.oj-button.oj-default.oj-button-outlined-chrome .oj-button-button, 
.oj-button.oj-focus-only.oj-button-outlined-chrome .oj-button-button {
    color: white !important;
}

/* Button Enable Style - End */


/* ========================================================================================================== */
/* Button Hover Style - Start */
/* ========================================================================================================== */
/* Stronger hover prevention with multiple selectors */
.oj-button.oj-default.oj-button-outlined-chrome .oj-button-button:hover,
.oj-button.oj-focus-only.oj-button-outlined-chrome .oj-button-button:hover,
.oj-button.oj-hover.oj-button-outlined-chrome .oj-button-button {
    background-color: #013540 !important;  /* Darker shade on hover */
    color: white !important;
}

/* Button Hover Style - End */


/* ========================================================================================================== */
/* Button Disabled Style - Start */
/* ========================================================================================================== */

.oj-button-toggle.oj-disabled, 
.oj-button.oj-disabled .oj-button-button {
    cursor: not-allowed;
    opacity: 0.6;
}

/* Button Disabled Style - End */

/* ========================================================================================================== */
/* Button Button Active and Focus State Prevention - Start */
/* ========================================================================================================== */

/* Keep color on click and focus */
.oj-button.oj-active.oj-button-outlined-chrome .oj-button-button,
.oj-button.oj-default.oj-button-outlined-chrome .oj-button-button:active,
.oj-button.oj-focus.oj-button-outlined-chrome .oj-button-button {
    background-color: #01474d !important;
    color: white !important;
}

/* Button Button Active and Focus State Prevention - End */
/* ========================================================================================================== */
/* Button Specific Button ID Overrides  - Start */
/* ========================================================================================================== */

/* Target each button specifically by ID */
#createBtn .oj-button-button:hover,
#resetBtn .oj-button-button:hover,
#refreshBtn .oj-button-button:hover,
#exportBtn .oj-button-button:hover {
    background-color: #013540 !important;  /* Darker on hover */
    color: white !important;
}
/* Button Specific Button ID Overrides  - End */
/* ========================================================================================================== */
/* Button Icons Color - Start */
/* ========================================================================================================== */

.oj-ux-ico-plus:before {
  content: '\f320';
  color: white !important;
}

.oj-ux-ico-reset:before {
  content: '\f92f';
  color: white !important;
}

.oj-ux-ico-refresh:before {
  content: '\f32f';
  color: white !important;
}

.oj-ux-ico-export-excel-data:before {
  content: '\f93c';
  color: white !important;
}

.oj-ux-ico-back:before {
  content: '\f139';
  color: white !important;
}

.oj-ux-ico-forward-next:before {
  content: '\f61f';
  color: white !important;
}

/* Button Icons Color - End */


/* ========================================================================================================== */
/* Table Structure - Start */
/* ========================================================================================================== */

.oj-table {
    position: relative;
    line-height: normal;
    min-width: 240px;
    min-height: auto;
    -webkit-tap-highlight-color: rgba(0,0,0,0);
}

/* Table Structure - End */


/* ========================================================================================================== */
/* Table Header Style - Start */
/* ========================================================================================================== */

.oj-table-column-header-cell {
    color: white;
    background-color: #01474d;
    font-weight: bold;
    border-color: #ededed;
}

.oj-table-column-header {
    font-size: initial;
    position: relative;
    float: none;
    text-overflow: inherit;
    overflow: inherit;
    white-space: normal;
    display: inline-flex;
    align-items: center;
    font-weight: bold;
    font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}

/* Table Header Style - End */


/* ========================================================================================================== */
/* Table Header Text Wrapping Prevention - Start */
/* CRITICAL: Prevents header text from breaking into multiple lines */
/* ========================================================================================================== */

.oj-table th,
.oj-table-column-header-cell,
.oj-table-column-header,
.oj-table-column-header *,
oj-table .oj-table-column-header-cell,
.oj-table .oj-table-column-header {
    white-space: nowrap !important;
    word-break: keep-all !important;
    text-overflow: ellipsis !important;
    overflow: hidden !important;
    flex-wrap: nowrap !important;
}

/* Table Header Text Wrapping Prevention - End */


/* ========================================================================================================== */
/* Table Body Row Style - Start */
/* ========================================================================================================== */

.oj-table-body-row {
  height: auto !important;
  min-height: 0rem !important;
  font-size: 12px;
  font-weight: medium;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}

/* Table Body Row Style - End */


/* ========================================================================================================== */
/* Table Data Cell Style - Start */
/* ========================================================================================================== */

.oj-table .oj-table-data-cell {
  height: 20px !important;
  min-height: 20px !important;
  padding: 2px 6px !important;
  line-height: 16px !important;
  font-size: 12px !important;
}

/* Table Data Cell Style - End */


/* ========================================================================================================== */
/* Table Row Hover Effect - Start */
/* ========================================================================================================== */

.oj-table-data-row:hover {
    background-color: rgba(1, 71, 77, 0.05);
}

/* Table Row Hover Effect - End */


/* ========================================================================================================== */
/* Table Action Column Style - Start */
/* ========================================================================================================== */

.oj-button-sm {
    height: 20px !important;
}

.oj-ux-ico-edit:before {
  color: black !important;
}

.oj-ux-ico-trash:before {
  /* Color controlled by inline style based on status */
}

/* Table Action Column Style - End */


/* ========================================================================================================== */
/* Smart Search Filter Style - Start */
/* ========================================================================================================== */

.oj-typography-body-xs, .oj-typography-caption-1 {
    font-size: var(--oj-typography-body-xs-font-size) !important;
    font-weight: 374 !important;
    line-height: var(--oj-typography-body-xs-line-height) !important;
}

oj-sp-smart-search-page .oj-sp-checkbox-template-wrapper, 
oj-sp-smart-search-page .oj-sp-template-wrapper {
    padding-left: var(--oj-sp-template-padding-horizontal) !important;
    padding-right: var(--oj-sp-template-padding-horizontal) !important;
    background-color: white !important;
}

/* Smart Search Filter Style - End */


/* ========================================================================================================== */
/* Smart Search Filter Chip Style - Start */
/* ========================================================================================================== */

.oj-sp-filter-chip-chrome {
  background-color: #ffffff !important;
}

.oj-sp-filter-chip-suggested .oj-sp-smart-search-complex-chip-label {
  color: black !important;
}

oj-sp-smart-search .oj-sp-filter-chip-suggested .oj-sp-smart-search-complex-chip-value {
  color: #000000 !important;
}

/* Smart Search Filter Chip Style - End */


/* ========================================================================================================== */
/* Pagination Display Style - Start */
/* ========================================================================================================== */

.pagination-text-area {
    border: 1px solid #01474d !important;
    background-color: #f0f8f9 !important;
}

/* Pagination Display Style - End */


/* ========================================================================================================== */
/* Pagination Button Style - Start */
/* ========================================================================================================== */

#preBtn,
#nextBtn {
    /* Inherits from button style above */
}

#preBtn[disabled],
#nextBtn[disabled] {
    cursor: not-allowed;
    opacity: 0.5;
}

/* Pagination Button Style - End */


/* ========================================================================================================== */
/* Input Field Style - Start */
/* ========================================================================================================== */

.oj-text-field .oj-text-field-container {
  position: relative;
  box-sizing: border-box;
  border-style: solid;
  transition: border-color .1s linear;
  border-color: var(--oj-text-field-border-color);
  border-width: var(--oj-text-field-border-width);
  border-radius: var(--oj-text-field-border-radius);
  background-color: var(--oj-text-field-bg-color);
  display: flex;
  flex-direction: row;
  align-items: center;
  overflow: hidden;
  height: var(--oj-text-field-height);
  border: solid 1px grey;
  font-size: 12px;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}

/* Input Field Style - End */


/* ========================================================================================================== */
/* Input Field Readonly Style - Start */
/* ========================================================================================================== */

.oj-text-field-readonly {
  min-height: 0;
  font-size: 12px !important;
  font-weight:bold !important;
}

.oj-text-field.oj-read-only .oj-text-field-container {
  border-width: var(--oj-text-field-border-width);
  background-color: transparent;
  height: var(--oj-text-field-height);
  padding: 3px;
  min-height: 1rem;
}

/* Input Field Readonly Style - End */


/* ========================================================================================================== */
/* Input Field Disabled Style - Start */
/* ========================================================================================================== */

.oj-text-field.oj-disabled .oj-text-field-input {
  color: black;
  background-color: #dedcde;
}

.oj-text-field.oj-disabled .oj-text-field-container {
  border-color: var(--oj-text-field-border-color-disabled);
  background-color: #f6f6f6;
  border: solid 1px #171616;
}

/* Input Field Disabled Style - End */


/* ========================================================================================================== */
/* Date Picker Style - Start */
/* ========================================================================================================== */

.oj-inputdate-input {
  font-size: 12px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}

/* Date Picker Style - End */


/* ========================================================================================================== */
/* Select Single (Dropdown) Style - Start */
/* ========================================================================================================== */

.oj-select-single .oj-select-choice {
  font-size: 12px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}

/* Select Single (Dropdown) Style - End */


/* ========================================================================================================== */
/* Dialog Style - Start */
/* ========================================================================================================== */

.oj-dialog .oj-dialog-header {
  background-color: #01474d;
  color: white;
  font-weight: bold;
}

.oj-dialog .oj-dialog-header .oj-dialog-title {
  color: white;
}

.oj-dialog .oj-fwk-icon {
  color: white;
  margin-top: 1rem;
}

.oj-dialog .oj-fwk-icon:before {
  color: white;
}

/* Dialog Style - End */


/* ========================================================================================================== */
/* Form Layout Style - Start */
/* ========================================================================================================== */

.oj-form-layout .oj-formlayout-labels-inline .oj-label {
  color: #495057;
  font-weight: 500;
}

/* Form Layout Style - End */


/* ========================================================================================================== */
/* Collapsible Section Style - Start */
/* ========================================================================================================== */

.oj-collapsible-header {
  background-color: #f8f9fa;
  border-bottom: 1px solid #dee2e6;
}

/* Collapsible Section Style - End */


/* ========================================================================================================== */
/* Panel Style - Start */
/* ========================================================================================================== */

.oj-panel.oj-panel-shadow-md {
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.oj-panel.oj-selected {
  border-left: 4px solid #01474d;
}

/* Panel Style - End */


/* ========================================================================================================== */
/* Responsive Design - Mobile - Start */
/* ========================================================================================================== */

@media (max-width: 768px) {
    .oj-table {
        font-size: 0.875rem;
    }
    
    .oj-button-md {
        font-size: 0.875rem;
    }
    
    .oj-form-layout[max-columns="3"] {
        max-columns: 1;
    }
}

/* Responsive Design - Mobile - End */


/* ========================================================================================================== */
/* Print Styles - Start */
/* ========================================================================================================== */

@media print {
    .oj-button,
    .pagination-section {
        display: none !important;
    }
    
    .oj-table {
        width: 100%;
        font-size: 10pt;
    }
    
    .oj-collapsible {
        border: 1px solid #000;
        break-inside: avoid;
    }
}

/* Print Styles - End */


/* ========================================================================================================== */
/* Custom Utility Classes - Start */
/* ========================================================================================================== */

.custom-button-align {
    display: flex;
    gap: 0.5rem;
    align-items: center;
    justify-content: center;
}

/* Custom Utility Classes - End */
```

