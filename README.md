# Udemy Courses Data Cleaning

A clean and structured dataset of **Udemy** courses prepared using **Python** for exploratory data analysis (EDA) and visualization. The raw dataset was audited, cleaned, and standardized to ensure accurate metrics and reliable insights.

## 📌 Overview
Online learning datasets often contain messy formatting, missing values, inconsistent data types, or duplicate records that can distort analysis. This repository provides the cleaned Udemy dataset along with the Python workflow used to prepare it.

## 📊 Dataset Columns
| Column Name | Description |
| :--- | :--- |
| `course_id` | Unique identifier for each Udemy course |
| `course_title` | Title of the course |
| `num_reviews` | Total number of reviews received by the course |
| `num_lectures` | Total number of lectures included in the course |

## 🧹 Data Cleaning Summary
- **Missing & Null Values:** Audited and handled missing records across course attributes to maintain data integrity.
- **Duplicates:** Identified and removed duplicate entries based on `course_id` and `course_title` to prevent skewed counts.
- **Text & String Standardization:** Trimmed extra whitespace and standardized formatting in `course_title`.
- **Data Types & Validation:** Ensured `course_id`, `num_reviews`, and `num_lectures` are stored as clean numeric/integer types and checked for invalid or negative values.

## 🛠️ Tools & Libraries Used
- **Python** (`pandas`, `numpy`)

## 📂 Repository Structure
- `data/raw/` — Original raw dataset *(if included)*
- `data/cleaned/` — Cleaned dataset ready for analysis
- `notebooks/` — Jupyter Notebook / Python script containing the data cleaning steps

## 🚀 Potential Analysis Ideas
- Distribution of reviews (`num_reviews`) and lecture counts (`num_lectures`) across courses
- Identifying top-reviewed courses and examining the relationship between number of lectures and user engagement
