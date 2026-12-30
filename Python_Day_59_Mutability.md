# Python Day 59 Notes: Mutable vs Immutable Objects

**Mutable** objects can change in place: list, dict, set. **Immutable** ones cannot: int, str, tuple. “Changing” a string creates a new object.
```python
s = "hi"; t = s; s += "!"
print(s, t)                  # hi! hi
x = [1]; y = x; x += [2]
print(x, y)                  # [1, 2] [1, 2]
```
**Common mistake:** a mutable default is created once and shared.
```python
def add(item, box=None):     # not box=[]
    if box is None:
        box = []
    box.append(item)
    return box
print(add(1), add(2))        # [1] [2]
```
**Practice:** put a list inside a tuple and append to it.
