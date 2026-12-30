# Python Day 99 Notes: Integration Testing

Integration tests check that **parts work together**, such as code and database.
```python
import sqlite3

def add_user(db, name):
    db.execute("INSERT INTO users VALUES (?)", (name,))

def test_add_user():
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE users (name TEXT UNIQUE)")
    add_user(db, "Ravi")
    assert db.execute("SELECT name FROM users").fetchall() == [("Ravi",)]
```
Use a separate test database, never production.
**Practice:** test a duplicate name.
