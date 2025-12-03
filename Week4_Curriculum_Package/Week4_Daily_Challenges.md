
# 🧠 Week 4 – Daily Challenges

## Dataset Theme: Sales Transaction Data

### 🗓️ Monday — Reading and Writing Text Files
**Scenario:**  
You’ve received a text file containing product names and prices. Your manager needs you to read this data and save it to a new file.

**Challenge:**  
Write a Python script that reads product data from a `.txt` file, processes it, and writes the result to a new file called `processed_products.txt`.

**Hint:** Use `open()`, `.read()`, and `.write()` to handle the text file.

---

### 🗓️ Tuesday — Handling Missing Data in Files
**Scenario:**  
The sales data CSV you received has missing values for some customers and products. You need to clean this data before performing analysis.

**Challenge:**  
- Read the CSV file `sales_data.csv`
- Replace missing customer information with "Unknown" and product prices with the average price.

**Hint:** Use `pandas` `fillna()` or `replace()` to handle missing data.

---

### 🗓️ Wednesday — Writing to CSV Files
**Scenario:**  
You need to save your cleaned sales data back to a new CSV file for the next analysis stage.

**Challenge:**  
Write the cleaned data (from yesterday's task) to a new file called `cleaned_sales_data.csv`.

**Hint:** Use `pandas.DataFrame.to_csv()` to write the DataFrame to CSV.

---

### 🗓️ Thursday — File Error Handling
**Scenario:**  
You try to read a file, but it may not exist or could be corrupted. You need to handle such errors gracefully.

**Challenge:**  
- Write a script that attempts to open a file called `sales_report.csv`. If it fails, print a message: `"File not found. Please check the file path."`
- Implement **error handling** using `try`, `except`, and `finally` blocks.

**Hint:** Use `try-except` to catch the error and display the custom message.

---

### 🗓️ Friday — Working with CSV Files
**Scenario:**  
The CSV file you received is formatted incorrectly, with some rows missing product IDs. Your manager wants you to fix this.

**Challenge:**  
- Read the `transactions.csv` file.
- Remove rows that do not have a valid `ProductID`.
- Write the cleaned data to a new file called `valid_transactions.csv`.

**Hint:** Use `pandas.DataFrame.dropna()` or `pandas.DataFrame.isna()` to clean the data.
