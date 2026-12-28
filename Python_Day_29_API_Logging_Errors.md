# Python Day 29 Notes: Logging and Error Handling in APIs

## 1. Idea
An API should send clear errors to the caller and keep the details in its own logs. Never log passwords or tokens.

## 2. A safe API client with retry
```python
import logging
import time
import requests

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("client")

class ApiError(Exception):
    pass

def get_json(url, retries=3):
    for attempt in range(1, retries + 1):
        try:
            r = requests.get(url, timeout=10)
            if r.status_code < 500:
                if not r.ok:
                    raise ApiError(f"Request failed: {r.status_code}")
                return r.json()
            log.warning("Server error %s, attempt %s", r.status_code, attempt)
        except (requests.ConnectionError, requests.Timeout):
            log.warning("Network error, attempt %s", attempt)
        if attempt < retries:
            time.sleep(2 ** attempt)
    raise ApiError("Service unavailable")

try:
    print(get_json("https://jsonplaceholder.typicode.com/todos/1")["id"])   # 1
except ApiError as e:
    log.error("%s", e)
```
Retry network and 5xx errors. Do not retry 4xx errors. Be careful retrying POST, which can create duplicates.

## 3. Practice
- [ ] Log to a file as well as the screen
