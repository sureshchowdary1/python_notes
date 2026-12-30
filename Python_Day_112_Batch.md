# Python Day 112 Notes: Batch Processing

Process large data in **chunks** so it does not fill memory.
```python
import pandas as pd
pd.DataFrame({"n": range(10)}).to_csv("n.csv", index=False)
total = 0
for chunk in pd.read_csv("n.csv", chunksize=4):
    total += chunk["n"].sum()
print(total)                 # 45
```
**Practice:** record which batches finished.
