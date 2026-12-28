# Python Day 31 Notes: FastAPI with a Database

## 1. Dependency injection
A **dependency** is something FastAPI supplies to an endpoint through `Depends`, similar to Angular services.

## 2. main.py
```python
import sqlite3
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel

DB = "shop.db"
app = FastAPI()

with sqlite3.connect(DB) as con:
    con.execute("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, name TEXT)")

def get_db():
    con = sqlite3.connect(DB, check_same_thread=False)  # one connection per request
    con.row_factory = sqlite3.Row
    try:
        yield con
    finally:
        con.close()

class Item(BaseModel):
    name: str

@app.post("/items", status_code=201)
def create(item: Item, db: sqlite3.Connection = Depends(get_db)):
    with db:
        cur = db.execute("INSERT INTO items (name) VALUES (?)", (item.name,))
    return {"id": cur.lastrowid, "name": item.name}

@app.get("/items/{item_id}")
def read(item_id: int, db: sqlite3.Connection = Depends(get_db)):
    row = db.execute("SELECT * FROM items WHERE id = ?", (item_id,)).fetchone()
    if row is None:
        raise HTTPException(404, "Not found")
    return dict(row)
```
Run with `fastapi dev main.py` and test at /docs.

## 3. Practice
- [ ] Add list, update and delete
