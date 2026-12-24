# Oracle APEX: Save Button, Manual Build

Application 501. Wilayat Distance example.

- **Page 6** = report (main page)
- **Page 8** = edit form (popup)

Follow the steps in order.

## Step 1. Form page (Page 8)
- Create a **Blank** page
- Page Mode: **Modal Dialog**

## Step 2. Form region (Page 8)
- Name: **Wilayat Distance Form Region**
- Type: **Form**
- Table Name: your distance table

## Step 3. Items (Page 8, drag into Region Body)

| Item | Type | Column | Setting |
|---|---|---|---|
| P8_WILAYAT_DISTANCE_ID | Hidden | WILAYAT_DISTANCE_ID | Primary Key: On |
| P8_FROM_WILAYAT_NAME | Display Only | FROM_WILAYAT_NAME | Query Only: On |
| P8_TO_WILAYAT_NAME | Display Only | TO_WILAYAT_NAME | Query Only: On |
| P8_WILAYAT_DISTANCE | Number Field | WILAYAT_DISTANCE | |

For each item: Source → Form Region = the form region.

## Step 4. Load the row (Page 8, Rendering tab)
- Pre-Rendering → Create Process
- Type: **Form - Initialization**
- Form Region: the form region

## Step 5. Edit link (Page 6)
- Region → Attributes → Link Column: **Link to Custom Target**
- Page: **8**
- Set Items: **P8_WILAYAT_DISTANCE_ID = #WILAYAT_DISTANCE_ID#**
- Clear Cache: **8**

## Step 6. SAVE button (Page 8)
- Button Name: **SAVE**
- Action: **Submit Page**
- Database Action: **SQL UPDATE action**

## Step 7. Save process (Page 8, Processing tab)
- Name: **Form Process**
- Type: **Form - Automatic Row Processing (DML)**
- Form Region: the form region
- Server-side Condition: **empty**
- Success Message: **empty**

## Step 8. Close Dialog with success message (Page 8, below Form Process)
- Name: **Close After Save**
- Type: **Close Dialog**
- When Button Pressed: **empty**
- Condition Type: **Request = Value**
- Value: `SAVE`
- Success Message: `Record saved successfully.`

## Step 9. Refresh the report after save (Page 6)
1. Open the **Dynamic Actions** tab.
2. Right-click **Dialog Closed** → **Create Dynamic Action**.
3. Name: **Refresh Report**
4. When → Event: **Dialog Closed**
5. When → Selection Type: **Region**
6. When → Region: **Wilayat Distance Region**
7. Click the **True** action → Action: **Refresh**
8. Affected Elements → Selection Type: **Region**
9. Affected Elements → Region: **Wilayat Distance Region**
10. Click **Save**.

## Step 10. Test
Run Page 6 → click edit → change the distance → **SAVE**. The popup closes, the message **Record saved successfully.** appears and the table shows the new value.
