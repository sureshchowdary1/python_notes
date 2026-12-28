# Python Day 20 Notes: Logging and Timing Tools Project

## 1. Logging

**Logging** records what a program does. It is better than `print` because it has levels, times and files.

| Level | Use |
| --- | --- |
| DEBUG | Details while developing |
| INFO | Normal events |
| WARNING | Something odd |
| ERROR | An operation failed |
| CRITICAL | The program may stop |

## 2. Setup

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    handlers=[logging.FileHandler("app.log"), logging.StreamHandler()],
)
log = logging.getLogger(__name__)
log.info("Started")
log.debug("Hidden because level is INFO")
```

## 3. Project: timing and logging tools

```python
import logging
import time
from contextlib import contextmanager
from functools import wraps

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("tools")

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        except Exception:
            log.exception("%s failed", func.__name__)
            raise
        finally:
            log.info("%s took %.4fs", func.__name__, time.perf_counter() - start)
    return wrapper

@contextmanager
def block(name):
    start = time.perf_counter()
    try:
        yield
    finally:
        log.info("%s took %.4fs", name, time.perf_counter() - start)

@timed
def slow_sum(n):
    return sum(range(n))

print(slow_sum(1_000_000))   # logs the time, then 499999500000

with block("sleep"):
    time.sleep(0.5)          # logs about 0.5s
```

## 4. Practice

- [ ] Add a log to the expense tracker
- [ ] Compare list and set lookup speed with `block`
