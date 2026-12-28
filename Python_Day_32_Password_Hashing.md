# Python Day 32 Notes: Login and Password Hashing

## 1. Definitions
**Authentication** checks who you are. **Authorization** checks what you may do. A **hash** is a one-way form of a password; store the hash, never the password. A **salt** makes equal passwords hash differently (the library adds it).

## 2. Hash and verify
```bash
pip install "pwdlib[argon2]"
```
```python
from pwdlib import PasswordHash

hasher = PasswordHash.recommended()
users = {}

def register(username, password):
    if username in users:
        raise ValueError("Username taken")
    if len(password) < 8:
        raise ValueError("Password too short")
    users[username] = hasher.hash(password)

def login(username, password):
    stored = users.get(username)
    return stored is not None and hasher.verify(password, stored)

register("suresh", "secret123")
print(login("suresh", "secret123"))   # True
print(login("suresh", "wrong"))       # False
```
Give the same message for a wrong username and a wrong password. Use HTTPS in production.

## 3. Practice
- [ ] Store users in SQLite with a unique username
