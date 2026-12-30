# Python Day 116 Notes: Data Pipeline Monitoring

Track duration, row counts, failures and data age. Alert when something is unusual.
```python
import logging, time
logging.basicConfig(level=logging.INFO)

def run(rows):
    start = time.perf_counter()
    good = [r for r in rows if r is not None]
    logging.info("in=%d out=%d secs=%.3f", len(rows), len(good),
                 time.perf_counter() - start)
    if len(good) < len(rows) * 0.9:
        logging.error("too many rows rejected")

run([1, None, 3])
```
**Practice:** alert when input is empty.
