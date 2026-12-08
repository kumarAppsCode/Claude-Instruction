# R12 – OPTIONAL: styled Excel export with ExcelJS (different application – needs your decision)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → Action Chain · **Technology:** VBCS + ExcelJS 4.4.0 loaded from unpkg · **Status:** OPTIONAL – not part of the baseline

## Why this is separate
MAIN §4.2 says no new external libraries; this chain loads ExcelJS from `unpkg.com` at run time. It also reads `$application.constants.privateKey`, `encryptTime`, `encryptUnit`, which **do not exist** in the baseline application JSON (R02, which uses `secretKey`, `time`, `unit`), and calls the endpoint as `ORDS/postTankerTransactionSearch` (no service-connection prefix), so it belongs to a different application.

## If you approve it
- Treat it as the "styled export" pattern: fills, borders, number formats, UTC dates.
- Replace `privateKey / encryptTime / encryptUnit` with `encryptAC` + `authCodeAc` (R03) so it follows the baseline security.
- Keep R11 as the default export.

## Code (SAMPLE, as uploaded)
**Source file:** `attachment.txt`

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
   * Module-level helper (NOT a class method, so the VBCS designer shows no red errors).
   * Convert a period string like "Jan-26" into a real Date (1st of that month, UTC)
   * so Excel pivot tables sort it chronologically. Works for any future month/year.
   * Falls back to the original text if the value is not in Mon-YY format.
   * @param {string} periodStr - e.g. "Jan-26"
   * @returns {Date|string}
   */
  function parsePeriod(periodStr) {
    if (!periodStr) return '';

    const months = { jan: 0, feb: 1, mar: 2, apr: 3, may: 4, jun: 5,
      jul: 6, aug: 7, sep: 8, oct: 9, nov: 10, dec: 11 };

    const match = /^\s*([A-Za-z]{3})-(\d{2})\s*$/.exec(periodStr);
    if (!match) return periodStr;

    const monthIdx = months[match[1].toLowerCase()];
    if (monthIdx === undefined) return periodStr;

    // UTC avoids timezone shifts (ExcelJS writes dates as UTC serials)
    return new Date(Date.UTC(2000 + parseInt(match[2], 10), monthIdx, 1));
  }

  class exportExcelAC extends ActionChain {

    /**
     * Export all tanker transaction records to Excel with professional styling
     * Uses dynamic script loading for ExcelJS CDN
     * @param {Object} context
     */
    async run(context) {
      const { $page, $flow, $application, $constants, $variables } = context;

      try {
        const inProgressPopupOpen = await Actions.callComponentMethod(context, {
          selector: '#InProgressPopup',
          method: 'open',
        });

        // await Actions.fireNotificationEvent(context, {
        //   summary: 'Preparing Excel export...',
        //   displayMode: 'transient',
        //   type: 'info'
        // });

        const exportSearchObj = {
          ...$variables.searchObj,
          in_limit: '999999',
          in_offset: '0'
        };

        const encryptJs2 = await $application.functions.encryptJs(
          exportSearchObj,
          $application.constants.privateKey,
          $application.constants.encryptTime,
          $application.constants.encryptUnit
        );

        const encrySearchObj = { payload: encryptJs2 };

        const response = await Actions.callRest(context, {
          endpoint: 'ORDS/postTankerTransactionSearch',
          body: encrySearchObj,
        });

        if (!response.body.P_OUTPUT || response.body.P_OUTPUT.length === 0) {
          await Actions.fireNotificationEvent(context, {
            summary: 'No records to export',
            displayMode: 'transient',
            type: 'warning'
          });
          return;
        }

        const allRecords = response.body.P_OUTPUT;

        const ExcelJS = await this.loadExcelJS();

        if (!ExcelJS) {
          throw new Error('Failed to load ExcelJS library from CDN');
        }

        const workbook = new ExcelJS.Workbook();

        workbook.creator = 'VBCS Application';
        workbook.created = new Date();
        workbook.modified = new Date();

        const worksheet = workbook.addWorksheet('Tanker Transactions', {
          pageSetup: {
            paperSize: 9,
            orientation: 'landscape',
            fitToPage: true,
            fitToWidth: 1,
            fitToHeight: 0
          }
        });

        worksheet.columns = [
          { header: 'Transaction Number', key: 'tanker_number', width: 20 },
          { header: 'Creation Date', key: 'request_date', width: 15 },
          { header: 'Governorate', key: 'governorate', width: 15 },
          { header: 'Willayat', key: 'wilayat', width: 15 },
          { header: 'Period', key: 'period_hdr', width: 12 },
          { header: 'Status', key: 'status_name', width: 15 },
          { header: 'Supplier Reference', key: 'supplier_reference_number', width: 20 },
          { header: 'Contractor Name', key: 'contractor_name', width: 20 },
          { header: 'Contractor Name Arabic', key: 'contractor_name_ar', width: 25 },
          { header: 'Bank Name', key: 'bank_name', width: 18 },
          { header: 'Branch Name', key: 'branch_name', width: 18 },
          { header: 'Account Number', key: 'account_number', width: 18 },
          { header: 'Contract Expiry Date', key: 'contract_expiry_date', width: 18 },
          { header: 'Contract Amount', key: 'contract_amount', width: 16 },
          { header: 'Remaining Contract Amount', key: 'remaining_contract_amount', width: 22 },
          { header: 'Deduction', key: 'deduction', width: 14 },
          { header: 'Penalty', key: 'penalty_amount', width: 14 },
          { header: 'VAT Amount', key: 'vat_amount', width: 14 },
          { header: 'Last Month Paid', key: 'last_paid_amount', width: 14 },
          { header: 'Pay Now Without Tax', key: 'line_amount', width: 14 },
          { header: 'Pay Now With Tax', key: 'total_line_amount', width: 14 },
          { header: 'Voucher Number', key: 'ap_voucher_number', width: 18 },
          { header: 'AP Invoice Number', key: 'ap_invoice_number', width: 22 },
          { header: 'Payment Number', key: 'payment_number', width: 18 },
          { header: 'Paid Date', key: 'paid_date', width: 15 },
          { header: 'Payment Status', key: 'payment_status', width: 18 },
          { header: 'Comments', key: 'comments', width: 14 },
          { header: 'Pending With', key: 'pending_with', width: 18 },
          { header: 'Last Updated By', key: 'last_updated_by', width: 20 },
          { header: 'Last Update Login', key: 'last_updated_login', width: 20 },
          { header: 'Last Updated Date', key: 'last_updated_date', width: 20 },
          { header: 'Created Date', key: 'created_date', width: 20 },
          { header: 'Created By', key: 'created_by', width: 20 }
        ];

        const headerRow = worksheet.getRow(1);

        headerRow.font = {
          name: 'Calibri',
          size: 12,
          bold: true,
          color: { argb: 'FFFFFFFF' }
        };

        headerRow.fill = {
          type: 'pattern',
          pattern: 'solid',
          fgColor: { argb: 'FF084C4C' }
        };

        headerRow.alignment = {
          vertical: 'middle',
          horizontal: 'center',
          wrapText: false
        };

        headerRow.border = {
          top: { style: 'thin', color: { argb: 'FF000000' } },
          left: { style: 'thin', color: { argb: 'FF000000' } },
          bottom: { style: 'thin', color: { argb: 'FF000000' } },
          right: { style: 'thin', color: { argb: 'FF000000' } }
        };

        headerRow.height = 25;

        allRecords.forEach((record, index) => {
          const rowIndex = index + 2;

          const row = worksheet.addRow({
            tanker_number: record.tanker_number || '',
            request_date: this.formatDate(record.request_date),
            governorate: record.governorate || '',
            wilayat: record.wilayat || '',
            // Period is written as a real Excel date (1st of month) so pivot tables sort chronologically
            period_hdr: parsePeriod(record.period_hdr),
            status_name: record.status_name || '',
            supplier_reference_number: record.supplier_reference_number || '',
            contractor_name: record.contractor_name || '',
            contractor_name_ar: record.contractor_name_ar || '',
            bank_name: record.bank_name || '',
            branch_name: record.branch_name || '',
            account_number: record.account_number ? `${record.account_number}` : '',
            contract_expiry_date: this.formatDate(record.contract_expiry_date),
            contract_amount: record.contract_amount || 0,
            remaining_contract_amount: record.remaining_contract_amount || 0,
            deduction: record.deduction || 0,
            penalty_amount: record.penalty_amount || 0,
            vat_amount: record.vat_amount || 0,
            last_paid_amount: record.last_paid_amount || 0,
            line_amount: record.line_amount || 0,
            total_line_amount: record.total_line_amount || 0,
            ap_voucher_number: record.ap_voucher_number || '',
            ap_invoice_number: record.ap_invoice_number || '',
            payment_number: record.payment_number || '',
            paid_date: this.formatDate(record.paid_date),
            payment_status: record.payment_status || '',
            comments: record.comments || '',
            pending_with: record.pending_with || '',
            last_updated_by: record.last_updated_by || '',
            last_updated_login: record.last_updated_login || '',
            last_updated_date: this.formatDate(record.last_updated_date),
            created_by: record.created_by || '',
            created_date: this.formatDate(record.created_date),
          });

          const isEvenRow = (index % 2 === 0);

          row.fill = {
            type: 'pattern',
            pattern: 'solid',
            fgColor: { argb: isEvenRow ? 'FFF2F2F2' : 'FFFFFFFF' }
          };

          row.font = { name: 'Calibri', size: 11 };
          row.alignment = { vertical: 'middle', horizontal: 'left' };

          row.getCell(7).alignment = { vertical: 'middle', horizontal: 'center' };

          // Period column (5): display as Mon-YY (e.g. Jan-26) while holding a real date value
          const periodCell = row.getCell(5);
          if (periodCell.value instanceof Date) {
            periodCell.numFmt = 'mmm-yy';
          }

          [14, 15, 16, 17, 18, 19, 20, 21].forEach(colNum => {
            const cell = row.getCell(colNum);
            cell.alignment = { vertical: 'middle', horizontal: 'right' };
            if (cell.value !== null && cell.value !== undefined) {
              cell.numFmt = '#,##0.000';
            }
          });

          [2, 13, 25].forEach(colNum => {
            row.getCell(colNum).alignment = { vertical: 'middle', horizontal: 'center' };
          });

          row.eachCell({ includeEmpty: true }, (cell) => {
            cell.border = {
              top: { style: 'thin', color: { argb: 'FFD3D3D3' } },
              left: { style: 'thin', color: { argb: 'FFD3D3D3' } },
              bottom: { style: 'thin', color: { argb: 'FFD3D3D3' } },
              right: { style: 'thin', color: { argb: 'FFD3D3D3' } }
            };
          });
        });

        const totalRowIndex = allRecords.length + 2;
        const totalRow = worksheet.addRow({});

        totalRow.getCell(1).value = 'TOTAL';
        totalRow.getCell(1).font = { name: 'Calibri', size: 12, bold: true };
        totalRow.getCell(1).alignment = { vertical: 'middle', horizontal: 'center' };

        const startRow = 2;
        const endRow = totalRowIndex - 1;
        const lineAmountCell = totalRow.getCell(20);

        lineAmountCell.value = { formula: `SUM(T${startRow}:T${endRow})` };
        lineAmountCell.numFmt = '#,##0.000';
        lineAmountCell.font = { name: 'Calibri', size: 11, bold: true };
        lineAmountCell.alignment = { vertical: 'middle', horizontal: 'right' };

        totalRow.fill = {
          type: 'pattern',
          pattern: 'solid',
          fgColor: { argb: 'FFFFD700' }
        };

        totalRow.height = 25;

        worksheet.autoFilter = { from: 'A1', to: 'AG1' };
        worksheet.views = [{ state: 'frozen', xSplit: 0, ySplit: 1 }];

        const now = new Date();
        const day = String(now.getDate()).padStart(2, '0');
        const month = now.toLocaleString('en-US', { month: 'short' });
        const year = now.getFullYear();
        const formattedDate = `${day}_${month}_${year}`;
        const filename = `Tanker_Transactions_${formattedDate}.xlsx`;

        const buffer = await workbook.xlsx.writeBuffer();
        const blob = new Blob([buffer], {
          type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
        });

        const url = window.URL.createObjectURL(blob);
        const link = document.createElement('a');
        link.href = url;
        link.download = filename;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        window.URL.revokeObjectURL(url);

        const inProgressPopupClose = await Actions.callComponentMethod(context, {
          selector: '#InProgressPopup',
          method: 'close',
        });

        await Actions.fireNotificationEvent(context, {
          summary: `Successfully exported ${allRecords.length} records`,
          displayMode: 'transient',
          type: 'confirmation',
        });

      } catch (error) {
        await Actions.fireNotificationEvent(context, {
          summary: 'Export failed: ' + error.message,
          displayMode: 'transient',
          type: 'error'
        });
      }
    }

    /**
     * Dynamically load ExcelJS library from CDN
     * @returns {Promise} ExcelJS module
     */
    async loadExcelJS() {
      return new Promise((resolve, reject) => {
        if (window.ExcelJS) {
          resolve(window.ExcelJS);
          return;
        }

        const originalDefine = window.define;
        const originalRequire = window.require;
        const originalDefineAmd = window.define ? window.define.amd : undefined;

        try {
          delete window.define;
          delete window.require;
        } catch (e) {
          window.define = undefined;
          window.require = undefined;
        }

        const script = document.createElement('script');
        script.src = 'https://unpkg.com/exceljs@4.4.0/dist/exceljs.min.js';
        script.type = 'text/javascript';

        script.onload = () => {
          window.define = originalDefine;
          window.require = originalRequire;
          if (originalDefine && originalDefineAmd) {
            window.define.amd = originalDefineAmd;
          }

          let attempts = 0;
          const maxAttempts = 10;

          const checkExcelJS = () => {
            attempts++;

            if (window.ExcelJS) {
              resolve(window.ExcelJS);
            } else if (attempts < maxAttempts) {
              setTimeout(checkExcelJS, 100 * attempts);
            } else {
              reject(new Error('ExcelJS loaded but not available in window object after multiple attempts'));
            }
          };

          setTimeout(checkExcelJS, 200);
        };

        script.onerror = (error) => {
          window.define = originalDefine;
          window.require = originalRequire;
          if (originalDefine && originalDefineAmd) {
            window.define.amd = originalDefineAmd;
          }

          reject(new Error('Failed to load ExcelJS from CDN. Check network connection.'));
        };

        document.head.appendChild(script);
      });
    }

    /**
     * Format date for Excel display
     * @param {string} dateString - ISO date string
     * @returns {string} Formatted date (DD-MMM-YYYY)
     */
    formatDate(dateString) {
      if (!dateString) return '';

      try {
        const date = new Date(dateString);
        const day = String(date.getDate()).padStart(2, '0');
        const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
          'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
        const month = months[date.getMonth()];
        const year = date.getFullYear();

        return `${day}-${month}-${year}`;
      } catch (e) {
        return dateString;
      }
    }
  }

  return exportExcelAC;
});
```

