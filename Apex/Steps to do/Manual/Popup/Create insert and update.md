# Oracle APEX: Insert and Update, 2 Options

Application 501. **Page 8** popup form. Table name `FS_WILAYAT_DISTANCE_T` is a guess: check it against your Page 6 region.

## How APEX normally works
The APEX form wizard creates **two buttons**:

| Button | Shows when | Does |
|---|---|---|
| CREATE | ID is empty (new row) | Insert |
| SAVE | ID has a value (edit) | Update |

Both use **one** process, **Form - Automatic Row Processing (DML)**. One SAVE button for both is also possible (Option 1).

This guide uses one PL/SQL process instead, because the sequence, names, dates and login user must be filled.

## Part A. Same for both options

### A1. Fields (shown on Create and Edit)

| Item | Type | Source Column | Server-side Condition |
|---|---|---|---|
| P8_FROM_WILAYAT_CODE | Select List | FROM_WILAYAT_CODE | **none** |
| P8_TO_WILAYAT_CODE | Select List | TO_WILAYAT_CODE | **none** |
| P8_WILAYAT_DISTANCE | Number Field | WILAYAT_DISTANCE | **none** |

- All three: Source → Form Region = the form region, Value Required **On**
- Keep `P8_WILAYAT_DISTANCE_ID` (Hidden, Primary Key On)
- `P8_FROM_WILAYAT_NAME`, `P8_TO_WILAYAT_NAME`: change Type to **Hidden**, Query Only **On**, no condition

**Why Hidden?** The two dropdowns already show the Wilayat names, so showing the Name fields too would repeat them. They stay on the page because the delete confirmation message uses them. The Save process fills the Name columns in the table.

LOV SQL for both lists:
```sql
select distinct
       wilayat_name as d,
       upper(regexp_replace(trim(wilayat_name), '[ /]+', '_')) as r
from   fs_wilayat_t
order  by 1
```

### A2. Validations (run when SAVE or CREATE is clicked)
Processing tab → right-click **Validating** → **Create Validation**

#### Validation 1: From and To not the same

**Validation**
* Type: Expression
* Language: PL/SQL
* PL/SQL Expression:

```sql
:P8_FROM_WILAYAT_CODE != :P8_TO_WILAYAT_CODE
```

**Error**
* Error Message: `From and To Wilayat cannot be the same.`
* Associated Item: `P8_TO_WILAYAT_CODE`

**Server-side Condition**
* When Button Pressed: - Select - (leave empty)
* Type: Request is contained in Value
* Value: `CREATE,SAVE`

#### Validation 2: No duplicate (edit only)

**Validation**
* Type: No Rows returned
* SQL Query:

```sql
select 1
from   fs_wilayat_distance_t
where  from_wilayat_code = :P8_FROM_WILAYAT_CODE
and    to_wilayat_code   = :P8_TO_WILAYAT_CODE
and    wilayat_distance_id != :P8_WILAYAT_DISTANCE_ID
```

**Error**
* Error Message: `This distance already exists.`

**Server-side Condition**
* When Button Pressed: - Select - (leave empty)
* Type: Item is NOT NULL
* Item: `P8_WILAYAT_DISTANCE_ID`

### A2b. Check as soon as From and To are selected
Dynamic Actions tab → right-click **Change** → **Create Dynamic Action**

**Identification**
* Name: Check Same Wilayat

**When**
* Event: Change
* Selection Type: Item(s)
* Item(s): `P8_FROM_WILAYAT_CODE,P8_TO_WILAYAT_CODE`

**Client-side Condition**
* Type: JavaScript expression
* JavaScript Expression:

```javascript
apex.item("P8_FROM_WILAYAT_CODE").getValue() !== "" &&
apex.item("P8_FROM_WILAYAT_CODE").getValue() === apex.item("P8_TO_WILAYAT_CODE").getValue()
```

**True action 1**
* Action: Alert
* Message: `From and To Wilayat cannot be the same.`

**True action 2** (right-click True → Create TRUE Action)
* Action: Clear
* Selection Type: Item(s)
* Item(s): `P8_TO_WILAYAT_CODE`

### A3. Process: Save Distance
- Type: **Execute Code**
- Condition: **Request is contained in Value** `CREATE,SAVE`
- Delete the old **Create Distance** process and the old audit update process

```sql
declare
  l_from_name fs_wilayat_t.wilayat_name%type;
  l_to_name   fs_wilayat_t.wilayat_name%type;
  l_id        fs_wilayat_distance_t.wilayat_distance_id%type := :P8_WILAYAT_DISTANCE_ID;
begin
  select min(wilayat_name) into l_from_name
  from   fs_wilayat_t
  where  upper(regexp_replace(trim(wilayat_name), '[ /]+', '_')) = :P8_FROM_WILAYAT_CODE;

  select min(wilayat_name) into l_to_name
  from   fs_wilayat_t
  where  upper(regexp_replace(trim(wilayat_name), '[ /]+', '_')) = :P8_TO_WILAYAT_CODE;

  -- Create for a pair that already exists: update that row
  if l_id is null then
    select min(wilayat_distance_id) into l_id
    from   fs_wilayat_distance_t
    where  from_wilayat_code = :P8_FROM_WILAYAT_CODE
    and    to_wilayat_code   = :P8_TO_WILAYAT_CODE;
  end if;

  if l_id is null then
    insert into fs_wilayat_distance_t (
      wilayat_distance_id,
      from_wilayat_code, from_wilayat_name,
      to_wilayat_code, to_wilayat_name,
      wilayat_distance,
      created_by, creation_date,
      last_updated_by, last_update_date, last_update_login
    ) values (
      "NWSHR"."FS_WILAYAT_DISTANCE_SEQ"."NEXTVAL",
      :P8_FROM_WILAYAT_CODE, l_from_name,
      :P8_TO_WILAYAT_CODE, l_to_name,
      :P8_WILAYAT_DISTANCE,
      :APP_USER, sysdate,
      :APP_USER, sysdate, :APP_USER
    );
  else
    update fs_wilayat_distance_t
    set    from_wilayat_code = :P8_FROM_WILAYAT_CODE,
           from_wilayat_name = l_from_name,
           to_wilayat_code   = :P8_TO_WILAYAT_CODE,
           to_wilayat_name   = l_to_name,
           wilayat_distance  = :P8_WILAYAT_DISTANCE,
           last_updated_by   = :APP_USER,
           last_update_date  = sysdate,
           last_update_login = :APP_USER
    where  wilayat_distance_id = l_id;
  end if;
end;
```

### A4. Delete
**Form Process** → Condition: **Request = Value** `DELETE`
DELETE button → Condition: **Item is NOT NULL** `P8_WILAYAT_DISTANCE_ID`

### A5. Fill the distance automatically
Dynamic Actions tab → right-click **Change** → **Create Dynamic Action**

| Property | Value |
|---|---|
| Name | Get Distance |
| Event | Change |
| Item(s) | P8_FROM_WILAYAT_CODE,P8_TO_WILAYAT_CODE |
| True action | Set Value |
| Set Type | SQL Statement |
| Items to Submit | P8_FROM_WILAYAT_CODE,P8_TO_WILAYAT_CODE |
| Affected Item | P8_WILAYAT_DISTANCE |
| Fire on Initialization | **Off** |

```sql
select wilayat_distance
from   fs_wilayat_distance_t
where  (from_wilayat_code = :P8_FROM_WILAYAT_CODE and to_wilayat_code = :P8_TO_WILAYAT_CODE)
or     (from_wilayat_code = :P8_TO_WILAYAT_CODE and to_wilayat_code = :P8_FROM_WILAYAT_CODE)
order  by case when from_wilayat_code = :P8_FROM_WILAYAT_CODE then 1 else 2 end
fetch  first 1 row only
```

- The same pair is used first, then the reverse pair.
- If neither exists, Distance stays empty and the user types it.
- The user can change the value before saving.

## Option 1. One SAVE button (insert and update)

| Button | Action | Database Action | Condition |
|---|---|---|---|
| SAVE | Submit Page | none | **none** |

- Delete the CREATE button on Page 8 (keep the Create button on Page 6)
- Close Dialog `Close After Save`: Request = `SAVE`, message `Record saved successfully.`
- Delete `Close After Create`

## Option 2. Two buttons (APEX normal)

| Button | Action | Database Action | Condition on `P8_WILAYAT_DISTANCE_ID` |
|---|---|---|---|
| CREATE | Submit Page | none | Item is NULL |
| SAVE (label Update) | Submit Page | none | Item is NOT NULL |

- `Close After Create`: Request = `CREATE`, message `Record saved successfully.`
- `Close After Save`: Request = `SAVE`, message `Record saved successfully.`

## Processing order
1. Save Distance
2. Form Process (delete)
3. Close Dialog processes

## Test
1. Create: three fields are empty. Choose From and To: the distance fills if the pair or its reverse exists. Change it if needed and save.
   - If the same pair already exists, its row is updated. No duplicate is added.
2. Edit: three fields show the row. Change the distance and save.
3. If a list is blank on Edit, the stored code does not match the LOV format (for example `AL_RAWDHA`).
