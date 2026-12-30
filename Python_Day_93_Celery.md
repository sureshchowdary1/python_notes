# Python Day 93 Notes: Celery Background Tasks

The API puts a task in a **broker**; a **worker** runs it later. Make tasks safe to run twice.
```python
# tasks.py
from celery import Celery
app = Celery("tasks", broker="redis://localhost:6379/0")

@app.task(autoretry_for=(ConnectionError,), retry_backoff=True, max_retries=3)
def send_mail(to):
    print("sending to", to)
```
```bash
celery -A tasks worker --loglevel=info   # add --pool=solo on Windows
```
Call `send_mail.delay("a@b.com")`.
**Practice:** schedule a task with Celery Beat.
