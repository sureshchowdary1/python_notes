# Python Day 36 Notes: Final Project (Expense API)

Users register, log in and manage only their own expenses.

```bash
pip install "fastapi[standard]" pyjwt "pwdlib[argon2]" pytest
```

## 1. main.py
```python
import os
import sqlite3
from datetime import datetime, timedelta, timezone

import jwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pwdlib import PasswordHash
from pydantic import BaseModel, Field

SECRET = os.environ["SECRET_KEY"]
DB = os.getenv("DB_PATH", "app.db")
hasher = PasswordHash.recommended()
oauth2 = OAuth2PasswordBearer(tokenUrl="login")
app = FastAPI()
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:4200"],
                   allow_methods=["*"], allow_headers=["*"])

with sqlite3.connect(DB) as con:
    con.executescript("""
    CREATE TABLE IF NOT EXISTS users (username TEXT PRIMARY KEY, password TEXT NOT NULL);
    CREATE TABLE IF NOT EXISTS expenses (
        id INTEGER PRIMARY KEY, username TEXT NOT NULL,
        amount REAL NOT NULL, category TEXT NOT NULL);
    """)

def get_db():
    con = sqlite3.connect(DB, check_same_thread=False)
    con.row_factory = sqlite3.Row
    try:
        yield con
    finally:
        con.close()

class User(BaseModel):
    username: str = Field(min_length=3)
    password: str = Field(min_length=8)

class Expense(BaseModel):
    amount: float = Field(gt=0)
    category: str = Field(min_length=1)

def current_user(token: str = Depends(oauth2)):
    try:
        return jwt.decode(token, SECRET, algorithms=["HS256"])["sub"]
    except jwt.InvalidTokenError:
        raise HTTPException(401, "Invalid token")

@app.post("/register", status_code=201)
def register(user: User, db=Depends(get_db)):
    try:
        with db:
            db.execute("INSERT INTO users VALUES (?, ?)",
                       (user.username, hasher.hash(user.password)))
    except sqlite3.IntegrityError:
        raise HTTPException(409, "Username taken")
    return {"username": user.username}

@app.post("/login")
def login(form: OAuth2PasswordRequestForm = Depends(), db=Depends(get_db)):
    row = db.execute("SELECT password FROM users WHERE username = ?", (form.username,)).fetchone()
    if row is None or not hasher.verify(form.password, row["password"]):
        raise HTTPException(401, "Wrong username or password")
    exp = datetime.now(timezone.utc) + timedelta(minutes=30)
    token = jwt.encode({"sub": form.username, "exp": exp}, SECRET, algorithm="HS256")
    return {"access_token": token, "token_type": "bearer"}

@app.post("/expenses", status_code=201)
def add_expense(e: Expense, user=Depends(current_user), db=Depends(get_db)):
    with db:
        cur = db.execute("INSERT INTO expenses (username, amount, category) VALUES (?, ?, ?)",
                         (user, e.amount, e.category))
    return {"id": cur.lastrowid, **e.model_dump()}

@app.get("/expenses")
def list_expenses(user=Depends(current_user), db=Depends(get_db)):
    rows = db.execute("SELECT id, amount, category FROM expenses WHERE username = ?", (user,))
    return [dict(r) for r in rows]

@app.delete("/expenses/{expense_id}", status_code=204)
def delete_expense(expense_id: int, user=Depends(current_user), db=Depends(get_db)):
    with db:
        cur = db.execute("DELETE FROM expenses WHERE id = ? AND username = ?", (expense_id, user))
    if cur.rowcount == 0:
        raise HTTPException(404, "Not found")
```

## 2. test_main.py
```python
import os
import tempfile

os.environ["SECRET_KEY"] = "test-only-secret-key-at-least-32-bytes"
os.environ["DB_PATH"] = os.path.join(tempfile.mkdtemp(), "test.db")

from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_flow():
    user = {"username": "suresh", "password": "secret123"}
    assert client.post("/register", json=user).status_code == 201
    assert client.post("/register", json=user).status_code == 409
    token = client.post("/login", data=user).json()["access_token"]
    auth = {"Authorization": f"Bearer {token}"}
    r = client.post("/expenses", json={"amount": 50, "category": "food"}, headers=auth)
    assert r.status_code == 201
    assert len(client.get("/expenses", headers=auth).json()) == 1
    assert client.delete(f"/expenses/{r.json()['id']}", headers=auth).status_code == 204
    assert client.get("/expenses").status_code == 401
```

## 3. Run
Set `SECRET_KEY` first (see Day 34 to generate one).
```bash
$env:SECRET_KEY="your_long_value"     # Windows PowerShell
export SECRET_KEY="your_long_value"   # Mac or Linux
fastapi dev main.py
pytest
```
