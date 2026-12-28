# Python Day 33 Notes: JWT Tokens

## 1. Definitions
A **JWT** is a signed token the server gives after login. It has a header, payload and signature. The payload can be read by anyone, so put no secrets in it. The signature stops changes.

## 2. Create and check
```bash
pip install pyjwt
```
```python
from datetime import datetime, timedelta, timezone
import jwt

SECRET = "learning-only-secret-key-at-least-32-bytes"   # Day 34 moves this out

def create_token(username, minutes=30):
    exp = datetime.now(timezone.utc) + timedelta(minutes=minutes)
    return jwt.encode({"sub": username, "exp": exp}, SECRET, algorithm="HS256")

def read_token(token):
    try:
        return jwt.decode(token, SECRET, algorithms=["HS256"])["sub"]
    except jwt.InvalidTokenError:
        return None

token = create_token("suresh")
print(read_token(token))                      # suresh
print(read_token(token + "x"))                # None
print(read_token(create_token("a", -1)))      # None (expired)
```

## 3. Practice
- [ ] Add a role to the payload
