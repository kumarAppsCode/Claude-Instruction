# R10 – Dialog patterns: separate Open / Ok / Cancel chains (cancel, delete, pending-with, about)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → Action Chains + dedicated listeners + `oj-dialog` in the page HTML · **Technology:** VBCS / Fusion VBS (+ ORDS `process` call for delete / cancel)

## The rule (user rule, MAIN §7.2)
A dialog is driven by **three separate chains**. Nothing is combined into one chain.

| Dialog | Open chain (row / page button) | Ok / Yes chain | Cancel / No chain |
|---|---|---|---|
| Delete (`#deleteDialog`) | `onClickDelete` (TEMPLATE below – not in the upload; the delete icon is commented out in the sample HTML) | `deleteBtnOkAC` | `deleteBtnCancelAc` |
| Cancel (`#cancelDialog`) | `onClickCancel` | `onCancelBtnOk` | `onCancelBtnCancel` |
| Pending with (`#pendingDialog`) | `onPendingWithAc` | – (info) | `pendingWithClose` |
| About (`#aboutDialog`) | `onClickAboutOpen` | – (info) | `onAboutOk` |
| Error details (`#errorDialog`) | `HyperlinkClickChain` (R09) | – (info) | `detailCloseBtnAction` chain |

**Same in every application:** the Ok chain and Cancel chain for the same dialog. **Only changes:** ORDS endpoint name, payload variable names, row-key variable.

## Order of work inside every Ok chain
1. `try {` open `#loadingDialog`
2. Encrypt: id (`String(id)`), action code (`'DELETE'`), payload (`encryptAC`), fresh auth token (`authCodeAc`)
3. `callRest` to the module's `process` endpoint
4. Check `response.ok` and `P_ERR_CODE` (`'E'` = error)
5. Notify (success / error), refresh the list (`searchAc`)
6. `} catch {` notify the error `} finally {` close the dialog + `#loadingDialog` `}`

## Dialog HTML (SAMPLE – excerpts from `PageHtml.html`)
Delete + loading dialogs:
**Source file:** `3_PageHtml.html` (lines 449-470)

```html
<oj-dialog dialog-title="Delete" id="deleteDialog" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" resize-behavior="resizable" position.at.vertical="top" position.my.vertical="top"
  class="">
  <div slot="body">
    <h6 id="deletehid" style="font-size:medium; font-weight: bold;">Are you sure you want to delete?</h6>
  </div>
  <div slot="footer">
    <oj-button id="deleteBtnOk" chroming="solid" on-oj-action="[[$listeners.deleteBtnOkAction]]">Yes</oj-button>
    <oj-button id="deleteBtnCancel" chroming="solid" display="label" class=""
      on-oj-action="[[$listeners.deleteBtnCancelAction]]">No</oj-button>
  </div>
</oj-dialog>
<!-- Progression bar -->
<oj-dialog dialog-title="Please wait..." id="loadingDialog" class="wd200" cancel-behavior="icon"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body">
    <div style="text-align: center;">
      <oj-progress-bar value="-1" style="margin-top: 20px;"></oj-progress-bar>
      <p style="margin-top: 10px;">Loading...</p>
    </div>
  </div>
</oj-dialog>
```

Cancel dialog (Ok is disabled until the comment `cancelCmd` is entered):
**Source file:** `3_PageHtml.html` (lines 554-570)

```html
<oj-dialog dialog-title="Cancel" id="cancelDialog" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" resize-behavior="resizable" position.at.vertical="top" position.my.vertical="top"
  class="">
  <div slot="body">
    <h6 id="deletehid" style="font-size:medium; font-weight: bold;">Are you sure you want to cancel?</h6>
  <oj-c-input-text label-hint="Comments" placeholder="Please give comment" required="true"
    value="{{ $variables.cancelCmd }}"></oj-c-input-text>
    
  </div>
  <div slot="footer">
    <oj-button id="cancelBtnOk" chroming="solid" on-oj-action="[[$listeners.cancelBtnOkAction]]"
      disabled="[[ !$variables.cancelCmd ]]">Ok</oj-button>
    <oj-button id="cancelBtnCancel" chroming="solid" display="label"
      on-oj-action="[[$listeners.cancelBtnCancelAction]]">Cancel</oj-button>
  </div>
</oj-dialog>
<!--  -->
```


## Known observations
- **Delete Ok (`deleteBtnOkAC`)**: empty `catch` → `#loadingDialog` and `#deleteDialog` stay open if an error is thrown; `if (true)` leftover; builds the auth code with `encryptAC` on `$application.constants.authCode` (works – same result as `authCodeAc`; use `authCodeAc` for consistency); only checks `P_ERR_CODE === 'E'` (a transport error with no body would throw).
- **Cancel Ok (`onCancelBtnOk`)**: the PEN branch where `opaResponse.ok` is true closes the dialogs, but the `getApprovalActionDtl` count ≠ 1 branch and the non-PEN success branch each repeat the close calls; the catch closes only `#loadingDialog` (leaves `#cancelDialog` open). A single `finally` removes the duplication.
- **`onPendingWithAc`**: no `try / catch`; calls `$application.functions.encryptJs` directly instead of `encryptAC`; reads `response.body.items[0]` without a null check.
- Dialog id `deletehid` is used for the heading in both the delete and cancel dialogs (duplicate id).
- `onClickCancel` / `onClickAboutOpen` / `onPendingWithAc` are the Open chains for their dialogs; `onClickCancel` stores `rowKey` and `rowKeyStatus`.

## SAMPLE – Cancel: Open (`onClickCancel`)
**Source file:** `15_Cancel_Button.js`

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

  class onClickCancel extends ActionChain {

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
        $variables.rowKey = key;
        $variables.rowKeyStatus = current.row.status_code;

        const cancelDialogOpen = await Actions.callComponentMethod(context, {
          selector: '#cancelDialog',
          method: 'open',
        });

      } catch (error) {
      }

    }
  }

  return onClickCancel;
});
```

## SAMPLE – Cancel: Ok (`onCancelBtnOk`)
**Source file:** `15a_Cancel_Button.-_dialog_ok.js`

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

  class onCancelBtnOk extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      try {
        const loadingDialogOpen = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'open',
        });

        let invHdrId = await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: $variables.rowKey,
          },
        });

        let loginUser = await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: $application.user.fullName,
          },
        });

        const response = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:ORDS/postCicCancel',
          headers: {
            'x-session-id': invHdrId,
            'x-session-user': loginUser,
            'p_cmd': $variables.cancelCmd,
          },
        });

        if (response.body.p_err_code === 'S') {
          if ($variables.rowKeyStatus === 'PEN') {

            let newRowId= await Actions.callChain(context, {
              chain: 'application:encryptAC',
              params: {
                rawData: $variables.rowKey,
              },
            });

            const response1 = await Actions.callRest(context, {
              endpoint: 'site_CICSupplierInvoice:ORDS/getApprovalActionDtl',
              headers: {
                'p_transaction_id': newRowId,
              },
            });

            if (response1.body.count === 1) {
              $flow.variables.updateActionObj.p_instance_number = response1.body.items[0].approval_instance_num;
              let encryp_inst = await Actions.callChain(context, {
                chain: 'application:encryptAC',
                params: {
                  rawData: $flow.variables.updateActionObj.p_instance_number,
                },
              });
              const opaResponse = await Actions.callRest(context, {
                endpoint: 'site_CICSupplierInvoice:ORDS/postApprovalOpaStop',
                headers: {
                  'P_INSTANCE_ID': encryp_inst,
                  'P_REASON': 'User Cancel',
                },
              });
              if (opaResponse.ok === true) {
                await Actions.fireNotificationEvent(context, {
                  summary: 'Request Cancel Successfully.',
                  type: 'info',
                  displayMode: 'transient',
                });


                await Actions.callComponentMethod(context, {
                  selector: '#cancelDialog',
                  method: 'close',
                });

                const loadingDialogClose2 = await Actions.callComponentMethod(context, {
                  selector: '#loadingDialog',
                  method: 'close',
                });

                await Actions.callChain(context, {
                  chain: 'onClickRefreshAc',
                });
              } else {

                const loadingDialogClose3 = await Actions.callComponentMethod(context, {
                  selector: '#loadingDialog',
                  method: 'close',
                });


                await Actions.callChain(context, {
                  chain: 'onClickRefreshAc',
                });

                const cancelDialogClose = await Actions.callComponentMethod(context, {
                  selector: '#cancelDialog',
                  method: 'close',
                });
                await Actions.fireNotificationEvent(context, {
                  summary: opaResponse.body.P_ERROR_MESSAGE,
                });
              }
            } else {

              await Actions.fireNotificationEvent(context, {
                summary: 'Error in Cancel Process. Please Contact Administrator',
              });

              const cancelDialogClose3 = await Actions.callComponentMethod(context, {
                selector: '#cancelDialog',
                method: 'close',
              });

              await Actions.callChain(context, {
                chain: 'onClickRefreshAc',
              });
               const loadingDialogClose6 = await Actions.callComponentMethod(context, {
                 selector: '#loadingDialog',
                 method: 'close',
               });
            }
          } else {

            await Actions.fireNotificationEvent(context, {
              summary: 'Request Cancel Successfully.',
              type: 'info',
              displayMode: 'transient',
            });

            const loadingDialogClose = await Actions.callComponentMethod(context, {
              selector: '#loadingDialog',
              method: 'close',
            });

            const cancelDialogClose2 = await Actions.callComponentMethod(context, {
              selector: '#cancelDialog',
              method: 'close',
            });

            await Actions.callChain(context, {
              chain: 'onClickRefreshAc',
            });
          }

        } else {


          await Actions.fireNotificationEvent(context, {
            summary: 'Error in Cancel Request',
            type: 'error',
            displayMode: 'persist',
          });

          const loadingDialogClose4 = await Actions.callComponentMethod(context, {
            selector: '#loadingDialog',
            method: 'close',
          });

          const cancelDialogClose4 = await Actions.callComponentMethod(context, {
            selector: '#cancelDialog',
            method: 'close',
          });
        }



      } catch (error) {

        const loadingDialogClose5 = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'close',
        });
      }

    }
  }

  return onCancelBtnOk;
});
```

## SAMPLE – Cancel: Cancel (`onCancelBtnCancel`)
**Source file:** `15b_Cancel_Button.-_dialog_cancel.js`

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

  class onCancelBtnCancel extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      const cancelDialogClose = await Actions.callComponentMethod(context, {
        selector: '#cancelDialog',
        method: 'close',
      });
    }
  }

  return onCancelBtnCancel;
});
```

## SAMPLE – Delete: Ok (`deleteBtnOkAC`)
**Source file:** `22a_Delete_Button_Ok.js`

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

  class deleteBtnOkAC extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      try {

        const loadingDialogOpen = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'open',
        });

 let pid= await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: $variables.currentRowId,
          },
        });

let actionCode=await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: "DELETE",
          },
        });
let authCode=await Actions.callChain(context, {
           chain: 'application:encryptAC',
           params: {
             rawData: $application.constants.authCode,
           },
         });

        $variables.postSearchVar.last_updated_by = $application.user.fullName;

        let encryptPayloadAC=await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: $variables.postSearchVar,
          },
        });
        $variables.searchObjEnc.payload=encryptPayloadAC;
        const response = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:ORDS/postCICProcess',
          headers: {
            'x-authority-code': authCode,
            'x-session-code': actionCode,
            'x-session-id': pid,
          },
          body: $variables.searchObjEnc,
        });

        if (response.body.P_ERR_CODE === 'E') {
          if (true) {
            // Error in delete process. Please contact administrator.
            await Actions.fireNotificationEvent(context, {
              summary: response.body.P_ERR_MSG,
            });


            const deleteDialogClose = await Actions.callComponentMethod(context, {
              selector: '#deleteDialog',
              method: 'close',
            });

            const loadingDialogClose = await Actions.callComponentMethod(context, {
              selector: '#loadingDialog',
              method: 'close',
            });
          }
        
          return;
        } else {

          const deleteDialogClose2 = await Actions.callComponentMethod(context, {
            selector: '#deleteDialog',
            method: 'close',
          });

          const loadingDialogClose2 = await Actions.callComponentMethod(context, {
            selector: '#loadingDialog',
            method: 'close',
          });

          await Actions.callChain(context, {
            chain: 'searchAc',
          });
           await Actions.fireNotificationEvent(context, {
             summary: response.body.P_ERR_MSG,
             type: 'confirmation',
             displayMode: 'transient',
           });
        }
      } catch (error) {
      }
    }
  }

  return deleteBtnOkAC;
});
```

## SAMPLE – Delete: Cancel (`deleteBtnCancelAc`)
**Source file:** `22b_Delete_Button_Cancel.js`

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

  class deleteBtnCancelAc extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      const deleteDialogClose = await Actions.callComponentMethod(context, {
        selector: '#deleteDialog',
        method: 'close',
      });
    }
  }

  return deleteBtnCancelAc;
});
```

## SAMPLE – Pending with: Open (`onPendingWithAc`)
**Source file:** `18_pending_with_.js`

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

  class onPendingWithAc extends ActionChain {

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

      // Get the pending_with string from the current row
      //const pendingWithString = current.row.pending_with;

      // Get the pending_with string from the current row
      const pendingWithString = current.row.invoice_header_id;

      const encryptedValue = await $application.functions.encryptJs(
        pendingWithString,
        $application.constants.secretKey,
        $application.constants.time,
        $application.constants.unit
      );

      const response = await Actions.callRest(context, {
        endpoint: 'site_CICSupplierInvoice:ORDS/getCicHeader',
        uriParams: {
          p_header_id: encryptedValue,
        },
      });
      //console.log("Invoice:", pendingWithString);
      
      // // Check if pendingWithString exists
      // if (!pendingWithString || pendingWithString.trim() === '') {
      //   $variables.clobMessage = null;
      // } else {
      //   // Split by comma, trim whitespace, and join with newline
      //   const approversArray = pendingWithString.split(',').map(approver => approver.trim());
      //   $variables.clobMessage = approversArray.join('\n');
      // }

      $variables.clobMessage = response.body.items[0].pending_with;

      // Open the dialog
      const pendingDialogOpen = await Actions.callComponentMethod(context, {
        selector: '#pendingDialog',
        method: 'open',
      });
    }
  }

  return onPendingWithAc;
});
```

## SAMPLE – Pending with: Close (`pendingWithClose`)
**Source file:** `18a_pending_with__Close.js`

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

  class pendingWithClose extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      $variables.clobMessage = null;

      const pendingDialogClose = await Actions.callComponentMethod(context, {
        selector: '#pendingDialog',
        method: 'close',
      });
    }
  }

  return pendingWithClose;
});
```

## SAMPLE – About: Open (`onClickAboutOpen`)
**Source file:** `19_about_Button_in_table.js`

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

  class onClickAboutOpen extends ActionChain {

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

      $variables.about.created_by = current.row.created_by_new || current.row.created_by;
      $variables.about.created_date = current.row.created_date;
      $variables.about.last_updated_by = current.row.last_updated_by;
      $variables.about.last_updated_date = current.row.last_updated_date;
      $variables.about.last_updated_login = current.row.last_updated_login;

      const aboutDialogOpen = await Actions.callComponentMethod(context, {
        selector: '#aboutDialog',
        method: 'open',
      });
    }
  }

  return onClickAboutOpen;
});
```

## SAMPLE – About: Close (`onAboutOk`)
**Source file:** `19a_about_Button_Closejs.js`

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

  class onAboutOk extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      const aboutDialogClose = await Actions.callComponentMethod(context, {
        selector: '#aboutDialog',
        method: 'close',
      });
    }
  }

  return onAboutOk;
});
```


---
# TEMPLATES (recommended – replace the baseline only after your approval)

## TEMPLATE 1 – Delete: Open chain (`onClickDelete`)
Configured on the row delete icon's listener. Row-level chain, params `key`, `current`.
```javascript
// onClickDelete - Start
async run(context, { event, originalEvent, key, index, current }) {
  const { $variables } = context;
  try {
    $variables.currentRowId = key;          // or current.row.<PK_COLUMN>
    await Actions.callComponentMethod(context, { selector: '#deleteDialog', method: 'open' });
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Unable to open the delete dialog', type: 'error', displayMode: 'transient' });
  }
}
// onClickDelete - End
```

## TEMPLATE 2 – Delete: Ok chain (`deleteBtnOkAC`) – only `<ENDPOINT>` and the payload variable change per application
```javascript
// deleteBtnOkAC - Start
async run(context, { event, originalEvent }) {
  const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;
  try {
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' });

    const pid        = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: String($variables.currentRowId) } });
    const actionCode = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: 'DELETE' } });
    const authCode   = await Actions.callChain(context, { chain: 'application:authCodeAc' });     // fresh token

    $variables.postSearchVar.last_updated_by = $application.user.fullName;
    $variables.searchObjEnc.payload = await Actions.callChain(context, {
      chain: 'application:encryptAC', params: { rawData: $variables.postSearchVar } });

    const response = await Actions.callRest(context, {
      endpoint: '<SERVICE>:ORDS/<postXxxProcess>',                          // <- the only line that changes
      headers: {
        'x-authority-code': authCode,
        'x-session-code': actionCode,
        'x-session-id': pid,
        // 'x-entity-type': <encrypted 'HDR' | 'DTL'>   // add when the ORDS module defines it (R15)
      },
      body: $variables.searchObjEnc,
    });

    if (!response.ok || (response.body && response.body.P_ERR_CODE === 'E')) {
      await Actions.fireNotificationEvent(context, {
        summary: (response.body && response.body.P_ERR_MSG) || 'Delete failed. Please contact the administrator.',
        type: 'error', displayMode: 'transient' });
      return;                                                               // finally still closes the dialogs
    }

    await Actions.fireNotificationEvent(context, {
      summary: response.body.P_ERR_MSG, type: 'confirmation', displayMode: 'transient' });
    await Actions.callChain(context, { chain: 'searchAc' });
  } catch (error) {
    await Actions.fireNotificationEvent(context, {
      summary: 'Delete failed', message: (error && error.message) || '', type: 'error', displayMode: 'transient' });
  } finally {
    await Actions.callComponentMethod(context, { selector: '#deleteDialog', method: 'close' });
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' });
  }
}
// deleteBtnOkAC - End
```
Note: here the dialogs close after `searchAc` finishes (in the sample they close before). Put `searchAc` after the `finally` if you prefer the earlier close.

## TEMPLATE 3 – Delete: Cancel chain (`deleteBtnCancelAc`) – identical in every application
```javascript
// deleteBtnCancelAc - Start
async run(context, { event, originalEvent }) {
  try {
    await Actions.callComponentMethod(context, { selector: '#deleteDialog', method: 'close' });
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Unable to close the dialog', type: 'error', displayMode: 'transient' });
  }
}
// deleteBtnCancelAc - End
```
Use the same shape for every other dialog by swapping the selector (`#cancelDialog`, `#aboutDialog`, `#pendingDialog`, `#errorDialog`).

## TEMPLATE 4 – Cancel: Ok chain skeleton (single exit, no duplicated close calls)
```javascript
// onCancelBtnOk - Start
async run(context, { event, originalEvent }) {
  const { $application, $flow, $variables } = context;
  let refresh = false;
  try {
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' });

    const hdrId     = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: String($variables.rowKey) } });
    const loginUser = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: $application.user.fullName } });

    const response = await Actions.callRest(context, {
      endpoint: '<SERVICE>:ORDS/<postXxxCancel>',
      headers: { 'x-session-id': hdrId, 'x-session-user': loginUser, 'p_cmd': $variables.cancelCmd },
    });

    if (!response.ok || response.body.p_err_code !== 'S') {
      await Actions.fireNotificationEvent(context, { summary: 'Error in cancel request', type: 'error', displayMode: 'persist' });
      return;
    }

    // ---- application-specific: stop the running approval process when the request is pending (status PEN)
    if ($variables.rowKeyStatus === 'PEN') {
      const rowId = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: String($variables.rowKey) } });
      const dtl = await Actions.callRest(context, { endpoint: '<SERVICE>:ORDS/getApprovalActionDtl', headers: { 'p_transaction_id': rowId } });
      if (!dtl.ok || dtl.body.count !== 1) {
        await Actions.fireNotificationEvent(context, { summary: 'Error in cancel process. Please contact the administrator.', type: 'error', displayMode: 'transient' });
        refresh = true;
        return;
      }
      const instance = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: String(dtl.body.items[0].approval_instance_num) } });
      const stop = await Actions.callRest(context, {
        endpoint: '<SERVICE>:ORDS/postApprovalOpaStop', headers: { 'P_INSTANCE_ID': instance, 'P_REASON': 'User Cancel' } });
      if (!stop.ok) {
        await Actions.fireNotificationEvent(context, { summary: stop.body.P_ERROR_MESSAGE, type: 'error', displayMode: 'transient' });
        refresh = true;
        return;
      }
    }
    // ---- end application-specific block

    await Actions.fireNotificationEvent(context, { summary: 'Request cancelled successfully.', type: 'info', displayMode: 'transient' });
    refresh = true;
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Cancel failed', message: (error && error.message) || '', type: 'error', displayMode: 'transient' });
  } finally {
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' });
    await Actions.callComponentMethod(context, { selector: '#cancelDialog', method: 'close' });
    if (refresh) { await Actions.callChain(context, { chain: 'onClickRefreshAc' }); }
  }
}
// onCancelBtnOk - End
```
(`onClickRefreshAc` opens and closes its own loading dialog – R08. In the sample the cancel call sends the comment in header `p_cmd` as plain text: sanitize it, MAIN §4.5.)
