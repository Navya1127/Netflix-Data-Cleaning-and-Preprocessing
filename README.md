# Netflix-Data-Cleaning-and-Preprocessing

## Project Objective

The objective of this project is to clean and preprocess the Netflix Movies and TV Shows dataset to improve data quality and prepare it for further analysis. The project focuses on identifying and handling missing values, checking duplicate records, standardizing text data, and converting data types into appropriate formats.

## Dataset Used

- [Netflix Movies and TV Shows Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Original dataset: `netflix_titles.csv`
- Total records: 8,807
- Total columns: 12

## Data Cleaning Tasks

- Identified columns containing missing values.
- Calculated the percentage of missing values in each column.
- Handled missing values using suitable placeholder values.
- Checked for duplicate records.
- Standardized text values by removing unnecessary leading and trailing spaces.
- Converted the `date_added` column into datetime format.
- Standardized column names by converting them into lowercase and replacing spaces with underscores.
- Verified the cleaned dataset.

## Process

- Loaded the Netflix dataset into a Pandas DataFrame using Google Colab.
- Explored the dataset using `head()`, `tail()`, `shape`, `columns`, and `dtypes`.
- Identified missing values using `isnull()` and calculated their percentages.
- Replaced missing values in the `director`, `cast`, `country`, `rating`, and `duration` columns with suitable placeholder values.
- Checked for duplicate records. No duplicate records were found.
- Removed unnecessary leading and trailing spaces from text columns.
- Converted the `date_added` column into datetime format.
- Standardized column names for consistency.
- Performed final verification of the cleaned dataset.
- Exported the cleaned data into a new CSV file.

## Key Performance Indicators (KPIs)

- **Total Records Processed:** 8,807
- **Total Columns:** 12
- **Duplicate Records:** 0
- **Columns with Missing Values Initially:** 6
- **Columns with Missing Values After Cleaning:** 1 (`date_added`)
- **Missing Dates Retained:** 10
- **Final Dataset Size:** 8,807 rows × 12 columns

## Tools and Technologies Used

- Python
- Pandas
- Google Colab
- Kaggle Dataset

## Screenshots

### 1. Original Dataset

![Original Dataset](Screenshots/Original_Dataset.png)

### 2. Missing Value Analysis

![Missing Value Analysis](Screenshots/Missing_Value_Analysis.png)

### 3. Data Cleaning Process

![Data Cleaning Process](Screenshots/Data_Cleaning_Process.png)

### 4. Final Verification

![Final Verification](Screenshots/Final_Verification.png)

## Final Results

- Successfully processed all 8,807 records.
- Handled missing values in the `director`, `cast`, `country`, `rating`, and `duration` columns.
- No duplicate records were found.
- Removed unnecessary spaces from text columns.
- Successfully converted the `date_added` column into datetime format.
- Standardized column names.
- Retained 10 missing dates as `NaT` because the original dataset did not contain those dates.
- Exported the cleaned dataset as `cleaned_netflix_dataset.csv`.

## Project Files

- `Netflix_Data_Cleaning_and_Preprocessing.ipynb` – Google Colab notebook containing the complete Python code and outputs.
- `cleaned_netflix_dataset.csv` – Final cleaned dataset.
- `Screenshots/` – Screenshots documenting the data cleaning process and results.

## Final Conclusion

The Netflix Movies and TV Shows dataset was successfully cleaned and preprocessed using Python and Pandas. Missing values were handled using appropriate placeholders, duplicate records were checked, unnecessary spaces were removed, and date and column formats were standardized.

The final cleaned dataset contains 8,807 records and 12 columns. It is now organized and ready for further data exploration, visualization, and analysis.