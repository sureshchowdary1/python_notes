# Python Day 95 Notes: Observability and Health Checks

**Logs** record events, **metrics** count them, **traces** follow one request. **Liveness** means the app runs; **readiness** means it can serve.
```python
import sqlite3
from fastapi import FastAPI, HTTPException
app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/ready")
def ready():
    try:
        sqlite3.connect("app.db").execute("SELECT 1")
    except sqlite3.Error:
        raise HTTPException(503, "database down")
    return {"status": "ready"}
```
Never log passwords or tokens.
**Practice:** log each request’s duration.
