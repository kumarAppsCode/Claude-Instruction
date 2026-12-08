# Application Mapping – which instruction applies to which technology

**Used with:** `01_MAIN_Master_Instructions.md`. Status: DRAFT for review.

Legend: ● applies · ○ not applicable · ◐ pending (no sample code provided yet).

## 1. Rule-to-technology matrix

| # | Instruction / rule | VBCS | Fusion VBS | OIC | ORDS | APEX | SQL / PLSQL | Reference |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| 1 | Workflow: checklist → approval → JSON → HTML → CSS → JS → events → validate | ● | ● | ◐ | ○ | ◐ | ○ | MAIN §0, §5 |
| 2 | Three-level architecture (App / Flow / Page) | ● | ● | ○ | ○ | ○ | ○ | MAIN §2 |
| 3 | Start / End comment standard | ● | ● | ◐ | ● | ◐ | ● | MAIN §8 |
| 4 | Client encryption `encryptJs` format | ● | ● | ○ | ○ | ○ | ○ | R01 |
| 5 | Server decrypt (`fs_security_pkg`) | ○ | ○ | ○ | ● | ○ | ● | R17 |
| 6 | One-time auth token (`validate_auth_token`) | ● (fresh token per call) | ● | ○ | ● | ○ | ● | R17, R16 |
| 7 | try / catch in every JS block, dialog close in `finally` | ● | ● | ○ | ○ | ○ | ○ | MAIN §7.1 |
| 8 | Dialog flows = separate Open / Ok / Cancel chains | ● | ● | ○ | ○ | ○ | ○ | MAIN §7.2, R10 |
| 9 | `exportExcelAC` date-filter Excel export (SheetJS) | ● | ● | ○ | ● (export endpoint) | ○ | ● (export proc.) | R11 |
| 10 | Smart Search page (search, pagination, reset, refresh) | ● | ● | ○ | ● | ○ | ● | R06–R08 |
| 11 | Row action chains (edit, history, cancel, delete, download, deep link, sync, pending, about, error) | ● | ● | ○ | ● | ○ | ● | R09, R10 |
| 12 | Login detection (employee vs supplier) | ● | ● | ○ | ● | ○ | ● | R03 |
| 13 | Flow security / toolbar / approval-history URL | ● | ● | ◐ (approval history app is hosted in OIC VB) | ○ | ○ | ○ | R05 |
| 14 | Package shape (`process_data`, `post/put/delete/get`) | ○ | ○ | ○ | ● | ○ | ● | R14, R15 |
| 15 | Reference number counter, no commit inside | ○ | ○ | ○ | ○ | ○ | ● | R13 |
| 16 | Optimistic locking `object_version_num` | ● (sends it) | ● | ○ | ● | ○ | ● | R14, R15, R16 |
| 17 | ORDS module (`search` / `process` / `dtl`) | ○ | ○ | ○ | ● | ○ | ● | R14–R16 |
| 18 | Attachment upload / update / delete / download | ◐ (client chains not provided) | ◐ | ○ | ● | ○ | ● | R16 |
| 19 | PDF via Node.js report service (`postReport`) | ● | ● | ○ | ○ | ○ | ○ | R09; `VBCS_PDF_Generation_Guardrail.md` |
| 20 | Fusion deep link to AP invoice | ● | ● | ○ | ○ | ○ | ○ | R09 |
| 21 | Theme CSS `#01474d` | ● | ● | ○ | ○ | ○ | ○ | R04 |
| 22 | Add / Edit page templates | ◐ | ◐ | ○ | ○ | ○ | ○ | `reference/pending` |
| 23 | OIC integrations | ○ | ○ | ◐ | ○ | ○ | ○ | `reference/pending` |
| 24 | APEX pages | ○ | ○ | ○ | ○ | ◐ | ◐ | `reference/pending` |

## 2. By technology

### Oracle VBCS (application / flow / page)
R01–R12 and MAIN §2–§9. Placement: Application JS = AppModule; Flow JS = FlowModule; Page JS = page module (e.g. `Search.Js`) and action chains.

### Fusion VBS (Visual Builder Studio)
Same file structure and rules as VBCS (the sample application is built the same way). Fusion-specific points in the samples: the AP-invoice deep link (R09) and `appType` environments (LOCAL_DEV / DEV / UAT / LIVE).

### ORDS
R14–R17. One module per entity; header parameters carry encrypted control values; body carries `{ "payload": "<encrypted JSON>" }`; attachment module carries the raw file in the body.

### SQL / PL-SQL
R13–R17. Sequence → table → index → view → package → ORDS block in one script per entity; run order for the sample: reference number → payment → request → attachment (the request script also creates the attachment table).

### OIC
No code provided yet. Only touchpoint seen: the approval-history application URL in `FlowModule.historyJs` (R05) and the PCS process-stop endpoint called from the cancel chain (R10). Placeholder in `reference/pending`.

### APEX
No code provided yet. Placeholder in `reference/pending`.
