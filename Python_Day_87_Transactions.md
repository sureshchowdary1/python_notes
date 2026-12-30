# Python Day 87 Notes: Database Transactions

A transaction is **all or nothing**. ACID: atomic, consistent, isolated, durable.
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE acc (name TEXT, bal INT CHECK (bal >= 0))")
db.executemany("INSERT INTO acc VALUES (?, ?)", [("a", 100), ("b", 0)])
db.commit()
try:
    with db:   # commits, or rolls back on error
        db.execute("UPDATE acc SET bal = bal + 150 WHERE name = 'b'")
        db.execute("UPDATE acc SET bal = bal - 150 WHERE name = 'a'")
except sqlite3.IntegrityError:
    print("rolled back")
print(db.execute("SELECT * FROM acc").fetchall())  # [('a', 100), ('b', 0)]
```
**Practice:** transfer 50 successfully.
