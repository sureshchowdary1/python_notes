# Python Day 85 Notes: FastAPI Middleware

Middleware runs **around every request**: logging, timing, headers.
```python
import time
from fastapi import FastAPI, Request
app = FastAPI()

@app.middleware("http")
async def timer(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    response.headers["X-Time"] = f"{time.perf_counter() - start:.4f}"
    return response
```
Use a dependency instead when only some routes need it.
**Practice:** add a request ID header.
