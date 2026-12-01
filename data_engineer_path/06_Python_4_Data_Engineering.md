# Python for Data Engineering: Interview Study Guide

Short and simple answers for English learners, with code examples. Includes the Python section of the DataCamp data engineering interview guide, plus Python fundamentals, pandas, and coding exercises.

## Table of Contents

- **[1. Libraries and Performance](#1-libraries-and-performance)**
   - [Q1. Which Python libraries are most efficient for data processing?](#q1-which-python-libraries-are-most-efficient-for-data-processing)
   - [Q2. How do you handle large datasets in Python that do not fit into memory?](#q2-how-do-you-handle-large-datasets-in-python-that-do-not-fit-into-memory)
   - [Q3. How do you make sure your Python code is efficient?](#q3-how-do-you-make-sure-your-python-code-is-efficient)
- **[2. Data Quality and Data Collection](#2-data-quality-and-data-collection)**
   - [Q4. How do you make sure your data pipelines have good data integrity and quality?](#q4-how-do-you-make-sure-your-data-pipelines-have-good-data-integrity-and-quality)
   - [Q5. How do you handle missing data in your datasets?](#q5-how-do-you-handle-missing-data-in-your-datasets)
   - [Q6. How do you handle API rate limits when fetching data in Python?](#q6-how-do-you-handle-api-rate-limits-when-fetching-data-in-python)
- **[3. Python Fundamentals](#3-python-fundamentals)**
   - [Q7. What is the difference between a list, a tuple, a set, and a dictionary?](#q7-what-is-the-difference-between-a-list-a-tuple-a-set-and-a-dictionary)
   - [Q8. What are generators and `yield`? Why do they help with large data?](#q8-what-are-generators-and-yield-why-do-they-help-with-large-data)
   - [Q9. What are list comprehensions, and when should you use them?](#q9-what-are-list-comprehensions-and-when-should-you-use-them)
   - [Q10. What are decorators?](#q10-what-are-decorators)
   - [Q11. How do you handle exceptions in Python?](#q11-how-do-you-handle-exceptions-in-python)
   - [Q12. What is the GIL, and how does it affect parallelism?](#q12-what-is-the-gil-and-how-does-it-affect-parallelism)
   - [Q13. What is the difference between multithreading, multiprocessing, and `asyncio`?](#q13-what-is-the-difference-between-multithreading-multiprocessing-and-asyncio)
   - [Q14. What is the difference between a shallow copy and a deep copy?](#q14-what-is-the-difference-between-a-shallow-copy-and-a-deep-copy)
- **[4. pandas](#4-pandas)**
   - [Q15. What is the difference between `merge`, `join`, and `concat` in pandas?](#q15-what-is-the-difference-between-merge-join-and-concat-in-pandas)
   - [Q16. How do you use `groupby` and aggregation functions in pandas?](#q16-how-do-you-use-groupby-and-aggregation-functions-in-pandas)
   - [Q17. What does `apply` do in pandas, and why can it be slow?](#q17-what-does-apply-do-in-pandas-and-why-can-it-be-slow)
   - [Q18. How do you remove duplicates and reduce memory use in pandas?](#q18-how-do-you-remove-duplicates-and-reduce-memory-use-in-pandas)
- **[5. Coding Exercises](#5-coding-exercises)**
   - [Q19. Coding exercise: Find duplicates in a list or a DataFrame](#q19-coding-exercise-find-duplicates-in-a-list-or-a-dataframe)
   - [Q20. Coding exercise: Count word frequency in a file](#q20-coding-exercise-count-word-frequency-in-a-file)
   - [Q21. Coding exercise: Flatten a nested JSON](#q21-coding-exercise-flatten-a-nested-json)
   - [Q22. Coding exercise: Read a very large file line by line](#q22-coding-exercise-read-a-very-large-file-line-by-line)
   - [Q23. Coding exercise: Join two datasets and calculate an aggregate](#q23-coding-exercise-join-two-datasets-and-calculate-an-aggregate)

---

## 1. Libraries and Performance

### Q1. Which Python libraries are most efficient for data processing?
Choose the library by the size and type of your data:
- **pandas:** works with tables (DataFrames). Good for cleaning and analysis.
- **NumPy:** fast math on numeric arrays.
- **Dask:** works like pandas, but runs in parallel and can handle data bigger than memory.
- **PySpark:** for very large data and real-time processing on a cluster.

[⬆️ Back to index](#table-of-contents)

### Q2. How do you handle large datasets in Python that do not fit into memory?
Use tools that do not load all the data at once:
- **Dask:** pandas-like code, processed in parallel.
- **PySpark:** distributed processing on many machines.
- **pandas with chunks:** read the file in small pieces.

```python
# Dask: read a large file
import dask.dataframe as dd
df = dd.read_csv('large_dataset.csv')
```

```python
# PySpark: read a large file
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName('data_processing').getOrCreate()
df = spark.read.csv('large_dataset.csv', header=True, inferSchema=True)
```

```python
# pandas: read the file in chunks
import pandas as pd
chunk_size = 10000
for chunk in pd.read_csv('large_dataset.csv', chunksize=chunk_size):
    process(chunk)  # Replace with your processing function
```

[⬆️ Back to index](#table-of-contents)

### Q3. How do you make sure your Python code is efficient?
- **Profile** the code to find slow parts (bottlenecks).
- Use **vectorized operations** instead of loops.
- Choose the right **data structure** (for example, a dictionary for fast lookups).
- Use **parallel processing** for independent tasks.
- Use **caching** to save the results of expensive work.

```python
# 1. Profile the code
import cProfile
cProfile.run('your_function()')
```

```python
# 2. Vectorized operation (no loop)
import numpy as np
data = np.array([1, 2, 3, 4, 5])
result = data * 2
```

```python
# 3. Dictionary: faster lookups compared to lists
data_dict = {'key1': 'value1', 'key2': 'value2'}
```

```python
# 4. Parallel processing
from multiprocessing import Pool

def process_data(data_chunk):
    # Your processing logic here
    return processed_chunk

with Pool(processes=4) as pool:
    results = pool.map(process_data, data_chunks)
```

```python
# 5. Caching
from functools import lru_cache

@lru_cache(maxsize=None)
def expensive_computation(x):
    # Perform expensive computation
    return result
```

[⬆️ Back to index](#table-of-contents)

---

## 2. Data Quality and Data Collection

### Q4. How do you make sure your data pipelines have good data integrity and quality?
- **Validate** formats, ranges, and consistency at several stages.
- **Clean** the data: handle missing values and duplicates.
- **Test** automatically with unit tests (for example, with `pytest`).
- **Monitor** the pipeline and send alerts when something fails.

```python
# Validate the data
def validate_data(df):
    assert df['age'].min() >= 0, "Age cannot be negative"
    assert df['salary'].dtype == 'float64', "Salary should be a float"

    # Additional checks...
```

```python
# Clean the data
df.dropna(inplace=True)  # Drop missing values
df.drop_duplicates(inplace=True)  # Remove duplicates
```

```python
# Test the cleaning code
import pytest

def test_clean_data():
    raw_data = pd.DataFrame({'age': [25, -3], 'salary': ['50k', '60k']})
    clean_data = clean_data_function(raw_data)
    assert clean_data['age'].min() >= 0
    assert clean_data['salary'].dtype == 'float64'
```

```python
# Monitor with Airflow (alerts, for example by email)
from airflow import DAG
from airflow.operators.dummy_operator import DummyOperator
from airflow.operators.email_operator import EmailOperator

# Define your DAG and tasks...
```

[⬆️ Back to index](#table-of-contents)

### Q5. How do you handle missing data in your datasets?
Common options:
- **Remove** rows or columns with missing values.
- **Impute** (fill) values with a statistic, such as the mean, or with KNN.
- **Add an indicator column** that shows which values were missing.
- Use **model-based imputation** (a model predicts the missing values).

```python
# Remove rows with missing values
df.dropna(inplace=True)
```

```python
# Fill with the mean
df['column'].fillna(df['column'].mean(), inplace=True)
```

```python
# Add an indicator column (1 = missing, 0 = not missing)
df['column_missing'] = df['column'].isnull().astype(int)
```

```python
# Fill with KNN (uses the 5 most similar rows)
from sklearn.impute import KNNImputer
imputer = KNNImputer(n_neighbors=5)
df = pd.DataFrame(imputer.fit_transform(df), columns=df.columns)
```

[⬆️ Back to index](#table-of-contents)

### Q6. How do you handle API rate limits when fetching data in Python?
A rate limit means the API allows only a certain number of requests in a period. To handle it:
- **Exponential backoff:** if you get an error, wait, and wait longer after each retry.
- **Pagination:** ask for data in smaller pages.
- **Caching:** save responses so you do not repeat the same call.

The example below retries when the API answers with status 429 ("too many requests"). The wait time grows each time: 1, 2, 4, 8, 16 seconds.

```python
import time
import requests

def fetch_data_with_rate_limit(url):
    for attempt in range(5):  # Retry up to 5 times
        response = requests.get(url)
        if response.status_code == 429:  # Too many requests
            time.sleep(2 ** attempt)  # Exponential backoff
        else:
            return response.json()
    raise Exception("Rate limit exceeded")
```

[⬆️ Back to index](#table-of-contents)


---

## 3. Python Fundamentals

### Q7. What is the difference between a list, a tuple, a set, and a dictionary?
| Type | Ordered? | Can change? | Duplicates? | Typical use |
|---|---|---|---|---|
| `list` | Yes | Yes | Yes | A group of items that can grow |
| `tuple` | Yes | No | Yes | Fixed data, such as a (latitude, longitude) pair |
| `set` | No | Yes | No | Remove duplicates, fast "is it in?" checks |
| `dict` | Yes (by insertion) | Yes | Keys must be unique | Key-value pairs, fast lookups |

```python
my_list = [1, 2, 2, 3]
my_tuple = (10.5, 20.3)
my_set = {1, 2, 2, 3}          # {1, 2, 3}
my_dict = {'name': 'Ana', 'age': 30}
```

[⬆️ Back to index](#table-of-contents)

### Q8. What are generators and `yield`? Why do they help with large data?
A **generator** is a function that gives values **one at a time** with `yield`, instead of building a full list in memory. It uses very little memory, so it is good for large data.

```python
def read_numbers(n):
    for i in range(n):
        yield i * 2      # returns one value, then pauses

for value in read_numbers(5):
    print(value)         # 0, 2, 4, 6, 8
```

[⬆️ Back to index](#table-of-contents)

### Q9. What are list comprehensions, and when should you use them?
A list comprehension is a short way to create a list from another list. Use it for simple transformations. If the logic is long or hard to read, use a normal `for` loop.

```python
numbers = [1, 2, 3, 4, 5]
squares = [n ** 2 for n in numbers]               # [1, 4, 9, 16, 25]
even_squares = [n ** 2 for n in numbers if n % 2 == 0]  # [4, 16]
```

[⬆️ Back to index](#table-of-contents)

### Q10. What are decorators?
A decorator is a function that **adds behavior** to another function without changing its code. In data engineering, decorators are often used for logging, timing, and retries.

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.2f} seconds")
        return result
    return wrapper

@timer
def load_data():
    time.sleep(1)
    return "done"

load_data()   # prints: load_data took 1.00 seconds
```

[⬆️ Back to index](#table-of-contents)

### Q11. How do you handle exceptions in Python?
Use `try / except` to catch errors, `else` for code that runs when there is no error, and `finally` for code that always runs (for example, closing a connection). Catch **specific** errors, not everything.

```python
try:
    value = int("abc")
except ValueError as error:
    print(f"Invalid number: {error}")
else:
    print("Conversion worked")
finally:
    print("This always runs")
```

[⬆️ Back to index](#table-of-contents)

### Q12. What is the GIL, and how does it affect parallelism?
The **GIL** (Global Interpreter Lock) allows only **one thread** to run Python code at a time in standard CPython. So threads do not make CPU-heavy work faster. For CPU-heavy tasks, use **multiprocessing**. Threads still work well for tasks that wait, such as network or file I/O.

[⬆️ Back to index](#table-of-contents)

### Q13. What is the difference between multithreading, multiprocessing, and `asyncio`?
| Tool | How it works | Best for |
|---|---|---|
| **Multithreading** | Many threads in one process (limited by the GIL) | I/O tasks (API calls, files) |
| **Multiprocessing** | Many processes, each with its own memory and GIL | CPU-heavy tasks |
| **asyncio** | One thread that switches tasks while they wait | Many I/O tasks at once (thousands of requests) |

```python
import asyncio

async def fetch(i):
    await asyncio.sleep(1)     # simulates waiting for an API
    return i

async def main():
    results = await asyncio.gather(fetch(1), fetch(2), fetch(3))
    print(results)             # [1, 2, 3], in about 1 second total

asyncio.run(main())
```

[⬆️ Back to index](#table-of-contents)

### Q14. What is the difference between a shallow copy and a deep copy?
- **Shallow copy:** copies the outer object only. Inner objects are **shared** with the original.
- **Deep copy:** copies everything, including inner objects. The copy is fully independent.

```python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)
deep = copy.deepcopy(original)

original[0].append(99)
print(shallow)  # [[1, 2, 99], [3, 4]]  -> changed (shared)
print(deep)     # [[1, 2], [3, 4]]      -> not changed
```

[⬆️ Back to index](#table-of-contents)

---

## 4. pandas

### Q15. What is the difference between `merge`, `join`, and `concat` in pandas?
- **`merge`:** combines two DataFrames by matching **column values**, like a SQL JOIN.
- **`join`:** combines DataFrames using the **index**. It is a shortcut for `merge`.
- **`concat`:** **stacks** DataFrames on top of each other (rows) or side by side (columns).

```python
import pandas as pd

customers = pd.DataFrame({'id': [1, 2, 3], 'name': ['Ana', 'Luis', 'Eva']})
orders = pd.DataFrame({'id': [1, 1, 3], 'amount': [100, 50, 70]})

merged = pd.merge(customers, orders, on='id', how='left')      # SQL-style join
joined = customers.set_index('id').join(orders.set_index('id'), how='left')
stacked = pd.concat([customers, customers], ignore_index=True)  # stack rows
```

[⬆️ Back to index](#table-of-contents)

### Q16. How do you use `groupby` and aggregation functions in pandas?
`groupby` splits the data into groups. Then you apply an aggregation (sum, mean, count, and so on) to each group.

```python
import pandas as pd

df = pd.DataFrame({
    'country': ['MX', 'MX', 'US', 'US'],
    'sales': [100, 200, 300, 400],
})

result = df.groupby('country').agg(
    total_sales=('sales', 'sum'),
    average_sales=('sales', 'mean'),
)
print(result)
```

[⬆️ Back to index](#table-of-contents)

### Q17. What does `apply` do in pandas, and why can it be slow?
`apply` runs a Python function on each row or column. It can be slow because it runs **one row at a time in Python**. Vectorized operations run in fast compiled code. Use `apply` only when there is no vectorized option.

```python
import pandas as pd

df = pd.DataFrame({'price': [10, 20, 30]})

df['with_tax'] = df['price'].apply(lambda x: x * 1.16)   # slower
df['with_tax'] = df['price'] * 1.16                      # faster (vectorized)
```

[⬆️ Back to index](#table-of-contents)

### Q18. How do you remove duplicates and reduce memory use in pandas?
- Remove duplicates with `drop_duplicates()`.
- Use smaller data types (for example, `int32` instead of `int64`).
- Use the `category` type for columns with few different values.
- Read only the columns you need (`usecols`).

```python
import pandas as pd

df = pd.DataFrame({
    'id': [1, 1, 2],
    'city': ['Lima', 'Lima', 'Quito'],
})

df = df.drop_duplicates()
df['id'] = df['id'].astype('int32')
df['city'] = df['city'].astype('category')
print(df.memory_usage(deep=True))

# Read only some columns from a file
# df = pd.read_csv('data.csv', usecols=['id', 'city'])
```

[⬆️ Back to index](#table-of-contents)

---

## 5. Coding Exercises

### Q19. Coding exercise: Find duplicates in a list or a DataFrame
**List:** use a set to remember what you have already seen.

```python
def find_duplicates(items):
    seen = set()
    duplicates = set()
    for item in items:
        if item in seen:
            duplicates.add(item)
        seen.add(item)
    return list(duplicates)

print(find_duplicates([1, 2, 3, 2, 4, 1]))   # [1, 2]
```

**DataFrame:** use `duplicated()`.

```python
import pandas as pd

df = pd.DataFrame({'id': [1, 2, 2, 3, 3], 'value': ['a', 'b', 'b', 'c', 'd']})

print(df[df.duplicated(keep=False)])            # all rows that are exact duplicates
print(df[df.duplicated(subset='id', keep=False)])  # duplicates by the "id" column
```

[⬆️ Back to index](#table-of-contents)

### Q20. Coding exercise: Count word frequency in a file
Read the file line by line and count with `Counter`.

```python
from collections import Counter

counter = Counter()
with open('words.txt', encoding='utf-8') as file:
    for line in file:
        counter.update(line.lower().split())

print(counter.most_common(5))   # the 5 most common words
```

[⬆️ Back to index](#table-of-contents)

### Q21. Coding exercise: Flatten a nested JSON
Use a recursive function. Join the keys with a dot.

```python
def flatten(data, parent_key='', sep='.'):
    items = {}
    for key, value in data.items():
        new_key = f"{parent_key}{sep}{key}" if parent_key else key
        if isinstance(value, dict):
            items.update(flatten(value, new_key, sep))
        else:
            items[new_key] = value
    return items

nested = {'id': 1, 'user': {'name': 'Ana', 'address': {'city': 'Lima'}}}
print(flatten(nested))
# {'id': 1, 'user.name': 'Ana', 'user.address.city': 'Lima'}
```

**Shortcut with pandas:** `pd.json_normalize(nested)` does the same for many cases.

[⬆️ Back to index](#table-of-contents)

### Q22. Coding exercise: Read a very large file line by line
Do not use `read()` or `readlines()`, because they load the whole file into memory. Loop over the file object instead. Python reads one line at a time.

```python
def process_line(line):
    pass  # Replace with your logic

with open('big_file.txt', encoding='utf-8') as file:
    for line in file:
        process_line(line.strip())
```

[⬆️ Back to index](#table-of-contents)

### Q23. Coding exercise: Join two datasets and calculate an aggregate
Join the data with `merge`, then group and aggregate.

```python
import pandas as pd

customers = pd.DataFrame({'customer_id': [1, 2, 3], 'country': ['MX', 'US', 'MX']})
orders = pd.DataFrame({'customer_id': [1, 1, 2, 3], 'amount': [100, 50, 200, 80]})

joined = orders.merge(customers, on='customer_id', how='left')
result = joined.groupby('country')['amount'].sum().reset_index()
print(result)
#   country  amount
# 0      MX     230
# 1      US     200
```

[⬆️ Back to index](#table-of-contents)
