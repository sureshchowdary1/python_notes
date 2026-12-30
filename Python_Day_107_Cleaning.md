# Python Day 107 Notes: Data Cleaning and Transformation

Fix missing values, duplicates, extra spaces and wrong types before analysis.
```python
import pandas as pd
df = pd.DataFrame({"city": [" pune", "Pune ", None], "amt": ["10", "10", "x"]})
df["city"] = df["city"].str.strip().str.title().fillna("Unknown")
df["amt"] = pd.to_numeric(df["amt"], errors="coerce")  # bad value becomes NaN
df = df.drop_duplicates().dropna(subset=["amt"])
print(df)                    # one row: Pune 10
```
**Practice:** count dropped rows.
