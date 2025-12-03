
# 📂 Week 4 Assignment Brief: File Handling, Error Handling & Mini Project

## 🏢 Scenario:
You are a data analyst at a retail company. You’ve been given a `.csv` file with **sales transaction data**, but it has **missing values**, **incorrectly formatted columns**, and **corrupted rows**. Your job is to clean the data and save it in a **usable format** for analysis.

The data includes the following columns:
- `ProductID`, `ProductName`, `CustomerID`, `Quantity`, `Price`, `TransactionDate`

### ✅ Objectives:

1. **Reading a CSV File**:
   - Load the `sales_data.csv` file and display the first 5 rows to inspect the data.

2. **Handling Missing Data**:
   - Replace missing `CustomerID` values with `"Unknown"` and missing `Price` values with the **average price** of all transactions.

3. **Saving Cleaned Data**:
   - After cleaning the data, save the cleaned DataFrame to a new file called `cleaned_sales_data.csv`.

4. **Error Handling**:
   - Write a Python script that attempts to open a file called `sales_report.csv` and prints a custom message `"File not found. Please check the file path."` if the file does not exist.

5. **Bonus (Optional)**:
   - Write a function `fix_sales_data()` that:
     - Reads data from `sales_data.csv`
     - Cleans missing values
     - Saves the cleaned data to `fixed_sales_data.csv`

---

## 🧾 Deliverables:
- Submit a **Jupyter Notebook** (`Week4_Assignment_YourName.ipynb`).
- Include:
  - Code to read, clean, and save data
  - Error handling using `try` and `except`
  - Proper markdown and code comments explaining each step

---

## 🏆 Grading Criteria

| Criteria                               | Points |
|----------------------------------------|--------|
| Correct reading and handling of CSV    | 10 pts |
| Proper handling of missing data        | 10 pts |
| Correct file saving to CSV             | 5 pts  |
| Implementing error handling            | 10 pts |
| Bonus (Optional)                       | 5 pts  |
| Code readability and documentation    | 5 pts  |
| **Total**                              | **/40**|
