# R10B Smart Search Corrections Guardrail

Where to keep it: `VBCS/reference/page-smart-search/R10B_SmartSearch_Corrections_Guardrail.md` (branch `main`). Add one line for it in `04_Code_Mapping.md` next to R06-R12.
Source: SMAC Request Search page (`smac-start`, flow `smac`). Every item below was a real mistake found while building and testing that page. Read this before generating any Smart Search list page, and check the page against it before sending.

---

## 1. Page JSON

| # | Mistake | Rule |
|---|---|---|
| 1 | `eventListeners` and `searchContext` default values were delivered as separate files. | Everything goes inside ONE page JSON: variables, types, SDPs, constants, `eventListeners`, `searchContext`, `imports`. No file to merge by hand. |
| 2 | CSS was not mapped (`imports.css` missing). | Every CSS file the page uses is listed in `imports.css` (application CSS and page CSS). Ask for the application CSS file name; never guess it silently. |
| 3 | A new variable (`about`) was used in the HTML but the JSON the developer had was the older one, so VBCS showed: `'about' is not a property of '$variables'`. | After ANY change, resend the full page JSON together with the HTML and the JS. Cross-check that every `$variables.*` and `$constants.*` used in HTML and JS exists in the JSON. |
| 4 | The response type of a LOV lacked a field the chain needs (`smac_payment_hdr_id` for Create). | Every field a chain reads from a response must be in that response type in `types`. |
| 5 | A Smart Search filter was added for a field that is not in `searchObj` (payment status, material category). | A filter exists only if `searchObj` has the matching field. Do not add filters with no field behind them. |

## 2. HTML

| # | Mistake | Rule |
|---|---|---|
| 6 | The HTML had ids on buttons but no events. | Every button, icon and select that does something has its event wired: `on-oj-action="[[$listeners.<name>]]"` or `on-click`. VBCS HTML cannot name a chain directly; the listener-to-chain link lives in `eventListeners`. |
| 7 | A comment block listing listener-to-chain mapping was added to the HTML. | Do not add mapping comments to the HTML. The mapping belongs in the review checklist, not in the page code. |
| 8 | Row action icons were misaligned when the delete icon was hidden for some statuses. | Show a grey disabled delete icon (`deleteBtnDisabled`) for rows where delete is not allowed, so the edit and delete icons keep their position (as in R07). |
| 9 | The "(1-1 of 1 items)" text sat at the top of its box. | Page CSS must fix the height (32px, same as Prev / Next) and centre the text in the input: `.pagination-text-area` with the `.oj-text-field-container`, `.oj-text-field-middle` and `input.oj-text-field-input` rules, using `!important` to beat the theme. |
| 10 | The About column was missing. | Audit columns (created by, creation date, last updated by / date / login) come with the search row. Show them in an About dialog opened from an information icon; no extra REST call. |

## 3. Action chains and JS

| # | Mistake | Rule |
|---|---|---|
| 11 | Create Ok only navigated to Add/Edit. | Create Ok saves the header first through the process endpoint (POST, key `'0'`, entity `HDR`), reads the new id from the `X-Session-Id` response header, then opens Add/Edit in EDIT mode. |
| 12 | Delete had ids but no wired chain. | Delete uses separate Open / Ok / Cancel chains. Ok encrypts method `DELETE`, the id, entity `HDR` and the body with `encryptAC`, closes dialogs in `finally`, then refreshes the list. |
| 13 | `loadingDialog` gave "Cannot access methods before element is upgraded". | Open and close `#loadingDialog` through the page helper `toggleDialogSafe` (waits for `customElements.whenDefined('oj-dialog')`, never throws). Use it in every chain that opens the loading dialog. Mark it as a proposal until the developer approves it. |
| 14 | Process endpoint ids were mixed up (path versus operation id). | Use the endpoint id exactly as the service connection lists it. If the OpenAPI operation id and the path look swapped, say so and ask. |
| 15 | Ids were sent as numbers. | Ids are encrypted as strings (`'0'`, never numeric 0). |

## 4. Delivery and process

| # | Mistake | Rule |
|---|---|---|
| 16 | Code was generated before the developer reviewed what would be generated. | Order: Step 2 checklist -> "approved" -> HTML review checklist of what will be generated -> developer confirms -> code. See `05_Delivery_Format_Guardrail.md`. |
| 17 | JS was delivered as a zip, then as markdown. | Deliver ONE `.js` file with every JS, each file between `=====` comment lines with its name and location. PageModule goes in Page > JavaScript, the chains in Page > Action Chains. |
| 18 | Known framework warnings (R18 note on `loadingDialog`) were read but not applied. | Before sending, check every chain against the R18, R18C and R18D notes, and mark untested code that touches page load, dialogs or encryption. |
| 19 | The first delivery was a set of separate files that drifted apart. | Send the final set together: page JSON, HTML, CSS, JS. Run the cross-check (listeners, chains, variables, constants, column templates) before sending. |

## 5. Cross-check before every delivery

1. Every `$listeners.*` in the HTML exists in `eventListeners`.
2. Every chain named in `eventListeners`, SDP `fetchChain` and `variables.*.onValueChanged` has a JS file, and no JS file is unused.
3. Every `$variables.*` and `$constants.*` used in HTML and JS exists in the page JSON.
4. Every column `template` has a `<template slot>` in the HTML.
5. Every CSS file in `imports.css` exists and is named the same in the JSON.
6. Every JS block passes `node --check` and has try/catch/finally.
7. No real endpoint, host, secret, GUID or e-mail anywhere (use endpoint ids and `zz.xx@yee.com`).
