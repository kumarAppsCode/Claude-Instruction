# 05 Delivery Format Guardrail

Where to keep it: `VBCS/AI VBCS_Instruction/05_Delivery_Format_Guardrail.md` (branch `main`).
Also add one line for it in `00_README_Index.md` and one line in `02_Development_Checklist.md` (step "Review checklist before code").
It defines HOW the work is reviewed and delivered. It does not change the code rules in `vbcs_guardrail_main.md`.
Worked example: SMAC Request Search page (`smac-start`, flow `smac`).

---

## 1. Order of work (no code before the review is confirmed)

1. Understand the request and read the framework from GitHub.
2. Step 2 checklist: HTML answer form. The developer answers and writes "approved".
3. Step 3 HTML REVIEW CHECKLIST (before any code). Claude lists everything it is going to generate. See section 2.
4. The developer reviews, marks OK / Change / Missing, adds comments and pastes the review back.
5. Claude updates the review checklist with the comments and sends it again if anything changed.
6. Only when the developer confirms ("confirmed" / "generate"), Claude generates the code in this order:
   page JSON (with eventListeners, searchContext and imports) -> HTML -> CSS -> JS (single file) -> events -> validation and test list.
7. After generation, Claude checks that the code matches the confirmed review checklist and lists any difference.

No JSON, HTML, CSS or JS is written before step 6. "SKIP CHECKLIST" is the only exception, and only if the developer writes it.

## 2. HTML review checklist (sent BEFORE code generation)

Purpose: the developer sees what will be generated, confirms it, and adds anything missing, so nothing is rework after the code.
It is a plan page, not a code page.

1. One self-contained HTML file (or one published page) with these sections, each row says what WILL be generated:
   - Files that will be generated (JSON, HTML, CSS, each JS)
   - Table columns: header, source field, template, frozen edge
   - Buttons, icons and elements, with the event and chain each will use
   - Dialogs, with separate Open / Ok / Cancel chains
   - Action chains: name and purpose in plain words (example: "createBtnOkAC - saves the header through the process endpoint, then opens Add/Edit")
   - Event listeners: listener -> chain -> purpose
   - SDPs and endpoints (endpoint id only), filters, variables, constants
   - Assumptions: everything not confirmed, marked "check this"
   - Validation list and developer test list (what will be tested)
   - Add-items box for things the developer wants added
2. Every row has: name, purpose, and a select `OK / Change / Missing` plus a comment box.
3. "Copy review" button builds one text block (OK count, then each Change / Missing item with its comment) to paste back into chat.
4. Do not show finished code in this page. A short "what it does" is enough.
5. Never put real secrets, hosts or e-mails in the page.

## 3. After the review

1. Apply every `Change` and `Missing` item to the plan first, then to the code.
2. Items marked OK with a comment (example: "I will add the values later") stay as open assumptions; do not invent the value.
3. If the comment changes the scope (example: a new About column), update the review checklist and ask for confirmation again before generating.

## 4. Single JS file (copy and paste)

1. Never deliver JS as a zip or as many separate files.
2. Deliver ONE markdown file `<APP>_<NN>_all_JS.md` with every JS of the page.
3. Structure: title, index (PageModule first, then chains in page-flow order), then one section per file with heading `## <chainName> (Page -> JavaScript | Page -> Action Chains)` and the code in one ```javascript block.
4. `PageModule` goes in Page -> JavaScript. Every other file goes in Page -> Action Chains, file name = chain name.
5. Before sending, check: chains in the file equal chains used in the page JSON; `node --check` passes for every block; every block has try/catch/finally; no real endpoint, host, secret, GUID or e-mail (use endpoint ids and `zz.xx@yee.com`).

Example: `SMAC_07_all_JS.md` = PageModule + 22 chains.

## 5. Everything inside the page JSON

1. `eventListeners`, `searchContext` default values and `imports` (components and css) are inside the page JSON. No separate file to merge by hand.
2. Every CSS file used by the page is mapped in `imports.css`. If the app CSS file name is not known, ask; do not guess silently.
3. Every page variable has a `description`. SDPs use `endpoint` AND `fetchChain`.
4. The HTML has every event wired to a listener (`on-oj-action`, `on-click`, `on-value` ...). Ids without events are not acceptable.
5. Cross-check before sending: every `$listeners.*` in HTML exists in `eventListeners`; every `$variables.*` and `$constants.*` exists in the JSON; every chain a listener uses exists as a JS file.
