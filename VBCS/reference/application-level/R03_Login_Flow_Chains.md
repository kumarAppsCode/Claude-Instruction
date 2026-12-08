# R03 – Login flow and encryption wrapper (v3)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** v3 (user-approved corrections 2026-12-08)

**Level:** Application · **Configured at:** Application → Action Chains + event listener `vbAfterNavigate` · **Technology:** VBCS / Fusion VBS (calls ORDS)

## Mandatory application chains
| Chain | Params / returns | Does |
|---|---|---|
| `vbAfterNavigateListener` | event | Calls `loginInfoAC` after every navigation |
| `loginInfoAC` | – | Picks `loginGuid` (LOCAL_DEV → `userLogin`, else `$application.user.guId`), encrypts it, calls the employee login endpoint then the supplier login endpoint, sets `isEmployee` / `isSupplier` and the type variables |
| `encryptAC` | param `rawData` → returns encrypted string | Wrapper over `$functions.encryptJs(rawData, secretKey, time, unit)`. **All chains must use this wrapper** |

**`authCodeAc` is not part of the framework (v3).** It is not created, and no chain calls `application:authCodeAc`. `authCode` / `authCodeAttach` constants are optional and created only if the user asks.

## Rules
- `loginGuid`: LOCAL_DEV → `$variables.userLogin` (developer hard-codes the GUID in `userLogin`); DEV / UAT / LIVE → `$application.user.guId`.
- Endpoint id format: `<ExtensionID>:<serviceName>/<endpointName>` (e.g. `site_SmacApplication:ords/getSupplierDtl`). Per application change only the Extension ID / service and the two login endpoint names.
- Encrypt ids as strings (`String(id)`); `0` is rejected otherwise.
- Encrypt a fresh value for every ORDS call; never cache encrypted values.

## Known observations
- `loginInfoAC` and `encryptAC` have an **empty `catch`**, so failures are silent and the caller receives `undefined`. Recommended template below (needs approval before replacing the baseline).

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

## SAMPLE – `loginInfoAC.js` (v3 – no authCode)
**Source:** user sample 2026-12-08. Change only the endpoint ids per application.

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

## Example – calling a business endpoint with the login GUID
```javascript
//3. Supplier details
const responseSup = await Actions.callRest(context, {
  endpoint: 'site_SmacApplication:ords/getSupplierDtl',
  headers: {
    'x-session-id': $variables.loginGuid,
  },
});
```

## TEMPLATE (recommended, needs approval) – `encryptAC` with a real catch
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
Rethrowing is deliberate: the caller (a page chain) owns the user notification and the `finally` that closes dialogs.

## Changelog
- 2026-12-08 – v3: `authCodeAc` removed (not created, never called); `loginInfoAC` sample confirmed without authCode; endpoint id format and `x-session-id` example added.
