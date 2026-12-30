# Python Day 84 Notes: FastAPI Dependency Injection

`Depends` supplies what an endpoint needs, so code is reused and easy to replace in tests. Code after `yield` cleans up.
```python
from typing import Annotated
from fastapi import Depends, FastAPI
app = FastAPI()

def get_db():
    db = {"open": True}
    try:
        yield db
    finally:
        db["open"] = False

@app.get("/")
def home(db: Annotated[dict, Depends(get_db)]):
    return db
```
**Practice:** add a current-user dependency.
