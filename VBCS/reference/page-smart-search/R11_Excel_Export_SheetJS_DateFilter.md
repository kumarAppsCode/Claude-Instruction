# R11 – Excel export: `exportExcelAC` / `onExportAC` (date-filter based, SheetJS)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → Action Chain `onExportAC` (listener `exportBtnAction` on the Export button) · **Technology:** VBCS / Fusion VBS + SheetJS (`window.XLSX`, loaded by `AppModule.loadXLSX`, R01) + ORDS export endpoint

## What it does (user rule: date-based filter Excel export)
1. Opens `#loadingDialog`, initializes `$variables.downloadProgress` and sets `isExporting = true` (the `downloadProgressDialog` in the page HTML is bound to `isExporting`, R07).
2. Checks that `window.XLSX` is ready (waits once).
3. Builds `exportSearchObj = { ...searchObj, in_limit: '999999', in_offset: '0' }` – so **every active filter, including the from / to date filters set through Smart Search, is applied to the export**.
4. `encryptAC` → `authCodeAc` → ORDS `…Export` endpoint (header `x-authority-code`).
5. Builds the sheet from `COLUMN_DEFINITIONS` in chunks of 1000 rows with progress updates; **date columns are real `Date` objects** (format `dd-mmm-yyyy`) so Excel filter grouping works; amount columns marked `total: true` get a TOTAL row; autofilter and column widths are applied.
6. `XLSX.writeFile(workbook, 'Invoice_Management_Export_<dd>_<Mon>_<yyyy>.xlsx')`, then closes the dialog and shows a success notification.
7. `catch`: logs, sets `isExporting = false`, closes `#loadingDialog`, shows "Export failed".

## Per-application change
`COLUMN_DEFINITIONS` (header, width, type `text | number | date`, `total`, `value`), endpoint name, sheet name, file-name prefix, `searchObj` fields. Add a column = add ONE line to `COLUMN_DEFINITIONS`.

## Rules
- Reuse this chain for any date-filtered export; do not add another Excel library (R12 is optional and separate).
- Always send the same filters the list uses (spread `searchObj`).
- The server export procedure must return all rows without the pagination limit (high `in_limit`) – see R14 / R15 `get_data`.

## Known observations
- Uses `console.log` / `console.error` directly (ignores `DEBUG_MODE`); wrap them in `$application.functions.log` if silence is required.
- The success path closes the dialog inline; the error path does so in `catch`. A `finally` would be equivalent and is the recommended shape (MAIN §7.1) – left as-is.
- `loadingDialog` and the progress dialog (`isExporting`) are both shown during export.

## Code (SAMPLE, as uploaded)
**Source file:** `9_Export_Excel_Button_-_onExportAC.js`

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

  /**
   * ============================================================
   * ✅ COLUMN DEFINITIONS — SINGLE SOURCE OF TRUTH
   * ------------------------------------------------------------
   * To add a NEW column in future: just add ONE object below,
   * in the position you want it to appear. Nothing else in this
   * file needs to change — header, width, row value, date
   * formatting, and amount totals are all driven from this array.
   *
   * Fields:
   *  - header : column title shown in Excel
   *  - width  : column width (wch)
   *  - type   : 'text' | 'number' | 'date'
   *  - total  : true only for 'number' columns that should be
   *             summed in the TOTAL row (e.g. amount columns)
   *  - value  : (record) => raw value from the record
   *
   * NOTE: 'S.No' (row index) and 'TOTAL' label are handled
   * separately below since they aren't record fields.
   * ============================================================
   */
    const COLUMN_DEFINITIONS = [
      { header: 'Request No',              width: 15, type: 'text',   value: r => r.cic_request_no || '' },
      { header: 'Region',                  width: 12, type: 'text',   value: r => r.region_name || '' },
      { header: 'Request Date',            width: 15, type: 'date',   value: r => r.request_date },
      { header: 'Status',                  width: 20, type: 'text',   value: r => r.status_name || '' },
      { header: 'Invoice Type',            width: 15, type: 'text',   value: r => r.invoice_type || '' },
      { header: 'Supplier Name',           width: 25, type: 'text',   value: r => r.supplier_name || '' },
      { header: 'Supplier Type',           width: 18, type: 'text',   value: r => r.supplier_type || '' },
      { header: 'Supplier Code',           width: 18, type: 'text',   value: r => r.supplier_site_code || '' },
      { header: 'PO Number',               width: 18, type: 'text',   value: r => r.po_number || '' },
      { header: 'Invoice No',              width: 18, type: 'text',   value: r => r.invoice_no || '' },
      { header: 'Total Invoice Amount',    width: 20, type: 'number', total: true, value: r => r.invoice_total_amount },
      { header: 'Net Amount',              width: 18, type: 'number', total: true, value: r => r.net_payable_amount },
      { header: 'Vocher Number',           width: 18, type: 'text',   value: r => r.fpa_no || '' },
      { header: 'Paid Date',               width: 15, type: 'date',   value: r => r.paid_date },
      { header: 'Payment Reference Number',width: 22, type: 'text',   value: r => r.payment_reference_number || '' },
      { header: 'Payment Status',          width: 18, type: 'text',   value: r => r.payment_status || '' },
      { header: 'Fusion Status',           width: 18, type: 'text',   value: r => r.integration_status || '' },
      { header: 'Document Status',         width: 22, type: 'text',   value: r => r.document_collection_status || '' },
      { header: 'Pending With',            width: 20, type: 'text',   value: r => r.pending_with || '' },
      { header: 'CIC Type',                width: 16, type: 'text',   value: r => (r.cic_type === 'SUPPLIER' ? 'Supplier' : (r.cic_type ? 'Other CIC User' : '')) },
      { header: 'Created By',              width: 20, type: 'text',   value: r => r.created_by_new || '' },
      { header: 'Created Date',            width: 15, type: 'date',   value: r => r.created_date },
      { header: 'Last Updated By',         width: 20, type: 'text',   value: r => r.last_updated_by || '' },
      { header: 'Last Updated Date',       width: 15, type: 'date',   value: r => r.last_updated_date },
      { header: 'Last Updated Login',      width: 20, type: 'text',   value: r => r.last_updated_login || '' },

      // 👉 ADD NEW COLUMNS HERE — copy a line above and edit header/type/value.
    ];

  class onExportAC extends ActionChain {

    /**
     * Export all CIC Invoice records to Excel with progress tracking
     * @param {Object} context
     */
    async run(context) {
      const { $page, $flow, $application, $constants, $variables } = context;

      try {
        const loadingDialogOpen = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'open',
        });

        console.log("🚀 Starting Excel export with progress tracking...");

        // ✅ Reset progress and show dialog
        $variables.downloadProgress = {
          status: "Initializing export...",
          percentage: 0,
          currentChunk: 0,
          totalChunks: 0,
          processedRows: 0,
          totalRows: 0
        };
        $variables.isExporting = true;

        // Small delay to let dialog render
        await new Promise(resolve => setTimeout(resolve, 200));

        // ✅ CRITICAL: Check if XLSX is loaded
        if (!window.XLSX || !window.XLSX.utils || !window.XLSX.utils.book_new) {
          console.log("⚠️ XLSX not loaded, loading now...");
          $variables.downloadProgress.status = "Loading Excel library...";
          await new Promise(resolve => setTimeout(resolve, 500));
        }

        // ✅ Verify XLSX is available
        if (!window.XLSX || !window.XLSX.utils || !window.XLSX.utils.book_new) {
          throw new Error('Excel library not available. Please try again.');
        }

        console.log("✅ XLSX library confirmed available");

        // ✅ Update progress
        $variables.downloadProgress.status = "Fetching records from server...";
        $variables.downloadProgress.percentage = 5;

        // ✅ STEP 1: Fetch ALL records
        const exportSearchObj = {
          ...$variables.searchObj,
          in_limit: '999999',
          in_offset: '0'
        };

        console.log("📦 Export Search Object:", exportSearchObj);

        // ✅ STEP 2: Encrypt
        let encryptSearch = await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: exportSearchObj,
          },
        });

        const encrySearchObj = { payload: encryptSearch };

        // ✅ STEP 3: Get auth code
        let authCodeAcJs = await Actions.callChain(context, {
          chain: 'application:authCodeAc',
        });

        // ✅ Update progress
        $variables.downloadProgress.status = "Downloading data...";
        $variables.downloadProgress.percentage = 15;

        // ✅ STEP 4: Fetch records
        console.log("⬇️ Calling REST with high limit for export...");

        const response = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:ORDS/postSearchExport',
          headers: {
            'x-authority-code': authCodeAcJs,
          },
          body: encrySearchObj,
        });

        console.log("📊 Response record count:", response.body.P_OUTPUT?.length);

        if (!response.ok || !response.body.P_OUTPUT || response.body.P_OUTPUT.length === 0) {
          $variables.isExporting = false;
          await Actions.fireNotificationEvent(context, {
            summary: 'No records to export',
            displayMode: 'transient',
            type: 'warning'
          });
          const loadingDialogClose = await Actions.callComponentMethod(context, {
            selector: '#loadingDialog',
            method: 'close',
          });

          return;
        }

        const allRecords = response.body.P_OUTPUT;
        const totalRecords = allRecords.length;
        console.log("✅ Total records fetched:", totalRecords);

        // ✅ Update progress with total count
        $variables.downloadProgress.status = "Processing records...";
        $variables.downloadProgress.percentage = 25;
        $variables.downloadProgress.totalRows = totalRecords;

        // ✅ CHUNKED PROCESSING
        const CHUNK_SIZE = 1000;
        const totalChunks = Math.ceil(totalRecords / CHUNK_SIZE);
        $variables.downloadProgress.totalChunks = totalChunks;

        console.log(`📊 Processing ${totalRecords} records in ${totalChunks} chunks of ${CHUNK_SIZE}`);

        // ✅ Build headers: S.No + every configured column, in order
        const headers = ['S.No', ...COLUMN_DEFINITIONS.map(c => c.header)];

        // ✅ Derive amount (total-able) and date column indices from config (S.No is index 0)
        const amountColumns = [];
        const dateColumns = [];
        COLUMN_DEFINITIONS.forEach((col, i) => {
          const colIndex = i + 1; // +1 to account for S.No at index 0
          if (col.type === 'number' && col.total) amountColumns.push(colIndex);
          if (col.type === 'date') dateColumns.push(colIndex);
        });

        let allExcelData = [];
        allExcelData.push(headers);

        // ✅ Running totals keyed by column index (only for type:'number', total:true)
        const totals = {};
        amountColumns.forEach(colIndex => { totals[colIndex] = 0; });

        // Process chunks
        for (let chunkIndex = 0; chunkIndex < totalChunks; chunkIndex++) {
          const startIdx = chunkIndex * CHUNK_SIZE;
          const endIdx = Math.min(startIdx + CHUNK_SIZE, totalRecords);
          const chunk = allRecords.slice(startIdx, endIdx);

          console.log(`Processing chunk ${chunkIndex + 1}/${totalChunks}: rows ${startIdx + 1}-${endIdx}`);

          chunk.forEach((record, index) => {
            const globalIndex = startIdx + index + 1;

            const row = [globalIndex];

            COLUMN_DEFINITIONS.forEach((col, i) => {
              const colIndex = i + 1;
              let raw = col.value(record);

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

          // ✅ Update progress after each chunk
          const processedRows = endIdx;
          const percentage = Math.round(25 + (processedRows / totalRecords) * 60);

          $variables.downloadProgress = {
            status: `Processing records... (${processedRows.toLocaleString()} of ${totalRecords.toLocaleString()})`,
            percentage: percentage,
            currentChunk: chunkIndex + 1,
            totalChunks: totalChunks,
            processedRows: processedRows,
            totalRows: totalRecords
          };

          await new Promise(resolve => setTimeout(resolve, 100));
        }

        console.log("✅ All chunks processed");

        // ✅ Blank row + Total row aligned to header length
        const blankRow = new Array(headers.length).fill('');
        const totalRow = new Array(headers.length).fill('');
        totalRow[0] = 'TOTAL';
        amountColumns.forEach(colIndex => { totalRow[colIndex] = totals[colIndex]; });
        allExcelData.push(blankRow, totalRow);

        // ✅ Update progress - Creating Excel file
        $variables.downloadProgress.status = "Creating Excel file...";
        $variables.downloadProgress.percentage = 90;
        await new Promise(resolve => setTimeout(resolve, 100));

        // ✅ Create workbook
        console.log("📊 Creating workbook...");
        const workbook = window.XLSX.utils.book_new();
        const worksheet = window.XLSX.utils.aoa_to_sheet(allExcelData);
        console.log("✅ Workbook created");

        // ✅ Apply column widths
        worksheet['!cols'] = this.getColumnWidths();
        console.log("📏 Column widths applied");

        // ✅ Format amount columns
        this.formatAmountColumns(worksheet, allExcelData.length, amountColumns, totalRecords);
        console.log("💵 Amount columns formatted");

        // ✅ Format date columns as real Excel dates (fixes filter dropdown)
        this.formatDateColumns(worksheet, dateColumns, totalRecords);
        console.log("📅 Date columns formatted");

        // ✅ Add auto-filter (exclude blank and total rows)
        const filterRange = this.getAutoFilterRange(headers.length, allExcelData.length - 2);
        worksheet['!autofilter'] = { ref: filterRange };
        console.log("🔍 Auto-filter added:", filterRange);

        window.XLSX.utils.book_append_sheet(workbook, worksheet, 'Invoice Management');
        console.log("📄 Worksheet added");

        // ✅ Update progress - Downloading
        $variables.downloadProgress.status = "Downloading file...";
        $variables.downloadProgress.percentage = 95;
        await new Promise(resolve => setTimeout(resolve, 100));

        // ✅ Generate filename
        const now = new Date();
        const day = String(now.getDate()).padStart(2, '0');
        const month = now.toLocaleString('en-US', { month: 'short' });
        const year = now.getFullYear();
        const filename = `Invoice_Management_Export_${day}_${month}_${year}.xlsx`;

        console.log("📝 Filename:", filename);

        // ✅ Download
        console.log("💾 Downloading file...");
        window.XLSX.writeFile(workbook, filename);

        // ✅ Complete
        $variables.downloadProgress.status = "Export completed!";
        $variables.downloadProgress.percentage = 100;
        await new Promise(resolve => setTimeout(resolve, 100));

        console.log("✅ Excel export completed successfully!");

        $variables.isExporting = false;

        const loadingDialogClose2 = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'close',
        });

        await Actions.fireNotificationEvent(context, {
          summary: `Successfully exported ${totalRecords.toLocaleString()} records`,
          message: `File saved as: ${filename}`,
          displayMode: 'transient',
          type: 'confirmation',
        });

      } catch (error) {
        console.error("❌ Export error:", error);
        console.error("Error stack:", error.stack);

        $variables.isExporting = false;

        const loadingDialogClose3 = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'close',
        });

        await Actions.fireNotificationEvent(context, {
          summary: 'Export failed',
          message: error.message || 'An unexpected error occurred',
          displayMode: 'transient',
          type: 'error'
        });
      }
    }

    /**
     * Get column widths — S.No width + one entry per configured column.
     * Driven entirely by COLUMN_DEFINITIONS, so new columns get their
     * width automatically without editing this method.
     */
    getColumnWidths() {
      return [
        { wch: 8 },   // S.No
        ...COLUMN_DEFINITIONS.map(col => ({ wch: col.width }))
      ];
    }

    /**
     * Format amount columns with proper number formatting
     * @param {Object} worksheet
     * @param {number} totalRowCount - total rows including header, data, blank, total
     * @param {number[]} amountColumns - column indices to format
     * @param {number} dataRowCount - number of data records
     */
    formatAmountColumns(worksheet, totalRowCount, amountColumns, dataRowCount) {
      amountColumns.forEach(colIndex => {
        const colLetter = window.XLSX.utils.encode_col(colIndex);

        // Format data rows (row 2 onwards, row 1 is header)
        for (let rowIndex = 1; rowIndex <= dataRowCount; rowIndex++) {
          const cellAddress = `${colLetter}${rowIndex + 1}`;
          if (worksheet[cellAddress]) {
            worksheet[cellAddress].z = '#,##0.000';
          }
        }

        // Format total row (last row = totalRowCount)
        const totalCellAddress = `${colLetter}${totalRowCount}`;
        if (worksheet[totalCellAddress]) {
          worksheet[totalCellAddress].z = '#,##0.000';
        }
      });
    }

    /**
     * Format date columns as real Excel dates so column filter shows
     * proper Year -> Month -> Day tree instead of flat text values.
     * Cells already hold JS Date objects (see getDateValue) — this just
     * applies the display format on top of the underlying date serial.
     * @param {Object} worksheet
     * @param {number[]} dateColumnIndices - column indices to format
     * @param {number} dataRowCount - number of data records
     */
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

    /**
     * Get auto-filter range (exclude blank and total rows)
     */
    getAutoFilterRange(colCount, dataRowCount) {
      const endCol = window.XLSX.utils.encode_col(colCount - 1);
      return `A1:${endCol}${dataRowCount}`;
    }

    /**
     * Convert a raw date string into a JS Date object so SheetJS writes
     * a REAL Excel date (type 'd'), not text. This is what makes the
     * column filter show Year/Month/Day grouping instead of a flat list.
     * Returns '' (blank cell) if the value is missing/invalid.
     */
    getDateValue(dateString) {
      if (!dateString) return '';

      try {
        const date = new Date(dateString);
        if (isNaN(date.getTime())) return '';
        return date;
      } catch (e) {
        console.warn("Date parsing error:", e, "for value:", dateString);
        return '';
      }
    }

    /**
     * Parse amount to numeric value
     */
    parseAmount(amount) {
      if (!amount && amount !== 0) return 0;
      const numericAmount = typeof amount === 'string' ? parseFloat(amount) : amount;
      return isNaN(numericAmount) ? 0 : numericAmount;
    }
  }

  return onExportAC;
});
```

