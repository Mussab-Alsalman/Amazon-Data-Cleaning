This project focuses on cleaning an Amazon product dataset to ensure it is ready for downstream analysis. The workflow is implemented in Python using pandas, numpy, and regular expressions.

Key steps:

Regex-based normalization
Applied targeted regular expressions to standardize and correct columns containing inconsistent text patterns, mixed units, symbols, or non-numeric characters.

Handling missing values
Extracted product categories from the title column and used these derived categories to impute missing numerical values using category-level means, ensuring more context-aware imputations.

Data type correction
Converted columns to their appropriate data types (numeric, categorical, datetime) to ensure accurate computation and efficient memory usage.

Overall, the cleaning pipeline ensures that the dataset is consistent, structured, and analytically reliable.
