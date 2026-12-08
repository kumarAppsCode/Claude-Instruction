# R18A-P2 – Pattern P2: Train / Wizard (Tanker Master) – FINAL v1

> Pattern of the R18A registry (`R18A_AddEdit_HTML_Layout.md`). Common shell, standard dialogs,
> approval dialogs (R18B) and the self-check live in R18A / R18B; this file holds only what is P2-specific.
> Baseline: Tanker Master page (base code v2). Structure copied; the sample defects in §7 are **not** copied.

---

## 1. When to use

| Use P2 when | Example |
|---|---|
| One long header form, no line table to edit, many sections (≥ 3) that are filled in order | Tanker Master (supplier, bank, contract, capacity, licence) |
| Each section must be valid before the next opens; last step is a read-only review | – |
| Optional single-file attachment per section; read-only history table under a section | Bank history |

Look: `oj-train` across the top, one full-width panel per step (`oj-bind-if` on `trainVar`), dark teal
header strip `#084C4C` / border `#043f3f` (app theme – use the app's own colour), label-edge **top**,
`max-columns="4"`, bottom bar Close / Back / Next. Last step = **Review and Confirm**: every section shown,
`readonly`, required asterisks hidden.

**Column rule (P2):** a step panel is full width ⇒ `max-columns="4"` (`direction="row"` to fill row by
row, `direction="column"` to fill column by column). ≤ 6 fields ⇒ 2, 7–16 ⇒ 3–4, > 16 ⇒ split the step.

---

## 2. Page variables (P2-specific)

| Variable | Type | Description |
|---|---|---|
| `trainVar` | string, default `"1"` (`input: fromUrl` in the sample – optional) | Selected step id; drives which section is shown |
| `validation` | `{ <section>Validation: string … }` | `valid` state of each step's validation group (one key per step) |
| `bankEditVar` / `otherDisableVar` / `reviseStatus` | boolean | Section edit flags set by `setFormDisableState` (R18 §6.2 model M2) |
| `attachmentObj`, `attachmentObj2`, … | object | One single-file attachment per section (name, type, doc id, file) – values from `loginInfoAC`, **no literal defaults** |
| `fileDownload`, `canDelete` | boolean | Show download / delete icon next to the attachment |

Page `<style>` (CIC rule H1 – no app.css):
```html
<style>
  #<pageId>_h_cancelAction { display: none !important; }
  /* Review step: hide required asterisks */
  .hide-required-icon .oj-label-required-icon,
  .hide-required-icon .oj-required-icon { display: none !important; }
</style>
```

---

## 3. Train + step panels

```html
<!-- ==================== Train - Start ==================== -->
<oj-flex style="width:100%;" slot="main">
  <oj-flex-item class="oj-flex" style="width:100%">
    <oj-train id="<pageId>Train" class="oj-train-stretch" style="width:100%;"
      selected-step="{{ $variables.trainVar }}" on-oj-select="[[$listeners.<pageId>TrainSelect]]"
      steps='[[ [
        { "id":"1", "label":"<Step 1>", "visited":true,
          "disabled": $variables.<hdrVar>.status_code === "PEN" },
        { "id":"2", "label":"<Step 2>", "visited":true,
          "disabled": $variables.<hdrVar>.status_code === "PEN"
            || ($variables.<hdrVar>.status_code !== "APR" && $variables.validation.<step1>Validation != "valid") },
        { "id":"3", "label":"<Step 3>", "visited":true,
          "disabled": $variables.<hdrVar>.status_code === "PEN"
            || ($variables.<hdrVar>.status_code !== "APR" && ($variables.validation.<step1>Validation != "valid"
                || $variables.validation.<step2>Validation != "valid" || !$variables.attachmentObj.P_DOCUMENT_NAME)) },
        { "id":"<N>", "label":"Review and Confirm", "visited":true,
          "disabled": $variables.<hdrVar>.status_code === "PEN"
            || ($variables.<hdrVar>.status_code !== "APR" && (<all step groups valid and required attachments present>)) }
      ] ]]'>
    </oj-train>
  </oj-flex-item>
</oj-flex>
<!-- ==================== Train - End ==================== -->

<!-- ==================== Steps - Start ==================== -->
<div slot="main" :class="[[ $variables.trainVar == '<N>' ? 'hide-required-icon' : '' ]]">

  <!-- ==================== Step 1: <Section> - Start ==================== -->
  <oj-bind-if test="[[ ($variables.trainVar == 1 || $variables.trainVar == <N>) && ($variables.<hdrVar>.status_code != 'PEN' || $variables.trainVar == <N>) ]]">
    <div class="oj-panel oj-sm-12 oj-md-12 oj-xl-12" style="border:1px solid #043f3f; margin-top: 1rem;" id="<step1>Panel">
      <div style="background-color: #084C4C; padding: 10px; border-radius: 4px;">
        <h6 class="oj-header" id="<step1>Title" style="color:white; margin: 0;"><Section Title></h6>
      </div>
      <oj-validation-group id="<step1>Validation" valid="{{ $variables.validation.<step1>Validation }}">
        <oj-form-layout id="<step1>Form" label-edge="top" style="width:98%; margin-left:1%; margin-top:1rem;"
          user-assistance-density="compact" max-columns="4" direction="row"
          readonly="[[ $variables.trainVar === '<N>' ]]">

          <oj-input-text id="<field>Input" label-hint="<Label>" required="true" style="width:16rem;"
            user-assistance-density="compact" value="{{ $variables.<hdrVar>.<column> }}"
            disabled="[[ $variables.otherDisableVar ]]"
            validators="[[ $constants.<field>Validators ]]">
          </oj-input-text>
          <!-- dates dd-MMM-yyyy, amounts 3 decimals right aligned, LOVs, … (R18 §4.5) -->

        </oj-form-layout>
      </oj-validation-group>
    </div>
  </oj-bind-if>
  <!-- ==================== Step 1 - End ==================== -->

  <!-- Steps 2 … N-1: same markup, own ids / group / flag -->
</div>
<!-- ==================== Steps - End ==================== -->
```
Validators repeated on many fields go to page constants (`$constants.<field>Validators`) – the sample
inlines the same regExp / length array on every field.

---

## 4. Section attachment (single file per step)

```html
<oj-label id="<step>UploadLabel" for="<step>FilePicker" show-required="true">File Upload</oj-label>
<oj-file-picker id="<step>FilePicker" selection-mode="single" on-oj-select="[[$listeners.<step>FilePickerSelect]]">
  <oj-button slot="trigger" id="<step>UploadBtn" label="Upload" chroming="solid" class="oj-button-full-width"
    disabled="[[ $variables.trainVar == '<N>' || <step edit flag is false> ]]">
    <span slot="startIcon" class="oj-ux-ico-upload" style="color:white;"></span>
  </oj-button>
</oj-file-picker>

<oj-input-text id="<step>FileName" label-hint="File Name" style="width:16rem;" required="true" disabled="true"
  user-assistance-density="compact" value="{{ $variables.<attachObj>.P_DOCUMENT_NAME }}">
  <div slot="end">
    <oj-bind-if test="[[ $variables.fileDownload && $variables.<attachObj>.P_DOC_ID ]]">
      <oj-button id="<step>DownloadBtn" display="icons" chroming="borderless" label="Download"
        on-oj-action="[[$listeners.<step>DownloadAction]]">
        <span class="oj-ux-ico-download" slot="startIcon" style="color:#d35400;"></span>
      </oj-button>
    </oj-bind-if>
  </div>
</oj-input-text>

<oj-input-text id="<step>FileType" label-hint="File Type" style="width:16rem;" required="true" disabled="true"
  user-assistance-density="compact" value="{{ $variables.<attachObj>.P_DOCUMENT_TYPE }}">
</oj-input-text>
```
File checks before upload: PageModule `validateFile(file, $constants.SIZE_LIMIT)` (size + allowed /
blocked types, base code v2). Upload / download chains: R18 §11.

### 4.1 Read-only history table under a step (e.g. bank history)
Title bar left, Refresh right, table in the demo wrapper (ids `<child>SampleDemo` …, R18A-P1 §4 table
markup without Add / paging when the history is short). Read-only history with many rows ⇒ separate page (R18 Q9).

### 4.2 LOV search dialog (sample: bank / branch)
Read-only input with a search icon in `slot="end"` opens `#<lov>Dialog` (search box + `oj-table`,
`on-first-selected-row-changed` fills the header fields and closes the dialog). Use when the LOV list is
large and needs extra columns; otherwise `oj-select-single` with a collection template.

---

## 5. Bottom navigation bar (Close · Back · Next)

```html
<!-- ==================== Train Navigation - Start ==================== -->
<div class="oj-flex" slot="main" id="<pageId>TrainNav"
  style="justify-content: space-between; align-items: center; padding: 20px 0;">
  <div>
    <oj-bind-if test="[[ $variables.trainVar == 1 ]]">
      <oj-button id="trainCloseBtn" chroming="solid" label="Close" on-oj-action="[[$listeners.trainCloseBtnAction]]">
        <span class="oj-ux-ico-close" slot="startIcon"></span>
      </oj-button>
    </oj-bind-if>
    <oj-bind-if test="[[ $variables.trainVar != 1 && $variables.<hdrVar>.status_code !== 'PEN' ]]">
      <oj-button id="trainBackBtn" chroming="solid" label="Back" on-oj-action="[[$listeners.trainBackBtnAction]]">
        <span class="oj-ux-ico-back" slot="startIcon"></span>
      </oj-button>
    </oj-bind-if>
  </div>
  <div>
    <oj-bind-if test="[[ $variables.trainVar != '<N>' ]]">
      <oj-button id="trainNextBtn" chroming="solid" label="Next" on-oj-action="[[$listeners.trainNextBtnAction]]">
        <span class="oj-ux-ico-forward-next" slot="endIcon"></span>
      </oj-button>
    </oj-bind-if>
  </div>
</div>
<!-- ==================== Train Navigation - End ==================== -->
```
Submit is a toolbar action (R18B), not a button on the review step.

---

## 6. P2 chains (contracts – chain code not in the shared samples)

| Chain | Steps |
|---|---|
| `<pageId>TrainSelectChain` (`fromStep`, `toStep`) | `trainVar = toStep` (the train `disabled` flags already block invalid jumps) |
| `trainNextBtnAC` | `showMessages` on the current step group → not `valid` ⇒ notify, stay; required step attachment missing ⇒ notify; else optional `saveHeader` (confirm per app) → `trainVar = String(Number(trainVar) + 1)` |
| `trainBackBtnAC` | `trainVar = String(Number(trainVar) - 1)` |
| `trainCloseBtnAC` | open `#closeDialog` (Open / Ok / Cancel chains – R18A §5) |
| `setFormDisableState(context, taskId, statusCode)` (PageModule) | DRA / RIM / RIA / WR / PEN / REJ ⇒ sections editable; APR ⇒ locked + Revise shown; revision number > 0 ⇒ non-revisable sections locked |
| Revise (`editRevise` button, status APR) | Open `#revisionDialog` → Ok: revise endpoint → reload; Cancel: close |

⚠ The Next / Back / TrainSelect / Revise chain bodies were not in base code v2. Send them to copy
exactly; otherwise they are generated from this contract and marked TEMPLATE in the checklist.

---

## 7. Sample defects – do not copy
- Duplicate ids (`attachment-file-picker`, `attachment-file-name`, `attachment-file-type`, `iconOnlyBtn`,
  `searchBank`, `bankNameTbl`, `BttnOk` / `BttnCancel` in three dialogs) – every id unique (R18A H3).
- Same field with two `disabled` attributes (start / end date, duration).
- `badge.status` with `{{ }}` – use `[[ ]]`.
- Encrypted literal defaults in page JSON (`P_URL`, `P_APPLICATION_CODE`) – constants by name only,
  values never written in code or docs.
- `"tanker_master_id": "182"` default in a search object – no hard-coded ids.
- `approvalProcess.js` + `ProcessApi` calls in `approverMoreInfoAC` – replaced by ORDS endpoints (R18 Q6, R18B).
- `encryptAC` called with `lv_plain_text` – use the app's own parameter name, unchanged (R18 Q8).
- `developerUser` constant – not used.
- Two loading dialogs (`InProgressPopup`, `progressMsg`) + `loadingDialog` – keep one `#loadingDialog`.
- One shared `commonValidationState` for every approval dialog – one state per dialog (R18B §4.2).

## 8. P2 self-check (plus R18A §7)
- [ ] Train step `disabled` rules chain the previous groups + required attachments.
- [ ] Every step panel inside `oj-bind-if` on `trainVar`, review step shows all, `readonly`, `hide-required-icon`.
- [ ] One validation group per step, listed in `validation` and checked by Next and by the save chains.
- [ ] Bottom bar Close / Back / Next with unique ids; Submit only in the toolbar.
- [ ] §7 defects absent.

## Changelog
- 2026-12-08 – FINAL v1: from Tanker Master (base code v2) – train, step panels, single-file attachments, history table, LOV dialog, bottom bar, chain contracts, sample defects.
