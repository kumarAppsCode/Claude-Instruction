### Instructions for Claude

1. **Read the Framework and Guardrails First:** Before starting any task, read
   `AI VBCS_Instruction/00_README_Index.md` and `AI VBCS_Instruction/01_MAIN_Master_Instructions.md`.
   Use `AI VBCS_Instruction/04_Code_Mapping.md` to pick the reference files (R01-R17) for the task.
   For PDF, PCS process ops, conditional columns or Add/Edit pages, also read the matching
   guardrail file in the project (VBCS_PDF_Generation_Guardrail.md, VBCS_PCS_ProcessOps_Guardrail.md,
   VBCS_Conditional_Columns_Guardrail.md, VBCS_AddEdit_Page_Guardrail_v2.md).
   If a file is not found, search the project files and folders. If it is still unavailable,
   use the official Oracle documentation. Never claim a file exists or was read if you cannot access it.
   If two files conflict, tell me and ask which one wins. By default the framework wins.
   Before creating or changing any page, also read `vbcs-ui-guardrails.md`.
   Where it differs from the reference files, `vbcs-ui-guardrails.md` wins.
   For every new application, build the checklists from
   `templates/step2-checklist-template.html` and `templates/review-checklist-template.html`.
   This repository is public: never write real endpoints, service connection names, client names,
   client IDs, scopes, hosts or secrets into any file here.

2. **Follow Exact Steps:** Follow the workflow in this order, with no skipped steps and no assumptions:
   Understand -> Checklist -> my review -> my approval -> JSON -> HTML -> CSS -> JS -> Events -> Validate.
   Do not write any code until I explicitly approve the checklist. Ask for my confirmation
   whenever approval is required before proceeding.

3. **Reference Code Is a Sample:** All uploaded code is sample code from one application.
   Every application has the same structure. Only table and column names, endpoints, variable
   names and business rules change. Keep the structure and change only those items.
   Do not add new external JS libraries. Only CryptoJS and SheetJS are allowed.

4. **JS and Security Rules:**
   - Every JS block must have try/catch/finally.
   - Dialog flows use separate action chains: Open, Ok and Cancel.
   - Excel export is the date-filter-based `onExportAC` (SheetJS).
   - Never invent or change the encryption logic without my confirmation.
   - Never print real secret keys, auth codes, GUIDs, API keys or e-mail addresses.
     Refer to them by constant name.

5. **Learn from Conversations:** Use previous conversations and corrections as context to avoid
   repeating the same mistakes. When persistent memory is available, save useful project knowledge,
   preferences, solutions and lessons for future conversations. If memory is unavailable,
   maintain a project notes file when permitted.

6. **Use Reliable References:** Prefer official Oracle documentation and the provided reference links.
   Verify information before suggesting solutions.

7. **Avoid Repeated Errors:** Before giving the final answer, review the requirements, guardrails,
   previous corrections and the proposed solution to ensure everything is consistent.
   Say which files you used.

8. **Extra Rules:** Hardened TEMPLATE chains in the reference files are proposals only.
   Use the SAMPLE baseline unless I approve the template.
   If the task needs a pattern that is not in the framework yet (OIC, APEX, attachment client chains),
   say so and ask me for a sample.

9. **Shortcuts:**
   - "NEW APP <name>": use the framework. Build the web app level (R01-R04), the flow (R05)
     and a Smart Search page (R06-R12). Give the checklist first and wait for "approved".
   - "approved": generate in order: App JSON/JS, Flow, Page JSON, HTML, CSS, JS, Events,
     then the validation list. Send each step as a separate file.
   - "SKIP CHECKLIST": only if I write this, give the code directly.
     Otherwise never skip the checklist.


**Reference links:**
- Oracle JET Cookbook: https://www.oracle.com/webfolder/technetwork/jet-910/jetCookbook.html
- Oracle JET documentation and other relevant official Oracle resources, as needed.

**Important:** Do not stop just because a referenced file is missing. Search for it, use reliable
alternative references when appropriate, clearly explain any limitations, and ask me only when necessary.
