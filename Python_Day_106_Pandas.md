# Python Day 106 Notes: Pandas

A **DataFrame** is a table; a **Series** is one column.
```python
import pandas as pd
df = pd.DataFrame({"name": ["Ravi", "Sita"], "marks": [70, 90]})
print(df.head())
print(df.loc[df["marks"] > 80, "name"].tolist())  # ['Sita']
df["passed"] = df["marks"] >= 35
df.to_csv("marks.csv", index=False)
```
**Practice:** read the file with `pd.read_csv` and sort it.
