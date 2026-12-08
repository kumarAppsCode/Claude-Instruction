# R18B – Add / Edit Page Actions: Save · Submit · Approve · Reject · Withdraw · Reassign · More Info · Cancel – FINAL v1

> Part of R18. Read with `R18_AddEdit_Advanced_Page.md` (§7–§8 = rules) and
> `R18A_AddEdit_HTML_Layout.md` + the chosen pattern file `R18A_P<n>_*.md` (page markup; approval code is the same for every pattern). This file holds the **copy-ready code** for the
> toolbar, the dispatcher, every action dialog, and every Ok / Cancel chain.
> Baseline: CIC base code v1 (toolbar, dialogs, flow variables) and v4 (dispatcher, Ok chains).
> Decision R18 Q6: **`approvalProcess.js` is not used** – PCS / OPA calls go through ORDS endpoints
> and the `submitPCSPayload` flow variable.

---

## 0. Placeholders – never write real values

| Placeholder | Meaning | Where the real value lives |
|---|---|---|
| `<ExtensionID>` | service connection of the app (e.g. `site_<App>Application`) | VB service connection |
| `<processEndpoint>` | header / line save (`post<App>Process`) | ORDS module of the app |
| `<commonValidationEndpoint>` | pre-submit validation, returns `P_PROCESS_CODE` | ORDS |
| `<pcsSubmitEndpoint>` | starts the PCS / OPA approval, returns `P_HTTP_STATUS 201` | ORDS |
| `<approvalUpdateEndpoint>` | writes the approver action row (`P_ERROR_CODE 'S'`) | ORDS |
| `<opaOutcomeEndpoint>` | sends task outcome APPROVE / REJECT (`P_HTTP_STATUS 200`) | ORDS |
| `<opaStopEndpoint>` | terminates the process instance | ORDS |
| `<opaReassignEndpoint>` | reassigns the task | ORDS |
| `<cancelEndpoint>` | cancels the request | ORDS |
| `<returnToCreatorEndpoint>` | returns to creator | ORDS |
| `$constants.apprProcess` | approval process code of the app | page / flow constant – value from the user |
| `$flow.variables.submitPCSPayload` | `applicationName`, `applicationVersion`, `processName`, `callSubmitPackage` | flow variable – values from the user |

Endpoint URLs, hosts, instance names, auth codes, tokens and e-mail ids are **never** written in code
comments, .md files or answers. Use the endpoint id / constant name only; e-mail placeholder `zz.xx@yee.com`.

---

## 1. Status codes and who sees which button

| Code | Meaning | Header editable (`isFieldDisable=false`) |
|---|---|---|
| `DRA` | Draft | yes |
| `PEN` | Pending approval | no |
| `APR` | Approved | no |
| `REJ` | Rejected | yes |
| `WR` / `WRW` | Withdrawn | yes |
| `RIM` | Returned – more info, maintain level | yes |
| `RIA` | Returned – restart process | yes |
| `RPA` | With previous approver for more info | no |
| `CAN` | Cancelled | no |

If an app uses numeric `status_id` instead of these codes, map them in `getStatusLabel()` and in
`pageFieldValidation()`; ask the user for the list – never guess.

---

## 2. Toolbar – FlowModule (main-flow JS)

```js
/**
 * Toolbar for the Add/Edit page (CIC getToolBarNew).
 * taskId present  -> opened by an approver from worklist / e-mail
 * taskId empty    -> opened by the requester from the list page
 */
getToolBarNew(taskId, statusCode, userType, appOpenBy, roleCode, roleName) {
  try {
    let buttons;
    if (taskId !== undefined && taskId !== null && taskId !== '') {
      buttons = this.getApprovalToolBar(statusCode, userType, roleCode, roleName);
    } else {
      buttons = this.getNonApprovalToolBar(statusCode, userType, appOpenBy, roleName);
      if (userType === 'SUPPLIER') {
        buttons = buttons.filter(btn => btn.id !== 'approvalHistory');
      }
    }
    return buttons;
  } catch (e) {
    console.error('getToolBarNew', e);
    return [{ label: 'About', id: 'about', icon: 'oj-ux-ico-information' }];
  } finally {
    // no resources to release
  }
}

getApprovalToolBar(statusCode, userType, roleCode, roleName) {
  const buttons = [];
  if (statusCode === 'PEN') {
    buttons.push(
      { label: 'Approve', id: 'approve', icon: 'oj-ux-ico-check-circle' },
      { label: 'Reject',  id: 'reject',  icon: 'oj-ux-ico-close-circle' }
    );
    // CIC: role-specific exclusion – replace with the app's role code(s) or remove
    if (roleCode !== '<ROLE_WITHOUT_MORE_INFO>') {
      buttons.push({ label: 'Request More Information', id: 'requireMoreInfo', icon: 'oj-ux-ico-request-information' });
    }
    buttons.push(
      { label: 'Reassign',           id: 'reassign',     icon: 'oj-ux-ico-assign-to-me' },
      { label: 'Approver More Info', id: 'apprMoreInfo', icon: 'oj-ux-ico-app-info' },
      { label: 'Cancel Request',     id: 'cancelinfo',   icon: 'oj-ux-ico-cancel' },
      { label: 'Approval History',   id: 'approvalHistory', icon: 'oj-ux-ico-clock-history' },
      { label: 'About',              id: 'about',        icon: 'oj-ux-ico-information' }
    );
  } else if (statusCode === 'RPA') {
    buttons.push(
      { label: 'Approver Response', id: 'apprResponseMoreInfo', icon: 'oj-ux-ico-app-info' },
      { label: 'Approval History',  id: 'approvalHistory',      icon: 'oj-ux-ico-clock-history' },
      { label: 'About',             id: 'about',                icon: 'oj-ux-ico-information' }
    );
  } else {
    buttons.push(
      { label: 'Approval History', id: 'approvalHistory', icon: 'oj-ux-ico-clock-history' },
      { label: 'About',            id: 'about',           icon: 'oj-ux-ico-information' }
    );
  }
  return buttons;
}

getNonApprovalToolBar(statusCode, userType, appOpenBy, roleName) {
  const EDITABLE = ['DRA', 'REJ', 'RIM', 'RIA', 'WR', 'WRW'];
  const buttons = [];
  if (EDITABLE.includes(statusCode)) {
    buttons.push(
      { label: 'Save',           id: 'save',      icon: 'oj-ux-ico-save' },
      { label: 'Save and Close', id: 'saveClose', icon: 'oj-ux-ico-save-and-close' },
      { label: 'Submit',         id: 'Submit',    icon: 'oj-ux-ico-page-success' },
      { label: 'Approval History', id: 'approvalHistory', icon: 'oj-ux-ico-clock-history' },
      { label: 'About',          id: 'about',     icon: 'oj-ux-ico-information' }
    );
    if (statusCode === 'RIA') {
      buttons.push({ label: 'Cancel Request', id: 'cancelinfo', icon: 'oj-ux-ico-cancel' });
    }
  } else if (statusCode === 'PEN') {
    if (appOpenBy === 'DEPARTMENT_EDIT') {
      buttons.push(
        { label: 'Approval History', id: 'approvalHistory', icon: 'oj-ux-ico-clock-history' },
        { label: 'About',            id: 'about',           icon: 'oj-ux-ico-information' }
      );
    } else {
      // requester (EMPLOYEE / EMPLOYEE_EDIT / SUPPLIER) can withdraw
      buttons.push(
        { label: 'Withdraw',         id: 'withdraw',        icon: 'oj-ux-ico-withdraw-request' },
        { label: 'Approval History', id: 'approvalHistory', icon: 'oj-ux-ico-clock-history' },
        { label: 'About',            id: 'about',           icon: 'oj-ux-ico-information' }
      );
    }
  } else {
    // APR, CAN, RPA (requester view) - read only
    buttons.push(
      { label: 'Approval History', id: 'approvalHistory', icon: 'oj-ux-ico-clock-history' },
      { label: 'About',            id: 'about',           icon: 'oj-ux-ico-information' }
    );
  }
  return buttons;
}

/** Header editable? (R18 §6.2 model M1) */
pageFieldValidation(statusCode, taskId) {
  const EDITABLE = ['DRA', 'REJ', 'RIM', 'RIA', 'WR', 'WRW'];
  if (taskId) { return true; }                    // approver: read only (saveHdrApproval for approver fields)
  return !EDITABLE.includes(statusCode);          // true = disabled
}
```
Notes
- CIC shows Save / Save and Close through the same id list; on CREATE call
  `getToolBarNew(taskId, 'DRA', userType, pOpenBy, null, null)`.
- Return to Creator / Reassign to Previous are added only when the user confirms them for the app.
- `approvalHistory` needs `historyJs(appType)` – its URLs are **app constants**, never pasted in .md.

---

## 3. Dispatcher – `AdvancedCreateAndEditPageTemplateSpSecondaryActionChain`

Event: `<pageId>SpSecondaryAction` → params `event: "{{ $event }}"`,
`secondaryItem: "{{ $event.detail.secondaryItem }}"`, `actionId: "{{ $event.detail.secondaryItem }}"` (CIC baseline).

```js
define([
  'vb/action/actionChain',
  'vb/action/actions',
  'vb/action/actionUtils',
], (ActionChain, Actions, ActionUtils) => {
  'use strict';

  class AdvancedCreateAndEditPageTemplateSpSecondaryActionChain extends ActionChain {

    /**
     * @param {Object} context
     * @param {Object} params
     * @param {string} params.actionId
     */
    async run(context, { event, secondaryItem, actionId }) {
      try {
        switch (actionId) {
          case 'save':                 await this.handleSave(context); break;
          case 'saveClose':            await this.handleSaveClose(context); break;
          case 'Submit':               await this.handleSubmit(context); break;
          case 'withdraw':             await this.handleWithdraw(context); break;
          case 'approve':              await this.handleApprove(context); break;
          case 'reject':               await this.handleLockAndOpen(context, true,  '#rejectDialog'); break;
          case 'reassign':             await this.handleLockAndOpen(context, false, '#reassignDialog'); break;
          case 'requireMoreInfo':      await this.handleLockAndOpen(context, false, '#moreinfoDialog'); break;
          case 'apprMoreInfo':         await this.handleLockAndOpen(context, true,  '#rpaDialog'); break;
          case 'apprResponseMoreInfo': await this.handleLockAndOpen(context, false, '#apprResponseDialog'); break;
          case 'cancelinfo':           await this.handleCancelInfo(context); break;
          case 'about':                await this.handleAbout(context); break;
          case 'approvalHistory':      await this.handleApprovalHistory(context); break;
          default: break;
        }
      } catch (error) {
        console.error('Secondary action error:', error);
        await Actions.fireNotificationEvent(context, {
          summary: 'An error occurred. Please contact the administrator.', type: 'error',
        });
      } finally {
        await this.closeLoading(context);
      }
    }

    /* ---------- helpers ---------- */
    async openLoading(context) {
      try { await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' }); } catch (e) { /* ignore */ } finally { /* none */ }
    }
    async closeLoading(context) {
      try { await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' }); } catch (e) { /* already closed */ } finally { /* none */ }
    }
    async openDialog(context, selector) {
      try { await Actions.callComponentMethod(context, { selector, method: 'open' }); } catch (e) { console.error(selector, e); } finally { /* none */ }
    }
    async getEncryptedHeaderId(context) {
      const { $variables } = context;
      return await Actions.callChain(context, {
        chain: 'application:encryptAC', params: { rawData: String($variables.pRawHeaderId) },
      });
    }
    /** updateApproavalAction: fills $flow.variables.updateActionObj, returns true when the approver may act */
    async callUpdateApproval(context, appCheck) {
      const encryptId = await this.getEncryptedHeaderId(context);
      return await Actions.callChain(context, {
        chain: 'updateApproavalAction', params: { p_transaction_id: encryptId, p_app_check: appCheck },
      });
    }

    /* ---------- A: direct ---------- */
    async handleSave(context)      { await Actions.callChain(context, { chain: 'saveHeader' }); }
    async handleSaveClose(context) { await Actions.callChain(context, { chain: 'saveHeaderClose' }); }

    /* ---------- B: submit ---------- */
    async handleSubmit(context) {
      const { $constants, $variables } = context;
      await this.openLoading(context);
      const saved = await Actions.callChain(context, { chain: 'saveHeaderSubmit' });
      if (saved !== true) { return; }
      const appCode  = await Actions.callChain(context, { chain: 'application:encryptAC', params: { rawData: $constants.apprProcess } });
      const headerId = await this.getEncryptedHeaderId(context);
      const response = await Actions.callRest(context, {
        endpoint: '<ExtensionID>:ORDS/<commonValidationEndpoint>',
        headers: { 'x-app-code': appCode, 'x-session-id': headerId },
      });
      if (!response.ok) {
        await Actions.fireNotificationEvent(context, { summary: 'Validation Failed', type: 'error' });
        return;
      }
      if (response.body.P_ERR_CODE === 'E') {
        await Actions.fireNotificationEvent(context, { summary: response.body.P_ERR_MSG, type: 'error' });
        return;
      }
      $variables.submitProcessCode = response.body.P_PROCESS_CODE;
      await this.closeLoading(context);
      await new Promise(resolve => setTimeout(resolve, 300));
      await this.openDialog(context, '#submitDialog');
    }

    /* ---------- withdraw (requester, PEN) ---------- */
    async handleWithdraw(context) {
      await this.openLoading(context);
      const ok = await this.callUpdateApproval(context, false);
      await this.closeLoading(context);
      if (ok === true) { await this.openDialog(context, '#withdrawDialog'); }
      else { await Actions.fireNotificationEvent(context, { summary: 'An error occurred while fetching approval information. Please contact the administrator.' }); }
    }

    /* ---------- C: lock check then open dialog ---------- */
    async handleLockAndOpen(context, appCheck, dialogSelector) {
      await this.openLoading(context);
      await Actions.callChain(context, { chain: 'saveHdrApproval' });
      const ok = await this.callUpdateApproval(context, appCheck);
      await this.closeLoading(context);
      if (ok === true) { await this.openDialog(context, dialogSelector); }
      else {
        await Actions.fireNotificationEvent(context, {
          summary: 'The requested action could not be completed because this record appears to have already been processed. Please review the current status before proceeding.',
        });
      }
    }

    /* ---------- C1: approve with role routing ---------- */
    async handleApprove(context) {
      const { $variables } = context;
      await this.openLoading(context);
      await Actions.callChain(context, { chain: 'saveHdrApproval' });
      const ok = await this.callUpdateApproval(context, true);
      await this.closeLoading(context);
      if (ok !== true) {
        await Actions.fireNotificationEvent(context, {
          summary: 'The requested action could not be completed because this record appears to have already been approved or processed. Please review the current status before proceeding.',
        });
        return;
      }
      // Role routing – only when the app has role-specific approve dialogs (CIC). Otherwise always #approveDialog.
      // if ($variables.approvalRoleCode === '<ROLE_CODE>') { await this.openDialog(context, '#approve<Role>Dialog'); return; }
      await this.openDialog(context, '#approveDialog');
    }

    /* ---------- D: cancel request ---------- */
    async handleCancelInfo(context) {
      const { $variables } = context;
      if ($variables.<hdrVar>.status_code === 'PEN') {
        await this.openLoading(context);
        const ok = await this.callUpdateApproval(context, false);
        await this.closeLoading(context);
        if (ok !== true) {
          await Actions.fireNotificationEvent(context, { summary: 'An error occurred while fetching approval information. Please contact the administrator.' });
          return;
        }
      }
      await this.openDialog(context, '#cancelDialog');
    }

    /* ---------- E: about ---------- */
    async handleAbout(context) {
      const { $variables } = context;
      $variables.about.created_by         = $variables.<hdrVar>.created_by;
      $variables.about.creation_date      = $variables.<hdrVar>.creation_date;
      $variables.about.last_updated_by    = $variables.<hdrVar>.last_updated_by;
      $variables.about.last_updated_date  = $variables.<hdrVar>.last_updated_date;
      $variables.about.last_updated_login = $variables.<hdrVar>.last_updated_login;
      await this.openDialog(context, '#aboutDialog');
    }

    /* ---------- F: approval history ---------- */
    async handleApprovalHistory(context) {
      const { $flow, $application, $variables } = context;
      const saved = await Actions.callChain(context, { chain: 'saveHeaderSubmit' });
      if (saved !== true) { return; }
      const trx = await this.getEncryptedHeaderId(context);
      await $flow.functions.historyJs($application.constants.appType);
      await Actions.navigateToFlow(context, {
        flow: 'approvalhistory', target: 'parent', page: 'approvalhistory-start',
        params: { lv_appr_request_code: '<App> History', lv_title: '<App> History', lv_transaction_id: trx },
      });
    }
  }

  return AdvancedCreateAndEditPageTemplateSpSecondaryActionChain;
});
```
Requester pages without approval (no PCS yet): keep only `save`, `saveClose`, `about` in the
switch and the toolbar – add the rest when the approval inputs (§9) are confirmed.

---

## 4. Variables

### 4.1 Flow variables (main flow JSON – CIC v1)
```json
"submitPCSPayload": {
  "description": "PCS submit settings of this app (application name / version / process). Values from the user.",
  "type": { "applicationName": "string", "applicationVersion": "string", "callSubmitPackage": "string", "processName": "string" },
  "defaultValue": { "applicationName": "<PCS_APP_NAME>", "applicationVersion": "<PCS_APP_VERSION>", "callSubmitPackage": "NO", "processName": "Process" }
},
"updateActionObj": {
  "description": "Approver action row filled by updateApproavalAction and sent to the approval update endpoint.",
  "type": {
    "p_action_id": "string", "p_action_user_email": "string", "p_action_code": "string", "p_comments": "string",
    "p_approver_idcs_id": "string", "p_from_person_email": "string", "p_to_person_id": "string",
    "p_appr_level": "string", "p_instance_number": "string", "p_more_info_type": "string", "p_trx_id": "string"
  }
},
"responseComments": { "type": "string", "description": "Comment typed in any approval action dialog." }
```

### 4.2 Page variables
| Variable | Type | Description |
|---|---|---|
| `submitProcessCode` | string | `P_PROCESS_CODE` from common validation, used in `p_appr_process` |
| `approvalRoleCode` | string | role of the current approver (from `updateApproavalAction` / load) |
| `taskId` | string (input param) | worklist task id – present ⇒ approver mode, final actions close the window |
| `encryptedBody` | `{ payload: string }` | body wrapper for encrypted payloads |
| `pcs_sub_validateForm`, `pcs_app_validateForm`, `pcs_rej_validateForm`, `pcs_wd_validateForm`, `pcs_reas_validateForm`, `pcs_emp_validateForm`, `pcs_rpa_validateForm`, `pcs_rpa_ok_validateForm`, `pcs_can_validateForm` | string | `valid` state of each action dialog group |
| `commentValue` | string | cancel dialog comment |
| `lvRowId` | string | RPA approver LOV key |
| `get<Approver>ListSDP` | SDP | reassign / RPA approver LOVs |

### 4.3 Constants
`apprProcess` (string – approval process code of the app; value from the user).

---

## 5. Action dialogs (outside the page wrapper; one `Ok` + one `Cancel` listener each)

```html
<!-- ==================== Submit Dialog - Start ==================== -->
<oj-dialog dialog-title="Submit" id="submitDialog" drag-affordance="title-bar" cancel-behavior="icon"
  position.at.vertical="top" position.my.vertical="top" style="overflow: hidden; width: 414px;">
  <div slot="body">
    <p class="oj-p" id="submitDialogText" style="margin-top: 1rem; font-weight: bold;">Are you sure you want to submit the request?</p>
  </div>
  <div slot="footer">
    <oj-button id="submitOkBtn" class="oj-button-sm" chroming="solid" label="Ok" on-oj-action="[[$listeners.submitOkBtnAction]]"></oj-button>
    <oj-button id="submitCancelBtn" class="oj-button-sm" chroming="solid" label="Cancel" on-oj-action="[[$listeners.submitCancelBtnAction]]"></oj-button>
  </div>
</oj-dialog>

<!-- ==================== Approve Dialog ==================== -->
<oj-dialog dialog-title="Approve" id="approveDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="overflow: hidden;">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="approveValidationGroup" valid="{{ $variables.pcs_app_validateForm }}">
      <oj-form-layout id="approveFormLayout">
        <oj-input-text id="approveCmt" label-hint="Comments" placeholder="Comments" required="true"
          user-assistance-density="compact" value="{{ $flow.variables.responseComments }}"></oj-input-text>
      </oj-form-layout>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="approveOkBtn" disabled="[[ !$flow.variables.responseComments ]]" on-oj-action="[[$listeners.approveOkBtnAction]]">Ok</oj-button>
    <oj-button id="approveCancelBtn" on-oj-action="[[$listeners.approveCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Reject Dialog ==================== -->
<oj-dialog dialog-title="Reject" id="rejectDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="overflow: hidden;">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="rejectValidationGroup" valid="{{ $variables.pcs_rej_validateForm }}">
      <oj-input-text id="rejectCmt" label-hint="Comments" placeholder="Please Enter the Reason For Rejection." required="true"
        user-assistance-density="compact" value="{{ $flow.variables.responseComments }}"></oj-input-text>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="rejectOkBtn" disabled="[[ !$flow.variables.responseComments ]]" on-oj-action="[[$listeners.rejectOkBtnAction]]">Ok</oj-button>
    <oj-button id="rejectCancelBtn" on-oj-action="[[$listeners.rejectCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Withdraw Dialog ==================== -->
<oj-dialog dialog-title="Withdraw" id="withdrawDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="overflow: hidden;">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="withdrawValidationGroup" valid="{{ $variables.pcs_wd_validateForm }}">
      <oj-input-text id="withdrawCmt" label-hint="Comments" placeholder="Please Enter the Reason For Withdraw" required="true"
        user-assistance-density="compact" value="{{ $flow.variables.responseComments }}"></oj-input-text>
      <p id="withdrawNote" style="font-size: 14px; font-weight: bold; color: red; margin: 0;">
        <span style="color: red; margin-right: 4px;">*</span>Note: The withdraw action can only be performed by the respective request creator.
      </p>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="withdrawOkBtn" disabled="[[ !$flow.variables.responseComments ]]" on-oj-action="[[$listeners.withdrawOkBtnAction]]">Ok</oj-button>
    <oj-button id="withdrawCancelBtn" on-oj-action="[[$listeners.withdrawCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Reassign Dialog ==================== -->
<oj-dialog dialog-title="Reassign" id="reassignDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="overflow: hidden;">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="reassignValidationGroup" valid="{{ $variables.pcs_reas_validateForm }}">
      <oj-form-layout id="reassignFormLayout" label-edge="start" label-width="30%">
        <oj-input-text id="reassignCurrentApprover" label-hint="Current Approver" value="{{ $application.user.fullName }}" disabled="true"></oj-input-text>
        <oj-select-single id="reassignTo" label-hint="Reassign To" item-text="full_name" required="true"
          value="{{ $flow.variables.updateActionObj.p_to_person_id }}" data="[[ $variables.getEmployeeListSDP ]]">
          <template slot="collectionTemplate" data-oj-as="collection">
            <oj-table id="reassignToTable" scroll-policy="loadMoreOnScroll" class="oj-select-results"
              columns='[{"headerText":"Person Number","field":"person_number"},{"headerText":"Reassign Approver","field":"full_name"}]'
              on-oj-row-action="[[collection.handleRowAction]]" data="[[collection.data]]"
              selected.row="[[collection.selected]]" current-row="{{collection.currentRow}}"></oj-table>
          </template>
        </oj-select-single>
        <oj-input-text id="reassignCmt" label-hint="Comments" placeholder="Please Enter Reassign Reason" required="true"
          value="{{ $flow.variables.responseComments }}"></oj-input-text>
      </oj-form-layout>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="reassignOkBtn" disabled="[[ !$flow.variables.responseComments ]]" on-oj-action="[[$listeners.reassignOkBtnAction]]">Ok</oj-button>
    <oj-button id="reassignCancelBtn" on-oj-action="[[$listeners.reassignCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Request More Information (to initiator) ==================== -->
<oj-dialog dialog-title="Initiator Additional Information" id="moreinfoDialog" cancel-behavior="icon"
  position.at.vertical="top" position.my.vertical="top" style="overflow: hidden; width: 550px;">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="moreinfoValidationGroup" valid="{{ $variables.pcs_emp_validateForm }}">
      <oj-radioset id="moreinfoType" label-hint="Initiator Additional Information" required="true" class="oj-sm-12"
        value="{{ $flow.variables.updateActionObj.p_more_info_type }}">
        <oj-option id="moreinfoMaintain" value="MAINTAIN">Return to Initiator for Correction and Resubmission to the Same Approval Level</oj-option>
        <oj-option id="moreinfoReturn" value="RETURN">Returned to initiator to restart the process.</oj-option>
      </oj-radioset>
      <oj-text-area id="moreinfoCmt" label-hint="Comments" placeholder="Please Enter More Information Comments" required="true"
        class="oj-sm-12" value="{{ $flow.variables.responseComments }}" user-assistance-density="compact"></oj-text-area>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="moreinfoOkBtn" class="oj-button-sm" chroming="solid"
      disabled="[[ !$flow.variables.updateActionObj.p_more_info_type || !$flow.variables.responseComments ]]"
      on-oj-action="[[$listeners.moreinfoOkBtnAction]]">Ok</oj-button>
    <oj-button id="moreinfoCancelBtn" class="oj-button-sm" chroming="solid" on-oj-action="[[$listeners.moreinfoCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Approver More Information (RPA) ==================== -->
<oj-dialog dialog-title="Approver More Information" id="rpaDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="overflow: hidden;" drag-affordance="title-bar">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="rpaValidationGroup" valid="{{ $variables.pcs_rpa_validateForm }}">
      <oj-form-layout id="rpaFormLayout" label-edge="start" label-width="40%">
        <oj-select-single id="rpaApprover" label-hint="More Info. Approver" item-text="person_name" required="true"
          value="{{ $variables.lvRowId }}" user-assistance-density="compact"
          data="[[ $variables.getPreviousApprovalListSDP ]]" on-value-item-changed="[[$listeners.rpaApproverValueItem]]">
          <template slot="collectionTemplate" data-oj-as="collection">
            <oj-table id="rpaApproverTable" scroll-policy="loadMoreOnScroll" class="oj-select-results" display="grid"
              columns='[{"headerText":"Approver Role","field":"approval_role_name"},{"headerText":"Level","field":"approver_level"},{"headerText":"Person Number","field":"person_number"},{"headerText":"More Info. Approver","field":"person_name"}]'
              on-oj-row-action="[[collection.handleRowAction]]" data="[[collection.data]]"
              selected.row="[[collection.selected]]" current-row="{{collection.currentRow}}" selection-mode.row="single"></oj-table>
          </template>
        </oj-select-single>
        <oj-input-text id="rpaCmt" label-hint="Approver Comments" placeholder="Approver Comments" required="true"
          user-assistance-density="compact" value="{{ $flow.variables.responseComments }}"></oj-input-text>
      </oj-form-layout>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="rpaOkBtn" disabled="[[ !$flow.variables.responseComments ]]" on-oj-action="[[$listeners.rpaOkBtnAction]]">Ok</oj-button>
    <oj-button id="rpaCancelBtn" on-oj-action="[[$listeners.rpaCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Approver Response (status RPA) ==================== -->
<oj-dialog dialog-title="Approver Response" id="apprResponseDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="overflow: hidden;">
  <div slot="body" style="margin-top: 1rem;">
    <oj-validation-group id="apprResponseValidationGroup" valid="{{ $variables.pcs_rpa_ok_validateForm }}">
      <oj-input-text id="apprResponseCmt" label-hint="Comments" placeholder="Comments" required="true"
        user-assistance-density="compact" value="{{ $flow.variables.responseComments }}"></oj-input-text>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="apprResponseOkBtn" disabled="[[ !$flow.variables.responseComments ]]" on-oj-action="[[$listeners.apprResponseOkBtnAction]]">Ok</oj-button>
    <oj-button id="apprResponseCancelBtn" on-oj-action="[[$listeners.apprResponseCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>

<!-- ==================== Cancel Request ==================== -->
<oj-dialog dialog-title="Cancel" id="cancelDialog" style="overflow: hidden;">
  <div slot="body" style="padding-top: 25px;">
    <oj-validation-group id="cancelValidationGroup" valid="{{ $variables.pcs_can_validateForm }}">
      <p id="cancelDialogText">Are you sure you want to cancel?</p>
      <oj-text-area id="cancelCmt" label-hint="Comments" value="{{ $variables.commentValue }}" rows="4"
        placeholder="Please enter the comments" required="true"></oj-text-area>
    </oj-validation-group>
  </div>
  <div slot="footer">
    <oj-button id="cancelOkBtn" disabled="[[ !$variables.commentValue || $variables.commentValue.trim() === '' ]]"
      on-oj-action="[[$listeners.cancelOkBtnAction]]">Ok</oj-button>
    <oj-button id="cancelCancelBtn" on-oj-action="[[$listeners.cancelCancelBtnAction]]">Cancel</oj-button>
  </div>
</oj-dialog>
```
CIC used `validateForm3`…`validateForm8` as group ids; the framework uses descriptive ids
(`<action>ValidationGroup`) – same behaviour, readable. Role variants (`approve<Role>Dialog`) copy the
approve dialog and add the role's extra fields.

---

## 6. Event listeners (page JSON)

Dialog flows use **separate Open, Ok and Cancel chains**. Open = dispatcher handler (§3).

| Listener | Chain | Params |
|---|---|---|
| `<pageId>SpSecondaryAction` | `AdvancedCreateAndEditPageTemplateSpSecondaryActionChain` | `event`, `secondaryItem` and `actionId` = `"{{ $event.detail.secondaryItem }}"` |
| `submitOkBtnAction` | `onClickSubmitOk` | `event` |
| `submitCancelBtnAction` | `onClickCancelSubmitAC` | – |
| `approveOkBtnAction` | `onPCSApproveOk` | `event` |
| `approveCancelBtnAction` | `approveCancelAC` | – |
| `rejectOkBtnAction` | `onPCSRejectOk` | `event` |
| `rejectCancelBtnAction` | `rejectCancelAC` | – |
| `withdrawOkBtnAction` | `onPCSWithDrawOk` | `event` |
| `withdrawCancelBtnAction` | `withdrawCancelAC` | – |
| `reassignOkBtnAction` | `onPCSReassingOk` | `event` |
| `reassignCancelBtnAction` | `reassignCancelAC` | – |
| `moreinfoOkBtnAction` | `onPCSEmpMoreinfOk` | `event` |
| `moreinfoCancelBtnAction` | `moreinfoCancelAC` | – |
| `rpaOkBtnAction` | `onPCSApprovMoreinfoOk` | `event` |
| `rpaCancelBtnAction` | `rpaCancelAC` | – |
| `apprResponseOkBtnAction` | `onPCSRPA_ResponseOk` | `event` |
| `apprResponseCancelBtnAction` | `apprResponseCancelAC` | – |
| `cancelOkBtnAction` | `onPCSCancelOkBtn` | `event` |
| `cancelCancelBtnAction` | `cancelCancelAC` | – |

```json
"approveOkBtnAction": { "chains": [ { "chain": "onPCSApproveOk", "parameters": { "event": "{{ $event }}" } } ] },
"approveCancelBtnAction": { "chains": [ { "chain": "approveCancelAC" } ] }
```

---

## 7. Cancel chain (one per dialog – same body, own dialog id)

```js
define(['vb/action/actionChain', 'vb/action/actions'], (ActionChain, Actions) => {
  'use strict';
  class approveCancelAC extends ActionChain {
    async run(context) {
      const { $flow } = context;
      try {
        await Actions.callComponentMethod(context, { selector: '#approveDialog', method: 'close' });
      } catch (error) {
        console.error('approveCancelAC', error);
      } finally {
        await Actions.resetVariables(context, { variables: ['$flow.variables.responseComments'] });
      }
    }
  }
  return approveCancelAC;
});
```
`cancelCancelAC` resets `$variables.commentValue`; `moreinfoCancelAC` also resets
`$flow.variables.updateActionObj.p_more_info_type`; `rpaCancelAC` also resets `$variables.lvRowId`.

---

## 8. Ok chains

Shared shape of every Ok chain:
```
try
  showMessages on the dialog validation group → invalid ⇒ notify "Please fill all required fields", return
  open #loadingDialog
  <action steps – table §8.0>
  success ⇒ confirmation notification → end (§8.9)
catch ⇒ error notification (persist for approve / reject)
finally ⇒ close #loadingDialog, close own dialog, reset $flow.variables.responseComments
```

### 8.0 Action table
| Ok chain | Pre-check | `p_action_code` | Step 1 | Step 2 | Success test | End |
|---|---|---|---|---|---|---|
| `onClickSubmitOk` | – | – | encrypt header id → `<pcsSubmitEndpoint>` header `P_TRANSACTION_ID`, body `pCSSubmitBody` (`p_type` INITIAL / MORE_INFO when RIA, `p_action_id` empty) | – | `P_HTTP_STATUS == 201` | navigateBack |
| `onPCSApproveOk` | `saveHeaderSubmit === true` (+ role attachment if the app has one) | `APPROVE` | `<approvalUpdateEndpoint>` body `{payload: enc(updateActionObj)}` | `<opaOutcomeEndpoint>` headers `P_COMMENT`, `P_OUTCOME: APPROVE`, `P_TASK_ID` (enc taskId) | `P_ERROR_CODE 'S'`, then `P_HTTP_STATUS == 200` | close window 3 s |
| `onPCSRejectOk` | – | `REJECT` | approval update | OPA outcome `REJECT` | same | close window 3 s |
| `onPCSWithDrawOk` | – | `WITHDRAW` | approval update | `<opaStopEndpoint>` headers `P_INSTANCE_ID` (enc `p_instance_number`), `P_REASON` (comment or `User withdrawn`) | `'S'`, then `ok` | navigateBack |
| `onPCSReassingOk` | – | `REASSIGN` | approval update | `<opaReassignEndpoint>` header `P_INSTANCE_ID` (enc) | `'S'`, then `ok` | close window 3 s |
| `onPCSEmpMoreinfOk` | – | `MOREINFO` (+ `p_more_info_type`) | approval update | OPA stop | `'S'`, then `ok` | close window 3 s |
| `onPCSApprovMoreinfoOk` | – | `RPA` (+ `p_more_info_type = 'RPA_DIRECT'`, `p_to_person_id` as String) | approval update | OPA stop (timeout tolerated → info, continue) → PCS submit with `pCSSubmitBody` | `'S'`, then `201` | close window 3 s |
| `onPCSRPA_ResponseOk` | – | `RPA_RESPONSE` | approval update | OPA stop → PCS submit | `'S'`, then `201` | close window 3 s |
| `onPCSCancelOkBtn` | – | – | `<cancelEndpoint>` headers `x-session-id` (enc header id), `x-session-user` (enc user), `p_cmd` (comment) | if `PEN`: OPA stop | `p_err_code 'S'` | taskId ? close window : navigateBack |

### 8.1 `pCSSubmitBody` (submit, RPA, RPA response)
```js
const pCSSubmitBody = {
  p_process_name:     $flow.variables.submitPCSPayload.processName,
  p_appr_process:     $variables.submitProcessCode || $constants.apprProcess,
  p_person_id:        $application.variables.isEmployee ? $application.variables.empTypeVar.person_id
                                                         : $application.variables.supTypeVar.user_id,
  p_action_id:        $flow.variables.updateActionObj.p_action_id || '',
  p_type:             $variables.<hdrVar>.status_code === 'RIA' ? 'MORE_INFO' : 'INITIAL',
  p_trx_id:           String($variables.pRawHeaderId),
  p_PACKAGE_CALL:     $flow.variables.submitPCSPayload.callSubmitPackage,
  applicationName:    $flow.variables.submitPCSPayload.applicationName,
  applicationVersion: $flow.variables.submitPCSPayload.applicationVersion,
};
```

### 8.2 `onClickSubmitOk` (full)
```js
define(['vb/action/actionChain', 'vb/action/actions'], (ActionChain, Actions) => {
  'use strict';
  class onClickSubmitOk extends ActionChain {
    async run(context, { event }) {
      const { $application, $flow, $constants, $variables } = context;
      try {
        await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' });

        const pCSSubmitBody = { /* §8.1 */ };
        const encTrx = await Actions.callChain(context, {
          chain: 'application:encryptAC', params: { rawData: String($variables.pRawHeaderId) },
        });
        const response = await Actions.callRest(context, {
          endpoint: '<ExtensionID>:ORDS/<pcsSubmitEndpoint>',
          headers: { 'P_TRANSACTION_ID': encTrx },
          body: pCSSubmitBody,
        });
        const status = Number(response?.body?.P_HTTP_STATUS ?? response?.body?.p_http_status);
        if (!response.ok || status !== 201) {
          throw new Error(response?.body?.P_ERROR_MESSAGE || response?.body?.P_ERR_MSG || 'Submit failed');
        }
        await Actions.fireNotificationEvent(context, {
          summary: 'Request Submitted Successfully', type: 'confirmation', displayMode: 'transient',
        });
        await Actions.navigateBack(context, {});
      } catch (error) {
        console.error('onClickSubmitOk', error);
        await Actions.fireNotificationEvent(context, {
          summary: 'Submit Error: ' + (error.message || 'Please contact administrator.'), type: 'error', displayMode: 'persist',
        });
      } finally {
        try { await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' }); } catch (e) { /* closed */ }
        try { await Actions.callComponentMethod(context, { selector: '#submitDialog', method: 'close' }); } catch (e) { /* closed */ }
      }
    }
  }
  return onClickSubmitOk;
});
```
⚠ Not in the CIC sample (R18 §8.3) – built from the RPA submit step. Confirm endpoint, header and
`p_type` values in the checklist.

### 8.3 `onPCSApproveOk` (full – reject differs only in §8.0 row)
```js
define(['vb/action/actionChain', 'vb/action/actions'], (ActionChain, Actions) => {
  'use strict';
  class onPCSApproveOk extends ActionChain {
    async run(context, { event }) {
      const { $application, $flow, $constants, $variables } = context;
      try {
        await Actions.callComponentMethod(context, { selector: '#approveValidationGroup', method: 'showMessages' });
        if ($variables.pcs_app_validateForm !== 'valid') {
          await Actions.fireNotificationEvent(context, {
            summary: 'Validation Failed', message: 'Please fill all required fields', type: 'error', displayMode: 'transient',
          });
          return;
        }
        const saved = await Actions.callChain(context, { chain: 'saveHeaderSubmit' });
        if (saved !== true) { return; }

        await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'open' });

        $flow.variables.updateActionObj.p_comments = $flow.variables.responseComments || '-';
        $flow.variables.updateActionObj.p_action_code = 'APPROVE';
        $variables.encryptedBody.payload = await Actions.callChain(context, {
          chain: 'application:encryptAC', params: { rawData: $flow.variables.updateActionObj },
        });
        const response = await Actions.callRest(context, {
          endpoint: '<ExtensionID>:ORDS/<approvalUpdateEndpoint>', body: $variables.encryptedBody,
        });
        const errorCode = response?.body?.P_ERROR_CODE || response?.body?.p_error_code;
        if (errorCode !== 'S') {
          throw new Error(response?.body?.P_ERROR_MSG || 'Approval update failed');
        }

        const encTaskId = await Actions.callChain(context, {
          chain: 'application:encryptAC', params: { rawData: $variables.taskId },
        });
        const response2 = await Actions.callRest(context, {
          endpoint: '<ExtensionID>:ORDS/<opaOutcomeEndpoint>',
          headers: { 'P_COMMENT': $flow.variables.responseComments || '-', 'P_OUTCOME': 'APPROVE', 'P_TASK_ID': encTaskId },
        });
        const status = Number(response2?.body?.P_HTTP_STATUS ?? response2?.body?.p_http_status);
        if (status !== 200) {
          throw new Error(response2?.body?.P_ERROR_MESSAGE || response2?.body?.p_error_message || 'Task outcome failed');
        }
        await Actions.fireNotificationEvent(context, {
          summary: 'Request Approved Successfully', type: 'confirmation', displayMode: 'transient',
        });
        setTimeout(() => { window.close(); }, 3000);
      } catch (error) {
        console.error('onPCSApproveOk', error);
        await Actions.fireNotificationEvent(context, {
          summary: 'Approval Error: ' + (error.message || 'Please contact administrator.'), type: 'error', displayMode: 'persist',
        });
      } finally {
        try { await Actions.callComponentMethod(context, { selector: '#loadingDialog', method: 'close' }); } catch (e) { /* closed */ }
        try { await Actions.callComponentMethod(context, { selector: '#approveDialog', method: 'close' }); } catch (e) { /* closed */ }
        await Actions.resetVariables(context, { variables: ['$flow.variables.responseComments'] });
      }
    }
  }
  return onPCSApproveOk;
});
```
`onPCSRejectOk`: group `#rejectValidationGroup` / `pcs_rej_validateForm`, no `saveHeaderSubmit`
pre-check, `p_action_code` and `P_OUTCOME` = `REJECT`, message "Request Rejected Successfully",
dialog `#rejectDialog`.

### 8.4 `onPCSWithDrawOk` (OPA-stop pattern – reassign / more-info use the same shape)
```js
// inside try, after validation + loading:
$flow.variables.updateActionObj.p_comments = $flow.variables.responseComments || '-';
$flow.variables.updateActionObj.p_action_code = 'WITHDRAW';
$variables.encryptedBody.payload = await Actions.callChain(context, {
  chain: 'application:encryptAC', params: { rawData: $flow.variables.updateActionObj },
});
const response = await Actions.callRest(context, {
  endpoint: '<ExtensionID>:ORDS/<approvalUpdateEndpoint>', body: $variables.encryptedBody,
});
if ((response?.body?.P_ERROR_CODE || response?.body?.p_error_code) !== 'S') {
  throw new Error(response?.body?.P_ERROR_MSG || 'Approval update failed');
}
const encInst = await Actions.callChain(context, {
  chain: 'application:encryptAC', params: { rawData: $flow.variables.updateActionObj.p_instance_number },
});
const opaResponse = await Actions.callRest(context, {
  endpoint: '<ExtensionID>:ORDS/<opaStopEndpoint>',
  headers: { 'P_INSTANCE_ID': encInst, 'P_REASON': $flow.variables.responseComments || 'User withdrawn' },
});
if (!opaResponse.ok) {
  throw new Error(opaResponse?.body?.P_ERROR_MESSAGE || 'Process stop failed');
}
await Actions.fireNotificationEvent(context, { summary: 'Request withdrawn successfully.', type: 'confirmation' });
await Actions.navigateBack(context, {});
```
- `onPCSReassingOk`: `p_action_code = 'REASSIGN'`, endpoint `<opaReassignEndpoint>`, header `P_INSTANCE_ID`, end = close window.
- `onPCSEmpMoreinfOk`: `p_action_code = 'MOREINFO'`, OPA stop, end = close window.

### 8.5 `onPCSApprovMoreinfoOk` / `onPCSRPA_ResponseOk` (stop + resubmit)
1. Approval update with `RPA` (`p_more_info_type = 'RPA_DIRECT'`) or `RPA_RESPONSE`.
2. OPA stop – a timeout is tolerated: info notification "Process stop taking longer – continuing", go on.
3. Build `pCSSubmitBody` (§8.1), encrypt header id, `<pcsSubmitEndpoint>` header `P_TRANSACTION_ID`.
4. `P_HTTP_STATUS == 201` ⇒ "Request Submitted Successfully" → close window after 3 s.

### 8.6 `onPCSCancelOkBtn`
1. Encrypt header id and login user; `<cancelEndpoint>` headers `x-session-id`, `x-session-user`, `p_cmd: commentValue`.
2. `p_err_code === 'S'` else throw.
3. If status was `PEN`: OPA stop with encrypted `p_instance_number`.
4. "Request Cancel Successfully." → `taskId` ? close window 3 s : `navigateBack`.
5. finally: close loading + `#cancelDialog`, reset `commentValue`.

### 8.9 End of a final action
| Opened from | After success |
|---|---|
| Worklist / e-mail (`taskId` present) | notify, `setTimeout(() => window.close(), 3000)` |
| List page (no `taskId`) | notify, `navigateBack` |

---

## 9. Inputs to collect in the checklist before writing approval code

| # | Input | Example form (no real values) |
|---|---|---|
| 1 | Service connection id | `site_<App>Application` |
| 2 | Endpoint ids for §0 (common validation, PCS submit, approval update, OPA outcome, OPA stop, OPA reassign, cancel, return to creator) | `<ExtensionID>:ORDS/post<Name>` |
| 3 | `apprProcess` code | constant name only |
| 4 | `submitPCSPayload` values | application name / version / process name / callSubmitPackage |
| 5 | Status list (codes or ids → label, editable yes / no) | §1 table |
| 6 | Which actions the app uses (withdraw, reassign, more info, RPA, cancel, return to creator) | tick list |
| 7 | Role codes with special dialogs or pre-checks | e.g. none |
| 8 | `updateApproavalAction` chain – copy the app's chain or generate from the R18 §7.3 contract | – |
| 9 | Approval history flow present in the app (`approvalhistory`) | yes / no |
| 10 | Header columns for audit (`created_by`, `creation_date`, …) | from the table |

If any item is missing: write Save / Save and Close / About only, list the gap, and wait.

---

## 10. Self-check
- [ ] Every action dialog has an id, a validation group, an Ok and a Cancel listener → separate chains.
- [ ] Dispatcher `run` = switch only; every handler path closes `#loadingDialog` (finally).
- [ ] `updateApproavalAction` returns a boolean; compared with `=== true`.
- [ ] All ids sent to ORDS are encrypted fresh per call through `application:encryptAC` with `{ rawData }`; ids passed as String.
- [ ] No endpoint URL, host, token, auth code or e-mail in code comments or .md.
- [ ] No `if (true)` blocks, no step-by-step `console.log` from the sample.
- [ ] Final action end follows §8.9.

## Changelog
- 2026-12-08 – FINAL v1: toolbar, dispatcher, all action dialogs, listeners, Cancel chain, Ok chains (submit, approve, reject, withdraw, reassign, more info, RPA, RPA response, cancel) from CIC base code v1 / v4; placeholders only.
