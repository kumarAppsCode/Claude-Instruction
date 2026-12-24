# Oracle APEX: Region Steps
 
Application 501. **Page 8**, edit form (popup).
 
## Step 1. Create the region
- Page 8 → Rendering tab → right-click **Content Body** → **Create Region**
- Name and Title: **Wilayat Distance Form Region**
- Type: **Form**
- Table Name: your distance table
 
## Step 2. Items inside the region (Region Body)
 
| Item | Type |
|---|---|
| P8_WILAYAT_DISTANCE_ID | Hidden |
| P8_FROM_WILAYAT_NAME | Display Only |
| P8_TO_WILAYAT_NAME | Display Only |
| P8_WILAYAT_DISTANCE | Number Field |
 
For each item: Source → Form Region = the region, and select the matching Column.
 
## Step 3. Buttons in one row
 
### Option A: Region button slots
Click each button → **Layout → Slot**.
 
| Button | Slot | Position |
|---|---|---|
| CANCEL | Close | Left |
| DELETE | Delete | Right |
| SAVE | Change | Right |
 
On **SAVE**, turn **Appearance → Hot** to **On**.
 
### Option B: Side by side under the fields
Keep the buttons in **Region Body**.
 
| Button | Layout → Start New Row |
|---|---|
| DELETE (first) | On |
| SAVE | Off |
| CANCEL | Off |
 
## Step 4. Save and test
1. Click **Save** in the builder.
2. Run Page 6 → click edit.
3. The fields show the row and the three buttons are in one row.
 
