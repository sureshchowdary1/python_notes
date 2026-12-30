# Python Day 92 Notes: Redis Caching Strategies

**Cache-aside:** read cache, else read database and save. **Write-through:** update both together. Set a **TTL** so old data expires.
```python
import json, redis
r = redis.Redis(decode_responses=True)

def get_user(uid, load_from_db):
    key = f"user:{uid}"
    if (hit := r.get(key)) is not None:
        return json.loads(hit)
    user = load_from_db(uid)
    r.set(key, json.dumps(user), ex=300)
    return user
```
Delete the key after updating the database. Needs a running Redis server.
**Practice:** count cache hits and misses.
