# Python Day 109 Notes: Parquet and Apache Arrow

**Parquet** is a compressed column file format. **Arrow** is a column format for data in memory.
```python
import pandas as pd, pyarrow.parquet as pq   # pip install pyarrow
pd.DataFrame({"a": [1, 2], "b": ["x", "y"]}).to_parquet("d.parquet")
print(pd.read_parquet("d.parquet", columns=["a"]))  # reads one column
print(pq.read_table("d.parquet").schema)
```
Parquet keeps types, unlike CSV.
**Practice:** compare file sizes with CSV.
