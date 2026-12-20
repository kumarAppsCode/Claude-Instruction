# VBCS Smart Search – UI / CSS / Chain Guardrail (v1)

**Status:** Approved corrections from user testing (2026-12-08).
**Read:** before generating ANY Smart Search page (Page JSON, HTML, CSS, JS, events) – together with `01_MAIN_Master_Instructions.md` and R06–R11.
**Precedence:** where this file and a reference file differ, **this file wins**. It replaces these SAMPLES:

| Replaced sample | File | Replaced by |
|---|---|---|
| `clearAllSmartSearchChips()` | R01 (AppModule) | Section 6 |
| `onResetAc` | R08 | Section 7 |
| `onExportAC` | R11 | Section 8 |
| `authCodeAc` calls in any chain | R03, R08, R09, R10, R11 | Not used (Section 0) |

---

## 0. Global rules (learned from testing)

1. **`authCodeAc` does not exist.** Never call `application:authCodeAc` in any chain. `authCode` / `authCodeAttach` constants are optional and created only if the user asks.
2. **Endpoint id format:** `<ExtensionID>:<serviceName>/<endpointName>`, e.g. `site_SmacApplication:ords/getSupplierDtl`. Extension ID and endpoint names come from the user; never guess them.
3. **Search / export call header:** `x-entity-type` = `encryptAC($constants.entityType)`, body `{ payload: encryptAC(searchObj) }`. (From the approved `onExportAC`; `searchAc` uses the same header.)
4. Every generated chain has `try / catch` with a user notification; a chain that opens a dialog closes it in `finally`.
5. Every chain or HTML part you are not sure about is marked in the test list (Section 9) as **`⚠ CHECK THIS ACTION CODE`**.

---

## 1. Toolbar buttons – icon `<span>` is mandatory

Every toolbar button carries a start icon span (white icon on the theme colour):

| Button | Icon span | Chain (listener) |
|---|---|---|
| Search | `<span slot="startIcon" class="oj-ux-ico-search" style="color: white;"></span>` | `searchAc` |
| Reset | `<span slot="startIcon" class="oj-ux-ico-reset-variable" style="color: white;"></span>` | `onResetAc` |
| Refresh | `<span slot="startIcon" class="oj-ux-ico-refresh" style="color: white;"></span>` | `onClickRefreshAc` |
| Export Excel | `<span slot="startIcon" class="oj-ux-ico-file-excel" style="color: white;"></span>` | `onExportAC` |
| Create | `<span slot="startIcon" class="oj-ux-ico-plus" style="color: white;"></span>` | `onClickCreate` |

```html
<!-- ==================== Toolbar Buttons - Start ==================== -->
<oj-button id="searchBtn" on-oj-action="[[$listeners.searchBtnAction]]">
  <span slot="startIcon" class="oj-ux-ico-search" style="color: white;"></span>
  Search
</oj-button>
<!-- ==================== Toolbar Buttons - End ====================== -->
```
Scaffold HTML has `id` only; `on-oj-action` is added in Step 4-E (MAIN §6.7).

---

## 2. Service Data Providers – `endpoint` AND `fetchChain` are both mandatory

Every SDP variable must contain **`endpoint`** (it was missing in generated code) and **`fetchChain`**, and the fetch chain JS must be generated.

```json
"getStatusListSDP": {
  "type": "vb/ServiceDataProvider",
  "defaultValue": {
    "keyAttributes": "status_id",
    "itemsPath": "items",
    "responseType": "getStatusResponse",
    "transformsContext": {
      "vb-textFilterAttributes": [
        "status_name"
      ]
    },
    "endpoint": "site_SmacApplication:ords/getMaterial",
    "fetchChain": "getStatusFetch"
  }
}
```

Validation before delivery: for every SDP check that **(a)** `endpoint` exists and matches that LOV's own endpoint, **(b)** a chain with the `fetchChain` name is delivered, **(c)** `responseType` has a type and `@decorators` entry in Page JSON.

**Fetch chain – CONFIRMED SAMPLE (getMaterialFetch):**
```javascript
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

---

## 3. oj-table column templates – mandatory when the column exists

These were missing in generated pages. Include them inside `<oj-table>` whenever the column is present.

### 3.1 Status badge (column template `badge`, field `status_name`)
```html
<template slot="badge">
  <oj-bind-if test='[[ $current.row.status_code === "APR" || $current.row.status_code === "CMPL"]]'>
    <span style="font-size: 12px; color: green; font-weight: bold;">Approved</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "DRA" ]]'>
    <span style="font-size: 12px; color: black; font-weight: bold;">Draft</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "PEN" ]]'>
    <span style="font-size: 12px; color: #ff8c00; font-weight: bold;">Pending</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "REJ" ]]'>
    <span style="font-size: 12px; color: red; font-weight: bold;">Rejected</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "RIA" ]]'>
    <span style="font-size: 12px; color: #57139c; font-weight: bold;">Returned to Creator for Information</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "RIM" ]]'>
    <span style="font-size: 12px; color: #57139c; font-weight: bold;">Returned to Creator for Information</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "RPA" ]]'>
    <span style="font-size: 12px; color: #7d3807; font-weight: bold;">Approver More Information</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "CAN" ]]'>
    <span style="font-size: 12px; color: #660544; font-weight: bold;">Cancelled</span>
  </oj-bind-if>
  <oj-bind-if test='[[ $current.row.status_code === "WRW" || $current.row.status_code === "WR" ]]'>
    <span style="font-size: 12px; color: #7a5705; font-weight: bold;">Withdrawn</span>
  </oj-bind-if>
</template>
```
Requires `status_code` in the search response type.

### 3.2 Pending With (column template `pending_with_template`) – apps with approval
```html
<!-- Pending with template -->
<template slot="pending_with_template">
  <div style="text-align:center;">
    <oj-bind-if
      test='[[ $current.row.status_code==="PEN" || $current.row.status_code==="RIA"|| $current.row.status_code==="RIM"|| $current.row.status_code==="RPA"]]'>
      <span class="oj-flex-item oj-sm-12 oj-md-1 oj-ux-ico-progress-list-pending"
          style="margin:2px ;font-size:18px; width:80px; height:18px; margin-right:15px;"
          id="pendingid" on-click="[[$listeners.pendingidClick]]"></span>
    </oj-bind-if>
  </div>
</template>
```
Listener `pendingidClick` → `onPendingWithAc` → `#pendingDialog` (R10, Open / Close chains).

### 3.3 Integration document hyperlink (e.g. `fpa_no`)
```html
<template slot="fpa_no">
  <a style="font-size: 13px;font-weight: bold;" on-click="[[$listeners.hyperlinkClick2]]"><oj-bind-text value="[[ $current.data ]]"></oj-bind-text></a>
</template>
```
Listener `hyperlinkClick2` → deep-link chain (R09).

### 3.4 Integration status – Error link + Success text
```html
<template slot="integration_status">
  <oj-bind-if test='[[ ($current.row.integration_status === "ERROR" || $current.row.integration_status === "Error")?true:false ]]'>
    <a style="font-size: 12px;color: red;font-weight: bold;" on-click="[[$listeners.hyperlinkClick]]">Error</a>
  </oj-bind-if>
  <oj-bind-if test='[[ ($current.row.integration_status === "Success" || $current.row.integration_status === "AP_INVOICE_CREATED" || $current.row.integration_status === "AP Invoice Created")?true:false ]]'>
    <span style="font-size: 12px; color: green; font-weight: bold;">Success</span>
  </oj-bind-if>
</template>
```
**Error popup must be covered:** listener `hyperlinkClick` → `HyperlinkClickChain` (R09) → `#errorDialog` with `clobMessage` + Close chain (R10). If the app has no integration, the checklist must say "No integration – 3.3 / 3.4 not used" so the point is consciously closed.

---

## 4. Table column definitions – frozen edges

- First column `Actions`: `"frozenEdge": "start"`.
- **Last column: `"frozenEdge": "end"` – always.**
  - App with approval → last column is **Pending With** (`template: pending_with_template`).
  - App without approval → last column is **About** (`template: about`).

```json
{
  "headerText": "Pending With",
  "field": "pending_with",
  "resizable": "enabled",
  "template": "pending_with_template",
  "frozenEdge": "end",
  "width": "76"
}
```

---

## 5. Smart Search wiring – deliver ONE BY ONE

Filters work only when these three parts agree. Deliver each as a separate step, in this order, and wait for the user between steps if asked:

| Step | Deliverable | Where |
|---|---|---|
| 5.1 | `<app>searchconfig.json` (e.g. `smacsearchconfig.json`) | `resources/data/`, referenced by `searchConfiguration.url` |
| 5.2 | `searchContext` **defaultValue** – given separately | Page JSON variable `searchContext` |
| 5.3 | `filterCriterionListener` chain | Page → Action Chains (bound to `filterCriterion` `onValueChanged`) |

**Mapping table (mandatory in the checklist):**

| Filter `$tag` | searchconfig.json entry | searchContext filter key | LOV SDP / options | filterCriterionListener reads | `searchObj` field |
|---|---|---|---|---|---|

Rules:
- The same tag name in all three places; every `searchObj` field set by the listener exists in the `searchObj` type with the same case.
- Handle both shapes of `event.value`: `$tag === "_root_"` (several chips) and a single criterion.
- Keyword: `$keyword$` → `criteria.text`. Date range: sub-criteria `$ge` / `$le`.
- `<app>searchconfig.json` structure: use the user's sample. If no sample is in the project, ask for one (do not invent the format).
- The old project file `Smart Search filterCriterionListener.Js` is a structure example only. Do **not** copy its defects: `P_TO_DATE` overwritten with status, upper-case `P_*` names that do not match `searchObj`, empty `catch`.

---

## 6. `clearAllSmartSearchChips` – AppModule (replaces R01 version)

**Level:** Application · **Configured at:** Application → JavaScript (AppModule)

```javascript
/**
 * Clear all Smart Search filter chips (sequential, re-queries DOM each time)
 */
async clearAllSmartSearchChips() {
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  const ROOT = '#freq_smartsearch-applied-filters';
  const fire = (el) => {
    ['mousedown', 'mouseup', 'click'].forEach((t) =>
      el.dispatchEvent(new MouseEvent(t, { bubbles: true, cancelable: true, view: window }))
    );
  };

  try {
    let guard = 20; // safety stop
    while (guard-- > 0) {
      const chips = document.querySelectorAll(`${ROOT} li.oj-sp-filter-chip-applied`);
      if (!chips.length) break;

      const chip = chips[0];
      // 1) visible close icon, 2) its icon span, 3) hidden anchor as last resort
      const targets = [
        chip.querySelector('div.oj-sp-filter-chip-close-anchor'),
        chip.querySelector('.oj-ux-ico-close'),
        chip.querySelector('a.oj-sp-filter-chip-close-anchor-invisible')
      ].filter(Boolean);

      let removed = false;
      for (const t of targets) {
        fire(t);
        await sleep(200);
        if (document.querySelectorAll(`${ROOT} li.oj-sp-filter-chip-applied`).length < chips.length) {
          removed = true;
          break;
        }
      }
      if (!removed) {
        console.warn('Chip could not be removed via DOM click');
        break;
      }
    }
  } catch (e) {
    console.warn('Failed to clear chips:', e);
  } finally {
    // optional: trigger your search/refresh action chain here if the table does not reload
  }
}
```
It is `async` – callers must `await` it.

---

## 7. `onResetAc` (replaces R08 version)

**Level:** Page · **Listener:** `resetBtnAction`

```javascript
define([
  'vb/action/actionChain',
  'vb/action/actions',
  'vb/action/actionUtils',
], (
  ActionChain,
  Actions,
  ActionUtils
) => {
  'use strict';

  class onResetAc extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      // Reset - Start
      try {
        // 1) Clear applied Smart Search chips (opens "N applied filters" panel, removes each chip)
        await $application.functions.clearAllSmartSearchChips();

        // 2) Reset search parameters (after chips, because filterCriterionListener may write to searchObj)
        await Actions.resetVariables(context, {
          variables: [
            '$variables.searchObj',
          ],
        });

        // 3) Reload the table
        await Actions.callChain(context, {
          chain: 'searchAc',
        });
      } catch (error) {
        await Actions.fireNotificationEvent(context, {
          summary: 'Reset failed',
          message: (error && error.message) || 'Unexpected error',
          type: 'error',
          displayMode: 'transient',
        });
      }
      // Reset - End
    }
  }

  return onResetAc;
});
```
Order matters: chips first, then `resetVariables`, then `searchAc`.

---

## 8. `onExportAC` (replaces R11 version)

**Level:** Page · **Listener:** `exportBtnAction` · Uses the **`#downloadProgressDialog`** (open in `try`, close in `finally`), not `#loadingDialog`. No `authCodeAc`. Header `x-entity-type`.

Page JSON must have `downloadProgress` (object) and `isExporting` (boolean), constant `entityType`, and the page HTML must have `<oj-dialog id="downloadProgressDialog">` bound to `downloadProgress` (R07).

Per application change only: `COLUMN_DEFINITIONS`, endpoint, sheet name, file-name prefix.

```javascript
define([
  'vb/action/actionChain',
  'vb/action/actions',
  'vb/action/actionUtils',
], (
  ActionChain,
  Actions,
  ActionUtils
) => {
  'use strict';

  // ============================================================
  // COLUMN DEFINITIONS - single source of truth
  // To add a column: add ONE object below. Nothing else changes.
  //   header | width | type: 'text' | 'number' | 'date' | total (number only) | value(record)
  // ============================================================
  const COLUMN_DEFINITIONS = [
    { header: 'Reference No',      width: 22, type: 'text',   value: r => r.smac_payment_ref_number || '' },
    { header: 'Request Date',      width: 15, type: 'date',   value: r => r.request_date },
    { header: 'Status',            width: 20, type: 'text',   value: r => r.status_name || '' },
    { header: 'Material Category', width: 25, type: 'text',   value: r => r.material_category_name || '' },
    { header: 'Requester',         width: 22, type: 'text',   value: r => r.requester_name || '' },
    { header: 'CR Number',         width: 18, type: 'text',   value: r => r.cr_number || '' },
    { header: 'Supplier Name',     width: 28, type: 'text',   value: r => r.supplier_name || '' },
    { header: 'Supplier Number',   width: 18, type: 'text',   value: r => r.supplier_number || '' },
    { header: 'Supplier Type',     width: 18, type: 'text',   value: r => r.supplier_type || '' },
    { header: 'Previous Expiry',   width: 15, type: 'date',   value: r => r.previous_expiry_date },
    { header: 'New Expiry',        width: 15, type: 'date',   value: r => r.new_expiry_date },
    { header: 'No of Lines',       width: 12, type: 'number', value: r => r.no_of_line },
    { header: 'Total Amount (OMR)', width: 20, type: 'number', total: true, value: r => r.total_amount },
    { header: 'Payment Status',    width: 18, type: 'text',   value: r => r.payment_status || '' },
    { header: 'Payment Mode',      width: 18, type: 'text',   value: r => r.payment_mode || '' },
    { header: 'Payment Date',      width: 18, type: 'date',   value: r => r.payment_date },

    // ADD NEW COLUMNS HERE - copy a line above and edit header/type/value.
  ];

  class onExportAC extends ActionChain {

    /**
     * Export all matching SMAC payment records to Excel (SheetJS) with progress tracking.
     * Re-uses the current searchObj, so every active filter (including the date range) applies.
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $constants, $variables } = context;

      try {
        // Reset progress, then open the progress dialog
        $variables.downloadProgress = {
          status: 'Initializing export...',
          percentage: 0,
          currentChunk: 0,
          totalChunks: 0,
          processedRows: 0,
          totalRows: 0,
        };
        $variables.isExporting = true;

        // Open the progress dialog (#downloadProgressDialog in the page HTML)
        await Actions.callComponentMethod(context, {
          selector: '#downloadProgressDialog',
          method: 'open',
        });

        await new Promise(resolve => setTimeout(resolve, 200));

        // Make sure SheetJS is available
        if (!window.XLSX || !window.XLSX.utils || !window.XLSX.utils.book_new) {
          $variables.downloadProgress.status = 'Loading Excel library...';
          await $application.functions.loadXLSX();
        }
        if (!window.XLSX || !window.XLSX.utils || !window.XLSX.utils.book_new) {
          throw new Error('Excel library not available. Please try again.');
        }

        $variables.downloadProgress.status = 'Fetching records from server...';
        $variables.downloadProgress.percentage = 5;

        // Same filters as the list, but all rows
        const exportSearchObj = {
          ...$variables.searchObj,
          // p_supplier_id: String($application.variables.supTypeVar.vendor_id),
          in_limit: '999999',
          in_offset: '0',
        };

        const encryptSearch = await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: exportSearchObj,
          },
        });

        const entityType = await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: $constants.entityType,
          },
        });

        $variables.downloadProgress.status = 'Downloading data...';
        $variables.downloadProgress.percentage = 15;

        const response = await Actions.callRest(context, {
          endpoint: 'site_SmacApplication:ords/postPaymentSearch',
          headers: {
            'x-entity-type': entityType,
          },
          body: { payload: encryptSearch },
        });

        if (!response || !response.ok) {
          throw new Error('Export request failed');
        }

        const allRecords = (response.body && response.body.P_OUTPUT) || [];
        const totalRecords = allRecords.length;

        if (totalRecords === 0) {
          await Actions.fireNotificationEvent(context, {
            summary: 'No records to export',
            displayMode: 'transient',
            type: 'warning',
          });
          return;
        }

        $variables.downloadProgress.status = 'Processing records...';
        $variables.downloadProgress.percentage = 25;
        $variables.downloadProgress.totalRows = totalRecords;

        const CHUNK_SIZE = 1000;
        const totalChunks = Math.ceil(totalRecords / CHUNK_SIZE);
        $variables.downloadProgress.totalChunks = totalChunks;

        // Headers: S.No + configured columns
        const headers = ['S.No', ...COLUMN_DEFINITIONS.map(c => c.header)];

        const amountColumns = [];
        const dateColumns = [];
        COLUMN_DEFINITIONS.forEach((col, i) => {
          const colIndex = i + 1;   // S.No is index 0
          if (col.type === 'number' && col.total) amountColumns.push(colIndex);
          if (col.type === 'date') dateColumns.push(colIndex);
        });

        const allExcelData = [headers];
        const totals = {};
        amountColumns.forEach(colIndex => { totals[colIndex] = 0; });

        for (let chunkIndex = 0; chunkIndex < totalChunks; chunkIndex++) {
          const startIdx = chunkIndex * CHUNK_SIZE;
          const endIdx = Math.min(startIdx + CHUNK_SIZE, totalRecords);
          const chunk = allRecords.slice(startIdx, endIdx);

          chunk.forEach((record, index) => {
            const row = [startIdx + index + 1];

            COLUMN_DEFINITIONS.forEach((col, i) => {
              const colIndex = i + 1;
              const raw = col.value(record);

              if (col.type === 'number') {
                const numeric = this.parseAmount(raw);
                if (col.total) totals[colIndex] += numeric;
                row.push(numeric);
              } else if (col.type === 'date') {
                row.push(this.getDateValue(raw));
              } else {
                row.push(raw || '');
              }
            });

            allExcelData.push(row);
          });

          const processedRows = endIdx;
          $variables.downloadProgress = {
            status: `Processing records... (${processedRows.toLocaleString()} of ${totalRecords.toLocaleString()})`,
            percentage: Math.round(25 + (processedRows / totalRecords) * 60),
            currentChunk: chunkIndex + 1,
            totalChunks: totalChunks,
            processedRows: processedRows,
            totalRows: totalRecords,
          };

          await new Promise(resolve => setTimeout(resolve, 100));
        }

        // Blank row + TOTAL row
        const blankRow = new Array(headers.length).fill('');
        const totalRow = new Array(headers.length).fill('');
        totalRow[0] = 'TOTAL';
        amountColumns.forEach(colIndex => { totalRow[colIndex] = totals[colIndex]; });
        allExcelData.push(blankRow, totalRow);

        $variables.downloadProgress.status = 'Creating Excel file...';
        $variables.downloadProgress.percentage = 90;
        await new Promise(resolve => setTimeout(resolve, 100));

        const workbook = window.XLSX.utils.book_new();
        const worksheet = window.XLSX.utils.aoa_to_sheet(allExcelData);

        worksheet['!cols'] = this.getColumnWidths();
        this.formatAmountColumns(worksheet, allExcelData.length, amountColumns, totalRecords);
        this.formatDateColumns(worksheet, dateColumns, totalRecords);
        worksheet['!autofilter'] = { ref: this.getAutoFilterRange(headers.length, allExcelData.length - 2) };

        window.XLSX.utils.book_append_sheet(workbook, worksheet, 'SMAC Payments');

        $variables.downloadProgress.status = 'Downloading file...';
        $variables.downloadProgress.percentage = 95;
        await new Promise(resolve => setTimeout(resolve, 100));

        const now = new Date();
        const day = String(now.getDate()).padStart(2, '0');
        const month = now.toLocaleString('en-US', { month: 'short' });
        const year = now.getFullYear();
        const filename = `SMAC_Payments_Export_${day}_${month}_${year}.xlsx`;

        window.XLSX.writeFile(workbook, filename);

        $variables.downloadProgress.status = 'Export completed!';
        $variables.downloadProgress.percentage = 100;
        await new Promise(resolve => setTimeout(resolve, 100));

        await Actions.fireNotificationEvent(context, {
          summary: `Successfully exported ${totalRecords.toLocaleString()} records`,
          message: `File saved as: ${filename}`,
          displayMode: 'transient',
          type: 'confirmation',
        });
      } catch (error) {
        await Actions.fireNotificationEvent(context, {
          summary: 'Export failed',
          message: (error && error.message) || 'An unexpected error occurred',
          displayMode: 'transient',
          type: 'error',
        });
      } finally {
        $variables.isExporting = false;
        await Actions.callComponentMethod(context, {
          selector: '#downloadProgressDialog',
          method: 'close',
        });
      }
    }

    // Column widths: S.No + one entry per configured column
    getColumnWidths() {
      return [
        { wch: 8 },
        ...COLUMN_DEFINITIONS.map(col => ({ wch: col.width })),
      ];
    }

    // Amount columns: 3 decimals (OMR)
    formatAmountColumns(worksheet, totalRowCount, amountColumns, dataRowCount) {
      amountColumns.forEach(colIndex => {
        const colLetter = window.XLSX.utils.encode_col(colIndex);

        for (let rowIndex = 1; rowIndex <= dataRowCount; rowIndex++) {
          const cellAddress = `${colLetter}${rowIndex + 1}`;
          if (worksheet[cellAddress]) {
            worksheet[cellAddress].z = '#,##0.000';
          }
        }

        const totalCellAddress = `${colLetter}${totalRowCount}`;
        if (worksheet[totalCellAddress]) {
          worksheet[totalCellAddress].z = '#,##0.000';
        }
      });
    }

    // Date columns: real Excel dates so the filter groups by Year / Month / Day
    formatDateColumns(worksheet, dateColumnIndices, dataRowCount) {
      dateColumnIndices.forEach(colIndex => {
        const colLetter = window.XLSX.utils.encode_col(colIndex);

        for (let rowIndex = 1; rowIndex <= dataRowCount; rowIndex++) {
          const cellAddress = `${colLetter}${rowIndex + 1}`;
          if (worksheet[cellAddress] && worksheet[cellAddress].t !== 's') {
            worksheet[cellAddress].z = 'dd-mmm-yyyy';
          }
        }
      });
    }

    // Auto-filter range (excludes blank and total rows)
    getAutoFilterRange(colCount, dataRowCount) {
      const endCol = window.XLSX.utils.encode_col(colCount - 1);
      return `A1:${endCol}${dataRowCount}`;
    }

    // Raw date string -> JS Date (real Excel date). Blank cell if missing or invalid.
    getDateValue(dateString) {
      if (!dateString) return '';
      const date = new Date(dateString);
      return isNaN(date.getTime()) ? '' : date;
    }

    // Amount -> number
    parseAmount(amount) {
      if (!amount && amount !== 0) return 0;
      const numericAmount = typeof amount === 'string' ? parseFloat(amount) : amount;
      return isNaN(numericAmount) ? 0 : numericAmount;
    }
  }

  return onExportAC;
});
```

---

## 9. Final deliverable – Test list (after ALL code is delivered)

After the last code file, always deliver a **test list** the user copies into a notepad and ticks while testing. It covers **every page** (not only Smart Search): each HTML button / icon / link and every action chain.

Format (one row per test; plain text so it pastes cleanly):

```
TEST LIST – <App name> – <date>
Legend: [ ] not tested   [x] passed   [!] failed   ⚠ CHECK THIS = Claude is not 100% sure of this code

# | Page | Element / event | Chain | Steps | Expected result | Flag
1 | <search page> | Page load (vbAfterNavigate) | vbAfterNavigateListener -> searchAc | Open the page | Chips ordered, placeholder set, table loads first page | 
2 | <search page> | Search button | searchAc | Enter keyword, click Search | Table filtered, pagination text updated | 
3 | <search page> | Reset button | onResetAc | Apply 2 chips, click Reset | All chips removed, searchObj default, table reloads | 
4 | <search page> | Refresh button | onClickRefreshAc | Click Refresh | Loading dialog opens and closes, table reloads | 
5 | <search page> | Export Excel button | onExportAC | Apply a date filter, click Export | Progress dialog, file downloads with filtered rows + TOTAL row | 
6 | <search page> | Create button | onClickCreate | Click Create | New (Add) page opens in create mode | 
7 | <add/edit page> | Page load | ... | ... | ... | 
...
```

Mandatory rows (when present in the app): page load, `searchAc`, `onResetAc`, `onClickRefreshAc`, `onExportAC`, `onClickCreate` + the created page, Next / Prev, every filter chip (one row per filter `$tag`), every row icon (edit, history, cancel, delete, download, about, pending-with), every dialog Ok and Cancel, hyperlink + error popup, every SDP / LOV loads, every Add/Edit page button.

Any chain or binding Claude is unsure about gets `⚠ CHECK THIS ACTION CODE` in the Flag column plus one line saying why.

---

## Changelog
- 2026-12-08 – v1: created from user test feedback (buttons, SDP endpoint/fetchChain, table templates, frozenEdge, Smart Search wiring, chips clear, onResetAc, onExportAC, test list).
