# Python Day 57 Notes: Python Memory Management

A variable is a **name that points to an object**, not a box holding a value. CPython (the usual Python) counts how many references point to each object. When the count drops to 0, the memory is freed at once.
```python
import sys
a = [1, 2, 3]
b = a                        # same object, second name
print(a is b)                # True
print(sys.getrefcount(a))    # includes the temporary argument reference
del b                        # removes a name, not necessarily the object
print(a)                     # [1, 2, 3]
```
**Common mistake:** thinking `del` always destroys the object.
**Practice:** use `id()` before and after `a += [4]`.
