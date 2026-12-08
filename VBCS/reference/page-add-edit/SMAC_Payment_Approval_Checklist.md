# SMAC Payment Add / Edit – Approval Checklist (Step 2 – for your review)

> App: SmacApplication · Page: `main-payment-addedit-page` (v4.3 – layout accepted)
> Header `NWS_SMAC_PAYMENT_HDR_T` · Lines: product lines · Service connection `site_SmacApplication` (service `ords`)
> Framework: R18 v3 + R18A v2 (pattern **P1** – `R18A_P1_Section_Cards_CIC.md`) + R18B + R18C. **No approval code is written until you fill §3 and write "approved".**

---

## 1. What the page does today (v4.3)

| Action | Status | Chain |
|---|---|---|
| Save | done | `saveHeaderProcessAC` (process endpoint, `x-entity-type: HDR`) |
| Save and Close | done | same + `navigateBack` |
| About | done | dispatcher → `#aboutDialog` |
| Product line Add / Delete / Refresh / Export / Prev / Next | done | child chains |
| Submit · Approve · Reject · Withdraw · Reassign · More Info · Cancel | **not built** | needs §3 inputs |

Today the toolbar comes from `getPaymentToolBar(readOnly)` (save / saveClose / about). With approval it
moves to the framework `getToolBarNew` (R18B §2).

---

## 2. Proposed approval scope (please confirm / strike out)

| # | Action | Who | Status shown | Dialog | Ok chain | Keep? |
|---|---|---|---|---|---|---|
| 1 | Submit | supplier / requester | DRA, REJ, RIM, RIA, WR | `submitDialog` | `onClickSubmitOk` | ☐ |
| 2 | Withdraw | requester | PEN | `withdrawDialog` | `onPCSWithDrawOk` | ☐ |
| 3 | Approve | approver (taskId) | PEN | `approveDialog` | `onPCSApproveOk` | ☐ |
| 4 | Reject | approver | PEN | `rejectDialog` | `onPCSRejectOk` | ☐ |
| 5 | Request More Information (to supplier) | approver | PEN | `moreinfoDialog` | `onPCSEmpMoreinfOk` | ☐ |
| 6 | Reassign | approver | PEN | `reassignDialog` | `onPCSReassingOk` | ☐ |
| 7 | Approver More Info (RPA) | approver | PEN | `rpaDialog` | `onPCSApprovMoreinfoOk` | ☐ |
| 8 | Approver Response | previous approver | RPA | `apprResponseDialog` | `onPCSRPA_ResponseOk` | ☐ |
| 9 | Cancel Request | approver / requester | PEN, RIA | `cancelDialog` | `onPCSCancelOkBtn` | ☐ |
| 10 | Approval History | non-supplier | all | navigate to `approvalhistory` flow | – | ☐ (flow exists in SmacApplication?) |

Every dialog: separate Open (dispatcher handler) · Ok · Cancel chain; try / catch / finally.
Header editable only in DRA / REJ / RIM / RIA / WR; product line Add / Delete follow the same flag.

---

## 3. Inputs I need from you (no real URLs / hosts – endpoint ids only)

| # | Input | Your value |
|---|---|---|
| 3.1 | Common (pre-submit) validation endpoint id | `site_SmacApplication:ords/<?>` |
| 3.2 | PCS submit endpoint id (returns `P_HTTP_STATUS 201`) | `site_SmacApplication:ords/<?>` |
| 3.3 | Approval update endpoint id (`P_ERROR_CODE 'S'`) | `<?>` |
| 3.4 | OPA task outcome endpoint id (APPROVE / REJECT, `P_HTTP_STATUS 200`) | `<?>` |
| 3.5 | OPA stop endpoint id | `<?>` |
| 3.6 | OPA reassign endpoint id | `<?>` |
| 3.7 | Cancel endpoint id | `<?>` |
| 3.8 | Are these shared (portal / common app) endpoints or new SMAC ORDS handlers? | |
| 3.9 | `apprProcess` code for SMAC Payment (constant name `apprProcess`) | |
| 3.10 | `submitPCSPayload`: applicationName / applicationVersion / processName / callSubmitPackage | |
| 3.11 | Status list – today the table uses `status_id` (1 = Draft, 2 = Submitted ⚠ guessed). Codes or ids, labels, editable yes/no | |
| 3.12 | `updateApproavalAction` – send the chain from an existing app to copy, or generate from R18 §7.3 contract? | |
| 3.13 | Approver LOVs for Reassign / RPA – endpoint ids | |
| 3.14 | Supplier opens the page with which `pOpenBy` / user type value? (drives Withdraw vs read-only) | |
| 3.15 | After a final action from the list page: `navigateBack` (default) – OK? | |

---

## 4. Files that change once approved

| Step | File | Change |
|---|---|---|
| 1 | main flow JSON | `submitPCSPayload`, `updateActionObj`, `responseComments` |
| 2 | main flow JS | `getToolBarNew`, `getApprovalToolBar`, `getNonApprovalToolBar`, `pageFieldValidation` |
| 3 | page JSON | `taskId` handling, `submitProcessCode`, `approvalRoleCode`, `encryptedBody`, `pcs_*_validateForm`, `commentValue`, approver SDPs, `apprProcess`, new listeners |
| 4 | page HTML | approval dialogs (R18B §5) after the existing dialogs – layout unchanged |
| 5 | CSS | none |
| 6 | page JS | `getStatusLabel` from the confirmed status list; `getPaymentToolBar` removed |
| 7 | chains | dispatcher (R18B §3), `updateApproavalAction`, `saveHeaderSubmit`, `saveHdrApproval`, Ok + Cancel chain per kept action |
| 8 | events / validation | listener table R18B §6, R18B §10 self-check |

Reply with the §2 ticks and §3 values (or "same as CIC" per row), then **approved**.
