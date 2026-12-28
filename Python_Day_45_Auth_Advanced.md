# Python Day 45 Notes: Refresh Tokens, Roles, Rate Limits

## 1. Ideas
An **access token** is short-lived. A **refresh token** gets a new one; store only its hash and replace it on each use.
## 2. Code
```python
import hashlib, secrets, time

store = {}                      # hash -> (user, expiry)
digest = lambda t: hashlib.sha256(t.encode()).hexdigest()

def issue(user):
    token = secrets.token_urlsafe(32)
    store[digest(token)] = (user, time.time() + 7 * 86400)
    return token

def rotate(token):
    user, exp = store.pop(digest(token), (None, 0))
    return issue(user) if exp > time.time() else None

old = issue("suresh")
print(rotate(old) is not None)  # True
print(rotate(old))              # None: already used
```
**Roles:** check on the server and return 403. **Password reset:** single-use, expiring token. **Rate limit:** cap login attempts per user and IP.
## 3. Practice
- [ ] Block login after 5 failures in 10 minutes
