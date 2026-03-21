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

## Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **Missing CSV Files** | If the app crashes on startup, ensure `inventory.csv` (add items for inventory: name, quantity) and `recipes.csv` exist in the root folder. The system uses these to load your "On-Hand" items. Add to this location Downloads\Mealplan\bin\Debug\net10.0 |
| **Data Not Saving** | Verify that the application folder has **Write Permissions** enabled for the current user. |