# R08 – Page load, search, pagination, reset, refresh

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → JavaScript (`Search.Js`) and Page → Action Chains · **Technology:** VBCS / Fusion VBS → ORDS `search` template (R14 / R15)

## Flow
1. `vbAfterNavigate` (page) → `PageLoad` chain: `loadSmartSearch`, `updateSmartSearchPlaceHolder`, then `searchAc`.
2. `searchAc`: `encryptAC(searchObj)` → `searchObjEnc.payload` → `authCodeAc` → `callRest` (header `x-authority-code`, body `searchObjEnc`).
3. Response: `OUT_COUNT`, `OUT_TOTAL_COUNT`, `OUT_HAS_NEXT`, `P_OUTPUT`. Set `adpSearch.data`, `vHasMoreRecords`, `paginationDisplay`.
4. Next / Prev change `in_offset` (+ / − `in_limit`) and call `searchAc`.
5. Reset: clear chips → reset `searchObj` → `searchAc`. Refresh: open `#loadingDialog` → `searchAc` → close.

## Per-application change
Endpoint name (`postCICSearch` in the sample), `searchObj` fields, page names. Everything else is identical.

## Known observations (listed in MAIN §12, items 10–11, 17)
- `searchAc`: `fireDataProviderEvent` on ADP2 is unnecessary; empty `catch`; `searchPopup = false` is skipped on the early return.
- Prev writes a number to `in_offset` but the HTML tests `in_offset === '0'` (string) → Prev never disables.
- `paginationDisplay` typed string but Next / Prev write a number (searchAc later overwrites it with text).
- `onClickRefreshAc` has an empty catch → `#loadingDialog` stays open on error.
- `Search.Js.pastDate()` comment says 2 months, code subtracts 6.

## SAMPLE – `Search.Js` (page JS module)
**Source file:** `1_Search.Js`

```javascript
define([], () => {
  'use strict';
  class PageModule {
  
    todayDate() {
      const now = new Date();
      const isoDate = now.toISOString();
      const dateOnly = isoDate.split('T')[0];
      return dateOnly;  // ✅ Return date only, not full ISO string
    }

    pastDate() {
      const now = new Date();
      // Subtract 2 months from the current date
      now.setMonth(now.getMonth() - 6);
      const isoDate = now.toISOString();
      const dateOnly = isoDate.split('T')[0];
      return dateOnly;  // ✅ Return date only, not full ISO string
    }
  
  }
  
  return PageModule;
});
```

## SAMPLE – `PageLoad.Js` (page `vbAfterNavigate` listener)
**Source file:** `4_PageLoad.Js`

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

  class vbAfterNavigateListener extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {{previousPage:string,previousPageParams:any,currentPage:string,currentPageParams:any}} params.event
     */
    async run(context, { event }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      await $application.functions.loadSmartSearch($constants.smartSearchParmOrder);

      await $application.functions.updateSmartSearchPlaceHolder($constants.smartSearchPlaceHolder);

      await Actions.callChain(context, {
        chain: 'searchAc',
      });


    }
  }

  return vbAfterNavigateListener;
});
```

## SAMPLE – `searchAc.js`
**Source file:** `5_searchAc.js`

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

  class searchAc extends ActionChain {

    /**
     * @param {Object} context
     */
    async run(context) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      try {
          let encryptSearch=      await Actions.callChain(context, {
          chain: 'application:encryptAC',
          params: {
            rawData: $variables.searchObj,
          },
        });

        $variables.searchObjEnc.payload = encryptSearch;

        let authCodeAcJs = await Actions.callChain(context, {
          chain: 'application:authCodeAc',
        });

        const response = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:ORDS/postCICSearch',
          headers: {
            'x-authority-code': authCodeAcJs,
          },
          body: $variables.searchObjEnc,
        });

        if (!response.ok) {
          if (true) {
            await Actions.fireNotificationEvent(context, {
              summary: 'Search: Request Failed to load',
            });
          }
        
          return;
        } else {
          if (response.body.OUT_COUNT >= 1) {
            $variables.adpSearch.data = response.body.P_OUTPUT;

            await Actions.fireDataProviderEvent(context, {
              target: $variables.adpSearch,
              refresh: null,
            });

            if (response.body.OUT_HAS_NEXT === 'Y') {
              $variables.vHasMoreRecords = true;
            } else {
              $variables.vHasMoreRecords = false;
            }

            // Pagination Logic
              const offset = Number($variables.searchObj.in_offset || 0);
              const limit = Number($variables.searchObj.in_limit || 0);
              const totalCount = Number(response.body.OUT_TOTAL_COUNT || 0);
              
              if (totalCount > 0) {
                const startRecord = offset + 1;
                const endRecord = Math.min(offset + limit, totalCount);
                $variables.paginationDisplay = `(${startRecord}-${endRecord} of ${totalCount} items)`;
              } else {
                $variables.paginationDisplay = "(0-0 of 0 items)";
              }


          } else {
            await Actions.resetVariables(context, {
              variables: [
    '$variables.adpSearch',
  ],
            });
          }
        }

        $variables.searchPopup = false;
      } catch (error) {
      }
    }
  }

  return searchAc;
});
```

## SAMPLE – `onResetAc.js`
**Source file:** `7_Reset_Button_-_onResetAc.js`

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

      try {

        await $application.functions.clearAllSmartSearchChips();

        await Actions.resetVariables(context, {
          variables: [
    '$variables.searchObj',
  ],
        });

        await Actions.callChain(context, {
          chain: 'searchAc',
        });
      } catch (error) {
      }
    }
  }

  return onResetAc;
});
```

## SAMPLE – `onClickRefreshAc.js`
**Source file:** `8_Refresh_Button_-_onClickRefreshAc.js`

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

  class onClickRefreshAc extends ActionChain {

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

        await Actions.callChain(context, {
          chain: 'searchAc',
        });

        const loadingDialogClose = await Actions.callComponentMethod(context, {
          selector: '#loadingDialog',
          method: 'close',
        });
      } catch (error) {
      }
    }
  }

  return onClickRefreshAc;
});
```

## SAMPLE – `nextBtnAc.js`
**Source file:** `11_Next_Button.js`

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

  class nextBtnAc extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;

      $variables.searchObj.in_offset = String(
        parseInt($variables.searchObj.in_offset, 10) + parseInt($variables.searchObj.in_limit, 10));

      // ✅ RECALCULATE CURRENT PAGE
      const offset = parseInt($variables.searchObj.in_offset, 10);
      const limit = parseInt($variables.searchObj.in_limit, 10);
      $variables.paginationDisplay= Math.floor(offset / limit) + 1;
      
      // console.log("➡️ Next - Page:", $variables.paginationDisplay, "Offset:", $variables.searchObj.in_offset);





      await Actions.callChain(context, {
        chain: 'searchAc',
      });
    }
  }

  return nextBtnAc;
});
```

## SAMPLE – `prevBtnAc.js`
**Source file:** `12_Previous_Button.js`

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

  class prevBtnAc extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {any} params.originalEvent
     */
    async run(context, { event, originalEvent }) {
      const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;
    
        $variables.searchObj.in_offset = (+$variables.searchObj.in_offset) + (-$variables.searchObj.in_limit);

      // ✅ RECALCULATE CURRENT PAGE
      const offset = parseInt($variables.searchObj.in_offset, 10);
      const limit = parseInt($variables.searchObj.in_limit, 10);
      $variables.paginationDisplay = Math.floor(offset / limit) + 1;
      
      // console.log("⬅️ Previous - Page:", $variables.paginationDisplay, "Offset:", $variables.searchObj.in_offset);

      await Actions.callChain(context, {
        chain: 'searchAc',
      });

    
    
    }
  }

  return prevBtnAc;
});
```


## TEMPLATE (recommended, needs approval) – `searchAc`
```javascript
// searchAc - Start
async run(context) {
  const { $page, $flow, $application, $base, $extension, $constants, $variables } = context;
  try {
    const encryptSearch = await Actions.callChain(context, {
      chain: 'application:encryptAC', params: { rawData: $variables.searchObj } });
    $variables.searchObjEnc.payload = encryptSearch;

    const authCodeAcJs = await Actions.callChain(context, { chain: 'application:authCodeAc' });   // fresh token per call

    const response = await Actions.callRest(context, {
      endpoint: '<SERVICE>:ORDS/<postXxxSearch>',
      headers: { 'x-authority-code': authCodeAcJs },
      body: $variables.searchObjEnc,
    });

    if (!response.ok) {
      await Actions.fireNotificationEvent(context, { summary: 'Search: request failed to load', type: 'error', displayMode: 'transient' });
      return;                                   // finally below still runs
    }

    if (response.body.OUT_COUNT >= 1) {
      $variables.adpSearch.data = response.body.P_OUTPUT;     // ADP2: assign .data only
      $variables.vHasMoreRecords = (response.body.OUT_HAS_NEXT === 'Y');

      const offset = Number($variables.searchObj.in_offset || 0);
      const limit  = Number($variables.searchObj.in_limit || 0);
      const total  = Number(response.body.OUT_TOTAL_COUNT || 0);
      $variables.paginationDisplay = total > 0
        ? `(${offset + 1}-${Math.min(offset + limit, total)} of ${total} items)`
        : '(0-0 of 0 items)';
    } else {
      await Actions.resetVariables(context, { variables: ['$variables.adpSearch'] });
      $variables.vHasMoreRecords = false;
      $variables.paginationDisplay = '(0-0 of 0 items)';
    }
  } catch (error) {
    await Actions.fireNotificationEvent(context, {
      summary: 'Search failed', message: (error && error.message) || 'Unexpected error', type: 'error', displayMode: 'transient' });
  } finally {
    $variables.searchPopup = false;
  }
}
// searchAc - End
```

## TEMPLATE (recommended) – Next / Prev (offset kept as a string; Prev never goes below 0)
```javascript
// nextBtnAc - Start
async run(context, { event, originalEvent }) {
  const { $variables } = context;
  try {
    const offset = parseInt($variables.searchObj.in_offset, 10) || 0;
    const limit  = parseInt($variables.searchObj.in_limit, 10) || 0;
    $variables.searchObj.in_offset = String(offset + limit);
    await Actions.callChain(context, { chain: 'searchAc' });
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Unable to load next page', type: 'error', displayMode: 'transient' });
  }
}
// nextBtnAc - End

// prevBtnAc - Start
async run(context, { event, originalEvent }) {
  const { $variables } = context;
  try {
    const offset = parseInt($variables.searchObj.in_offset, 10) || 0;
    const limit  = parseInt($variables.searchObj.in_limit, 10) || 0;
    $variables.searchObj.in_offset = String(Math.max(0, offset - limit));   // string, so HTML test === '0' works
    await Actions.callChain(context, { chain: 'searchAc' });
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Unable to load previous page', type: 'error', displayMode: 'transient' });
  }
}
// prevBtnAc - End
```
`paginationDisplay` is written only by `searchAc` (text), so its type stays `string`.

## TEMPLATE (recommended) – Refresh
```javascript
// onClickRefreshAc - Start
async run(context, { event, originalEvent }) {
  try {
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' });
    await Actions.callChain(context, { chain: 'searchAc' });
  } catch (error) {
    await Actions.fireNotificationEvent(context, { summary: 'Refresh failed', type: 'error', displayMode: 'transient' });
  } finally {
    await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' });
  }
}
// onClickRefreshAc - End
```
