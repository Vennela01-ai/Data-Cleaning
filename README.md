Nashville Housing Data Cleaning Project

This project focuses on cleaning and preparing the Nashville Housing dataset to make it suitable for analysis. The raw dataset contained inconsistent formats, missing values, combined address fields, duplicate records, and unclear categorical values. The objective was to enhance the data quality, structure, and usability through systematic SQL-based data cleaning steps.

🔍 What Was Done

Standardized Date Format: Converted date values into a consistent format to ensure accurate sorting and filtering.
Handled Missing Property Addresses: Filled null address fields by matching records with the same property parcel, improving completeness of key location data.
Split Address Fields: Separated combined address fields into clear columns (Street, City, State) to make the dataset more structured and analysis-friendly.
Normalized Categorical Values: Replaced unclear Y/N values in the "Sold as Vacant" field with meaningful labels (Yes/No) for better readability.
Removed Duplicate Records: Identified and eliminated duplicate entries to ensure data accuracy and reliability.
Dropped Unnecessary Columns: Removed columns no longer needed after restructuring to keep the dataset clean and efficient.

🎯 Outcome

The dataset is now:
Clean, consistent, and standardized
Free from duplicates and missing critical information
Easier to analyze, visualize, and derive insights from
Structured for future reporting and analysis workflows
