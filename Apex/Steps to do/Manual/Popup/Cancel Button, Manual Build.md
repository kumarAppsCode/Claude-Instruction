# Oracle APEX: Cancel Button, Manual Build

Application 501. Wilayat Distance example.

- **Page 6** = report (main page)
- **Page 8** = edit form (popup)

**Needed first:** Page 8 is a **Modal Dialog** and the edit icon on Page 6 opens it.

## Step 1. CANCEL button (Page 8, Rendering tab)
- Drag a button into the form region
- Button Name: **CANCEL**
- Label: **Cancel**
- Action: **Defined by Dynamic Action**

## Step 2. Close the popup (Page 8)
1. Right-click **CANCEL** → **Create Dynamic Action**.
2. Name: **Cancel Popup**
3. Event: **Click** (filled in already)
4. Click the **True** action → Action: **Close Dialog**

Use **Close Dialog**, not **Cancel Dialog**. Cancel Dialog closes the popup without firing **Dialog Closed** on Page 6, so the report does not refresh.

## Step 3. Refresh the report (Page 6)
If you added this for Save or Delete, skip this step.

1. Open the **Dynamic Actions** tab.
2. Right-click **Dialog Closed** → **Create Dynamic Action**.
3. Name: **Refresh Report**
4. Event: **Dialog Closed**
5. Selection Type: **Region**, Region: **Wilayat Distance Region**
6. **True** action: **Refresh**
7. Affected Elements → Region: **Wilayat Distance Region**

## Step 4. Save and test
1. Click **Save** in the builder on both pages.
2. Run Page 6 → click edit → change the distance → **Cancel**.
3. The popup closes, the report refreshes and the old distance is still there.
