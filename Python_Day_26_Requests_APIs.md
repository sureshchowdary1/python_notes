# Python Day 26 Notes: Consuming APIs with requests

## 1. Definitions
An **API** lets programs talk to each other. An **HTTP request** has a method, URL, headers and sometimes a body.

| Method | Use | Common status |
|---|---|---|
| GET | Read | 200 OK |
| POST | Create | 201 Created |
| PUT / PATCH | Replace / change | 200 OK |
| DELETE | Remove | 204 No Content |

Errors: 400 bad request, 401 not logged in, 403 not allowed, 404 not found, 422 invalid data, 500 server error.

## 2. Examples
```bash
pip install requests
```
```python
import requests

BASE = "https://jsonplaceholder.typicode.com"

def get_todo(i):
    r = requests.get(f"{BASE}/todos/{i}", timeout=10)
    r.raise_for_status()
    return r.json()

def create_post(title):
    r = requests.post(f"{BASE}/posts", json={"title": title, "userId": 1}, timeout=10)
    r.raise_for_status()
    return r.status_code, r.json()

print(get_todo(1)["id"])          # 1
print(create_post("Hi")[0])       # 201

r = requests.get(f"{BASE}/posts", params={"userId": 1},
                 headers={"Accept": "application/json"}, timeout=10)
print(len(r.json()))              # number of posts by user 1
```

## 3. Errors
```python
try:
    requests.get("https://jsonplaceholder.typicode.com/nope", timeout=5).raise_for_status()
except requests.HTTPError as e:
    print("Bad status:", e)
except requests.RequestException as e:
    print("Network problem:", e)
```

## 4. Practice
- [ ] Update and delete a post with `put` and `delete`
