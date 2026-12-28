# Python Day 43 Notes: FastAPI Project Structure

## 1. Layout
`app/main.py`, `app/routers/`, `app/services/`, `app/models/`, `app/config.py`
## 2. Settings, router, lifespan
```bash
pip install "fastapi[standard]" pydantic-settings
```
```python
from contextlib import asynccontextmanager
from fastapi import APIRouter, FastAPI, Query
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    app_name: str = "Shop"            # APP_NAME overrides it

settings = Settings()
router = APIRouter(prefix="/items", tags=["items"])
ITEMS = list(range(100))

@router.get("")
def list_items(skip: int = Query(0, ge=0), limit: int = Query(10, ge=1, le=50)):
    return ITEMS[skip:skip + limit]   # pagination

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("startup")
    yield
    print("shutdown")

app = FastAPI(title=settings.app_name, lifespan=lifespan)
app.include_router(router)
```
## 3. Practice
- [ ] Split this into the folders above
