# Python Day 54 Notes: Mocking, Coverage, Async Tests

## 1. Setup
```bash
pip install pytest pytest-cov pytest-asyncio httpx
```
## 2. test_more.py
```python
from unittest.mock import Mock
import pytest
from fastapi import Depends, FastAPI
from fastapi.testclient import TestClient

def welcome(mailer, to):
    mailer.send(to, "Welcome")

def test_mock():
    mailer = Mock()
    welcome(mailer, "a@example.com")
    mailer.send.assert_called_once_with("a@example.com", "Welcome")

app = FastAPI()
def get_user(): return "real"

@app.get("/me")
def me(user: str = Depends(get_user)): return {"user": user}

def test_override():
    app.dependency_overrides[get_user] = lambda: "fake"
    assert TestClient(app).get("/me").json() == {"user": "fake"}
    app.dependency_overrides.clear()

@pytest.mark.asyncio
async def test_async():
    async def one(): return 1
    assert await one() == 1
```
```bash
pytest --cov=. --cov-report=term-missing
```
## 3. Practice
- [ ] Mock `requests.get` with `monkeypatch`
