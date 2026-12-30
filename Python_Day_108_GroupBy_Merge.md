# Python Day 108 Notes: GroupBy, Merge, Join and Pivot

**GroupBy** summarizes, **merge/join** combines tables, **pivot** turns values into columns.
```python
import pandas as pd
s = pd.DataFrame({"id": [1, 1, 2], "month": ["Jan", "Feb", "Jan"], "amt": [5, 7, 3]})
u = pd.DataFrame({"id": [1, 2], "name": ["A", "B"]})
print(s.groupby("id")["amt"].sum())              # 1: 12, 2: 3
m = s.merge(u, on="id", how="left", validate="many_to_one")
print(m.pivot_table(index="name", columns="month", values="amt", aggfunc="sum"))
```
`join` is similar to merge but matches on the index by default.
**Practice:** compare `inner` and `left`.
