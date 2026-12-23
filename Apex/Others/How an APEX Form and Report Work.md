# How your form and report work

Try the practice screen. The panel beside it shows what APEX does after each click. The data is made up, and nothing touches your database.

**Report page (Page 2)**

| ID | Hotel | Wilayat |  |
| --- | --- | --- | --- |
| 2 | Sea View | Salalah |  |
| 1 | City Inn | Seeb |  |

**Form dialog (Page 3)**\
Region (P3_REGION_ID) Wilayat (P3_WILAYAT_ID) Hotel name (P3_HOTEL_NAME)

**What happens**

1. Click **Create**, or Edit on a row.

## The order of events on Save

Button click → Page 3 is submitted → validations → **1. Form DML** (insert, update or delete) → **2. Set Audit Dates** → **3. Close Dialog** → Page 2 hears "Dialog Closed" → report refreshes → newest row shows first.

## Step by step: build it in this order

**Dynamic action or process?**

|  | Dynamic action | Process |
| --- | --- | --- |
| Runs | In the browser, while the page is open | On the server, after the page is submitted (or before it is shown) |
| Use it to | React to a change or click: set a value, show or hide, refresh, close | Insert, update, delete, audit dates, close the dialog after saving |
| Where in Page Designer | Dynamic Actions tab (lightning icon) | Processing tab; loading the form is under Pre-Rendering |

**Server-side Condition** is checked only when the server builds or processes the page. It does not react while the user is typing or selecting. For that, use a dynamic action.

### Step 1: Create the pages

Create Page → Interactive Report → **Include Form Page** on. Choose the table and primary key. Report = Page 2, modal form = Page 3.

### Step 2: Set the items (Page 3)

| Item | Properties |
| --- | --- |
| P3_HOTEL_ID | Type = Hidden; Primary Key = On; Value Protected = On |
| P3_REGION_ID | Select List; LOV = SQL query; Validation → Value Required = On |
| P3_WILAYAT_ID | Select List; LOV = SQL query with `where region_id = :P3_REGION_ID`; Parent Item(s) = P3_REGION_ID; Value Required = On |
| P3_REGION_NAME and the Wilayat name item | Type = Hidden; **Value Protected = Off** |

### Step 3: Add dynamic actions

| Page | When | Action |
| --- | --- | --- |
| 3 | Change on P3_REGION_ID | Set Value → P3_REGION_NAME; Items to Submit = P3_REGION_ID |
| 3 | Change on P3_WILAYAT_ID | Set Value → Wilayat name; Items to Submit = P3_WILAYAT_ID |
| 3 | Click on Cancel | Cancel Dialog |
| 2 | Dialog Closed, jQuery Selector `body` | Refresh → the Interactive Report |

The dependent list itself needs **no** dynamic action. Parent Item(s) does it.

### Step 4: Set the buttons (Page 3)

| Button | Action | Execute Validations | Database Action | Server-side Condition |
| --- | --- | --- | --- | --- |
| CREATE | Submit Page | On | SQL INSERT | Item is NULL: P3_HOTEL_ID |
| SAVE | Submit Page | On | SQL UPDATE | Item is NOT NULL: P3_HOTEL_ID |
| DELETE | Submit Page, with confirmation | **Off** | SQL DELETE | Item is NOT NULL: P3_HOTEL_ID |
| CANCEL | Defined by Dynamic Action | Not needed | None | None |

Delete has validations off so an empty required field cannot block it.

### Step 5: Check the processes (Page 3)

**Pre-Rendering:** Form Initialization loads the row when you click Edit. The wizard creates it.

**Processing, in this order:**

| Process | Server-side Condition |
| --- | --- |
| 1. Form - Automatic Row Processing | None |
| 2. Set Audit Dates | Request is contained in Value: CREATE,SAVE |
| 3. Close Dialog | Request is contained in Value: CREATE,SAVE,DELETE |

```
update fs_hotel_t
set    creation_date    = case when :REQUEST = 'CREATE'
                               then sysdate else creation_date end,
       last_update_date = sysdate
where  hotel_id = :P3_HOTEL_ID;
```

### Step 6: Sort the report (Page 2)

Run the page → Actions → Data → Sort → Hotel Id Descending → Actions → Report → Save Report → As Default Report Settings → Primary.

### Step 7: Test

Create a row, edit it, cancel once, delete it. Change the region and check the Wilayat list changes.

## If something does not work

| Problem | Check |
| --- | --- |
| Works when an item is Hidden, fails when it is commented out | A commented-out item is not on the page, so a dynamic action or query cannot use it. Keep it as type Hidden. |
| Wilayat list is empty | Parent Item(s) = P3_REGION_ID, and the query filters on it |
| Session state protection error | The item being set in the browser has Value Protected = Off |
| Report does not refresh | Dialog Closed action is on Page 2, not Page 3 |
