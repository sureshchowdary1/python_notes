# Python Day 46 Notes: Redis and Job Queues

## 1. Ideas
**Redis** is a fast in-memory store. A **job queue** moves slow work to a separate worker.
```bash
docker run -d -p 6379:6379 redis:7
pip install redis "celery[redis]"
```
## 2. tasks.py
```python
import redis
from celery import Celery

r = redis.Redis(decode_responses=True)
app = Celery("tasks", broker="redis://localhost:6379/0")

def get_price(item):
    cached = r.get(item)
    if cached is None:
        cached = "100"                 # pretend this is slow
        r.set(item, cached, ex=60)     # expires in 60s
    return int(cached)

@app.task
def send_report(email):
    print("Report for", email)
```
```bash
celery -A tasks worker --loglevel=info            # Linux or Mac
celery -A tasks worker --pool=solo --loglevel=info  # Windows
```
Call with `send_report.delay("a@example.com")`.
## 3. Practice
- [ ] Delete the cache entry when a price changes
