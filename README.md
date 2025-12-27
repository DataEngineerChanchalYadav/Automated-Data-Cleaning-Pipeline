# 🛡️ Advanced Data Engineering: Automated Cleaning & Transformation Pipeline

## 🚀 Architectural Overview
This project demonstrates a production-grade data cleaning engine built using **Object-Oriented Programming (OOP)** principles in Python. Instead of simple scripts, this tool uses a class-based architecture to create a repeatable, scalable, and maintainable data pipeline.

## 🛠️ Key Engineering Features
* **Method Chaining:** Implemented a fluent interface (method chaining) that allows multiple cleaning steps to be executed in a single readable block.
* **Automated Logging:** Integrated Python's `logging` module to provide real-time status updates on data transformations, essential for debugging in production environments.
* **Intelligent Data Imputation:** Built logic to automatically distinguish between numeric and categorical columns, applying Mean Imputation or Constant Filling accordingly.
* **Data Standardization:** Robust handling of inconsistent date formats and conversion of "dirty" string values into clean numeric data.

## ⚙️ Tech Stack & Tools
* **Python:** Core programming language.
* **Pandas & NumPy:** For high-performance data manipulation and handling null values.
* **Logging Module:** For professional process tracking.
* **Google Colab:** For cloud-based development and testing.

## 📊 Sample Transformation Impact
| Metric | Before Cleaning (Raw) | After Pipeline (Cleaned) |
| :--- | :--- | :--- |
| **Duplicates** | Multiple redundant rows | 0 (Automatically removed) |
| **Missing Values** | Nulls in Salary/Name | 100% Filled (Statistical/Fixed) |
| **Data Types** | Mixed Strings & Floats | Standardized Numeric & Datetime |

## 🚀 How to Run
Click the **"Open in Colab"** button inside the notebook to run the pipeline on live sample data!
