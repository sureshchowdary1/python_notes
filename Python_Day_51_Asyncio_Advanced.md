# Python Day 51 Notes: Advanced asyncio

## 1. Code (Python 3.11+)
```python
import asyncio, time

async def fail():
    raise ValueError("bad")

async def ticks():
    for i in range(3):
        await asyncio.sleep(0.1)
        yield i

async def main():
    async for i in ticks():
        print(i)                                   # 0 1 2
    await asyncio.to_thread(time.sleep, 0.1)       # blocking code, off the loop
    try:
        async with asyncio.TaskGroup() as tg:
            slow = tg.create_task(asyncio.sleep(5))
            tg.create_task(fail())
    except* ValueError as eg:
        print("caught", len(eg.exceptions))        # caught 1
    print(slow.cancelled())                        # True

asyncio.run(main())
```
If you catch `CancelledError`, clean up and raise it again.
## 2. Practice
- [ ] Add `async with asyncio.timeout(1)` around a slow call
