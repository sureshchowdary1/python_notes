# Python Day 58 Notes: Garbage Collection

Reference counting cannot free a **cycle**, where objects point to each other. The garbage collector (`gc`) finds and removes unreachable cycles.
```python
import gc

class Node:
    other = None

a, b = Node(), Node()
a.other, b.other = b, a      # cycle
del a, b                     # unreachable, but counts are not 0
print(gc.collect() > 0)      # True: the collector found them
```
You rarely call `gc.collect()` yourself. Close files and connections with `with`; do not rely on the collector.
**Practice:** remove one link before `del` and explain the difference.
