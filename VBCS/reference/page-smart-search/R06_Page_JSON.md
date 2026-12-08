# R06 – Smart Search page JSON

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → JSON · **Technology:** VBCS / Fusion VBS

## Key variables (generic – keep names across applications)
| Variable | Type | Purpose |
|---|---|---|
| `searchObj` | object | Request: `in_limit`, `in_offset` (strings) and every `p_*` filter |
| `searchObjEnc` | `{ payload }` | Encrypted request body |
| `adpSearch` | ArrayDataProvider2 | Table data; update with `.data = …` |
| `vHasMoreRecords` | boolean | From `OUT_HAS_NEXT` (`'Y'`/`'N'`); disables Next |
| `paginationDisplay` | string | `(start-end of total items)` |
| `totalRecords` | number | Total from `OUT_TOTAL_COUNT` |
| `filterCriterion`, `searchContext`, `searchConfiguration` | Smart Search | Filter chips and configuration |
| `rowKey`, `rowKeyStatus` | any | Row key / status stored by the cancel Open chain |
| `currentRowId` | any | Row key stored by the delete Open chain |
| `postSearchVar` | object | Payload for process calls (e.g. `last_updated_by`) |
| `clobMessage` | string | Text for the pending-with and error dialogs |
| `about` | object | Audit info for the About dialog |
| `cancelCmd` | string | Command header for the cancel call |
| `downloadProgress`, `isExporting` | object / boolean | Export progress dialog (R11) |
| `searchPopup` | boolean | Drawer popup open state |

Constants: column definitions for table (`columnNameAdmin`, `columnNameSupplier`), export columns (`exportColumnName*`), LOV values, `smartSearchParmOrder`, `smartSearchPlaceHolder`.

## Per-application change
`searchObj` fields, types, SDPs / ADPs, columns, LOVs, filter definitions, listeners (one dedicated listener per button).

## Known observations
- `paginationDisplay` is typed `string` but Next / Prev write a number (R08).
- Leftover constants `columnName`, `columnRaw`, `columnNameAdmin_copy` are unused.
- Both status selects bind to `searchObj.p_status_id`.

## Code (SAMPLE, as uploaded)
**Source file:** `2_Search_Page_Json.Json`

```json
{
  "title": "Invoice Search",
  "description": "CIC Invoice Smart Search Page with comprehensive filtering and table display",
  "variables": {
    "cancelCmd": {
      "type": "string"
    },
"downloadProgress": {
    "type": {
      "status": "string",
      "percentage": "number",
      "currentChunk": "number",
      "totalChunks": "number",
      "processedRows": "number",
      "totalRows": "number"
    },
    "defaultValue": {
      "status": "Initializing...",
      "percentage": 0,
      "currentChunk": 0,
      "totalChunks": 0,
      "processedRows": 0,
      "totalRows": 0
    }
  },
    "getCicLovDocumentStatusListSDP": {
      "type": "vb/ServiceDataProvider",
      "defaultValue": {
        "endpoint": "site_CICSupplierInvoice:ORDS/getCicLovDocumentStatus",
        "keyAttributes": "document_collection_status",
        "itemsPath": "items",
        "responseType": "getCicLovDocumentStatusResponse",
        "transformsContext": {
          "vb-textFilterAttributes": [
            "document_collection_status"
          ]
        }
      }
    },
    "isExporting": {
    "type": "boolean",
    "defaultValue": false
  },
    "about": {
      "type": {
        "created_by": "string",
        "created_date": "string",
        "last_updated_by": "string",
        "last_updated_date": "string",
        "last_updated_login": "string"
      },
      "defaultValue": {
        "last_updated_login": "[[ $application.user.guId ]]"
      }
    },
    "adpSearch": {
      "type": "vb/ArrayDataProvider2",
      "defaultValue": {
        "itemType": "postSearch",
        "keyAttributes": "invoice_header_id"
      }
    },
    "clobMessage": {
      "type": "string"
    },
    "currentRowId": {
      "type": "any"
    },
    "filterCriterion": {
      "type": "any",
      "onValueChanged": {
        "chains": [
          {
            "parameters": {
              "event": "{{ $event }}"
            },
            "chain": "filterCriterionListener"
          }
        ]
      }
    },
    "getCicLovDepartmentListSDP": {
      "type": "vb/ServiceDataProvider",
      "defaultValue": {
        "keyAttributes": "department_id",
        "itemsPath": "items",
        "responseType": "getCicLovDepartmentResponse",
        "transformsContext": {
          "vb-textFilterAttributes": [
            "department_name"
          ]
        },
        "fetchChain": "getCicLovDepartmentFetch"
      }
    },
    "getEmployeeDetailListSDP": {
      "type": "vb/ServiceDataProvider",
      "defaultValue": {
        "keyAttributes": "email_address",
        "itemsPath": "items",
        "responseType": "getEmployeeDetailResponse",
        "transformsContext": {
          "vb-textFilterAttributes": [
            "names"
          ]
        },
        "fetchChain": "getEmployeeDetailFetch"
      }
    },
    "getPortalInvoiceStatusSDP": {
      "type": "vb/ServiceDataProvider",
      "defaultValue": {
        "keyAttributes": "lookup_value_code",
        "itemsPath": "items",
        "responseType": "getPortalLookupResponse2",
        "transformsContext": {
          "vb-textFilterAttributes": [
            "lookup_value_name"
          ]
        },
        "fetchChain": "getPortalLookupFetch2"
      }
    },
    "getPortalRegionListSDP": {
      "type": "vb/ServiceDataProvider",
      "defaultValue": {
        "keyAttributes": "lookup_value_name",
        "itemsPath": "items",
        "responseType": "getPortalLookupResponse3",
        "transformsContext": {
          "vb-textFilterAttributes": [
            "lookup_value_name"
          ]
        },
        "fetchChain": "getPortalLookupFetch3"
      }
    },
    "getPortalStatusSDP": {
      "type": "vb/ServiceDataProvider",
      "defaultValue": {
        "keyAttributes": "lookup_value_id",
        "itemsPath": "items",
        "responseType": "getPortalLookupResponse",
        "transformsContext": {
          "vb-textFilterAttributes": [
            "lookup_value_name"
          ]
        },
        "fetchChain": "getPortalLookupFetch"
      }
    },
    "postSearchVar": {
      "type": "postSearch"
    },
    "rowKey": {
      "type": "string"
    },
    "rowKeyStatus": {
      "type": "string"
    },
    "searchContext": {
      "type": "object",
      "defaultValue": {
        "$search": {
          "filters": {

            "RequestDateRangeFilter": {
              "label": "Request Date Range",
              "options": {
                "field": "request_date"
              }
            },
            "InvoiceDateRangeFilter": {
              "label": "Invoice Date Range",
              "options": {
                "field": "invoice_date"
              }
            },
            "StatusFilter": {
              "label": "Document Status",
              "options": {
                "optionsData": "[[ $page.variables.getPortalStatusSDP ]]",
                "optionsKeys": {
                  "label": "lookup_value_name",
                  "value": "lookup_value_id"
                }
              }
            },
            "InvoiceStatusFilter": {
              "label": "Invoice Status",
              "options": {
                "optionsData": "[[ $variables.getPortalInvoiceStatusSDP ]]",
                "optionsKeys": {
                  "label": "lookup_value_name",
                  "value": "lookup_value_code"
                }
              }
            },
            "getEmployeeDetailFilter": {
              "label": "Pending With",
              "options": {
                "optionsData": "[[ $variables.getCicLovDocumentStatusListSDP ]]",
                "optionsKeys": {
                  "label": "document_collection_status",
                  "value": "document_collection_status"
                }
              }
            },
            "getPortalRegionFilter": {
              "label": "Region",
              "options": {
                "optionsData": "[[ $variables.getPortalRegionListSDP ]]",
                "optionsKeys": {
                  "label": "lookup_value_name",
                  "value": "lookup_value_name"
                }
              }
            }

          }
        }
      }
    },
    "searchConfiguration": {
      "type": "oj-sp/smart-search/strategies/JsonSearchConfigProviderFactory",
      "defaultValue": {
        "url": "[[ $application.path + 'resources/data/cicsearchconfig.json' ]]"
      }
    },
    "searchObj": {
      "type": {
        "in_limit": "string",
        "in_offset": "string",
        "p_created_by": "string",
        "p_department_id": "number",
        "p_keyword": "string",
        "p_from_request_date": "string",
        "p_to_request_date": "string",
        "p_from_invoice_date": "string",
        "p_to_invoice_date": "string",
        "p_supplier_id": "string",
        "p_po_header_id": "string",
        "p_invoice_no": "string",
        "p_document_collection_status": "string",
        "p_region": "string",
        "p_pending_with": "string",
        "p_status_id": "string"

      },
      "defaultValue": {
        "in_limit": "15",
        "in_offset": "0",
        "p_keyword": "",
        "p_from_request_date": "",
        "p_to_request_date": "",
        "p_from_invoice_date": "",
        "p_to_invoice_date": "",
        "p_supplier_id": "",
        "p_po_header_id": "",
        "p_invoice_no": "",
        "p_document_collection_status": "",
        "p_region": "",
        "p_pending_with": "",
        "p_status_id": ""
      }
    },
    "searchObjEnc": {
      "type": {
        "payload": "string"
      }
    },
    "searchPopup": {
      "type": "boolean",
      "defaultValue": false
    },
    "totalRecords": {
      "type": "number",
      "defaultValue": 0
    },
    "paginationDisplay": {
      "type": "string",
      "defaultValue": "Page 1 • 0-0 of 0 records"
    },
    "vHasMoreRecords": {
      "type": "boolean",
      "defaultValue": false
    }

  },
  "metadata": {},
  "types": {
    "@decorators.getCicLovDepartmentResponse": {
      "endpoint": "getCicLovDepartment",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.getCicLovDocumentStatusResponse": {
      "endpoint": "getCicLovDocumentStatus",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.getEmployeeDetailResponse": {
      "endpoint": "getEmployeeDetail",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.getPortalLookupResponse": {
      "endpoint": "getPortalLookup",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.getPortalLookupResponse2": {
      "endpoint": "getPortalLookup",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.getPortalLookupResponse3": {
      "endpoint": "getPortalLookup",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "@decorators.InvoiceHeaderType": {
      "endpoint": "searchInvoiceHeaders",
      "service": "InvoiceService",
      "path": "response"
    },
    "@decorators.postSearch": {
      "endpoint": "postCICSearch",
      "service": "site_CICSupplierInvoice:ORDS",
      "path": "response"
    },
    "getCicLovDepartmentResponse": {
      "items": [
        {
          "department_id": "number",
          "department_name": "string"
        }
      ]
    },
    "getCicLovDocumentStatusResponse": {
      "items": [
        {
          "document_collection_status": "string"
        }
      ]
    },
    "getEmployeeDetailResponse": {
      "items": [
        {
          "email_address": "string",
          "full_name": "string",
          "names": "string",
          "person_number": "string"

        }
      ]
    },
    "getPortalLookupResponse": {
      "items": [
        {
          "lookup_value_id": "number",
          "lookup_value_name": "string"
        }
      ]
    },
    "getPortalLookupResponse2": {
      "items": [
        {
          "lookup_value_code": "string",
          "lookup_value_name": "string"
        }
      ]
    },
    "getPortalLookupResponse3": {
      "items": [
        {
          "lookup_value_name": "string"
        }
      ]
    },
    "InvoiceHeaderType": {
      "invoice_header_id": "number",
      "object_version_num": "number",
      "cic_request_no": "string",
      "request_date": "string",
      "document_collection_status": "string",
      "invoice_status": "string",
      "fpa_no": "string",
      "fpa_date": "string",
      "preparer_employee_number": "string",
      "preparer_employee_name": "string",
      "preparer_organization": "string",
      "preparer_position": "string",
      "preparer_person_id": "number",
      "supplier_id": "number",
      "supplier_name": "string",
      "supplier_site_id": "number",
      "operating_unit": "string",
      "vatin_no": "string",
      "supplier_phone_num": "string",
      "supplier_mail_id": "string",
      "po_type": "string",
      "po_number": "string",
      "po_header_id": "number",
      "po_amount": "number",
      "vat_amount": "number",
      "release_no": "string",
      "release_amount": "number",
      "invoice_description": "string",
      "currency_code": "string",
      "invoice_no": "string",
      "invoice_date": "string",
      "invoice_amount_without_tax": "number",
      "only_tax_amount": "number",
      "invoice_total_amount": "number",
      "invoice_type": "string",
      "region_name": "string",
      "end_user_id": "number",
      "end_user_name": "string",
      "end_user_employee_name": "string",
      "end_user_department": "string",
      "end_user_email": "string",
      "tender_agreement_no": "string",
      "capex_or_opex": "string",
      "deduction_percentage": "number",
      "deduction_amount": "number",
      "net_payable_amount": "number",
      "agreement_accepted_flag": "string",
      "agreement_accepted_date": "string",
      "invoice_note": "string",
      "status_id": "number",
      "status_code": "string",
      "has_attachments_flag": "string",
      "integration_status": "string",
      "error_message": "string",
      "created_by": "string",
      "created_date": "string",
      "last_updated_by": "string",
      "last_updated_date": "string",
      "last_updated_login": "number"
    },
    "postSearch": {
          "agreement_accepted_date": "string",
          "agreement_accepted_flag": "string",
          "capex_or_opex": "string",
          "cic_request_no": "string",
      "cic_type": "string",
      "created_by": "string",
      "created_by_new": "string",
      "created_date": "string",
          "currency_code": "string",
          "deduction_amount": "number",
          "deduction_percentage": "number",
          "document_collection_status": "string",
          "end_user_department": "string",
          "end_user_email": "string",
          "end_user_employee_name": "string",
          "end_user_id": "number",
          "end_user_name": "string",
          "error_message": "any",
          "fpa_date": "string",
          "fpa_no": "string",
          "has_attachments_flag": "string",
          "integration_status": "any",
          "invoice_amount_without_tax": "number",
          "invoice_date": "string",
          "invoice_description": "string",
          "invoice_header_id": "number",
          "invoice_no": "string",
          "invoice_note": "string",
          "invoice_status": "string",
          "invoice_total_amount": "number",
          "invoice_type": "string",
          "last_updated_by": "string",
          "last_updated_date": "string",
          "last_updated_login": "string",
          "net_payable_amount": "number",
          "object_version_num": "number",
          "only_tax_amount": "number",
          "operating_unit": "string",
      "paid_date": "string",
      "payment_reference_number": "string",
      "payment_status": "string",
      "pending_with": "any",
          "po_amount": "number",
          "po_header_id": "number",
          "po_number": "string",
          "po_type": "string",
          "preparer_employee_name": "string",
          "preparer_employee_number": "string",
          "preparer_organization": "string",
          "preparer_person_id": "number",
          "preparer_position": "string",
          "region_name": "string",
          "release_amount": "number",
          "release_no": "string",
          "request_date": "string",
      "saas_transaction_id": "string",
      "status_code": "string",
          "status_id": "number",
          "status_name": "string",
          "supplier_id": "number",
          "supplier_mail_id": "string",
          "supplier_name": "string",
          "supplier_phone_num": "string",
      "supplier_site_code": "string",
      "supplier_site_id": "number",
          "tender_agreement_no": "string",
          "vat_amount": "number",
          "vatin_no": "string"

    }

  },
  "eventListeners": {
    "aboutOkBtnAction": {
      "chains": [
        {
          "chain": "onAboutOk",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "adminCreateBtnAction": {
      "chains": [
        {
          "chain": "onClickAdminCreate",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "appHisBtnAction": {
      "chains": [
        {
          "chain": "navigateToApprovalHistory",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "buttonAction": {
      "chains": [
        {
          "chain": "onClickBack",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "cancelBtnCancelAction": {
      "chains": [
        {
          "chain": "onCancelBtnCancel",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "cancelBtnOkAction": {
      "chains": [
        {
          "chain": "onCancelBtnOk",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "cancelId2Action": {
      "chains": [
        {
          "chain": "onApprovalHistory",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "cancelIdAction": {
      "chains": [
        {
          "chain": "onClickCancel",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "closeBtnAction": {
      "chains": [
        {
          "chain": "onCloseAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "deleteBtnAction": {
      "chains": [
        {
          "chain": "onClickDelete",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "deleteBtnCancelAction": {
      "chains": [
        {
          "chain": "deleteBtnCancelAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "deleteBtnOkAction": {
      "chains": [
        {
          "chain": "deleteBtnOkAC",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "detailCloseBtnAction": {
      "chains": [
        {
          "chain": "onCloseErrLog",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "downloadAction": {
      "chains": [
        {
          "chain": "onClickDownload",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "editBtnAction": {
      "chains": [
        {
          "chain": "onClickEditBtn",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "exportBtnAction": {
      "chains": [
        {
          "chain": "onExportAC",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "hisBtnAction": {
      "chains": [
        {
          "chain": "onClickHistory",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "hyperlinkClick": {
      "chains": [
        {
          "chain": "HyperlinkClickChain",
          "parameters": {
            "event": "{{$event}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "hyperlinkClick2": {
      "chains": [
        {
          "chain": "onClickAPInvoice",
          "parameters": {
            "event": "{{$event}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "iconClick": {
      "chains": [
        {
          "chain": "onClickAboutOpen",
          "parameters": {
            "event": "{{$event}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "nxtBtnAction": {
      "chains": [
        {
          "chain": "nextBtnAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "pendingBtnOkAction": {
      "chains": [
        {
          "chain": "pendingWithClose",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "pendingidClick": {
      "chains": [
        {
          "chain": "onPendingWithAc",
          "parameters": {
            "event": "{{$event}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
    "preBtnAction": {
      "chains": [
        {
          "chain": "prevBtnAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "refreshBtnAction": {
      "chains": [
        {
          "chain": "onClickRefreshAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "resetBtn1Action": {
      "chains": [
        {
          "chain": "onResetAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "resetBtnAction": {
      "chains": [
        {
          "chain": "onResetAc",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "searchBtn1Action": {
      "chains": [
        {
          "chain": "searchAc"
        }
      ]
    },
    "searchBtnAction": {
      "chains": [
        {
          "chain": "onClickSearchBtn",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "suppCreateBtnAction": {
      "chains": [
        {
          "chain": "onClickSupplierCreate",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}"
          }
        }
      ]
    },
    "syncAction": {
      "chains": [
        {
          "chain": "onClickPaymentSync",
          "parameters": {
            "event": "{{$event}}",
            "originalEvent": "{{$event.detail.originalEvent}}",
            "key": "{{ $current.key }}",
            "index": "{{ $current.index }}",
            "current": "{{ $current }}"
          }
        }
      ]
    },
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

  },
  "chains": {},
  "imports": {
    "components": {
      "oj-button": {
        "path": "ojs/ojbutton"
      },
      "oj-c-avatar": {
        "path": "oj-c/avatar"
      },
      "oj-c-drawer-popup": {
        "path": "oj-c/drawer-popup"
      },
      "oj-c-input-text": {
        "path": "oj-c/input-text"
      },
      "oj-c-select-single": {
        "path": "oj-c/select-single"
      },
      "oj-dialog": {
        "path": "ojs/ojdialog"
      },
      "oj-form-layout": {
        "path": "ojs/ojformlayout"
      },
      "oj-highlight-text": {
        "path": "ojs/ojhighlighttext"
      },
      "oj-input-date": {
        "path": "ojs/ojdatetimepicker"
      },
      "oj-input-number": {
        "path": "ojs/ojinputnumber"
      },
      "oj-input-text": {
        "path": "ojs/ojinputtext"
      },
      "oj-progress-bar": {
        "path": "ojs/ojprogress-bar"
      },
      "oj-select-single": {
        "path": "ojs/ojselectsingle"
      },
      "oj-sp-smart-search": {
        "path": "oj-sp/smart-search/loader"
      },
      "oj-sp-smart-search-page": {
        "path": "oj-sp/smart-search-page/loader"
      },
      "oj-table": {
        "path": "ojs/ojtable"
      },
      "oj-text-area": {
        "path": "ojs/ojinputtext"
      },
      "oj-toolbar": {
        "path": "ojs/ojtoolbar"
      },
      "oj-validation-group": {
        "path": "ojs/ojvalidationgroup"
      }

    },
    "modules": {
      "ojConverterNumber": {
        "path": "ojs/ojconverter-number"
      },
      "ojValidationDateTime": {
        "path": "ojs/ojvalidation-datetime"
      },
      "ojValidationNumber": {
        "path": "ojs/ojvalidation-number"
      }
    },
    "css": [
      "/resources/css/cicApplication.css"
    ]
  },
  "constants": {
    "columnName": {
      "defaultValue": [
          {
            "headerText": "Actions",
            "field": "",
            "resizable": "enabled",
            "width": 100,
            "template": "actions",
            "headerStyle": "white-space: nowrap; min-width: 100px;",
            "style": ""
          },
          {
            "headerText": "Invoice Header ID",
            "field": "invoice_header_id",
            "resizable": "enabled",
            "width": 160,
            "sortable": "enabled",
            "template": "invoice_header_id",
            "headerStyle": "white-space: nowrap; min-width: 160px;",
            "style": ""
          },
          {
            "headerText": "CIC Request No",
            "field": "cic_request_no",
            "resizable": "enabled",
            "width": 160,
            "template": "cic_request_no",
            "headerStyle": "white-space: nowrap; min-width: 160px;",
            "style": ""
          },
          {
            "headerText": "Request Date",
            "field": "request_date",
            "resizable": "enabled",
            "width": 130,
            "template": "date",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Document Status",
            "field": "document_collection_status",
            "resizable": "enabled",
            "width": 160,
            "template": "document_collection_status",
            "headerStyle": "white-space: nowrap; min-width: 160px;",
            "style": ""
          },
          {
            "headerText": "Invoice Status",
            "field": "invoice_status",
            "resizable": "enabled",
            "width": 140,
            "template": "invoice_status",
            "headerStyle": "white-space: nowrap; min-width: 140px;",
            "style": ""
          },
          {
            "headerText": "FPA No",
            "field": "fpa_no",
            "resizable": "enabled",
            "width": 130,
            "template": "fpa_no",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "FPA Date",
            "field": "fpa_date",
            "resizable": "enabled",
            "width": 120,
            "template": "date",
            "headerStyle": "white-space: nowrap; min-width: 120px;",
            "style": ""
          },
          {
            "headerText": "Preparer Name",
            "field": "preparer_employee_name",
            "resizable": "enabled",
            "width": 150,
            "template": "preparer_employee_name",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "Preparer Organization",
            "field": "preparer_organization",
            "resizable": "enabled",
            "width": 180,
            "template": "preparer_organization",
            "headerStyle": "white-space: nowrap; min-width: 180px;",
            "style": ""
          },
          {
            "headerText": "Supplier Name",
            "field": "supplier_name",
            "resizable": "enabled",
            "width": 180,
            "template": "supplier_name",
            "headerStyle": "white-space: nowrap; min-width: 180px;",
            "style": ""
          },
          {
            "headerText": "Operating Unit",
            "field": "operating_unit",
            "resizable": "enabled",
            "width": 140,
            "template": "operating_unit",
            "headerStyle": "white-space: nowrap; min-width: 140px;",
            "style": ""
          },
          {
            "headerText": "VATIN No",
            "field": "vatin_no",
            "resizable": "enabled",
            "width": 140,
            "template": "vatin_no",
            "headerStyle": "white-space: nowrap; min-width: 140px;",
            "style": ""
          },
          {
            "headerText": "Supplier Phone",
            "field": "supplier_phone_num",
            "resizable": "enabled",
            "width": 150,
            "template": "supplier_phone_num",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "Supplier Email",
            "field": "supplier_mail_id",
            "resizable": "enabled",
            "width": 200,
            "template": "supplier_mail_id",
            "headerStyle": "white-space: nowrap; min-width: 200px;",
            "style": ""
          },
          {
            "headerText": "PO Type",
            "field": "po_type",
            "resizable": "enabled",
            "width": 120,
            "template": "po_type",
            "headerStyle": "white-space: nowrap; min-width: 120px;",
            "style": ""
          },
          {
            "headerText": "PO Number",
            "field": "po_number",
            "resizable": "enabled",
            "width": 150,
            "template": "po_number",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "PO Amount",
            "field": "po_amount",
            "resizable": "enabled",
            "width": 130,
            "template": "po_amount",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "VAT Amount",
            "field": "vat_amount",
            "resizable": "enabled",
            "width": 130,
            "template": "vat_amount",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Release No",
            "field": "release_no",
            "resizable": "enabled",
            "width": 120,
            "template": "release_no",
            "headerStyle": "white-space: nowrap; min-width: 120px;",
            "style": ""
          },
          {
            "headerText": "Release Amount",
            "field": "release_amount",
            "resizable": "enabled",
            "width": 150,
            "template": "release_amount",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "Currency",
            "field": "currency_code",
            "resizable": "enabled",
            "width": 100,
            "template": "currency_code",
            "headerStyle": "white-space: nowrap; min-width: 100px;",
            "style": ""
          },
          {
            "headerText": "Invoice No",
            "field": "invoice_no",
            "resizable": "enabled",
            "width": 150,
            "template": "invoice_no",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "Invoice Date",
            "field": "invoice_date",
            "resizable": "enabled",
            "width": 130,
            "template": "date",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Invoice Amount (Without Tax)",
            "field": "invoice_amount_without_tax",
            "resizable": "enabled",
            "width": 200,
            "template": "invoice_amount_without_tax",
            "headerStyle": "white-space: nowrap; min-width: 200px;",
            "style": ""
          },
          {
            "headerText": "Tax Amount",
            "field": "only_tax_amount",
            "resizable": "enabled",
            "width": 130,
            "template": "only_tax_amount",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Total Amount",
            "field": "invoice_total_amount",
            "resizable": "enabled",
            "width": 140,
            "template": "invoice_total_amount",
            "headerStyle": "white-space: nowrap; min-width: 140px;",
            "style": ""
          },
          {
            "headerText": "Invoice Type",
            "field": "invoice_type",
            "resizable": "enabled",
            "width": 130,
            "template": "invoice_type",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Region",
            "field": "region_name",
            "resizable": "enabled",
            "width": 130,
            "template": "region_name",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "End User Name",
            "field": "end_user_name",
            "resizable": "enabled",
            "width": 160,
            "template": "end_user_name",
            "headerStyle": "white-space: nowrap; min-width: 160px;",
            "style": ""
          },
          {
            "headerText": "End User Department",
            "field": "end_user_department",
            "resizable": "enabled",
            "width": 170,
            "template": "end_user_department",
            "headerStyle": "white-space: nowrap; min-width: 170px;",
            "style": ""
          },
          {
            "headerText": "End User Email",
            "field": "end_user_email",
            "resizable": "enabled",
            "width": 200,
            "template": "end_user_email",
            "headerStyle": "white-space: nowrap; min-width: 200px;",
            "style": ""
          },
          {
            "headerText": "Tender Agreement No",
            "field": "tender_agreement_no",
            "resizable": "enabled",
            "width": 180,
            "template": "tender_agreement_no",
            "headerStyle": "white-space: nowrap; min-width: 180px;",
            "style": ""
          },
          {
            "headerText": "CAPEX/OPEX",
            "field": "capex_or_opex",
            "resizable": "enabled",
            "width": 130,
            "template": "capex_or_opex",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Deduction %",
            "field": "deduction_percentage",
            "resizable": "enabled",
            "width": 130,
            "template": "deduction_percentage",
            "headerStyle": "white-space: nowrap; min-width: 130px;",
            "style": ""
          },
          {
            "headerText": "Deduction Amount",
            "field": "deduction_amount",
            "resizable": "enabled",
            "width": 160,
            "template": "deduction_amount",
            "headerStyle": "white-space: nowrap; min-width: 160px;",
            "style": ""
          },
          {
            "headerText": "Net Payable Amount",
            "field": "net_payable_amount",
            "resizable": "enabled",
            "width": 170,
            "template": "net_payable_amount",
            "headerStyle": "white-space: nowrap; min-width: 170px;",
            "style": ""
          },
          {
            "headerText": "Agreement Accepted",
            "field": "agreement_accepted_flag",
            "resizable": "enabled",
            "width": 170,
            "template": "agreement_accepted_flag",
            "headerStyle": "white-space: nowrap; min-width: 170px;",
            "style": ""
          },
          {
            "headerText": "Invoice Note",
            "field": "invoice_note",
            "resizable": "enabled",
            "width": 200,
            "template": "invoice_note",
            "headerStyle": "white-space: nowrap; min-width: 200px;",
            "style": ""
          },
          {
            "headerText": "Has Attachments",
            "field": "has_attachments_flag",
            "resizable": "enabled",
            "width": 150,
            "template": "has_attachments_flag",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "Integration Status",
            "field": "integration_status",
            "resizable": "enabled",
            "width": 160,
            "template": "integration_status",
            "headerStyle": "white-space: nowrap; min-width: 160px;",
            "style": ""
          },
          {
            "headerText": "Created By",
            "field": "created_by",
            "resizable": "enabled",
            "width": 140,
            "template": "created_by",
            "headerStyle": "white-space: nowrap; min-width: 140px;",
            "style": ""
          },
          {
            "headerText": "Creation Date",
            "field": "created_date",
            "resizable": "enabled",
            "width": 140,
            "template": "date",
            "headerStyle": "white-space: nowrap; min-width: 140px;",
            "style": ""
          },
          {
            "headerText": "Last Updated By",
            "field": "last_updated_by",
            "resizable": "enabled",
            "width": 150,
            "template": "last_updated_by",
            "headerStyle": "white-space: nowrap; min-width: 150px;",
            "style": ""
          },
          {
            "headerText": "Last Update Date",
            "field": "last_updated_date",
            "resizable": "enabled",
            "width": "",
            "template": "date",
            "headerStyle": "white-space: nowrap;",
            "style": ""
          }
        ],
      "type": "object[]"
    },
    "columnNameAdmin": {
      "type": "object[]",
      "defaultValue": [
        {
          "headerText": "Actions",
          "field": "",
          "resizable": "enabled",
          "width": "154",
          "template": "actions",
          "sortable": "disabled",
          "headerStyle": "text-align: center; white-space: normal; justify-content: center;",
          "frozenEdge": "start",
          "style": "text-align: center; vertical-align: middle;"
        },
        {
          "headerText": "Request No",
          "field": "cic_request_no",
          "resizable": "enabled",
          "width": "190",
          "template": "cic_request_no",
          "frozenEdge": "start",
          "style": "text-align: center;"
        },
        {
          "headerText": "Region",
          "field": "region_name",
          "resizable": "enabled",
          "template": "region_name",
          "width": "124"
        },
        {
          "headerText": "Document Status",
          "field": "document_collection_status",
          "resizable": "enabled",
          "template": "document_collection_status",
          "width": "213"
        },
        {
          "headerText": "Request Date",
          "field": "request_date",
          "resizable": "enabled",
          "template": "request_date",
          "width": "129"
        },
        {
          "headerText": "Status",
          "field": "status_name",
          "resizable": "enabled",
          "template": "badge",
          "width": "90"

        },
        {
          "headerText": "Supplier Name",
          "field": "supplier_name",
          "resizable": "enabled",
          "width": "225"
        },
        {
          "headerText": "Invoice Type",
          "field": "invoice_type",
          "resizable": "enabled",
          "width": "116"
        },
        {
          "headerText": "Supplier Code",
          "field": "supplier_site_code",
          "resizable": "enabled",
          "width": "153"
        },
        {
          "headerText": "PO Number",
          "field": "po_number",
          "resizable": "enabled",
          "width": "165"
        },
        {
          "headerText": "Invoice No",
          "field": "invoice_no",
          "resizable": "enabled",
          "width": "165"
        },
        {
          "headerText": "Total Invoice Amount",
          "field": "invoice_total_amount",
          "resizable": "enabled",
          "width": "175",
          "template": "invoice_total_amount",
          "style": "text-align: right;"

        },
        {
          "headerText": "Net Amount",
          "field": "net_payable_amount",
          "resizable": "enabled",
          "width": "160",
          "template": "net_payable_amount",
          "style": "text-align: right;"
        },
        {
          "headerText": "Vocher Number",
          "field": "fpa_no",
          "resizable": "enabled",
          "template": "fpa_no",
          "width": "151"

        },
        {
          "headerText": "Invoice Status",
          "field": "integration_status",
          "resizable": "enabled",
          "template": "integration_status",
          "width": "145"
        }        ,
        {
          "headerText": "Payment Number",
          "field": "payment_reference_number",
          "resizable": "enabled",
          "template": "ppayment_reference_number",
          "width": "145"
        }        ,
        {
          "headerText": "Payment Status",
          "field": "payment_status",
          "resizable": "enabled",
          "template": "ppayment_status",
          "width": "145"
        },
        {
          "headerText": "Paid Date",
          "field": "paid_date",
          "resizable": "enabled",
          "template": "ppaid_date",
          "width": "145"
        }        ,
        {
          "headerText": "About",
          "field": "",
          "resizable": "enabled",
          "template": "about",
          "sortable": "disabled",
          "width": "65"

        }        ,
        {
          "headerText": "Pending With",
          "field": "pending_with",
          "resizable": "enabled",
          "template": "pending_with_template",
          "frozenEdge": "end",
          "width": "76"

        }
      ],
      "uniqueItems": true
    },
    "columnNameSupplier": {
      "defaultValue": [
        {
          "headerText": "Actions",
          "field": "",
          "resizable": "enabled",
          "width": "100",
          "template": "actions",
          "sortable": "disabled",
          "headerStyle": "text-align: center; white-space: normal; justify-content: center;",
          "frozenEdge": "start",
          "style": "text-align: center; vertical-align: middle;"
        },
        {
          "headerText": "Request No",
          "field": "cic_request_no",
          "resizable": "enabled",
          "width": "148",
          "template": "cic_request_no",
          "frozenEdge": "start",
          "style": "text-align: center;"
        },
        {
          "headerText": "Region",
          "field": "region_name",
          "resizable": "enabled",
          "template": "region_name",
          "width": "74"
        },
        {
          "headerText": "Request Date",
          "field": "request_date",
          "resizable": "enabled",
          "template": "request_date",
          "width": "133"
        },
        {
          "headerText": "Status",
          "field": "status_name",
          "resizable": "enabled",
          "template": "badge",
          "width": "190"
        },
        {
          "headerText": "Supplier Name",
          "field": "supplier_name",
          "resizable": "enabled",
          "width": "170"
        },
        {
          "headerText": "Supplier Code",
          "field": "supplier_site_code",
          "resizable": "enabled",
          "width": "153"
        },
        {
          "headerText": "PO Number",
          "field": "po_number",
          "resizable": "enabled",
          "width": "165"
        },
        {
          "headerText": "Invoice No",
          "field": "invoice_no",
          "resizable": "enabled",
          "width": "165"
        },
        {
          "headerText": "About",
          "field": "",
          "resizable": "enabled",
          "template": "about",
          "sortable": "disabled",
          "width": "65"
        }
      ],
      "uniqueItems": true,
      "type": "object[]"
    },
    "columnRaw": {
      "type": "object[]",
      "defaultValue": "[[ [\r\n  {\r\n    \"headerText\": \"Actions\",\r\n    \"field\": \"\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 100,\r\n    \"template\": \"actions\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 100px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice Header ID\",\r\n    \"field\": \"invoice_header_id\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 160,\r\n    \"sortable\": \"enabled\",\r\n    \"template\": \"invoice_header_id\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 160px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"CIC Request No\",\r\n    \"field\": \"cic_request_no\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 160,\r\n    \"template\": \"cic_request_no\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 160px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Request Date\",\r\n    \"field\": \"request_date\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"date\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Document Status\",\r\n    \"field\": \"document_collection_status\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 160,\r\n    \"template\": \"document_collection_status\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 160px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice Status\",\r\n    \"field\": \"invoice_status\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 140,\r\n    \"template\": \"invoice_status\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 140px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"FPA No\",\r\n    \"field\": \"fpa_no\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"fpa_no\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"FPA Date\",\r\n    \"field\": \"fpa_date\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 120,\r\n    \"template\": \"date\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 120px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Preparer Name\",\r\n    \"field\": \"preparer_employee_name\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"preparer_employee_name\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Preparer Organization\",\r\n    \"field\": \"preparer_organization\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 180,\r\n    \"template\": \"preparer_organization\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 180px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Supplier Name\",\r\n    \"field\": \"supplier_name\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 180,\r\n    \"template\": \"supplier_name\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 180px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Operating Unit\",\r\n    \"field\": \"operating_unit\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 140,\r\n    \"template\": \"operating_unit\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 140px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"VATIN No\",\r\n    \"field\": \"vatin_no\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 140,\r\n    \"template\": \"vatin_no\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 140px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Supplier Phone\",\r\n    \"field\": \"supplier_phone_num\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"supplier_phone_num\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Supplier Email\",\r\n    \"field\": \"supplier_mail_id\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 200,\r\n    \"template\": \"supplier_mail_id\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 200px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"PO Type\",\r\n    \"field\": \"po_type\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 120,\r\n    \"template\": \"po_type\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 120px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"PO Number\",\r\n    \"field\": \"po_number\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"po_number\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"PO Amount\",\r\n    \"field\": \"po_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"po_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"VAT Amount\",\r\n    \"field\": \"vat_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"vat_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Release No\",\r\n    \"field\": \"release_no\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 120,\r\n    \"template\": \"release_no\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 120px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Release Amount\",\r\n    \"field\": \"release_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"release_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Currency\",\r\n    \"field\": \"currency_code\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 100,\r\n    \"template\": \"currency_code\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 100px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice No\",\r\n    \"field\": \"invoice_no\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"invoice_no\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice Date\",\r\n    \"field\": \"invoice_date\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"date\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice Amount (Without Tax)\",\r\n    \"field\": \"invoice_amount_without_tax\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 200,\r\n    \"template\": \"invoice_amount_without_tax\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 200px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Tax Amount\",\r\n    \"field\": \"only_tax_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"only_tax_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Total Amount\",\r\n    \"field\": \"invoice_total_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 140,\r\n    \"template\": \"invoice_total_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 140px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice Type\",\r\n    \"field\": \"invoice_type\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"invoice_type\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Region\",\r\n    \"field\": \"region_name\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"region_name\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"End User Name\",\r\n    \"field\": \"end_user_name\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 160,\r\n    \"template\": \"end_user_name\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 160px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"End User Department\",\r\n    \"field\": \"end_user_department\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 170,\r\n    \"template\": \"end_user_department\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 170px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"End User Email\",\r\n    \"field\": \"end_user_email\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 200,\r\n    \"template\": \"end_user_email\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 200px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Tender Agreement No\",\r\n    \"field\": \"tender_agreement_no\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 180,\r\n    \"template\": \"tender_agreement_no\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 180px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"CAPEX/OPEX\",\r\n    \"field\": \"capex_or_opex\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"capex_or_opex\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Deduction %\",\r\n    \"field\": \"deduction_percentage\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 130,\r\n    \"template\": \"deduction_percentage\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 130px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Deduction Amount\",\r\n    \"field\": \"deduction_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 160,\r\n    \"template\": \"deduction_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 160px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Net Payable Amount\",\r\n    \"field\": \"net_payable_amount\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 170,\r\n    \"template\": \"net_payable_amount\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 170px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Agreement Accepted\",\r\n    \"field\": \"agreement_accepted_flag\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 170,\r\n    \"template\": \"agreement_accepted_flag\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 170px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Invoice Note\",\r\n    \"field\": \"invoice_note\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 200,\r\n    \"template\": \"invoice_note\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 200px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Has Attachments\",\r\n    \"field\": \"has_attachments_flag\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"has_attachments_flag\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Integration Status\",\r\n    \"field\": \"integration_status\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 160,\r\n    \"template\": \"integration_status\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 160px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Created By\",\r\n    \"field\": \"created_by\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 140,\r\n    \"template\": \"created_by\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 140px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Creation Date\",\r\n    \"field\": \"created_date\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 140,\r\n    \"template\": \"date\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 140px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Last Updated By\",\r\n    \"field\": \"last_updated_by\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": 150,\r\n    \"template\": \"last_updated_by\",\r\n    \"headerStyle\": \"white-space: nowrap; min-width: 150px;\",\r\n    \"style\": \"\"\r\n  },\r\n  {\r\n    \"headerText\": \"Last Update Date\",\r\n    \"field\": \"last_updated_date\",\r\n    \"resizable\": \"enabled\",\r\n    \"width\": \"\",\r\n    \"template\": \"date\",\r\n    \"headerStyle\": \"white-space: nowrap;\",\r\n    \"style\": \"\"\r\n  }\r\n] ]]"
    },
    "exportColumnNameAdmin": {
      "type": "object[]",
      "uniqueItems": true,
      "defaultValue": [
        {
          "headerText": "Request No",
          "field": "cic_request_no",
          "template": "cic_request_no",
          "width": "148"
        },
        {
          "headerText": "Region",
          "field": "region_name",
          "template": "region_name",
          "width": "74"
        },
        {
          "headerText": "Request Date",
          "field": "request_date",
          "template": "request_date",
          "width": "133"
        },
        {
          "headerText": "Status",
          "field": "status_name",
          "template": "badge",
          "width": "133"
        },
        {
          "headerText": "Supplier Name",
          "field": "supplier_name",
          "template": "",
          "width": "156"
        },
        {
          "headerText": "Supplier Code",
          "field": "supplier_code",
          "template": "",
          "width": "220"
        },
        {
          "headerText": "VAT Expiration Date",
          "field": "vat_expiration_date",
          "template": "vat_expiration_date",
          "width": "133"
        },
        {
          "headerText": "PO No",
          "field": "po_number",
          "template": "",
          "width": "120"
        },
        {
          "headerText": "Invoice No",
          "field": "invoice_no",
          "template": "",
          "width": "120"
        },
        {
          "headerText": "Invoice Amount",
          "field": "invoice_total_amount",
          "template": "invoice_total_amount",
          "width": "158"
        },
        {
          "headerText": "CIC Invoice Type",
          "field": "invoice_type",
          "template": "",
          "width": "144"
        },
        {
          "headerText": "Document Status",
          "field": "document_collection_status",
          "template": "document_collection_status",
          "width": "220"
        },
        {
          "headerText": "Pending With",
          "field": "pending_with",
          "template": "",
          "width": "145"
        }
      ]
    },
    "exportColumnNameSupplier": {
      "defaultValue": [
        {
          "headerText": "Request No",
          "field": "cic_request_no",
          "template": "cic_request_no",
          "width": "148"
        },
        {
          "headerText": "Region",
          "field": "region_name",
          "template": "region_name",
          "width": "74"
        },
        {
          "headerText": "Request Date",
          "field": "request_date",
          "template": "request_date",
          "width": "133"
        },
        {
          "headerText": "Status",
          "field": "status_name",
          "template": "badge",
          "width": "133"
        },
        {
          "headerText": "Supplier Name",
          "field": "supplier_name",
          "template": "",
          "width": "156"
        },
        {
          "headerText": "Supplier Code",
          "field": "supplier_code",
          "template": "",
          "width": "220"
        },
        {
          "headerText": "PO No",
          "field": "po_number",
          "template": "",
          "width": "120"
        },
        {
          "headerText": "Invoice No",
          "field": "invoice_no",
          "template": "",
          "width": "120"
        }
      ],
      "uniqueItems": true,
      "type": "object[]"
    },
    "LOVInvoiceCode": {
      "type": "string",
      "defaultValue": "CIC_INVOICE_STATUS"
    },
    "LOVRegion": {
      "type": "string",
      "defaultValue": "CIC_REGION"
    },
    "LOVStatusCode": {
      "type": "string",
      "defaultValue": "STATUS"
    },
    "smartSearchParmOrder": {
      "type": "string[]",
      "defaultValue": [
        "StatusFilter",
        "InvoiceStatusFilter",
        "RequestDateRangeFilter",
        "InvoiceDateRangeFilter"
      ]
    },
    "smartSearchPlaceHolder": {
      "type": "string",
      "defaultValue": "Request Number / Supplier Name/ Invoice Number"
    },
    "columnNameAdmin_copy": {
      "defaultValue": [
        {
          "headerText": "Actions",
          "field": "",
          "resizable": "enabled",
          "width": "111",
          "template": "actions",
          "sortable": "disabled",
          "headerStyle": "text-align: center; white-space: normal; justify-content: center;",
          "frozenEdge": "start",
          "style": "text-align: center; vertical-align: middle;"
        },
        {
          "headerText": "Request No",
          "field": "cic_request_no",
          "resizable": "enabled",
          "width": "136",
          "template": "cic_request_no",
          "frozenEdge": "start",
          "style": "text-align: center;"
        },
        {
          "headerText": "Region",
          "field": "region_name",
          "resizable": "enabled",
          "template": "region_name",
          "width": "124"
        },
        {
          "headerText": "Document Status",
          "field": "document_collection_status",
          "resizable": "enabled",
          "template": "document_collection_status",
          "width": "213"
        },
        {
          "headerText": "Request Date",
          "field": "request_date",
          "resizable": "enabled",
          "template": "request_date",
          "width": "129"
        },
        {
          "headerText": "Status",
          "field": "status_name",
          "resizable": "enabled",
          "template": "badge",
          "width": "90"
        },
        {
          "headerText": "Supplier Name",
          "field": "supplier_name",
          "resizable": "enabled",
          "width": "225"
        },
        {
          "headerText": "Invoice Type",
          "field": "invoice_type",
          "resizable": "enabled",
          "width": "116"
        },
        {
          "headerText": "Supplier Code",
          "field": "supplier_site_code",
          "resizable": "enabled",
          "width": "153"
        },
        {
          "headerText": "PO Number",
          "field": "po_number",
          "resizable": "enabled",
          "width": "165"
        },
        {
          "headerText": "Invoice No",
          "field": "invoice_no",
          "resizable": "enabled",
          "width": "165"
        },
        {
          "headerText": "Total Invoice Amount",
          "field": "invoice_total_amount",
          "resizable": "enabled",
          "width": "175",
          "template": "invoice_total_amount",
          "style": "text-align: right;"
        },
        {
          "headerText": "Net Amount",
          "field": "net_payable_amount",
          "resizable": "enabled",
          "width": "160",
          "template": "net_payable_amount",
          "style": "text-align: right;"
        },
        {
          "headerText": "Vocher Number",
          "field": "fpa_no",
          "resizable": "enabled",
          "template": "fpa_no",
          "width": "151"
        },
        {
          "headerText": "Invoice Status",
          "field": "integration_status",
          "resizable": "enabled",
          "template": "integration_status",
          "width": "145"
        },
        {
          "headerText": "Payment Number",
          "field": "payment_reference_number",
          "resizable": "enabled",
          "template": "ppayment_reference_number",
          "width": "145"
        },
        {
          "headerText": "Payment Status",
          "field": "payment_status",
          "resizable": "enabled",
          "template": "ppayment_status",
          "width": "145"
        },
        {
          "headerText": "Paid Date",
          "field": "paid_date",
          "resizable": "enabled",
          "template": "ppaid_date",
          "width": "145"
        },
        {
          "headerText": "About",
          "field": "",
          "resizable": "enabled",
          "template": "about",
          "sortable": "disabled",
          "width": "65"
        },
        {
          "headerText": "Pending With",
          "field": "pending_with",
          "resizable": "enabled",
          "template": "pending_with_template",
          "frozenEdge": "end",
          "width": "76"
        }
      ],
      "uniqueItems": true,
      "type": "object[]"
    }

  }
}
```

