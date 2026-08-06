**Data Cleaning and Transformation:**
The goal was to take a raw dataset with inconsistencies, missing values, and formatting errors and transform into downstream data analysis and business intelligence.

---------------------

**Handling Missing datas**
Data Summarization
Data Transformation(splitting & Merging)
Data Formatting
Conditional Formatting
Tools Used Microsoft EXCEL
Text Function: LEFT,RIGHT,MID,PROPER,CONCANATE
Data Tools:Remove Duplicates,Text-to-Columns, and Conditional Formatting.
Data cleaning and transformation in Excel involves removing errors, duplicates, inconsistencies, and formatting issues so your dataset is accurate, reliable, and ready for analysis. The most powerful tools for this are built-in Excel functions (like TRIM, CLEAN, Remove Duplicates) and Power Query for automation.

------------------------

🔑 Key Data Cleaning Techniques in Excel
Remove Duplicates

Go to Data → Remove Duplicates.

Select relevant columns and confirm.

Fix Formatting Issues

Standardize dates, times, and currency using Format Cells.

Convert numbers stored as text into actual numbers.

-------------------

**Clean Text Data**

TRIM: Removes extra spaces.

CLEAN: Removes non-printable characters.

PROPER/UPPER/LOWER: Standardizes capitalization.

-------------------------

**Handle Missing Values**
Use Go To Special → Blanks to quickly locate them.

Highlight Errors

Use Conditional Formatting to flag inconsistencies.

Apply ISERROR or IFERROR formulas to manage invalid entries.

Spell Check & Find/Replace
Correct typos with Review → Spelling.

Use Find & Replace for bulk corrections.

--------------------------

**⚙️ Data Transformation Techniques**
Text to Columns

Split combined data (e.g., “Name, Address”) into separate columns.

Merge Columns

Use =CONCATENATE() or =TEXTJOIN() to combine fields.

Pivot Tables

Summarize and restructure data for analysis.

Power Query (Get & Transform)

Automates cleaning: remove duplicates, change data types, split/merge columns, and apply transformations across large datasets.

Found under Data → Get & Transform Data.
🚨 Challenges & Risks
Manual cleaning is error-prone: Missing a duplicate or typo can distort analysis.

Large datasets: Manual methods slow down; Power Query or AI is essential.

Inconsistent sources: Data imported from multiple systems often has mixed formats.

Over-cleaning risk: Removing too much data (like blanks or outliers) may lose valuable insights.

Final Output:

<img width="1600" height="900" alt="cl" src="https://github.com/user-attachments/assets/d0c3bc9d-feab-40cb-b1b5-3bf2035071f0" />


Fill blanks with “Unknown” or use averages for
