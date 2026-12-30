# Python Day 114 Notes: Incremental Data Loading

Load only **new or changed** rows. Remember the latest timestamp (the watermark) and use **upsert** so reruns are safe.
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE t (id INTEGER PRIMARY KEY, v TEXT, updated INT)")
src = [(1, "a", 10), (2, "b", 20)]
mark = 10
new = [r for r in src if r[2] > mark]
db.executemany("""INSERT INTO t VALUES (?, ?, ?) ON CONFLICT(id)
  DO UPDATE SET v = excluded.v, updated = excluded.updated""", new)
db.commit()
print(new)                   # [(2, 'b', 20)]
```
Save the new watermark only after a successful load.
**Practice:** run it twice and check the row count.
