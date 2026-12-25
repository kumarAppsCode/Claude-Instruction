# Oracle APEX: Region and Wilayat (Header and Lines), Manual Build

- **Page 10** = Region report (Interactive Report)
- **Page 11** = Region header + Wilayat lines (normal page, no dialog)
- Header table: `FS_REGION_T`
- Line table: `FS_WILAYAT_T`

If page 10 or 11 is already used, take another number and change `P11_` to match.

The lines use an **Interactive Grid**, because an Interactive Report cannot be edited in the line itself.

Do the steps in order. Click **Save** in the builder after each step.

---

## Step 0. Check how the ID is generated
SQL Workshop → SQL Commands:

```sql
select table_name, column_name
from   user_tab_identity_columns
where  table_name in ('FS_REGION_T', 'FS_WILAYAT_T');

select sequence_name
from   user_sequences
where  sequence_name like '%REGION%' or sequence_name like '%WILAYAT%';

select trigger_name, table_name
from   user_triggers
where  table_name in ('FS_REGION_T', 'FS_WILAYAT_T');
```

This guide assumes sequences `FS_REGION_SEQ` and `FS_WILAYAT_SEQ`.

- Different names: change them in Step 11 and Step 15
- Identity column, or a trigger fills the ID: remove the ID column and its `nextval` from the insert

---

# PART A. Report page (Page 10)

## Step 1. Create the page
**Create**
* Click: + → Page → Blank Page

**Settings**
* Page Number: 10
* Name: Regions
* Page Mode: Normal

## Step 2. Create the report
**Create**
* Right-click: Body → Create Region

**Identification**
* Name: Region List
* Type: Interactive Report

**Source**
* Type: SQL Query
* SQL Query:

```sql
select region_id, region_name, description, active_yn,
       created_by, creation_date,
       last_updated_by, last_update_date, last_update_login
from   fs_region_t
order  by region_name
```

## Step 3. Set the columns
**REGION_ID**
* Type: Hidden Column

**ACTIVE_YN**
* Type: Plain Text
* Heading: Active
* Column Alignment: center
* HTML Expression:

```html
<span class="active-mark active-#ACTIVE_YN#" role="img" aria-label="#ACTIVE_YN#" title="#ACTIVE_YN#"></span>
```

## Step 4. Green tick and red cross
Click the page name → **CSS → Inline**

```css
.active-mark { font-size: 16px; font-weight: bold; }
.active-Y::before { content: "\2714"; color: #2e9e4f; }
.active-N::before { content: "\2716"; color: #d93025; }
```

## Step 5. Edit icon
Click the region **Region List** → **Attributes** tab

**Link**
* Link Column: Link to Custom Target
* Page: 11
* Set Items Name: `P11_REGION_ID`
* Set Items Value: `#REGION_ID#`
* Clear Cache: 11

Page 11 must exist before you run this. Create it in Step 7.

## Step 6. Create button
**Create**
* Right-click: Region List → Create Button

**Identification**
* Button Name: CREATE
* Label: Create

**Layout**
* Position: Right of Interactive Report Search Bar

**Behavior**
* Action: Redirect to Page in this Application
* Page: 11
* Clear Cache: 11

---

# PART B. Header (Page 11)

## Step 7. Create the page
* Click: + → Page → Blank Page
* Page Number: 11
* Name: Region Details
* Page Mode: Normal

Add the same CSS as Step 4 to this page.

## Step 8. Header form region
**Create**
* Right-click: Body → Create Region

**Identification**
* Name: Region Header
* Type: Form

**Source**
* Table Name: `FS_REGION_T`

APEX may add items by itself. Keep only the four below and delete the others.

| Item | Type | Column | Setting |
|---|---|---|---|
| P11_REGION_ID | Hidden | REGION_ID | Primary Key: On |
| P11_REGION_NAME | Text Field | REGION_NAME | Value Required: On |
| P11_DESCRIPTION | Textarea | DESCRIPTION | |
| P11_ACTIVE_YN | Switch | ACTIVE_YN | On Value `Y`, Off Value `N`, Default `Y` |

For each item:
* Source → Form Region: Region Header
* Source → Column: as in the table

For the switch default:
* Default → Type: Static
* Static Value: `Y`

## Step 9. Load the row for edit
**Create**
* Rendering tab → right-click: Pre-Rendering → Create Process

**Settings**
* Name: Load Region
* Type: Form - Initialization
* Form Region: Region Header

## Step 10. Save and Close buttons (top right)
First make a title bar. Skip this if the page already has a Breadcrumb region.

**Title region**
* Right-click: Breadcrumb Bar → Create Region
* Name: Region Details
* Type: Static Content
* Template: Title Bar

**SAVE button**
* Right-click the title region → Create Button
* Button Name: SAVE
* Label: Save
* Slot: Create
* Hot: On
* Action: Defined by Dynamic Action (no page submit, so the lines are not touched)

**CLOSE button**
* Button Name: CLOSE
* Label: Close
* Slot: Close
* Action: Redirect to Page in this Application
* Page: 10

## Step 11. SAVE button: save the header only

**Header ID item**
* Click: `P11_REGION_ID`
* Security → Value Protected: Off (the server sets its value without a page reload)

**Dynamic Action**
* Right-click: SAVE → Create Dynamic Action
* Name: Save Header
* Event: Click

**True action 1: save the header**
* Action: Execute Server-side Code
* Items to Submit: `P11_REGION_ID,P11_REGION_NAME,P11_DESCRIPTION,P11_ACTIVE_YN`
* Items to Return: `P11_REGION_ID`
* Wait for Result: On
* Stop Execution On Error: On
* PL/SQL Code:

```sql
declare
  l_count number;
begin
  select count(*) into l_count
  from   fs_region_t
  where  upper(trim(region_name)) = upper(trim(:P11_REGION_NAME))
  and    (:P11_REGION_ID is null or region_id != :P11_REGION_ID);

  if l_count > 0 then
    raise_application_error(-20001, 'This Region already exists.');
  end if;

  if :P11_REGION_ID is null then
    insert into fs_region_t (
      region_id, region_name, description, active_yn,
      created_by, creation_date,
      last_updated_by, last_update_date, last_update_login
    ) values (
      fs_region_seq.nextval, trim(:P11_REGION_NAME),
      :P11_DESCRIPTION, :P11_ACTIVE_YN,
      :APP_USER, sysdate,
      :APP_USER, sysdate, :APP_USER
    )
    returning region_id into :P11_REGION_ID;
  else
    update fs_region_t
    set    region_name       = trim(:P11_REGION_NAME),
           description       = :P11_DESCRIPTION,
           active_yn         = :P11_ACTIVE_YN,
           last_updated_by   = :APP_USER,
           last_update_date  = sysdate,
           last_update_login = :APP_USER
    where  region_id = :P11_REGION_ID;
  end if;
end;
```

**True action 2: message** (right-click True → Create TRUE Action)
* Action: Execute JavaScript Code
* Code:

```javascript
apex.message.showPageSuccess("Region saved successfully.");
```

## Step 12. Remove the old header logic
Delete these if you already created them:
* Validation: Duplicate Region
* Process: Save Region
* Branch after processing

The duplicate check is now inside the code in Step 11.

---

# PART C. Lines (Page 11)

## Step 14. Line grid
**Create**
* Right-click: Body → Create Region (below Region Header)

**Identification**
* Name: Wilayat Lines
* Type: Interactive Grid

**Source**
* Type: SQL Query
* Page Items to Submit: `P11_REGION_ID`
* SQL Query:

```sql
select wilayat_id, region_id, wilayat_name, description,
       active_yn, active_yn as active_mark
from   fs_wilayat_t
where  region_id = :P11_REGION_ID
```

**Server-side Condition**
* Type: - Select - (none, the lines always show)

**Advanced**
* Static ID: `wilayat_lines`

**Attributes tab → Edit**
* Enabled: On
* Add Row: On
* Update Row: On
* Delete Row: Off (set Active to N instead)

**Columns**

| Column | Type | Setting |
|---|---|---|
| WILAYAT_ID | Hidden | Source → Primary Key: On |
| REGION_ID | Hidden | Default → Type: Item, Item: `P11_REGION_ID` |
| WILAYAT_NAME | Text Field | Value Required: On |
| DESCRIPTION | Text Field | |
| ACTIVE_YN | Switch | On Value `Y`, Off Value `N`, Default `Y` |
| ACTIVE_MARK | HTML Expression | Source → Query Only: On |

**ACTIVE_MARK**
* Heading: Status
* HTML Expression:

```html
<span class="active-mark active-&ACTIVE_YN." title="&ACTIVE_YN."></span>
```

## Step 14A. Add Line button (saves the header first)

How it works:
1. You click **Add Line**.
2. No header yet: it is inserted. Header exists: it is updated.
3. A new empty line opens in the grid.

**Button**
* Right-click: Wilayat Lines → Create Button
* Button Name: ADD_LINE
* Label: Add Line
* Slot: Edit
* Action: Defined by Dynamic Action

**Hide the grid's own Add Row button**

Click the page name → CSS → Inline, and add this line under the existing CSS:

```css
#wilayat_lines button[data-action="selection-add-row"] { display: none; }
```

**Dynamic Action**
* Right-click: ADD_LINE → Create Dynamic Action
* Name: Save Header and Add Line
* Event: Click

**True action 1: save the header**
* Action: Execute Server-side Code
* Items to Submit: `P11_REGION_ID,P11_REGION_NAME,P11_DESCRIPTION,P11_ACTIVE_YN`
* Items to Return: `P11_REGION_ID`
* Wait for Result: On
* Stop Execution On Error: On
* PL/SQL Code: the same code as Step 11, True action 1

**True action 2: add the line** (right-click True → Create TRUE Action)
* Action: Execute JavaScript Code
* Code:

```javascript
apex.region("wilayat_lines").call("getActions").invoke("selection-add-row");
```

## Step 15. Line save process
APEX adds a process named like **Wilayat Lines - Save Interactive Grid Data** when editing is enabled. Click it. If it is missing, create it.

**Settings**
* Type: Interactive Grid - Automatic Row Processing (DML)
* Editable Region: Wilayat Lines
* Target Type: PL/SQL Code
* PL/SQL Code:

```sql
begin
  case :APEX$ROW_STATUS
    when 'C' then
      insert into fs_wilayat_t (
        wilayat_id, region_id, wilayat_name, description, active_yn,
        created_by, creation_date,
        last_updated_by, last_update_date, last_update_login
      ) values (
        fs_wilayat_seq.nextval, :P11_REGION_ID, trim(:WILAYAT_NAME),
        :DESCRIPTION, :ACTIVE_YN,
        :APP_USER, sysdate,
        :APP_USER, sysdate, :APP_USER
      )
      returning wilayat_id into :WILAYAT_ID;
    when 'U' then
      update fs_wilayat_t
      set    wilayat_name      = trim(:WILAYAT_NAME),
             description       = :DESCRIPTION,
             active_yn         = :ACTIVE_YN,
             last_updated_by   = :APP_USER,
             last_update_date  = sysdate,
             last_update_login = :APP_USER
      where  wilayat_id = :WILAYAT_ID;
    else
      null;
  end case;
end;
```

## Step 16. Line duplicate check
**Create**
* Processing tab → right-click: Validating → Create Validation

**Validation**
* Name: Duplicate Wilayat
* Editable Region: Wilayat Lines
* Type: No Rows returned
* SQL Query:

```sql
select 1
from   fs_wilayat_t
where  region_id = :P11_REGION_ID
and    upper(trim(wilayat_name)) = upper(trim(:WILAYAT_NAME))
and    (:WILAYAT_ID is null or wilayat_id != :WILAYAT_ID)
```

**Error**
* Error Message: `This Wilayat already exists in this Region.`
* Associated Column: WILAYAT_NAME

## Step 17. Block duplicates in the database
The page check cannot see two new lines with the same name saved together. A unique index stops that.

First check for existing duplicates:

```sql
select region_id, upper(trim(wilayat_name)), count(*)
from   fs_wilayat_t
group  by region_id, upper(trim(wilayat_name))
having count(*) > 1;

select upper(trim(region_name)), count(*)
from   fs_region_t
group  by upper(trim(region_name))
having count(*) > 1;
```

If both return no rows:

```sql
create unique index fs_wilayat_name_uk
on fs_wilayat_t (region_id, upper(trim(wilayat_name)));

create unique index fs_region_name_uk
on fs_region_t (upper(trim(region_name)));
```

---

# Step 18. Test
1. Page 10: the list shows green ticks and red crosses.
2. Click **Create**. The header and an empty grid show.
3. Enter a Region → **Add Line**: the header is saved and a new line opens. Enter a Wilayat → grid **Save**.
4. Change the header Description → **Add Line**: the header is updated and another line opens.
5. Type in a line, then click the top **Save**: only the header is saved.
6. Edit a line in the grid → grid **Save**.
7. Add the same Wilayat again: the duplicate error appears.
8. Save a Region with an existing name: the duplicate error appears.
9. **Close** returns to Page 10.
10. Click the edit icon: the header and lines load.

**Buttons:** **Add Line** saves the header and opens a line. The grid **Save** saves the lines. The top **Save** saves only the header.
