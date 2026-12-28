# Python Day 50 Notes: Linked Lists, Trees, Graphs, DP

## 1. Code
```python
from collections import deque
from functools import cache

class Node:
    def __init__(self, val, next=None):
        self.val, self.next = val, next

def reverse(head):
    prev = None
    while head:
        head.next, prev, head = prev, head, head.next
    return prev

print(reverse(Node(1, Node(2))).val)        # 2

def inorder(t):                             # t = (left, value, right)
    return inorder(t[0]) + [t[1]] + inorder(t[2]) if t else []

print(inorder(((None, 1, None), 2, None)))  # [1, 2]

def bfs(g, start):
    seen, q = [start], deque([start])
    while q:
        for n in g[q.popleft()]:
            if n not in seen:
                seen.append(n); q.append(n)
    return seen

print(bfs({1: [2, 3], 2: [], 3: []}, 1))    # [1, 2, 3]

@cache                                      # dynamic programming
def ways(n):
    return 1 if n <= 1 else ways(n - 1) + ways(n - 2)

print(ways(5))                              # 8
```
## 2. Practice
- [ ] Write depth-first search and tree height
