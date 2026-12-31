# VBCS / Oracle JET UI Guardrails

Follow every rule below when creating or changing a VBCS page. Deliver all related files and changes together.

## 1. Create every referenced file

If the page refers to a file, create that file with its full content in the same delivery.

```json
"url": "[[ $application.path + 'resources/data/smacrequestsearchconfig.json' ]]"
```

- Here, `resources/data/smacrequestsearchconfig.json` must be generated.
- Match the file name and folder path exactly, including letter case.
- Check that the JSON is valid.

## 2. Declare every variable

Every variable used in HTML, actions, JSON configuration or service calls must be declared.

- Search pages with a request date filter need the page variables `p_from_request_date` and `p_to_request_date`.
- Cross-check each `$variables`, `$page.variables`, `$application.variables` and `$constants` reference against its declaration.
- Do the same for every `$listeners` and `$functions` reference.

## 3. Dialogs

Every `oj-dialog` must have these attributes:

```html
<!-- Delete confirmation dialog -->
<oj-dialog id="deleteDialog" dialog-title="Delete"
           cancel-behavior="icon" drag-affordance="title-bar" modality="modeless">
```

**Exception:** keep the loading and progress dialogs as they are. The user must not be able to close them.

```html
<!-- Loading dialog: cannot be closed by the user -->
<oj-dialog id="loadingDialog" dialog-title="Please wait..." cancel-behavior="none">

<!-- Download progress dialog: cannot be closed by the user -->
<oj-dialog id="downloadProgressDialog" dialog-title="Download Progress"
           cancel-behavior="none" modality="modal" style="width: 450px; max-width: 90%;">
```

## 4. Row action buttons (Edit, Delete, Renew)

For row action buttons inside an `oj-table`:

- Always use `display="icons"` and `chroming="borderless"`.
- Do not set the icon colour with inline style.
- Give each icon its own CSS class for the enabled and disabled states.
- Set the colour in the page CSS on both the class and its `::before`, scoped to the table ID, using `color` and `-webkit-text-fill-color` with `!important`.
- Use red for enabled and grey for disabled, so both stay visible on white and selected rows.
- Never hide an unavailable action. Show it disabled, with a `title` explaining why.
- Make the two `oj-bind-if` conditions exact opposites (`===` and `!==`, or `condition` and `!(condition)`).

```html
<!-- Renew enabled: red -->
<oj-bind-if test='[[ $current.row.renewal_allowed_flag === "Y" ]]'>
  <oj-button display="icons" chroming="borderless" title="Renew"
             on-oj-action="[[$listeners.renewBtnAction]]">
    <span slot="startIcon" class="oj-ux-ico-refresh smac-renew-on"></span>Renew
  </oj-button>
</oj-bind-if>

<!-- Renew disabled: grey -->
<oj-bind-if test='[[ $current.row.renewal_allowed_flag !== "Y" ]]'>
  <oj-button display="icons" chroming="borderless" disabled="true"
             title="Renew opens one month before expiry">
    <span slot="startIcon" class="oj-ux-ico-refresh smac-renew-off"></span>Renew
  </oj-button>
</oj-bind-if>
```

## 5. CSS comments

Every CSS rule needs a comment above it with three points: **why** it is needed, what it is **using**, and **what will happen** on the screen.

```css
/* Why: theme draws the row icon in white, so it cannot be seen.
   Using: class and ::before, scoped to the table ID, with !important.
   What happens: the enabled Renew icon shows in red. */
#smacTable .smac-renew-on,
#smacTable .smac-renew-on::before { color: #c90404 !important; -webkit-text-fill-color: #c90404 !important; }

/* Why: a disabled icon must stay visible on white rows.
   Using: class and ::before, scoped to the table ID, with !important.
   What happens: the disabled Renew icon shows in grey. */
#smacTable .smac-renew-off,
#smacTable .smac-renew-off::before { color: #8a8a8a !important; -webkit-text-fill-color: #8a8a8a !important; }

/* ==================== Page overrides - Start ==================== */

/* Payment badge: rounded pill shape */
.smac-pill { display: inline-block; padding: 1px 10px; border-radius: 12px; font-size: 12px; font-weight: bold; }

/* Payment badge: green when paid */
.smac-pill-ok { background: #dcf3e6; color: #1c7048; }

/* Payment badge: orange when not paid */
.smac-pill-warn { background: #fdeed3; color: #8a5600; }

/* Expiry date: red bold text when expired */
.smac-expired { color: #c0261d; font-weight: bold; }

/* Expiry date inside an input field: red text */
.smac-expired input { color: #c0261d !important; }

/* Toolbar: buttons in one row, level with the search box */
.smac-toolbar { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; min-height: 46px; }

/* Pager: Prev, count and Next on one line, centered */
.smac-pager { display: flex; flex-direction: row; flex-wrap: nowrap; justify-content: center; align-items: center; gap: 12px; padding: 8px; background: #fff; }

/* Pager: stop the "1-2 of 2 items" text from wrapping */
.smac-pager-text { white-space: nowrap; font-size: 13px; font-weight: 500; }

/* Renew enabled: force red, including the icon glyph (::before) */
#smacTable .smac-renew-on,
#smacTable .smac-renew-on::before { color: #c90404 !important; -webkit-text-fill-color: #c90404 !important; }

/* Renew disabled: force grey so it stays visible on white rows */
#smacTable .smac-renew-off,
#smacTable .smac-renew-off::before { color: #8a8a8a !important; -webkit-text-fill-color: #8a8a8a !important; }

/* ---------- Table header ---------- */

/* OPTIONAL: shorter table heading row (default in your screen is about 54px) */
#smacTable .oj-table-column-header-cell { height: 38px; padding-top: 4px; padding-bottom: 4px; vertical-align: middle; }

/* ---------- Table row data ---------- */

/* Cells: same vertical position in every column */
#smacTable .oj-table-data-cell { vertical-align: middle; }

/* OPTIONAL: smaller action buttons, so rows can shrink */
#smacTable { --oj-button-height: 1.75rem; }

/* OPTIONAL: less space above and below the row text */
#smacTable .oj-table-data-cell { padding-top: 2px; padding-bottom: 2px; }

/* OPTIONAL: remove extra space around buttons inside rows */
#smacTable .oj-table-data-cell .oj-button { margin-top: 0; margin-bottom: 0; }

/* ---------- About popup ---------- */

/* Label and value on the same line, in two columns */
.smac-about { display: grid; grid-template-columns: 40% 1fr; column-gap: 14px; row-gap: 12px; align-items: baseline; }

/* Labels: right aligned and bold */
.smac-about-label { text-align: right; font-weight: 600; }

/* Values: wrap long text such as email addresses */
.smac-about-value { overflow-wrap: anywhere; }

/* ==================== Page overrides - End ====================== */

```

Never put one CSS comment inside another.

## 6. HTML comments

Add a comment above every HTML block: search area, toolbar, each button, table, each column template, pager and each dialog.

```html
<!-- Renew disabled: grey -->
```
## Search filters

- `filterCriterionListener` must update `searchObj`, reset `in_offset` to `0`, then call `searchAc`.
  The user must not have to click Search after choosing or removing a filter.
- Read filter values whether they are plain (`"2026-12-01"`) or wrapped by field name
  (`{ "request_date": "2026-12-01" }`), at any nesting depth.
- Keep date-only values as they are. Convert date-time values to the local date.
- Test each filter (keyword, date, status, document status): select it, remove it,
  and check the values sent to the server and the rows returned.


## 7. Final check before delivery

Do not deliver until every item is checked.

- [ ] Every referenced file is created, including JSON files.
- [ ] Every variable, constant, listener and function is declared.
- [ ] Every `oj-dialog` has the required attributes, except loading and progress dialogs.
- [ ] Row action icons follow section 4.
- [ ] Every CSS rule has a why / using / what happens comment.
- [ ] Every HTML block has a comment.
- [ ] Anything not created or not tested is stated clearly.
- [ ] Selecting or removing any filter runs the search automatically.
- [ ] Every search filter has been tested and changes the results.

<!-- Add new rules above section 7 -->
