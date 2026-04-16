# Deployment Document: MealPlan Assistant

This document describes how to install, configure, and run the **MealPlan** console application.

---

## Requirements
* **Operating System:** Windows, macOS, or Linux.
* **Runtime:** [.NET Runtime 10.0](https://dotnet.microsoft.com/download) or higher.
* **Terminal:** Any standard command-line interface (PowerShell, Bash, or Zsh).

---

## Installation

1.  **Download the Release:**
    * Navigate to the [Releases](https://github.com/Dwaung/CS690-FinalProject/releases) page of the repository.
    * Download the latest `MealPlan.zip` file.
2.  **Extract Files:**
    * Extract the contents of the zip file to a local directory (e.g., `C:\Apps\MealPlan` or `~/MealPlan`).
3.  **Verify Data Files:**
    * Ensure the following CSV files are present in the same folder as the executable to allow the application to track your data:
        * `inventory.csv`
        * `recipes.csv`
        * `tracker.csv`
        * `purchases.csv`


---

## Running the Application

1.  Open your terminal or command prompt.
2.  Navigate to the directory where you extracted the files:
    ```bash
    cd Downloads\Mealplan\bin\Debug\net10.0
    ```
3.  Execute the application using the .NET CLI:
    ```bash
    dotnet Mealplan.dll
    ```

---
inventory.csv needs to be in or added to this location : **Downloads\Mealplan\bin\Debug\net10.0**

---
_**If not there, add to inventory.csv for testing**_
* Name,Quantity
* Shrimp,306
* Boneless skinless chicken breasts,6
* Flank steak,2
* Pork,1
* White onion,4
* Red bell pepper,3
* Green bell pepper,4
* Celery,8
* Garlic,15
* Long grain white rice,10
* Chicken stock,6
* Crushed tomatoes,3
* Creole seasoning,2
* Cajun seasoning,2
* Chili powder,1
* Cumin,1
* Bbq sauce,2
* Worcestershire sauce,1
* Olive oil,1
* Heavy cream,2
* Flour tortillas,12
* Lime juice,3
* Chicken,29
* Mutton,10
* Lamb,5
* Paneer,4
* Kofta,2
* Lentils,5
* Channa,3
* Beef,10
* Kheer,2
* Potatoes,9
* Flour,10
* Sugar,1
* Milk,4
* Ginger,5
* Turmeric,2
* Coriander,3
* Garam masala,2
* Cardamom,1
* Cinnamon,2
* Cloves,1
* Mustard seeds,2
* Curry leaves,1
* Green chilies,10
* Yogurt,4
* Coconut milk,3
* Cashews,2
* Raisins,1
* Tamarind,1
* Peanuts,2
* Naan,6
* Pulao rice,1

---

## Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **Missing CSV Files** | If the app crashes on startup, ensure `inventory.csv` (add items for inventory: name, quantity) and `recipes.csv` exist in the root folder. The system uses these to load your "On-Hand" items. Add to this location Downloads\Mealplan\bin\Debug\net10.0 |
| **Data Not Saving** | Verify that the application folder has **Write Permissions** enabled for the current user. |