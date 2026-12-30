# Python Day 81 Notes: HTTP Fundamentals and Status Codes

A client sends a **request** (method, URL, headers, body) and the server returns a **response** with a status code.
`200` OK, `201` created, `204` no content, `400` bad request, `401` not logged in, `403` not allowed, `404` not found, `422` invalid data, `429` too many requests, `500` server error.
```python
import requests
r = requests.get("https://api.github.com", timeout=10)
print(r.status_code, r.headers["content-type"])
r.raise_for_status()   # error for 4xx and 5xx
```
**Practice:** request a missing page and read the code.
