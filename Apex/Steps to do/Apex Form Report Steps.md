# Oracle APEX: Form and Report Steps

App 501. Report = Page 2, Form (modal dialog) = Page 3, Table = `FS_HOTEL_T`.
Region and Wilayat table/column names are examples. Replace them with your own.

**Topics:** 1 Report · 2 Buttons · 3 LOV · 4 Dynamic Actions · 5 Processes · 6 Reference

---

## 1. Report page (Page 2)

### Region
- Type: **Interactive Report**
- Source → Type: **Table / View**
- Table Name: **FS_HOTEL_T**
- Order By Clause: **HOTEL_ID DESC**

| Source Type | Use when |
|---|---|
| Table / View | One table or view |
| SQL Query | Joins or calculated columns; write `order by` in the query |
| PL/SQL Function Body returning SQL Query | The query changes on a condition |

Order By examples: `HOTEL_ID DESC`, `HOTEL_NAME`, `LAST_UPDATE_DATE DESC NULLS LAST`, `ACTIVE_YN DESC, HOTEL_NAME`

### Column: HOTEL_ID
- Type: **Hidden**

### Column: ACTIVE_YN
- Type: **Plain Text**
- Column Formatting → HTML Expression:

```html
<span class="active-mark active-#ACTIVE_YN#" role="img" aria-label="#ACTIVE_YN#" title="#ACTIVE_YN#"></span>
```

### Column: Number
- Format Mask: **FM999G999G990D000**

### Page CSS (CSS → Inline)

```css
.active-mark { font-size: 16px; font-weight: bold; }
.active-Y::before { content: "\2714"; color: #2e9e4f; }  /* green tick */
.active-N::before { content: "\2716"; color: #d93025; }  /* red cross */
```

### Sort default
1. Run the page → Actions → Data → Sort.
2. Actions → Report → Save Report → As Default Report Settings → Primary.

A saved sort overrides the Order By Clause.

---

## 2. Buttons

### Create button (Page 2)
- Position: **Right of Interactive Report Search Bar**
- Action: **Redirect to Page in this Application**
- Target Page: **3**
- Clear Cache: **3**

### Edit button / icon (Page 2)
- Region → Attributes → Link → Link Column: **Link to Custom Target**
- Target Page: **3**
- Set Items: **P3_HOTEL_ID = #HOTEL_ID#**
- Clear Cache: **3**

### Create button (Page 3)
- Action: **Submit Page**
- Database Action: **SQL INSERT action**
- Execute Validations: **On**
- Server-side Condition: **Item is NULL**, `P3_HOTEL_ID`

### Save button (Page 3)
- Action: **Submit Page**
- Database Action: **SQL UPDATE action**
- Execute Validations: **On**
- Server-side Condition: **Item is NOT NULL**, `P3_HOTEL_ID`

### Delete button (Page 3)
- Action: **Submit Page**
- Database Action: **SQL DELETE action**
- Execute Validations: **Off**
- Server-side Condition: **Item is NOT NULL**, `P3_HOTEL_ID`
- Requires Confirmation: **On**
- Style: **Danger**
- Confirmation Message:

```html
<strong>Are you sure</strong> you wish to delete &P3_HOTEL_NAME!HTML.?
```

### Cancel button (Page 3)
- Action: **Defined by Dynamic Action**
- Dynamic Action event: **Click**
- True action: **Cancel Dialog**

### Button opens another page
- Action: **Redirect to Page in this Application**
- Target: page number
- Set Items: e.g. `P5_ID` = `&P2_ID.` (value from when the page was rendered)
- Clear Cache: target page number
- Popup: set the target page's Page Mode to **Modal Dialog**

With a condition, use Action = Defined by Dynamic Action, event Click, **Execute JavaScript Code**:

```javascript
apex.navigation.redirect(
  apex.util.makeApplicationUrl({
    pageId: 5,
    items: { P5_ID: apex.item("P2_ID").getValue() }
  })
);
```

For normal pages only. It fails if a checksum is required, and does not open a modal dialog.

---

## 3. LOV (Page 3)

### Item: P3_REGION_ID
- Type: **Select List**
- List of Values → Type: **SQL Query**
- Value Required: **On**

```sql
select region_name d, region_id r
from   fs_region_t
order  by region_name
```

### Item: P3_WILAYAT_ID (dependent LOV)
- Type: **Select List**
- List of Values → Type: **SQL Query**
- Cascading List of Values → Parent Item(s): **P3_REGION_ID**
- Value Required: **On**

```sql
select wilayat_name d, wilayat_id r
from   fs_wilayat_t
where  region_id = :P3_REGION_ID
order  by wilayat_name
```

### Items: P3_REGION_NAME, P3_WILAYAT_NAME
- Type: **Hidden**
- Value Protected: **Off**

### Item: P3_HOTEL_ID
- Type: **Hidden**
- Primary Key: **On**
- Value Protected: **On**

---

## 4. Dynamic Actions

### Set Region Name (Page 3)
- Event: **Change**
- Item: **P3_REGION_ID**
- True action: **Set Value**
- Set Type: **SQL Statement**
- SQL Query:

```sql
select region_name from fs_region_t where region_id = :P3_REGION_ID
```

- Items to Submit: **P3_REGION_ID**
- Affected Elements → Selection Type: **Item(s)**
- Item(s): **P3_REGION_NAME**

### Set Wilayat Name (Page 3)
- Event: **Change**
- Item: **P3_WILAYAT_ID**
- True action: **Set Value**
- Set Type: **SQL Statement**
- SQL Query:

```sql
select wilayat_name from fs_wilayat_t where wilayat_id = :P3_WILAYAT_ID
```

- Items to Submit: **P3_WILAYAT_ID**
- Affected Elements → Selection Type: **Item(s)**
- Item(s): **P3_WILAYAT_NAME**

### Refresh Report (Page 2)
- Event: **Dialog Closed**
- Type: **Immediate**
- Selection Type: **Region** (the report). Use jQuery Selector `body` if a button is outside the region
- True action: **Refresh**
- Affected Elements → Region: the report

---

## 5. Processes (Page 3, in this order)

### 1. Form - Automatic Row Processing
- Does the insert, update or delete

### 2. Set Audit Dates
- Type: **Execute Code**
- Server-side Condition: **Request is contained in Value** `CREATE,SAVE`

```sql
update fs_hotel_t
set    creation_date    = case when :REQUEST = 'CREATE'
                               then sysdate else creation_date end,
       last_update_date = sysdate
where  hotel_id = :P3_HOTEL_ID;
```

### 3. Close Dialog
- Type: **Close Dialog**
- Server-side Condition: **Request is contained in Value** `CREATE,SAVE,DELETE`

---

## 6. Reference

**Dynamic Action or Process?**
- Dynamic Action: runs in the browser while the user is on the page.
- Process: runs on the server, for saving and database work.

| Problem | Fix |
|---|---|
| Session state protection violation on `P3_REGION_NAME` | Value Protected = Off |
| Report does not refresh | Put the Dialog Closed action on the report page, not the form page |
| New record not at top | Change the saved report sort |
| Commented-out item breaks an action or query | Use type Hidden instead |
| `<strong>` shows as text in the popup | Remove the tags |
