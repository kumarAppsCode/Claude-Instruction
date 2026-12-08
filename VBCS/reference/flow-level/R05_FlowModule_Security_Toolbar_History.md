# R05 – Flow level: FlowModule JS, Flow JSON, flow listener

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Flow · **Configured at:** Flow → JavaScript (`FlowModule`, used as `$functions.*`), Flow → JSON, Flow → event listener `vbAfterNavigate` · **Technology:** VBCS / Fusion VBS (approval flow; the approval-history app lives in an OIC-hosted VB instance)

## Contents
| Item | Purpose |
|---|---|
| `initSecurity(enabled)` / `disableSecurity()` / `checkJavaScriptEnabled()` | Optional browser DevTools blocking. The flow listener calls `initSecurity(false)` (disabled) |
| `getToolBar(taskId, statusCode, cicType)`, `getApprovalToolBar`, `getNonApprovalToolBar`, `getToolBarNew` | Build the toolbar button set for the approval task by status |
| `historyJs(appType)` | Returns the approval-history application URL (masked here) |
| Flow JSON variables | `actionValidation`, `pcsSubmitBody`, `submitPCSPayload`, `updateActionObj`, `responseComments` |
| `vbAfterNavigateListener` | `await $functions.initSecurity(false);` |

## Per-application change
Process names / `applicationName`, `cicType` branches in the toolbars, history URL per environment, `updateActionObj` fields.

## Known observations
- `historyJs` returns the same URL for every environment (`appType` is ignored) – confirm.
- `pcsSubmitBody.applicationName` is `CICSupplierInvoide` (typo?) while `submitPCSPayload` uses `CICApplication`.
- The flow listener has no `try / catch`; wrap it per MAIN §7.1 (`initSecurity` currently only logs).

## SAMPLE – Flow JSON
**Source file:** `2_FlowModuleJson.Json`

```json
{
  "id": "main",
  "description": "Flow main",
  "defaultPage": "main-start_sup",
  "services": {},
  "types": {},
  "variables": {
     "actionValidation": {
      "type": {
        "isApproveFormValid": "string",
        "isRpaFormValid": "string",
        "isRpaResponseFormValid": "string",
        "rejectValidation": "string",
        "isRejectFormValid": "string",
        "rpaFormValid": "string",
        "rpaResponseValidation": "string",
        "rpaValidation": "string",
        "withdrawValidation": "string",
        "isWithdrawFormValid": "string",
        "reassignValidation": "string",
        "isReassignFormValid": "string",
        "moreInfoValidation": "string",
        "isMoreInfoFormValid": "string"

      },
      "defaultValue": {
        "rejectValidation": "reject-validation",
        "withdrawValidation": "withdraw-validation",
        "reassignValidation": "reassign-validation",
        "moreInfoValidation": "moreInfo-validation",
        "rpaFormValid": "rpa-validation",
        "rpaResponseValidation": "rparesponse-validation",
        "rpaValidation": "rpa-validation"
      }
    },
    "pcsSubmitBody": {
      "type": {
        "applicationName": "string",
        "applicationVersion": "string",
        "callSubmitPackage": "string",
        "processName": "string"
      },
      "defaultValue": {
        "callSubmitPackage": "NO",
        "applicationVersion": "1.1",
        "processName": "Process",
        "applicationName": "CICSupplierInvoide"
      }
    },
    "submitPCSPayload": {
      "type": {
        "applicationName": "string",
        "applicationVersion": "string",
        "callSubmitPackage": "string",
        "processName": "string"
      },
      "defaultValue": {
        "callSubmitPackage": "NO",
        "applicationName": "CICApplication",
        "applicationVersion": "1.0",
        "processName": "Process"
      }
    },
    "updateActionObj": {
      "type": {
        "p_action_id": "string",
        "p_action_user_email": "string",
        "p_action_code": "string",
        "p_comments": "string",
        "p_approver_idcs_id": "string",
        "p_from_person_email": "string",
        "p_to_person_id": "string",
        "p_appr_level": "string",
        "p_instance_number": "string",
        "p_more_info_type": "string",
        "p_trx_id": "string"
      }
    },
    "responseComments": {
      "type": "string"
    }

  },
  "eventListeners": {
    "vbAfterNavigate": {
      "chains": [
        {
          "parameters": {
            "event": "{{ $event }}"
          },
          "chain": "vbAfterNavigateListener"
        }
      ]
    }
  }
}
```

## SAMPLE – Flow listener `vbAfterNavigateListener.js`
**Source file:** `3_vbAfterNavigateListener.js`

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
      const { $flow, $application, $base, $extension, $constants, $variables, $functions } = context;


      const initSecurity = await $functions.initSecurity(false);
    }
  }

  return vbAfterNavigateListener;
});
```

## SAMPLE – `FlowModule.js` (URLs masked)
**Source file:** `1_FlowModule.js`

```javascript
define([], () => {
  'use strict';

  class FlowModule {

    // ============================================
    // SECURITY
    // ============================================

    /**
     * Initialize Security Function - VBCS-SAFE VERSION
     * @param {boolean} securityEnabled - Pass true to enable, false to disable
     * @returns {string} Empty string for action chain compatibility
     */
    initSecurity(securityEnabled) {
      
      // Check if security is disabled
      if (!securityEnabled) {
        console.log('🔓 Security script disabled');
        return '';
      }

      console.log('🔒 Security script enabled (VBCS-safe mode)');

      // ============================================
      // 1. CLEAR CONSOLE EVERY 30 SECONDS
      // ============================================
      setInterval(function() {
        try {
          console.clear();
          console.log('🔒 Console cleared - Security active');
        } catch (e) {
          // Ignore errors if console is already blocked
        }
      }, 30000); // 30 seconds = 30000ms

      // ============================================
      // 2. BLOCK CONSOLE METHODS (After initial setup)
      // ============================================
      // Give 1 second delay so first message shows, then block
      setTimeout(function() {
        const noop = function() {};
        console.log = noop;
        console.warn = noop;
        console.error = noop;
        console.info = noop;
        console.debug = noop;
        console.trace = noop;
        console.table = noop;
        console.dir = noop;
      }, 1000);

      // ============================================
      // 3. PREVENT RIGHT-CLICK CONTEXT MENU
      // ============================================
      document.addEventListener('contextmenu', function(event) {
        event.preventDefault();
        return false;
      });

      // ============================================
      // 4. PREVENT KEYBOARD SHORTCUTS
      // ============================================
      document.addEventListener('keydown', function(event) {
        // F12 - DevTools
        if (event.keyCode === 123) {
          event.preventDefault();
          return false;
        }
        
        // Ctrl+Shift+I (Inspect)
        // Ctrl+Shift+C (Element Picker)
        // Ctrl+Shift+J (Console)
        if (event.ctrlKey && event.shiftKey && 
            (event.keyCode === 73 || event.keyCode === 67 || event.keyCode === 74)) {
          event.preventDefault();
          return false;
        }
        
        // Ctrl+U (View Source)
        if (event.ctrlKey && event.keyCode === 85) {
          event.preventDefault();
          return false;
        }

        // Cmd+Option+I (Mac DevTools)
        if (event.metaKey && event.altKey && event.keyCode === 73) {
          event.preventDefault();
          return false;
        }

        // Cmd+Option+C (Mac Element Picker)
        if (event.metaKey && event.altKey && event.keyCode === 67) {
          event.preventDefault();
          return false;
        }

        // Cmd+Option+J (Mac Console)
        if (event.metaKey && event.altKey && event.keyCode === 74) {
          event.preventDefault();
          return false;
        }
      });

      // ============================================
      // 5. DETECT DEVTOOLS OPEN - OVERLAY WARNING (SAFE)
      // ============================================
      let overlayCreated = false;
      
      setInterval(function() {
        const widthThreshold = window.outerWidth - window.innerWidth > 160;
        const heightThreshold = window.outerHeight - window.innerHeight > 160;
        
        if (widthThreshold || heightThreshold) {
          // Create overlay instead of replacing body
          if (!overlayCreated) {
            const overlay = document.createElement('div');
            overlay.id = 'devtools-overlay';
            overlay.style.cssText = 
              'position: fixed; top: 0; left: 0; width: 100%; height: 100%; ' +
              'background: rgba(0,0,0,0.95); z-index: 999999; ' +
              'display: flex; align-items: center; justify-content: center;';
            
            overlay.innerHTML = 
              "<div style='padding: 50px; text-align: center; font-family: Arial, sans-serif; background: white; border-radius: 10px; max-width: 500px;'>" +
              "<h2 style='color: #d32f2f; margin-bottom: 20px;'>⚠️ Developer Tools Detected!</h2>" +
              "<p style='font-size: 16px; color: #555; margin-bottom: 20px;'>Please close Developer Tools to continue using this application.</p>" +
              "<p style='font-size: 14px; color: #999;'>Security Policy Enforcement</p>" +
              "</div>";
            
            document.body.appendChild(overlay);
            overlayCreated = true;
          }
        } else {
          // Remove overlay when DevTools closed
          if (overlayCreated) {
            const overlay = document.getElementById('devtools-overlay');
            if (overlay) {
              overlay.remove();
              overlayCreated = false;
            }
          }
        }
      }, 30000); // Check every 30 seconds

      // ============================================
      // 6. DEVTOOLS CONSOLE DETECTION TRICK
      // ============================================
      const devtools = /./;
      devtools.toString = function() {
        try {
          console.clear();
        } catch (e) {
          // Ignore if console already blocked
        }
      };
      console.log('%c', devtools);

      // ============================================
      // 7. JAVASCRIPT DISABLED DETECTION
      // ============================================
      const jsCheckDiv = document.createElement('div');
      jsCheckDiv.id = 'js-check';
      jsCheckDiv.style.display = 'none';
      jsCheckDiv.innerHTML = 
        "<noscript>" +
        "<meta http-equiv='refresh' content='0;url=/js-disabled-warning.html'>" +
        "</noscript>";
      
      // Only append if body exists
      if (document.body) {
        document.body.insertBefore(jsCheckDiv, document.body.firstChild);
      }
      
      // Remove the check div (proves JS is working)
      setTimeout(function() {
        const checkDiv = document.getElementById('js-check');
        if (checkDiv) {
          checkDiv.remove();
        }
      }, 100);

      // ============================================
      // 8. ❌ REMOVED - DO NOT BLOCK eval/Function
      // ============================================
      // These are REQUIRED by VBCS framework!
      // DO NOT uncomment the code below:
      /*
      window.eval = function() {
        throw new Error('eval is disabled for security');
      };
      window.Function = function() {
        throw new Error('Function constructor is disabled for security');
      };
      */

      // ============================================
      // 9. IMMEDIATE DEVTOOLS CHECK - OVERLAY (SAFE)
      // ============================================
      const widthCheck = window.outerWidth - window.innerWidth > 160;
      const heightCheck = window.outerHeight - window.innerHeight > 160;
      
      if (widthCheck || heightCheck) {
        const overlay = document.createElement('div');
        overlay.id = 'devtools-overlay';
        overlay.style.cssText = 
          'position: fixed; top: 0; left: 0; width: 100%; height: 100%; ' +
          'background: rgba(0,0,0,0.95); z-index: 999999; ' +
          'display: flex; align-items: center; justify-content: center;';
        
        overlay.innerHTML = 
          "<div style='padding: 50px; text-align: center; font-family: Arial, sans-serif; background: white; border-radius: 10px; max-width: 500px;'>" +
          "<h2 style='color: #d32f2f; margin-bottom: 20px;'>⚠️ Developer Tools Detected!</h2>" +
          "<p style='font-size: 16px; color: #555; margin-bottom: 20px;'>Please close Developer Tools to continue.</p>" +
          "<p style='font-size: 14px; color: #999;'>Security Policy Enforcement</p>" +
          "</div>";
        
        if (document.body) {
          document.body.appendChild(overlay);
          overlayCreated = true;
        }
      }

      // ============================================
      // 10. OPTIONAL: DEBUGGER LOOP (Uncomment to enable)
      // ============================================
      // WARNING: This makes debugging completely impossible
      // Uncomment below lines to enable continuous debugger
      /*
      setInterval(function() {
        debugger;
      }, 100);
      */

      return '';
    }

    /**
     * Disable Security (For Testing/Debugging)
     */
    disableSecurity() {
      console.log('🔓 Security manually disabled');
      // Restore console
      console.log = console.constructor.prototype.log;
      console.warn = console.constructor.prototype.warn;
      console.error = console.constructor.prototype.error;
      console.info = console.constructor.prototype.info;
      
      // Remove overlay if exists
      const overlay = document.getElementById('devtools-overlay');
      if (overlay) {
        overlay.remove();
      }
      
      return 'Security disabled';
    }

    /**
     * Check JavaScript Status
     */
    checkJavaScriptEnabled() {
      return {
        enabled: true,
        timestamp: new Date().toISOString(),
        message: 'JavaScript is running normally'
      };
    }

    // ============================================
    // TOOLBAR
    // ============================================

    /**
     * Get toolbar flag based on task ID, status code, and CIC type
     * @param {string} taskId
     * @param {string} statusCode
     * @param {string} cicType
     * @returns {string} flag
     */
    getToolBar(taskId, statusCode, cicType) {
      let flag = "FINAL";
      if (taskId !== undefined && taskId !== null) {
        // Task ID has value
        if (statusCode === "PEN") {
          flag = "PENDING";
        } else if (statusCode === "RPA") {
          flag = "RPA";
        } else {
          flag = "FINAL";
        }
      } else {
        // Task ID is null/undefined (no value)
        
        // SUPPLIER-SPECIFIC LOGIC
        if (statusCode === "DRA" && cicType === "SUPPLIER") {
          flag = "DRAFT_SUPPLIER";
        } else if (statusCode === "PEN" && cicType === "SUPPLIER") {
          flag = "WITHDRAW_SUPPLIER";
        }
        // EXISTING LOGIC (continues to work for non-SUPPLIER cases)
        else if (statusCode === "REJ" || statusCode === "DRA" || statusCode === "RIM" || statusCode === "RIA" || statusCode === "WRW" || statusCode === "WR") {
          flag = "DRAFT";
        } else if (statusCode === "PEN") {
          flag = "WITHDRAW";
        } else if (statusCode === "CAN") {
          flag = "FINAL";
        } else {
          flag = "FINAL";
        }
      }
  
      return flag;
    }


/**
 * Get toolbar buttons based on task ID, status code, CIC type, and app open by
 * @param {string} taskId - The task identifier (can be null/undefined)
 * @param {string} statusCode - Status code (DRA, PEN, REJ, RIM, RIA, WRW, WR, CAN, RPA)
 * @param {string} cicType - CIC type (SUPPLIER or other)
 * @param {string} appOpenBy - Application opened by (DEPARTMENT_EDIT, EMPLOYEE, SUPPLIER)
 * @return {array} Array of button objects with label, id, and icon
 */
// getToolBarNew123(taskId, statusCode, cicType, appOpenBy, roleCode) {
//   let buttons = [];
  
//   // SCENARIO 1: Task ID has value (approval workflow scenarios)
//   if (taskId !== undefined && taskId !== null) {
    
//     if (statusCode === "PEN") {
      
//       if (roleCode === "CIC_APP_AP_TEAM") {
//         // AP Team specific logic (No requireMoreInfo button)
//         buttons.push(
//           { label: "Approve", id: "approve", icon: "oj-ux-ico-check-circle" },
//           { label: "Reject", id: "reject", icon: "oj-ux-ico-close-circle" },
//           // { label: "Reassign", id: "reassign", icon: "oj-ux-ico-assign-to-me" },
//           { label: "Approver More Info", id: "apprMoreInfo", icon: "oj-ux-ico-app-info" },
//           { label: "Cancel", id: "cancelinfo", icon: "oj-ux-ico-cancel" },
//           { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//           { label: "About", id: "about", icon: "oj-ux-ico-information" }
//         );
//       } else {
//         // Logic for everyone else (Includes dynamic requireMoreInfo button)
//         buttons.push(
//           { label: "Approve", id: "approve", icon: "oj-ux-ico-check-circle" },
//           { label: "Reject", id: "reject", icon: "oj-ux-ico-close-circle" },
//           // { label: "Reassign", id: "reassign", icon: "oj-ux-ico-assign-to-me" },
//           { 
//             label: cicType === "SUPPLIER" ? "Supplier More Information" : "CIC Team Information", 
//             id: "requireMoreInfo", 
//             icon: "oj-ux-ico-request-information" 
//           },
//           { label: "Approver More Info", id: "apprMoreInfo", icon: "oj-ux-ico-app-info" },
//           { label: "Cancel", id: "cancelinfo", icon: "oj-ux-ico-cancel" },
//           { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//           { label: "About", id: "about", icon: "oj-ux-ico-information" }
//         );
//       }
      
//     }
//     else if (statusCode === "RPA") {
//       // RPA - Approver response scenario
//       buttons.push(
//         { label: "Approver Response", id: "apprResponseMoreInfo", icon: "oj-ux-ico-app-info" },
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "Attachment", id: "attachment", icon: "oj-ux-ico-attachment" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     } 
//     else {
//       // FINAL - Default for other statuses with taskId
//       buttons.push(
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
//   } 
  
//   // SCENARIO 2: Task ID is null/undefined (non-approval workflow scenarios)
//   else {
    
//     // NEW LOGIC: Handle appOpenBy scenarios for PENDING status
//     if (statusCode === "PEN" && appOpenBy === "DEPARTMENT_EDIT") {
//       // DEPARTMENT viewing PENDING - Read-only view
//       buttons.push(
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
//     else if (statusCode === "PEN" && (appOpenBy === "EMPLOYEE" || appOpenBy === "EMPLOYEE_EDIT")) {
//       // EMPLOYEE viewing PENDING - Can withdraw
//       buttons.push(
//         { label: "Withdraw", id: "withdraw", icon: "oj-ux-ico-withdraw-request" },
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
//     else if (statusCode === "PEN" && appOpenBy === "SUPPLIER") {
//       // SUPPLIER viewing PENDING (SUPPLIER_EDIT) - Can withdraw (minimal buttons)
//       buttons.push(
//         { label: "Withdraw", id: "withdraw", icon: "oj-ux-ico-withdraw-request" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
    
//     // SUPPLIER-SPECIFIC LOGIC for DRAFT status
//     else if (statusCode === "DRA" && cicType === "SUPPLIER") {
//       // DRAFT_SUPPLIER - Can submit
//       buttons.push(
//         { label: "Submit", id: "Submit", icon: "oj-ux-ico-page-success" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     } 
//     else if (statusCode === "PEN" && cicType === "SUPPLIER") {
//       // WITHDRAW_SUPPLIER - Pending supplier request (legacy, now handled by appOpenBy)
//       buttons.push(
//         { label: "Withdraw", id: "withdraw", icon: "oj-ux-ico-withdraw-request" },
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
    
//     // STANDARD (NON-SUPPLIER) LOGIC
//     else if (statusCode === "REJ" || statusCode === "DRA" || statusCode === "RIM" || 
//              statusCode === "RIA" || statusCode === "WRW" || statusCode === "WR") {
//       // DRAFT - Editable states
//       buttons.push(
//         { label: "Submit", id: "Submit", icon: "oj-ux-ico-page-success" },
//         { label: "Save", id: "save", icon: "oj-ux-ico-save" },
//         { label: "Save & Close", id: "saveClose", icon: "oj-ux-ico-save-and-close" },
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     } 
//     else if (statusCode === "PEN") {
//       // WITHDRAW - Generic pending (fallback if appOpenBy not specified)
//       buttons.push(
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     } 
//     else if (statusCode === "CAN" && appOpenBy === "SUPPLIER") {
//       // CANCELLED - SUPPLIER sees only About
//       buttons.push(
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
//     else if (statusCode === "CAN") {
//       // CANCELLED - Others (EMPLOYEE, DEPARTMENT_EDIT) see History + About
//       buttons.push(
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     } 
//     else {
//       // FINAL - All other statuses
//       buttons.push(
//         { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
//         { label: "About", id: "about", icon: "oj-ux-ico-information" }
//       );
//     }
//   }
  
//   return buttons;
// }

// 1. Helper for Approval Workflow (Task ID exists)
getApprovalToolBar(statusCode, cicType, roleCode, roleName) {
  let buttons = [];
  
  if (statusCode === "PEN") {

    // if (roleCode === "CIC_APP_AP_TEAM"){
    //         if (roleName?.toLowerCase().includes("muscat")) {
    //             buttons.push({
    //                 label: "Approve",
    //                 id: "approve",
    //                 icon: "oj-ux-ico-check-circle"
    //             });
    //         }else{
    //           //Not Muscat Region 
    //         }
    // }else{
      // Non AP Team
        buttons.push(
          { label: "Approve", id: "approve", icon: "oj-ux-ico-check-circle" },
          // { label: "Reject", id: "reject", icon: "oj-ux-ico-close-circle" }
        );
    // }
    
    // Conditionally include "More Info" if not AP Team
    if (roleCode !== "CIC_APP_AP_TEAM") {
      buttons.push({ 
        label: cicType === "SUPPLIER" ? "Supplier More Information" : "CIC Team More Information", 
        id: "requireMoreInfo", 
        icon: "oj-ux-ico-request-information" 
      });
    }
    
    buttons.push(
      { label: "Reassign", id: "reassign", icon: "oj-ux-ico-assign-to-me" },
      { label: "Approver More Info", id: "apprMoreInfo", icon: "oj-ux-ico-app-info" },
      { label: "Cancel", id: "cancelinfo", icon: "oj-ux-ico-cancel" },
      { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
      { label: "About", id: "about", icon: "oj-ux-ico-information" }
    );
  } else if (statusCode === "RPA") {
    buttons.push(
      { label: "Approver Response", id: "apprResponseMoreInfo", icon: "oj-ux-ico-app-info" },
      { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
      // { label: "Attachment", id: "attachment", icon: "oj-ux-ico-attachment" },
      { label: "About", id: "about", icon: "oj-ux-ico-information" }
    );
  } else {
    buttons.push(
      { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
      { label: "About", id: "about", icon: "oj-ux-ico-information" }
    );
  }
  
  return buttons;
}

// 2. Helper for Non-Approval Workflow (Task ID is null)
getNonApprovalToolBar(statusCode, cicType, appOpenBy, roleName) {
  let buttons = [];
  
  // Group all "PEN" conditions together to reduce complexity jumps
  if (statusCode === "PEN") {
    if (appOpenBy === "DEPARTMENT_EDIT") {
      buttons.push(
        { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    } else if (appOpenBy === "EMPLOYEE" || appOpenBy === "EMPLOYEE_EDIT") {
      buttons.push(
        { label: "Withdraw", id: "withdraw", icon: "oj-ux-ico-withdraw-request" },
        { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    } else if (appOpenBy === "SUPPLIER") {
      buttons.push(
        { label: "Withdraw", id: "withdraw", icon: "oj-ux-ico-withdraw-request" },
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    } else if (cicType === "SUPPLIER") {
      buttons.push(
        { label: "Withdraw", id: "withdraw", icon: "oj-ux-ico-withdraw-request" },
        // { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    } else {
      // Fallback for PEN
      buttons.push(
        { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    }
    
  } else if (statusCode === "DRA" && cicType === "SUPPLIER") {
    buttons.push(
      { label: "Submit", id: "Submit", icon: "oj-ux-ico-page-success" },
      { label: "About", id: "about", icon: "oj-ux-ico-information" }
    );
    
  // Use array .includes() to instantly remove 5 complexity points from the OR statements (||)
  } else if (["REJ", "DRA", "RIM", "RIA", "WRW", "WR"].includes(statusCode)) {
    buttons.push(
      { label: "Submit", id: "Submit", icon: "oj-ux-ico-page-success" },
      // { label: "Save", id: "save", icon: "oj-ux-ico-save" },
      // { label: "Save & Close", id: "saveClose", icon: "oj-ux-ico-save-and-close" },
      { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
      { label: "About", id: "about", icon: "oj-ux-ico-information" }
    );

      if (statusCode === "RIA"){
          buttons.push(
            { label: "Cancel", id: "cancelinfo", icon: "oj-ux-ico-cancel" },
          );
      }
  } else if (statusCode === "CAN") {
    if (appOpenBy === "SUPPLIER") {
      buttons.push(
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    } else {
      buttons.push(
        { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
        { label: "About", id: "about", icon: "oj-ux-ico-information" }
      );
    }
    
  } else {
    buttons.push(
      { label: "Approval History", id: "approvalHistory", icon: "oj-ux-ico-clock-history" },
      { label: "About", id: "about", icon: "oj-ux-ico-information" }
    );
  }
  
  return buttons;
}

// 3. Your Main Function (Now extremely clean!)
getToolBarNew(taskId, statusCode, cicType, appOpenBy, roleCode, roleName) {
   console.log("TT->"+taskId);
   console.log("TT->"+statusCode);
   console.log("TT->"+cicType); 
   console.log("TT->"+appOpenBy); 
   console.log("TT->"+roleCode);
    let buttons;
  if (taskId !== undefined && taskId !== null) {
    // Calling the helper method with 'this' assuming it's part of a class
    buttons= this.getApprovalToolBar(statusCode, cicType, roleCode, roleName);
  }else{
    buttons= this.getNonApprovalToolBar(statusCode, cicType, appOpenBy,roleName);
      if (cicType === "SUPPLIER") {
        buttons = buttons.filter(btn => btn.id !== "approvalHistory");
      }
  }

  return buttons;

}

    // ============================================
    // HISTORY
    // ============================================

    /**
     * Get approval history URL based on app type
     * @param {string} appType
     * @returns {string} url
     */
    historyJs(appType) {
      let url;
      if (appType === "LOCAL_DEV" || appType === "DEV") {
        url = "<APPROVAL_HISTORY_APP_URL>";
      } else if (appType === "UAT") {
        url = "<APPROVAL_HISTORY_APP_URL>";
      } else {
        url = "<APPROVAL_HISTORY_APP_URL>";
      }

      return url;
    }



  }
  
  return FlowModule;
});
```

