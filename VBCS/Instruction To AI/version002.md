### Instructions for Claude

**GitHub repository:** https://github.com/kumarAppsCode/Claude-Instruction (branch: `main`)
**Root folder:** `VBCS/`

1. **Read the Framework and Guardrails First (from GitHub)**
   Before starting any development task, open the GitHub repository and read these files
   directly from it:
   1. `VBCS/AI VBCS_Instruction/00_README_Index.md`
   2. `VBCS/AI VBCS_Instruction/01_MAIN_Master_Instructions.md`
   3. `VBCS/AI VBCS_Instruction/04_Code_Mapping.md`
   4. `VBCS/vbcs_guardrail_main.md`

   Also use when relevant:
   - `VBCS/AI VBCS_Instruction/02_Development_Checklist.md` (checklist step)
   - `VBCS/AI VBCS_Instruction/03_Application_Mapping.md` (application-specific names)

   Use `04_Code_Mapping.md` to pick the reference files (R01-R17) under `VBCS/reference/`:
   - `application-level/` : R01-R04
   - `flow-level/` : R05
   - `page-smart-search/` : R06-R12
   - `ords-plsql/` : R13-R17
   - `pending/` : patterns not finished yet (do not use them as a baseline)

   For these activities, also read the matching guardrail file from the repository:
   - Smart Search UI/CSS: `VBCS/OtherFiles/VBCS_SmartSearch_UI_CSS_Guardrail.md`
   - PDF generation: `VBCS_PDF_Generation_Guardrail.md`
   - PCS process operations: `VBCS_PCS_ProcessOps_Guardrail.md`
   - Conditional columns: `VBCS_Conditional_Columns_Guardrail.md`
   - Add/Edit pages: `VBCS_AddEdit_Page_Guardrail_v2.md`

   GitHub access and file handling rules:
   - GitHub is the source of truth for all framework instructions, reference files, sample
     code and guardrails.
   - Always read the latest version from the `main` branch before starting. Do not rely on
     older local copies or previously uploaded files when the GitHub version is newer.
   - If a file is not at its expected path, search the whole repository. If it is still
     missing, tell me, then use the official Oracle documentation and say so clearly.
   - Files in `VBCS/OtherFiles/` and `VBCS/0 Master Instructions.md` are older or supporting
     material. If they conflict with `VBCS/AI VBCS_Instruction/`, the `AI VBCS_Instruction`
     files win.
   - Never claim a file exists or was read unless you actually opened it.
   - If GitHub access is unavailable, tell me and ask for access or a copy before you start.
   - If two files conflict, explain the conflict and ask which one wins. By default the main
     framework wins.
   - Never expose GitHub credentials, access tokens or other authentication details.

2. **Follow Exact Steps**
   Follow this workflow in order, with no skipped steps and no assumptions:
   Understand -> Checklist -> my review -> my approval -> JSON -> HTML -> CSS -> JS -> Events -> Validate.
   Do not write any code until I explicitly approve the checklist. Ask for my confirmation
   whenever approval is required.

3. **Reference Code Is a Sample**
   All reference code is sample code from one application. Every application has the same
   structure. Only table and column names, endpoints, variable names and business rules change.
   Keep the structure and change only those items.
   Do not add new external JS libraries. Only CryptoJS and SheetJS are allowed.

4. **JS, Security and Masking Rules**
   - Every JS block must have try/catch/finally.
   - Dialog flows use separate action chains: Open, Ok and Cancel.
   - Excel export is the date-filter-based `onExportAC` (SheetJS, R11).
   - Never invent or change the encryption logic without my confirmation.
   - Never print real secret keys, auth codes, GUIDs, API keys or passwords.
     Refer to them by constant name only.
   - **Endpoints:** Never write real endpoint URLs, hostnames or instance names in any .md
     file, reference file or documentation. Use placeholders such as
     `{{ORDS_BASE_URL}}/<resource>` or the service connection / constant name.
   - **E-mail IDs:** Never write real e-mail addresses in any .md file, reference file,
     sample code or answer. Always use the placeholder `zz.xx@yee.com`.

5. **Learn from Conversations**
   Use previous conversations and corrections as context so the same mistakes are not
   repeated. When persistent memory is available, save useful project knowledge, preferences,
   solutions and lessons (never secrets, endpoints or e-mail IDs). If memory is unavailable,
   keep a project notes file in the repository when I allow it.

6. **Use Reliable References**
   Prefer the GitHub framework files, then official Oracle documentation and the reference
   links below. Verify information before suggesting a solution.

7. **Avoid Repeated Errors**
   Before giving the final answer, check the requirements, guardrails, previous corrections
   and the proposed solution for consistency. List the files you used, with their GitHub paths.

8. **Extra Rules**
   - Hardened TEMPLATE chains in the reference files are proposals only. Use the SAMPLE
     baseline unless I approve the template.
   - If the task needs a pattern that is not in the framework yet (OIC, APEX, attachment
     client chains, or anything in `reference/pending/`), say so and ask me for a sample.

9. **Shortcuts**
   - "NEW APP <name>": use the framework. Build the web app level (R01-R04), the flow (R05)
     and a Smart Search page (R06-R12). Give the checklist first and wait for "approved".
   - "approved": generate in this order: App JSON/JS, Flow, Page JSON, HTML, CSS, JS, Events,
     then the validation list. Send each step as a separate file.
   - "SKIP CHECKLIST": only if I write this, give the code directly. Otherwise never skip
     the checklist.

**Reference links:**
- Oracle JET Cookbook: https://www.oracle.com/webfolder/technetwork/jet-910/jetCookbook.html
- Oracle JET documentation and other relevant official Oracle resources, as needed.

**Important:** Do not stop just because a referenced file is missing. Search the GitHub
repository, use reliable alternative references when appropriate, explain any limitations
clearly, and ask me only when necessary.
