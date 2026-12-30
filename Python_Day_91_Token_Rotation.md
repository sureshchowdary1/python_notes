# Python Day 91 Notes: Token Rotation and Revocation

**Rotation** replaces a refresh token on each use. **Revocation** cancels it. If an old token is reused, cancel its whole family.
```python
tokens = {"t1": {"family": "f1", "used": False}}
revoked = set()

def refresh(old, new):
    t = tokens[old]
    if t["used"] or t["family"] in revoked:
        revoked.add(t["family"])
        return None
    t["used"] = True
    tokens[new] = {"family": t["family"], "used": False}
    return new

print(refresh("t1", "t2"))   # t2
print(refresh("t1", "t3"))   # None (reuse)
print(refresh("t2", "t4"))   # None (family revoked)
```
Real apps use random tokens and store hashes.
**Practice:** add logout.
