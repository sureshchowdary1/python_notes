# Python Day 77 Notes: Structural Pattern Matching

`match` (Python 3.10+) checks the **shape** of data and pulls out values. The first matching case runs; `_` matches anything.
```python
def handle(cmd):
    match cmd:
        case ["go", ("north" | "south") as way]:
            return f"going {way}"
        case {"type": "pay", "amount": amt} if amt > 0:
            return f"paid {amt}"
        case [first, *rest]:
            return f"{first} plus {len(rest)} more"
        case _:
            return "unknown"

print(handle(["go", "north"]))               # going north
print(handle({"type": "pay", "amount": 50})) # paid 50
print(handle([1, 2, 3]))                     # 1 plus 2 more
```
**Common mistake:** a bare name in a case captures the value; it does not compare it.
**Practice:** match a `(x, y)` point on an axis.
