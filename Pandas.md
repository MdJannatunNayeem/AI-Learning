# Pandas: The Complete Guide, from Beginner to Advanced

A hands-on guide to pandas, the Python library for data analysis. Each lesson presents the concepts, code, an explanation, and exercises with solutions. Lessons 1-6 follow the structure of Kaggle's Pandas course; the lessons after that cover intermediate and advanced topics.

## Contents

| # | Level | Lesson |
|---|---|---|
| 1 | Beginner | [Creating, Reading and Writing](#lesson-1-creating-reading-and-writing) |
| 2 | Beginner | [Indexing, Selecting and Assigning](#lesson-2-indexing-selecting-and-assigning) |
| 3 | Beginner | [Summary Functions and Maps](#lesson-3-summary-functions-and-maps) |
| 4 | Beginner | [Grouping and Sorting](#lesson-4-grouping-and-sorting) |
| 5 | Beginner | [Data Types and Missing Values](#lesson-5-data-types-and-missing-values) |
| 6 | Beginner | [Renaming and Combining](#lesson-6-renaming-and-combining) |
| 7 | Intermediate | [Data Cleaning](#lesson-7-data-cleaning) |
| 8 | Intermediate | [String Operations](#lesson-8-string-operations) |
| 9 | Intermediate | [Date and Time](#lesson-9-date-and-time) |
| 10 | Intermediate | [Advanced Groupby](#lesson-10-advanced-groupby) |
| 11 | Intermediate | [Merging in Depth](#lesson-11-merging-in-depth) |
| 12 | Intermediate | [Reshaping Data](#lesson-12-reshaping-data) |
| 13 | Intermediate | [MultiIndex](#lesson-13-multiindex) |
| 14 | Advanced | [Window Functions](#lesson-14-window-functions) |
| 15 | Advanced | [Categorical Data, Binning and One-Hot Encoding](#lesson-15-categorical-data-binning-and-one-hot-encoding) |
| 16 | Advanced | [Performance and Memory](#lesson-16-performance-and-memory) |
| 17 | Advanced | [Method Chaining](#lesson-17-method-chaining) |
| 18 | Advanced | [Common Pitfalls](#lesson-18-common-pitfalls) |
| 19 | Advanced | [Quick Visualization](#lesson-19-quick-visualization) |
| 20 | Capstone | [Projects, Cheat Sheet and Next Steps](#lesson-20-projects-cheat-sheet-and-next-steps) |

## Prerequisites

- Basic Python: variables, lists, dictionaries, functions, and `lambda` expressions
- A recent Python 3 installation (pandas 3.0 requires Python 3.11 or later; pandas 2.x supports older versions) and a Jupyter-compatible environment
- Examples were verified with pandas 3.0; most also run on pandas 2.x (differences are called out where they matter)

---

## How to Use This Guide

1. Read each lesson, but type and run the code yourself. You cannot learn pandas by reading alone.
2. Attempt the exercises at the end of each lesson before looking at the solutions. If you get stuck, expand the `<details>` block to see the solution.
3. Finish each lesson before starting the next. A solid grasp of Lessons 1-6 makes the rest much easier.
4. At a pace of one lesson plus its exercises per day, the whole guide takes about three weeks.

---

## Setup

### Install

```bash
pip install pandas numpy matplotlib
```

Working in a Jupyter Notebook or a Kaggle Notebook is the most convenient option.

### Import

```python
import pandas as pd
import numpy as np
```

`pd` and `np` are the standard aliases used throughout the pandas ecosystem.

### Dataset

Most examples in this guide use Kaggle's **Wine Reviews** dataset. You can download the `winemag-data-130k-v2.csv` file [from Kaggle](https://www.kaggle.com/datasets/zynicide/wine-reviews).

```python
reviews = pd.read_csv("winemag-data-130k-v2.csv", index_col=0)
reviews.head()
```

Columns: `country`, `description`, `designation`, `points`, `price`, `province`, `region_1`, `region_2`, `taster_name`, `taster_twitter_handle`, `title`, `variety`, `winery`.

> In a Kaggle Notebook, the path is `../input/wine-reviews/winemag-data-130k-v2.csv`.

If you prefer not to download the dataset, you can run most examples against this small synthetic DataFrame instead:

```python
small = pd.DataFrame({
    "name":   ["Rahim", "Karim", "Sumi", "Nadia", "Tania"],
    "age":    [22, 25, 21, 28, 24],
    "city":   ["Dhaka", "Khulna", "Dhaka", "Sylhet", "Dhaka"],
    "salary": [30000, 45000, 28000, 60000, np.nan],
})
```

---

# Lesson 1: Creating, Reading and Writing

## 1.1 The Two Core Objects in Pandas

| | Description | Analogy |
|---|---|---|
| **DataFrame** | A two-dimensional table (rows and columns) | An Excel sheet |
| **Series** | A one-dimensional sequence of values, a single column | One column of an Excel sheet |

Every column of a DataFrame is a Series.

## 1.2 Creating a DataFrame

### From a dictionary

```python
pd.DataFrame({"Yes": [50, 21], "No": [131, 2]})
```

```
   Yes   No
0   50  131
1   21    2
```

The dictionary **keys** become the column names, and each **list of values** becomes the data of that column.

### With text values and a custom index

```python
pd.DataFrame(
    {"Bob": ["I liked it.", "It was awful."],
     "Sue": ["Pretty good.", "Bland."]},
    index=["Product A", "Product B"],
)
```

If you omit `index=[...]`, pandas assigns 0, 1, 2, ... automatically.

### From a list of lists

```python
pd.DataFrame([[1, 2], [3, 4]], columns=["a", "b"])
```

### From a list of dictionaries

```python
pd.DataFrame([{"a": 1, "b": 2}, {"a": 3, "b": 4}])
```

Data from APIs and JSON files typically arrives in this form.

## 1.3 Creating a Series

```python
pd.Series([1, 2, 3, 4, 5])
```

```
0    1
1    2
2    3
3    4
4    5
dtype: int64
```

With a name and an index:

```python
pd.Series([30, 35, 40], index=["2015 Sales", "2016 Sales", "2017 Sales"], name="Product A")
```

> A Series is a single column of a DataFrame. A DataFrame has both an index and columns; a Series has only an index.

## 1.4 Reading Files: `read_csv`

```python
df = pd.read_csv("file.csv")
```

### Useful parameters

```python
pd.read_csv(
    "file.csv",
    index_col=0,                 # use the first column as the index
    usecols=["a", "b"],          # read only these columns
    nrows=1000,                  # read only the first 1000 rows
    skiprows=2,                  # skip the first 2 lines
    sep=";",                     # field separator (default is a comma)
    encoding="utf-8",            # important for non-ASCII text such as Bangla
    na_values=["NA", "-", "?"],  # treat these strings as missing (NaN)
    parse_dates=["date"],        # parse this column as dates
    dtype={"id": "string"},      # force a specific dtype
)
```

> If a stray `Unnamed: 0` column appears when you load a CSV, pass `index_col=0` to use it as the index instead.

### Other formats

```python
pd.read_excel("file.xlsx", sheet_name="Sheet1")   # requires openpyxl: pip install openpyxl
pd.read_json("file.json")
pd.read_parquet("file.parquet")                    # requires pyarrow
pd.read_sql("SELECT * FROM t", connection)         # from a database
pd.read_clipboard()                                # a table copied to the clipboard
```

## 1.5 Inspecting Your Data

After reading a file, **always** run a few of these first:

```python
reviews.shape          # (number of rows, number of columns)
reviews.head()         # first 5 rows
reviews.tail(3)        # last 3 rows
reviews.sample(5)      # 5 random rows
reviews.info()         # columns, dtypes, and non-null counts
reviews.describe()     # summary of numeric columns
reviews.columns        # column names
reviews.dtypes         # dtype of each column
```

## 1.6 Writing Files: `to_csv`

```python
reviews.head(10).to_csv("sample.csv")
reviews.head(10).to_csv("sample.csv", index=False)   # without the index column
reviews.head(10).to_excel("sample.xlsx", index=False)
reviews.head(10).to_json("sample.json")
```

> If you forget `index=False`, reading the file back produces an extra `Unnamed: 0` column.

## Exercise 1

1. Create a DataFrame named `fruits` with `[30]` in the `Apples` column and `[21]` in the `Bananas` column.
2. Create a DataFrame named `fruit_sales` with the index `["2017 Sales", "2018 Sales"]`, `Apples = [35, 41]`, and `Bananas = [21, 34]`.
3. Create a Series named `quantities` with the values `["4 cans", "3 cans"]`, the index `["Flour", "Milk"]`, and the name `"Dinner"`.
4. How many rows and columns does `reviews` have?
5. Save the first 10 rows of `reviews` to a CSV file without the index.

<details>
<summary>Solution</summary>

```python
# 1
fruits = pd.DataFrame({"Apples": [30], "Bananas": [21]})

# 2
fruit_sales = pd.DataFrame(
    {"Apples": [35, 41], "Bananas": [21, 34]},
    index=["2017 Sales", "2018 Sales"],
)

# 3
quantities = pd.Series(["4 cans", "3 cans"], index=["Flour", "Milk"], name="Dinner")

# 4
reviews.shape

# 5
reviews.head(10).to_csv("animals.csv", index=False)
```
</details>

---

# Lesson 2: Indexing, Selecting and Assigning

Selecting the right part of your data is one of the most common tasks in pandas.

## 2.1 Selecting Columns

```python
reviews.country          # attribute-style
reviews["country"]       # bracket-style
```

Both return a **Series**. The differences:

- If a column name contains spaces or special characters (such as `"taster name"`), only bracket-style works.
- If a column name collides with a DataFrame method name (such as `count`), attribute-style returns the method instead of the column.

**Best practice:** always use brackets.

To select multiple columns, pass **a list inside the brackets**, which gives two pairs of brackets:

```python
reviews[["country", "points"]]    # returns a DataFrame
```

To get a single value from a Series:

```python
reviews["country"][0]      # 'Italy'
```

## 2.2 `iloc`: Selecting by Position (Integer Location)

Counting starts at **0**. `iloc` ignores labels entirely.

```python
reviews.iloc[0]              # first row
reviews.iloc[:, 0]           # first column
reviews.iloc[:3, 0]          # first column of the first 3 rows
reviews.iloc[1:3, 0]         # rows at positions 1 and 2
reviews.iloc[[0, 1, 2], 0]   # a specific set of rows
reviews.iloc[-5:]            # last 5 rows
reviews.iloc[3, 1]           # a single cell
```

**Syntax:** `df.iloc[row, column]`. The row selector comes before the comma and the column selector after it. A bare `:` means "all".

## 2.3 `loc`: Selecting by Label

```python
reviews.loc[0, "country"]                      # row label 0, column "country"
reviews.loc[:, ["taster_name", "points"]]      # all rows, two columns
reviews.loc[0:3, "country"]                    # labels 0, 1, 2, 3 (end is inclusive)
```

## 2.4 The Key Difference Between `iloc` and `loc`: Slicing

```python
reviews.iloc[0:1000]     # positions 0 to 999: 1000 rows (end excluded)
reviews.loc[0:1000]      # labels 0 to 1000: 1001 rows (end included)
```

| | `iloc` | `loc` |
|---|---|---|
| Selects by | Position (0, 1, 2...) | Label (index or column name) |
| Slice end | **Excluded** | **Included** |
| Columns | By number | By name |

> Why the difference? `iloc` follows Python's list-slicing convention. `loc` works with labels such as `"Apples":"Potatoes"`, and it is hard to say what label comes after "Potatoes", so the end label is included.

**Rule of thumb:** use `loc` to filter, and `iloc` to slice by position.

## 2.5 `set_index`: Changing the Index

```python
reviews.set_index("title")
```

After this, `reviews.loc["Nicosia 2013 Vulkà Bianco (Etna)"]` works. An index can contain duplicate labels, so check that the column is unique before using it as an index.

```python
reviews = reviews.set_index("title")   # assign the result to change the original DataFrame
reviews = reviews.reset_index()        # restore the default index
```

## 2.6 Conditional Selection

Step 1: build a Series of `True`/`False` values from a condition.

```python
reviews.country == "Italy"
```

```
0         True
1        False
...
```

Step 2: pass it to `loc`.

```python
reviews.loc[reviews.country == "Italy"]
```

### Multiple conditions

```python
# AND: both conditions must be true
reviews.loc[(reviews.country == "Italy") & (reviews.points >= 90)]

# OR: at least one condition must be true
reviews.loc[(reviews.country == "Italy") | (reviews.points >= 90)]

# NOT: negation
reviews.loc[~(reviews.country == "Italy")]
```

| Operation | Python | Pandas |
|---|---|---|
| AND | `and` | `&` |
| OR | `or` | `\|` |
| NOT | `not` | `~` |

> **Wrap each condition in parentheses.** The operators `&` and `|` have higher precedence than `==`, so omitting the parentheses produces errors.

### Built-in condition methods

**`isin`**: checks whether a value is one of several options.

```python
reviews.loc[reviews.country.isin(["Italy", "France"])]
```

**`isnull` / `notnull`**: checks whether a value is missing (NaN).

```python
reviews.loc[reviews.price.notnull()]    # price is present
reviews.loc[reviews.price.isnull()]     # price is missing
```

**`between`**: checks whether a value falls within a range.

```python
reviews.loc[reviews.points.between(85, 90)]      # both ends inclusive
```

## 2.7 Assigning Values

```python
reviews["critic"] = "everyone"                          # the same value in every row
reviews["index_backwards"] = range(len(reviews), 0, -1) # a sequence
reviews["points_x2"] = reviews.points * 2               # computed from another column
```

Modifying specific cells:

```python
reviews.loc[reviews.country == "Italy", "country"] = "ITALY"
reviews.iloc[0, 0] = "Bangladesh"
```

> Always perform updates **inside a single `loc`/`iloc` call**. Writing `df[condition]["col"] = x` does not modify the original DataFrame. See Lesson 18 for details.

## Exercise 2

1. Select the `description` column as a standalone Series named `desc`.
2. Select the first row of `reviews`.
3. Select the first 10 values of the `description` column.
4. Select the rows at positions 1, 2, 3, 5, and 8.
5. Select only the `country` and `variety` columns for the first 100 rows.
6. Select the rows where `country` is Italy and `points` is at least 90.
7. Select the wines from Italy or France that have `points` of at least 90.
8. Select the `title` and `price` of wines whose `price` is not missing.
9. Change the `country` of every Italian wine to `"Italia"`.

<details>
<summary>Solution</summary>

```python
# 1
desc = reviews["description"]

# 2
reviews.iloc[0]

# 3
reviews["description"].iloc[:10]     # or reviews.description.head(10)

# 4
reviews.iloc[[1, 2, 3, 5, 8]]

# 5
reviews.loc[:99, ["country", "variety"]]
# or: reviews[["country", "variety"]].iloc[:100]

# 6
reviews.loc[(reviews.country == "Italy") & (reviews.points >= 90)]

# 7
reviews.loc[reviews.country.isin(["Italy", "France"]) & (reviews.points >= 90)]

# 8
reviews.loc[reviews.price.notnull(), ["title", "price"]]

# 9
reviews.loc[reviews.country == "Italy", "country"] = "Italia"
```
</details>

---

# Lesson 3: Summary Functions and Maps

## 3.1 Summary Functions: Understanding Your Data at a Glance

```python
reviews.points.describe()
```

```
count    129971.000000
mean         88.447138
std           3.039730
min          80.000000
25%          86.000000
50%          88.000000
75%          91.000000
max         100.000000
```

`describe()` also works on text columns, in which case it returns `count`, `unique`, `top`, and `freq`.

### Single-value summaries

```python
reviews.points.mean()          # average
reviews.points.median()        # median
reviews.points.min()
reviews.points.max()
reviews.points.sum()
reviews.points.std()           # standard deviation
reviews.points.quantile(0.9)   # 90th percentile
reviews.points.count()         # number of non-missing values
reviews.points.nunique()       # number of distinct values
```

### Text and categorical columns

```python
reviews.taster_name.unique()          # list of distinct values
reviews.taster_name.nunique()         # number of distinct values
reviews.taster_name.value_counts()    # frequency of each value (descending)
reviews.taster_name.value_counts(normalize=True)   # as proportions (0 to 1)
reviews.taster_name.value_counts(dropna=False)     # include NaN in the counts
```

## 3.2 Finding the Maximum or Minimum Row: `idxmax`, `idxmin`

```python
reviews.points.idxmax()                         # label of the row with the highest points
reviews.loc[reviews.points.idxmax(), "title"]   # the title of that wine
reviews.nlargest(5, "points")                   # top 5 rows
reviews.nsmallest(5, "price")                   # 5 cheapest rows
```

> `max()` returns the **value** itself (for example, 100), whereas `idxmax()` returns **which row it is in** (the label).

## 3.3 Maps: Transforming One Set of Values into Another

A "map" is a function that transforms one set of values into another.

### `map()`: apply a function to each value in a Series

```python
mean_points = reviews.points.mean()
reviews.points.map(lambda p: p - mean_points)
```

`lambda p: p - mean_points` is a small anonymous function that takes `p` and returns `p - mean_points`. The equivalent with a regular function:

```python
def remean(p):
    return p - mean_points

reviews.points.map(remean)     # pass remean, not remean(): no parentheses
```

`map` also accepts a **dictionary**, which is useful for recoding values:

```python
reviews.country.map({"US": "United States", "Italy": "Italia"})
```

> Keys missing from the dictionary produce `NaN`. To leave those values unchanged, use `.replace({...})` instead.

### `apply()`: operate on entire rows

Use it when the decision depends on **multiple columns**:

```python
def remean_points(row):
    row.points = row.points - mean_points
    return row

reviews.apply(remean_points, axis="columns")
```

With `axis="columns"`, each **row** is passed to the function. With `axis="index"`, each column is passed instead.

Another example, with conditions:

```python
def stars(row):
    if row.country == "Canada":
        return 3
    elif row.points >= 95:
        return 3
    elif row.points >= 85:
        return 2
    else:
        return 1

reviews.apply(stars, axis="columns")
```

### Best option: vectorized operations

For simple arithmetic, you do not need `map` or `apply`. Write the expression directly:

```python
reviews.points - reviews.points.mean()            # fast
reviews.country + " - " + reviews.region_1        # concatenate text (NaN if either value is NaN)
reviews.points / reviews.price                    # divide one column by another
```

Pandas operates on the whole column at once, which is **much faster** than `map` or `apply`.

| Approach | When to use | Speed |
|---|---|---|
| Vectorized (`a - b`) | Simple arithmetic or text concatenation | Fastest |
| `map` | A single column, custom logic, or a dictionary | Moderate |
| `apply(axis="columns")` | Multiple columns, complex logic | Slow |

### Fast conditional assignment: `np.where`, `np.select`

```python
reviews["quality"] = np.where(reviews.points >= 90, "Excellent", "Normal")

conditions = [reviews.points >= 95, reviews.points >= 85]
choices = [3, 2]
reviews["stars"] = np.select(conditions, choices, default=1)
```

This is much faster than the `apply`-based `stars` function above.

## Exercise 3

1. What is the median of the `points` column?
2. Which countries appear in the dataset (unique values)?
3. How many times does each country appear?
4. Create `centered_price` by subtracting the mean from the `price` column.
5. Which wine is the best bargain (highest points-to-price ratio)? Store its `title` in `bargain_wine`.
6. How many reviews mention "tropical" in the `description`, and how many mention "fruity"? Return the result as a Series named `descriptor_counts`.
7. Create a star rating: 3 for 95 points or more, 2 for 85 to 94, and 1 for everything else. Wines from Canada always get 3. Store the result in `star_ratings`.

<details>
<summary>Solution</summary>

```python
# 1
reviews.points.median()

# 2
reviews.country.unique()

# 3
reviews.country.value_counts()

# 4
centered_price = reviews.price - reviews.price.mean()

# 5
bargain_idx = (reviews.points / reviews.price).idxmax()
bargain_wine = reviews.loc[bargain_idx, "title"]

# 6
n_trop = reviews.description.map(lambda d: "tropical" in d).sum()
n_fruity = reviews.description.map(lambda d: "fruity" in d).sum()
descriptor_counts = pd.Series([n_trop, n_fruity], index=["tropical", "fruity"])

# 7
def stars(row):
    if row.country == "Canada":
        return 3
    elif row.points >= 95:
        return 3
    elif row.points >= 85:
        return 2
    else:
        return 1

star_ratings = reviews.apply(stars, axis="columns")

# Faster alternative
star_ratings = pd.Series(1, index=reviews.index)
star_ratings.loc[reviews.points >= 85] = 2
star_ratings.loc[(reviews.points >= 95) | (reviews.country == "Canada")] = 3
```
</details>

---

# Lesson 4: Grouping and Sorting

## 4.1 `groupby`: Computing Per Group

The core idea is **Split → Apply → Combine**:

1. **Split**: divide the rows into groups that share the same value.
2. **Apply**: run a computation on each group.
3. **Combine**: assemble the results into a single table.

```python
reviews.groupby("points").points.count()
```

- `groupby("points")` places wines with the same `points` value in one group.
- `.points` selects only the `points` column.
- `.count()` returns the number of rows in each group.

This is equivalent to `reviews.points.value_counts()`. The difference is ordering: `groupby` sorts the result by index, while `value_counts()` sorts by frequency, from highest to lowest.

Any summary function works:

```python
reviews.groupby("points").price.min()                 # cheapest wine for each points value
reviews.groupby("winery").points.mean()               # average points per winery
reviews.groupby("country").price.max()                # most expensive wine per country
reviews.groupby("country").size()                     # number of rows per country (including NaN)
```

> `size()` counts all rows, while `count()` counts only non-null values.

## 4.2 Using `apply` Within Groups

Each group is passed to the function as a small DataFrame:

```python
reviews.groupby("winery").apply(lambda df: df.title.iloc[0], include_groups=False)
```

This returns the **title of the first wine** for each winery. (`include_groups=False` avoids a deprecation warning in pandas 2.2 and later.)

You can also group by multiple columns:

```python
reviews.groupby(["country", "province"]).apply(
    lambda df: df.loc[df.points.idxmax()], include_groups=False
)
```

This returns the highest-rated wine for each `country + province` pair. The result has a **MultiIndex**.

## 4.3 `agg`: Multiple Computations at Once

```python
reviews.groupby("country").price.agg(["count", "min", "max", "mean"])
```

```
          count   min     max       mean
country
Italy     ...
US        ...
```

Each function produces its own column.

## 4.4 MultiIndex and `reset_index`

Grouping by multiple columns produces a two-level index:

```python
countries_reviewed = reviews.groupby(["country", "province"]).description.agg(["count"])
```

```
                         count
country  province
Italy    Sicily           1500
         Tuscany          2000
US       California      10000
```

Selecting a value requires both labels: `countries_reviewed.loc[("Italy", "Sicily")]`.

To convert the result back to a regular table:

```python
countries_reviewed.reset_index()
```

To avoid the MultiIndex from the start, use `groupby([...], as_index=False)`.

## 4.5 Sorting

### By values: `sort_values`

```python
countries_reviewed = countries_reviewed.reset_index()

countries_reviewed.sort_values(by="count")                    # ascending (default)
countries_reviewed.sort_values(by="count", ascending=False)   # descending
```

### By index: `sort_index`

```python
countries_reviewed.sort_index()
```

### By multiple columns

```python
countries_reviewed.sort_values(by=["country", "count"])
countries_reviewed.sort_values(by=["country", "count"], ascending=[True, False])
```

The first column takes priority; ties are broken by the next column. Pass a list to `ascending` to set the direction for each column individually.

> `NaN` values are always placed last. Sorting shuffles the index; to get a fresh 0, 1, 2, ... index, use `.reset_index(drop=True)`.

## 4.6 A Common Pipeline

```python
reviews.groupby("country").price.mean().sort_values(ascending=False)
```

The pattern is: **group, compute, sort**.

## Exercise 4

1. Which taster has written the most reviews? (`reviews_written`: number of reviews per taster)
2. What is the highest points value for each price? Sort by price. (`best_rating_per_price`)
3. Find the minimum and maximum price for each variety, then sort by `min` in descending order, breaking ties by `max`. (`sorted_varieties`)
4. Find the mean points for each reviewer. (`reviewer_mean_ratings`)
5. Which `country` and `variety` pair occurs most often? Sort from most to least frequent. (`country_variety_counts`)

<details>
<summary>Solution</summary>

```python
# 1
reviews_written = reviews.groupby("taster_twitter_handle").size()
# or reviews.taster_twitter_handle.value_counts()

# 2
best_rating_per_price = reviews.groupby("price").points.max().sort_index()

# 3
price_extremes = reviews.groupby("variety").price.agg(["min", "max"])
sorted_varieties = price_extremes.sort_values(by=["min", "max"], ascending=False)

# 4
reviewer_mean_ratings = reviews.groupby("taster_name").points.mean()
reviewer_mean_ratings.describe()

# 5
country_variety_counts = (
    reviews.groupby(["country", "variety"]).size().sort_values(ascending=False)
)
```
</details>

---

# Lesson 5: Data Types and Missing Values

## 5.1 Data Types (dtype)

Every column has a type.

```python
reviews.price.dtype          # float64
reviews.dtypes               # types of all columns
```

| dtype | Meaning |
|---|---|
| `int64` | Integers |
| `float64` | Decimal numbers (can hold NaN) |
| `object` / `string` | Text |
| `bool` | True/False |
| `datetime64[ns]` | Date and time |
| `category` | Column with a limited set of distinct values |

> Text columns typically show up as `object`. Newer versions of pandas also provide a `string` dtype, which is more reliable.

### Converting types: `astype`

```python
reviews.points.astype("float64")
reviews.points.astype("int32")         # smaller type, less memory
reviews.country.astype("category")
reviews.country.astype("string")
```

> Warning: a column containing missing values (`NaN`) cannot be converted to the standard `int64`. Use the nullable `"Int64"` type (capital I) instead.

```python
df["age"].astype("Int64")      # can hold missing values
```

## 5.2 Missing Data

pandas represents missing values as `NaN` (Not a Number).

### Finding missing values

```python
reviews[pd.isnull(reviews.country)]
reviews[reviews.country.isnull()]       # equivalent
reviews[reviews.country.notnull()]      # rows that are not missing
```

### Counting missing values

```python
reviews.isnull().sum()                  # missing values per column
reviews.price.isnull().sum()            # a single column
reviews.isnull().mean() * 100           # as a percentage
```

### Why `== np.nan` does not work

```python
reviews[reviews.price == np.nan]        # Avoid: always empty, because NaN is not equal to itself
reviews[reviews.price.isnull()]         # Preferred
```

### Filling missing values: `fillna`

```python
reviews.region_1.fillna("Unknown")
reviews.price.fillna(reviews.price.median())       # fill with the median
reviews.price.fillna(0)                            # fill with 0 (caution: skews the mean)

reviews.price.ffill()                              # carry the previous value forward
reviews.price.bfill()                              # carry the next value backward
```

### Dropping rows with missing values: `dropna`

```python
reviews.dropna()                                   # drop rows with a missing value in any column
reviews.dropna(subset=["price", "country"])        # check only these columns
reviews.dropna(how="all")                          # drop only rows where every column is missing
reviews.dropna(axis="columns", thresh=100000)      # drop columns with fewer than 100,000 non-null values
```

### Choosing an approach

| Situation | Recommended action |
|---|---|
| Very few missing values (1-2%) | `dropna` |
| Categorical column | `fillna` with `"Unknown"` |
| Numeric column that matters for the analysis | `fillna` with the median, but first investigate why values are missing |
| The missingness itself carries information | Add a new `is_missing` column |

```python
reviews["price_missing"] = reviews.price.isnull()
```

## 5.3 `replace`: Substituting Specific Values

```python
reviews.taster_twitter_handle.replace("@kerinokeefe", "@kerino")
reviews.country.replace({"US": "United States", "UK": "United Kingdom"})
reviews.price.replace(0, np.nan)          # when 0 actually means "unknown"
```

Many datasets use placeholder symbols to represent missing values (`"-"`, `"N/A"`, `"?"`, `-999`). Handle them at load time:

```python
pd.read_csv("file.csv", na_values=["-", "N/A", "?", -999])
```

## Exercise 5

1. What is the dtype of the `price` column?
2. Convert the `points` column to the `str` type.
3. How many reviews are missing a `price`?
4. Replace missing `region_1` values with `"Unknown"`, then count how often each region appears, from most to least frequent. (`reviews_per_region`)
5. Which column has the most missing values?

<details>
<summary>Solution</summary>

```python
# 1
reviews.price.dtype

# 2
reviews.points.astype("str")

# 3
n_missing_prices = reviews.price.isnull().sum()
# or len(reviews[pd.isnull(reviews.price)])

# 4
reviews_per_region = reviews.region_1.fillna("Unknown").value_counts().sort_values(ascending=False)

# 5
reviews.isnull().sum().sort_values(ascending=False)
```
</details>

---

# Lesson 6: Renaming and Combining

## 6.1 Renaming

### Renaming columns: `rename`

```python
reviews.rename(columns={"points": "score"})
```

### Renaming index labels

```python
reviews.rename(index={0: "firstEntry", 1: "secondEntry"})
```

Index labels are usually numeric, so this is rarely needed. `set_index` is used more often.

### Renaming all columns at once (cleanup)

```python
df.columns = ["a", "b", "c"]                                  # assign all new names
df.columns = df.columns.str.lower().str.replace(" ", "_")     # lowercase with underscores
```

### Naming the axes: `rename_axis`

```python
reviews.rename_axis("wines", axis="rows").rename_axis("fields", axis="columns")
```

This sets the **names** of the index and the columns without changing their labels. It is especially useful after `value_counts()`.

## 6.2 Combining: Three Methods

| Method | What it does | When to use it |
|---|---|---|
| `concat` | Stacks vertically (or joins side by side) | Data with the same structure |
| `join` | Combines side by side by matching on the **index** | Index-based combining |
| `merge` | Combines side by side by matching on **columns** | Most flexible (Lesson 11) |

### `concat`: stacking vertically

```python
canadian_youtube = pd.read_csv("CAvideos.csv")
british_youtube = pd.read_csv("GBvideos.csv")

pd.concat([canadian_youtube, british_youtube])
```

```
CA row 0        ┐
CA row 1        │ canadian
...             ┘
GB row 0        ┐
GB row 1        │ british
...             ┘
```

The index restarts at 0 for the second table, so labels are repeated. To fix this:

```python
pd.concat([canadian_youtube, british_youtube], ignore_index=True)
```

To keep track of which source each row came from, label the rows first:

```python
canadian_youtube["country"] = "CA"
british_youtube["country"] = "GB"
combined = pd.concat([canadian_youtube, british_youtube], ignore_index=True)
```

Or do it in a single step:

```python
pd.concat([canadian_youtube, british_youtube], keys=["CA", "GB"])
```

> Columns are aligned by name. If a column exists in only one table, the rows from the other table get `NaN` in that column.

### `join`: combining side by side on the index

```python
left = canadian_youtube.set_index(["title", "trending_date"])
right = british_youtube.set_index(["title", "trending_date"])

left.join(right, lsuffix="_CAN", rsuffix="_UK")
```

- `lsuffix`/`rsuffix` are **required** when both tables have columns with the same name.
- The default is a **left join**: all rows from the left table are kept, and unmatched rows get `NaN` on the right.

```python
left.join(right, lsuffix="_CAN", rsuffix="_UK", how="inner")   # only rows present in both
left.join(right, lsuffix="_CAN", rsuffix="_UK", how="outer")   # all rows from both
```

### `merge`: matching on columns (overview)

```python
meets.merge(competitors, on="MeetID")
```

Covered in detail in Lesson 11.

## Exercise 6

1. Rename the `region_1` and `region_2` columns in `reviews` to `region` and `locale`.
2. Set the name of the index to `wines`.
3. Combine the product tables from the Gaming and Movies subreddits:

```python
gaming_products = pd.read_csv("gaming.csv")
gaming_products["subreddit"] = "r/gaming"
movie_products = pd.read_csv("movies.csv")
movie_products["subreddit"] = "r/movies"
```

4. Join the meets and competitors tables from the Powerlifting dataset on `MeetID`.

<details>
<summary>Solution</summary>

```python
# 1
renamed = reviews.rename(columns={"region_1": "region", "region_2": "locale"})

# 2
reindexed = reviews.rename_axis("wines", axis="rows")

# 3
combined_products = pd.concat([gaming_products, movie_products])

# 4
powerlifting_combined = (
    powerlifting_meets.set_index("MeetID")
    .join(powerlifting_competitors.set_index("MeetID"))
)
# or powerlifting_meets.merge(powerlifting_competitors, on="MeetID")
```
</details>

---

> You now have the full foundation covered by Kaggle's Pandas course. The remaining lessons build on it with intermediate and advanced topics.

---

# Lesson 7: Data Cleaning

Real-world data is rarely clean. A large share of analysis time goes into cleaning it.

## 7.1 The First Cleaning Checklist

```python
df.info()                    # dtypes and missing values
df.isnull().sum()            # missing values per column
df.duplicated().sum()        # number of duplicate rows
df.describe()                # suspicious min/max values?
df.nunique()                 # number of distinct values per column
```

## 7.2 Removing Duplicates

```python
df.duplicated()                                   # flag each row as duplicate or not (True/False)
df[df.duplicated(keep=False)]                     # show every row that has a duplicate
df.drop_duplicates()                              # drop rows that match on all columns
df.drop_duplicates(subset=["title"])              # drop rows that match on title only
df.drop_duplicates(subset=["title"], keep="last") # keep the last occurrence
```

`keep` accepts `"first"` (default), `"last"`, or `False` (drop all duplicates).

## 7.3 Dropping Columns and Rows

```python
df.drop(columns=["region_2", "designation"])
df.drop(index=[0, 5, 10])               # specific rows
```

## 7.4 Fixing Types with `to_numeric`

When a numeric column contains text (`"12.5"`, `"N/A"`, `"$30"`):

```python
pd.to_numeric(df.price, errors="coerce")     # anything that is not a number becomes NaN
```

| `errors=` | Behavior |
|---|---|
| `"raise"` (default) | Raises an error |
| `"coerce"` | Converts non-numeric values to `NaN` |
| `"ignore"` | Returns the input unchanged (deprecated in recent pandas versions) |

Remove symbols first:

```python
df["price"] = df.price.str.replace("$", "", regex=False).str.replace(",", "", regex=False)
df["price"] = pd.to_numeric(df.price, errors="coerce")
```

## 7.5 Cleaning Text

```python
df["city"] = df.city.str.strip()                  # trim whitespace on both sides
df["city"] = df.city.str.lower()                  # lowercase
df["city"] = df.city.str.title()                  # capitalize each word
df["city"] = df.city.str.replace(r"\s+", " ", regex=True)   # collapse repeated spaces
```

Standardize inconsistent spellings:

```python
df["city"] = df.city.replace({"dhaka": "Dhaka", "DHAKA": "Dhaka", "Dacca": "Dhaka"})
```

Inspect the distinct values first with `df.city.value_counts()`.

## 7.6 Detecting Outliers

### The IQR method

```python
q1 = df.price.quantile(0.25)
q3 = df.price.quantile(0.75)
iqr = q3 - q1

lower = q1 - 1.5 * iqr
upper = q3 + 1.5 * iqr

outliers = df[(df.price < lower) | (df.price > upper)]
clean = df[df.price.between(lower, upper)]
```

### Capping values with `clip`

```python
df["price"] = df.price.clip(lower=lower, upper=upper)
```

> An outlier is not necessarily an error. A genuinely expensive wine is valid data. Consider the context before removing it.

## 7.7 Validating Data Against Rules

```python
assert df.points.between(80, 100).all(), "points out of range!"
assert df.title.is_unique, "duplicate titles found"
```

## 7.8 A Complete Cleaning Example

```python
def clean_reviews(df):
    df = df.copy()
    df = df.drop_duplicates()
    df["country"] = df.country.str.strip().str.title()
    df["price"] = pd.to_numeric(df.price, errors="coerce")
    df["region_1"] = df.region_1.fillna("Unknown")
    df = df.dropna(subset=["country", "price"])
    return df.reset_index(drop=True)

cleaned = clean_reviews(reviews)
```

## Exercise 7

Clean the following messy data:

```python
messy = pd.DataFrame({
    "name":  [" Rahim", "KARIM ", "sumi", "Rahim ", "Nadia"],
    "price": ["$1,200", "850", "N/A", "$1,200", "2,000"],
    "city":  ["dhaka", "Dhaka", "DHAKA", "dhaka", "Sylhet"],
})
```

Goal: trim and capitalize `name`, convert `price` to numbers, standardize the `city` format, and remove duplicates.

<details>
<summary>Solution</summary>

```python
clean = messy.copy()
clean["name"] = clean.name.str.strip().str.title()
clean["city"] = clean.city.str.strip().str.title()
clean["price"] = pd.to_numeric(
    clean.price.str.replace("[$,]", "", regex=True), errors="coerce"
)
clean = clean.drop_duplicates().reset_index(drop=True)
clean
```

Result: Rahim appeared twice (same name, price, and city) and now appears once. `"N/A"` became `NaN`.
</details>

---

# Lesson 8: String Operations

The `.str` accessor exposes a large set of text functions that operate on an entire column at once.

```python
s = pd.Series(["Chardonnay 2015", "pinot noir 2018", None, "Merlot 2012"])
```

## 8.1 Common Operations

```python
s.str.lower()          # lowercase
s.str.upper()
s.str.title()
s.str.len()            # string length
s.str.strip()          # trim whitespace on both sides
s.str.replace("Merlot", "Cabernet", regex=False)
```

> When a value is `None` or `NaN`, `.str` methods return `NaN` instead of raising an error. This is the main advantage of `.str`: a plain `map(lambda x: x.lower())` fails on `None`.

## 8.2 Searching

```python
s.str.contains("noir")                       # True/False
s.str.contains("noir", case=False)           # ignore case
s.str.contains("noir|merlot", case=False)    # noir or merlot (regex)
s.str.startswith("Pinot")
s.str.endswith("2018")
s.str.find("o")                              # position of first match (-1 if not found)
```

When filtering, pass `na=False` to handle `NaN` values:

```python
reviews.loc[reviews.description.str.contains("tropical", na=False)]
```

Without it, a `NaN` in the column breaks the filter.

## 8.3 Splitting

```python
s.str.split(" ")                    # each cell becomes a list
s.str.split(" ", expand=True)       # split into separate columns
s.str.split(" ", n=1, expand=True)  # split at most once
s.str.split(" ").str[0]             # first part after splitting
s.str.split(" ").str[-1]            # last part
```

Example:

```python
parts = s.str.split(" ", n=1, expand=True)
parts.columns = ["variety", "year"]
```

## 8.4 Extracting with Regex: `extract`

```python
s.str.extract(r"(\d{4})")                     # first 4-digit number (year)
s.str.extract(r"(?P<year>\d{4})")             # with a named column
s.str.extract(r"(\d{4})").astype("float")     # convert to numeric
```

Extracting the year from a wine title:

```python
reviews["year"] = reviews.title.str.extract(r"(\d{4})").astype("float")
```

## 8.5 Counting

```python
reviews.description.str.count("fruity")            # occurrences in each description
reviews.description.str.count("fruity").sum()      # total occurrences
reviews.description.str.split().str.len()          # word count per description
```

## 8.6 Concatenating

```python
reviews.country + " - " + reviews.province                     # result is NaN if either is NaN
reviews.country.str.cat(reviews.province, sep=" - ", na_rep="?")   # replace NaN with "?"
reviews[["country", "province"]].agg(" - ".join, axis=1)       # fails on NaN; use with care
```

## 8.7 Practical Examples

```python
# Most frequently used words
words = reviews.description.str.lower().str.findall(r"\w+").explode()
words.value_counts().head(10)

# Text inside parentheses in a wine title
reviews.title.str.extract(r"\((.*?)\)")
```

## Exercise 8

1. How many wines have the word "citrus" in `description` (case-insensitive)?
2. Extract the year from `title` into a new `year` column. Which year has the most reviews?
3. How many distinct varieties in the `variety` column contain the word "Red"?
4. What is the average number of words in `description`?

<details>
<summary>Solution</summary>

```python
# 1
reviews.description.str.contains("citrus", case=False, na=False).sum()

# 2
reviews["year"] = reviews.title.str.extract(r"(\d{4})").astype("float")
reviews.year.value_counts().head()

# 3
reviews.loc[reviews.variety.str.contains("Red", na=False), "variety"].nunique()

# 4
reviews.description.str.split().str.len().mean()
```
</details>

---

# Lesson 9: Date and Time

This lesson covers parsing dates and working with the `.dt` accessor.

## 9.1 Converting to Dates: `to_datetime`

```python
dates = pd.Series(["2024-01-15", "2024-02-20", "2024-03-05"])
dates.dtype                     # object (text)

dates = pd.to_datetime(dates)
dates.dtype                     # datetime64[ns]
```

When the format differs, specify `format` (faster and more reliable):

```python
pd.to_datetime("15/01/2024", format="%d/%m/%Y")
pd.to_datetime(df.date, format="%d-%b-%Y", errors="coerce")   # NaT on parse failure
```

Parsing while reading a file:

```python
pd.read_csv("file.csv", parse_dates=["date"])
```

### Format codes

| Code | Meaning | Example |
|---|---|---|
| `%Y` | 4-digit year | 2024 |
| `%y` | 2-digit year | 24 |
| `%m` | Month (number) | 01 |
| `%B` | Full month name | January |
| `%b` | Abbreviated month name | Jan |
| `%d` | Day | 15 |
| `%H:%M:%S` | Hour:minute:second | 14:30:00 |

> Warning: Is `"01/02/2024"` February 1 or January 2? When a date is ambiguous, pass `format` or `dayfirst=True`.

## 9.2 Extracting Components: `.dt`

```python
dates.dt.year
dates.dt.month
dates.dt.day
dates.dt.day_name()          # Monday, Tuesday...
dates.dt.dayofweek           # 0 = Monday ... 6 = Sunday
dates.dt.quarter
dates.dt.is_month_end
dates.dt.to_period("M")      # as a monthly period (2024-01)
```

## 9.3 Date Arithmetic

```python
df["days_since"] = (pd.Timestamp("2024-12-31") - df.date).dt.days

df["next_week"] = df.date + pd.Timedelta(days=7)
df["next_month"] = df.date + pd.DateOffset(months=1)
```

The difference between two dates is a `Timedelta`, so use `.dt.days` or `.dt.total_seconds()` to get a number.

## 9.4 Filtering by Date

```python
df[df.date >= "2024-02-01"]
df[df.date.between("2024-01-01", "2024-03-31")]
df[df.date.dt.year == 2024]
```

## 9.5 Time Series: Using Dates as the Index

```python
ts = df.set_index("date").sort_index()

ts.loc["2024"]                       # all of 2024
ts.loc["2024-02"]                    # February
ts.loc["2024-01-15":"2024-02-15"]    # a date range
```

### `resample`: grouping by time

```python
ts.resample("D").sum()      # daily
ts.resample("W").mean()     # weekly average
ts.resample("ME").sum()     # monthly total (Month End)
ts.resample("QE").sum()     # quarterly
```

> Before pandas 2.2, monthly frequency was `"M"` and quarterly was `"Q"`. Newer versions use `"ME"` and `"QE"`. If one raises an error in your version, try the other. Check your version with `pd.__version__`.

`resample` is the time-based counterpart of `groupby`.

### Filling date gaps

```python
full = pd.date_range("2024-01-01", "2024-01-31", freq="D")
ts = ts.reindex(full)               # NaN on days with no data
ts = ts.reindex(full).ffill()       # carry the previous value forward
```

## 9.6 Time Zones

```python
s = pd.to_datetime(df.timestamp)
s = s.dt.tz_localize("UTC")                 # attach a time zone
s = s.dt.tz_convert("Asia/Dhaka")           # convert to another time zone
```

## Exercise 9

```python
sales = pd.DataFrame({
    "date": pd.date_range("2024-01-01", periods=90, freq="D"),
    "amount": np.random.default_rng(0).integers(100, 1000, 90),
})
```

1. Compute the total sales for each month.
2. Which day of the week has the highest average sales?
3. Select the February data.
4. For each date, compute the number of days remaining until March 31.

<details>
<summary>Solution</summary>

```python
# 1
sales.set_index("date").resample("ME").amount.sum()

# 2
sales.groupby(sales.date.dt.day_name()).amount.mean().sort_values(ascending=False)

# 3
sales[sales.date.dt.month == 2]

# 4
(pd.Timestamp("2024-03-31") - sales.date).dt.days
```
</details>

---

# Lesson 10: Advanced Groupby

Lesson 4 introduced the fundamentals of `groupby`. This lesson covers its more powerful features.

## 10.1 Named Aggregation

```python
reviews.groupby("country").agg(
    review_count=("points", "size"),
    avg_points=("points", "mean"),
    min_price=("price", "min"),
    max_price=("price", "max"),
)
```

**Syntax:** `new_name=("column", "function")`. You can apply different functions to different columns in a single call, and the result columns get clean names.

Custom functions work too:

```python
reviews.groupby("country").agg(
    price_range=("price", lambda s: s.max() - s.min())
)
```

## 10.2 `transform`: Group Calculations with the Original Shape

`agg` returns **one** result per group. `transform` returns a result **for every row**, in the shape of the original table.

```python
reviews["country_avg_points"] = reviews.groupby("country").points.transform("mean")
reviews["vs_country_avg"] = reviews.points - reviews.country_avg_points
```

| | `agg("mean")` | `transform("mean")` |
|---|---|---|
| Result shape | One row per group | Same as the original table |
| Use it for | Summary tables | Adding new columns |

More examples:

```python
# Fill missing values using the group median (by country)
reviews["price"] = reviews.price.fillna(reviews.groupby("country").price.transform("median"))

# Each row's share of its group total
reviews["share"] = reviews.price / reviews.groupby("country").price.transform("sum")
```

## 10.3 `filter`: Keeping Groups That Meet a Condition

```python
# Only countries with at least 1,000 reviews
reviews.groupby("country").filter(lambda g: len(g) >= 1000)
```

## 10.4 Ranking and Cumulative Operations Within Groups

```python
reviews["rank_in_country"] = reviews.groupby("country").points.rank(ascending=False, method="dense")

reviews.groupby("country").points.cumsum()     # running total within each group
reviews.groupby("country").cumcount()          # sequence number within each group (0, 1, 2...)
```

### Top N per group

```python
# The 3 highest-scoring wines in each country
reviews.sort_values("points", ascending=False).groupby("country").head(3)

# Alternative
reviews.groupby("country").apply(lambda g: g.nlargest(3, "points"), include_groups=False)
```

`groupby(...).head(n)` is the simplest option, but you must sort first.

### First and last row of each group

```python
reviews.groupby("country").first()
reviews.groupby("country").last()
reviews.groupby("country").nth(0)
```

## 10.5 Grouping by Multiple Columns and Unstacking

```python
reviews.groupby(["country", "variety"]).size().unstack(fill_value=0)
```

The second index level becomes the columns, producing a clean cross table. (More detail in Lesson 12.)

## 10.6 Useful Options

```python
reviews.groupby("country", as_index=False).points.mean()   # keep country as a regular column
reviews.groupby("country", dropna=False).size()            # treat NaN as its own group
reviews.groupby("country", sort=False).size()              # skip sorting (slightly faster)
```

## 10.7 Grouping by Things Other Than Columns

```python
reviews.groupby(reviews.points // 5 * 5).size()        # groups in 5-point intervals
reviews.groupby(pd.cut(reviews.price, [0, 20, 50, 100, 5000])).size()   # groups by price range
```

## Exercise 10

1. For each country, build a single table with review count, average points, and average price using named aggregation. Include only countries with 1,000 or more reviews.
2. For each wine, compute how far its points are above or below its country's average points (`points_vs_country`).
3. For each variety, find the `title` of the wine with the highest points (one wine per variety).
4. Which country has the highest price variability (std)? Consider only countries with 100 or more reviews.

<details>
<summary>Solution</summary>

```python
# 1
summary = reviews.groupby("country").agg(
    n=("points", "size"),
    avg_points=("points", "mean"),
    avg_price=("price", "mean"),
)
summary = summary[summary.n >= 1000].sort_values("avg_points", ascending=False)

# 2
reviews["points_vs_country"] = (
    reviews.points - reviews.groupby("country").points.transform("mean")
)

# 3
idx = reviews.groupby("variety").points.idxmax()
reviews.loc[idx, ["variety", "title", "points"]]

# 4
stats = reviews.groupby("country").price.agg(["count", "std"])
stats[stats["count"] >= 100].sort_values("std", ascending=False).head(1)
```
</details>

---

# Lesson 11: Merging in Depth

`merge` is the pandas equivalent of SQL's `JOIN`.

## 11.1 Example Data

```python
employees = pd.DataFrame({
    "emp_id": [1, 2, 3, 4],
    "name": ["Rahim", "Karim", "Sumi", "Nadia"],
    "dept_id": [10, 20, 10, 30],
})

departments = pd.DataFrame({
    "dept_id": [10, 20, 40],
    "dept_name": ["Sales", "Tech", "HR"],
})
```

## 11.2 The Four Join Types

```python
employees.merge(departments, on="dept_id", how="inner")
```

| `how=` | What it keeps | In this example |
|---|---|---|
| `"inner"` (default) | Rows that match on both sides | Nadia (dept 30) and HR (40) are dropped |
| `"left"` | All rows from the left | Nadia is kept, with `dept_name = NaN` |
| `"right"` | All rows from the right | HR is kept, with employee fields as `NaN` |
| `"outer"` | All rows from both sides | Everyone is kept; unmatched fields are `NaN` |

```
inner:   [Rahim, Karim, Sumi]
left:    [Rahim, Karim, Sumi, Nadia]
right:   [Rahim, Karim, Sumi, HR]
outer:   [Rahim, Karim, Sumi, Nadia, HR]
```

> The most commonly used join is **`left`**: "Keep every row of my main table and attach extra information."

## 11.3 When the Key Names Differ

```python
employees.merge(departments, left_on="dept_id", right_on="id")
```

Both key columns are kept in the result. Remove one with `.drop(columns="id")`. (This example assumes the key column in `departments` is named `id` rather than `dept_id`.)

## 11.4 Merging on the Index

```python
employees.merge(departments, left_on="dept_id", right_index=True)
```

## 11.5 Merging on Multiple Columns

```python
a.merge(b, on=["country", "year"])
```

## 11.6 Overlapping Column Names: `suffixes`

```python
a.merge(b, on="id", suffixes=("_a", "_b"))
```

Without `suffixes`, pandas appends the default `_x` and `_y`, which can be confusing to read.

## 11.7 Making Joins Safe: `validate` and `indicator`

The biggest risk in a merge: **if keys are duplicated, the row count silently grows.**

```python
employees.merge(departments, on="dept_id", validate="many_to_one")
```

| `validate=` | Asserts that |
|---|---|
| `"one_to_one"` | Keys are unique on both sides |
| `"many_to_one"` | Keys are unique on the right |
| `"one_to_many"` | Keys are unique on the left |
| `"many_to_many"` | No check is performed |

If the assertion fails, pandas raises a `MergeError` instead of silently returning a wrong result.

### Tracking where each row came from: `indicator`

```python
result = employees.merge(departments, on="dept_id", how="outer", indicator=True)
result["_merge"].value_counts()
```

The `_merge` column contains `left_only`, `right_only`, or `both`. This is useful for finding unmatched rows:

```python
result[result["_merge"] == "left_only"]    # in the left table but not the right
```

## 11.8 Always Check After a Merge

```python
before = len(employees)
merged = employees.merge(departments, on="dept_id", how="left")
assert len(merged) == before, "row count changed, duplicate keys exist!"
```

## 11.9 `concat`, `join`, and `merge` at a Glance

| | `concat` | `join` | `merge` |
|---|---|---|---|
| Combines on | Position / column names | **Index** | **Columns** (or index) |
| Default behavior | Stacks vertically | Left join | Inner join |
| Best for | Stacking tables with the same structure | Fast index-based joins | General SQL-style joins |

## Exercise 11

1. Using `employees` and `departments` above, list the employees who have **no department** (no `dept_name`).
2. Which department has **no employees**?
3. Use `validate` to show what happens when `departments` contains the same `dept_id` twice.

<details>
<summary>Solution</summary>

```python
# 1
m = employees.merge(departments, on="dept_id", how="left")
m[m.dept_name.isnull()]                    # Nadia

# 2
o = employees.merge(departments, on="dept_id", how="outer", indicator=True)
o[o["_merge"] == "right_only"]             # HR

# 3
dup = pd.concat([departments, departments.iloc[[0]]])
employees.merge(dup, on="dept_id", validate="many_to_one")   # MergeError
```
</details>

---

# Lesson 12: Reshaping Data

This lesson covers `pivot`, `melt`, `stack`, and `crosstab`. Reshaping converts data between **long** and **wide** formats.

```
Long:                     Wide:
country  year  sales      country   2023  2024
BD       2023   10        BD         10    15
BD       2024   15        IN         20    25
IN       2023   20
IN       2024   25
```

- **Long** format: better for analysis and `groupby`
- **Wide** format: better for human readers and charts

## 12.1 `pivot`: Long to Wide

```python
long = pd.DataFrame({
    "country": ["BD", "BD", "IN", "IN"],
    "year": [2023, 2024, 2023, 2024],
    "sales": [10, 15, 20, 25],
})

long.pivot(index="country", columns="year", values="sales")
```

```
year     2023  2024
country
BD         10    15
IN         20    25
```

> `pivot` only works when each `(index, columns)` pair is **unique**. If there are duplicates, it raises an error; use `pivot_table` instead.

## 12.2 `pivot_table`: Pivot with Aggregation

```python
reviews.pivot_table(
    index="country",
    columns="variety",
    values="points",
    aggfunc="mean",
)
```

Important options:

```python
reviews.pivot_table(
    index="country",
    values=["points", "price"],
    aggfunc={"points": "mean", "price": ["min", "max"]},   # different functions per column
    fill_value=0,        # replace NaN with 0
)

# To add a total (All) row, use margins=True with a single aggfunc
reviews.pivot_table(index="country", values="points", aggfunc="mean", margins=True)
```

> Combining `margins=True` with a list of functions (such as `["min", "max"]`) raises an error. If you need a total row in that case, compute it separately.

`pivot_table` is essentially a convenient form of `groupby` plus `unstack`, and it is equivalent to an Excel PivotTable.

## 12.3 `crosstab`: Count Table for Two Categories

```python
pd.crosstab(reviews.country, reviews.points >= 90)
pd.crosstab(reviews.country, reviews.points >= 90, normalize="index")    # proportions per row
```

The `normalize` options are `"index"` (per row), `"columns"` (per column), and `True` (over the whole table).

## 12.4 `melt`: Wide to Long

```python
wide = pd.DataFrame({
    "country": ["BD", "IN"],
    "2023": [10, 20],
    "2024": [15, 25],
})

wide.melt(id_vars="country", var_name="year", value_name="sales")
```

```
  country  year  sales
0      BD  2023     10
1      IN  2023     20
2      BD  2024     15
3      IN  2024     25
```

- `id_vars`: columns that stay **unchanged**
- `var_name`: name of the new column that holds the old column names
- `value_name`: name of the new column that holds the values

You often need to `melt` wide data before plotting it.

## 12.5 `stack` and `unstack`

`unstack` moves one index level into the columns.

```python
s = reviews.groupby(["country", "variety"]).size()    # MultiIndex Series
s.unstack()                                           # variety becomes the columns
s.unstack(fill_value=0)                               # replace NaN with 0
s.unstack(level=0)                                    # country becomes the columns
```

`stack` does the opposite: it moves columns into an index level.

```python
table = s.unstack()
table.stack()
```

## 12.6 `explode`: Expanding List Cells into Rows

```python
d = pd.DataFrame({"name": ["Rahim", "Sumi"], "skills": [["Python", "SQL"], ["Excel"]]})
d.explode("skills")
```

```
    name  skills
0  Rahim  Python
0  Rahim     SQL
1   Sumi   Excel
```

After `str.split(...)` produces lists, use `explode` to turn each element into its own row.

## 12.7 Choosing the Right Tool

| Task | Use |
|---|---|
| Long to wide, no duplicates | `pivot` |
| Long to wide, with duplicates or aggregation needed | `pivot_table` |
| Counts for two categories | `crosstab` |
| Wide to long | `melt` |
| Moving MultiIndex levels | `unstack` / `stack` |
| Expanding list cells | `explode` |

## Exercise 12

1. Build a table of wine counts by country and by points band (80-84, 85-89, 90-94, 95-100).
2. Use `pivot_table` to compute the average points by country for the five most common varieties.
3. Use `melt` to convert the following wide table to long format:

```python
scores = pd.DataFrame({
    "student": ["A", "B"],
    "math": [80, 90],
    "science": [70, 85],
})
```

<details>
<summary>Solution</summary>

```python
# 1
band = pd.cut(reviews.points, [79, 84, 89, 94, 100],
              labels=["80-84", "85-89", "90-94", "95-100"])
pd.crosstab(reviews.country, band)

# 2
top5 = reviews.variety.value_counts().head(5).index
subset = reviews[reviews.variety.isin(top5)]
subset.pivot_table(index="country", columns="variety", values="points", aggfunc="mean")

# 3
scores.melt(id_vars="student", var_name="subject", value_name="score")
```
</details>

---

# Lesson 13: MultiIndex

## 13.1 What Is a MultiIndex?

An index with **multiple levels**. It is typically created when you use `groupby` on more than one column.

```python
mi = reviews.groupby(["country", "province"]).points.mean()
```

```
country  province
Italy    Sicily        88.1
         Tuscany       89.0
US       California    88.6
         Oregon        89.2
```

## 13.2 Creating One Directly

```python
idx = pd.MultiIndex.from_tuples(
    [("Italy", "Sicily"), ("Italy", "Tuscany"), ("US", "Oregon")],
    names=["country", "province"],
)
s = pd.Series([88, 89, 90], index=idx)
```

Or from columns: `df.set_index(["country", "province"])`.

## 13.3 Selection

```python
mi.loc["Italy"]                         # all provinces in Italy
mi.loc[("Italy", "Sicily")]             # one specific entry
mi.loc[["Italy", "US"]]                 # multiple countries
mi.xs("Sicily", level="province")       # Sicily in any country (cross-section)
mi.loc[(slice(None), "Oregon")]         # Oregon in every country (slicing by level)
```

> Sort the index before slicing: `mi = mi.sort_index()`. Otherwise you may get a `PerformanceWarning` or an `UnsortedIndexError`.

## 13.4 Working with Levels

```python
mi.index.names                          # level names
mi.index.get_level_values("country")    # values of one level
mi.reset_index()                        # move all levels into regular columns
mi.reset_index(level="province")        # move only one level into a column
mi.swaplevel().sort_index()             # swap the level order
mi.groupby(level="country").mean()      # group by one level
```

## 13.5 MultiIndex in Columns

`agg` and `pivot_table` often produce two-level columns:

```python
t = reviews.groupby("country").agg({"price": ["min", "max"], "points": ["mean"]})
t.columns
# MultiIndex([('price', 'min'), ('price', 'max'), ('points', 'mean')])

t["price"]                       # everything under price
t[("price", "max")]              # one specific column
```

To flatten the columns:

```python
t.columns = ["_".join(col) for col in t.columns]
# price_min, price_max, points_mean
```

## 13.6 When to Keep or Remove a MultiIndex

- **Keep it** when you use `unstack`, `xs`, or level-based calculations.
- **Remove it (`reset_index`)** before merging, before saving to CSV, and for general analysis. A flat index is simpler for most tasks.

## Exercise 13

1. Build `reviews.groupby(["country", "variety"]).points.mean()` and show all varieties for "Italy" only.
2. Show the average points for "Merlot" across all countries (use `xs`).
3. Flatten the two-level columns produced by `agg` with `["min", "max"]`.

<details>
<summary>Solution</summary>

```python
mi = reviews.groupby(["country", "variety"]).points.mean().sort_index()

# 1
mi.loc["Italy"]

# 2
mi.xs("Merlot", level="variety")

# 3
t = reviews.groupby("country").price.agg(["min", "max"])    # columns here are single-level
t2 = reviews.groupby("country").agg({"price": ["min", "max"]})
t2.columns = ["_".join(c) for c in t2.columns]
```
</details>

---

# Lesson 14: Window Functions

Window functions compute values by looking at neighboring rows: moving averages, comparisons with the previous day, and similar calculations. They are essential for time series and financial data.

```python
sales = pd.DataFrame({
    "date": pd.date_range("2024-01-01", periods=10),
    "amount": [100, 120, 90, 150, 130, 160, 140, 170, 180, 175],
}).set_index("date")
```

## 14.1 `shift`: Previous and Next Row Values

```python
sales["prev_day"] = sales.amount.shift(1)       # previous day's value
sales["next_day"] = sales.amount.shift(-1)      # next day's value
```

The first row's `prev_day` is `NaN` because there is no earlier row.

## 14.2 `diff` and `pct_change`: Changes Between Rows

```python
sales["change"] = sales.amount.diff()                # today - yesterday
sales["pct"] = sales.amount.pct_change() * 100       # percentage change
sales["change_7d"] = sales.amount.diff(7)            # compared with 7 days earlier
```

`diff()` is equivalent to `amount - amount.shift(1)`.

## 14.3 `rolling`: Moving Windows

```python
sales["ma3"] = sales.amount.rolling(3).mean()                    # 3-day moving average
sales["ma3"] = sales.amount.rolling(3, min_periods=1).mean()     # compute even with fewer rows at the start
sales["sum7"] = sales.amount.rolling(7).sum()
sales["max3"] = sales.amount.rolling(3).max()
sales["std3"] = sales.amount.rolling(3).std()
```

```
amount:  100  120   90  150  130
ma3:     NaN  NaN  103  120  123     ← (100+120+90)/3 = 103.3, ...
```

The first `window - 1` rows are `NaN`. Use `min_periods` to change this behavior.

### Time-based windows

When the index is a datetime, you can define the window in days:

```python
sales.amount.rolling("7D").mean()      # average over the last 7 days
```

## 14.4 `expanding`: From the Start to the Current Row

```python
sales["running_total"] = sales.amount.expanding().sum()      # = cumsum()
sales["running_max"] = sales.amount.expanding().max()        # = cummax()
sales["running_avg"] = sales.amount.expanding().mean()
```

Shortcuts for common cases: `cumsum()`, `cumprod()`, `cummax()`, `cummin()`.

## 14.5 `ewm`: Exponentially Weighted Windows

Gives more weight to recent data:

```python
sales["ema"] = sales.amount.ewm(span=3, adjust=False).mean()
```

## 14.6 Windows Within Groups

```python
df.groupby("product").amount.rolling(3).mean()
df["prev"] = df.groupby("product").amount.shift(1)
df["growth"] = df.groupby("product").amount.pct_change()
```

> Without `groupby`, `shift` carries values across group boundaries: the first row of the next product receives the last row of the previous product. When your data has groups, **call `groupby` first**.

## 14.7 `rank`

```python
reviews.points.rank()                          # average rank (ties share the mean)
reviews.points.rank(method="min")              # ties get the lowest rank
reviews.points.rank(method="dense")            # no gaps (1, 2, 2, 3)
reviews.points.rank(ascending=False)           # highest points = rank 1
reviews.points.rank(pct=True)                  # as a percentile
```

## Exercise 14

Using the `sales` DataFrame above:

1. Compute the 3-day moving average.
2. Compute the daily percentage change from the previous day.
3. On which days is the sales amount higher than the moving average of the previous 3 days?
4. Compute the highest sales amount so far (running max).

<details>
<summary>Solution</summary>

```python
# 1
sales["ma3"] = sales.amount.rolling(3).mean()

# 2
sales["pct"] = sales.amount.pct_change() * 100

# 3
prev_ma = sales.amount.shift(1).rolling(3).mean()
sales[sales.amount > prev_ma]

# 4
sales["running_max"] = sales.amount.cummax()
```
</details>

---

# Lesson 15: Categorical Data, Binning and One-Hot Encoding

## 15.1 The `category` dtype

For columns that have few distinct values but many repetitions (`country`, `variety`, `gender`), converting to `category` reduces memory usage and improves speed.

```python
reviews["country"] = reviews.country.astype("category")

reviews.country.cat.categories       # list of possible values
reviews.country.cat.codes            # integer code for each value
```

### Ordered categories (ordinal)

```python
size = pd.Series(["small", "large", "medium", "small"])
size = size.astype(pd.CategoricalDtype(["small", "medium", "large"], ordered=True))

size.sort_values()                   # not alphabetical: small < medium < large
size > "small"                       # comparisons work
```

### Categorical pitfalls

```python
df.groupby("country").size()          # before pandas 3.0: also shows empty categories
df.groupby("country", observed=True).size()      # only categories that actually occur
```

## 15.2 Binning: Splitting Numbers into Ranges

### `pd.cut`: custom bin edges

```python
pd.cut(reviews.price, bins=[0, 15, 30, 60, 5000])

pd.cut(
    reviews.price,
    bins=[0, 15, 30, 60, 5000],
    labels=["cheap", "mid", "premium", "luxury"],
)
```

- Bins are **closed on the right** by default: `(0, 15]` excludes 0 and includes 15.
- With `right=False`, bins become `[0, 15)`.
- With `include_lowest=True`, the first bin also includes its lower edge.

```python
reviews["price_band"] = pd.cut(reviews.price, [0, 15, 30, 60, 5000],
                               labels=["cheap", "mid", "premium", "luxury"])
reviews.price_band.value_counts()
```

### `pd.qcut`: equal-sized groups

```python
pd.qcut(reviews.price, q=4, labels=["Q1", "Q2", "Q3", "Q4"])     # four groups (quartiles)
pd.qcut(reviews.price, q=10, duplicates="drop")                  # deciles
```

| | `cut` | `qcut` |
|---|---|---|
| Split based on | Value boundaries (you choose them) | Row counts (equal per group) |
| Use when | You have meaningful boundaries (age groups) | You want an even split (percentiles) |

## 15.3 One-Hot Encoding: `get_dummies`

Converts text categories into 0/1 columns (essential for machine learning):

```python
df = pd.DataFrame({"color": ["red", "blue", "red", "green"]})

pd.get_dummies(df.color)
pd.get_dummies(df, columns=["color"], prefix="color")
pd.get_dummies(df, columns=["color"], drop_first=True)     # drop one column (avoids multicollinearity)
pd.get_dummies(df, columns=["color"], dtype=int)           # 0/1 instead of True/False
```

```
   color_blue  color_green  color_red
0           0            0          1
1           1            0          0
2           0            0          1
3           0            1          0
```

### Label encoding

```python
df["color_code"] = df.color.astype("category").cat.codes
df["color_code"] = df.color.map({"red": 0, "blue": 1, "green": 2})
```

## 15.4 Grouping Rare Categories as "Other"

```python
top = reviews.variety.value_counts().head(10).index
reviews["variety_grouped"] = reviews.variety.where(reviews.variety.isin(top), "Other")
```

`where(condition, other)` keeps the original value where the condition is true and uses `other` where it is false.

## Exercise 15

1. Split `points` into three bands, "Good" (80-85), "Great" (86-90) and "Excellent" (91-100), and count the rows in each.
2. Split `price` into quartiles and compute the mean points for each quartile.
3. One-hot encode `country` for the three most frequent countries.

<details>
<summary>Solution</summary>

```python
# 1
quality = pd.cut(reviews.points, [79, 85, 90, 100], labels=["Good", "Great", "Excellent"])
quality.value_counts()

# 2
q = pd.qcut(reviews.price, 4, labels=["Q1", "Q2", "Q3", "Q4"])
reviews.groupby(q, observed=True).points.mean()

# 3
top3 = reviews.country.value_counts().head(3).index
subset = reviews[reviews.country.isin(top3)]
pd.get_dummies(subset[["country"]], dtype=int)
```
</details>

---

# Lesson 16: Performance and Memory

On small datasets, every approach works. On millions or billions of rows, the wrong approach can mean hours of waiting.

## 16.1 The Golden Rule of Speed

| Rank | Approach | Relative speed |
|---|---|---|
| 1 | Vectorized: `df.a + df.b`, `np.where`, `.str`, `.dt` | Fastest |
| 2 | Built-in methods: `groupby().mean()`, `.map(dict)` | Fast |
| 3 | `.map(lambda)` | Slow |
| 4 | `.apply(axis=1)` | Very slow |
| 5 | `for` loop with `iterrows()` | Slowest |

### Slow

```python
result = []
for i, row in df.iterrows():
    result.append(row.points * 2)
df["new"] = result
```

### Fast

```python
df["new"] = df.points * 2
```

**Principle:** whenever you are tempted to write a loop, first check whether pandas offers a vectorized alternative.

### Measuring time (in Jupyter)

```python
%timeit reviews.points * 2
%timeit reviews.points.map(lambda p: p * 2)
%timeit reviews.apply(lambda r: r.points * 2, axis=1)
```

## 16.2 Reducing Memory Usage

### How much memory is used?

```python
reviews.info(memory_usage="deep")
reviews.memory_usage(deep=True)
```

### Technique 1: `category` (most effective for text columns)

```python
reviews["country"] = reviews.country.astype("category")
reviews["variety"] = reviews.variety.astype("category")
```

For text columns with few distinct values, this can reduce memory by 80-90%.

### Technique 2: Smaller numeric types

```python
reviews["points"] = pd.to_numeric(reviews.points, downcast="integer")    # int64 → int8
reviews["price"] = pd.to_numeric(reviews.price, downcast="float")        # float64 → float32
```

| Type | Range |
|---|---|
| `int8` | -128 to 127 |
| `int16` | ±32,767 |
| `int32` | about ±2.1 billion |
| `int64` | about ±9.2 quintillion |

### Technique 3: Read only the columns you need

```python
pd.read_csv("big.csv", usecols=["country", "points", "price"])
```

### Technique 4: Specify types while reading

```python
pd.read_csv("big.csv", dtype={"country": "category", "points": "int8"})
```

## 16.3 Very Large Files: `chunksize`

If the file does not fit in memory, read it in pieces:

```python
total = 0
for chunk in pd.read_csv("huge.csv", chunksize=100_000):
    total += chunk.price.sum()
print(total)
```

Each chunk is an ordinary DataFrame. Compute a result for each chunk and accumulate it, rather than keeping all the data.

## 16.4 Changing Formats: Parquet Instead of CSV

```python
df.to_parquet("data.parquet")
df = pd.read_parquet("data.parquet")
```

Compared with CSV, Parquet files are **much smaller**, **much faster** to read, and preserve column types (`category`, dates, and so on). It is the first choice for large datasets. (Requires `pip install pyarrow`.)

## 16.5 `query` and `eval`

On large tables, these make filters cleaner and sometimes faster:

```python
reviews.query("country == 'Italy' and points >= 90")
reviews.query("price < @max_price")                  # @ references an outside variable
reviews.query("country in ['Italy', 'France']")
```

```python
reviews.eval("ratio = points / price")               # new column
```

## 16.6 Reducing Copies

```python
df = df.drop(columns=["x"])         # creates a new copy
df["new"] = ...                     # adds the column directly, no copy
```

With large datasets, avoid creating unnecessary intermediate variables. When you no longer need one, release it with `del big_df`.

## 16.7 When to Look Beyond pandas

| Problem | Alternative |
|---|---|
| Around 1 GB and slow | `polars`, or the `pyarrow` backend |
| Larger than your machine's memory | `dask`, `polars` (lazy), DuckDB |
| Logic is easier in SQL | `duckdb`, to run SQL directly on a DataFrame |

Try to get the most out of pandas first. In most cases it is enough.

## Exercise 16

1. Measure the total memory of `reviews`. Convert `country`, `variety`, `winery` and `taster_name` to `category` and measure again. How much did it shrink?
2. Compare the timing of `reviews.points * 2` and `reviews.apply(lambda r: r.points * 2, axis=1)`.
3. Read only the `country`, `points` and `price` columns and compare the memory usage.

<details>
<summary>Solution</summary>

```python
# 1
before = reviews.memory_usage(deep=True).sum() / 1e6
cols = ["country", "variety", "winery", "taster_name"]
reviews[cols] = reviews[cols].astype("category")
after = reviews.memory_usage(deep=True).sum() / 1e6
print(f"{before:.0f} MB → {after:.0f} MB")

# 2
%timeit reviews.points * 2
%timeit reviews.apply(lambda r: r.points * 2, axis=1)

# 3
small = pd.read_csv("winemag-data-130k-v2.csv", usecols=["country", "points", "price"])
small.memory_usage(deep=True).sum() / 1e6
```
</details>

---

# Lesson 17: Method Chaining

This lesson covers `assign`, `pipe` and `query`.

## 17.1 What Is Method Chaining?

Method chaining joins methods one after another into a clean pipeline. Each step takes the result of the previous one.

### Cluttered with intermediate variables

```python
a = reviews[reviews.country == "Italy"]
b = a.dropna(subset=["price"])
c = b.assign(ratio=b.points / b.price)
d = c.sort_values("ratio", ascending=False)
e = d.head(10)
```

### Chained

```python
top10 = (
    reviews
    .query("country == 'Italy'")
    .dropna(subset=["price"])
    .assign(ratio=lambda d: d.points / d.price)
    .sort_values("ratio", ascending=False)
    .head(10)
)
```

Wrapping the whole chain in parentheses lets you put one step on each line. Reading from top to bottom tells the full story of the transformation.

## 17.2 `assign`: New Columns Without Modifying the Original

```python
reviews.assign(
    ratio=reviews.points / reviews.price,
    is_italy=reviews.country == "Italy",
)
```

When you need the **result of the previous step** in the middle of a chain, use a `lambda`:

```python
reviews.dropna(subset=["price"]).assign(ratio=lambda d: d.points / d.price)
```

Here `d` is the DataFrame at that point in the chain (after `dropna`). If you wrote `reviews.points` instead of using a `lambda`, it would refer to the original table from before `dropna`, which is usually a mistake.

## 17.3 `pipe`: Using Your Own Functions in a Chain

```python
def remove_outliers(df, col, k=1.5):
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    return df[df[col].between(q1 - k * iqr, q3 + k * iqr)]

(
    reviews
    .pipe(remove_outliers, "price")
    .groupby("country").price.mean()
)
```

`.pipe(f, args)` is equivalent to `f(df, args)`. Your own functions become part of the chain.

## 17.4 Other Useful Methods in Chains

```python
.rename(columns={...})
.astype({"points": "int16"})
.drop(columns=[...])
.fillna({"region_1": "Unknown"})
.loc[lambda d: d.points > 90]           # filter in the middle of a chain
.reset_index(drop=True)
.set_index("title")
.sort_values(...)
.head(n)
```

Passing a `lambda` to `loc` gives you the DataFrame at that point in the chain, so you can filter on columns created earlier in the same chain.

## 17.5 Full Example: A Per-Country "Bargain" Index

```python
report = (
    reviews
    .dropna(subset=["country", "price"])
    .assign(value_score=lambda d: d.points / d.price)
    .groupby("country")
    .agg(
        n=("title", "size"),
        avg_value=("value_score", "mean"),
        avg_points=("points", "mean"),
    )
    .query("n >= 500")
    .sort_values("avg_value", ascending=False)
    .round(2)
    .reset_index()
)
```

## 17.6 Debugging Techniques

When something goes wrong in a chain, insert a `.pipe(show)` step to inspect the intermediate result:

```python
def show(df, label=""):
    print(label, df.shape)
    return df

(
    reviews
    .pipe(show, "start")
    .dropna(subset=["price"])
    .pipe(show, "after dropna")
    .query("points > 90")
    .pipe(show, "after filter")
)
```

## Exercise 17

Using a chain: take the wines from France and Italy, drop rows without a price, create a `points / price` index, compute the mean index for each variety (only varieties with at least 100 reviews), and show the top 5.

<details>
<summary>Solution</summary>

```python
(
    reviews
    .query("country in ['France', 'Italy']")
    .dropna(subset=["price", "variety"])
    .assign(value=lambda d: d.points / d.price)
    .groupby("variety")
    .agg(n=("value", "size"), avg_value=("value", "mean"))
    .query("n >= 100")
    .sort_values("avg_value", ascending=False)
    .head(5)
)
```
</details>

---

# Lesson 18: Common Pitfalls

Beginners and experienced users alike make these mistakes.

## 18.1 Chained Assignment and `SettingWithCopyWarning`

```python
# ❌ Does not modify the original df (or the result is unpredictable)
df[df.country == "Italy"]["points"] = 100
df.loc[df.country == "Italy"]["points"] = 100

# ✅ A single loc selecting rows and column together
df.loc[df.country == "Italy", "points"] = 100
```

Why? `df[condition]` returns a **new copy** (or sometimes a view). Assigning to it does not reach the original table.

> In pandas 3.0, **Copy-on-Write** is the default. Under it, chained assignment never modifies the original data, and pandas emits a warning. Even on newer versions, writing in a single `loc` call remains the safe habit.

### Use `.copy()` when you want to modify a slice

```python
italy = df[df.country == "Italy"].copy()       # explicit new copy
italy["points"] = italy.points + 1             # no warning
```

## 18.2 Use `&` and `|`, Not `and` and `or`

```python
df[(df.a > 1) and (df.b < 5)]       # ❌ ValueError
df[(df.a > 1) & (df.b < 5)]         # ✅
```

Also wrap each condition in parentheses.

## 18.3 `== np.nan` Does Not Work

```python
df[df.price == np.nan]              # ❌ always empty
df[df.price.isnull()]               # ✅
```

## 18.4 Avoid `inplace=True`

```python
df.dropna(inplace=True)             # ❌ confusing, cannot be chained, and not actually faster
df = df.dropna()                    # ✅
```

The pandas team discourages `inplace`.

## 18.5 Methods Do Nothing Unless You Keep the Result

```python
df.rename(columns={"a": "b"})            # ❌ result is discarded; df is unchanged
df = df.rename(columns={"a": "b"})       # ✅
```

Almost every pandas method returns a new object, including `fillna`, `sort_values`, `drop`, `rename` and `set_index`.

## 18.6 `iloc` vs `loc` Slices

```python
df.iloc[0:3]       # 3 rows (0, 1, 2)
df.loc[0:3]        # 4 rows (0, 1, 2, 3), the end label is included
```

## 18.7 Index Order After Sorting or Filtering

```python
s = df.sort_values("points", ascending=False)
s.iloc[0]          # the top row (by position)
s.loc[0]           # the row labeled 0, wherever it is
```

Use `reset_index(drop=True)` to renumber the index.

## 18.8 `groupby` Drops Missing (NaN) Keys

```python
df.groupby("region_1").size().sum()                 # less than the total
df.groupby("region_1", dropna=False).size().sum()   # includes NaN, equals the total
```

## 18.9 Merges Can Silently Increase the Row Count

If keys are duplicated, every match produces a separate row. Always use `validate=` and compare `len()` before and after the merge.

## 18.10 Integer Columns Become Float When NaN Appears

```python
pd.Series([1, 2, None]).dtype      # float64, values 1.0, 2.0, NaN
pd.Series([1, 2, None], dtype="Int64")     # 1, 2, <NA>
```

## 18.11 Axis Confusion in `apply`

```python
df.apply(f)                  # axis=0 (default): each column is passed to the function
df.apply(f, axis=1)          # each row is passed to the function
```

## 18.12 Comparing Floating-Point Numbers

```python
0.1 + 0.2 == 0.3             # False
np.isclose(0.1 + 0.2, 0.3)   # True
```

Do not compare decimal columns such as `price` directly with `==`.

## 18.13 Do Not Ignore Warnings

A warning often signals a future error. Read `FutureWarning` and `SettingWithCopyWarning` carefully, because they usually also describe the fix.

## Exercise 18

Identify and fix the bug in each snippet:

```python
# A
reviews[reviews.points > 95]["country"] = "Elite"

# B
reviews[reviews.country == "US" or reviews.country == "France"]

# C
reviews.sort_values("price", ascending=False)
reviews.head()

# D
reviews[reviews.region_2 == np.nan]

# E
reviews.dropna(subset=["price"], inplace=True)
```

<details>
<summary>Solution</summary>

```python
# A: chained assignment
reviews.loc[reviews.points > 95, "country"] = "Elite"

# B: use | instead of or, and wrap each condition in parentheses
reviews[(reviews.country == "US") | (reviews.country == "France")]
# or reviews[reviews.country.isin(["US", "France"])]

# C: the result of sort_values was not kept
reviews = reviews.sort_values("price", ascending=False)

# D: NaN is never equal to anything
reviews[reviews.region_2.isnull()]

# E: works, but discouraged
reviews = reviews.dropna(subset=["price"])
```
</details>

---

# Lesson 19: Quick Visualization

pandas can draw charts directly on top of matplotlib, producing a quick plot in a single line.

```python
import matplotlib.pyplot as plt
```

In Jupyter, you usually do not need to call `plt.show()` separately.

## 19.1 Core Chart Types

```python
reviews.points.plot.hist(bins=20)                  # distribution
reviews.country.value_counts().head(10).plot.bar() # compare categories
reviews.country.value_counts().head(10).plot.barh()# horizontal bars (better for long names)
reviews.groupby("country").points.mean().plot.line()
reviews.plot.scatter(x="price", y="points", alpha=0.3)
reviews.points.plot.box()
reviews.points.plot.kde()                          # smooth density curve
reviews.variety.value_counts().head(5).plot.pie()
```

## 19.2 Customizing Charts

```python
ax = reviews.country.value_counts().head(10).plot.bar(
    figsize=(10, 5),
    color="steelblue",
    title="Top 10 Countries (Number of Reviews)",
)
ax.set_xlabel("Country")
ax.set_ylabel("Number of Reviews")
plt.xticks(rotation=45, ha="right")
plt.tight_layout()
plt.show()
```

## 19.3 Multiple Lines or Bars

```python
t = reviews.groupby(["country", "points"]).size().unstack(0)
t[["US", "France", "Italy"]].plot()                # three countries in one chart
```

With wide-format data, each column becomes one line or bar series. This is why `unstack` and `pivot` are so useful.

## 19.4 Subplots

```python
reviews[["points", "price"]].plot.hist(subplots=True, bins=30, figsize=(8, 6))
```

## 19.5 Which Chart to Use

| Question | Chart |
|---|---|
| How is a single number distributed? | histogram, box, kde |
| Comparing categories | bar / barh |
| Change over time | line |
| Relationship between two numbers | scatter |
| Parts of a whole (5 or fewer parts) | pie (with care) or stacked bar |

> For more polished or complex charts, learn **seaborn** and **plotly**. The pandas `.plot` interface is best suited to quick exploration.

## Exercise 19

1. Draw a histogram of `points`.
2. Draw a bar chart of the 10 countries with the highest mean points (only countries with at least 500 reviews).
3. Draw a scatter plot of `price` against `points` for prices under 500.

<details>
<summary>Solution</summary>

```python
# 1
reviews.points.plot.hist(bins=21, title="Points Distribution")

# 2
g = reviews.groupby("country").agg(n=("points", "size"), avg=("points", "mean"))
g[g.n >= 500].avg.sort_values(ascending=False).head(10).plot.barh().invert_yaxis()

# 3
reviews[reviews.price < 500].plot.scatter(x="price", y="points", alpha=0.2)
```
</details>

---

# Lesson 20: Projects, Cheat Sheet and Next Steps

## 20.1 Mini Project 1: Wine Reviews Analysis

**Goal:** a complete analysis, from cleaning to conclusions.

1. Load the data and inspect it with `info()`, `describe()` and `isnull().sum()`.
2. Clean it: remove duplicates, fill missing `region_1` values with "Unknown", and extract `year` from `title`.
3. Answer these questions:
   - Which country produces the best wine on average? (At least 500 reviews.)
   - Which variety is the best "bargain"?
   - Do points increase as price increases? (Correlation: `reviews[["price", "points"]].corr()`)
   - Which taster is the strictest or the most generous?
4. Draw two charts.
5. Write your conclusions in three lines.

## 20.2 Mini Project 2: Your Own Data

Choose your own dataset: a bank statement, mobile expenses, a Facebook data download, Spotify history, or any Kaggle dataset (Titanic, House Prices, Netflix Titles). Then:

- Write 10 questions.
- Answer each of them with pandas.
- Build a `clean()` function using a method chain.

## 20.3 Mini Project 3: Analysis with Merges

Take two related files (for example, Powerlifting meets and competitors, or Titanic plus a table of ticket prices you create). Combine them with `merge`, and verify the result using `validate` and `indicator`.

---

## Cheat Sheet

### Reading and writing
```python
pd.read_csv("f.csv", index_col=0, usecols=[...], parse_dates=[...], na_values=[...])
df.to_csv("f.csv", index=False)
df.to_parquet("f.parquet")
```

### First look
```python
df.shape  df.head()  df.info()  df.describe()  df.dtypes  df.columns
df.isnull().sum()  df.duplicated().sum()  df.nunique()
```

### Selection
```python
df["a"]                      df[["a", "b"]]
df.iloc[0]                   df.iloc[:5, :2]
df.loc[0]                    df.loc[:, ["a", "b"]]
df.loc[df.a > 5]             df.loc[(df.a > 5) & (df.b == "x")]
df.loc[df.a.isin([1, 2])]    df.loc[df.a.between(1, 5)]
df.query("a > 5 and b == 'x'")
```

### New columns and transformations
```python
df["c"] = df.a + df.b
df["c"] = df.a.map(lambda x: ...)
df["c"] = df.apply(f, axis=1)
df["c"] = np.where(cond, x, y)
df.assign(c=lambda d: d.a + d.b)
df.rename(columns={"a": "x"})
df.astype({"a": "float32"})
df.drop(columns=["a"])
```

### Missing values and duplicates
```python
df.isnull()  df.notnull()
df.fillna(v)  df.dropna(subset=[...])  df.ffill()
df.drop_duplicates(subset=[...])
df.replace({...})
```

### Summaries and groups
```python
df.a.mean()  .median()  .std()  .min()  .max()  .sum()  .count()  .nunique()
df.a.value_counts()      df.a.unique()      df.a.idxmax()
df.groupby("k").a.mean()
df.groupby("k").agg(n=("a", "size"), m=("a", "mean"))
df.groupby("k").a.transform("mean")
df.groupby("k").filter(lambda g: len(g) > 10)
```

### Sorting
```python
df.sort_values("a", ascending=False)
df.sort_values(["a", "b"], ascending=[True, False])
df.sort_index()
df.nlargest(5, "a")
```

### Combining and reshaping
```python
pd.concat([a, b], ignore_index=True)
a.merge(b, on="k", how="left", validate="many_to_one")
a.join(b, lsuffix="_a", rsuffix="_b")
df.pivot_table(index="r", columns="c", values="v", aggfunc="sum")
df.melt(id_vars="id", var_name="var", value_name="val")
pd.crosstab(df.a, df.b)
s.unstack()
df.explode("list_col")
```

### Text, dates and windows
```python
s.str.lower()  .strip()  .contains("x", na=False)  .replace("a", "b", regex=False)
s.str.split(" ", expand=True)   s.str.extract(r"(\d+)")
pd.to_datetime(s)   s.dt.year   s.dt.month   s.dt.day_name()
df.set_index("date").resample("ME").sum()
s.shift(1)   s.diff()   s.pct_change()   s.rolling(3).mean()   s.cumsum()
```

### Binning
```python
pd.cut(s, bins=[0, 10, 20], labels=["lo", "hi"])
pd.qcut(s, 4)
pd.get_dummies(df, columns=["c"], dtype=int)
```

---

## Ten rules that matter most

1. After loading a file, first inspect `shape`, `info()`, `describe()` and `isnull().sum()`.
2. Use **`loc`** for filtering and updating, and **`iloc`** for positions.
3. Combine conditions with `&`, `|` and `~`, and wrap each condition in **parentheses**.
4. Instead of writing a loop, look for a **vectorized** approach.
5. Almost every method returns a **new** object, so keep the result (`df = df.method()`).
6. Find missing values with `isnull()`, never with `== np.nan`.
7. Before a merge, check that the keys are unique, and use `validate` and `indicator`.
8. For per-group calculations, use `groupby` followed by `agg` or `transform`.
9. Write long workflows as a **chain**, and build a reusable `clean()` function.
10. Read the warnings.

---

## What to learn next

| Order | Topic | Why |
|---|---|---|
| 1 | **NumPy** (arrays, broadcasting) | The foundation of pandas |
| 2 | **Matplotlib + Seaborn** | Better visualization |
| 3 | **SQL** (`JOIN`, `GROUP BY`, window functions) | Maps almost one-to-one onto pandas concepts and is essential in industry |
| 4 | **Kaggle: Data Cleaning, Data Visualization** | Hands-on practice |
| 5 | **scikit-learn** (machine learning) | Using data prepared with pandas |
| 6 | **Polars / DuckDB** | For larger datasets |
| 7 | **Kaggle competitions**: Titanic, House Prices | Applying skills to real problems |

## References

- Official pandas documentation: <https://pandas.pydata.org/docs/>
- 10 Minutes to pandas: <https://pandas.pydata.org/docs/user_guide/10min.html>
- Kaggle Pandas Course: <https://www.kaggle.com/learn/pandas>
- pandas Cookbook and User Guide (advanced sections): in the official docs

---

The best way to learn pandas is regular hands-on practice: pose a question, answer it from the data, and read error messages carefully when you get stuck.

---

## Acknowledgements

Lessons 1-6 follow the topic structure of the [Kaggle Pandas course](https://www.kaggle.com/learn/pandas). All explanations, examples, and exercises in this guide were written independently. The datasets referenced (Wine Reviews, YouTube Trending Videos, Things on Reddit, Powerlifting Database) are hosted on Kaggle and are not redistributed here; please follow each dataset's license.

## Author

**Md Jannatun Nayeem** ([GitHub](https://github.com/MdJannatunNayeem))

Feedback, corrections, and pull requests are welcome.
