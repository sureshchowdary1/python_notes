# Python Day 49 Notes: Big-O, Stacks, Heaps, Searching

## 1. Big-O
How work grows with input size: O(1), O(log n), O(n), O(n log n), O(n²). List search is O(n); set or dict lookup is O(1) on average.
## 2. Code
```python
import heapq
from bisect import bisect_left
from collections import deque

stack = [1, 2]; print(stack.pop())        # 2 (last in, first out)
q = deque([1, 2]); print(q.popleft())     # 1 (first in, first out)
h = [5, 1, 3]; heapq.heapify(h)
print(heapq.heappop(h))                   # 1

def search(a, x):                         # a must be sorted
    i = bisect_left(a, x)
    return i if i < len(a) and a[i] == x else -1

print(search([1, 3, 5, 7], 5))            # 2
```
## 3. Practice
- [ ] Check balanced brackets with a stack
- [ ] Write merge sort
