# Python Day 90 Notes: CSRF and XSS

**XSS:** an attacker’s script runs in your page. Escape user text.
```python
from html import escape
print(escape("<script>x()</script>"))  # &lt;script&gt;x()&lt;/script&gt;
```
**CSRF:** another site makes the browser send a request with your cookies. Use `SameSite` cookies and CSRF tokens.
```python
from fastapi import FastAPI, Response
app = FastAPI()

@app.post("/login")
def login(response: Response):
    response.set_cookie("sid", "random-id", httponly=True, secure=True, samesite="lax")
    return {"ok": True}
```
CORS is not CSRF protection.
**Practice:** explain what `httponly` blocks.
