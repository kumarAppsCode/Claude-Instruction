# R09 – Create, edit, history, download, deep link, payment sync, error details

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → Action Chains + dedicated listeners (`adminCreateBtnAction`, `editBtnAction`, `appHisBtnAction`, `downloadAction`, `syncAction`, `hyperlinkClick`, …) · **Technology:** VBCS / Fusion VBS (calls ORDS, Node.js report service, Fusion deep link)

## Chains
| Chain | Row params | Does | Per-app change |
|---|---|---|---|
| `onClickAdminCreate` | – | Encrypts `"0"` and navigates to the Add/Edit page with `pNavCode: 'CREATE'` | page name, params |
| `onClickEditBtn` | `key`, `current` | Encrypts the row id, navigates with `pNavCode: 'EDIT'` | id column, page, params |
| `navigateToApprovalHistory` | `current` | Encrypts the transaction id, `navigateToFlow(approvalhistory)` | request code / title |
| `onClickDownload` | `key`, `current` | `encryptAC(key)` → open loading → `NodeJs/postReport` (PDF as base64) → close → `$application.functions.downloadFile` | report name, parameters |
| `onClickAPInvoice` | `current` | Builds the Fusion deep link (`appType` LIVE vs other) and `openUrl` in a new tab | object type / key |
| `onClickPaymentSync` | `current` | Open loading → ORDS `postSyncPayment` → close → `searchAc` | endpoint, header |
| `HyperlinkClickChain` | `current` | Puts `error_message` into `clobMessage` and opens `#errorDialog` | column name |

## Rules
- Encrypt ids with `encryptAC`; never put raw ids in the URL or in page params.
- Any chain that opens `#loadingDialog` closes it in `finally` (MAIN §7.1).
- Base URLs are masked here (`<FUSION_BASE_URL_LIVE>` / `<FUSION_BASE_URL_DEV>`); keep them in a constant per environment.

## Known observations
- `onClickDownload` has an empty catch (dialog stays open on error) and closes the dialog before checking `response.ok`.
- `onClickAdminCreate` / `onClickEditBtn` contain `if (true)` leftovers and an empty catch.
- `onClickPaymentSync` is a good example: it closes the loading dialog in the error branch and in the catch.

## SAMPLE – `onClickAdminCreate` (Create button)
**Source file:** `10_Create_Button_Js_code_.js`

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

  class onClickAdminCreate extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      try {
        // if ($application.variables.isEmployee === true) {
        if (true) {
          let id =await Actions.callChain(context, {
            chain: 'application:encryptAC',
            params: {
              rawData: "0",
            },
          });

          const toMainPage = await Actions.navigateToPage(context, {
            page: 'main-page',
            params: {
              pNavId: id,
              pNavCode: 'CREATE',
              pCicType: 'ADMIN',
              pOpenBy: 'ADMIN_CREATE',
            },
          });
        } else {
          await Actions.fireNotificationEvent(context, {
            summary: 'Unable to create the request. Please contact the administrator.',
          });
        }
      } catch (error) {
      }
    }
  }

  return onClickAdminCreate;
});
```

## SAMPLE – `onClickEditBtn`
**Source file:** `13_Edit_Button.js`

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

  class onClickEditBtn extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     * @param {any} params.key
     * @param {number} params.index
     * @param {any} params.current
     */
    async run(context, { event, originalEvent, key, index, current }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      try {
        if (true) {
          let hdrId=await Actions.callChain(context, {
            chain: 'application:encryptAC',
            params: {
              rawData: current.row.invoice_header_id,
            },
          });

          const toMainPage = await Actions.navigateToPage(context, {
            page: 'main-page',
            params: {
              pNavCode: 'EDIT',
              pNavId: hdrId,
              pCicType: current.row.cic_type,
              pOpenBy: 'ADMIN_EDIT',
            },
          });
        }
      } catch (error) {
      }
    }
  }

  return onClickEditBtn;
});
```

## SAMPLE – `navigateToApprovalHistory`
**Source file:** `14_History_Navigation.js`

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

  class navigateToApprovalHistory extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     * @param {any} params.key
     * @param {number} params.index
     * @param {any} params.current
     */
    async run(context, { event, originalEvent, key, index, current }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      const transaction_id = current.row.invoice_header_id;

      let lv_transaction = await Actions.callChain(context, {
        chain: 'application:encryptAC',
        params: {
          rawData: transaction_id,
        },
      });

      const toApprovalhistory = await Actions.navigateToFlow(context, {
        flow: 'approvalhistory',
        target: 'parent',
        page: 'approvalhistory-start',
        params: {
          'lv_appr_request_code': 'CIC History',
          'lv_title': 'CIC History',
          'lv_transaction_id': lv_transaction,
        },
      });
    }
  }

  return navigateToApprovalHistory;
});
```

## SAMPLE – `onClickDownload` (PDF through Node.js report service)
**Source file:** `16_Download_Report.js`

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

  class onClickDownload extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     * @param {any} params.key
     * @param {number} params.index
     * @param {any} params.current
     */
    async run(context, { event, originalEvent, key, index, current }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      try {
        let headerId=await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: key,
          },
        });

        const loadingDialogOpen = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'open',
        });
// Payload 
        const pdfPayload = {
          "HEADER_ID": key,
          "REPORT_NAME": "CIC_REPORT",
          "REPORT_TYPE": "pdf",
          "REPORT_PARAMETERS": {
            "P_INVOICE_ID": key
          }
        };

        const response = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:NodeJs/postReport',
          body: pdfPayload,
          headers: {
            'x-session-id': headerId,
          },
        });
        const loadingDialogClose = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'close',
        });
        await $application.functions.downloadFile(response.body.DATA, current.row.cic_request_no, 'application/pdf');




      } catch (error) {
      }
    }
  }

  return onClickDownload;
});
```

## SAMPLE – `onClickAPInvoice` (Fusion deep link, URLs masked)
**Source file:** `17_link_to_integration.js`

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

  class onClickAPInvoice extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.key
     * @param {number} params.index
     * @param {any} params.current
     */
    async run(context, { event, key, index, current }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

        let baseUrl="";

      if (($application.constants.appType === 'LIVE')) {
        baseUrl="<FUSION_BASE_URL_LIVE>/";
      } else {
        baseUrl="<FUSION_BASE_URL_DEV>/";
      }

      let fullUrl=baseUrl+"fscmUI/faces/deeplink?objType=AP_VIEWINVOICE&action=VIEW&objKey=InvoiceId="+current.row.saas_transaction_id;

      await Actions.openUrl(context, {
        url: fullUrl,
        windowName: '_blank',
      });

      



    }
  }

  return onClickAPInvoice;
});
```

## SAMPLE – `onClickPaymentSync`
**Source file:** `21_Syn_Data_From_integration.js`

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

  class onClickPaymentSync extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     * @param {any} params.key
     * @param {number} params.index
     * @param {any} params.current
     */
    async run(context, { event, originalEvent, key, index, current }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      // await Actions.fireNotificationEvent(context, {
      //   summary: current.row.fpa_no,
      // });

      try {

        const loadingDialogOpen = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'open',
        });
        const response = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:ORDS/postSyncPayment',
          headers: {
            'P_VOUCHER_NUMBER': current.row.fpa_no,
          },
        });

        if (!response.ok) {
          await Actions.fireNotificationEvent(context, {
            summary: 'An error occurred during the payment synchronization process',
            type: 'error',
            displayMode: 'transient',
          });

          const loadingDialogClose = await Actions.callComponentMethod(context, {
            selector: '#loadingDialog',
            method: 'close',
          });
        
          return;
        } else {

          const loadingDialogClose2 = await Actions.callComponentMethod(context, {
            selector: '#loadingDialog',
            method: 'close',
          });
          await Actions.callChain(context, {
            chain: 'searchAc',
          });
        }
      } catch (error) {

        const loadingDialogClose3 = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'close',
        });
      }
    }
  }

  return onClickPaymentSync;
});
```

## SAMPLE – `HyperlinkClickChain` (scratch lines from the upload removed)
**Source file:** `integration_status_Error.js` (scratch lines before `define([` removed)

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

  class HyperlinkClickChain extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.key
     * @param {number} params.index
     * @param {any} params.current
     */
    async run(context, { event, key, index, current }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      $variables.clobMessage = current.row.error_message;

      const errorDialogOpen = await Actions.callComponentMethod(context, {
        selector: '#errorDialog',
        method: 'open',
      });
    }
  }

  return HyperlinkClickChain;
});
```


## TEMPLATE (recommended) – `onClickDownload`
```javascript
// onClickDownload - Start
async run(context, { event, originalEvent, key, index, current }) {
  const { $application, $variables } = context;
  try {
    const headerId = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: String(key) } });
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' });

    const pdfPayload = { HEADER_ID: key, REPORT_NAME: '<REPORT_NAME>', REPORT_TYPE: 'pdf', REPORT_PARAMETERS: { <PARAM>: key } };
    const response = await Actions.callRest(context, {
      endpoint: '<SERVICE>:NodeJs/postReport', body: pdfPayload, headers: { 'x-session-id': headerId } });

    if (!response.ok || !response.body || !response.body.DATA) {
      await Actions.fireNotificationEvent(context, { summary: 'Report could not be generated', type: 'error', displayMode: 'transient' });
      return;
    }
    await $application.functions.downloadFile(response.body.DATA, current.row.<FILE_NAME_COLUMN>, 'application/pdf');
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Download failed', message: (error && error.message) || '', type: 'error', displayMode: 'transient' });
  } finally {
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' });
  }
}
// onClickDownload - End
```
For the full PDF guideline see `VBCS_PDF_Generation_Guardrail.md` (existing project file).
