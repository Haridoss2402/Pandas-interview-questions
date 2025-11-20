# Pandas-interview-questions

1. What is Pandas?

Definition:
Pandas is a Python library for data cleaning, manipulation, analysis, and preprocessing, built on NumPy.

🔵 2. What is a Series?

Definition:
A 1-dimensional labeled array that holds one column of data.

🔵 3. What is a DataFrame?

Definition:
A 2-D table with rows and columns, like SQL/Excel.

🔵 4. Difference between Series and DataFrame?

Series: 1D, single column

DataFrame: 2D, multiple columns

🔵 5. How to read files in Pandas?

Definition:
Functions to load external data.

pd.read_csv(), pd.read_excel(), pd.read_json()

🔵 6. What is df.head() and df.tail()?

Definition:
Show first or last n rows (default 5).

🔵 7. What is df.info()?

Definition:
Shows column names, datatypes, null counts, memory usage.

🔵 8. What is df.describe()?

Definition:
Summary statistics for numeric columns.

🔵 9. What is df.shape?

Definition:
Returns (rows, columns).

🔵 10. How to select columns?

Definition:
Access columns using indexing.

🔵 11. What is loc?

Definition:
Label-based (row/column names).

🔵 12. What is iloc?

Definition:
Integer index-based (positions).

🔵 13. Difference between loc and iloc?

loc → labels

iloc → index numbers

🔵 14. What is Boolean Indexing?

Definition:
Filter rows using conditions.

🔵 15. What is df.isnull() / df.notnull()?

Definition:
Detect missing values.

🔵 16. How to fill missing values?

Definition:
Replace NaN using fillna().

🔵 17. How to drop missing values?

Definition:
Remove NaN rows/columns using dropna().

🔵 18. What does inplace=True mean?

Definition:
Apply changes directly to DataFrame, without creating a copy.

🔵 19. What is df.apply()?

Definition:
Apply function on rows/columns.

🔵 20. What is df.applymap()?

Definition:
Apply function element-wise to entire DataFrame.

🔵 21. Difference between apply() and applymap()?

apply → row/column

applymap → each cell

🔵 22. What is groupby()?

Definition:
Group rows based on a column and perform aggregation.

🔵 23. What is aggregation?

Definition:
Operations like mean, sum, min, max on groups.

🔵 24. What is df.merge()?

Definition:
SQL-style join on columns (inner, left, right, outer).

🔵 25. Difference between merge(), join(), concat()?

merge → join by columns

join → join by index

concat → stack DataFrames vertically/horizontally

🔵 26. What is df.concat()?

Definition:
Combine DataFrames along axis 0 or 1.

🔵 27. What is pivot_table()?

Definition:
Create Excel-like pivot summary.

🔵 28. What is melt()?

Definition:
Convert wide data → long data.

🔵 29. What is sort_values()?

Definition:
Sort rows by column values.

🔵 30. What is sort_index()?

Definition:
Sort DataFrame by index.

🔵 31. What is df.nunique()?

Definition:
Number of unique values per column.

🔵 32. What is df.value_counts()?

Definition:
Counts occurrences of unique values.

🔵 33. How to remove duplicates?

Definition:
Use drop_duplicates().

🔵 34. How to change data type?

Definition:
Use astype().

🔵 35. What is df.corr()?

Definition:
Correlation between numeric columns (−1 to +1).

🔵 36. What is df.iterrows()?

Definition:
Row-by-row iteration (slow).

🔵 37. What is vectorization in Pandas?

Definition:
Performing operations using fast NumPy-based column operations instead of loops.

🔵 38. What is df.reset_index()?

Definition:
Reset index to default (0,1,2…).

🔵 39. What is a MultiIndex?

Definition:
Index with multiple levels for rows or columns.

🔵 40. What is resampling?

Definition:
Used in time-series to change frequency
(e.g., convert daily → monthly).

df.resample('M').sum()

🔵 41. What is df.sort_values(by=['col'])?

Definition:
Sort DataFrame by given column(s).

🔵 42. What is df.cumsum(), df.cumprod()?

Definition:
Cumulative sum / product.

🔵 43. What is df.groupby().transform()?

Definition:
Returns transformed values same shape as original DataFrame.

🔵 44. What is df.map()?

Definition:
Map values in a Series using dict or function.

🔵 45. What is df.replace()?

Definition:
Replace specific values.

🔵 46. What is df.set_index()?

Definition:
Set a column as index.

🔵 47. What is df.idxmax(), df.idxmin()?

Definition:
Return index of max/min values.

🔵 48. What is df.drop()?

Definition:
Remove rows/columns.

🔵 49. What is df.sample()?

Definition:
Randomly select rows.

🔵 50. What is df.memory_usage()?

Definition:
Shows memory usage per column.



####################################

1. What is Pandas?

Pandas is a Python library used for data manipulation, cleaning, transformation, and analysis, based on Series and DataFrame objects.

🔵 2. What is a Series?

A 1-dimensional labeled array that can hold any data type.

s = pd.Series([10,20,30])

🔵 3. What is a DataFrame?

A 2-dimensional table (rows + columns) similar to Excel/SQL table.

df = pd.DataFrame({"A":[1,2],"B":[3,4]})

🔵 4. Difference between Series and DataFrame?
Series	DataFrame
1D	2D
Single column	Multiple columns
No column name required	Column names required
🔵 5. How to read/write data in Pandas?
pd.read_csv("file.csv")
df.to_csv("file.csv")

🔵 6. What is df.head() and df.tail()?

head() → first 5 rows

tail() → last 5 rows

🔵 7. How to check shape of DataFrame?
df.shape    # (rows, columns)

🔵 8. What is df.info()?

Shows:

column names

data types

non-null count

memory usage

🔵 9. What is df.describe()?

Summary statistics of numeric columns: mean, std, min, max, percentiles.

🔵 10. How to select columns?
df["col"]
df[["col1","col2"]]

🔵 11. Row selection using iloc and loc

loc → label-based

iloc → index-based (integer)

df.loc[0:3]
df.iloc[0:3]

🔵 12. Difference between loc and iloc?
loc	iloc
Uses labels	Uses index positions
Inclusive indexing	Exclusive indexing
🔵 13. Filtering rows (Boolean Indexing)
df[df["Age"] > 30]

🔵 14. What is df.isnull() and df.notnull()?

Used to detect missing values.

df.isnull().sum()

🔵 15. How to fill missing values?
df.fillna(0)
df["col"].fillna(df["col"].mean())

🔵 16. How to drop missing values?
df.dropna()

🔵 17. What is inplace=True?

Modifies the original DataFrame.

df.dropna(inplace=True)

🔵 18. How to rename columns?
df.rename(columns={"A":"Age"}, inplace=True)

🔵 19. What is df.apply()?

Apply function across rows/columns.

df["col"].apply(lambda x: x*2)

🔵 20. What is df.applymap()?

Element-wise function for entire DataFrame.

🔵 21. Difference between apply() vs applymap()?
apply	applymap
Works on Series or row/column	Works on entire DataFrame
Axis-based	Element-wise
🔵 22. What is groupby()?

Groups data based on column and performs aggregation.

df.groupby("Department")["Salary"].mean()

🔵 23. What is aggregation?

Operations like mean, sum, count on groups.

df.groupby("Team").agg({"Score":"mean"})

🔵 24. What is df.merge()?

SQL-style join operation: left, right, inner, outer.

pd.merge(df1, df2, on="ID")

🔵 25. Difference between merge() and join()?
merge	join
Join on columns	Join on index
More control	Less flexible
🔵 26. What is concat()?

Stacks DataFrames vertically or horizontally.

pd.concat([df1, df2], axis=0)

🔵 27. What is pivot_table()?

Summarises data similar to Excel pivot.

🔵 28. What is melt()?

Converts wide format → long format.

🔵 29. What is df.sort_values()?

Sort by column values.

df.sort_values("Salary", ascending=False)

🔵 30. What is df.sort_index()?

Sort by index.

🔵 31. What is df.nunique()?

Counts number of unique values.

🔵 32. How to remove duplicates?
df.drop_duplicates()

🔵 33. What is df.value_counts()?

Counts frequency of unique values.

🔵 34. How to change data type?
df["col"] = df["col"].astype(int)

🔵 35. What is df.corr()?

Correlation between numeric columns.

🔵 36. What is df.iterrows()?

Row-wise iteration (slow).

🔵 37. What is vectorization in Pandas?

Using fast column operations instead of loops.

🔵 38. How to reset index?
df.reset_index(drop=True)

🔵 39. What is multi-index?

Multiple levels of indexing in rows/columns.

🔵 40. What is resampling?

Used with time-series to convert frequency.

Example:

df.resample('M').sum()



