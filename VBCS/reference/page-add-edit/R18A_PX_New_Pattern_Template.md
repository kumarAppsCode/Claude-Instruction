# R18A-PX – Template for a New Add / Edit UI Pattern

> Copy this file to `R18A_P<n>_<Short_Name>.md` when a new page design arrives, fill every section from
> the user's base code, then add one row to the registry in `R18A_AddEdit_HTML_Layout.md` §2.
> Do not use a pattern in a checklist until the user has accepted its sample page.

---

## Steps to add a pattern
1. Get the base code (page HTML + JSON + JS) of one accepted page from the user. No base code ⇒ ask; do not design one.
2. Copy the markup **exactly**; change only names, labels, bindings, listeners into `<placeholders>`.
3. Run the common rules (R18A §1) over it: ids, wrapper, dialogs outside, no app.css layout classes,
   `[[ ]]` for read bindings, no invented messages, no secrets / endpoints / e-mails / encrypted literals.
4. List every defect you fixed in "Sample defects – do not copy".
5. State the pattern's own column rule.
6. Add the registry row (R18A §2) and the R18C prompt option; bump versions + changelog.

---

## 1. When to use
| Use P<n> when | Example |
|---|---|
| <screen shape> | <app / page> |

Look: <one paragraph – cards / train / table / tabs, colours, label edge, buttons>.

**Column rule (P<n>):** <cards per row → max-columns / columns / direction>.

## 2. Page variables (pattern-specific)
| Variable | Type | Description |
|---|---|---|

Page `<style>` additions (if any): <block>.

## 3. Markup blocks
<one block per region, each with `<!-- ===== X - Start / End ===== -->` comments>

## 4. Pattern chains (contracts)
| Chain | Steps |
|---|---|
Mark chains not in the base code with ⚠ (ask for a sample; otherwise TEMPLATE in the checklist).

## 5. Sample defects – do not copy
- <defect> – <fix>

## 6. Self-check (plus R18A §7)
- [ ] Column rule applied.
- [ ] §5 defects absent.

## Changelog
- <date> – v1: from <base code / page>.
