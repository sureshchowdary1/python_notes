# Python Day 88 Notes: Indexes and Query Optimization

An index is like a book index: it finds rows without reading all of them, but makes writes slower.
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE u (id INTEGER PRIMARY KEY, email TEXT)")
q = "EXPLAIN QUERY PLAN SELECT * FROM u WHERE email = 'a@b.com'"
print(db.execute(q).fetchall())   # SCAN
db.execute("CREATE INDEX idx_email ON u(email)")
print(db.execute(q).fetchall())   # SEARCH using index
```
Index columns used often in `WHERE` and joins. Select only needed columns.
**Practice:** try an index on two columns.
