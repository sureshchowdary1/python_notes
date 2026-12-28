# Python Day 27 Notes: SQL with sqlite3

## 1. Definitions
A **database** stores data in **tables** of rows and columns. **SQL** is its language. A **primary key** identifies each row. **sqlite3** is built into Python.

## 2. Create, insert, read, update, delete
```python
import sqlite3

con = sqlite3.connect(":memory:")
con.row_factory = sqlite3.Row
con.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, age INTEGER)")

def add_user(name, age):
    with con:
        return con.execute("INSERT INTO users (name, age) VALUES (?, ?)", (name, age)).lastrowid

def get_users():
    return [dict(r) for r in con.execute("SELECT * FROM users ORDER BY id")]

print(add_user("Ravi", 30))   # 1
print(add_user("Sita", 25))   # 2
with con:
    con.execute("UPDATE users SET age = ? WHERE id = ?", (31, 1))
    con.execute("DELETE FROM users WHERE id = ?", (2,))
print(get_users())            # [{'id': 1, 'name': 'Ravi', 'age': 31}]
```
Always use `?` placeholders. Building SQL with f-strings allows **SQL injection**.

## 3. Queries to know
```sql
SELECT name FROM users WHERE age > 20 ORDER BY age DESC LIMIT 5;
SELECT age, COUNT(*) FROM users GROUP BY age HAVING COUNT(*) > 1;
SELECT u.name, o.total FROM users u JOIN orders o ON o.user_id = u.id;
```
The JOIN example needs an `orders` table with `user_id` and `total`.

## 4. Practice
- [ ] Store expenses in SQLite instead of JSON
