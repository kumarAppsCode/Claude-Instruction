# R18E – Add / Edit "% Completed" Panel – v1

**Status:** v1 (2026-12-18). Built from the SMAC Request Add/Edit page (working sample).
**Part of R18.** Read with `R18_AddEdit_Advanced_Page.md`, `R18A_AddEdit_HTML_Layout.md` (+ pattern file) and `R18D_AddEdit_Corrections_Guardrail.md`.
**GitHub location:** `VBCS/reference/page-add-edit/R18E_AddEdit_Completion_Panel.md`

**Use it when:** an Add/Edit page has many mandatory items (fields, child lines, documents, declarations) and the user must see at a glance how much is done and what is still missing.

**Core idea:** the panel is **UI only and never saved**. One rules list decides what "complete" means. One generic function turns the rules into numbers. The HTML only displays the result. Only the rules list changes from one application to the next.

> Masking: no URL, host, instance name, credential, GUID or real e-mail appears here. E-mail placeholder is `zz.xx@yee.com`.

---

## 1. How it works (5 parts)

```
 form values / child lines / documents
              │
              ▼
   COMPLETION_RULES  (one line per mandatory item)   ← the ONLY part that changes per application
              │
              ▼
   getCompletion(ctx)  (generic, copy as is)
              │  returns { percent, filled, total, color, cards[], missing[] }
              ▼
   $variables.completionVar   (page variable, UI only)
              │
              ▼
   completionPanel (HTML)  ──click a missing item──►  onMissingItemClick chain
   big %, bar, per-card %, What is missing              (switch tab if needed → scroll to anchor)
```

| # | Part | File | Changes per application? |
|---|---|---|---|
| 1 | `COMPLETION_RULES` | Page JS | **Yes** – one line per mandatory item |
| 2 | `getCompletion(ctx)` | Page JS | No – copy as is |
| 3 | `completionVar` | Page JSON (variable) | No |
| 4 | `completionPanel` block + CSS | Page HTML | Only card ids / card title text |
| 5 | `onMissingItemClick` chain + `getTabForAnchor` + `scrollToId` | Chain + Page JS | Only the tab map |

---

## 2. Rules list (Page JS)

One rule per line. **Comment a line out to remove it** from the calculation. Add a line to add an item.

```javascript
// ==================== Completion rules - Start ====================
// One rule per line. Comment a line out to remove it from the % calculation (UI only, never saved).
// card = card name shown in the side panel, anchor = element id to scroll to.
const COMPLETION_RULES = [
  { id: 'cr_number', label: 'CR Number', card: 'Supplier Profile', anchor: 'cardSupplier', test: (c) => !!c.hdr.cr_number },
  { id: 'certifications', label: 'At least one quality certification', card: 'Certifications', anchor: 'cardCerts', test: (c) => (c.certs || []).length > 0 },
  { id: 'product_line', label: 'At least one product line', card: 'Product Lines', anchor: 'cardProducts', test: (c) => (c.products || []).length > 0 },
  // { id: 'documents', label: 'All documents uploaded', card: 'Documents', anchor: 'cardDocuments', test: (c) => (c.docs || []).length > 0 && (c.docs || []).every((d) => !!d.storage_path) },
  { id: 'decl_terms', label: 'Declaration: terms', card: 'Declarations', anchor: 'cardDeclare', test: (c) => (c.decl.terms || []).indexOf('Y') > -1 },
  { id: 'sign_name', label: 'Authorized Signatory Name', card: 'Declarations', anchor: 'cardDeclare', test: (c) => !!c.hdr.authorized_sign_name },
];
// ==================== Completion rules - End ======================
```

| Field | Meaning | Rule |
|---|---|---|
| `id` | Unique name of the rule | Unique inside the list |
| `label` | Text under "What is missing" | Short, written for the end user |
| `card` | Group name shown with its own % | Same text on every rule of the group. Order of first use = order in the panel |
| `anchor` | Element id to scroll to on click | Must be a real element id on the page (see §6) |
| `test` | `(c) => true` when the item is complete | Must return true / false and never throw (errors count as "not complete") |

### 2.1 The data object `c` passed to every `test`

| Key | Source | Typical test |
|---|---|---|
| `c.hdr` | header record variable (`<hdrVar>`) | `!!c.hdr.model_number` |
| `c.certs` | multi-select checkbox variable (array) | `(c.certs \|\| []).length > 0` |
| `c.decl` | declaration checkbox object (arrays of `'Y'`) | `(c.decl.terms \|\| []).indexOf('Y') > -1` |
| `c.products` | child line rows (any child table, rename as needed) | `(c.products \|\| []).length > 0` |
| `c.docs` | document rows | `(c.docs \|\| []).every((d) => !!d.storage_path)` |

A new child table needs a new key. Add it in `getCompletion` (`const c = { ... }`) and in the `ctx` passed by the chains (§4).

### 2.2 Test patterns

| Item | Test |
|---|---|
| Text / LOV field filled | `!!c.hdr.<column>` |
| Number must be > 0 | `Number(c.hdr.<column>) > 0` |
| At least one child line | `(c.<lines> \|\| []).length > 0` |
| All documents uploaded | `(c.docs \|\| []).length > 0 && (c.docs \|\| []).every((d) => !!d.storage_path)` |
| Checkbox accepted | `(c.decl.<name> \|\| []).indexOf('Y') > -1` |
| At least one multi-select value | `(c.certs \|\| []).length > 0` |
| Only for some request types | `c.hdr.<type> !== 'X' \|\| !!c.hdr.<column>` (passes when not applicable) |

---

## 3. Calculation (Page JS) – copy as is

```javascript
    // ==================== % completed (UI only, never saved) ====================
    getCompletion(ctx) {
      try {
        const c = { hdr: ctx.hdr || {}, certs: ctx.certs || [], decl: ctx.decl || {}, products: ctx.products || [], docs: ctx.docs || [] };
        const cardMap = {};
        const cardOrder = [];
        const missing = [];
        let filled = 0;
        COMPLETION_RULES.forEach((r) => {
          let ok = false;
          try { ok = !!r.test(c); } catch (e) { ok = false; }
          if (!cardMap[r.card]) {
            cardMap[r.card] = { name: r.card, filled: 0, total: 0, percent: 0, anchor: r.anchor };
            cardOrder.push(r.card);
          }
          cardMap[r.card].total += 1;
          if (ok) {
            cardMap[r.card].filled += 1;
            filled += 1;
          } else {
            missing.push({ id: r.id, label: r.label, card: r.card, anchor: r.anchor });
          }
        });
        const total = COMPLETION_RULES.length;
        const percent = total === 0 ? 0 : Math.round((filled / total) * 100);
        const cards = cardOrder.map((n) => {
          const k = cardMap[n];
          k.percent = k.total === 0 ? 0 : Math.round((k.filled / k.total) * 100);
          return k;
        });
        const color = percent >= 100 ? '#1b8a4a' : percent >= 50 ? '#d98a00' : '#7a8f91';
        return { percent: percent, filled: filled, total: total, color: color, cards: cards, missing: missing };
      } catch (e) {
        return { percent: 0, filled: 0, total: 0, color: '#7a8f91', cards: [], missing: [] };
      } finally {
        // nothing to release
      }
    }
```

Behaviour to remember:
- **Total = number of active rules.** Commenting a rule out lowers the total; every percent is recalculated on the new total.
- **Overall % = filled ÷ total** (not the average of the card percents).
- **Colour:** green at 100%, orange at 50% or more, grey below 50%.
- A `test` that throws is treated as "not complete"; it never breaks the page.

---

## 4. Variable + when to recalculate

### 4.1 Page JSON variable

```json
"completionVar": {
  "type": {
    "percent": "number", "filled": "number", "total": "number", "color": "string",
    "cards": [ { "name": "string", "filled": "number", "total": "number", "percent": "number", "anchor": "string" } ],
    "missing": [ { "id": "string", "label": "string", "card": "string", "anchor": "string" } ]
  },
  "description": "UI only, not persisted. % completed calculated by getCompletion from the form values, child lines and documents. The What is missing block is hidden when missing is empty",
  "defaultValue": { "percent": 0, "filled": 0, "total": 0, "color": "#7a8f91", "cards": [], "missing": [] }
}
```

### 4.2 Event listener for the click

```json
"missingItemClickAction": {
  "chains": [ { "chain": "onMissingItemClick", "parameters": { "event": "{{$event}}", "anchor": "{{ $current.data.anchor }}" } } ]
}
```

### 4.3 Where to call `getCompletion`

The panel only changes when a chain recalculates and assigns `completionVar`. Add one step "Call `getCompletion` → assign `$variables.completionVar`" in each of these places:

| Trigger | Chain (typical name) |
|---|---|
| After the header is loaded | `loadHeader` / `vbAfterNavigateListener` |
| Any header field changes | `onFormValueChange` (all `on-value-changed` fields point to it) |
| Child line saved / deleted | child save / delete chains and refresh chain |
| Document uploaded / deleted / refreshed | attachment chains |

The call (in a chain step, parameters from page variables):

```javascript
$variables.completionVar = $functions.getCompletion({
  hdr: $variables.<hdrVar>,
  certs: $variables.<certVar>,
  decl: $variables.<declObj>,
  products: $variables.<lineADP>.data || [],
  docs: $variables.<attachADP>.data || []
});
```

Rule: **every field that has a rule must fire `on-value-changed="[[$listeners.formValueChangeAction]]"`**, otherwise the percent does not update while the user types.

---

## 5. HTML (panel) and CSS

Place the panel as the **third box of row 1** (see `R18A_AddEdit_HTML_Layout.md`), or as a side column. The block never contains logic: it only reads `completionVar`.

```html
<div class="smac-side-wrap">
<!-- ==================== % completed side panel - Start (UI only, never saved) ==================== -->
<div id="completionPanel" class="smac-side oj-panel oj-panel-shadow-md" style="border: 2px solid #01474d; border-radius: 8px;">
  <div class="smac-card-title">% Completed</div>
  <div style="padding: 1rem;">
    <div class="smac-big" :style="[[ {color: $variables.completionVar.color} ]]"><oj-bind-text value="[[ $variables.completionVar.percent + '%' ]]"></oj-bind-text></div>
    <div class="smac-bar"><div id="completionBar" :style="[[ {width: $variables.completionVar.percent + '%', background: $variables.completionVar.color} ]]" class="smac-bar-fill"></div></div>
    <div class="smac-sub"><oj-bind-text value="[[ $variables.completionVar.filled + ' of ' + $variables.completionVar.total + ' items complete' ]]"></oj-bind-text></div>
    <oj-bind-for-each data="[[ $variables.completionVar.cards ]]">
      <template>
        <div class="smac-card-row"><span><oj-bind-text value="[[ $current.data.name ]]"></oj-bind-text></span><span><oj-bind-text value="[[ $current.data.percent + '%' ]]"></oj-bind-text></span></div>
      </template>
    </oj-bind-for-each>
    <div class="smac-missing-title" :style="[[ {display: $variables.completionVar.missing.length ? 'block' : 'none'} ]]">What is missing</div>
    <oj-bind-for-each data="[[ $variables.completionVar.missing ]]">
      <template>
        <div class="smac-missing" on-click="[[$listeners.missingItemClickAction]]"><oj-bind-text value="[[ $current.data.label ]]"></oj-bind-text></div>
      </template>
    </oj-bind-for-each>
  </div>
</div>
<!-- ==================== % completed side panel - End ==================== -->
</div>
```

CSS (page `<style>`):

```css
.smac-side-wrap { min-width: 0; }
.smac-side-wrap .smac-side { height: 100%; box-sizing: border-box; }
.smac-big { font-size: 2.5rem; font-weight: bold; text-align: center; }
.smac-bar { height: 10px; background: #e3e8ea; border-radius: 5px; margin: 0.25rem 0; overflow: hidden; }
.smac-bar-fill { height: 10px; border-radius: 5px; }
.smac-sub { text-align: center; font-size: 0.8rem; color: #555; margin-bottom: 0.5rem; }
.smac-card-row { display: flex; justify-content: space-between; font-size: 0.85rem; padding: 2px 0; }
.smac-missing-title { margin-top: 0.75rem; font-weight: bold; font-size: 0.85rem; }
.smac-missing { font-size: 0.8rem; color: #8a4b00; cursor: pointer; padding: 2px 0; }
.smac-missing:hover { text-decoration: underline; }
```

When nothing is missing, the "What is missing" title is hidden (display none) and the list is empty, so no message appears.

---

## 6. Click on a missing item (chain + Page JS)

Each `anchor` must be the id of an element on the page (card or field). If that element is inside a **tab** (`oj-switcher`), the tab must be selected first; a hidden slot (`display: none`) cannot be scrolled to.

### 6.1 Page JS

```javascript
    // Tab that holds the card; '' = card is outside the tabs
    getTabForAnchor(anchor) {
      try {
        const map = { cardProducts: 'productTab', cardDocuments: 'attachTab' };   // <anchor>: '<tabId>'
        return map[anchor] || '';
      } catch (e) {
        return '';
      } finally {
        // nothing to release
      }
    }

    // Waits (max ~2 s) until the element is visible (tab switched), then scrolls to it
    scrollToId(id) {
      return new Promise((resolve) => {
        let tries = 0;
        let timer = null;
        try {
          timer = setInterval(() => {
            try {
              const el = document.getElementById(id);
              const visible = !!(el && el.offsetParent !== null);
              if (visible || tries++ > 20) {
                clearInterval(timer);
                if (visible) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
                resolve(visible);
              }
            } catch (e1) {
              clearInterval(timer);
              console.error('scrollToId', id, e1);
              resolve(false);
            }
          }, 100);
        } catch (e) {
          console.error('scrollToId', id, e);
          resolve(false);
        } finally {
          // interval is cleared inside the callback
        }
      });
    }
```

### 6.2 Chain `onMissingItemClick`

```javascript
define(['vb/action/actionChain', 'vb/action/actions', 'vb/action/actionUtils'], (ActionChain, Actions, ActionUtils) => {
  'use strict';

  class onMissingItemClick extends ActionChain {
    /**
     * Switches to the tab of the clicked missing item (if any) and scrolls to its card.
     * @param {Object} context
     * @param {Object} params
     * @param {object} params.event
     * @param {string} params.anchor
     */
    async run(context, { event, anchor }) {
      const { $page, $flow, $application, $constants, $variables, $functions } = context;
      try {
        const tab = $functions.getTabForAnchor(anchor);
        if (tab && $variables.selectedTab !== tab) {
          $variables.selectedTab = tab;
        }
        await $functions.scrollToId(anchor);
      } catch (error) {
        console.error('onMissingItemClick', error);
      } finally {
        // nothing to release
      }
    }
  }
  return onMissingItemClick;
});
```

Needs the variable `selectedTab` (string, default = first tab li id) bound to `oj-tab-bar selection` and `oj-switcher value` (see `R18A_P1_Section_Cards_CIC.md` §4).

---

## 7. New application – step by step

1. Copy §3 (`getCompletion`), §5 (HTML + CSS), §6 (scroll helpers + chain) and the variable in §4.1.
2. In the checklist (Step 2) add a section **"Completion rules"**: one row per rule with `id`, `label`, `card`, `anchor`, test. The user reviews it before any code.
3. Write `COMPLETION_RULES` from the approved rows.
4. Check that every `anchor` is a real element id on the page (cards: `card<Name>`; fields: the input id).
5. Put every card that sits inside a tab into `getTabForAnchor`.
6. Add the `getCompletion` call to the chains in §4.3 and pass every data source the tests use.
7. Make sure every ruled field fires `on-value-changed`.
8. Test with an empty record (low %, full missing list), a half-filled record, and a full record (100%, green, no "What is missing").

---

## 8. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Rule added, but the field has no `on-value-changed` | % does not update while typing | Point the field to `formValueChangeAction` |
| `anchor` does not match an element id | Click on the missing item does nothing | Use the real id |
| Card inside a tab, tab not switched | Click works only when that tab is open | `getTabForAnchor` + `selectedTab` (§6) |
| New child table, but not passed in `ctx` | That rule is always "missing" | Add the key in `getCompletion` and in the chain call |
| Required field in the HTML without a rule | Panel shows 100% while a required field is empty | Add a matching rule (the panel does **not** read `required="true"`) |
| Rule commented out, total forgotten | Percent changes (total is now smaller) | Expected; tell the business |
| Completion stored in the database | Stale values, extra columns | Never save it; recalculate on screen |
| Logic put in the HTML | Hard to change, differs per page | HTML only binds `completionVar` |

---

## 9. Self-check

- [ ] `COMPLETION_RULES` written from the approved checklist rows; unique ids; correct `card` names.
- [ ] Every `anchor` is an existing element id; tab cards are in `getTabForAnchor`.
- [ ] `completionVar` variable has a description and the default value from §4.1.
- [ ] `getCompletion` called after header load, field change, child change and document change.
- [ ] Every ruled field has `on-value-changed`.
- [ ] Panel HTML contains no logic; "What is missing" hidden at 100%.
- [ ] `onMissingItemClick` has try / catch / finally and awaits `scrollToId`.
- [ ] Tested with empty, partial and full records.
