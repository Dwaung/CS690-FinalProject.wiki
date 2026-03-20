## Navigation
The application operates through a central menu system. You can navigate between the following core modules by entering the corresponding number at the command prompt.

### 1. Daily Tracker (`RunTracker`)
The **Tracker** is your primary dashboard for organizing your meals.
* **Function:** Displays the meals assigned to the current day.

### 2. Inventory Management (`RunInventoryMenu`)
Use the **Inventory Menu** to keep your digital pantry up to date.
* **View Stock:** See a full list of ingredients currently stored in `inventory.csv`.
* **Update Items:** Manually add or remove items to reflect what you actually have in your kitchen.

### 3. Store & Shopping List (`RunStore`)
The **Store** module automates your shopping preparation by comparing what you *need* vs. what you *have*.
* **Requirement Check:** The system cross-references your planned meals against the ingredients listed in `recipes.csv`.
* **Shopping List:** It identifies missing items and generates a list of what needs to be purchased.

### 4. Meal History (`ShowHistory`)
The **History** module provides a log of your past activity.
* **Review:** View a chronological list of meals you have completed.
* **Tracking:** Helps you track your eating habits over time using the data stored in `tracker.csv`.

**How to plan a meal:**
1. Select **Option 1** from the Main Menu.
2. Select a recipe from your available library.
3. The system will save this choice to `tracker.csv` so it persists the next time you open the app.


---

## Data Management
The application relies on three specific CSV files located in the root directory. You can manually edit these files in Excel or a text editor, but ensure you maintain the header formatting:

| File | Purpose |
| :--- | :--- |
| **`inventory.csv`** | Tracks quantities of ingredients currently on hand. |
| **`recipes.csv`** | Contains the library of available meals and their required ingredients. |
| **`tracker.csv`** | Stores the history of completed meals and current weekly plans. |