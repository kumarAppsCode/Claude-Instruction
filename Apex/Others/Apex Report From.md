# Oracle APEX: Form and Report Steps

Reference app: Application 501. Report = Page 2, form (modal) = Page 3, table `FS_HOTEL_T`.
Region and Wilayat table/column names are examples. Replace them with your own.

## Interactive Report page (Page 2)

**1. Region**

1. Create a region and set **Type** = *Interactive Report*.
2. Set **Source → Type** = *Table / View* and **Table Name** = `FS_HOTEL_T`.
3. Set **Order By Clause** = `HOTEL_ID DESC`.

**2. Columns**

1. `HOTEL_ID`: **Type** = *Hidden*.
2. `ACTIVE_YN`: **Type** = *Plain Text*. Set **Column Formatting → HTML Expression**:

```html
<span class="active-mark active-#ACTIVE_YN#" role="img" aria-label="#ACTIVE_YN#" title="#ACTIVE_YN#"></span>
```

3. Number column: **Format Mask** = `FM999G999G990D000`

**3. CSS** (page level: **CSS → Inline**)

```css
.active-mark { font-size: 16px; font-weight: bold; }
.active-Y::before { content: "\2714"; color: #2e9e4f; }  /* green tick */
.active-N::before { content: "\2716"; color: #d93025; }  /* red cross */
```

**4. Edit icon**

1. Select the report region → **Attributes → Link**.
2. Set **Link Column** = *Link to Custom Target*.
3. Target: Page `3`, Set Items `P3_HOTEL_ID` = `#HOTEL_ID#`, Clear Cache `3`.

**5. Create button**

1. Add button `CREATE` to the report region, position *Right of Interactive Report Search Bar*.
2. Set **Action** = *Redirect to Page in this Application*, Page `3`, **Clear Cache** = `3`.

**6. Refresh after the dialog closes**

1. Create a Dynamic Action: **Event** = *Dialog Closed*, **Type** = *Immediate*.
2. **Selection Type** = *Region*, then choose the report region.
3. True action: **Refresh**, affected region = the report.

**7. Sort default**

1. Run the page → **Actions → Data → Sort** → set column and direction.
2. **Actions → Report → Save Report → As Default Report Settings → Primary**.

A saved sort overrides the Order By Clause.

## Button opens another page

**No code (most common):**

1. Open the page in Page Designer and select the button.
2. Set **Behavior → Action** to *Redirect to Page in this Application*.
3. Click **Target** and choose the page number.
4. Under **Set Items**, pass values if needed. Example: Name `P5_ID`, Value `&P2_ID.`
5. Set **Clear Cache** to the target page number so old values don't carry over.

`&P2_ID.` is read when the page is rendered. It does not pick up a value the user changed afterwards.

**Dynamic Action (when you need a condition first):**

1. Set the button **Action** to *Defined by Dynamic Action*.
2. Create a Dynamic Action on the button's **Click** event.
3. Add a True Action of type **Execute JavaScript Code**:

```javascript
apex.navigation.redirect(
  apex.util.makeApplicationUrl({
    pageId: 5,
    items: { P5_ID: apex.item("P2_ID").getValue() }
  })
);
```

Use this only for a **normal** target page. It fails with a session state protection error if the target item or page requires a checksum. It does not open a modal page as a dialog.

## Open as a popup (modal dialog)

1. On the target page, set **Page Mode** to *Modal Dialog*.
2. On the button, use *Redirect to Page in this Application* as above.
3. To refresh the calling page, create a Dynamic Action with event **Dialog Closed** (see Refresh report).

## LOV (drop-down list)

1. Select `P3_REGION_ID`.
2. Set **Type** to *Select List*.
3. Set **List of Values → Type** to *SQL Query*:

```sql
select region_name d, region_id r
from   fs_region_t
order  by region_name
```

## Dependent LOV

1. Select `P3_WILAYAT_ID` and set **Type** to *Select List*.
2. Enter the query:

```sql
select wilayat_name d, wilayat_id r
from   fs_wilayat_t
where  region_id = :P3_REGION_ID
order  by wilayat_name
```

3. Set **Cascading List of Values → Parent Item(s)** to `P3_REGION_ID`.

No Dynamic Action is needed.

## Set Region Name (Dynamic Action)

1. Right-click `P3_REGION_ID` → **Create Dynamic Action** (event *Change*).
2. True action: **Set Value**, **Set Type** = *SQL Statement*:

```sql
select region_name from fs_region_t where region_id = :P3_REGION_ID
```

3. **Items to Submit** = `P3_REGION_ID`.
4. **Affected Elements** = `P3_REGION_NAME`.
5. On `P3_REGION_NAME`: **Type** = *Hidden*, **Value Protected** = *Off*.

Repeat for the Wilayat name.

## Create, Save and Delete buttons

All three use **Action** = *Submit Page*.

| Button | Database Action | Execute Validations | Server-side Condition |
|---|---|---|---|
| Create | SQL INSERT action | On | Item is NULL: `P3_HOTEL_ID` |
| Save | SQL UPDATE action | On | Item is NOT NULL: `P3_HOTEL_ID` |
| Delete | SQL DELETE action | Off | Item is NOT NULL: `P3_HOTEL_ID` |

For Delete, also set **Requires Confirmation** = *On*.

## Cancel button

1. Right-click **Cancel** → **Create Dynamic Action** (event *Click*).
2. True action: **Cancel Dialog**.

## Processes (form page, in this order)

1. **Form - Automatic Row Processing**
2. **Set Audit Dates** (Execute Code). Condition: *Request is contained in Value* `CREATE,SAVE`

```sql
update fs_hotel_t
set    creation_date    = case when :REQUEST = 'CREATE'
                               then sysdate else creation_date end,
       last_update_date = sysdate
where  hotel_id = :P3_HOTEL_ID;
```

3. **Close Dialog**. Condition: `CREATE,SAVE,DELETE`

## Refresh report after the dialog closes (report page)

1. **Dynamic Actions** tab → right-click **Dialog Closed** → **Create Dynamic Action**.
2. **Selection Type** = *jQuery Selector*, value `body`.
3. True action: **Refresh**, Region = your Interactive Report.

## Newest record first

1. Run the page → **Actions → Data → Sort**.
2. Choose **Hotel Id**, *Descending*.
3. **Actions → Report → Save Report → As Default Report Settings → Primary**.

## Dynamic Action or Process?

- **Dynamic Action:** runs in the browser while the user is on the page.
- **Process:** runs on the server, for saving and database work.

## Common problems

| Problem | Fix |
|---|---|
| Session state protection violation on `P3_REGION_NAME` | Value Protected = Off |
| Report does not refresh | Put the Dialog Closed action on the report page, not the form page |
| New record not at top | Change the saved report sort; it overrides Order By Clause |
| Commented-out item breaks an action or query | Use type Hidden instead |
