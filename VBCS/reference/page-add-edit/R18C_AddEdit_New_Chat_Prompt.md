# R18C – How to Ask for an Add / Edit Page in a New Chat – FINAL v2

> Purpose: a new chat must give the same result as the SMAC Payment page v4.3 (layout accepted by
> the user) without repeating the corrections. Paste the prompt in §1, fill the `< >` parts.

---

## 1. Prompt to paste

```
ADD EDIT PAGE <PageName> for app <AppName>

Read from GitHub kumarAppsCode/Claude-Instruction (main), folder VBCS/:
- AI VBCS_Instruction/00_README_Index.md, 01_MAIN_Master_Instructions.md, 04_Code_Mapping.md
- vbcs_guardrail_main.md
- reference/page-add-edit/R18_AddEdit_Advanced_Page.md      (rules, chains)
- reference/page-add-edit/R18A_AddEdit_HTML_Layout.md       (pattern registry + common HTML)
- reference/page-add-edit/R18A_P<n>_*.md                   (markup of the chosen pattern – copy exactly)
- reference/page-add-edit/R18B_AddEdit_Approval_Actions.md  (toolbar, dialogs, Save/Submit/Approve/Reject…)
- reference/page-add-edit/R18D_AddEdit_Corrections_Guardrail.md (corrections C1–C16 – wins over R18 / R18A / R18B / R18C where they differ)
- reference/page-add-edit/R18C_AddEdit_New_Chat_Prompt.md   (this file – checks)

Header table: <HDR_TABLE>   Child table(s): <DTL_TABLE>
ORDS module: <module path placeholder>   Service connection: <ExtensionID>
Endpoints (ids only): process=<...>, getHdr=<...>, search=<...>, LOVs=<...>
Layout pattern: <P1 section cards + tabs | P2 train / wizard | P3 header + line table | new – sample attached>
Sections and rows (P1) / steps (P2) / header fields + line columns (P3):
  Row 1: <Section A> + <Section B>
  Row 2: <Section C> + <Section D>
  Tabs : <Child tab label(s)>
Approval: <YES – inputs in R18B §9 / NO – Save, Save and Close, About only>
Status list: <code → label, editable?>

Give the checklist first. Do not write code until I write "approved".
```
Short form when the details are already in a project doc: `ADD EDIT PAGE <PageName> – use doc <path>`.

---

## 2. What the answer must contain (before code)

1. Files read, with their GitHub paths (R18D included).
2. Checklist (with the **Sample UI flow** section, R18D C1, and the toolbar matrix, C8) (R18 §13 + R18B §9): layout pattern (P1 / P2 / P3) and why, rows / steps and the pattern's column rule, every field
   (label / column / editable / LOV / validator), child table columns + totals, toolbar per status,
   approval actions in scope, endpoints and payloads (contracts), missing inputs.
3. Wait for **approved**.

Order after approval: Page JSON → HTML → CSS (none – page `<style>` is in the HTML) → PageModule JS →
action chains → events → validation / test list. One file per step.

---

## 3. Corrections already made – do not repeat

| # | Mistake | Rule now |
|---|---|---|
| 1 | Layout styled through app.css classes → cards without borders, white table header, Cancel visible | Copy R18A markup: inline styles + page `<style>`; app.css untouched |
| 2 | Wrapper `sampleDemo1 / componentDemoContent1 / mainContent1` missing | Always present; dialogs after it |
| 3 | `oj-form-layout`, `oj-switcher` etc. without id | Every `oj-*` component has an id |
| 4 | `max-columns="2"` on every form | 2–3 cards in a row → 1; single card in a row → 2 + `columns="2"` |
| 5 | Refresh / Export / Add labels black | `chroming="solid"` + class `app-dark-btn` + page CSS for white label |
| 6 | Prev / Next taller than the paging box | `oj-button-sm app-page-btn` (32 px) |
| 7 | Invented hint "Save the request first to add product lines" | No invented messages; disable Add / Refresh on CREATE |
| 8 | Status fields mixed into a business card | Row 2 = Status card + system / payment card, read-only |
| 9 | `loadingDialog` "Cannot access methods before element is upgraded" | Open / close dialogs on page load through `toggleDialogSafe` (whenDefined + busy context) |
| 10 | `aToolGeneric` default value in JSON | No default; set in `vbAfterNavigateListener`, fallback in `finally` |
| 11 | Variables without explanation | Every variable / constant has a `description` |
| 12 | `String()` inside a binding | Use `'' + value` |
| 13 | `getStatusLabel` names guessed | Ask for the status list; mark any guess with ⚠ |
| 14 | Approval code written without endpoints | R18B §9 inputs first; otherwise Save / Save and Close / About only |
| 15 | Only the CIC layout existed; train / line-table pages forced into cards | Pick the pattern from R18A §2–3; copy that pattern file; new design ⇒ PX template from a sample |
| 16 | Sample defects copied (duplicate ids, `{{ }}` on read bindings, page-only totals, encrypted literals) | Each pattern file lists its "do not copy" defects – check them |
| 17 | Checklist without a screen sketch | "Sample UI flow" section first (R18D C1) |
| 18 | Hard-coded URL / credential / user name / e-mail | Endpoint ids and constant names only; user = `$application.user.fullName`; scan in R18D C3 |
| 19 | WHO columns missing from variables and payload (Save failed) | `defaultValue` with WHO keys on header **and** line; `getPageSysdate()` in each page JS (C4) |
| 20 | Payload builder skipped columns / `created_by` | One line per table column; `created_by` POST only; `object_version_num` PUT only; caller checks `null` (C5) |
| 21 | `defaultStatusId`, `editableStatusIds`, `getStatusLabel(status_id)` | Removed. `status_code` / `status_name` from the GET response; PL/SQL sets the default status (C6) |
| 22 | Status list inside HTML or `isReadOnly(hdr, ids)` | `getPageStatus(statusCode, taskId)` → `isFieldDisable`; editable `DRA`, `WD`, `REJ`, `RIM`; `taskId` present = read-only (C7) |
| 23 | Toolbar reduced to Save / About on an approval app | Full matrix in the checklist; stub keeps the same ids (C8) |
| 24 | `X-Session-Id` encrypted again / `loadHeader` re-encrypts | Already encrypted → `pNavId`; `loadHeader` uses `pNavId` as is (C9) |
| 25 | Success message on the first create save | Block kept commented (C10) |
| 26 | Child Add disabled on CREATE | Enabled; saves header first (silent), then opens the line dialog (C11) |
| 27 | `updatedFrom` guard reversed; chain without `finally` | `if (updatedFrom === 'external') return;` + try / catch / finally (C12) |
| 28 | Line dialog without Cancel / wrong order; No before Yes | Save & Add Another · Save & Close · Cancel; confirm dialogs Yes first, then No (C13) |
| 29 | Export icon not white | `style="color: white !important;"` on every button icon (C14) |
| 30 | Variables without a real description; leftovers kept | What + why + where; unused variables removed (C15) |
| 31 | Draft record locked after the first line | Edit state only from `isFieldDisable`, recomputed after every child save (C16) |

---

## 4. Final self-check (run before sending code)

- R18A §7 HTML self-check + the pattern file self-check – all items.
- R18B §10 approval self-check – all items.
- R18D §17 validation list (C1–C16) – all items; R18D C3 scan (URL / credential / e-mail / `user.username`) returns nothing.
- Script checks: duplicate ids = 0, every `$listeners.x` exists in page JSON, every
  `$variables.x` / `$constants.x` / `$functions.x` exists, tags balanced.
- Security scan of every file: no URL / host / instance name, no token / auth code / GUID / API key,
  no e-mail except `zz.xx@yee.com`.
- Every JS block has try / catch / finally; dialogs have separate Open / Ok / Cancel chains.
- No new JS library (only CryptoJS, SheetJS); encryption chain unchanged.

## Changelog
- 2026-12-14 – FINAL v3: R18D added to the read list; corrections 17–31 (R18D C1–C16); self-check extended.
- 2026-12-08 – FINAL v2: prompt asks for the layout pattern (P1 / P2 / P3 / new); corrections 15–16; self-check references updated.
- 2026-12-08 – FINAL v1: prompt, required answer shape, correction list from the SMAC Payment build (v3 → v4.3), final self-check.
