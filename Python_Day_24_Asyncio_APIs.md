# Python Day 24 Notes: asyncio with APIs

## 1. Setup
`requests` blocks the event loop. **httpx** supports async.
```bash
pip install httpx
```

## 2. One request
```python
import asyncio
import httpx

URL = "https://jsonplaceholder.typicode.com/todos/{}"

async def fetch(client, i):
    r = await client.get(URL.format(i))
    r.raise_for_status()
    return r.json()

async def main():
    async with httpx.AsyncClient(timeout=10) as client:
        data = await fetch(client, 1)
        print(data["id"], data["title"])

asyncio.run(main())
```

## 3. Many requests, with a limit and error handling
Add this to the same file. A **semaphore** limits how many run at once.
```python
async def safe_fetch(client, sem, i):
    async with sem:
        try:
            return await fetch(client, i)
        except httpx.HTTPError as e:
            print("Failed", i, e)
            return None

async def many():
    sem = asyncio.Semaphore(3)
    async with httpx.AsyncClient(timeout=10) as client:
        results = await asyncio.gather(*(safe_fetch(client, sem, i) for i in range(1, 7)))
    print([r["id"] for r in results if r])   # [1, 2, 3, 4, 5, 6] if all succeed

asyncio.run(many())
```

## 4. Practice
- [ ] Fetch five users from /users/ and print their names
