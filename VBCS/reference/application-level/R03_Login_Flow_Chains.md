# R03 – Login flow, encryption wrapper and auth-code chains

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Application · **Configured at:** Application → Action Chains + event listener `vbAfterNavigate` · **Technology:** VBCS / Fusion VBS (calls ORDS)

## Chains
| Chain | Params / returns | Does |
|---|---|---|
| `vbAfterNavigateListener` | event | Calls `loginInfoAC` after every navigation |
| `loginInfoAC` | – | Picks `loginGuid` (LOCAL_DEV → `userLogin`, else `$application.user.guId`), encrypts it, calls employee endpoint then supplier endpoint, sets `isEmployee` / `isSupplier` and the type variables |
| `encryptAC` | param `rawData` → returns encrypted string | Wrapper over `$functions.encryptJs(rawData, secretKey, time, unit)`. **All chains must use this wrapper** |
| `authCodeAc` | returns encrypted string | `encryptJs($constants.authCode, …)`. Result is sent as header `x-authority-code` (or `x-auth-token` for one-time-token modules) |

## Rules
- Encrypt ids as strings (`String(id)`); `0` is rejected otherwise.
- Generate a **fresh** `authCodeAc` result for every ORDS call (one-time token modules reject reuse – MAIN §4.7).
- Per-application change: service connection name and endpoint names in `loginInfoAC`.

## Known observations
- All three chains have an **empty `catch`**, so failures are silent and the caller receives `undefined`. Recommended template below (needs approval before replacing the baseline).

## SAMPLE – `vbAfterNavigateListener.js` (application)
**Source file:** `2_vbAfterNavigateListener.js`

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
      const { $application, $base, $extension, $constants, $variables } = context;


      await Actions.callChain(context, {
        chain: 'loginInfoAC',
      });
    }
  }

  return vbAfterNavigateListener;
});
```

## SAMPLE – `loginInfoAC.js`
**Source file:** `3_loginInfoAC.js`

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

  class loginInfoAC extends ActionChain {

    /**
     * @param {Object} context
     */
    async run(context) {
      const { $application, $base, $extension, $constants, $variables } = context;

      try {
        if (($constants.appType === 'LOCAL_DEV')) {
          $variables.loginGuid = $variables.userLogin;
        } else {
  
          $variables.loginGuid = $application.user.guId;
        }

        let encGuid =await Actions.callChain(context, {
          chain: 'encryptAC',
          params: {
            rawData: $variables.loginGuid,
          },
        });

        const responseEmp = await Actions.callRest(context, {
          endpoint: 'site_CICSupplierInvoice:ORDS/getCicLoginEmp2',
          headers: {
            'x-session-user': encGuid,
          },
        });

        if (responseEmp.body.count === 1) {
          $variables.isEmployee = true;

          $variables.empTypeVar = responseEmp.body.items[0];
        } else {
          const responseSup = await Actions.callRest(context, {
            endpoint: 'site_CICSupplierInvoice:ORDS/getLoginSup',
            headers: {
              'x-session-user': encGuid,
            },
          });

          if (responseSup.body.count === 1) {
            $variables.supTypeVar = responseSup.body.items[0];

            $variables.isSupplier = true;
          }
        }
      } catch (error) {
      }
    }
  }

  return loginInfoAC;
});
```

## SAMPLE – `encryptAC.js`
**Source file:** `4_encryptAC.js`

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

  class encryptAC extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {any} params.rawData
     */
    async run(context, { rawData }) {
      const { $application, $base, $extension, $constants, $variables, $functions } = context;

      try {
       let encryptValue= await $functions.encryptJs(rawData, $constants.secretKey, $constants.time, $constants.unit);

        return encryptValue;
      } catch (error) {
      }
    }
  }

  return encryptAC;
});
```

## SAMPLE – `authCodeAc.js`
**Source file:** `5_authCodeAc.js`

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

  class authCodeAc extends ActionChain {

    /**
     * @param {Object} context
     * @return {any} 
     */
    async run(context) {
      const { $application, $base, $extension, $constants, $variables, $functions } = context;

      try {
       let encryptValue= await $functions.encryptJs($constants.authCode, $constants.secretKey, $constants.time, $constants.unit);

        return encryptValue;
      } catch (error) {
      }


    }
  }

  return authCodeAc;
});
```


## TEMPLATE (recommended) – `encryptAC` with a real catch
```javascript
// encryptAC - Start
async run(context, { rawData }) {
  const { $application, $constants, $functions } = context;
  try {
    return await $functions.encryptJs(rawData, $constants.secretKey, $constants.time, $constants.unit);
  } catch (error) {
    // rethrow so the calling chain's own catch can notify and close its dialogs
    throw new Error('encryptAC failed: ' + ((error && error.message) || error));
  }
}
// encryptAC - End
```
Same change applies to `authCodeAc`. Rethrowing is deliberate: the caller (a page chain) owns the user notification and the `finally` that closes dialogs.
