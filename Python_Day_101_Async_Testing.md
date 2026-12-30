# Python Day 101 Notes: Async Testing

`pytest-asyncio` runs `async def` tests.
```python
import asyncio
from unittest.mock import AsyncMock
import pytest

async def fetch_name(client):
    return (await client.get_user())["name"]

@pytest.mark.asyncio
async def test_fetch():
    client = AsyncMock()
    client.get_user.return_value = {"name": "Ravi"}
    assert await fetch_name(client) == "Ravi"
    client.get_user.assert_awaited_once()
```
**Practice:** make the mock raise `TimeoutError`.
