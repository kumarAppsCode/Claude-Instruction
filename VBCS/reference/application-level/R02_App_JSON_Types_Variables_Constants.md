# R02 – Application JSON (types, variables, constants, listeners) – v3

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** v3 (user-approved corrections 2026-12-08)

**Level:** Application · **Configured at:** Application → JSON · **Technology:** VBCS / Fusion VBS

## Purpose
Baseline JSON that is about 96 % identical in every application.

## How the application JSON is generated (v3)
1. The user gives the application JSON sample from the new app, e.g.:
```json
{
  "id": "smacapp",
  "urlId": "x-smacapp",
  "description": "An App UI",
  "defaultFlow": "main",
  "events": {},
  "types": {},
  "variables": {},
  "eventListeners": {},
  "unifiedAppSettings": {
    "displayName": "smacapp"
  },
  "security": {}
}
```
2. Claude keeps `id`, `urlId`, `description`, `defaultFlow`, `events`, `unifiedAppSettings`, `security` **exactly as given**, and fills `types`, `variables`, `eventListeners`, `constants`, `interface` from the baseline below.
3. `@decorators` use the user's Extension ID / service and login endpoint names: `"service": "<ExtensionID>:<serviceName>"`, `"endpoint": "<endpointName>"`.
4. The full generated JSON is shown in the checklist (Section 1 / 5) for review before code generation.

## Keep unchanged
`commonValidateonlyLetter`, `empTypeVar`, `isEmployee`, `isSupplier`, `loginGuid`, `supTypeVar`, `userLogin`; constants `appType`, `commonValidation*`, `mailValidation`, `normalValidation`, `phoneValidation`, `secretKey`, `time`, `unit`; listeners `vbAfterNavigate`, `vbEnter`.

## v3 decisions
| Item | Rule |
|---|---|
| `appType` | default **`LOCAL_DEV`** (`input: fromCaller`, enum LOCAL_DEV / DEV / UAT / LIVE) |
| `secretKey` | default **`WelcomeIND4@apps`** (user-approved exception to the masking rule) |
| `developerUser` | **removed** – not used |
| `userLogin` | developer hard-codes his GUID for LOCAL_DEV (placeholder `<DEVELOPER_GUID>` in this file) |
| `loginGuid` | LOCAL_DEV → `userLogin`; DEV / UAT / LIVE → `$application.user.guId` (set by `loginInfoAC`, R03) |
| `authCode`, `authCodeAttach` | **optional** – not in the baseline JSON. Add only if the user asks (block below) |

Optional block (only on request):
```json
"authCode": {
  "type": "string",
  "defaultValue": "<MASKED>"
},
"authCodeAttach": {
  "type": "string",
  "defaultValue": "<MASKED>"
}
```

## Change per application
`id`, `urlId`, `unifiedAppSettings.displayName` (from the user's sample); the two `@decorators` (`endpoint`, `service`); `empType` / `supType` field lists (from the login endpoint responses); `userLogin`.

## Rules
- Constants format: `{ "name": { "type": "...", "defaultValue": ... } }` (never a bare array).
- No comments in JSON.

## Known observations
- `mailValidation` message says 25 characters but `max` is 50; `phoneValidation` message says 20 but `max` is 15.
- `secretKey` is a client-side constant (obfuscation only).

## Code (SAMPLE, v3 corrections applied)
**Source file:** `1_WebAppJson.json`

```json
{
  "id": "cicsupplierinvoice",
  "urlId": "x-CICSupplierInvoice",
  "description": "An App UI",
  "defaultFlow": "main",
  "events": {},
  "types": {
    "@decorators.empType": {
      "endpoint": "getCicLoginEmp2",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.supType": {
      "endpoint": "getLoginSup",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "empType": {
      "action": "string",
      "action_reason": "any",
      "applicant_number": "any",
      "arabic_first_name": "string",
      "arabic_full_name": "string",
      "arabic_last_name": "string",
      "arabic_second_name": "string",
      "arabic_third_name": "string",
      "assignment_category": "any",
      "assignment_emp_number": "string",
      "assignment_id": "number",
      "assignment_number": "string",
      "assignment_status": "string",
      "branch": "any",
      "business_group_id": "number",
      "car_provided": "any",
      "created_by": "string",
      "creation_date": "string",
      "date_of_birth": "string",
      "date_start": "string",
      "department_id": "any",
      "department_name": "any",
      "directorate": "any",
      "display_name": "string",
      "division": "any",
      "effective_end_date": "string",
      "effective_start_date": "string",
      "email_address": "string",
      "emp_region": "any",
      "employee_category": "any",
      "first_name": "string",
      "frequency": "any",
      "full_name": "string",
      "gender": "string",
      "grade_id": "any",
      "grade_name": "any",
      "home_phone_number": "any",
      "house_provided": "any",
      "identification_number": "any",
      "job_group": "any",
      "job_id": "any",
      "job_name": "any",
      "last_name": "string",
      "last_update_date": "string",
      "last_updated_by": "string",
      "location_id": "number",
      "location_name": "string",
      "manpower_registration_planning": "any",
      "meal_allowance": "any",
      "middle_name": "string",
      "nama_experience": "number",
      "name_title": "string",
      "original_hire_date": "any",
      "paew_old_employee_number": "any",
      "paw_employee": "string",
      "person_id": "number",
      "person_number": "string",
      "position_id": "any",
      "position_name": "any",
      "senior_directorate": "any",
      "source_rowid": "string",
      "supervisor_id": "number",
      "supervisor_name": "string",
      "total_experience": "number",
      "trx_source": "string",
      "user_guid": "string",
      "user_id": "number",
      "user_name": "string",
      "work_phone_number": "string",
      "work_phone_off_extension": "any",
      "working_pattern": "any"
    },
    "supType": {
      "active_flag": "string",
      "direct_po_access": "string",
      "email_address": "string",
      "end_date": "any",
      "last_update_date": "string",
      "operating_unit": "string",
      "party_id": "number",
      "person_id": "any",
      "source_rowid": "string",
      "start_date": "string",
      "supplier_phone": "string",
      "supplier_site_code": "string",
      "supplier_site_id": "number",
      "trx_source": "string",
      "user_guid": "string",
      "user_id": "number",
      "user_name": "string",
      "vat_expiry_date": "string",
      "vendor_end_date": "any",
      "vendor_id": "number",
      "vendor_name": "string",
      "vendor_number": "string",
      "vendor_type": "string"
    }
  },
  "variables": {
    "commonValidateonlyLetter": {
      "type": "object[]",
      "defaultValue": [
        {
          "type": "regExp",
          "options": {
            "pattern": "^[A-Za-z0-9 .]+$",
            "messageDetail": "Only English letters, numbers, spaces, and dots are allowed. Arabic, special characters, and new lines are not permitted."
          }
        }
      ],
      "uniqueItems": true
    },
    "empTypeVar": {
      "type": "empType"
    },
    "isEmployee": {
      "type": "boolean",
      "defaultValue": false
    },
    "isSupplier": {
      "type": "boolean",
      "defaultValue": false
    },
    "loginGuid": {
      "type": "string"
    },
    "supTypeVar": {
      "type": "supType"
    },
    "userLogin": {
      "type": "string",
      "defaultValue": "<DEVELOPER_GUID>"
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
    },
    "vbEnter": {
      "chains": []
    }
  },
  "unifiedAppSettings": {
    "displayName": "cicsupplierinvoice"
  },
  "security": {},
  "constants": {
    "appType": {
      "type": "string",
      "@dt": {
        "subtype": "enum",
        "valueOptions": {
          "values": [
            {
              "value": "LOCAL_DEV",
              "label": "LOCAL_DEV",
              "description": ""
            },
            {
              "value": "DEV",
              "label": "DEV",
              "description": ""
            },
            {
              "value": "LIVE",
              "label": "LIVE",
              "description": ""
            },
            {
              "value": "UAT",
              "label": "UAT",
              "description": ""
            }
          ]
        }
      },
      "defaultValue": "LOCAL_DEV",
      "input": "fromCaller"
    },
    "commonValidation": {
      "type": "object[]",
      "defaultValue": [
        {
          "type": "required",
          "options": {
            "messageSummary": "Required Field",
            "messageDetail": "This field is required"
          }
        },
        {
          "type": "regExp",
          "options": {
            "pattern": "^[a-zA-Z0-9\\-/_&]+$",
            "messageSummary": "Invalid Characters",
            "messageDetail": "Only letters, numbers, hyphen (-), slash (/), and underscore (_) are allowed"
          }
        },
        {
          "type": "length",
          "options": {
            "max": 30,
            "messageSummary": "Input too long",
            "messageDetail": "You can enter up to 30 characters only"
          }
        }
      ],
      "uniqueItems": true
    },
    "commonValidationChar": {
      "defaultValue": [
        {
          "type": "required",
          "options": {
            "messageSummary": "Required Field",
            "messageDetail": "This field is required"
          }
        },
        {
          "type": "regExp",
          "options": {
            "pattern": "^[a-zA-Z_]+$",
            "messageSummary": "Invalid Characters",
            "messageDetail": "Only letters and underscore (_) are allowed"
          }
        },
        {
          "type": "length",
          "options": {
            "max": 30,
            "messageSummary": "Input too long",
            "messageDetail": "You can enter up to 30 characters only"
          }
        }
      ],
      "uniqueItems": true,
      "type": "object[]"
    },
    "commonValidationCharEndUser": {
      "defaultValue": [
        {
          "type": "required",
          "options": {
            "messageSummary": "Required Field",
            "messageDetail": "This field is required"
          }
        },
        {
          "type": "regExp",
          "options": {
            "pattern": "^[a-zA-Z ]+$",
            "messageSummary": "Invalid Characters",
            "messageDetail": "Only letters and spaces are allowed"
          }
        },
        {
          "type": "length",
          "options": {
            "max": 30,
            "messageSummary": "Input too long",
            "messageDetail": "You can enter up to 30 characters only"
          }
        }
      ],
      "uniqueItems": true,
      "type": "object[]"
    },
    "mailValidation": {
      "type": "object[]",
      "defaultValue": [
        {
          "type": "regExp",
          "options": {
            "pattern": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
            "messageSummary": "Invalid Email",
            "messageDetail": "Please enter a valid email address (e.g., user@example.com)"
          }
        },
        {
          "type": "length",
          "options": {
            "max": 50,
            "messageSummary": "Email too long",
            "messageDetail": "Email address must be 25 characters or less"
          }
        }
      ]
    },
    "normalValidation": {
      "type": "object[]",
      "defaultValue": [
        {
          "type": "regExp",
          "options": {
            "pattern": "^[a-zA-Z0-9-]+$",
            "messageSummary": "Invalid Characters",
            "messageDetail": "Only letters, numbers, and hyphen (-) are allowed"
          }
        },
        {
          "type": "length",
          "options": {
            "max": 30,
            "messageSummary": "Input too long",
            "messageDetail": "You can enter up to 30 characters only"
          }
        }
      ]
    },
    "phoneValidation": {
      "type": "object[]",
      "defaultValue": [
        {
          "type": "regExp",
          "options": {
            "pattern": "^[+]?[0-9][0-9\\s\\-().]*$",
            "messageDetail": "Please enter a valid phone number"
          }
        },
        {
          "type": "length",
          "options": {
            "max": 15,
            "messageDetail": "You can enter up to 20 characters only"
          }
        }
      ]
    },
    "secretKey": {
      "type": "string",
      "defaultValue": "WelcomeIND4@apps"
    },
    "time": {
      "type": "number",
      "defaultValue": 60
    },
    "unit": {
      "type": "string",
      "defaultValue": "MINUTE"
    }
  },
  "interface": {
    "constants": {},
    "types": {}
  }
}
```

## Changelog
- 2026-12-08 – v3: generation from the user's application JSON sample; `appType` default `LOCAL_DEV`; `secretKey` default documented; `developerUser` removed; `authCode` / `authCodeAttach` moved to an optional block; `userLogin` placeholder `<DEVELOPER_GUID>`.
