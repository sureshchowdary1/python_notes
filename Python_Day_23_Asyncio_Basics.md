# Python Day 23 Notes: asyncio Basics

## 1. Definitions
**asyncio** runs many waiting tasks on one thread. A **coroutine** is an `async def` function. `await` pauses it so others can run. The **event loop** schedules them. It is like async/await in TypeScript.

## 2. First coroutine
```python
import asyncio

async def hello(name, sec):
    await asyncio.sleep(sec)
    return f"Hello {name}"

async def main():
    print(await hello("A", 1))   # Hello A

asyncio.run(main())
```
Calling `hello("A", 1)` alone does not run it; you must await it.

## 3. Running together
```python
async def together():
    results = await asyncio.gather(hello("A", 1), hello("B", 1))
    print(results)   # ['Hello A', 'Hello B'] after about 1s

asyncio.run(together())
```

## 4. Tasks and timeouts
```python
async def demo():
    task = asyncio.create_task(hello("C", 1))
    print("started")     # started
    print(await task)    # Hello C
    try:
        await asyncio.wait_for(hello("D", 5), timeout=1)
    except asyncio.TimeoutError:
        print("Timed out")

asyncio.run(demo())
```
Never use `time.sleep` inside a coroutine, because it blocks the event loop.

## 5. Practice
- [ ] Run three coroutines with different delays and print the total time
