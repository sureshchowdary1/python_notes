# Python Day 110 Notes: ETL Pipeline Development

**Extract** data, **transform** it, **load** it. Separate functions are easy to test.
```python
import sqlite3
import pandas as pd

def extract():
    return pd.DataFrame({"id": [1, 2], "price": [10, -1]})

def transform(df):
    return df[df["price"] > 0]

def load(df):
    with sqlite3.connect("shop.db") as db:
        df.to_sql("items", db, if_exists="replace", index=False)

load(transform(extract()))
```
**Practice:** extract from a CSV file.
