# Python Day 127 Notes: AI Application Security

**Prompt injection** is text that tries to override your instructions, including text inside documents. Treat model output as untrusted.
```python
ALLOWED = {"get_order"}
orders = {7: {"owner": "ravi", "status": "shipped"}}

def run_tool(name, order_id, user):
    if name not in ALLOWED:
        raise PermissionError("tool not allowed")
    order = orders.get(order_id)
    if not order or order["owner"] != user:   # user comes from login
        raise PermissionError("no access")
    return order["status"]

print(run_tool("get_order", 7, "ravi"))       # shipped
```
Never `eval` model output or put secrets in prompts. Limit usage and cost.
**Practice:** try another user’s order.
